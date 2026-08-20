# Omnigent 的全方位分布式追踪

**状态：** 提议
**范围：** 对 Omnigent 分布式组件之间流动的所有数据进行端到端可见性，使用官方 OpenTelemetry 客户端，并在每个传输边界实现真实的 W3C trace-context 传播。

---

## 1. 动机

Omnigent 是一个分布式的多进程系统（主机守护进程、运行器/测试框架、服务器、客户端、数据库）。它大量使用了 vibe-coding，缺乏清晰的逻辑图谱，这使得稳定性和可靠性工作变得困难。仅靠静态分析已被证明不可靠；我们希望通过追踪每个 RPC、消息和跨进程调用来整合**真实使用**中的信号。

目前有一个基于 MLflow Tracing + OpenTelemetry 构建的部分遥测层（`omnigent/runtime/telemetry.py`），但是：

- Trace context **从未通过网络进行传播**。相反，agent-turn 路径上的每一层都独立地从共享的 `response_id` 推导出相同的 W3C trace ID（`telemetry.py:307`, `:340`）。这种方法很优雅，但它只覆盖了携带 `response_id` 的边界。
- 所有**没有** `response_id` 的内容都是不可见的：主机守护进程控制帧、客户端 REST/SSE 控制流量、会话列表更新、原生策略 HTTP 钩子以及所有数据库查询。
- `HTTPXClientInstrumentor` 是已声明的依赖项，但**从未接入**。
- `FastAPIInstrumentor` 默认被禁用。
- `get_traceparent_env()`（唯一的真正的 OTel 子进程传播辅助函数）是**死代码**——零调用点。
- 没有 SQLAlchemy 插桩。

本设计用**标准的 OpenTelemetry 上下文传播**取代了“处处推导相同 ID”的约定：在每个发送点注入 W3C `traceparent`，在每个接收点提取它。确定性的 `response_id → trace_id` 推导仅保留作为**根 trace ID 种子**，以便操作员仍然可以通过响应 ID 查找 trace——但跨边界的连续性来自真实的传播。

---

## 2. 目标 / 非目标

### 目标

- 一个 `trace_id` 在**每个**组件间边界端到端流动，使得单个用户操作呈现为一个连接整个所触及组件的单一 trace。
- 仅使用**官方的 `opentelemetry-*` 客户端**和 W3C Trace Context 标准。不使用定制的传播方案。
- 一个**可在本地运行**的追踪后端，用于开发和测试，可通过标准 OTLP 环境变量替换为生产后端。
- 每个边界 span 记录方向、消息/操作类型、大小、延迟、状态，以及（在标志后面）负载内容。

### 非目标

- Agent 行为的质量/评估评分（OTel 捕获结构，而非正确性）。
- 替换持久的对话/事件存储。用于转录重建的持久追加式事件日志是补充性的，并单独跟踪（参见 §9）。
- 日志聚合重新设计。我们将 Python `logging` 桥接到 OTel，以便日志携带 `trace_id`/`span_id`（已在 `telemetry.py` 中实现），但日志管道本身不在范围内。

---

## 3. 选定的后端：Jaeger all-in-one（本地），OTLP 无处不在

**主要的本地/测试后端：Jaeger `all-in-one`。**

理由：

- **单容器，零配置。** 一个镜像即可运行收集器、存储（内存中）和查询 UI。
- **标准端口上的原生 OTLP 摄取**——gRPC `4317` 和 HTTP `4318`——因此应用程序仅通过标准 `OTEL_EXPORTER_OTLP_*` 环境变量进行配置，我们的代码中没有任何 Jaeger 特定的内容。
- **内置 trace UI**，位于 `:16686`，提供服务依赖和 span 瀑布视图——非常适合验证 trace 是否真正跨越 daemon → server → runner → harness。
- **可丢弃。** 内存存储意味着每次重启都会有一个全新的、干净的状态，这正是本地迭代和集成测试所需要的。

```bash
# 用于开发 + 测试的本地后端
docker run --rm --name jaeger \
  -p 16686:16686 \   # Jaeger UI
  -p 4317:4317 \     # OTLP gRPC
  -p 4318:4318 \     # OTLP HTTP
  jaegertracing/all-in-one:latest
# Trace UI: http://localhost:16686
```

**生产环境 / 更大规模（后续）：** 相同的 OTLP 导出指向 **Grafana Tempo**（追踪），与 Loki（日志）和 Prometheus（指标）一起构成统一的技术栈，或任何兼容 OTLP 的供应商。由于我们标准化在 OTLP 上，**交换后端时无需更改任何应用程序代码**——只需更改 `OTEL_EXPORTER_OTLP_ENDPOINT`。

> 考虑过的后端及其未选原因（针对本地场景）：Grafana Tempo + Grafana（对于笔记本电脑来说组件过多）、Arize Phoenix / Langfuse / MLflow（面向 LLM 评估，而非通用分布式系统追踪）、SaaS（Datadog/Honeycomb；非本地）。Jaeger all-in-one 是能提供真实瀑布 UI 的最简单方案。

---

## 4. 官方 OpenTelemetry 客户端

所有插桩都使用上游 OpenTelemetry 包——没有自定义传播代码。

| 包 | 用途 | 仓库中的状态 |
|---|---|---|
| `opentelemetry-sdk` | TracerProvider、span 处理器、资源 | 传递依赖（存在） |
| `opentelemetry-exporter-otlp-proto-grpc` | OTLP/gRPC span+metric+log 导出 | 已声明 |
| `opentelemetry-exporter-otlp-proto-http` | OTLP/HTTP 导出（备用协议） | 已声明 |
| `opentelemetry-instrumentation-fastapi` | 服务端 HTTP span + `traceparent` 提取 | 已声明，默认禁用 |
| `opentelemetry-instrumentation-httpx` | 客户端 HTTP span + `traceparent` 注入 | **已声明，未接入** |
| `opentelemetry-instrumentation-sqlalchemy` | 数据库查询 spans | **缺失 — 添加** |
| `opentelemetry-distro` | `opentelemetry-instrument` 零代码代理（仅开发探测） | 已声明 |

对于非 HTTP 边界，直接使用官方 API 进行传播：

- `opentelemetry.propagate`（`inject` / `extract`）配合默认的全局 `TraceContextTextMapPropagator`（W3C `traceparent`/`tracestate`）。
- `opentelemetry.trace` 用于在自动插桩无法看到的瓶颈点（websocket 消息帧）创建手动 spans。
- `opentelemetry.context` `attach` / `detach` 使提取的远程上下文成为接收端的活动上下文。

> 全局传播器默认为 W3C Trace Context；本设计依赖该默认值，不注册自定义传播器。

---

## 5. 传播模型

### 5.1 原则

在数据跨越进程或网络边缘的**每个**边界：

1. 在发送端将当前 trace context **注入**到出站载体中。
2. 在接收端**提取**它并 `attach`，以便在那里创建的 spans 嵌套在调用者的 trace 下。

载体因传输而异，但 API 是统一的（`inject(carrier)` / `extract(carrier)`）。

### 5.2 根 trace ID 种子（保留）

对于拥有 `response_id` 的请求根，**根 span 的** trace ID 仍然从响应 ID 确定性种子化（`trace_id_from_response_id`，`telemetry.py:271`），以便操作员无需查找表即可从响应 ID 跳转到其 trace。这纯粹是一个根 ID 约定；**所有下游连续性来自 W3C 传播**，而非重新推导。没有 `response_id` 的边界（主机控制帧、会话列表更新）只需获得一个正常生成的 trace ID 并进行传播。

### 5.3 五种传输技术

| 传输 | 技术 | 载体 |
|---|---|---|
| HTTP（REST、SSE 握手、策略钩子） | 自动：FastAPI 提取 + HTTPX 注入 | HTTP 头 |
| WS 反向隧道（runner ↔ server） | 自动——头信息原样转发（`transport.py:149`）；HTTPX/FastAPI 完成工作 | 在 `request` 帧中隧道传输的 HTTP 头 |
| WS 控制帧（主机隧道、会话更新） | **手动** 将 `inject`/`extract` 注入 JSON 信封 | 帧上的新 `traceparent` 字段 |
| 子进程（通过 UDS 的 harness/executor） | 通过隧道 HTTP 头自动；可选恢复 `get_traceparent_env()` | HTTP 头 / 环境变量 |
| 数据库（SQLAlchemy） | 自动：`SQLAlchemyInstrumentor`（汇点，无需传播） | 不适用 |

---

## 6. 各边界插桩规范

按请求中命名的组件：**主机守护进程、运行器（测试框架）、Web UI、TUI、服务器、策略服务器、服务器数据库。** 下面的瓶颈点来自代码库图谱。

### 6.1 Web UI ↔ 服务器

- **REST 命令**（`POST /v1/sessions/{id}/events`、会话 CRUD、`/v1/me`、`/v1/info`）：服务端 `FastAPIInstrumentor` 提取传入的 `traceparent`；浏览器 `fetch` 通过 OTel Web SDK 设置它（或者，最低限度，服务器启动根 trace，响应携带 trace ID 返回以供客户端关联）。
- **SSE 聊天流**（`GET /v1/sessions/{id}/stream`）：HTTP 握手由 FastAPI 追踪。每个流式事件在 `_format_sse`（`sessions.py:1754`）中用活动的 `trace_id` 进行注释，以便客户端将 UI 块与 trace 关联起来。
- **浏览器端传播（已实现）：** `web/src/lib/telemetry.ts`（`initBrowserTelemetry`，在 `main.tsx` 中首先调用）初始化 OpenTelemetry **Web SDK** 并注册 `@opentelemetry/instrumentation-fetch` 和 `-xml-http-request`，以便每个 `fetch`/SSE 调用都携带浏览器根 `traceparent`。因此，trace 始于用户在浏览器中的点击，而非服务器。它是**按配置选择加入的**——仅在设置 `VITE_OTEL_EXPORTER_OTLP_ENDPOINT` 时激活（镜像服务器的“配置了后端即开启”规则）；否则它是一个零开销的空操作。浏览器通过 OTLP/HTTP 导出到 `${endpoint}/v1/traces`。服务名称 `omni-web`（可通过 `VITE_OTEL_SERVICE_NAME` 覆盖）。**CORS：** Omnigent 是同源部署——服务器从一个源提供 SPA 和 API（开发中 vite 代理），并且**没有 `CORSMiddleware`**——因此 `traceparent` 无需服务器更改即可传播到同源 API 调用。`propagateTraceHeaderCorsUrls` 限定在应用自身的源，以便显式附加头信息，并且永远不会泄漏到无关的第三方请求；未来添加 CORS 的跨源/嵌入式部署必须将 `traceparent`/`tracestate` 添加到其允许的请求头中。
- **会话更新 WebSocket**（`/v1/sessions/updates`）：**手动**。在 `_send(frame)`（`sessions.py:14076`）中注入；在 `_reader()` 循环（`sessions.py:14117`）中提取。向信封添加 `traceparent` 字段（`{"type": "...", "traceparent": "..."}`）。
- **终端附加 WebSocket**：在处理器 `terminal_attach.py:130` 处提取，在 `_shuttle_ws_frames`（`terminal_attach.py:324`）中注入。

### 6.2 TUI ↔ 服务器

- 通过 `OmnigentClient` 的单个 `httpx.AsyncClient`（`_client.py:89`）进行 REST + SSE。接入 `HTTPXClientInstrumentor` 会在每次出站调用时自动注入 `traceparent`——一行代码，覆盖整个 TUI 边界。

### 6.3 运行器（测试框架） ↔ 服务器

- **WS 反向隧道**（服务器端 `runner_tunnel.py:146`；客户端 `ws_tunnel/serve.py:230`）。隧道**原样转发 HTTP 头**（`transport.py:149`），因此一旦服务器的出站 httpx 调用携带注入的 `traceparent`，并且**服务器应用和运行器 ASGI 应用都**经过 FastAPI 插桩，trace 就会**无需更改信封**地穿过隧道。确认 `instrument_fastapi_app` 在运行器应用上运行，而不仅仅是在服务器上（`app.py:1254`）。
- **Harness/executor 子进程**（通过 Unix 套接字的 HTTP，`process_manager.py:966`）：由相同的隧道头传播覆盖；现有的 `trace_context_for_response`（`_executor_adapter.py:398`）仍然是后备方案。一旦 HTTP 传播正常工作，恢复 `get_traceparent_env()`（`telemetry.py:426`）是可选的。

### 6.4 主机守护进程 ↔ 服务器

- **WS、JSON 控制帧**（`host/frames.py`），*非* HTTP——自动插桩无法看到这些。**手动**：向帧信封添加 `traceparent` 字段；在发送时于 `_serve_frames`（`connect.py:1432`）中注入，在接收时于 `_receive_loop`（`host_tunnel.py:312`）中提取，并为每个 `HostFrameKind`（`host.launch_runner`、`host.stop_runner`、`host.runner_exited`、文件系统操作）启动一个 span。现有的每请求 `request_id` 成为 span 属性。
- **主机 → 运行器生成**：通过生成时的环境变量单向传递（`connect.py:391`）。**仅当**生成时有活动的 span，才将 `TRACEPARENT` 添加到生成环境允许列表（`connect.py:313`）；否则运行器将根植自己的 trace（启动是守护进程控制操作，不是用户请求的一部分）。

### 6.5 策略“服务器”

- **没有独立的策略进程。** 默认执行是进程内的 Python 调用（`policies/engine.py:42`）→ 将每次评估包装在带有决策/原因属性的 `policy.evaluate` span 中。
- **原生 harness HTTP 钩子**（`POST /v1/sessions/{id}/policies/evaluate`，`sessions.py:15438`；客户端 `native_policy_hook.py`）：一旦两者都接入，FastAPI 提取 + HTTPX 注入即可免费覆盖。

### 6.6 服务器 ↔ 数据库

- **同步 SQLAlchemy**（sqlite / psycopg，包装在 `asyncio.to_thread` 中）；引擎在 `db/utils.py` 中构建（`get_or_create_engine`，`:292`；`_create_engine`，`:198`）。
- 添加 `opentelemetry-instrumentation-sqlalchemy` 并在 `db/utils.py` 中创建每个引擎时调用 `SQLAlchemyInstrumentor().instrument(engine=engine)`。每个查询都成为活动请求 trace 下的子 span。

---

## 7. SDK / 提供程序设置

基于现有的 `omnigent/runtime/telemetry.py` `init()` 构建；它已经建立了**统一的全局 `TracerProvider`**，在 MLflow 和原始 OTel 之间共享（`MLFLOW_USE_DEFAULT_TRACER_PROVIDER=false`），并在设置 `OTEL_EXPORTER_OTLP_ENDPOINT` 时启用 OTLP 导出。更改：

1. **在 `init()` 中接入缺失的插桩器**（幂等，有保护）：
   - `HTTPXClientInstrumentor().instrument()`
   - `SQLAlchemyInstrumentor().instrument(engine=...)` 在每个引擎构建点。
2. **默认启用 `FastAPIInstrumentor`**，适用于服务器和运行器应用（目前由 `OMNIGENT_OTEL_FASTAPI_INSTRUMENTATION` 控制；`telemetry.py:135` 中的远程父 span 补丁已经处理了 MLflow 的原始 span 边缘情况）。
3. **每个组件的 `service.name`** 通过 `OTEL_SERVICE_NAME`（或在 `init()` 中设置的资源属性），以便 Jaeger 显示不同的服务：`omni-host`、`omni-server`、`omni-runner`、`omni-harness`、`omni-tui`。这是使服务依赖图清晰可读的关键。
4. **手动传播辅助函数**（`opentelemetry.propagate` 的轻量封装），用于两个控制帧 websocket，位于 `telemetry.py` 中：
   - `inject_into_frame(frame: dict) -> dict`
   - `extract_from_frame(frame: dict) -> Context`

`init()` 已经在每个进程入口点运行（`cli.py:3079`、`runner/_entry.py:889`、`harnesses/_runner.py:364`），因此每个进程都统一获得一个提供程序——不依赖 `opentelemetry-instrument` 包装器（它只包装单个进程，并且会与此程序化设置冲突；保留用于一次性本地探测）。

---

## 8. 配置

所有标准 OpenTelemetry 环境变量；代码中没有后端特定的内容。

| 变量 | 开发值 | 效果 |
|---|---|---|
| `OMNIGENT_TELEMETRY_ENABLED` | `true` | **主选择开关；默认关闭。** 当未设置/为 false 时，`init()` 是空操作，不安装任何插桩器——零遥测成本。以下任何行生效的前提条件。 |
| `OTEL_EXPORTER_OTLP_ENDPOINT` | `http://localhost:4317` | 选择加入后，启用
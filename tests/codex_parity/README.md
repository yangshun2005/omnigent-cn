# Codex 一致性测试

该测试套件通过运行我们所关心的真实边界来验证 Omnigent 的 Codex 集成：

```text
Omnigent CodexExecutor
  -> 真实的 codex app-server 进程
  -> 模拟的 OpenAI Responses API
```

关键的选择在于，测试不会模拟 Omnigent 到 Codex 的 API。它们会启动一个真实的 Codex CLI，并且只替换上游模型端点。这意味着测试覆盖了 Codex app-server 的 JSON-RPC 行为、Codex 请求序列化、重试通知、流式通知以及动态工具往返调用。

## 架构

```text
pytest
  |
  | 启动
  v
Rust sidecar: tests/codex_parity/sidecar
  |
  | 使用上游 Codex 测试辅助 crate
  v
core_test_support::responses / WireMock
  ^
  | /v1/responses
  |
真实的 codex app-server
  ^
  | JSON-RPC app-server 协议
  |
Omnigent CodexExecutor
```

使用 Rust sidecar 是因为 Codex 的模拟 Responses API 辅助工具是公共 Codex 仓库中的 Rust 测试支持代码。为了避免在 Python 中重新实现该模拟，sidecar 通过 Cargo 直接引入上游测试支持 crate：

```text
core_test_support = { git = "https://github.com/openai/codex.git", rev = "..." }
```

这样可以确保模拟的 Responses 线上格式与 Codex 上游保持一致。Pytest 仍然负责测试场景和断言；sidecar 仅负责启动 WireMock、提供排队的 SSE 夹具，并报告捕获到的请求。

修订版本固定在 `tests/codex_parity/sidecar/Cargo.toml` 中，这样一致性测试框架无需依赖检入的 Codex 子模块即可复现。更新上游夹具实现就是一次普通的 Cargo 依赖升级：修改 Codex 的 `rev`，刷新 `Cargo.lock`，然后运行一致性测试。

## 夹具流程

每个测试都会向 sidecar 传递一个模型响应列表：

```python
sidecar = codex_responses_sidecar(
    [
        [
            ev_response_created("resp-1"),
            ev_assistant_message("msg-1", "hello"),
            ev_completed("resp-1"),
        ]
    ]
)
```

每个内部列表对应一个 SSE 响应体。Codex 每次 `POST /v1/responses` 请求消耗一个响应体。多轮场景会排队多个内部列表，例如在 Omnigent 返回工具结果后，先进行动态工具调用，再返回助手的最终答案。

sidecar 会打印一行包含 `base_url` 的 JSON `ready` 行。pytest 夹具通过现有的网关覆盖路径将该 URL 传递给 `CodexExecutor`，这样 Codex 就会将模型流量发送到 sidecar 而不是 OpenAI。

每轮结束后，pytest 通过一个小的 JSONL 标准输入/标准输出协议向 sidecar 请求捕获到的请求：

```json
{"op": "requests", "min": 1, "timeout_ms": 5000}
```

响应中包含对一致性断言有用的稳定字段：请求路径、选定的请求头和 JSON 请求体。

## 覆盖范围

`test_codex_executor_parity.py` 覆盖了执行器可观察的回合行为：

- `sdk/python/tests/test_app_server_run.py`
  - 模拟 Responses 请求路径/模型/输入
  - 跨越 app-server 边界的显式 token 用量
  - 最后一个未知阶段消息的选择
  - 最终答案阶段的优先级
  - 仅评论的输出不会成为最终响应
  - 失败的 Responses 事件作为回合错误呈现
- `sdk/python/tests/test_app_server_streaming.py`
  - 文本增量路由和完成回合的响应
- 来自 `codex-rs/core/tests/suite/*` 的选定请求路由行为
  - 通过真实 Codex app-server 的动态工具调用/结果往返

`test_codex_goal.py` 覆盖了 Omnigent 所依赖的 Codex 目标契约：

- 上游 app-server 目标操作
  - `thread/goal/set` + `thread/goal/get` + `thread/goal/clear` 往返
  - 通过 `thread/goal/set` 仅状态更新实现暂停/恢复
  - 显式 `tokenBudget: null` 保留
  - 幂等的 `thread/goal/clear`
  - 设置相同目标时保留 `budgetLimited`
  - 持久化的 `blocked` 和 `usageLimited` 目标状态
- Omnigent AP 目标路由
  - `PUT /v1/sessions/{id}/codex_goal` 转发目标、预算和模式
  - `PATCH /v1/sessions/{id}/codex_goal/status` 转发暂停/恢复
  - Codex 拥有的终态被拒绝作为用户可写输入
  - 运行器返回的 Codex 拥有的终态被保留
  - API 形态的未命中返回 JSON 404 而不是 SPA 外壳

这对于 Omnigent 拥有的目标表面来说已经足够全面，因为它同时覆盖了集成的两侧：我们依赖的每个目标状态转换都通过真实的 Codex app-server JSON-RPC 进行，以及我们暴露的每个浏览器控件都通过 Omnigent 的公共 HTTP 路由映射进行。它有意不复制 Codex TUI 的斜杠菜单/状态渲染测试；Omnigent 不嵌入该 TUI 路径。它也不会重复 Codex 内部的目标扩展记账测试，除非 app-server 结果是 Omnigent 公共契约的一部分。

目前尚未覆盖的内容：上游仅 SDK 的 app-server 测试，涉及生命周期、登录、审批、引导/中断、本地/远程图像输入以及技能输入。这些 API 目前没有直接的 Omnigent `CodexExecutor` 表面，因此它们需要执行器层面的对应物或单独的 SDK 兼容性测试框架，才能进行一对一的等价性测试。

## 从 Codex 上游更新

上游 Codex 夹具依赖固定在 `tests/codex_parity/sidecar/Cargo.toml` 中：

```toml
core_test_support = { git = "https://github.com/openai/codex.git", rev = "..." }
```

刷新测试框架的步骤：

1. 将该 `rev` 更新为您要验证的 Codex 提交。
2. 通过构建或测试 sidecar 刷新 `tests/codex_parity/sidecar/Cargo.lock`。
3. 检查 Cargo 的 git 缓存中固定的 Codex 检出，通常位于 `~/.cargo/git/checkouts/codex-*/<rev>/`。
4. 将以下上游文件与本地一致性文件进行比较：
   - `sdk/python/tests/test_app_server_run.py`
   - `sdk/python/tests/test_app_server_streaming.py`
   - `sdk/python/tests/test_app_server_goal_operations.py`
   - `sdk/python/tests/test_client_rpc_methods.py`
   - `codex-rs/app-server/tests/suite/v2/thread_resume.rs`
   - `codex-rs/ext/goal/tests/goal_extension_backend.rs`
   - `codex-rs/prompts/src/goals_tests.rs`
5. 将新的 app-server 公共契约目标用例移植到 `tests/codex_parity/test_codex_goal.py`。除非 Omnigent 开始暴露 TUI 路径，否则将仅 TUI 的用例归类为有意排除。
6. 先运行聚焦的目标文件，然后运行完整的一致性测试套件：

```bash
pytest tests/codex_parity/test_codex_goal.py \
  --codex-parity \
  --codex-bin "$(which codex)" \
  -q

pytest tests/codex_parity \
  --codex-parity \
  --codex-bin "$(which codex)" \
  -q
```

## 运行

针对 `PATH` 上的 Codex CLI 运行：

```bash
pytest tests/codex_parity --codex-parity -v
```

针对一个显式二进制文件运行：

```bash
pytest tests/codex_parity --codex-parity --codex-bin "$(which codex)" -v
```

比较多个 Codex 版本：

```bash
pytest tests/codex_parity \
  --codex-parity \
  --codex-bin /path/to/codex-old \
  --codex-bin /path/to/codex-new \
  -v
```

您也可以将 `CODEX_TEST_BINS` 设置为一个由 `os.pathsep` 分隔的列表。

在 Databricks 环境中，同步 Python 测试环境时请使用内部 PyPI 代理：

```bash
uv --no-config run --frozen \
  --default-index https://pypi-proxy.cloud.databricks.com/simple/ \
  --group test \
  pytest tests/codex_parity --codex-parity --codex-bin "$(which codex)" -q
```

## 为什么采用这种形态

模拟 Omnigent 到 Codex 的 API 只能测试我们对 Codex app-server 协议的假设。而本测试套件通过运行实际的 CLI/app-server 实现，让 Codex 来定义该契约。只有最后的网络跳转被模拟，这既为我们提供了稳定、确定性的测试，同时仍然能够捕获 Omnigent 与 Codex 之间的协议漂移。
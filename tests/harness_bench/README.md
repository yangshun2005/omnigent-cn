# 测试台架（Harness test bench）

一个可插拔的一致性测试套件，用于探测测试台架（harness）行为，并将观察到的结果与能力模型进行比对，以发现偏差。设计与原理说明：[`docs/harness-bench-design.md`](../../docs/harness-bench-design.md)。

## 运行

```bash
# 列出官方测试台架（名称、解析后的传输方式、模型）。
python -m tests.harness_bench --list

# 强制仅使用声明矩阵：无需交互轮次，也无需凭据。
python -m tests.harness_bench --no-live

# 探测单个测试台架。凭据解析方式与 `omni run` 相同。
python -m tests.harness_bench --harness codex

# 仅运行推理（及其自动的 Basic turn 前置条件）维度。
python -m tests.harness_bench --harness codex --dimension reasoning

# 将某个测试台架固定到本次运行的特定模型。
python -m tests.harness_bench --harness codex=system.ai.gpt-5-6-sol

# 在多次测试台架运行中混合使用自定义和默认模型。
python -m tests.harness_bench \
  --harness codex=system.ai.gpt-5-6-sol \
  --harness claude-sdk

# 覆盖已配置/环境中的 Databricks 配置文件。
python -m tests.harness_bench --harness codex --profile my-profile

# 使用实时表格并发探测多个测试台架。
python -m tests.harness_bench --jobs 4 --rich
```

如果不带 `--live` 或 `--no-live` 参数，CLI 会在网关凭据可解析时进行实时运行，否则将离线渲染声明矩阵。凭据解析遵循 `omni run` 的方式：保留现有的环境 `OPENAI_*` 路由；否则，`--profile` 会覆盖已配置的配置文件。非零退出码表示至少发现一个 `DRIFT` 单元格。

### 标志

- `--live` / `--no-live` —— 强制进行实时探测或仅使用声明矩阵。`--live` 需要可解析的网关凭据。
- `--profile NAME` —— 可选的 Databricks 配置文件覆盖；当配置或环境 `OPENAI_*` 已提供凭据时，此参数非必需。
- `--harness NAME[=MODEL]` —— 探测单个测试台架（可重复），可选地替换该测试台架配置文件中本次运行的模型。`NAME` 接受官方名称或 `module:attr` / `module.ATTR` 形式的社区 `BenchProfile`。省略 `=MODEL` 则保留配置文件默认值。这是测试模型池环境变量的简单替代方案。默认运行所有官方测试台架。
- `--dimension NAME[,NAME...]` —— 仅运行选定的维度。可重复使用该标志或传递逗号分隔的列表。名称使用 `--list-dimensions` 显示的标识符；`basic_turn` 会自动添加作为可执行性前置条件。
- `--list-dimensions` —— 列出维度标识符、显示标题和优先级。
- `--fast` —— 在 `sdk-inproc` 上运行 SDK 测试台架，而非默认的 `full-server`。这会跳过服务器启动，但策略 ALLOW/ASK/DENY 不可观察，工具/成本判定仅限于包装器转发的内容。对原生测试台架无效，且与 `--transport` 互斥。
- `--transport NAME` —— 强制使用 `sdk-inproc`、`full-server` 或 `native-tui`，覆盖测试台架系列的默认值。
- `--jobs N` / `-j N` —— 最多并发运行 N 个测试台架（默认 1）。单个测试台架内的探测保持顺序执行，报告顺序稳定。
- `--rich` / `--no-rich` —— 强制启用或禁用实时进度表格。自动模式下，在 TTY 上使用 Rich，否则使用纯文本逐行输出。
- `--report PATH` —— 同时写入最终矩阵。格式遵循 `--json` 或 `--markdown`，然后是文件扩展名。

### 输出格式

- 默认：对齐的终端表格，并为每个不支持的单元格提供 Notes。通过管道传输或使用 `--no-color` 时自动禁用颜色。
- `--markdown`：适用于文档和 Pull Request 的 GitHub 风格表格。
- `--json`：适用于比较运行或重新生成文档的机器可读输出。

每行包含实际运行的传输方式，例如 `claude-sdk [full-server]` 或 `kimi-native [native]`。在 `--rich` 模式下，实时表格渲染到 stderr；stdout 报告避免重复打印网格，但重定向的输出保持自包含。

## 传输方式选择

配置文件的 `transport` 是测试台架系列标记。解析后的驱动程序为：

- **SDK 系列：** 默认使用 `full-server`。这通过真实的服务器和运行器运行，并观察服务器分发的工具以及固定的 ALLOW/ASK/DENY 策略行为。`--fast` 选择更便宜的包装直连 `sdk-inproc` 驱动程序。
- **原生系列：** `native-tui`，通过服务器会话 API 在运行器拥有的 tmux 窗格中驱动常驻供应商 CLI。
- 当驱动程序支持所选测试台架时，`--transport NAME` 会覆盖系列默认值。

## 维度

| 探测项 | 验证内容 | 优先级 |
| --- | --- | --- |
| **Basic turn** | 一个交互轮次完成并返回助手文本。 | P0 |
| **Fork replay** | 克隆的会话复制源历史记录，并能在其第一轮中使用该历史。 | P1 |
| **Streaming** | 发出多个输出文本增量；重复的单一增量为 `PARTIAL`。 | P0 |
| **Reasoning** | 高努力轮次转发推理增量或持久化推理项；没有观察结果为 `SKIPPED`，因为模型可能仍不产生任何推理。 | P1 |
| **Tool calling** | 工具调用被呈现，并且在其结果返回后轮次关闭。 | P0 |
| **Omnigent MCP** | 原生测试台架通过其生成的 `omnigent` MCP 服务器调用只读的 `sys_session_list` 中继工具。 | P1 |
| **Policy DENY** | 工具调用策略阻止该调用。 | P0 |
| **Policy ALLOW** | 在附加显式允许策略的情况下，工具调用继续进行。 | P1 |
| **Policy ASK** | 询问策略引发审批请求。 | P1 |
| **Model override** | 测试台架接受并使用请求的模型完成运行。 | P0 |
| **Cost tracking** | 完成的轮次报告定价成本（`SUPPORTED`）或仅报告令牌数（`PARTIAL`）。 | P1 |
| **Interrupt** | 运行中的轮次在中断后停止。 | P0 |

判定结果为 `SUPPORTED`（`✓`）、`PARTIAL`（`~`）、`UNSUPPORTED`（`✗`）、`NOT_APPLICABLE`（`—`）、`UNKNOWN`（`?`）、`SKIPPED`（`·`）和 `DRIFT`（`!!`）。跳过表示测试台架无法在该环境或传输方式下测量该行为；这并不声称测试台架缺乏该能力。

### 按传输方式的覆盖范围

| 维度 | `full-server` | `native-tui` | `sdk-inproc`（`--fast`） |
| --- | --- | --- | --- |
| Basic turn、Streaming、Reasoning、Model override、Interrupt | 通过服务器 + 运行器的端到端 | 通过服务器 + 运行器 + 供应商 CLI 的端到端 | 仅包装边界 |
| Fork replay | 通过服务器 + 运行器进行克隆 + 复制历史重放 | 通过服务器 + 运行器 + 供应商 CLI 进行克隆 + 复制历史重放 | 不可观察 |
| Tool calling | 服务器分发的内置工具 | 供应商工具镜像为会话项 | 请求级包装工具 |
| Omnigent MCP | 不适用 | 供应商支持时生成的 `omnigent` MCP 中继 | 不适用 |
| Policy DENY | 代理规范中的固定策略 | 会话 CEL 策略 + 原生策略钩子 | 不可观察 |
| Policy ALLOW / ASK | 固定策略；ASK 观察并解决审批请求 | 临时会话 CEL 策略；ASK 观察并解决审批请求 | 不可观察 |
| Cost tracking | 会话快照 | 供应商转发使用情况时的会话快照 | 转发时完成响应的使用情况 |

该测试台架是服务器 API 的无头客户端。它验证 Web 应用程序消费的契约，而非浏览器渲染；UI 呈现属于 `tests/e2e_ui/`。

## 布局

| 文件 | 作用 |
| --- | --- |
| `verdict.py` | 判定、优先级、探测结果和偏差协调 |
| `profile.py` | `BenchProfile` 和配置文件名称解析 |
| `manifest.py` | 从能力注册表和 e2e 探测元数据派生的官方配置文件 |
| `transport.py` | 驱动程序协议、注册表和传输方式解析 |
| `driver.py` | `SdkInprocDriver`、共享的 `TurnResult` 和使用情况辅助函数 |
| `full_server.py` | 共享的服务器/运行器生命周期以及代理/会话注册 |
| `full_server_driver.py` | 全服务器探测实现和共享轮询 |
| `native_tui_driver.py` | 原生供应商 CLI 配置和原生探测实现 |
| `session_items.py` | 会话项信封形状的共享解析 |
| `runtime_env.py` | 与正常运行时行为共享的凭据/配置解析 |
| `probes/` | 每个维度一个模块；`ALL_PROBES` 定义显示和运行顺序 |
| `events.py` / `richreport.py` | 结构化进度事件和可选的 Rich 渲染 |
| `bench.py` | 编排、并发、前置条件处理和共享服务器接线 |
| `report.py` | 终端、Markdown 和 JSON 渲染器 |

可复用的生产辅助函数位于 `omnigent.config` 和现有的运行时工具模块中，而不是在测试台架中重复实现。

## 扩展测试台架

### 添加测试台架

- **官方 SDK：** 正常注册测试台架；基础探测元数据和能力会流入清单，无需新的驱动程序。
- **原生：** 每个标记为 `NATIVE_TUI` 的测试台架都会自动派生；`native_vendor()` 从能力中派生其启动元数据。
- **社区：** 提供 `BenchProfile`，并使用 `--harness mypkg.harness:PROFILE` 选择它。

社区原生测试台架会被测试台架识别，但服务器仍需要预置的原生 UI 代理。基于注册表的原生代理预置仍是一个开放的平台事项。

### 添加维度

在 `probes/` 下添加 `CapabilityProbe`，在 `probes/__init__.py:ALL_PROBES` 中注册它，向驱动程序协议添加语义方法，并将其 `HarnessCapabilities` 声明映射到预期判定。可选能力值在测试台架做出明确声明之前保持 `UNKNOWN`。将特定于传输方式的机制保留在驱动程序中，以便探测保持与测试台架无关。

## 当前差距

- 服务器中的原生代理预置仍是硬编码的，而非由测试台架注册表驱动，这限制了社区原生端到端执行。
- 某些原生测试台架需要供应商登录/提供商设置，测试台架无法配置这些设置，因此会干净地跳过。
- 转向（Steering）、实时队列、恢复、图像和压缩尚没有探测项。
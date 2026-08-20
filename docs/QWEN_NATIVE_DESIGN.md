# `native-qwen` — 设计提案

一个终端原生的 Qwen Code 工具（`harness: qwen-native`，别名 `native-qwen`），它将**实时交互式 `qwen` TUI** 嵌入到 Omnigent Web UI 中，而不是像现有的 `qwen` harness 那样将 `qwen --acp` 作为管道化的请求/响应子进程来驱动（参见 [QWEN_FOLLOWUPS.md](./QWEN_FOLLOWUPS.md)）。

这是后续文档中的高优先级“原生 TUI 变体”事项。

## 核心洞察

与 goose / cursor / claude-native（它们只能通过 `tmux send-keys` 向窗格发送按键并抓取其输出）不同，`qwen` 内置了**远程控制协议**。已针对 `qwen` v0.18.1（`cli.js` 中的 `RemoteInputWatcher` + 双输出）验证：

- **入站** — `--input-file <path>`：qwen 会 `watchFile` 该路径并解析追加的 JSONL 命令。
- **出站** — `--json-file <path>` / `--json-fd <n>`：结构化 JSON 事件在 TUI 正常渲染的同时流出。

这使得 Omnigent 能够原子性地注入对话轮次，并恢复其他原生 harness 交给供应商的两项能力：**每个工具的使用权限门控**和**令牌/用量跟踪**。

## 协议接口（已从二进制验证）

```jsonc
// us → qwen   (向 --input-file 追加一行)
{"type":"submit","text":"<用户消息>"}
{"type":"confirmation_response","request_id":"<id>","allowed":true|false}

// qwen → us   (向 --json-file / --json-fd 输出行)
{"type":"control_request",
 "request":{"subtype":"can_use_tool","tool_name":"...","tool_use_id":"...",
            "input":{...},"blocked_path":null},
 "request_id":"<id>"}
// ...以及 assistant / tool / result / usage 流式 JSON 事件
```

相关启动参数：`-m/--model`、`--openai-api-key`、`--openai-base-url`、`--system-prompt` / `--append-system-prompt`、`--approval-mode`、`-c/--continue`、`-r/--resume`、`--include-partial-messages`。

## 架构：混合模式 — tmux 窗格用于*显示*，文件用于*控制*

Web UI 为原生 harness 嵌入了一个终端窗格（`UI_MODE=terminal`），因此 `qwen` 仍然运行在 runner 拥有的 **tmux 窗格**中，纯粹是为了让用户看到实时的 TUI。但消息注入和事件捕获通过**文件**进行，而非 `send-keys`。唯一的例外是**中断**：输入文件监视器只接受 `submit` 和 `confirmation_response`，因此 Stop 会向窗格发送 `Escape`。

```mermaid
flowchart TD
    subgraph CLI["omnigent qwen (CLI 包装器)"]
      W[qwen_native.py<br/>守护进程绑定 · 终端就绪轮询 · tmux 附加]
    end

    subgraph Runner["Omnigent Runner"]
      AC["_auto_create_qwen_terminal<br/>(runner/app.py)"]
      BR["qwen_native_bridge.py<br/>写入 tmux.json + IN/OUT 路径"]
      FW["qwen_native_forwarder.py<br/>跟踪 --json-file"]
      POL["TOOL_CALL 策略<br/>+ 人工引导<br/>(复用 ACP _decide_permission)"]
    end

    subgraph Harness["qwen-native harness 进程"]
      EX["QwenNativeExecutor.run_turn()<br/>supports_streaming=False<br/>supports_live_message_queue=True"]
    end

    subgraph Term["tmux 窗格 (嵌入在 Web UI 中)"]
      Q["qwen TUI<br/>-m MODEL --openai-*<br/>--input-file IN --json-file OUT"]
    end

    UI["Web 聊天 UI"]

    W --> AC
    AC --> BR
    BR -->|启动| Q
    BR -. tmux.json .-> FW

    UI -->|用户轮次| EX
    EX -->|追加 {type:submit}| IN[(IN 文件)]
    IN -->|watchFile| Q

    Q -->|assistant / tool / usage 事件| OUT[(OUT 文件)]
    OUT --> FW
    FW -->|镜像对话记录| UI

    Q -->|control_request: can_use_tool| OUT
    FW -->|request_id| POL
    POL -->|allowed?| EX
    EX -->|追加 {type:confirmation_response}| IN

    UI -.->|Stop| BR
    BR -.->|Escape / kill-session| Q
```

## 轮次生命周期（时序）

```mermaid
sequenceDiagram
    participant UI as Web UI
    participant EX as QwenNativeExecutor
    participant IN as --input-file
    participant Q as qwen TUI
    participant OUT as --json-file
    participant FW as forwarder
    participant POL as 策略 + 引导

    UI->>EX: 用户轮次
    EX->>IN: {"type":"submit","text":...}
    EX-->>UI: TurnComplete(response=None)
    IN-->>Q: watchFile 拾取行
    Q->>OUT: assistant 文本块
    OUT-->>FW: tail
    FW-->>UI: 镜像对话记录

    Note over Q: 模型想要运行工具
    Q->>OUT: control_request {can_use_tool, request_id}
    OUT-->>FW: tail
    FW->>POL: 评估 tool_name + input
    POL-->>FW: 允许 / 拒绝 (DENY 拒绝；ASK → 用户)
    FW->>IN: {"type":"confirmation_response", request_id, allowed}
    IN-->>Q: watchFile 拾取行
    Q->>OUT: tool_result + assistant 继续
    OUT-->>FW: tail
    FW-->>UI: 镜像
```

## ASCII 视图（相同设计，适用于非 mermaid 渲染器）

```
                          ┌──────────────────────────┐
                          │       Web 聊天 UI         │
                          │  (嵌入 tmux 窗格)          │
                          └──────────────────────────┘
                            │  ▲           ▲      ┊ Stop
                   user turn│  │对话记录     │      ┊ 按钮
                            ▼  │           │      ▼
   ┌───────────────────────────────┐   ┌──────────────────────────────┐
   │      QwenNativeExecutor        │   │     qwen_native_forwarder     │
   │  run_turn(): 追加 "submit"      │   │   跟踪 OUT (--json-file):     │
   │  supports_streaming = False    │   │   • assistant/tool/usage →UI  │
   │  live_message_queue = True     │   │   • can_use_tool → 策略       │
   └───────────────────────────────┘   └──────────────────────────────┘
            │ 追加                          │  ▲ 允许?        ▲ tail
            │ {"type":"submit",              │  │              │
            │  "text":...}                   ▼  │              │
            │                         ┌─────────────────────┐ │
            │   ┌─────────────────────│  TOOL_CALL 策略     │ │
            │   │ 追加                │  + 人工引导          │ │
            │   │ {"type":            │  (ACP _decide_      │ │
            │   │  "confirmation_     │   permission 复用)  │ │
            │   │  response",         └─────────────────────┘ │
            │   │  request_id,allowed}                         │
            ▼   ▼                                              │
   ╔═══════════════════╗                          ╔═══════════════════╗
   ║   IN 文件          ║                          ║   OUT 文件         ║
   ║ (--input-file)    ║                          ║ (--json-file)     ║
   ╚═══════════════════╝                          ╚═══════════════════╝
            │ watchFile                                  ▲ 发出事件
            ▼                                            │
   ┌──────────────────────────────────────────────────────────────────┐
   │                    qwen TUI  (实时、交互式)                        │
   │   启动命令:  qwen -m MODEL --openai-* \                          │
   │                      --input-file IN --json-file OUT              │
   │                                                                    │
   │   • 在 tmux 窗格中正常渲染  ← 用户可以看到                          │
   │   • RemoteInputWatcher 读取 IN  • 双输出写入 OUT                   │
   └──────────────────────────────────────────────────────────────────┘
            ▲ 运行于
            │
   ┌──────────────────────────────────────────────────────────────────┐
   │   tmux 窗格 (runner 拥有)   ── Stop 时 Escape/kill-session ──┐    │
   │   由 _auto_create_qwen_terminal → qwen_native_bridge 创建     │    │
   │   bridge 写入 tmux.json (socket+target) + IN/OUT 路径         ◄────┘
   └──────────────────────────────────────────────────────────────────┘
            ▲ 由以下启动
            │
   ┌──────────────────────────────────────────────────────────────────┐
   │   omnigent qwen  (CLI 包装器, qwen_native.py)                     │
   │   守护进程绑定 · 终端就绪轮询 · 附加本地 TTY                       │
   └──────────────────────────────────────────────────────────────────┘
```

两个通道，两个目的：

- **显示** — qwen 运行在 runner 拥有的 **tmux 窗格**中，Web UI 嵌入该窗格，用户可以看到真实的 TUI 实时显示。
- **控制** — 不再使用不稳定的 `tmux send-keys`，Omnigent 向 **IN 文件**写入 JSONL，并从 **OUT 文件**读取结构化事件。

## 用户消息是否仍会显示在终端中？

**会。** 这是基于文件的设计中最需要正确理解的一点，并且已从二进制验证。qwen 将输入文件处理器连接到与键盘*相同*的函数：

```js
// qwen cli.js — RemoteInput 消费者
setSubmitFn((text) => submitQuery(text));
```

`submitQuery` 是标准的提交路径——即用户在输入框中输入并按下 Enter 时调用的路径。因此，`{"type":"submit","text":...}` 行**不是**隐藏的侧信道；qwen 会像处理键入输入一样在 TUI 对话记录中渲染它（用户消息气泡出现，然后是流式回复）。由于 Web UI 嵌入了同一个窗格，消息会**同时**显示在两个界面中，且完全一致。

与 `tmux send-keys` 的区别在于*文本到达的方式*，而不是*是否显示*：

| | `tmux send-keys` (goose/cursor) | `--input-file` (qwen-native) |
|---|---|---|
| 进入 qwen 的路径 | 模拟按键输入到输入框，然后按 Enter | qwen 直接调用 `submitQuery(text)` |
| 在 TUI 中渲染？ | 是（你可以看到它被键入） | 是（通过正常提交路径渲染） |
| 失败模式 | 粘贴/Enter 竞争、稳定检测、草稿清除 | 这些都没有——原子行追加 |

因此我们失去了按键*模拟*，但没有失去屏幕上的*显示*。

## 为什么这优于 goose-native 模式

| 能力 | goose / cursor / claude-native | **qwen-native** |
|---|---|---|
| 消息注入 | `tmux send-keys` + 稳定/粘贴提交轮询（有竞争） | 追加一行 JSONL（原子操作） |
| 对话记录 / 输出 | 抓取 tmux 窗格 | 结构化 `--json-file` 事件 |
| **工具权限门控** | **交给供应商** | **Omnigent 门控** 通过 `can_use_tool` → 策略 → `confirmation_response` |
| 令牌 / 用量 | 无 | 来自事件流的 usage 事件 |
| 模型 / 认证 / 网关 | 仅环境变量（`~/.qwen/settings.json` 可能优先） | CLI 参数（`-m`、`--openai-*`）— 优先级之争不再存在 |

## 优点与缺点

### 优点

- **无注入竞争。** 追加 JSONL 行是原子操作；我们完全跳过了 goose-native 的稳定检测、粘贴提交轮询和草稿清除——以及“消息因 Enter 被折叠到粘贴中而静默丢失”这类 bug 的整个类别。
- **结构化 I/O。** forwarder 解析真实事件（`--json-file`），而不是对抓取的窗格文本进行 diff，因此对话记录保真度、工具调用和用量是可靠的，而不是对 ANSI 进行尽力而为的正则匹配。
- **权限门控有效** — 这是最大的亮点。`can_use_tool` 控制请求让 Omnigent 运行其 TOOL_CALL 策略 + 人工引导，并通过 `confirmation_response` 应答，复用 ACP harness 的 `_decide_permission`。其他原生 harness 将此能力交给了供应商。
- **令牌 / 用量跟踪** 从事件流中免费获得。
- **清晰的模型 / 认证 / 网关。** `-m`、`--openai-api-key`、`--openai-base-url` 是显式启动参数，因此困扰 ACP 路径的 `~/.qwen/settings.json` 优先级之争（参见 QWEN_FOLLOWUPS “待办工作”）不再存在。
- **消息仍显示在终端中**（参见上文）— 与 send-keys 相比没有 UX 回退。

### 缺点 / 权衡

- **每个会话需要两个额外文件**（IN + OUT）来创建、保护（`0700`）和清理——比纯 tmux 窗格有更多的生命周期管理面。
- **中断不在协议中。** 输入文件监视器只接受 `submit` 和 `confirmation_response`，因此 Stop 仍然回退到在 tmux 窗格上发送 `Escape`（我们反正保留了 tmux 用于显示）。
- **与 qwen 的双输出 / RemoteInput 协议耦合**，这比键入按键更新且经过的测试更少。如果 qwen 更改 JSONL 模式，我们会受影响；`tmux send-keys` 不会。通过将行为固定到已验证的 v0.18.1 形态并在 CI 中进行实时冒烟测试来缓解。
- **与其他原生 harness 不同。** 期望 goose/cursor send-keys 模式的审查者会看到不同的桥接；其优势（门控 + 用量）值得记录，以便这种差异被理解为有意为之。
- **仍然需要 tmux** 用于嵌入式显示，因此我们实际上并没有摆脱 tmux 依赖——只是不再将其用作*控制*通道。

### 缓解措施

将每个缺点映射到我们如何解决它。大多数是可解决的；两个是可接受的权衡；一个是嵌入式终端 UX 固有的。

| 缺点 | 状态 | 我们如何解决 |
|---|---|---|
| 需要管理两个额外文件 | **已解决** | 复用现有的桥接目录模式（`/tmp/omnigent-<uid>/qwen-native/<hash>`，`0700`）和 runner 的会话关闭钩子（goose-native 已有停止/清理位置）。将 **OUT 设为 FIFO**（qwen 的 `--json-file` 接受 FIFO / `/dev/fd/N`），使其流式输出且不会在磁盘上增长；IN 保持为小的追加文件，在关闭时轮转/清除。 |
| 中断不在协议中 | **可接受** | 通过 tmux 窗格发送 `Escape` 是可靠的，而且我们反正保留 tmux 用于显示，因此这不会增加额外成本。可选后续：向上游提交 `interrupt` 命令到 qwen 的 `RemoteInputWatcher`，使 Stop 也完全基于文件。 |
| 与 qwen 的双输出模式耦合 | **已解决（纵深防御）** | (1) **优雅降级** — 在启动时检测 `qwen --version`/参数支持；如果旧版 qwen 没有 `--input-file`/`--json-file`，回退到 goose 风格的 `tmux send-keys` 桥接。我们支持两者；文件方式仅在可用时作为默认。(2) 防御性解析器，忽略未知事件类型（与现有 forwarders 相同）。(3) CI **冒烟测试**，启动真实二进制并断言协议形态，使破坏它的版本升级会大声失败。 |
| 与其他原生 harness 不同 | **已解决（设计）** | 定义一个小的共享原生桥接契约（`inject` / `interrupt` / `kill`），基于文件（qwen）和 send-keys（goose/cursor）桥接都实现该契约，使审查者看到一个形态、两个后端。优势（门控 + 用量）已记录，使差异被理解为有意为之。 |
| 仍需要 tmux 用于显示 | **固有** | 任何*嵌入式实时终端*都需要真实终端——这是原生 TUI 目标不可避免的。好处是：由于我们已经解析完整的 JSON 事件流，未来的**纯 Web 渲染模式**（Omnigent 无需 tmux 渲染 qwen）可以作为独立选项实现——但这明确不在本文范围内。 |

## 需要添加的文件（镜像 goose-native；桥接基于文件而非 send-keys）

| 新文件 | 角色 |
|---|---|
| `omnigent/inner/qwen_native_executor.py` | 通过输入文件 `submit`；`supports_streaming=False`，`supports_live_message_queue=True` |
| `omnigent/inner/qwen_native_harness.py` | `create_app()` 工厂 |
| `omnigent/qwen_native_bridge.py` | 输入文件追加（`submit` /
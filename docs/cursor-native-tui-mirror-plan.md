# Cursor 原生 TUI 镜像 — 需求启发计划

> **⚠️ 已废弃 — 历史记录。** 已实现的方案使用**基于转录**的检测（跟踪 cursor 聊天 `store.db` 中待处理的工具调用），而非面板抓取。当前设计请参阅 [`cursor-native-elicitation.md`](./cursor-native-elicitation.md)。
>
> 本计划的核心前提 — *“当审批待处理时，`store.db` 仅包含用户消息（决策存在于内存中）”*（参见“为何采用此方法”）— 被证明是**错误的，这是一个调查缺口而非 cursor 版本差异。** 待处理的工具调用*确实*被持久化（带有 `providerOptions.cursor.pendingToolCallStartedAtMs`），但存在于 cursor 的**二进制 protobuf 检查点帧**中，这些帧无法作为纯 JSON `blobs` 行解码 — 因此仅读取干净 JSON blob 的检查（如转发器所做）只能看到用户消息。根据经验，该标记在 2026.06.18 之前的聊天存储中就已存在（本计划的 `2026.06.19` 时代）。转录通道比面板抓取更可靠（无需提示词白名单），并提供稳定的 `toolCallId`，解决了本计划标记为“棘手部分”的去重问题。本计划保留的内容：原生门控保持权威性，不修改 bundle，使用 tmux 按键投递，故障模式良性。

**状态：** 已废弃（原为：提议）
**基线：** `origin/main`
**跟踪 Issue：** omnigent-ai/omnigent#1032（cursor 原生工具调用启发未在 Web UI 中显示）

## 目标 / 行为

**每当 cursor 的原生 TUI 显示审批提示时**，在 Omnigent 中显示一个**启发卡片**，可从 Web 端（→ 向面板发送 tmux 按键）**或**从嵌入式 TUI 直接回答（→ 卡片自动解析）。Cursor 自身的原生门控仍为事实来源 — **不使用 `--force`，不修改 JS bundle**。

故障模式按设计为良性：如果抓取失败（例如 cursor 升级更改了提示），嵌入式 TUI 提示仍可正常工作，用户可在其中批准 — 他们*那次*丢失的是*卡片*，而非*门控*。

## 当前状态（`origin/main` 上）

Cursor 原生启动器在 runner 拥有的 tmux 面板中启动 `cursor-agent` TUI，并将每个 Web UI 轮次注入该面板（`cursor_native_bridge.inject_user_message`）；转发器（`supervise_cursor_forwarder`）将 TUI 的聊天消息镜像回会话。

**没有工具审批的展示**：当 cursor 想要运行工具（shell、写入等）时，它会显示自己的终端内审批提示，该提示是**唯一门控**（`cursor_native_executor.py` 没有 elicit/permission/approval 路径；启动器文档字符串声明 TUI 自身的审批具有权威性）。Web UI 显示嵌入式面板，但不会为 cursor 原生工具调用发出 `response.elicitation_request` — 因此没有一流的审批卡片、没有聊天时间线记录、也没有终端外部的回答方式。

本计划增加了该展示功能。

> **分支说明：** 工作分支 `cursor-native-omnigent-mcp-e2e` 带有一个进行中的 *JS bundle 预加载*尝试（`cursor_native_permissions.py`，未跟踪），该尝试 monkeypatch 了 cursor 的 `pending-decision-store.ts`。本设计**取代**了该方法；它不是 `origin/main` 基线的一部分，以下内容均不依赖它。

## 为何采用此方法

调查确定 cursor **没有提供干净的方式**来获知其何时正在询问：

- `cursor-agent` **没有权限请求钩子**（`PermissionRequest → null`）；`preToolUse` 钩子为*每次*工具调用触发，在 cursor 的原生门控之前，且没有信号表明 cursor 是否会提示，钩子的 `allow` **不会**抑制原生提示。
- Cursor 的“询问 vs 自动运行”决策是**多因素的且部分由后端计算** — 服务端 shell 解析器（`agent.v1.ShellCommandParsingResult`）、可选的服务器端 LLM “智能模式”分类器（`SmartModeClassifier`，接收 `conversation_context`）、Statsig 种子默认值、团队允许/阻止列表，以及内置规则（`rm` 删除保护、解析器未命中 → 强制提示、硬编码的 12 个二进制复合列表）。**无法仅从文档化配置**（`permissions.allow/deny` + `approvalMode`）复现。

因此，“在 cursor 询问时精确显示卡片”只能来自**观察 cursor 的真实提示**。排除了 JS bundle monkeypatch 后，剩余的可信通道是**渲染后的 TUI**：通过抓取面板检测提示，通过按键回答。

经验验证（实时，针对 `cursor-agent 2026.06.19`）：完全从外部驱动提示可行 — `capture-pane` 显示审批块，`send-keys y` 批准，命令执行。转录 JSONL 和聊天 `store.db` 在审批待处理期间**仅包含用户消息**（决策存在于内存中），因此干净的尾部文件通道不可用 — 必须抓取面板。

## 数据流

```
cursor TUI (tmux 面板)
   │  渲染 "Run this command? … (y) … (esc or n)"
   ▼
[runner] cursor 原生审批抓取器                        ← 新增（runner 监督器）
   │  轮询 _capture_pane → 检测块 → 解析操作 + 广告按键 → 去重
   │  POST /sessions/{id}/hooks/cursor-permission-request       ← 新增路由
   ▼
[server] 发布 response.elicitation_request → PARK           （复用 _publish_and_wait_for_harness_elicitation）
   ▼
[web]    ApprovalCard 渲染（无需前端更改）→ 用户点击批准 / 拒绝
   ▼
[server] 将接受/拒绝返回给已 PARK 的 POST
   ▼
[runner] 抓取器通过 _run_tmux send-keys 发送 `y` / `Escape` → cursor 继续 / 阻止
```

如果提示**未**通过我们的按键而消失（用户在嵌入式 TUI 中回答），抓取器 POST `external_elicitation_resolved` 以取消 PARK 卡片。

## 复用（已在 `origin/main` 上）

- `omnigent/cursor_native_bridge.py`：`read_tmux_info`、`_capture_pane`、`_run_tmux(..., "send-keys", ...)`、`_session_alive`、`_settle_pane` — tmux 检测 + 回答原语。
- `omnigent/cursor_native_forwarder.py`：`supervise_cursor_forwarder` — 要镜像的退避 / 生命周期监督器模式，已接入 `runner/app.py` `_auto_create_cursor_terminal`。
- `omnigent/server/routes/sessions.py`：`_publish_and_wait_for_harness_elicitation`（发布 `response.elicitation_request` 并 PARK 等待 Web 裁决）和 `external_elicitation_resolved` 事件处理（取消 PARK）。
- `web/src/lib/blockStream.ts`（`elicitation_request`）和 `web/src/components/blocks/BlockRenderer.tsx`（`ApprovalCard`）— 渲染卡片，发布裁决。**无需前端更改。**

## 构建（新增，相对于 `origin/main`）

1. **审批抓取监督器** — 一个新的 runner 任务（新模块 `omnigent/cursor_native_permissions.py`），仿照 `supervise_cursor_forwarder`：轮询 `_capture_pane`（约 0.3 秒节奏）→ 检测审批块 → 解析 → 去重 → POST 到新路由（PARK）→ 收到裁决后 `send-keys` → 通过 `external_elicitation_resolved` 协调 TUI 侧回答。继承转发器的退避 + 生命周期。

2. **审批提示解析器**（在同一模块中）— 基于观察到的形状的通用块检测器：

   ```
    $  echo omnigent_probe > out.txt in .
    Run this command?
    Shell allowlist is empty
     → Run (once) (y)
       Run Everything (shift+tab)
       Skip (esc or n)
   ```

   通过以 `?` 结尾的标题行加选项行进行检测；**从 `(…)` 提示中解析广告按键**（接受 = `y`，拒绝 = `Escape`/`n`），以便按键重命名不会静默破坏我们；提取操作文本用于卡片。按操作类型丰富（shell 命令 + 工作目录、文件编辑路径、MCP 工具、Web URL），并提供通用回退。外加小型 UI 字符串辅助函数（消息 / 预览 / 稳定启发 ID）。

3. **服务器路由** — 在 `omnigent/server/routes/sessions.py` 中新增 `POST /sessions/{id}/hooks/cursor-permission-request`：从抓取的操作构建 `ElicitationRequestParams`，调用现有的 `_publish_and_wait_for_harness_elicitation`，将接受/拒绝返回给已 PARK 的 runner POST。

4. **Runner 接线**（`omnigent/runner/app.py` `_auto_create_cursor_terminal`）：在现有的 `supervise_cursor_forwarder` **旁边**启动抓取监督器（同时收集两者）。保留 cursor 的原生提示（**不**添加 `--force`）；保留 `--approve-mcps`。

5. **执行器协调**（`omnigent/cursor_native_bridge.py`）：教 `_settle_pane` 将活动审批块视为“忙碌”，以便 Web 转向消息不能盲目粘贴到待处理提示上。

## 身份 / 去重（棘手部分）

Cursor 一次只显示一个审批 → 维护单个 `active_prompt`（内容哈希 + 铸造的 `elicitation_id`）：

- 具有不同键的新块 ⇒ 展示（铸造 ID，POST/PARK）。
- 相同键 ⇒ 已 PARK；不执行任何操作。
- 块消失 ⇒ 已解析 — 我们的（我们发送了键）或 TUI 的（→ POST `external_elicitation_resolved`）。

边界情况：相同的连续命令（相同内容键）依赖于观察提示间消失的转换。记录文档；加固路径是**钩子辅助混合** — 借用 `preToolUse` 的 `tool_use_id` + 精确的 `tool_input` 以获得稳定身份和精确卡片内容，让抓取器仅回答“屏幕上是否有提示 → 发送按键”。

## 测试

- **单元测试：** 对捕获面板固定装置（shell / write / mcp）的解析器测试，包括按键提取；由假 `capture` 函数驱动的去重状态机。
- **集成测试：** 针对假 capture / send-keys 的监督器 — 断言 POST 载荷、收到裁决时的按键，以及 TUI 侧解析时的取消 PARK。
- **端到端测试（受 cursor 认证门控）：** 在 tmux 中驱动真实 TUI — 启动 → 触发提示 → 断言卡片 POST → 批准 → 断言按键 + 执行。兼作 **cursor 升级回归防护**。

## 范围边界

不在范围内：“Run Everything”透传（v1 = 单次批准 / 拒绝）、cursor 内部分类器的字节级镜像（不可能）、抑制嵌入式原始提示。对 cursor 提示字符串的脆弱性已**缓解**（解析广告按键 + 回归测试），但未消除。

## 预估工作量

较小。tmux 原语（`_capture_pane`、通过 `_run_tmux` 的 `send-keys`）、转发器监督器模式、通用启发 PARK（`_publish_and_wait_for_harness_elicitation` / `external_elicitation_resolved`）以及前端卡片都已存在于 `main` 上。新代码是抓取监督器 + 提示解析器、一个轻量服务器路由、小型 UI 字符串辅助函数和 runner 接线 — 因此首个可用版本可快速落地。除此之外唯一有意义的补充是跨操作类型的解析器健壮性和端到端回归防护（外加轻量的“cursor 升级时重新验证”维护）。
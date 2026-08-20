# 手动 QA 计划 — opencode-native 差距闭合（PR #1303）

针对真实的 `opencode serve` 验证 PR #1303 中的每一项变更。每个区域都有 **前置条件 → 步骤 → 预期结果**。标记为 **[live-verified]** 的项目已在开发期间针对 opencode 1.17.7 确认过；请将其作为回归冒烟测试重新运行。标记为 **[needs web]** 的项目只能通过运行中的 Omnigent Web UI 进行端到端确认。

## 0. 设置（一次性）

1. `omni setup` → OpenCode 部分：添加一个提供商，选择一个默认模型（确认实际使用的模型与所选一致，而非 `big-pickle`）。
2. 准备一个可访问 Omnigent Web UI 的工作区。
3. 准备好两个终端：一个用于查看 Omnigent 服务器日志，另一个（可选）用于附加 opencode TUI 以进行双向/竞态测试。
4. 从 Web UI 创建一个 `opencode-native` 会话，并发送一个简单的提示（“say hi”）— 确认助手回复会镜像到 Web 聊天中（基线流式传输/转发器健全性检查）。

---

## 1. 压缩（P0）[live-verified: wire]

**自动压缩（常见路径）**
- 步骤：将会话驱动至接近其上下文窗口（粘贴一个大文件，或循环多轮长对话），直到 opencode 自动压缩。
- 预期结果：Web 显示**压缩标记**（进行中 → 已完成）；对话在上下文缩减后继续进行。服务器日志显示 `external_compaction_status` 基于 `session.next.compaction.started` / `.ended` 发布了 `in_progress` 然后 `completed`。

**从 Web 显式执行 `/compact`**
- 步骤：在 opencode-native 会话上点击 Web **Compact** 操作。
- 预期结果：执行真实的摘要操作（runner 使用会话解析的模型调用 opencode v1 `/summarize`），并且压缩标记完成 — **不是**虚假/无操作的成功。回归检查：确认其不再是即时虚假的。
- 负面情况：在 opencode 1.17.x 上，v2 `/compact` 端点返回 503；确认 runner 使用了 `/summarize`，并且**未**向用户显示 503 错误。

---

## 2a. MCP — Omnigent 内置中继 [needs web: 模型必须调用 sys_* 工具]

这是真正的“连接到 Omnigent MCP” — opencode 的模型调用 Omnigent 内置工具（`sys_session_*`、`sys_agent_*`、`load_skill`、`web_fetch`、`list_comments`、策略工具）。
- 步骤：在 opencode-native 会话中，要求模型执行需要内置工具的操作 — 例如“列出我的其他会话”（`sys_session_list`）或“加载 X 技能”（`load_skill`）。
- 预期结果：
  - opencode 的 `opencode.json` `mcp` 块中有一个 `omnigent` `{type:"local"}` 条目，其命令为 `… -m omnigent.claude_native_bridge serve-mcp --bridge-dir <bridge>`；bridge 目录包含 `bridge.json`（令牌）+ `tool_relay.json`（中继工具列表 + URL）。
  - 模型可以调用内置工具并获得真实结果（通过 Omnigent 服务器代理，因此策略适用 — 内置工具调用会像任何其他工具一样出现在 TOOL_CALL 引擎中；确保您的策略 ALLOW 基础设施工具，以免它们意外触发提示）。
  - 拆除：删除会话会关闭中继（无孤立的 localhost HTTP 服务器 / 残留的 `tool_relay.json`）。

## 2b. MCP — 代理自身的服务器 [live-verified: opencode 加载配置]

- 前置条件：一个包含 `mcp_servers` 的代理规范（一个 stdio，一个 http（如果可用）；一个针对 Databricks 的 http 服务器以测试 bearer 令牌）。
- 步骤：为该代理启动一个 opencode-native 会话；要求模型使用 MCP 服务器中的工具。
- 预期结果：
  - opencode 的每会话 `opencode.json` 在 `mcp` 块中包含代理服务器（stdio→`local`，http→`remote` 并带有 bearer 头）**以及** `omnigent` 中继条目，**并且** `permission:{"*":"ask"}`。
  - MCP 工具对模型可见/可调用。
  - 由于设置了 `permission:ask`，工具调用会通过 Omnigent TOOL_CALL **策略引擎**路由（参见 §7），而非静默运行。

---

## 3. 成本跟踪（P1）[needs web: 徽章/环形渲染]

- 步骤：在 opencode-native 会话中发送多轮对话。
- 预期结果：
  - Web **成本徽章** 随每次助手回复而增加；**上下文环形** 反映占用情况；成本预算（如果已设置）得到执行。
  - 服务器日志显示 `external_session_usage`，包含 `cumulative_cost_usd`、累计输入/输出/缓存令牌、`context_tokens`、`context_window` 和 `model`，这些均源自每条消息的 `cost`/`tokens`。
- 边界情况：两次相同用量的轮次不应重复发布（通过用量签名去重）— 观察每个不同消息仅更新一次。

---

## 4. 恢复（跨主机历史）[live-verified: noReply 种子]

- 步骤：获取一个具有真实历史的会话，然后在 opencode 丢失服务端会话的情况下恢复它（重启 runner / 在另一台主机上恢复）。
- 预期结果：
  - Omnigent 记录被重新水合为 **`noReply` 上下文消息**（先前轮次的渲染文本前言）— 历史存在，且种子**不会**触发虚假的模型轮次。
  - 下一个用户提示将使用该上下文继续。
- 回归：确认恢复不再静默地以空会话开始。

---

## 5. Fork（P1）[needs web: fork 操作]

- 步骤：从具有历史的会话中，使用 Web **Fork** 操作。
- 预期结果：新会话显示复制的记录（复用恢复文本前言路径 — opencode-native 现在位于 fork 历史集合中）。Fork 从该上下文继续。

---

## 6. 测试框架内会话命令同步 [needs web + TUI]

**TUI → Omnigent（模型镜像）：**
- 步骤：附加 opencode TUI；输入 `/model` 并切换模型。
- 预期结果：Web 会话反映新模型（`session.next.model.switched` → `external_model_change`）。

**Omnigent → opencode（模型切换）：**
- 步骤：在 opencode-native 会话上从 Omnigent Web UI（模型选择器）更改模型，然后发送一个 Web 轮次。
- 预期结果：桥接状态 `model_override` 更新；下一个 Web 注入的提示使用新模型（opencode 模型是每提示的，因此它向前应用，而非追溯）。null/空白模型清除覆盖。

**Omnigent → opencode（清除）：**
- 步骤：在 opencode-native 会话上从 Omnigent 触发 `/clear`。
- 预期结果：创建一个全新的 opencode 会话，终端在其上重新启动（旧的转发器/服务器被取消）；先前的上下文消失。opencode 没有重置端点，因此这是新会话重新启动 — 验证新会话正确镜像，且旧的 `external_session_id` 不会被恢复。

压缩/Fork/恢复由 §1/§4/§5 覆盖。

---

## 7. 策略 + 工具审批征询 [live-verified: 权限往返]

- 前置条件：一个对特定工具产生 **ASK** 结果的策略（例如 `Bash` 模式），以及一个产生 **DENY** 结果的策略。
- 步骤：提示模型调用每个受门控的工具。
- 预期结果：
  - **ASK** → 出现 Web **审批卡片**；批准则调用继续，拒绝则阻止调用。（人工决策在策略评估器上游进行；转发器通过 `reply_permission` 中继裁决。）
  - **DENY** → 调用被阻止，并向模型返回策略拒绝错误（无卡片）。
  - **ALLOW** → 静默继续。
  - 故障关闭：如果策略评估器出错，或 `ask` 到达转发器时未解决，则请求被**拒绝**，绝不自动批准。
- TUI 共存：如果附加了 TUI，则在那里回答审批也应解决 Web 卡片（终端解决的竞态保护 — 先答先得）。

### 7a. 成本预算执行 [needs web: 预算 + 实时轮次]

opencode 没有工具前钩子（与 claude-native 不同），因此成本预算通过相同的策略引擎**被动地**执行：`permission:"ask"` 使每次工具调用发出 `permission.asked` → 转发器将 `PHASE_TOOL_CALL` POST 到 `/policies/evaluate` → 成本预算门控读取会话成本（来自 `external_session_usage` 成本跟踪，`cumulative_cost_usd` → `total_cost_usd`）。这是 codex-native 模型。
- 前置条件：在 opencode-native 会话上设置一个**较小的每会话成本预算**（低到足以在几轮内触发）。
- 步骤：运行轮次直到累计成本超过预算，然后让模型尝试另一次工具调用。
- 预期结果（Web 界面）：
  - 在超过预算时，下一个受门控的工具调用会显示**成本预算审批卡片**（ASK）并**阻止** opencode 的工具直到解决 — 或者，对于硬上限，**拒绝**它。（opencode 确实会等待权限回复。）
  - 门控看到的成本与 Web 成本徽章一致（两者均来自 `external_session_usage`）。
- 预期结果（**TUI 界面 — 修复**）：同一检查点在 `opencode attach` 窗格上弹出 `tmux display-popup` 成本审批模态框，因此在 TUI 中工作的用户也会被阻止（不仅仅是 Web）— 与 claude/codex 一致。测试两者：(a) 在终端中时达到预算 → 弹出窗口出现在窗格上；(b) 在 Web 聊天中达到预算，然后打开终端 → 待处理的审批在附加时**重新弹出**。
- 需确认的已知限制，而非标记为错误：
  - 上述 tmux 弹出窗口门控在**工具调用**时触发。**请求阶段**门控（在消息发送时阻止，在任何工具之前）现在由策略插件处理 — 参见 §7b。两者共同覆盖提示提交和工具调用。
  - 执行可能滞后于进行中的轮次一条消息（轮次的成本在完成时发布），与 claude/codex 相同。

### 7b. 策略插件 — REQUEST + TOOL_RESULT 阶段 [needs web: 实时轮次]

`omnigent-policy.js` 插件（通过 `opencode.json` `plugin:[…]` 加载）将 opencode 的生命周期钩子桥接到 `/policies/evaluate`，用于被动 `permission.asked` 路径无法到达的阶段。验证插件已加载：opencode 的启动日志应提及该插件，且 `opencode.json` 应在其 `plugin` 下列出它。
- **REQUEST 阶段**（`chat.message` → `PHASE_REQUEST`）：
  - 前置条件：一个拒绝（DENY）的请求阶段策略（例如提示注入 / PII 规则），或在提示上将“Require Approval”设置为 ASK。
  - 步骤：在 **opencode TUI** 中输入一个触发它的提示。
  - 预期结果：DENY 在模型运行前**中止该轮次**（之前缺失的真正提示提交阻止）；ASK 挂起 Web 审批卡片并阻止该轮次直到解决。Web 注入的提示**不会**在此处重新门控（服务器自动允许它 — 已在注入时门控；无双重提示）。
- **TOOL_RESULT 阶段**（`tool.execute.after` → `PHASE_TOOL_RESULT`）：
  - 前置条件：一个拒绝（DENY）的工具结果策略（例如对敏感分类标签进行编辑）。
  - 步骤：让模型调用一个输出触发它的工具。
  - 预期结果：模型收到 `[Omnigent policy: tool result withheld]` 而非真实输出（工具已运行；其结果被扣留）。
- 故障开放：当 Omnigent 服务器不可达时，提示/工具仍然流动（传输错误故障开放 — 确认无锁定），且当服务器恢复时执行恢复。
- 已知限制：插件的认证令牌是启动时的快照；在长时间网关/远程会话中可能过期 → 执行静默降级为故障开放。（本地/无认证开发不受影响。）可刷新令牌的后续工作。

---

## 8. question.asked 交互输入（仅基础）[needs web: 往返]

此 PR 仅落地客户端基础（`reply_question` / `reject_question`），因此大部分是**回归/基础** QA，外加推动后续工作所需的手动往返。

**基础（回归）**
- 客户端方法已进行单元测试；尚无面向用户的行为变更。此 PR 尚未将模型的 `question` 工具调用呈现到 Web。

**推动后续工作的往返（手动，阻止 Web 循环发布）**
- 步骤：让模型调用其 `question` 工具（多项选择）。从服务器/opencode 日志捕获 `question.asked` 载荷。
- 单问题检查：确认 AskUserQuestion Web 卡片渲染问题 + 选项（`_parse_questions_with_options` 已支持此格式），用户的选择映射到 `[[label]]`，且 `POST /question/{id}/reply` 解决它（→ `question.replied` → `session.idle`）。
- **多问题检查（风险点）：** 对于 2+ 个问题，验证 Web `ElicitationResult.content`（`{field:value}` 映射）正确映射回 opencode 的**有序** `answers:[[label],[label]]` — 确认问题/答案对齐，而不仅仅是回复被接受。
- TUI 竞态：附加 TUI 时，在 TUI 中回答必须解决/撤回 Web 卡片（反之亦然）— 无双重回答。
- 仅在这些通过后，转发器处理器 + 服务器表单钩子才能落地。

---

## 9. 推理（P1）[needs web: 推理块渲染]

- 前置条件：一个能发出推理/思考的模型（例如支持思考的模型）。
- 步骤：发送一个触发可见推理的提示。
- 预期结果：
  - 模型思考时，Web 聊天中绘制一个**推理块**（`external_output_reasoning_delta`，作为后缀流式传输）。
  - 该块包含完整的推理文本，不重复/不混乱（后缀累积 — 重复的相同快照不发布新内容）。
  - 推理是瞬态的（codex 契约）：它**不**持久化，因此 Web 重新加载后消失 — 可接受，但确认最终助手消息仍然持久化。

## 10. 图片 [needs web: 图片气泡渲染]

- 步骤：(a) 用户将图片附加/粘贴到 opencode 轮次中；(b) 如果模型发出图片，也进行测试。
- 预期结果：
  - 图片 `file` 部分在 Web 聊天中渲染为图片气泡（用户为 `input_image`，助手为 `output_image`；`image_url` 携带数据 URI / URL）。
  - 非图片 `file` 部分（例如 PDF）显示简短的 `[attachment: <name>]` 文本引用，而非消失。
  - 去重：跨快照更新的文件部分仅发布一次。

---

## 横切回归

- 向后兼容：一个普通的 opencode-native 会话，**无** MCP、**无**策略、默认模型，行为与之前完全一致（流式传输、通过中止中断、空闲/错误生命周期）。
- 中断：在流式传输中途取消正在运行的轮次 → opencode 中止，Web 反映该情况。
- 除将 opencode 添加到文本前言 Fork 集合外，无服务器模式/线路变更 — 确认其他测试框架（尤其是 codex-native）不受影响。
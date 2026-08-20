# OpenCode-native：功能差距关闭计划

**状态：** 已实现（单个 PR） · **负责人：** Dhruv Gupta · **测试平台：** `opencode-native`

## 本 PR 的实现状态

本次审查中的所有差距均在一个 PR 中关闭：

- ✅ **压缩（P0）** — 真正的 `/compact`（v1 `/summarize`）+ 自动压缩呈现
- ✅ **MCP** — `spec.mcp_servers` → opencode.json + `permission:ask`（策略通过引擎路由）
- ✅ **成本追踪（P1）** — 来自每条消息成本/令牌的 `external_session_usage`
- ✅ **恢复** — 从 Omnigent 记录进行文本前缀重放（不再有静默的跨主机失忆）
- ✅ **Fork（P1）** — 文本前导 Fork（复用恢复再水合）
- ✅ **测试平台内会话命令同步** — TUI 模型切换镜像 +（上述压缩/Fork/恢复）
- ✅ **引导** — 工具审批往返验证并测试（审查中的“二次确认”）
- ✅ **策略** — 确认已连接到 TOOL_CALL 引擎；`permission:ask` 填补了 MCP 覆盖缺口

每项均已针对 `opencode serve` 1.17.7 进行了实时验证，尤其是在协议不确定的情况下。

**额外项（不在原始差距列表中）— `question.asked` 交互式输入：**
opencode 的 `question` 工具（模型向*用户*提出多项选择题，区别于工具审批）会阻塞该轮次直到得到回答。此特性已针对 `opencode serve` 1.17.7（从 HEAD `b60c0a5` 源码构建并运行）进行了实时验证，因此集成基于真实协议，而非模式名称：

- **真实事件为 `question.asked`**（尽管有 `QuestionV2*` 模式名称，但不是 `question.v2.asked`）。载荷：
  `{id, sessionID, questions:[{question, header, options:[{label, description}], multiple}], tool:{messageID, callID}}`。
- **回复是全局的，而非会话范围的：** `POST /question/{id}/reply`，带有 `{answers: [[label], …]}`（每个问题一个内部列表；单选 → 单元素列表）。实时验证：`{"answers": [["Tabs"]]}` → `200` → `question.replied` → `session.idle`。`POST /question/{id}/reject` 无需回答即可解除阻塞。（会话范围的路径返回 Web SPA，而非 API 路由。）
- Web AskUserQuestion 卡片已通过 `_parse_questions_with_options`（`{question, header, options:[{label, description}], multiSelect}`）解析**完全相同的**结构，因此前向链路几乎是直接映射。

**本 PR 中落地（基础）：** 实时验证的客户端方法 `OpenCodeClient.reply_question(request_id, answers)` / `reject_question(request_id)`（已单元测试），封装了上述两个端点。

**推迟到后续（Web 往返）：** 接线转发器 `_on_question_asked` 处理器 + 发布 AskUserQuestion 卡片并通过客户端方法回复的服务器**表单引导钩子**。有两个部分无法仅从 opencode 源码关闭，需要实时 Web UI：
1. **TUI 共存（竞态安全）。** 与权限卡片一样，TUI 用户可以直接回答同一问题；处理器必须复用 `_signal_terminal_resolved_harness_elicitation` 竞态保护（先答先得），否则朴素的 Web 拦截会破坏 TUI 交互性。
2. **答案映射。** `ElicitationResult.content` 是 MCP 形状的 `{field: value}` 映射；opencode 需要 opencode 的*有序* `[[label]]`。单问题单选是确定性、安全的映射；多问题排序必须在发布前针对真实 Web 判定进行验证。

工具审批引导路径（`permission.asked`）不受此差距影响。请参阅 QA 计划，了解推进后续工作所需的手动 Web 往返测试。

## 背景

`opencode-native`（原生服务器测试平台：运行器生成 `opencode serve`，SSE 转发器转换事件，类型化 HTTP 客户端注入提示）在 PR #576 中合并。合并后对测试平台功能矩阵的审查标记了差距。本文档记录了对 opencode 1.17.7 实际 API/事件面的**实时侦察**，然后基于该证据给出各领域的差距分析和计划。整个过程中的参考同类是 **codex-native**（相同的原生服务器形态）；权威能力列表是 `harness-integration-guide` 技能中的原生测试平台矩阵。

opencode 行的差距矩阵判定（✓ = 可用，✗ = 缺失，? = 未知）：

| 能力 | 矩阵 | 已解决判定 |
|---|---|---|
| 连接到 Omnigent MCP | ✗ | 曾缺失 → **已构建**：启动共享 `serve-mcp` 中继 → `sys_*`/`load_skill`/`web_fetch`/评论/策略工具 |
| 模型覆盖 | ✓ | 可用（按提示） |
| 流式（转发器） | 仅完成 | 原生服务器按设计如此 |
| 引导（Web） | ✓ | **可靠**（已验证）+ 单独的 `question.asked` 面 — 基础已落地，Web 往返是后续工作 |
| 策略 | ? | **跨阶段已接线** — TOOL_CALL 通过响应式 `permission.asked`；REQUEST + TOOL_RESULT 通过策略桥接插件（`chat.message`/`tool.execute.after` → `/policies/evaluate`）。针对工具名称的策略在解析修复之前被静默绕过（操作被读取为字面量 `"permission"`）。按策略的名称集覆盖仍不完整（block_skills、github/google shell 门控）。请参阅策略覆盖说明 |
| 成本追踪（P1） | ? | 曾缺失 → **已构建**（`external_session_usage`） |
| 中断 | ✓ | 可用（中止） |
| 双向同步（TUI→Omni） | ✓ | 可用 |
| 测试平台内会话命令同步 | ✗ | 曾缺失 → **已构建**：压缩 + Fork + 恢复 + 模型切换（双向）+ 清除 |
| 从 Omnigent 记录恢复/Fork | ✗ | 曾缺失 → **已构建**（文本前缀重放；Fork 复用） |
| 压缩 | ? | 曾缺失（Web `/compact` 伪造成功）→ **已构建**（P0） |
| 推理（P1） | 矩阵显示 ✓ 但未接线 | → **已构建**：推理部分 → 瞬态推理增量 |
| 图片 | 矩阵显示 ✓ 但未接线 | → **已构建**：图片部分 → 图片内容块；非图片文件文本扁平化 |

## 侦察：opencode 1.17.7（实时）

**方法：** 在本地运行 `opencode serve`（固定的 1.17.7 已安装在开发机上），从 `GET /doc` 拉取其 OpenAPI（390 KB），并驱动一个实时大 pickle 轮次，捕获 `GET /event` SSE 流。原始产物：`scratchpad/oc-recon/{openapi-1.17.7.json, events.ndjson, RECON-FINDINGS.md}`。这解决了每个项目上“需要实时服务器确认”的阻塞。

发现的关键面（均确认存在于 1.17.7 中）：

- **压缩事件：** 自动压缩发出 `session.next.compaction.started` `{sessionID, messageID, reason: auto|manual}` + `…ended` `{…, text, recent}`；显式压缩发出 `session.compacted` `{sessionID}`（仅完成）。**触发：** v2 `POST /api/session/{id}/compact` 在 1.17.x 中返回 **503 “Session compact is not available yet”**（实时验证）— 因此使用 v1 `POST /session/{id}/summarize`，它**需要 `{providerID, modelID}`**（从会话的 `model` 读取）并发出 `session.compacted`。
- **成本/上下文（实时确认的形状）：** `message.updated` 助手 `info` 携带 `cost`（美元）+ `tokens:{input,output,reasoning,cache:{read,write}}`；`Session` 携带累计 `cost`+`tokens`；上下文窗口 = `Model.limit.context`。事件 `session.next.context.updated`。
- **MCP：** `opencode.json` `mcp` 块 — `McpLocalConfig {type:"local", command:[…], cwd?, environment?, enabled?, timeout?}` / `McpRemoteConfig {type:"remote", url, headers?, oauth?, enabled?}`。运行时 API 还有：`GET/POST /mcp`、`/mcp/{name}/connect`、`/mcp/{name}/auth`。
- **权限配置：** `opencode.json` `permission` — 可以是标量 `"ask"|"allow"|"deny"`（适用于所有工具）或按工具映射。我们合成 `opencode.json`，因此我们控制它。
- **恢复/历史：** `POST /sync/history`、`/sync/replay`、`/sync/start`；`POST /session/{id}/message`；`GET /session/{id}/message`；`POST /session/{id}/fork`（在 `messageID` 处分支）。
- **会话命令：** `POST /session/{id}/command`、`GET /command`、事件 `command.executed`；`/session/{id}/revert` + `/unrevert`（= 撤销/重做）。
- **问题（引导差距）：** 一个*独立于*权限的面 — `question.v2.asked {questions[], tool}` + `/session/{id}/question/{rid}/reply|reject`。转发器今天忽略它。“始终”决策通过 `/api/permission/saved` 在服务器端持久化。

## 两个澄清（审查中提出）

**1. “压缩按钮” = `/compact` 斜杠命令。** 没有单独的按钮。`/compact` 是 Web 编辑器（`web` `BUILTIN_SLASH_COMMANDS["/compact"]`）和 REPL（`omnigent/repl/_repl.py` `@_cmd("/compact")`）中的内置斜杠命令。Web 将其作为 `postEvent({type:"compact"})`（`web/src/store/chatStore.ts:1253`）发送 → 服务器 `_COMPACT_TYPE`（`sessions.py`）→ 运行器控制分发（`runner/app.py` ~11523）。运行器分发仅针对 claude-native/codex-native 分支；**opencode 落入 204 无操作，因此服务器随后在 Omnigent 会话存储上运行自己的 AP 侧压缩** — 这不是 opencode 发送给模型的内容。净效果：opencode 会话上的 `/compact` 发出 `response.compaction.completed` 标记，而 opencode 的真实上下文未受影响（正确性谎言）。opencode 有真正的 `POST .../compact`，因此我们可以让 `/compact` 真正压缩 opencode。**建议：使其真实。**

**2. “策略无论如何都能‘正常工作’吗？” — 是的，使用原生配置 + 强制询问。**
- *先例：* codex/claude-native 通过**中继**暴露 Omnigent 工具 — 一个 `omnigent` MCP 服务器（`serve-mcp`）代理活动工具集；每个调用（包括 MCP）都命中中央代理 + 策略引擎。有保证，但意味着将整个 `bridge.json`/`tool_relay.json` 中继移植到 opencode（L）。
- *原生配置路径：* 我们合成 `opencode.json`，因此我们写入**两个** `mcp` 块**和** `permission: "ask"`。opencode 随后为工具调用（包括 MCP 工具）发出 `permission.asked`，转发器已将其路由通过 Omnigent 的 `TOOL_CALL` 策略引擎（`opencode_native_permissions.py` + `runner/app.py` `_build_opencode_policy_evaluator`）— 与已门控 opencode 内置工具的路径相同（确认已接线并测试）。因此**策略在原生配置下工作**，前提是我们强制 opencode 询问。*注意：* opencode 配置为自动允许的工具将绕过门控 — 但我们拥有该配置，因此我们不会自动允许。
- **建议：原生 `opencode.json` MCP + `permission: ask`。** 远小于中继，且策略仍然“正常工作”。仅当未来需求需要中央 TOOL_RESULT 门控或代理侧编辑时，才重新考虑中继（opencode 的响应式模型无法预先门控 opencode 从不询问的工具）。

## 各领域计划

每个领域：**当前状态 → 差距 → 侦察证据 → 方法 → 工作量/风险。**
除非另有说明，所有内容都落在 `opencode_native_forwarder.py` / `opencode_native_provider.py` / `runner/app.py` 中；服务器端契约按原样复用。

### 1. 压缩 — **P0**
- **当前：** 无。自动压缩对 Omnigent 不可见；显式 `/compact` 伪造成功（见澄清 1）。
- **方法（两部分）：**
  - *呈现自动压缩（增量，无需服务器更改）：* 处理 `session.next.compaction.started` → 发布 `external_compaction_status` `in_progress`；`…ended` → `completed`。复用 claude-native 现有的入站协议契约（`response.compaction.*`）。同时驱动 Web“压缩中”标记。
  - *使 `/compact` 真实：* 在运行器控制分发中添加 `_handle_opencode_native_compact`（镜像 `_handle_codex_native_compact`，但使用 HTTP 而非 tmux），解析会话的模型并通过客户端调用 `POST /session/{id}/summarize`，返回 200 以便服务器停止运行 AP 侧伪造（无实时服务器时 204 → 优雅回退；失败时 503）。完成通过 `session.compacted` / `…ended` 处理器流回。
- **工作量：** S–M · **风险：** 呈现风险低；分发风险中等（触及共享运行器控制路径 + 服务器的压缩回退语义 — 仔细界定范围，以免影响 codex/claude）。

### 2. MCP
- **当前：** 无；opencode 中缺少代理 MCP 工具。
- **方法：** 在 `opencode_native_provider.py` 中，添加 `build_opencode_mcp_block(spec.mcp_servers)`：stdio → `{type:"local", command:[cmd,*args], environment:env}`；http → `{type:"remote", url, headers}`（+ 解析 `databricks_profile` → `Authorization: Bearer` 头，复用 `resolve_databricks_gateway` 的模式）。在 `runner/app.py` 生成流程中与 `provider`/`model` 一起合并到合成的 `opencode.json` 中。设置 `permission: "ask"` 以便 MCP 工具调用通过策略引擎路由（澄清 2）。密钥使用现有的原子 0600 写入器。
- **工作量：** S–M · **风险：** 低（以 `spec.mcp_servers` 为门控；复用 0600 写入器 + 生成瓶颈）。

### 3. 恢复 — **高**
- **当前：** 仅通过持久化的 opencode `external_session_id` 恢复。同主机重启有效（按会话的 `XDG_DATA_HOME` 持久化 opencode 的存储）。**跨主机 / 清除存储的恢复静默启动空会话 — Web 记录显示历史，但代理失忆，无错误。**
- **方法：** 当 `get_session(external_session_id)` 在*有* id 的恢复中返回 `None` 时，（C）至少呈现失败而不是静默失忆，然后（A）从 Omnigent 记录再水合：`GET /v1/sessions/{id}/items`（镜像 codex 的分页获取）→ 通过 `POST /session/{id}/message` 和/或 `/sync/history`/`/sync/replay` 原语种子化一个新的 opencode 会话。在提交之前，针对实时服务器确认 `/sync/history` 请求体形状。
- **工作量：** M · **风险：** 中等 — 取决于 opencode 如何接受回溯/非执行历史（令牌成本、工具调用表示）。先交付（C）。

### 4. 成本追踪 — **P1**
- **当前：** 无；`message.updated` 成本/令牌被丢弃。opencode 的上下文环、成本徽章和成本预算策略均无效。
- **方法：** 在转发器中，累积每个助手 `message.updated` 的 `info.cost` + `info.tokens`；在 message.updated + `session.idle` 时发布 `external_session_usage {context_tokens, context_window, cumulative_cost_usd, cumulative_*_tokens, model}`（context_window 来自 `Model.limit.context`）。逐字复用 codex 的 `external_session_usage` 契约；服务器直接通过 `cumulative_cost_usd` 定价。令牌/成本形状已实时确认。
- **工作量：** M · **风险：** 低（增量；最坏情况是外观问题）。

### 5. Fork — **P1**
- **当前：** `transport.fork()` + `POST /session/{id}/fork` 存在但未接线；opencode 不在 `_FORK_HISTORY_NATIVE_HARNESSES` 中。
- **方法：** 将 `opencode-native` 添加到 `_FORK_HISTORY_NATIVE_HARNESSES`（`sessions.py`）；在 opencode 启动配置中添加 `fork_source_*` 字段 + 在 `_auto_create_opencode_terminal` 中添加 Fork 分支，对同测试平台源调用 `client.fork(source, {
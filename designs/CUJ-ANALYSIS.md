# Omnigent CUJ 分析（答案）

**本文档是 [`CUJ-MAP.md`](./CUJ-MAP.md) 的答案/发现配套文档。** `CUJ-MAP.md` 是团队可编辑的 CUJ + 未解决问题的*列表*；**本文档说明每个 CUJ 的实际运作方式** —— 包含带 `file:line` 锚点的代码发现、已验证的逐框架矩阵（§4）、API 表面（§5）以及可靠性差距发现（§6）。范围限定为 **Claude、Codex 和 Polly / 自定义代理**（其他框架不在范围内）。请勿在此处添加清单项或未解决问题 —— 这些应放入 `CUJ-MAP.md`。

> 状态：**首轮全面梳理已完成；矩阵（§4）已通过代码验证。** 全部 7 个领域章节（2.A–2.G）已根据代码库扫描（7 个并行探索器）综合完成；随后对每个 `inner/*_executor.py`（6 次深度分析）逐单元格重新验证了逐框架矩阵。全文包含 `file:line` 锚点。
> 下一步：对照代码验证 2.A–2.G 中剩余的 ⚠️/❓ 项目（尤其是 §6 中的差距），并与已跟踪的 Issue/PR 进行交叉核对。
>
> **事实来源规则：** 正在运行的**代码**是最终事实。`designs/` 和 `docs/` 下现有文档可能已过时 —— 任何仅来源于设计文档的声明在对照代码确认前均标记为 `（仅凭文档 — 未验证）`。`file:line` 锚点来自探索器扫描 —— 请将其视为待验证的指针，而非保证（行号会漂移）。

---

## 如何阅读此地图

你看到的不是一棵树 —— 而是一个**树 × 矩阵**，并对照**不变量**进行检查：

- **旅程（Journeys）** —— 用户*按顺序*执行的操作，包含分支。这些构成树（§2）。
- **横切不变量（Cross-cutting invariants）** —— 必须在*每个*节点成立的性质（§3）。不是树节点；而是在每个节点重新测试的内容。
- **矩阵轴（Matrix axes）** —— 同一旅程在不同框架和不同客户端下表现不同（§1）。"claude-code / codex / polly 在断连时如何表现" = 一个节点 × 框架轴。

由于目标是可靠性，高价值节点是**失败分支**（回合中断连、回合中凭据过期、首条消息丢失）—— 这正是 bug 聚集的地方。失败分支标记为 ⚠️。

---

## 1. 矩阵轴（定义一次，处处复用）

```
HARNESS:    claude   (claude-sdk + claude-native)
            codex    (codex + codex-native)
            Polly  = 通用自定义代理（在选定框架上运行，通常为 claude-sdk；继承其行）
            [其他框架 — cursor, pi, goose, hermes, antigravity, kimi, qwen, kiro, opencode,
             copilot, openai-agents — 不在本次清理范围内]
CLIENT:     TUI / REPL   ·   WebUI
CONN STATE: connected · mid-disconnect · reconnected · resumed(new runner) · forked
TURN STATE: idle · working · awaiting-elicitation · interrupted · compacting
```

**范围：** 此地图有意限定为 **Claude（sdk + native）、Codex（sdk + native）以及 Polly / 通用自定义代理**。其他框架不在范围内，已从以下分析中剔除。

下面的每个叶子节点实际上是"（叶子节点）× HARNESS × CLIENT × CONN STATE"。
逐框架支持矩阵（中断 / 队列 / 子代理 / 推理 / 征询 / 会话中模型）见 §4。

---

## 2. 旅程树（主干）

> 按领域填充如下。每个领域对应一次探索器扫描。随着扫描完成，条目将获得 file:line 锚点、变体和 ⚠️ 失败分支。

### 2.A 会话生命周期与连续性 ✅

大部分服务器逻辑位于（庞大的）`omnigent/server/routes/sessions.py` + `stores/conversation_store/` 中。

- **创建会话** — `POST /sessions`（`sessions.py:13329`）。JSON（现有代理）vs multipart（捆绑 → 会话级代理）。可选 `host_id`（启动托管沙箱运行器，`_create_session_worktree`）、`workspace`（固定目录）。新会话通过 `_announce_session_added` → `WS /sessions/updates` 推送到侧边栏。⚠️ 代理未找到 404；捆绑名称冲突 409；无认证服务器跳过权限授予。
- **恢复 / 快照加载** — `GET /sessions/{id}`（`:13742`）→ 快照（元数据 + 分页条目 + 待处理征询 + 子会话）。`include_items` 默认为 true（开销大）；`refresh_state` 重新拉取实时运行器。**重连契约 = 快照 + 实时尾部，而非重放**：客户端先打开 `GET /sessions/{id}/stream`（SSE，`:18762`），读取快照，按条目 id 去重（快照*之前*的 WS 事件丢弃，*之后*的保留）。**运行器加载多少转录内容：** native 框架从存储条目重建；SDK 加载对话历史。⚠️ 运行器离线 → `runner_online=null`。
- **Fork** — `POST /sessions/{src}/fork`（`:14777`）→ `fork_conversation()` 深拷贝条目（可选 `up_to_response_id` 截断），克隆代理（可选框架切换，跨系列则重置模型），丢弃实例级标签（bridge_id、context_tokens）。Native 目标从 `FORK_CARRY_HISTORY` 标签重建转录。⚠️ 无法 fork 子代理（400）；跨系列模型无效 → 忽略并警告。
- **原地切换代理** — `POST /sessions/{id}/switch-agent`（`:15012`）；**仅限空闲状态（运行中返回 409）**；记住先前代理以支持"切回"；清除 native `external_session_id` → 下一回合重建。
- **断连 → 重连** — 所有退出路径上流以 `[DONE]` 结束；重连重新执行快照+尾部；通过参数翻转 presence `idle`；`_poll_request_disconnect`（`:1093`）检测挂断。
- **关闭 / 归档** — `PATCH /sessions/{id}` archived=true（仅所有者）；`is_session_closed()`（`session_lifecycle.py:70`）门控输入（标签 `omnigent.closed` 或旧版标题 `:closed:` 标记）；读取仍允许，写入被拒绝。
- **删除** — `DELETE /sessions/{id}`（`:18935`），仅所有者；尽力而为的运行器资源清理、文件/产物删除、可选 `delete_branch` 工作树移除。⚠️ 运行器离线 → 运行器资源成为孤儿。
- **消息持久化 + 流式传输** — `POST /sessions/{id}/events`（`:17610`）。**不变量：先持久化再转发**（先 `conversation_store.append`，再转发给运行器），然后发布 `session.input.consumed`（携带条目 id 供客户端去重）。控制事件（中断/停止）**不持久化**。流式增量 `response.output_text.delta`；完成时持久化最终条目。⚠️ 策略拒绝 → 以哨兵值持久化，状态→idle，不转发。⚠️ 运行器离线 → 持久化，跳过转发 → 客户端卡在"working"直到超时。
- **压缩 / 溢出** — `runtime/compaction.py`：L1 清除工具结果 → L2 LLM 摘要 → L3 截断。在 `ContextWindowExceededError` 时自动触发；用户 `type=compact`；native 发布 `external_compaction_status`。
  [memory: compact-every-msg fixed #1082；⚠️ resume-overflow OMNI-143 仍开放 — 待验证]
- **乐观待处理输入** — `runtime/pending_inputs.py`；冒泡直到 `session.input.consumed`；快照在重连时包含待处理项。[⚠️ FIFO 失同步类 — memory native-firstmsg-fifo-desync]
- **Native 桥接** — `external_session_id` 一次性设置（`:14741`）；bridge_id 标签（实例级）；转发器隧道传输 `external_assistant_message` / `external_conversation_item`；`external_subagent_start` 创建子会话。

横切：**中断围栏**（`_interrupt_fenced_sessions`）阻止已取消回合的输出被持久化；通过原子 CAS 绑定运行器（`set_runner_id`，`WHERE runner_id IS NULL`）。

### 2.B 框架及各框架特性 ✅

**分类 — 两个家族**（此区分解释了大多数行为差异）。*范围内：仅 claude + codex。*
- **SDK 框架** — 进程内代理循环；Omnigent 拥有提示词 + 工具集 + 回合循环；用户只能看到 Omnigent WebUI；转录 100% 属于 Omnigent。基础 `omnigent/inner/executor.py`。
  （范围内：**claude-sdk**、**codex** — 无头模式。**Polly / 自定义代理**也在此运行，通常在 claude-sdk 上。）
- **Native 框架** — 在 tmux 窗格中驱动常驻供应商 CLI/TUI 并**镜像**其转录；*供应商*拥有系统提示词 + 工具集；转录存储在供应商存储中 + 镜像。基础 `omnigent/native_server_harness.py`；分发 `cli.py:5740`（`_dispatch_native_terminal_harness`）；元数据 `native_coding_agents.py`。
  （范围内：**claude-native**、**codex-native**。）

CUJ：
- **会话开始时选择框架** — `omnigent <harness>` 或 `omnigent run --harness X`。别名 `harness_aliases.py:9`（`claude`→`claude-sdk`）。验证 `cli.py:5554`；⚠️ native + AGENT-spec 组合被拒绝 `cli.py:5874`。
- **会话中切换 / 覆盖模型与推理力度（从 WebUI）** — SDK 通过 `ExecutorConfig.model` + `config.extra["reasoning_effort"]` 在下一回合应用。Native 为**尽力而为**：持久化到会话快照，下一回合重新读取（codex `inner/codex_native_executor.py:268`，claude statusLine 镜像 `claude_native_forwarder.py:1485`）。
  ⚠️ native 覆盖可能不影响*正在运行*的回合。推理力度验证 `reasoning_effort.py`。
- **默认模型 / 提供商解析** — 链：CLI `--model` → YAML `executor.model` → 环境变量（`ANTHROPIC_DEFAULT_MODEL`）→ `~/.omnigent/config.yaml` → 各框架默认值。`chat.py:600`。模型目录 `model_catalog.py`（支持 `sys_list_models`）。
- **提供商 / 凭据解析** — spec 认证块（`spec/types.py` ExecutorAuth）→ 环境变量 → CLI 登录 → 环境检测（`onboarding/ambient.py:500`）。类型：databricks profile、api_key、openai-compatible base_url、oauth、ambient。[→ 2.G]
- **将用户自己的框架配置传播到 omni（#3）** — claude-native `use_claude_config` 标志（`claude_native.py:349`）：默认 = omni-*托管*的隔离 HOME + MCP 中继；`True` 透传用户的 `~/.claude/{.credentials.json,settings.json,.mcp/**}` + 钩子（解析 `claude_native.py:1659`）。Codex 继承 `~/.codex/config.toml` 作为基线（omni `--model` 覆盖）。⚠️ 用户 `settings.json` 中的模型可能与 omni `--model` 冲突。
- **从用户视角看 Native vs SDK** — native：供应商 TUI、供应商系统提示词/工具、供应商 UI 中的征询 + 关键门控的 omni web、镜像转录。SDK：omni WebUI、完全提示词/工具控制、omni 拥有的转录。

失败分支：不支持的框架；native+代理组合；无效模型 → 在回合时拒绝；用户配置与 omni 管理的凭据不匹配；MCP 中继缺失 → native 无法访问 `sys_*`（钩子仍会触发）。[→ 矩阵 §4]

### 2.C 工具、Omnigent MCP、自定义 MCP、Shell、文件、定时器 ✅

**Omnigent MCP 服务器（`sys_*` 表面）** — 通过 `serve-mcp` 子命令暴露；所有工具注册在 `omnigent/tools/manager.py` 中。分组（门控在括号中）：
- **文件/Shell：** `sys_os_read/write/edit/shell` — `tools/builtins/os_env.py`（注册 `manager.py:519`）；在 OSEnvironment（cwd + 沙箱）内运行。
- **终端：** `sys_terminal_launch/send/read/list/close` — `tools/builtins/sys_terminal.py`（注册 `manager.py:557`）；基于 tmux，每会话 `terminals/registry.py`，实例生命周期 `inner/terminal.py`。
- **异步/收件箱：** `sys_call_async`、`sys_read_inbox`、`sys_cancel_async/task` — `tools/builtins/async_inbox.py`（注册 `manager.py:199`；门控 `async:true`）。即发即弃 → 结果通过 `async_work_complete` 收件箱排出。[→ 2.F]
- **定时器：** `sys_timer_set/cancel` — `tools/builtins/timer.py`（注册 `manager.py:230`；门控 `timers:true`）。触发 `[System: timer fired]`。⚠️ sessions-native 路径为 `NotImplementedError`。
- **子代理：** `sys_session_send/create/close/list/get_history/get_info/share` — `tools/builtins/spawn.py`（注册 `manager.py:373`）。[→ 2.F]
- **代理：** `sys_agent_get/download/list` — `tools/builtins/agents.py`（注册 `manager.py:465`）。[→ 2.F]
- **模型：** `sys_list_models` — `tools/builtins/list_models.py`。
- **策略：** `sys_add_policy`、`sys_policy_registry` — `tools/builtins/policy.py`（注册 `manager.py:185`）。[→ 2.D]
- **评论：** `list_comments`、`update_comment` — 注册 `manager.py:505`。[→ 2.E #9]

**自定义（用户定义）MCP 服务器** — 在 YAML `tools.mcp` 中声明（`spec/types.py:844`）；HTTP(SSE) 或 stdio 传输；每服务器工具允许列表 + 超时/重试。由 `runner/mcp_manager.py` 加载并池化（懒连接，8 条目 LRU，以 spec 哈希为键）。工具命名空间为 `{server}__{tool}`。自定义 MCP 可通过内联 `elicitation/create` → web 卡片请求审批（`mcp_manager.py:182`）。[→ 2.D]

**MCP 路由** — 两种模式：
- *回合内中继*（native 框架）：供应商 CLI 将工具调用 POST 到桥接 HTTP 中继（`claude_native_bridge.py:3213`，Bearer 令牌认证）→ 框架事件循环 → MCP 响应形状。
- *回合外*（工作区工具）：native 框架启动 `serve-mcp`；供应商通过其自身 settings.json 发现它；仅注册 `sys_os_*`，工作区 cwd，无沙箱（`claude_native_bridge.py:3705`）。

**Shell 与工作目录解析（#4）** — cwd 优先级（`sys_terminal.py:752` `_resolve_cwd`）：LLM 覆盖 → `terminal.os_env.cwd` → `spec.os_env.cwd` → `ctx.workspace` → 运行器 cwd。Shell 通过两种方式到达代理：`sys_os_shell`（共享 OSEnvironment shell）和 `sys_terminal_*`（持久命名 tmux 窗格，`remain-on-exit`）。孤儿 tmux 服务器在运行器启动时回收。

**沙箱 / 隔离 — 即"OmniBox"**（OS 沙箱的用户面向品牌）。OSEnvironment 类型：`caller_process`（无）、`fork`（工作区副本）、`sandbox`（bwrap+seccomp / Seatbelt / windows_jobobject）。三层：文件系统隔离（仅授予的路径可见；点文件被遮蔽）、网络默认拒绝出口代理用于允许列表主机（`inner/egress.py`；私有 IP + 云元数据被阻止）、以及**凭据注入**（沙箱内为占位令牌；代理在允许的请求上将真实密钥替换 — `inner/credential_proxy.py`，§2.G）。解析 `inner/sandbox.py`。

相邻：技能（`load_skill`）、网络搜索/抓取、上传/下载、UC 函数工具、`export_agent`。

### 2.D 策略、审批与征询 ✅

引擎 `runtime/policies/engine.py`；注册表 `policies/registry.py`；文档 `POLICIES.md`（仅凭文档 — 待验证）。

- **创建策略 — 会话级**
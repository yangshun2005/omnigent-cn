# E2E UI 测试覆盖缺口

将 `web/` 下用户可见的功能与 `tests/e2e_ui/` 下现有的 Playwright 测试套件进行交叉比对。该测试套件（58 个文件）已很好地覆盖了核心流程——聊天、会话侧边栏、文件、评论、协作、渲染一致性、Fork、Shell、移动端和启动会话。以下条目是当前**没有 e2e 覆盖**的功能。

## 高优先级缺口（核心、用户可见、未测试）

状态图例：✅ 现已覆盖 · ⬜ 仍然开放。

| 状态 | 功能 | 所在位置 | 覆盖情况 |
|---|---|---|---|
| ✅ | **审批（聊天内卡片）** | `blocks/ApprovalCard.tsx` | `approvals/test_approval_card.py` — 受门控的 `git push`（blast_radius ASK）→ 待处理卡片 → 批准/拒绝 → 已响应状态 + 服务器排空挂起的提示。`conftest.py` 中新增了 `approval_session` fixture。 |
| ✅ | **收件箱审批** | `pages/InboxPage.tsx`, `blocks/ApprovalCard.tsx` | `approvals/test_inbox_approval.py` — 待处理提示显示在 `/inbox` 上，在那里批准，条目被排空。 |
| ✅ | **权限模态框（完整界面）** | `components/PermissionsModal.tsx` | `collaboration/test_permissions_modal.py` — 公开切换、复制链接、添加用户授权、逐行级别更改、撤销；每一步都锚定到 `/permissions` REST 状态。（这是共享流程文档字符串中指出的“单独的后续测试”。） |
| ✅ | **退出计划模式审查** | `blocks/ExitPlanModeReview.tsx` | `approvals/test_exit_plan_mode.py` — `native_claude_plan_session` fixture 启动 Claude Code，使用 `--permission-mode plan` **和 `--disallowedTools AskUserQuestion`**（后者使测试更稳定：它阻止 Claude 在规格不足的计划提示上寻求澄清问题，而不是调用 `ExitPlanMode`；AskUserQuestion 路径在 `test_ask_user_question.py` 中保持自己的覆盖）。计划提示驱动内置的 `ExitPlanMode` 调用 → 计划审查卡片 → 批准 → 服务器排空挂起的提示。真实 Claude 启动（900 秒上限）。 |
| ✅ | **AskUserQuestion 表单** | `blocks/AskUserQuestionForm.tsx` | `approvals/test_ask_user_question.py` — 提示原生 Claude 调用内置的 `AskUserQuestion`；结构化表单在 `ApprovalCard` 中渲染，选择一个选项并提交，挂起的引导被排空。真实 Claude 启动（900 秒上限）。 |
| ✅ | **独立的 `/approve/<id>` URL 流程** | `pages/ApprovePage.tsx` | `approvals/test_approve_page.py` — 挂起一个真实的门控推送 ASK（`approval_session` fixture），直接导航到 `/approve/<sid>/<eid>`，批准/拒绝排空相同的服务器端引导；另外对未知 id 进行已解析状态检查。 |
| ✅ | **Agent 信息 / MCP / 策略弹出框** | `components/AgentInfo.tsx` | `agents/test_agent_info_popover.py` — 打开头部弹出框，通过添加策略对话框添加注册表策略，看到标签，通过标签弹出框移除它；每一步都锚定到 `GET /v1/sessions/<id>/policies`。无需 LLM。 |
| ✅ | **添加子 Agent 对话框** | `shell/SubagentsPanel.tsx`, `shell/AddAgentDialog.tsx` | `agents/test_add_subagent_dialog.py` — 打开添加 Agent 对话框，选择一个 Agent，命名并提交，跳转到新的 `/c/<child>` 路由，并通过 `GET /v1/sessions/<parent>/child_sessions` 确认父→子链接。无需 LLM。 |
| ✅ | **持久化“不再询问”审批（非编辑工具）** | `blocks/ApprovalCard.tsx`, `server/routes/sessions.py` | `approvals/test_persistent_approval.py` — 提示原生 Claude 调用内置的 `WebFetch`；`ApprovalCard` 显示第三个**“批准且不再询问 github.com”**按钮（域范围限定，带有会话范围提示），点击发送 `{remember: true}`，挂起的引导被排空——证明记住裁决的 `addRules` 更新到达了被阻止的 WebFetch 调用。工具级回退（无主机）+ 资格门控仍由服务器集成（`test_sessions_permission_request_hook.py`）和 `ApprovalCard.test.tsx` 单元测试覆盖。真实 Claude 启动（900 秒上限）。 |

## 中优先级缺口

状态图例：✅ e2e 已覆盖 · 🧪 由 web vitest（`pnpm test`）覆盖 — e2e 增加价值有限 · ⬜ 仍然开放。

| 状态 | 功能 | 所在位置 | 覆盖情况 |
|---|---|---|---|
| 🧪 | **斜杠命令菜单** | `components/SlashCommandMenu.tsx` — 输入 `/` 自动补全技能/命令 | `web/src/pages/ChatPage.composer.test.tsx` 已锚定完整的菜单 UX（首项高亮、Tab/Enter 补全、ArrowDown 导航、`/model` 和 `/effort` 路由）。浏览器级 e2e 只会重新覆盖相同的逻辑，因此留给 vitest。 |
| ✅ | **文件/图片附件、粘贴、截图** | `pages/ChatPage.tsx` 编辑器（回形针 → 隐藏文件输入、粘贴、拖放） | `chat/test_composer_attachments.py` — 在隐藏输入上 `set_input_files` 附加文件，出现标签 + `移除 {文件名}` 按钮，点击移除清除它。ChatPage 编辑器的附加/移除路径没有 vitest 覆盖，且文件选择器无法单元驱动，因此这是仅浏览器部分。 |
| 🧪 | **模型选择器 / 成本路由控制** 在编辑器中 | `components/ai-elements/model-selector.tsx`, `components/CostRoutingControl.tsx` | 对于 e2e `hello_world` fixture 不可达：成本路由在 UI 中被禁用（`ChatPage.tsx` 中的 `{false && costRoutingEligible …}`），且仅适用于 `polly` Agent，模型选择器仅为 `claude-code-native-ui` 包装会话渲染（需要真实的 Claude 原生启动）。逻辑由 `CostRoutingControl.test.tsx` 和 `ChatPage.composer.test.tsx` 中的 `/model` 路由用例进行单元覆盖。如果成本路由重新启用，请重新评估。 |
| 🧪 | **Monaco 中的代码编辑 / diff 查看器** | `shell/MonacoCodeEditor.tsx`, `MonacoDiffViewer.tsx` — 自动保存已测试但 diff 视图未测试 | Diff 视图无法在此测试框架中驱动：diff 按钮仅在文件位于 `GET .../changes`（`isDiffAvailable`）时渲染，但 e2e 运行器通过 `omnigent.runner._entry` 生成，**没有** `RUNNER_WORKSPACE_ENV_VAR`，因此 `runner_workspace` 为 `None` → 没有文件系统注册表 → `/changes` 始终为 `[]`，`/diff` 无论种子数据如何都返回 404（经验验证）。要到达它需要 conftest 给运行器工作区亲和性（并解决 git 与快照基线语义）。Diff 逻辑本身有单元覆盖：`MonacoDiffViewer.test.tsx`（DiffEditor 接线，Monaco 被模拟）和 `FileViewer.test.tsx`（`?diff=1` 打开 + 切换 URL 同步）。直接编辑自动保存：`files/test_file_autosave.py`。 |
| ✅ | **重新连接 / 使用目录恢复对话框** | `shell/ReconnectSessionDialog.tsx`, `shell/ResumeWithDirectoryDialog.tsx` | 重新连接对话框在两层都有覆盖 — `sessions/test_sidebar_stop.py` 丢弃运行器 → “已断开连接，点击重新连接”横幅 → 点击 → 带有恢复命令的 `reconnect-session-dialog`，加上 `ReconnectSessionDialog.test.tsx`。使用目录恢复对话框的主机绑定启动路径没有 e2e（它需要测试框架不生成的已连接 `omnigent host` 守护进程 — 参见 `test_clone_session.py`），但有 `ResumeWithDirectoryDialog.test.tsx` + `WorkspacePicker.test.tsx` 的单元覆盖。 |
| ✅ | **主题切换** | `theme/ThemeModeMenu.tsx` | `sessions/test_theme_toggle.py` — 循环侧边栏主题按钮 系统 → 深色 → 浅色，每一步都锚定到 `<html>` `dark` 类和持久化的 `localStorage["web-theme"]`。以前在任何地方都没有覆盖：菜单在每个 Sidebar vitest 测试中都被模拟为 `null`，只有 `themeMode.test.ts` 中的纯辅助函数被测试。 |
| 🧪 | **账户菜单** | `shell/AccountMenu.tsx` | `web/src/shell/AccountMenu.test.tsx` — 锚定账户模式门控（关闭 / 加载中 / 无账户 → 不渲染任何内容；关闭时从不访问 `/auth/me`）、已登录 id、仅管理员可见的成员/策略链接 + `(admin)` 标记，以及更改密码 / 退出操作。浏览器 e2e 在这里不切实际：`AccountMenu` 仅在启用账户的认证部署上渲染，这需要*第二个*服务器（认证会使共享套件返回 401）+ 自己的运行器 + 登录 cookie 管道 — 如果将来需要该集成，请参见 `omnigent server` 的 `OMNIGENT_AUTH_PROVIDER=accounts` 路径。 |
| 🧪 | **提示历史（方向键回忆）** | `hooks/usePromptHistory.ts` | 回忆钩子由 `usePromptHistory.test.ts` 进行单元测试；只有编辑器内的 ArrowUp/Down 接线未进行 e2e 测试。 |
| 🧪 | **会话归档/取消归档** | `shell/Sidebar.tsx` — 固定/取消固定/删除/重命名已测试，归档未测试 | 行操作逻辑由 `Sidebar.archive.test.tsx` 进行单元覆盖；没有浏览器 e2e。 |
| ✅ | **侧边栏切换热键**（⌘⌥[ / ⌘⌥]） | `hooks/useSidebarToggleHotkeys.ts`, `shell/AppShell.tsx` | `sessions/test_sidebar_toggle_hotkeys.py` — 窗口级组合键从*聚焦的编辑器*折叠/重新打开会话侧边栏（`data-collapsed`）和工作区轨道（互补卸载），断言未发送的草稿保留（证明组合键切换不会窃取按键）。物理 `e.code` 匹配 + 修饰键门控仍由 `useSidebarToggleHotkeys.test.tsx` 进行单元覆盖。 |

## 较低优先级 / 管理与认证缺口

这些都比 e2e 更适合由 web vitest 覆盖：管理/认证页面受账户门控（e2e 受与账户菜单相同的测试框架限制阻止），语音无法在 CI 中用真实麦克风驱动，其余是纯组件/钩子逻辑。状态图例：🧪 vitest 已覆盖 · ⬜ 开放 · ⛔ 未接入应用。

| 状态 | 功能 | 所在位置 | 覆盖情况 |
|---|---|---|---|
| 🧪 | **管理：成员页面**（邀请、密码重置、删除用户） | `pages/MembersPage.tsx` | `pages/MembersPage.test.tsx` — 管理员门控（加载中 / 非管理员 / 未认证 → `/login`）、成员表 + 角色徽章、重置/移除禁用规则、删除确认 + 邀请 + 重置流程锚定到模拟的 `accountsApi`。e2e 不切实际（账户门控 — 需要第二个认证服务器）。 |
| 🧪 | **管理：策略页面** | `pages/PoliciesPage.tsx` | `pages/PoliciesPage.test.tsx` — 管理员门控、策略列表（处理器/禁用徽章/参数）、启用切换、删除确认、从注册表添加，react-query 策略钩子被模拟。e2e 不切实际（账户门控）。 |
| 🧪 | **认证：登录 / 注册 / 设置** | `pages/LoginPage.tsx`, `RegisterPage.tsx`, `SetupPage.tsx` | `LoginPage.test.tsx`（开放重定向防御）+ 新增 `RegisterPage.test.tsx` / `SetupPage.test.tsx` — 邀请门控、密码匹配/长度验证、成功导航、错误显示、Setup 的 409 → `/login` 跳转。e2e 不切实际（认证门控）。 |
| 🧪 | **语音/音频输入**（麦克风按钮） | `components/ComposerMicButton.tsx` | `components/ComposerMicButton.test.tsx` — 模拟 Web Speech `SpeechRecognition` 构造函数以驱动空闲/录音切换、转录传递、禁用保护和权限拒绝提示；没有语音支持则不渲染任何内容。e2e 无法驱动真实麦克风。`ai-elements/{transcription,audio-player,voice-selector,speech-input,mic-selector}` 套件**在应用中没有被任何地方导入**（⛔）。 |
| ⛔ | **富消息块**（web 预览、JSX 预览、思维链、测试结果） | `ai-elements/*` | 未接入应用 — 0 个导入者。渲染器仅使用 `ai-elements/{code-block,message,reasoning,shimmer,conversation}`；`message`/`reasoning` 有单元测试，文本路径由 `messages/test_message_render_parity.py` 进行 e2e 覆盖。测试这些命名块将测试一个供应商套件，而不是产品。 |
| 🧪 | **面板调整大小手柄** | `hooks/useResizable{Panel,Sidebar,CommentsPanel,InlinePanel}.ts` | 所有四个钩子都有专门的单元测试（`useResizable*.test.tsx`）覆盖拖拽/钳制/持久化数学；e2e 不增加任何价值。 |

## 覆盖良好的领域（无需操作）

侧边栏操作、Fork/克隆、评论（添加/编辑/删除/收件箱/实时/Markdown+Monaco 编辑器）、协作存在感与实时、3 个测试框架的渲染一致性、移动端 FAB/抽屉、启动会话配置（权限模式、测试框架、工作树、文件夹）。
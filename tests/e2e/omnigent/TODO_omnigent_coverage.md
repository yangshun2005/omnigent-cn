# `--omnigent` 示例 YAML 覆盖：已知差距

与 `test_run_omnigent_example_agents.py` 和 `test_run_omnigent_adapter_rejections.py` 配套。追踪 e2e 审计暴露的差距——真实的适配器差距，而非单个 YAML 的错误。每个差距都有一个标记为 xfail 的测试用例，因此当修复后，测试会自动转为通过。

## 已修复

### 已修复 — `cancellable_function` 工具运行器被拒绝

原始症状：前向转换器将每个本地工具包装在 `FunctionTool(callable=...)` 中，但 `CancellableFunctionTool` 接受的是一个**运行器**——一个带有 `.start(args, on_complete)` 方法的类实例，而不是普通的可调用对象。导致 `agent_with_tools.yaml` 在规范加载时失败，报错 *"resolves to non-callable SleepToolRunner"*。

解决方案（harness 契约迁移的步骤 (c)）：运行器协议形态被完全移除。每个 `@tool` / `type: function` 都是普通可调用对象；可取消行为通过 `sys_call_async` + `sys_cancel_task` 流转。前向转换器现在对 `CancellableFunctionTool` / `type: cancellable_function` 进行快速失败拒绝，并附上指向新形态的迁移提示。示例 YAML 和 `examples/_shared/tool_functions.py` 在同一变更中完成迁移。

### 已修复 — 差距 1：基于模型名称的 harness 自动选择

纯 omnigent CLI 会根据模型前缀自动选择 harness：`databricks-claude-*` → `claude-sdk`，`databricks-gpt-*` → `openai-agents` 等。`--omnigent` 适配器的验证器拒绝没有显式 `harness:` 字段的规范，因此每个依赖纯 omnigent 自动选择的 YAML 都在规范加载时失败：

```
invalid agent spec synthesized from omnigent YAML:
  executor.config.harness: required when executor.type is
  'omnigent' — must be one of ['claude-sdk', 'codex',
  'openai-agents', 'pi']
```

修复：在 `omnigent.spec.omnigent` 中添加了 `_infer_harness_from_model` 辅助函数，带有 `_HARNESS_FOR_MODEL_PREFIX` 查找表。`_translate_executor_from_def` 在没有显式或父级 harness 时将其作为最终回退调用。omnigent CLI 的 `_apply_overrides_to_yaml` 不再注入硬编码的 `_AP_DEFAULT_HARNESS = "openai-agents"` 回退——该补丁阻止了适配器的自动选择触发（它看到的是 CLI 已烘焙默认值后的 YAML）。

由单元测试 `test_harness_auto_picks_from_model_prefix`（针对 claude/gpt 变体参数化）和 e2e 用例 `simple_chat` 及 `agent_with_subagent_session` 覆盖。

### 已修复 — 差距 7：标准 omnigent 策略可调用对象在 Omnigent 下无法工作

`resolve_function_policy` 现在在加载时检测旧版 `(content, phase)` 可调用对象，并将其包装在 `_omnigent_legacy_shim` 中——一个单参数适配器，将引擎的评估对象解包为 `(content, phase_string)`，然后转发给原始可调用对象。该 shim 是透明的：返回值和异常原样传播。

示例可调用对象（`examples.tool_functions.block_long_sleep` 等）在此修复落地前已重写为现代单参数签名，因此不再触发 shim 路径。该 shim 的存在是为了保护任何尚未迁移的用户编写的 omnigent 风格策略可调用对象。

### 已修复 — 差距 2：父级到内联 AgentTool 的 `harness:` 传播

`coding_supervisor_with_forks.yaml` / `agent_with_subagent_session.yaml` 中的内联 AgentTool 声明了 `prompt:`、`os_env:`、`tools:`，但省略了 `executor:`，期望父级的 harness 向下传递。适配器的 `_agent_tool_to_sub_spec` 传播了 `parent_profile` 和 `parent_os_env`，但**没有**传播 harness。每个子规范都触发了 `harness-required` 验证器：

```
sub_agents['worker_a'].executor.config.harness: required when
executor.type is 'omnigent' — must be one of [...]
```

修复：`_agent_tool_to_sub_spec` 和 `_translate_executor_from_def` 现在接受 `parent_harness`。harness 解析顺序为 (1) 显式子级 `executor.harness`，(2) parent_harness，(3) 对解析后的模型调用 `_infer_harness_from_model`。重要的是，传播的是**有效的**父级 harness（自动选择后），而非原始 YAML 值——因此仅声明 `model: databricks-gpt-5-4-mini` 的父级会自动选择 `openai-agents`，并将该具体 harness 传递给其子级。

由单元测试 `test_inline_agent_tool_without_executor_inherits_parent_harness` 和 `test_inline_agent_tool_explicit_harness_wins_over_parent`，以及 e2e 用例 `agent_with_subagent_session` 和 `coding_supervisor_with_forks` 覆盖。

## 未解决的差距

### 差距 3 — `examples/agent_with_os_env.yaml` 需要 Linux

不是适配器缺陷：该示例附带 `sandbox: linux_bwrap`，仅在安装了 bwrap 的 Linux 主机上有效。与 `--omnigent` 无关。需要环境感知的示例或按操作系统区分的测试覆盖。

### 差距 4 — `agent_with_uc_tools.yaml` 未测试

UC catalog 函数可能或可能无法通过适配器干净地往返。在 e2e 落地之前需要一个最小的真实 UC 函数夹具。

### 差距 5 — `terminal_workers.yaml` harness 未知

使用 `harness: open-responses`，该值不在适配器验证器的允许列表中（`['claude-sdk', 'codex', 'openai-agents', 'pi']`）。预期在规范加载时以 harness-required 错误失败，但适配器将 `harness` 作为普通字符串读取，因此实际错误不明确。需要调查。

### 差距 8 — 无法按名称禁止特定子代理

如果您的 omnigent YAML 声明了一个名为 `worker` 的子代理工具，并且您想要一个拒绝调用它的策略，自然的写法是 `match_tools: [worker]`。这在 Omnigent 下不起作用。子代理通过通用的 `sys_session_send` 工具调用，而非直接按名称调用，因此策略引擎看到的工具名称是 `sys_session_send`，`worker` 过滤器永远不会匹配。

当前的变通方法：针对 `sys_session_send` 编写策略，并从调用的参数中读取子代理名称。这可行但不直观，遵循 omnigent 文档的作者不会预期到这一点。

**修复选项**：(1) 在翻译时将 `match_tools: [worker]` 重写为过滤 `sys_session_send` + 参数检查的策略，或 (2) 将每个子代理暴露为独立的一等工具名称，使调用点与 YAML 匹配。选项 2 更干净，但涉及更多生成路径。

### 已修复 — 差距 6：在顶层代理上注册 FunctionTool 时 `--omnigent` 挂起

**根本原因**：适配器为 YAML 中的每个用户 FunctionTool / CancellableFunctionTool 合成 `LocalToolInfo.language = "omnigent-python-callable"`。`load_local_python_tools` 有意跳过 `language != "python"` 的条目（它只加载磁盘上 `tools/python/*.py` 中的工具），因此这些工具通过 `_build_omnigent_tool_schemas` 被**通告**给内部 harness，但从未在 Omnigent 的 `ToolManager` 上**注册**。当 harness 的 LLM 调用其中一个时，`_tool_executor` 桥接调用 `context.call_tool`，该调用落入 `await_tool_output`（客户端隧道路径）并永远等待一个不存在的客户端。

**修复**（在工具执行器桥接中）：桥接获取 `AgentDef` 并直接分发用户工具：

- `FunctionTool` → 直接调用 `tool.callable(**args)`（同步：在线程池中；异步：在当前事件循环中等待）。
- `CancellableFunctionTool` → 通过 `asyncio.Future` 将运行器的 `start(args, on_complete)` 回调风格 API 适配为可等待对象，以 300 秒超时作为保护。
- 代理平面内置工具（`check_task`、`sys_session_send` 等）→ 仍通过 `context.call_tool` → `ToolManager` 路由。

TOOL_CALL 策略执行得以保留：桥接现在在分发**之前**调用 `context.enforce_tool_call_policy(tool_name, args)`，因此 Omnigent 原生工具循环应用的相同防护措施也在此处生效。在 DENY 时，哨兵值作为工具输出返回，而非调用真实的可调用对象。工作流将执行钩子连接到 `_enforce_tool_call_policy`，使用已构建的 `PolicyEngine`。

验证方式：
- `examples/agent_with_tools.yaml`（移除 xfail，通过 `--omnigent` 配合 claude-sdk harness 端到端通过）。
- `tests/e2e/omnigent/test_run_omnigent_policy_enforcement.py::test_policy_denies_tool_call_by_name`（真实的 `omnigent run --omnigent -p "what is 6 + 6?"` 子进程，带有通过 `action: deny` 策略限定到 `calculate` 的 `type: function` 策略；断言 LLM 确认了拒绝且 "12" 从未出现在输出中——工具被短路，而非分发）。
- 完整的拒绝 + 正常路径 e2e 扫描：11/11 通过，约 125 秒，针对真实的 Databricks 网关。
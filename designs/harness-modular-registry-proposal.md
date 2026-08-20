# 原生 Harness 插件接口（模块化注册表提案）

状态：阶段 1 已完成（2026-07-31）；阶段 2（社区 + Web）待定。
不取代任何内容；扩展 `designs/harness-plugin-interface.md`。

## 问题

Omnigent 目前支持将**无头 / SDK harness** 作为社区插件（参见
`designs/harness-plugin-interface.md`）。像 `omnigent-foo` 这样的包声明一个
`HarnessContribution` 入口点，填充 `harness_modules` / `aliases` /
`install_specs`，核心代码会以通用方式接入——因为 SDK harness 作为*纯数据*接入：
每个 harness 一个导入路径字符串，通过
`omnigent.runtime.harnesses._HARNESS_MODULES` 和 `runner/routing.py` 分发。

**原生（终端 / TUI）harness 不可插拔。** 原生 harness 将真实的供应商 CLI（Claude Code、Codex、Cursor、Pi、Goose 等）封装在 tmux/PTY 或本地服务器会话中，跟踪其转录，将输出镜像回 Omnigent，并协调认证 / 权限 / 恢复 / 中断。如今添加一个需要在约 10 个位置修改核心代码。注册表*拒绝*任何设置 `native_harnesses` 或 `native_agents` 的社区贡献：

```python
# omnigent/harness_plugins.py:716
if contribution.native_harnesses or contribution.native_agents:
    return (
        f"community harness plugin {entry_point_name!r} registers native terminal "
        "metadata, but community native terminal harnesses are not supported yet"
    )
```

`designs/harness-plugin-interface.md` § "Native TUI Harnesses" 已经指出了阻碍因素：*"runner、聊天恢复、CLI 命令、中断/停止以及内置代理种子路径不可插拔。"* 本提案将该列表转化为具体计划。

## 已可插拔的部分

**数据模型**已完成。`NativeCodingAgent` 是一个冻结的数据类，包含稳定的线格式元数据，贡献携带它们的元组，所有下游通过注册表访问器读取它们：

- `omnigent/harness_plugins.py` — `NativeCodingAgent`、`HarnessContribution`（字段 `native_harnesses`、`native_agents`）、`native_agents()`、`native_harnesses()`。
- `omnigent/native_coding_agents.py` — 按 `agent_name` / `harness` / `wrapper_label` / `terminal_name` 索引注册表行。
- `omnigent/_wrapper_labels.py` — 规范的包装标签字符串常量。
- `omnigent/harness_aliases.py` — 规范化（`native-pi` → `pi-native`）。

本提案不改变 `NativeCodingAgent` 的*形态*；它增加了一个行为侧信道，并重写了当前忽略它的分发逻辑。

## 不可插拔的部分——耦合清单

每个阻碍因素都是**命令式的按 harness 分发**，根据 `harness_name == "<x>-native"` 或 `native_agent.key == "<x>"` 进行分支，并内联执行 `import omnigent.<x>_native`。按中心分组：

### 1. Runner — `omnigent/runner/app.py`（约 10.1k 行）+ `omnigent/runner/native/orchestration.py`（约 6.5k）— 核心区域

阶段 0（#3148）将原生*构建器和镜像*从 `app.py` 移入 `omnigent/runner/native/orchestration.py`（通过 `omnigent/runner/native/__init__.py` 重新导出），使 `app.py` 从约 20.1k 行缩减至约 10.1k 行。命令式的按 harness *分发*仍然存在于 `app.py` 中；它现在调用导入的构建器，而不是本地定义的构建器。需要解耦的耦合点：

- **生成环境分发**（`app.py`，11 个分支）：`if harness_name == "<x>-native" and spawn_env is None: ... build_<x>_native_spawn_env`。
- **启动分发**（`app.py`，11 个分支）→ `_auto_create_<x>_terminal(...)`。
- **`_auto_create_<x>_terminal`** 函数（共 11 个）— 现在位于 `runner/native/orchestration.py` 中；每个函数导入自己的 `<x>_native_bridge` / `<x>_native_forwarder` / `<x>_native_permissions`，并连接转录转发器 + 权限/使用/压缩镜像，以及 `_supervise_*_bridges` 镜像（`_supervise_cursor_native_bridges`、`_supervise_goose_native_bridges`、`_supervise_hermes_native_bridges`、`_supervise_qwen_native_bridges`）。仍然是最主要的阻碍因素——拆分给了它一个归宿，但到达它的 `if key ==` 分发未变。
- **中断 / 停止分发**（`app.py`）→ `_handle_<x>_native_interrupt` / `_handle_<x>_native_stop` 闭包（保留在 `app.py` 中，未提取）。
- **终端路由分发**（`app.py`）：`terminal_name == "<x>"` → `_auto_create_<x>_terminal`。
- 加上 11 个 `*_NATIVE_TERMINAL_ROLE` 导入和成本弹窗桥接目录分发（均在 `app.py` 中）。

### 2. 原生启动 — `omnigent/cli.py`（约 14.5k 行）

每个原生 TUI 都是一个手写的 `@cli.command`（`claude`、`codex`、`opencode`、`pi`、`cursor`、`kiro`、`goose`、`hermes`、`antigravity`、`qwen`、`kimi`），每个都导入 `from omnigent.<x>_native import run_<x>_native` 并调用 `_reject_native_on_windows("<x>")`，使用字面量名称。没有注册表间接层生成这些。

### 3. 恢复 / 恢复重定向

- `omnigent/resume_dispatch.py:216`（`_dispatch_wrapper`）— 规范的 11 分支 `if native_agent.key == "<x>":` 链，每个都 `import run_<x>_native`。由 `omnigent resume` 使用。
- `omnigent/chat.py:1057`（`_redirect_native_resume_if_needed`）— 一个并行的、部分覆盖（11 个中的 6 个）的恢复重定向，基于 `native_agent.key`，带有手写的 `_run_<x>_native_resume_redirect` 辅助函数。

### 4. 内置 `*-native-ui` 代理种子 — `omnigent/server/app.py`

`_ensure_default_agents` 调用 11 个硬编码的 `_ensure_default_<x>_agent(...)`，每个都配对一个 `_build_<x>_native_bundle()`，后者导入 `_materialize_<x>_agent_spec`。`omnigent/db/utils.py:builtin_agent_id` 和 `omnigent/session_import/local.py` 依赖于固定的内置名称。

### 5. 与注册表并行的枚举（应从注册表*派生*）

- `omnigent/spec/_omnigent_compat.py:88` — `OMNIGENT_HARNESSES` / `OMNIGENT_HARNESS_ALIASES` 冻结集合重新列出所有原生 id + `native-*` 别名。
- `omnigent/onboarding/harness_readiness.py` — 按系列划分的冻结集合，用于门控就绪/认证。
- `omnigent/onboarding/harness_install.py:219` — `_HARNESS_NAME_TO_KEY`。
- `omnigent/model_override.py` / `omnigent/model_catalog.py` — `*_FAMILY` / `_CURSOR_HARNESSES` 冻结集合。
- `omnigent/server/routes/sessions.py` — `_FORK_HISTORY_NATIVE_HARNESSES`、`_CURSOR_FORK_HISTORY_HARNESSES`、按 harness 的包装标签/模型常量，以及 fork/switch 门控。
- `omnigent/runner/resource_registry.py` — 11 个 `*_NATIVE_TERMINAL_ROLE` 常量 + 原生角色状态集合。
- `omnigent/runtime/harnesses/__init__.py:36` — 一个**死** `_HARNESS_MODULES` 字面量，列出每个 `<x>-native` 模块（在 `:152` 处被覆盖）。删除。

### 6. Web 镜像 — `web/src/lib/`

`nativeCodingAgents.ts` 复制了所有 11 行 + 别名；`forkHarness.ts`、`AgentCard.tsx`（图标切换）以及 `sessionStop.ts` / `sessionCapabilities.ts` / `codexPlanMode.ts` 硬编码了包装标签字面量。真正可社区贡献的原生 harness 需要 Web 由 `GET /v1/harnesses` 驱动，而不是字面量。

## 设计：一个 `NativeHarnessProvider` 行为接缝

镜像 SDK harness 提供*一个导入路径*（`harness_modules[id]`）的方式。原生 harness 提供一小套生命周期钩子的导入路径，这些钩子目前由分发中心硬编码。`NativeCodingAgent` 保持为纯数据身份行；行为存在于一个兄弟提供者中，延迟解析（遵循插件导入规则——`get_contribution()` 必须保持轻量导入）。

```python
# omnigent/harness_plugins.py (新增)
@dataclass(frozen=True)
class NativeHarnessProvider:
    """原生 harness 生命周期钩子的导入路径。

    每个值都是一个点分路径，在分发时延迟解析，因此
    get_contribution() 永远不会导入 runner/CLI/provider 栈。
    """
    key: str                       # 匹配 NativeCodingAgent.key
    run_native: str                # "...:run_<x>_native"  (CLI + 恢复启动)
    auto_create_terminal: str      # "...:auto_create_<x>_terminal"  (runner)
    spawn_env_builder: str | None = None   # "...:build_<x>_native_spawn_env"
    interrupt_handler: str | None = None   # "...:handle_<x>_native_interrupt"
    stop_handler: str | None = None        # "...:handle_<x>_native_stop"
    materialize_agent_spec: str | None = None  # "...:_materialize_<x>_agent_spec"
    bridge_dir: str | None = None          # "...:bridge_dir_for_session" (成本弹窗)
```

添加到 `HarnessContribution`：

```python
    native_providers: tuple[NativeHarnessProvider, ...] = ()
```

并在 `omnigent/harness_plugins.py` 中添加访问器：

```python
def native_providers() -> tuple[NativeHarnessProvider, ...]: ...
def native_provider_for_key(key: str) -> NativeHarnessProvider | None: ...
```

一个小的解析器（新增 `omnigent/native_dispatch.py`）使用 `importlib` 将点分路径转换为可调用对象，按路径缓存，因此每个中心调用 `resolve(provider.run_native)(server=..., session_id=..., args=...)` 而不是 `if/elif` 分支。`run_native` 必须接受统一的 `(*, server, session_id, extra_args: tuple[str, ...])` 签名——各 harness 的 `run_<x>_native` 函数已经接近统一，因此这主要是关键字参数规范化，而不是重写。

### 签名规范化

唯一真正的 API 变更：目前 `run_claude_native(claude_args=...)`、`run_pi_native(pi_args=...)` 各自以不同的方式命名其透传参数。提供者接缝要求统一的拼写（`extra_args`）。保留现有函数，添加接受 `**kwargs` 的薄包装器，或使用向后兼容别名重命名参数，持续一个发布周期（根据 CLAUDE.md 弃用策略，注明目标发布版本）。

### 重写每个中心

| 中心 | 当前 | 之后 |
|---|---|---|
| `resume_dispatch.py` `_dispatch_wrapper` | 11 个 `if key ==` 分支 | `resolve(provider.run_native)(...)` |
| `cli.py` 原生子命令 | 11 个 `@cli.command` 函数 | 循环遍历 `native_agents()`，每个注册一个 Click 命令；`_reject_native_on_windows` 读取行 |
| `runner/app.py` 启动 + 终端路由 | 11 个分支 → `_auto_create_<x>_terminal` | `resolve(provider.auto_create_terminal)(...)` |
| `runner/app.py` 生成环境 | 11 个分支 | 设置时 `resolve(provider.spawn_env_builder)(...)` |
| `runner/app.py` 中断/停止 | 各 11 个分支 | `resolve(provider.interrupt_handler / stop_handler)(...)` |
| `chat.py` 恢复重定向 | 6 个分支 | 合并到同一个提供者 `run_native`；删除按 harness 的重定向辅助函数 |
| `server/app.py` 种子 | 11 个 `_ensure_default_<x>_agent` | 循环遍历 `native_agents()`，通过 `provider.materialize_agent_spec` 物化 |
| 枚举（§5） | 冻结集合/字典 | 从 `native_agents()` / 能力标志派生 |

### 能力驱动的行为（替换临时的冻结集合）

§5 中的几个集合编码*行为*，而非身份——例如 `_FORK_HISTORY_NATIVE_HARNESSES`（"重建 fork 转录"）和 `_CURSOR_FORK_HISTORY_HARNESSES`（"将历史重放为文本前言"）。这些应成为 `HarnessCapabilities` 上的字段（该类型已存在并在 `tests/test_harness_capabilities.py` 中断言）——例如一个 `fork_history: Literal["none","rebuild","preamble"]` 轴——这样服务器读取能力而不是手维护集合中的成员资格。这也为 `/v1/harnesses` 提供数据，使 Web 可以停止硬编码 `forkHarness.ts`。

### 验证器翻转

一旦中心通过注册表解析，将 `_validate_community_contribution` 中的硬拒绝替换为正向验证：

- 每个 `native_agent.key` 都有匹配的 `native_provider.key`；
- 提供者导入路径以 `COMMUNITY_MODULE_PREFIX` 开头（与 `harness_modules` 相同的规则）；
- 原生代理身份值不与现有贡献冲突（`_native_agent_identity_values` 检查已存在——保留）；
- `run_native` 和 `auto_create_terminal` 非空。

## 分阶段实施

这是一个**重大重构，而非小扩展**。现实路径是先进行内部重构（内置原生 harness 继续留在核心中，但通过通用接缝路由），然后是一个薄薄的后续工作，向社区包开放。

### 阶段 0 — 准备：拆分过大的分发文件

重构集中在已经过大而无法安全编辑的文件中。目标是**每个文件 < 10k 行**。在添加接缝之前，将原生特定代码划分到内聚模块中，使提供者重写触及具有清晰边界的小文件。这是保持行为不变的，并且可以独立审查/合并。每次提取都是机械移动 + 导入修复，由现有测试套件和 `pre-commit run --all-files` 验证。无行为变更；暂不移除 `if key ==` 分支。

已完成：

- **`cli.py`** ✅（#3047）— 原生子命令主体移入 `omnigent/cli_native.py`（它们已经委托给 `run_<x>_native`）；`cli.py` 注册它们。`cli.py` 现在为 9.6k 行；`cli_native.py` 为 1.3k。
- **`server/routes/sessions.py`** ✅（#3097）— 拆分为一个门面（`sessions.py`，现为 7.8k），星号导入一个实现包（`omnigent/server/routes/_sessions/`：`common.py`、`helpers.py`、`orchestration.py`）。`create_sessions_router` 保留在门面中。
- **`runner/app.py`** ✅（#3148）— 原生构建器和桥接镜像（`_auto_create_*_terminal`、`_supervise_*_bridges`、转录转发器任务注册表、成本弹窗重新填充任务）移入 `omnigent/runner/native/orchestration.py`（约 6.5k 行），通过 `omnigent/runner/native/__init__.py` 重新导出；`app.py` 导入它们。`app.py` 从约 20.1k 行降至约 10.1k 行。作为单个 `orchestration.py` 落地，而非提议的 `terminals.py` / `supervise.py` / `interrupt.py` 三方拆分——如果模块仍然热点，接缝落地时可以进一步子拆分。`if key ==` / `if harness_name ==` 分发分支和中断/停止处理器闭包保留在 `app.py` 中（它们是阶段 1 重写的入口点），因此 `app.py` 仍略超 10k 目标。
- **`tests/runner/test_app_sessions_native.py`** ✅（#3149）— 约 19.0k 行的
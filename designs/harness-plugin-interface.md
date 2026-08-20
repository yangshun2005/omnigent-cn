# Harness 插件接口

Omnigent 现在通过 Python 入口点（entry points）发现可选的 Harness 支持。核心 `omnigent` 内置了 Harness 贡献。一个独立的包，例如 `omnigent-kimi`，可以添加 Harness ID、别名、运行器模块、安装元数据、模型环境管道和选择器标签，而无需将该 Harness 添加到默认安装中。

目标是：

- `pip install omnigent` 仅提供核心 Harness。
- `pip install omnigent-kimi` 为同一个 `omni` CLI 和服务器进程添加 Kimi 支持。
- 核心仍可为已知的可选 Harness ID 生成针对性错误：安装 `omnigent-kimi`。

## 包契约

可选 Harness 包在 `omnigent.community.harness` 组中声明一个入口点。社区 Harness 实现模块也必须位于 `omnigent.community.harness.*` 命名空间下；核心会拒绝尝试注册扁平包或覆盖内置 Harness 名称的插件。

```toml
[project]
name = "omnigent-foo"
dependencies = [
  "omnigent==0.3.0.dev0",
]

[project.entry-points."omnigent.community.harness"]
foo = "omnigent.community.harness.foo.plugin:get_contribution"
```

对于本地兄弟检出，保持包依赖正常，并将 uv 指向本地核心检出：

```toml
[tool.uv.sources]
omnigent = { path = "../omnigent-oss-2", editable = true }
```

如果插件位于核心仓库内部，相对路径应指向仓库根目录。如果它移动到兄弟仓库，请更新路径。路径错误是 uv 可能尝试构建 `omnigent @ file:///Users/<user>` 的原因。

## 注册表类型

公共接口位于 `omnigent.harness_plugins` 中：

```python
from omnigent.harness_plugins import HarnessContribution
from omnigent.harness_install_spec import HarnessInstallSpec
```

`HarnessInstallSpec` 有意位于 `omnigent.onboarding` 之外，以便插件可以在入口点发现期间被导入，而无需引入提供者/引导栈并造成导入循环。

### `HarnessContribution`

每个插件导出一个 `get_contribution()` 函数，返回 `HarnessContribution`。

```python
def get_contribution() -> HarnessContribution:
    return HarnessContribution(
        name="omnigent-foo",
        valid_harnesses=frozenset({"foo"}),
        harness_modules={
            "foo": "omnigent.community.harness.foo.inner.foo_harness",
        },
        aliases={
            "foo-code": "foo",
        },
        install_specs={
            "foo": HarnessInstallSpec(
                "Foo",
                "foo",
                package=None,
                install_hint="curl -fsSL https://foo.example/install.sh | bash",
                login_args=("login",),
                logout_args=("logout",),
            ),
        },
        harness_install_keys={
            "foo": "foo",
            "foo-code": "foo",
        },
        missing_install_package={
            "foo": "omnigent-foo",
            "foo-code": "omnigent-foo",
        },
        harness_labels={"foo": "Foo"},
    )
```

## 字段语义

`valid_harnesses`
: 插件安装后，规范验证接受的规范 Harness ID。

`harness_modules`
: 将每个规范 Harness ID 映射到创建 Harness 应用的子进程模块。`omnigent.runtime.harnesses` 将这些合并到 `_HARNESS_MODULES` 中。

`aliases`
: 由 `omnigent.harness_aliases` 规范化的用户可见拼写，例如 `foo-code -> foo`。

`install_specs`
: 插件提供的 CLI 安装/认证元数据，按安装键索引。使用 `omnigent.harness_install_spec` 中的 `HarnessInstallSpec`。

`harness_install_keys`
: 将 Harness ID 和别名映射到 `install_specs` 键。就绪性和预检检查使用此映射来决定 Harness 需要哪个 CLI 二进制文件。

`model_env_keys`
: 将 Harness ID 映射到启动器/规范生成用于模型覆盖管道使用的环境变量名。

`spawn_env_builders`
: 将无头 Harness ID 映射到可调用的导入路径。运行器调用此函数从代理规范构建每次生成的環境变量。

`missing_install_package`
: 将已知的可选 Harness 拼写映射到提供它们的包。即使插件未安装，核心也会使用此映射，以便验证和进程管理器错误可以提示 `pip install omnigent-foo`。

`harness_labels`
: 将规范 Harness ID 映射到 `GET /v1/harnesses` 返回的显示标签，并合并到 Web 选择器界面中。

## 运行时流程

1. Python 加载 `omnigent.community.harness` 中已安装的入口点。
2. `omnigent.harness_plugins.plugin_state()` 将内置贡献与每个插件贡献合并。
3. 规范验证检查 `accepted_harnesses()`，并使用 `missing_install_package()` 获取已知可选 Harness 的提示。
4. `omnigent.runtime.harnesses` 注册 `harness_modules()`。
5. 运行器启动路径为贡献的无头 Harness 查询 `spawn_env_builders()`。
6. 主机就绪性使用 `harness_install_keys()` 和 `install_specs()` 根据二进制文件门控基于 CLI 的贡献 Harness。
7. 服务器从 `harness_catalog()` 暴露 `GET /v1/harnesses`。
8. Web UI 将 `/v1/harnesses` 合并到 Harness 选择器界面中。

## 最小无头 Harness 检查清单

对于非原生 Harness：

- 创建一个独立的包，例如 `omnigent-foo`。
- 添加 `omnigent.community.harness` 入口点。
- 实现 `get_contribution()`。
- 填写 `valid_harnesses`、`harness_modules` 和 `aliases`。
- 如果 Harness 需要 CLI，添加 `install_specs` 和 `harness_install_keys`。
- 如果 Harness 需要规范派生的环境变量，添加 `spawn_env_builders`。
- 如果 Harness ID 应在插件安装前产生针对性的安装提示，在核心中添加 `missing_install_package` 条目。
- 将 Harness 实现模块移动到插件包中。
- 从内置贡献中移除 Harness ID 和模块。

## 原生 TUI Harness

此接口尚不支持社区原生终端 Harness。核心原生 Harness 仍使用内部注册表元数据，但运行器、聊天恢复、CLI 命令、中断/停止和内置代理种子路径不可插拔。设置 `native_harnesses` 或 `native_agents` 的社区插件在加载时会被拒绝，直到这些生命周期钩子端到端接通。

## 导入规则

入口点加载发生得很早，并且可能在其他核心模块仍在初始化时发生。插件 `plugin.py` 应保持顶层导入轻量：

- 安全：`omnigent.harness_plugins`、`omnigent.harness_install_spec`、常量、标准库；
- 有风险：`omnigent.onboarding.*`、`omnigent.cli`、服务器模块、运行器模块，或任何导入 `omnigent.harness_aliases` 的内容。

将重量级导入放在需要它们的可调用函数内部。例如，生成环境构建器可以在 `build_spawn_env()` 内部导入提供者/运行时辅助函数，但 `get_contribution()` 不应需要引导。

## 本地演示命令

兄弟检出演示：

```bash
cd /path/to/omnigent-oss-2
uv pip install -e .
uv pip install -e ../omnigent-foo

uv run python -c "from omnigent.harness_plugins import valid_harnesses; print('foo' in valid_harnesses())"
uv run python -c "from omnigent.runtime.harnesses import _HARNESS_MODULES; print(_HARNESS_MODULES['foo'])"
```

如果插件依赖仍指向已发布或错误的本地 `omnigent`，请在插件 `pyproject.toml` 中使用兄弟源码覆盖：

```toml
[tool.uv.sources]
omnigent = { path = "../omnigent-oss-2", editable = true }
```

对于已发布的包，移除本地源码覆盖，并发布两个兼容版本的发行版。

## 每个拆分 Harness 需要添加的测试

- 核心注册表默认排除可选 Harness。
- 核心验证/错误消息提示可选包。
- 安装或模拟入口点会添加 `valid_harnesses`、别名、安装规范和 Harness 模块。
- 就绪性/设置测试通过存根入口点发现来隔离仅核心行为，当可选包安装在开发环境中时。
- 两个社区插件不能声明相同的 Harness 拼写、别名或安装键。
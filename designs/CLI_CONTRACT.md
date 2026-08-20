# Omnigent CLI 输出契约

本文档规定了所有 `omnigent` 命令在终端输出时应遵循的契约，以确保整个 CLI 呈现为一致、具有品牌特色的产品。运行时逻辑分布在两个小模块中：

- **`omnigent/inner/ui.py`** — 样式层：共享控制台、品牌调色板/主题，以及状态/结构辅助函数。命令代码应导入此模块。
- **`omnigent/inner/wordmark.py`** — 品牌标识：Otto + "omnigent" 字标组合以及紧凑的单行品牌标识。由 `ui` 导入。

交互式 REPL 的头部使用独立的构建器（`omnigent/inner/banner.py`）——那是实时会话界面，不属于本非交互式契约的范畴。

## 核心规则：stdout 输出数据，stderr 输出装饰

所有其他规则均由此衍生：

- **stdout** 承载机器可读的输出——ID、路径、配置转储、`version` 字符串，以及任何脚本可能解析的内容。使用 `ui.console`（或 `click.echo`）输出。
- **stderr** 承载装饰和诊断信息——警告、错误、品牌横幅、加载动画、进度条。使用 `ui.err_console` / `ui.warn` / `ui.error` / 横幅辅助函数。

因此，`omnigent version | cat`、`omnigent config list | jq` 以及管道式一次性输出保持字节级纯净，而终端用户仍能在 stderr 上看到彩色和品牌标识。

**绝不**在新代码中手写原始 ANSI 转义序列或调用 `click.secho(fg=...)`。**绝不**将横幅或状态装饰打印到 stdout。

## 调色板

一个品牌强调色；语义颜色保持常规。在 `ui.py` 中定义为 `rich.theme.Theme`：

| 令牌            | 颜色               | 用途                                  |
| -------------- | ------------------ | ------------------------------------ |
| `omni.accent`  | `#F43BA6` 品红色   | 品牌——字标、标题、`==>`、加载动画 |
| `omni.success` | 绿色               | 成功 / 完成                          |
| `omni.warning` | 黄色               | 警告（stderr）                       |
| `omni.error`   | 红色               | 错误（stderr）                       |
| `omni.info`    | 青色               | 信息提示                             |
| `omni.muted`   | 暗色               | 元数据、次要文本                     |

`#F43BA6` 是 Otto 的品红色——唯一来源是 `omnigent.inner.mascots.MASCOT_ART_COLOR`，通过 `ui.ACCENT` 重新导出。`scripts/install_oss.sh` 安装脚本使用相同的强调色（`\033[38;2;244;59;166m`），以确保安装器与工具保持一致。

## 辅助 API（`omnigent.inner.ui`）

状态行——一致的符号和颜色，正确的输出流：

```python
ui.step("正在安装 Omnigent")     # ==>  强调色   (stdout)
ui.success("已验证 omnigent")    #  ✓   绿色     (stdout)
ui.info("正在使用 ~/.omnigent")  #  ·   暗色     (stdout)
ui.warn("未找到 tmux")           #  !   黄色     (stderr)
ui.error("需要 uv")              #  ✗   红色     (stderr)
```

消息按原样输出（不会重新解析为 rich 标记），因此包含 `[...]` 的消息是安全的。

结构：

```python
ui.header("已配置的凭据")     # 粗体强调色章节标题
ui.kv("会话", "新会话")       # 对齐的标签 / 值行
ui.rule("设置")               # 水平强调色分隔线
tbl = ui.table(title="主机"); ...; ui.console.print(tbl)   # 品牌化表格
ui.console.print(ui.panel(body, title="注意"))              # 品牌化面板
```

需要时可直接使用原始流：`ui.console`（stdout）、`ui.err_console`（stderr）。

## 何时显示横幅

横幅输出绘制在 stderr 上，并通过 `ui.show_banner()` 进行 TTY 检测（在非 TTY 或设置了 `OMNIGENT_NO_BANNER` 时为空操作）：

- **完整组合标识** — `ui.print_landing(...)` — Otto + 字标，可选的渐变 / 标语 / 结尾语。这是高光时刻，仅保留给少数落地界面：
  - `omnigent --help`（顶层命令组，通过 `_OmnigentCLI.format_help`）
  - `omnigent setup`（首次运行体验）
  - 安装器横幅
- **无横幅** — 所有其他命令。常规命令（`version`、`upgrade`、`server status`、`config list` 等）输出时不带品牌标识，以保持 CLI 的简洁和可脚本化。我们刻意**不**在单个命令上添加品牌标识。

一个紧凑的单行品牌标识辅助函数（`ui.print_brandmark(subtitle=...)`，`✦ omnigent`）可供选择使用，但当前**未**接入任何命令——仅在特定界面明确需要轻量品牌标识时添加。

在 TTY 上直接执行 `omnigent` 会启动 REPL（带有独立的品牌化头部）；仅在非交互模式下回退到 `--help`，因此落地横幅自然会在那里出现。

## 门控与环境

| 条件                          | 效果                                         |
| ---------------------------- | ------------------------------------------ |
| stdout/stderr 非 TTY         | 无横幅；rich 不输出颜色（数据纯净）          |
| 设置了 `NO_COLOR`            | rich 渲染为单色（标识仍显示）                |
| `OMNIGENT_NO_BANNER` 为真值  | 即使在 TTY 上也不显示横幅/品牌标识           |
| `OMNIGENT_NO_SPINNER` 为真值 | 不显示启动加载动画（已有功能）               |

## 添加新命令——检查清单

1. `from omnigent.inner import ui`（如果模块对导入成本敏感，则在命令体内延迟导入）。
2. 通过 `ui.console.print` / `click.echo` 将**数据**打印到 stdout。
3. 通过 `ui.step/success/info` 打印**状态**；通过 `ui.warn/error` 打印**问题**（这些会自动输出到 stderr）。
4. 使用 `ui.table()` / `ui.panel()` 构建表格/面板。
5. 仅当命令是落地/首次运行界面（`print_landing`）或只读品牌化命令（`print_brandmark`）时才添加横幅。脚本化/数据命令保持无横幅。
6. 不使用原始 ANSI，不使用 `click.secho(fg=...)`，不在 stdout 上输出装饰。
# 为 Omnigent 做贡献

感谢您对改进 Omnigent 的兴趣。欢迎提交 Issue 和 Pull Request。对于较大的更改，请先开启一个 Issue，以便我们讨论方案。

请不要在 Issue、测试、示例或日志中包含机密信息、内部 URL、客户数据或私有配置。

## Issue 优先级排序

我们对开放的社区 Issue 进行排序，以便维护者首先看到最重要的工作。该排序是一种分流辅助手段，而非交付承诺或路线图承诺。

LLM 会读取 Issue 的标题、正文和标签，并对其类型、严重性和影响领域进行分类。它不会直接分配最终优先级。优先级来自确定性的算术计算：

```text
得分 = 严重性分值 × 组件权重 + 社区需求分值
```

| 信号 | 当前处理方式 |
| --- | --- |
| 严重性 | S0=100，S1=60，S2=30，S3=10。它捕获影响和范围。 |
| 组件 | 最高匹配区域权重，当前为 0.9–1.4。 |
| 社区需求 | GitHub `+1` 反应最多增加 15 分，上限为 12 个反应。 |
| 需要信息 | 标记为 `needs-info` 的 Issue 在缺失信息到达之前得分为零。 |

得分映射到优先级标签如下：

| 优先级 | 得分 |
| --- | ---: |
| `P0-critical` | 100 或更高 |
| `P1-high` | 60–99.99 |
| `P2-medium` | 25–59.99 |
| `P3-low` | 低于 25 |

年龄、就绪状态和重复计数调整目前未启用。组件重要性是一个独立的信号，因此不会仅仅因为 Issue 影响特定工具或子系统而提高严重性。

当模型缺少上下文时，维护者可以纠正严重性、组件或优先级标签。自动化会保留这些覆盖设置，不会用其自身的建议替换维护者设置的优先级。当 Issue 发生变化时，队列会重新运行，而未更改的 LLM 分类会被重用。

对于 Bug，请包含观察到的影响、复现步骤、Omnigent 版本、平台以及受影响的工具或认证模式。对于功能请求，请描述用户问题和预期影响范围。当现有 Issue 对您很重要时，请使用 `+1` 反应；普通评论不计为投票。

评分配置和组件映射公开在
[`default_scoring.json`](.github/triage_v2/src/issue_prioritization/default_scoring.json)
和 [`areas.json`](.github/areas.json) 中。

## 开发环境设置

这是一个 Python 包，在 `web/` 下有一个可选的前端。使用
[`uv`](https://docs.astral.sh/uv/) 进行本地开发：

**支持的开发操作系统：macOS 或 Linux。** 原生 Windows 不支持开发——一些测试依赖项仅支持 POSIX（`pexpect`/`pyte` 在 Windows 上被排除），一些模块导入 POSIX 标准库或在导入时调用 `os.getuid()`，并且 `pre-commit` 钩子假定 Unix `.venv/bin/` 布局，因此 `pytest` 和 `pre-commit` 无法在原生环境中通过。在 Windows 上，请使用 **WSL2（Ubuntu）** 并克隆到 **Linux** 文件系统（`~/…`，而不是 `/mnt/c`）；这与 CI 匹配。Git Bash 不够用——它运行的是原生 Windows Python。

首先安装本地先决条件：

- [`uv`](https://docs.astral.sh/uv/getting-started/installation/) 用于 Python 环境和依赖管理。
- `tmux`，本地主机启动的原生 Claude/Codex 终端需要它（macOS 上使用 `brew install tmux`，Debian/Ubuntu 上使用 `apt install tmux`）。
- `bubblewrap`（`bwrap`），**仅限 Linux**，用于对这些原生 Claude/Codex/Pi 终端进行操作系统沙箱化（Debian/Ubuntu 上使用 `apt install bubblewrap`）。macOS 使用内置的 `seatbelt` 沙箱，不需要额外安装。
- 在 `web/` 上工作时，需要 Node.js 22 LTS 或更新版本以及 `pnpm`（通过 `corepack enable` 或 `npm install -g pnpm` 安装）。
- 推荐使用 Rust 工具链来运行 `omnidev` 本地开发监督程序。

```bash
git clone https://github.com/omnigent-ai/omnigent.git
cd omnigent

uv python install
uv venv --python "$(cat .python-version)"
uv sync --extra all --group dev
source .venv/bin/activate    # 或者在所有命令前加上 `uv run`
```

仅仓库依赖使用 PEP 735 组：`lint` 用于静态检查和代码生成，`test` 用于 pytest，`dev` 用于两者。产品功能保持为可安装的额外选项。普通的 `uv sync` 默认不安装任何组。

常用检查：

Pyrefly 是仓库的规范 Python 类型检查器。

```bash
uv run --no-sync pytest                      # Python 测试（e2e/live 默认跳过）
uv run --no-sync ruff check . && uv run --no-sync ruff format --check .
uv run --no-sync pyrefly check               # Python 类型检查（核心和客户端 SDK）
uv run --no-sync pre-commit run --all-files
```

当修改 `web/` 时：

```bash
cd web && pnpm install && pnpm run lint && pnpm run type-check && pnpm run build
```

当修改 `editors/vscode/` 时：

```bash
cd editors/vscode && pnpm install && pnpm run type-check && pnpm run test && pnpm run build
```

## 本地运行

从 [测试](#测试) 中描述的最小的相关自动化测试开始。对于全栈手动测试，请使用 `omnidev`。

### 推荐：使用 `omnidev` 进行工作树安全测试

`omnidev` 在一个终端中运行当前检出目录的服务器、主机和 Vite 前端。每个检出路径（包括每个工作树）都获得隔离的状态、配置、数据库、构建产物、日志和自动分配的端口，因此它可以与您正常的 Omnigent 安装和其他工作树并行运行。

从最新的检出目录安装一次监督程序：

```bash
cargo install --path dev/omnidev --force
```

然后从您要测试的分支检出目录或工作树内的任何位置运行它。新的工作树需要先有自己的 Python 环境：

```bash
cd /path/to/omnigent-worktree
uv sync --extra all --group dev
omnidev
```

打开头部显示的确切 `ui` URL；不要假设 Vite 端口是 `5173`。`omnigent/` 下的 Python 更改会重新加载服务器和主机，而前端更改使用 Vite HMR。

通过透传运行针对开发 pod 的 CLI 命令，以便它们使用该检出目录及其隔离状态，而不是全局安装的 `omnigent`：

```bash
omnidev omnigent config show
omnidev omnigent agent list
```

保持 `omnidev` 在前台运行，并使用 `q` 或 `Ctrl-C` 退出，以便它关闭所有三个进程。在现有 Omnigent 会话中的交互式终端也可以工作；使用 `git rev-parse --show-toplevel` 确认其当前检出目录是您要测试的那个。

有关日志控制、干净状态测试、仅后端和 LAN 模式以及其他选项，请参阅 [`dev/omnidev/README.md`](dev/omnidev/README.md)。

### 手动三终端备选方案

当您需要单独运行或调试每个组件时，请使用手动流程。与 `omnidev` 不同，它不会隔离状态或分配端口。这些命令假定默认端口是空闲的：

```bash
# 终端 1：在 :6767 上的本地服务器
uv run omnigent server

# 终端 2：将您的机器注册为主机
uv run omnigent host --server http://localhost:6767

# 终端 3：前端开发服务器
cd web
pnpm run dev
```

从前端开发服务器打开 Vite URL，通常是 `http://localhost:5173/`。主机注册是让 Web UI 浏览您的文件系统并在您的机器上启动新会话的方式——没有它，Web UI 只能读取/继续。

`omni` 是 `omnigent` 的别名，因此 `omni host --server ...` 也可以工作。主机 URL 也可以按位置传递（`omnigent host http://localhost:6767`）。有关主机、工具和凭据的更多信息，请参阅 [README](README.md)。

### 一次性后端验证

当您想要从源代码检出目录验证 Python 后端和本地 API 服务器，而无需构建 Web UI、配置提供商凭据、创建会话或运行代理时，请使用此方法——对您的工作副本或当前 `main` 分支进行快速的服务器/API 冒烟检查。

[`scripts/backend-smoke.sh`](scripts/backend-smoke.sh) 自动化了此过程：

```bash
scripts/backend-smoke.sh              # 在端口 18080 上启动
PORT=18090 scripts/backend-smoke.sh   # 如果 18080 被占用，则覆盖端口
```

它将 `uv` 安装到一个一次性的工具链 venv 中，运行 `uv sync --frozen`，以仅 API 模式启动服务器（`OMNIGENT_SKIP_WEB_UI=true`），等待 `/health`，并对 `/`、`/health`、`/docs`、`/v1/agents` 和 `/v1/sessions` 进行冒烟测试——期望全部五个返回 HTTP `200`。如果任何检查失败，则退出码非零。

注意：

- **需要 `bash` 或 `zsh`**（脚本的 `#!/usr/bin/env bash` shebang 保证了这一点）；它不兼容 POSIX-`sh`。**还需要** Python 3.12+ 作为 `python3`、`git`、`curl` 以及对 PyPI 的网络访问。不需要提供商凭据。**适用于 Linux 和 macOS。**
- **完全隔离、一次性：** 每个构建产物——工具链和项目 venv、配置、数据、SQLite 数据库、构建产物、日志以及 `pip`/`uv` 缓存——都位于一个 `mktemp -d` 运行时目录下，退出时删除，因此运行永远不会触及您真实的 `~/.omnigent`、`~/.config` / `~/Library` 或包缓存。`HOME` 是主要的隔离手段（在 Linux 上重定向 `~/.config`，在 macOS 上重定向 `~/Library`）；显式的 `UV_*` / `PIP_*` / `OMNIGENT_*` 覆盖设置固定了工具链和应用状态，与操作系统无关，并且设置了 `XDG_*`，以便您 shell 中已导出的 `XDG_*` 无法将状态重定向回您的真实主目录。
- **不涵盖的内容：** Web UI、移动访问、人工参与审批流程、提供商支持的会话或代理执行。在处理这些领域时，请使用上面的完整本地开发流程。

## 测试

更改 `omnigent/` 下行为的修改应附带测试，Bug 修复应添加一个在修复前失败的测试。纯重构、重命名、仅类型更改、依赖升级以及没有可观察行为变化的编辑不需要新测试。

优先选择覆盖更改的最小测试。区域套件中快速、专注的**单元测试**是默认选择，也是大多数更改所需要的。仅当行为真正跨越组件时才使用 `tests/integration/`，仅当单元测试无法捕获全栈流程时才使用 `tests/e2e/`——这些测试较慢且（对于 e2e）受网关限制，因此不要在单元测试可以胜任的地方使用它们。

将测试放在与您更改的区域匹配的套件中——大多数后端区域在 `tests/` 下镜像其源目录：

| 更改的区域（`omnigent/…`） | 测试套件（`tests/…`） |
| --- | --- |
| `server/` | `server/` |
| `runner/` | `runner/` |
| `runtime/` | `runtime/` |
| `tools/` | `tools/` |
| `inner/` | `inner/` |
| `llms/` | `llms/` |
| `db/` | `db/`（架构迁移尤其需要） |
| `policies/` | `policies/` |
| `repl/` | `repl/` |
| `entities/` | `entities/` |
| `stores/` | `stores/` |
| `host/` | `host/` |
| `spec/` | `spec/` |

两个跨领域套件位于这些之上：

- `tests/integration/` — 跨越多个组件（例如服务器 + 运行时）且未被任何单个区域的单元测试捕获的行为。
- `tests/e2e/` — 针对实时 LLM 驱动的全栈流程（会话、运行时、子代理调度、客户端工具隧道、传输、原生工具桥接、引导/取消）。这些测试较慢且受网关限制，因此请将它们保留给真正的端到端行为——但添加新用户可见功能的 PR **必须**包含至少一个 e2e 快乐路径测试（参见 `.github/copilot-instructions.md`）。

### 前端（`web/`）

前端更改遵循相同的期望，但使用不同的工具链：

- 添加或更新**同地 Vitest 测试**——一个 `*.test.ts`/`*.test.tsx` 文件，位于您更改的组件或模块旁边——并使用 `pnpm test` 运行它。
- **用户可见 UI 行为**的更改还需要在 `tests/e2e_ui/` 下进行 Playwright 测试。此要求由 `E2E UI Required` 检查机械地强制执行，因此 UI PR 在没有覆盖测试（或维护者豁免）的情况下无法合并——参见 `.github/workflows/e2e-ui-required.yml`。
- 仅样式/格式更改、没有流程变化的文案调整以及没有行为变化的重构可以豁免，与后端相同。

## 开发者来源证书

要为该仓库做贡献，您必须签署您的提交，以证明您有权贡献代码，并且代码符合开源许可证。如果您能证明 [DCO](DCO) 的内容，请在每个提交消息中添加 `Signed-off-by` 行：

```
Signed-off-by: Joe Smith <joe.smith@email.com>
```

请使用您的真实姓名——不接受化名/匿名贡献。如果您的 `user.name` 和 `user.email` git 配置已设置，`git commit -s` 会自动添加签名。每个 Pull Request 上的 DCO 检查强制执行此要求，因此未签名的提交将阻止合并。

## Pull Requests

- 从 `main` 分支，保持更改聚焦，并在相关时包含测试或文档。
- 使用 `git commit -s` 签署您的提交（参见上面的 [开发者来源证书](#开发者来源证书)）。
- **引用一个 Issue**（见下文）。
- 填写 PR 模板。对于 **UI / 前端更改**，请勾选“UI / 前端更改”框，并在 `Demo` 部分附加显示新行为的**视频或图片**，以便审阅者无需检出分支即可看到。

### 每个 PR 都需要一个 Issue

我们要求每个 Pull Request 都有一个 Issue。Issue 是工作被优先排序的方式，因此没有 Issue 的 PR 到达时未排序，等待时间更长。

在描述中引用它。使用哪个关键字取决于 PR 是否完成了该 Issue：

| 您的 PR | 写法 | 效果 |
| --- | --- | --- |
| 完成该 Issue | `Closes #123`（或 `Fixes` / `Resolves`） | GitHub 链接 PR 并在合并时关闭 Issue |
| 是迈向它的一步 | `Part of #123`（或 `Related to` / `Towards` / `Refs`） | Issue 保持打开 |

在适用时优先使用 `Closes`，因为 GitHub 会记录真实链接并为您关闭 Issue。对于部分更改，不要声称 `Closes`：请使用第二行的关键字之一，以便在完成工作之前不会关闭 Issue。您也可以从侧边栏的 **Development** 部分链接一个关闭 Issue，这与 `Closes` 关键字效果相同。

单独的 `#123` 是不够的。它创建了一个交叉引用，但没有说明此 PR 的任何信息，因此请将其与上述关键字之一配对。引用还必须指向一个 **Issue**：命名另一个 Pull Request 不算数，因为 PR 不是跟踪记录。

**您的更改还没有 Issue？** 先开一个，然后引用它。对于任何非平凡的事情，这也是更快的路径：它让维护者在您编写代码之前确认方案。

唯一的例外是没有用户可见行为的更改：纯 **重构 / 杂务**、**文档** 或 **测试 / CI** 工作。如果您的 PR 确实是这种情况，请在 *更改类型* 下勾选该框，则不需要 Issue。任何修复 Bug、添加功能或更改 UI 的内容都需要 Issue，即使它也涉及文档或测试。

机器人会在引用没有 Issue 的 PR 上评论一次。它永远不会关闭任何东西。

### 审查状态标签

两个标签跟踪轮到谁了。两者都由自动化管理，因此您无需应用它们。

| 标签 | 含义 |
| --- | --- |
| `waiting-on-author` | 维护者已留下反馈。PR 轮到您处理了。 |
| `waiting-for-review` | 您已回复。它回到审阅者的队列中。 |

审阅或评论您的 PR 的维护者会设置 `waiting-on-author`。当您推送提交、评论或回复审阅时，该标签会自动清除，并改为设置 `waiting-for-review`，这也会重新提醒您的审阅者。您无需请求重新审阅。

处于 `waiting-on-author` 状态 **7 天** 且没有回复或新提交的 PR 会被关闭，以保持审阅队列的可读性。这不是对更改的评判，并且是可逆的：评论 `/reopen`（见下文）。

**自 2026 年 8 月 5 日起**，维护者对新 Pull Request 遵循此流程。之前打开的 PR 正在单独处理，因此较旧的 PR 可能还没有这些标签；这并不意味着它被遗忘了。Issue 链接规则也只适用于在该日期或
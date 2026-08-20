# `tests/e2e/` — 前置条件与运行方法

这些测试会启动一个真实的 `omnigent` 服务器子进程，上传真实的 agent 捆绑包，并调用真实的 LLM API。它们通过 `pyproject.toml` 中的 `addopts = --ignore=tests/e2e` **被排除在默认的 `pytest` 运行之外**。要运行它们，您必须使用 `--llm-api-key`（以及可选的 `--profile`）显式选择加入。

## 始终在后台运行集成测试和单元测试

即使完全并行，e2e 测试套件也需要 5-10 分钟；单元测试套件并行运行需要 5-7 分钟。**切勿在前台运行中阻塞您的终端（或交互式 Claude Code 会话）** — 请将它们放到后台启动并进行监控：

```bash
# 模式：使用 `&` 启动，并通过 tee 输出到已知日志路径。`env -u`
# 会剥离宿主 shell 变量，以便生成的服务器仅能看到
# `--llm-api-key` 值（`live_server` 会将其重新注入到
# 子进程环境中，作为 OPENAI_API_KEY）。如果不进行剥离，父 shell 中
# 过期的 `OPENAI_API_KEY` 会静默覆盖测试标志的值。
#
# 将 $PROFILE 设置为您的 Databricks 配置文件名称（无默认值 — 请从
# ~/.databrickscfg 中选择一个已授权访问您要访问的 serving 端点的配置文件），
# 并将 $TOKEN 设置为该配置文件的新工作区 PAT
# （例如 `TOKEN=$(databricks auth token --profile
# "$PROFILE" | jq -r .access_token)`）。
(env -u DATABRICKS_TOKEN -u OPENAI_API_KEY \
  uv run --no-sync pytest tests/e2e/ \
    --llm-api-key="$TOKEN" --profile="$PROFILE" \
    -n 8 --dist=loadscope \
    --tb=line -q -rfs 2>&1 | tee /tmp/e2e.log) &

# 监控：轮询日志以获取最终摘要行，或使用 tail 跟踪
until grep -qE "passed in [0-9]|failed in [0-9]|short test summary" /tmp/e2e.log 2>/dev/null; do sleep 10; done
grep -E "passed in [0-9]|failed in [0-9]" /tmp/e2e.log | tail -1
```

这适用于**单元测试套件**（`uv run --no-sync pytest -n 8 --dist=loadfile`）和 e2e 套件。在 Claude Code 中，使用 `Bash(run_in_background=true)` 以及一个单独的、带有 `until grep -q ...` 轮询循环的 `Bash` 来等待终端标记 — 这种模式可以让助手继续处理其他工作，并将摘要作为单个通知呈现。

## 前置条件

### LLM 凭据 — 选择一种

**选项 A（首选）：Databricks 配置文件。** 推荐在已配置好 `~/.databrickscfg` 的机器上使用。通过 `<workspace-host>/serving-endpoints` 路由生成的服务器，并将捆绑包中的 `llm.model` 值重写为对应的 Databricks 服务模型（请参阅 `tests/e2e/conftest.py` 中的 `_DATABRICKS_MODEL_MAP`）。

```bash
export PROFILE=<your-profile>
TOKEN=$(databricks auth token --profile "$PROFILE" | jq -r .access_token)
uv run --no-sync pytest tests/e2e/ \
  --llm-api-key="$TOKEN" \
  --profile="$PROFILE" \
  -n 8 --dist=loadscope
```

**选项 B：OpenAI API 密钥。** 使用裸密钥在 `api.openai.com` 路由生成的服务器。捆绑包使用其原始的 `llm.model` 值（`gpt-5.4`、`gpt-4o`、`claude-sonnet-4-20250514` 等）。

```bash
export OPENAI_API_KEY=sk-...
uv run --no-sync pytest tests/e2e/ \
  --llm-api-key="$OPENAI_API_KEY" \
  -n 8 --dist=loadscope
```

### `PATH` 上的二进制文件

某些测试依赖于本地二进制文件。请安装您需要的任何二进制文件；缺少二进制文件的测试会单独跳过，而不会导致整个套件失败。

| 二进制文件 | 所需测试                                                                                                                               | 安装方法                                                |
|---------|---------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------|
| `tmux`  | `test_sys_terminal_e2e.py`、`test_repl_terminal_overview_e2e.py`、`tests/inner/test_terminal*.py`、`tests/terminals/`、`tests/tools/builtins/test_sys_terminal.py` | `brew install tmux` (macOS) / `apt install tmux` (Debian) |
| `claude` | `claude-sdk` harness 行（`test_per_harness_claude_sdk.py` 及任何 `[claude-sdk]` 参数化） | Anthropic Claude CLI — 请参阅 `claude-agent-sdk` 文档    |
| `codex`  | `codex` harness 行（`test_per_harness_codex.py`、`test_run_omnigent_coding_supervisor.py`）                              | OpenAI Codex CLI                                       |
| `pi`     | `pi` harness 行（`test_per_harness_pi.py`）                                                            | 内部 CLI — 请参阅项目文档                        |
| `databricks` | 仅在使用 `--profile <name>` 时需要                                                         | `brew install databricks` (macOS) / 官方安装程序 |
| `omnigent`（原 `ap`） | 少量遗留测试（`test_repl_approval_e2e.py`、`test_dispatch_fork_repl_e2e.py`）        | `uv sync` 通过 `uv run omnigent …` 提供 CLI。检查 PATH 上独立 `ap` 二进制文件的测试目前会跳过 — 这是与本目录无关的既有基础设施债务。 |

### Python 环境

- 在仓库根目录运行 `uv sync --extra all --group test` 可安装 pytest、其插件以及测试套件所依赖的运行时集成。
- 对于基于配置文件的后台运行，必须单独安装 `databricks` CLI；配置完成后，它将读取 `~/.databrickscfg`。

## 推荐调用方式

```bash
# 并行 + Databricks 配置文件（最快、最具代表性的路径）。
# 首先导出 PROFILE；该代码片段会使用它两次。
export PROFILE=<your-profile>
TOKEN=$(databricks auth token --profile "$PROFILE" | jq -r .access_token)
uv run --no-sync pytest tests/e2e/ \
  --llm-api-key="$TOKEN" \
  --profile="$PROFILE" \
  -n 8 --dist=loadscope
```

- `-n 8` 是在 12 核笔记本电脑上的经验最佳值 — 墙钟时间最快，且与 `-n auto`（12）的 flake 数量相同。`-n 4` 更稳定（零时序排序 flake；与 main 分支的失败集合完全匹配），但速度慢约 25%。如果您的宿主机有更多核心，可以调高。
- `--dist=loadscope` 将单个文件中的测试保持在同一 worker 上，以便会话范围的 `live_server` + agent 上传夹具在每个 worker 的每个文件中仅生成一次。
- `--profile <name>`（可选）通过指定 Databricks 工作区的 serving-endpoints 进行路由，并将捆绑包 `llm.model` 值重写为 Databricks 等效值。如果不使用，生成的服务器将访问 `api.openai.com`。

## 跳过原因速查表

当测试跳过时，请检查 `-rs` 摘要中的以下原因之一：

| 原因                                         | 修复方法                                                      |
|------------------------------------------------|----------------------------------------------------------|
| `tmux not installed; …`                        | 安装 tmux                                             |
| `tmux, pi, and provider API key required`      | 安装 tmux + pi 并设置 `OPENAI_API_KEY`（或 `--profile`）|
| `OPENAI_API_KEY not set`                        | `export OPENAI_API_KEY=…` 或传递 `--llm-api-key`        |
| `Integration tests require --integration flag` | 在 pytest 调用中添加 `--integration`             |
| `<harness>'s CLI not on PATH`                  | 安装指定的二进制文件（`claude` / `codex` / `pi`）     |
| `requires --profile <name>`                    | 传递 `--profile <name>`                                  |
| `test uses an LLM judge that hits api.openai.com directly` | 要么移除 `--profile`（这样 `--llm-api-key` 将用作 OpenAI 密钥），要么保留 `--profile` 并在 shell 中同时导出一个真实的 `OPENAI_API_KEY=sk-…`（不要通过 `env -u` 将其剥离）。默认跳过是为了避免每次 CI 运行都消耗 OpenAI 配额。 |

## 并行安全注意事项

- `patched_databrickscfg`（位于 `tests/e2e/omnigent/conftest.py`）在 `~/.databrickscfg.e2e-lock` 上获取跨进程 `FileLock`，用于备份 → 修补 → 恢复序列，因此 xdist worker 会在重写时串行化。不使用该夹具的测试可以自由并行。
- 少数测试仍会写入固定的 `/tmp/...` 路径（`test_harness_wrap_e2e.py`、`test_example_agent_with_os_env_fork.py`）。由于每个都是单个测试，它们自然串行化，但如果您添加也写入这些路径的新测试，则需要进行协调。
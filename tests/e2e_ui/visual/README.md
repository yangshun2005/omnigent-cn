# UI 差异快照测试

每个页面提交一个视觉回归基线，均在 1280×800 视口下全页捕获，颜色方案固定为 `light`，并在 CI 中统一门禁。

每个页面的数据调用通过 `page.route` 使用固定 fixtures 进行桩替换，因此渲染视图是已提交 bundle 的纯函数，无需元素遮罩。`live_server` 仍然提供 SPA bundle；只有 `/v1/info` / `/v1/me` 会到达真实（且确定性的）服务器。共享部分（固定视口 + 浅色主题、JSON 路由辅助函数、捕获前的字体/光标稳定）位于 [`conftest.py`](conftest.py) 中，因此每个 `test_*_snapshot.py` 只需声明自己的桩。

覆盖的页面：

- **空首页 (`/`)** — 展开的左侧边栏以及 `NewChatLandingScreen`（“我们应该构建什么？”）主视觉区和编辑器。[`test_landing_snapshot.py`](test_landing_snapshot.py)
- **聊天对话 (`/c/{id}`)** — 完全模拟的单轮对话记录（用户问题 + 助手 Markdown 回复）以消息气泡形式渲染，下方为编辑器。[`test_chat_snapshot.py`](test_chat_snapshot.py)
- **带 TurnRail 的多轮聊天 (`/c/{id}`)** — 完全模拟的多轮对话记录，挂载左侧边缘刻度迷你地图（该轨道仅在两轮及以上时渲染），保护对话列与轨道之间的间距。[`test_chat_turn_rail_snapshot.py`](test_chat_turn_rail_snapshot.py)

基线提交在 `snapshots/<test_module>/<test_name>/<name>[chromium][linux].png` 下。

- 门禁工作流：[`.github/workflows/ui-snapshot.yml`](../../../.github/workflows/ui-snapshot.yml)
- 本地重新生成（Docker）：[`regen_baseline_docker.sh`](regen_baseline_docker.sh)
- 插件：[`pytest-playwright-visual-snapshot`](https://github.com/iloveitaly/pytest-playwright-visual-snapshot)

## 为什么使用单一固定渲染器

截图在不同渲染环境中存在差异（字体光栅化、微调、抗锯齿），且没有任何差异阈值可以调和两个渲染引擎。因此我们在**一个**环境中渲染所有内容：一个摘要固定的 Playwright 镜像（`mcr.microsoft.com/playwright/python`，内置 Chromium 和字体）。CI 在其中渲染，您可以通过 Docker 在本地复现完全相同的渲染 — 参见[更新基线](#更新基线)。由于渲染器是镜像，您的主机操作系统无关紧要；您只需要 Docker（或让 CI 完成）。

测试标记为 `@pytest.mark.visual`；主 e2e-ui 套件（未固定的 `ubuntu-latest`）通过 `-m "not visual"` 排除它。只有 `ui-snapshot.yml` 运行它。

## 此检查是否阻止合并？

**`UI Snapshot (visual baselines)`** 检查是**阻止合并的**：它列在仓库的必需检查集中（`.github/scripts/merge-ready/required.sh`，同时包含在 `REQUIRED` 和 `ALLOW_SKIP` 中）。与已提交基线的偏差会导致检查失败并阻止合并，直到重新生成基线（给 PR 打标签 — 见下文）或还原 UI 更改。

将其注册为必需是**安全的**：不触及任何渲染输入的 PR 会通过 `detect` 作业的 `if` 门控跳过渲染，而被 `if` 跳过的作业报告为**成功** — 因此非 UI PR 满足检查而不是处于“待处理”状态（这是 `on: paths:` 过滤器会导致的，从而阻止合并）。

## 门控行为

- 在每个触及渲染输入的 PR 上（web、视觉测试和 fixtures，或固定的工具链 — 参见 `ui-snapshot.yml` 中的 `detect` 作业），`ui-snapshot.yml` 渲染每个页面并将其与已提交的基线进行比较。任何页面上的任何像素差异都会导致检查失败；不触及这些内容的 PR 会跳过渲染（报告为通过的跳过）。
- **每次运行（通过或失败）** 都会上传一个构建产物并在作业摘要中链接它，因此截图始终一键可及：`ui-snapshot-<run_id>` 携带本次运行的渲染结果（`snapshots/`）；在不匹配时，`snapshot_failures/` 还包含每个失败页面的 `expected_`（基线）、`actual_`（当前）和 `diff_` PNG。该单一产物包含基线 + 当前 + 差异。
- 基线**永远不会**被比较门控更改。更改它们的唯一方式是下面的更新流程。

## 更新基线

当 UI 更改是有意的时候，选择任何适合的路径 — 所有路径都在固定镜像中渲染，因此结果与门控匹配。标签和 Docker 路径**仅**重写漂移（或缺失）的基线，并保持已通过的基线逐字节不变。提交前请审查每个更改的图像。

### 同仓库分支 — 给 PR 打标签（推荐）

1. 推送您的分支并打开 PR。
2. 添加 **`update-ui-snapshot`** 标签。[`ui-snapshot-update.yml`](../../../.github/workflows/ui-snapshot-update.yml) 在相同的固定镜像中重新渲染，仅重新生成漂移（或缺失）的基线 — 通过的保持不变 — 并将更改的 PNG 提交回您的分支，然后移除标签并评论结果。
3. **审查机器人提交中的 PNG**。
4. 机器人使用 `OMNIGENT_BOT_APP` token 推送，因此推送会自动重新触发 PR 的检查 — 无需手动重新运行。（如果未配置 App，则回退到 `GITHUB_TOKEN`，这不会重新触发 CI；机器人的评论会说明这一点，您需要推送任何提交以重新运行。）

这仅适用于**同仓库分支** — Actions token 无法推送到 fork。

### 任何地方使用 Docker — 本地重新生成（适用于 fork）

```bash
tests/e2e_ui/visual/regen_baseline_docker.sh
```

这在 CI 使用的完全相同的固定镜像中渲染，因此它写入的 PNG 与门控逐字节匹配。只需要 Docker（它在 Node 容器中构建 SPA，然后渲染套件并仅重写漂移的基线 — 通过的保持不变）。**审查图像**，然后提交并推送 — 您的推送会重新运行检查。传递 `--skip-build` 以复用现有的 `web` 构建。

### 无 Docker 的 Fork PR — 采用运行的渲染结果

失败的比较运行已经在固定镜像中渲染了您的更改，并且由于它在 GitHub Actions 下运行，插件在 `snapshots/` 下**就地**重写了每个漂移的基线。拉取该目录树：

```bash
tests/e2e_ui/visual/update_baseline_from_pr.sh <pr-number>
```

它找到 PR 的 UI Snapshot 运行，下载构建产物，并恢复其 runner 渲染的 `snapshots/` 目录树到已提交的基线上 — 只有漂移的会不同。**审查图像**，然后提交并推送。（手动等效操作：下载 `ui-snapshot-<run_id>` 构建产物并将其 `snapshots/` 目录树提交到 `tests/e2e_ui/visual/snapshots/` 上。）

### 工作流手动触发（非 PR 分支）

GitHub → Actions → **UI Snapshot** → **Run workflow**，将 `ref` 设置为您的分支（CLI：`gh workflow run ui-snapshot.yml -f ref=<your-branch>`）。它以 `--update-snapshots` 运行（故意失败）；重新生成的 PNG 在 `ui-snapshot-<run_id>` 构建产物中，可下载、审查和提交。任何协作者都可以针对任意 `ref` 触发，但由于 PNG 在落地前经过人工审查，未审查的 ref 无法自行更改基线。

### 失败评论

每当检查失败时（同仓库或 fork），[`ui-snapshot-fail-comment.yml`](../../../.github/workflows/ui-snapshot-fail-comment.yml) 会更新一条 PR 评论，指向这些路径。它以 `workflow_run` 运行，因此可以在不执行 PR/fork 代码的情况下评论，这意味着它只在合并到 `main` 后激活（不会在其自身的 PR 上触发）。

## 添加新的页面快照

每个页面是各自 `test_<page>_snapshot.py` 中的一个 `@pytest.mark.visual` 测试。门控、更新流程和构建产物已经覆盖此目录中的每个测试，因此新页面只是一个测试 + 其已提交的基线 — 无需更改工作流。

1. 添加 `test_<page>_snapshot.py`。从 [`conftest.py`](conftest.py) 中获取 `snapshot_page`（固定视口 + 浅色主题）、`live_server`、`fulfill_json`、`settle_for_snapshot` 和 `assert_snapshot`。
2. 使用 `page.route` 桩替换页面发出的**每个**调用，使视图成为 bundle 的纯函数 — 无真实后端数据，无实时流。从固定 fixtures 驱动任何动态数据；聊天测试（[`test_chat_snapshot.py`](test_chat_snapshot.py)）是完整示例（模拟的 session/items/agent/health + `[DONE]` 流）。注意非确定性：相对时间戳、流式传输、工作中的微光效果、随机化 ID。
3. 导航，等待页面内容完成绘制（使用稳定的选择器，而非定时器），调用 `settle_for_snapshot(page)`，然后调用 `assert_snapshot(page)`。
4. 在固定镜像中生成基线 — 给 PR 打标签或运行 `regen_baseline_docker.sh` — 然后**审查 PNG** 并提交。

## 无 Docker 本地运行（仅调试 — 切勿提交结果）

您可以在主机上运行测试以进行调试，但在固定镜像之外的任何地方渲染的基线都不会与门控匹配，因此**切勿提交以这种方式生成的 PNG** — 一次误操作 `git add -A` 就会提交错误渲染器的基线并破坏 CI。使用上面的 Docker 路径生成可提交的 PNG。

```bash
uv sync --extra all --group test
uv run --no-sync playwright install --with-deps chromium
pnpm install --frozen-lockfile --filter web
pnpm --filter web run build
# 首次运行无基线时会创建一个（并失败）；后续运行进行比较：
uv run --no-sync pytest tests/e2e_ui/visual -m visual --ui-skip-build
```
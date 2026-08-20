# 确定性发布流水线

状态：已接受 2026-07-14；已在本仓库实现 2026-07-15（release.yml、finalize-release.yml、homebrew-tap-pr.yml、bump-version App token、分支 CI 触发器、lockstep CI 检查、RELEASING.md 重写）。安全仓库重构和标签规则集是后续事项。负责人：@dhruv0811。

如今，一次发布是由 LLM 代理（或人工）逐步执行 `RELEASING.md`：跨两个 GitHub 账户、两个仓库、一个手工编辑的锁文件，以及穿插在机械步骤中的人为判断，大约需要 15 条 CLI 命令。该运行手册中的每一步要么已经是工作流，要么可以轻松地表达为工作流。本文档提议将机械性的 90% 部分压缩为**每个发布阶段（rc，然后是 final）的两次 `workflow_dispatch` 运行**，以 `version` + `ref` 为参数，同时将每个人为判断点（发布审批、说明整理、文档审查）保留为显式门禁，而非隐式的运行手册步骤。

## 当前状态（已对照仓库验证，2026-07-14）

流水线已经比 RELEASING.md 的手动框架所暗示的更加自动化。每个发布步骤：

| 步骤 | 当前机制 | 确定性？ |
| --- | --- | --- |
| 从绿色 main/SHA 切出 `release/vX.Y.0` | 人工 CLI | ❌ 手动 |
| Lockstep 版本提升（3 个 `pyproject.toml` + `omnigent/version.py` + `uv.lock`） | `scripts/update_versions.py`（+ `bump-version.yml` 包装器） | ✅ 已存在，但需人工调用；RELEASING.md 仍写着“手工编辑 `uv.lock`”（CI `uv lock` 没有代理问题） |
| 打标签 `vX.Y.Z[rcN]` + 推送 | 人工 CLI | ❌ 手动 |
| 将 main 提升到下一个 `.dev0` | 人工 CLI（或发布后的 `bump-version.yml`） | 🟡 半自动 |
| 起草 GitHub 发布（rc 使用预发布标志，可安全重跑） | 标签推送时的 `github-release.yml` | ✅ |
| CHANGELOG PR + LLM 整理的草稿说明 | 通过 `workflow_run` 的 `draft-release-notes.yml`（仅 final 标签） | ✅ |
| 安全仓库门禁 + PyPI 发布 | 在内部安全发布仓库中手动执行 `gh workflow run omnigent.yml` ×2–3（dry-run、[test-pypi]、pypi） | ❌ 手动分发 |
| 发布后验证（干净 venv 安装 + `--version`） | 人工 CLI 配方 | ❌ 手动 |
| 将 GitHub 发布设为 Latest | 人工 UI 点击 | ❌ 手动（且 API 发布**不会**设置 `make_latest`，除非明确指定） |
| 站点发布文章 + `X.Y-docs → main` PR | `release: published` 时的 `publish-changelog.yml` | ✅ |
| 在文档上线前清理针对 `X.Y-docs` 的开放文档 PR | 无人 | ❌ 缺失 |
| Docker 镜像（`:vX.Y.Z`、`:latest`、`:latest-rc`） | 标签推送时的 `oss-publish-images.yml`，PEP 440 排序的移动标签 | ✅ |
| Homebrew 配方更新（`omnigent-ai/homebrew-tap`） | 无人——tap 冻结在 **0.2.0**，而 PyPI 已是 0.5.1 | ❌ 缺失 |

内部先例：VS Code 扩展轨道已经实现了确切的目标形态——`vscode-release-pr.yml`（`version`、`dry_run` → 版本提升 PR）+ `vscode-extension-release.yml`（`version`、`dry_run` → 构建 + 草稿发布）。本提案是将相同模式应用于 Python 发布。

实际发布历史证实了本自动化所基于的 rc-then-final 模型：`v0.4.0rc1 → rc2 → v0.4.0`、`v0.5.0rc1 → rc2 → v0.5.0 → v0.5.1`（补丁），rc GitHub 发布保留为预发布草稿。

## 目标模型

每个阶段（rc 或 final），人工操作：

```
rc:    分发 release.yml (version=0.6.0rc1)       # 切分支/提升版本/打标签——一次运行
       分发安全 omnigent.yml (ref=v0.6.0rc1)     # 门禁 → [审批] → 发布 → 验证
final: 分发 release.yml (version=0.6.0)
       分发安全 omnigent.yml (ref=v0.6.0)
       …整理草稿说明，合并 CHANGELOG PR…
       分发 finalize-release.yml (tag=v0.6.0)    # 检查 → [审批] → 发布为 Latest
       …合并其触发的两个站点 PR…
       …审查自动打开的 homebrew-tap 更新 PR，应用 pr-pull 标签…
```

每个阶段两次运行（finalize 是第三次，仅 final 阶段，其存在是为了*门禁*判断，而非执行工作）。每次运行内部的一切都是确定性的、幂等的，并且在失败后可以使用相同输入重新分发。

刻意**不**合并为一次运行：安全仓库分发保持独立，因为它跨越了该仓库存在所要强制执行的 org/account 边界。从公共仓库自动分发它需要在 `omnigent-ai/omnigent` 中存储 Databricks 账户 PAT——为了省一次点击而削弱隔离性。已拒绝。

## 工作流 1 — `release.yml`（新增，omnigent-ai/omnigent）

`workflow_dispatch` 输入：

- `version` — `0.6.0rc1` | `0.6.0` | `0.6.1`（无前导 `v`；拒绝 `.dev`）
- `ref` — 默认为 `main`；要切出的分支/标签/SHA。**仅在 `release/vX.Y.0` 尚不存在时使用**（即 rc1 时）。后续 rc、final 和补丁始终从现有的 `release/vX.Y.0` 头部构建；传入与其不一致的 `ref` 会大声失败，而不是静默地重新定向。
- `dry_run` — 默认为 `true`（仓库约定，与 vscode 工作流一致）：运行整个计划，打印它，不推送任何内容。

任务：

1. **plan**（始终执行）：验证版本格式（复用 `bump-version.yml` 的 PEP 440 正则，减去 `.dev`）；推导 `release/vX.Y.0` + `vX.Y.Z[rcN]`；解析基础 SHA（现有分支头部，否则为 `ref`）；断言标签不存在（或已指向完全收敛的状态 → 声明无操作）；断言已解析 SHA 的检查套件为绿色（不仅仅是“main 上某次运行成功”）；对于 final，如果分支上不存在 `vX.Y.*rc*` 标签则发出警告。将计划写入步骤摘要。
2. **execute**（`dry_run == false`）：铸造 omnigent-ci App token；如果 `release/vX.Y.0` 不存在则在基础 SHA 处创建；`update_versions.py pre-release --new-version $VERSION`；`uv lock`（运行器针对真实 PyPI 解析——这*完全废除了手工编辑 uv.lock 的仪式*）；`update_versions.py check`；提交 `release: vX.Y.Z`（已盖章时跳过）；打标签；**使用 App token** 推送分支 + 标签。使用 App token（而非 `GITHUB_TOKEN`）推送是关键：`GITHUB_TOKEN` 推送的标签不会触发工作流，而整个下游链（`github-release.yml` → `draft-release-notes.yml`、`oss-publish-images.yml`）都挂在该标签推送之上。
3. **bump-main**（仅当分支是在本次运行中创建时，即 rc1）：`gh workflow run bump-version.yml -f mode=post-release …`——在切分支时立即打开 `main → next .dev0` PR，完全符合 RELEASING.md 步骤 1 的规定（“防止 main 重新冻结”）。及时合并它也很重要，因为文档需要它：`doc-sync.yml` 从 main 的版本推导 `X.Y-docs` 暂存分支。**决定：** `bump-version.yml` 将其 PR 创建推送切换到 omnigent-ci App token（在缺少 App 变量的地方（如 fork）回退到 `GITHUB_TOKEN`），以便 CI 在 bump PR 上运行——废除文档中记录的“推送空提交以触发 CI”的变通方法。
4. **summary**：打印此标签的确切安全仓库分发命令。

幂等契约：分支存在 → 复用；版本已盖章 → 不提交；标签存在于收敛提交处 → 无操作；标签存在于其他位置 → 失败。半失败的运行始终可以原样重新分发。

安全态势：此工作流在 `workflow_dispatch` 下从维护者选择、CI 绿色的提交执行仓库脚本——与现有 `bump-version.yml` 相同的信任级别。`github-release.yml`（*标签触发*，可受攻击者影响）的无代码执行保证不受影响。

## 工作流 2 — 安全仓库 `omnigent.yml` 重构

当前：2–3 次分发（dry-run=true、可选 test-pypi、然后 pypi），中间进行手动验证。提案——同一文件，拆分为三个链式任务，一次分发即可覆盖用户流程“dry-run，然后真实发布，然后验证”：

1. **gates**（始终执行）：构建所有三个发行版一次；依赖扫描；lockstep/pin 验证；web-UI-in-wheel；`twine check`；冒烟安装。将构建的产物上传为运行产物。这*就是* dry run。
2. **publish**：`needs: gates`，绑定到受保护的 Trusted-Publisher 环境（必需审查人 = 人工授权点击）。下载**相同的产物**——绝不重新构建，因此扫描过的内容就是发布的内容。每次上传前，探测 `https://pypi.org/pypi/<pkg>/<ver>/json` 并跳过已发布的包（`skip-existing` 语义）：部分失败的发布通过重新运行来修复，而不是撤回，因为剩余的相同产物会补全集合。
3. **validate**：`needs: publish`。干净 venv；轮询真实索引直到所有三个包可解析（传播延迟，约 10 分钟上限）；`pip install omnigent==X omnigent-client==X omnigent-ui-sdk==X`（精确 rc pin 无需 `--pre` 即可解析）；断言 `omnigent --version` == X；导入冒烟。替代手动 venv 配方。

`destination=test-pypi` 和 `dry-run=true` 输入保留用于演练，但标准流程不再使用 TestPyPI（根据新策略：rc 作为 PEP 440 预发布版本发布到真实 PyPI，默认的 `pip install omnigent` 永远不会解析它——比 RELEASING.md 当前记录的 TestPyPI 依赖混淆操作更安全）。

净效果：每个阶段一次分发、一次审批点击。

## 工作流 3 — `finalize-release.yml`（新增，仅 final 发布）

`workflow_dispatch` 输入：`tag`（例如 `v0.6.0`）。

1. **checks**（全部失败时附带可操作链接）：
   - 标签是 final `vX.Y.Z`；存在其*草稿* GitHub 发布；
   - PyPI 在该版本提供所有三个包（JSON API）——绝不发布无法安装的发布说明；
   - `auto/changelog/vX.Y.Z` CHANGELOG PR 已合并；
   - **文档清理**：`omnigent-site` 中基为 `X.Y-docs` 的开放 PR 为零——这是“所有发布文档 PR 已审查 + 合并/关闭”的确定性形式。每个开放 PR 都列在摘要中；解决它们仍是人工工作。
2. **publish** 位于 `publish-release` 环境之后（必需审查人）。批准*就是*“我已审查/整理了草稿说明”的证明。然后，使用 App token：`gh release edit vX.Y.Z --draft=false --latest`。此处处理了两个以前踩过的坑：`--latest` 必须显式指定（API 发布不会设置 `make_latest`），并且 App token（而非 `GITHUB_TOKEN`）确保 `release: published` 事件确实触发 `publish-changelog.yml`，后者会打开站点发布文章 PR 和 `X.Y-docs → main` 文档发布 PR。
3. **summary**：等待合并的两个站点 PR 的链接。

rc 发布从不 finalize：其 GitHub 草稿保持未发布的预发布草稿（**决定**：完全保持当前模式——rc 草稿从不在 GitHub 上发布）。

## 工作流 4 — homebrew tap 更新 PR（新增，仅 final 发布）

> **已被取代。** 此功能最初以 `update-homebrew.yml` 形式发布，随后被 `.github/workflows/homebrew-tap-pr.yml` 取代，后者从检入的模板（`.github/scripts/homebrew/omnigent.rb.template`）加上 `uv pip compile` 闭包渲染配方，而不是用 `brew update-python-resources` 就地修改 tap 的配方。这回答了下面的开放问题 2：手工维护的部分由模板拥有，因此无需在就地重写中幸存。`update-homebrew.yml` 已被删除——它与新工作流在同一个 `release: published` 事件上竞争，并且其“手工维护部分幸存”的断言检查的是模板不再输出的节，因此每次运行都失败。以下设计保留作为原始记录。

`omnigent-ai/homebrew-tap` 的当前状态：一个 homebrew-core 风格的 tap，已经 2/3 自动化——

- `Formula/omnigent.rb`：`Language::Python::Virtualenv` 配方；稳定版安装 **PyPI sdist**（url + sha256），带有 **94 个固定版本的 Python 资源**；一些依赖来自 brew 配方而非 PyPI（`certifi`/`cryptography`/`pydantic`/`rpds-py` 为 `:no_linkage`，加上 `python@3.14`、`libyaml`、`tmux`、Rust 构建依赖）；手工维护的平台条件 `google-antigravity` wheel 节；bottles 托管在 tap 的 GitHub releases 上。
- `tests.yml`：`brew test-bot` 在 3 个 macOS 运行器上——在每个 PR 上构建配方（即构建 bottles）并将它们上传为产物。
- `publish.yml`：在 `pr-pull` 标签上，`brew pr-pull` 将 bottles 发布到 tap release，重写 bottle 块，合并到 main。

**唯一缺失的环节是更新 PR**——没有人打开它，这正是 tap 冻结在 0.2.0（2026-06-23）而 PyPI 已推进到 0.5.1 的原因。`omnigent-desktop` cask 不需要任何操作：它针对 `omnigent.ai/download/mac` 使用 `version :latest` / `sha256 :no_check`，即常青。

在 omnigent-ai/omnigent 中的新工作流，形态与 `publish-changelog.yml` 完全一致（事件 + 分发回退、App token、幂等 PR 打开）：

- 触发器：`release: types: [published]`（从 finalize 的 App token 发布自动触发；像 publish-changelog 一样限定为 final `vX.Y.Z`）+ 用于重试和追赶的 `workflow_dispatch(tag)`。
- 步骤：有界轮询 PyPI JSON API 直到新 sdist 可见；在带有 `Homebrew/actions/setup-homebrew` 的 macOS 运行器上，通过 App token（App 安装在 `homebrew-tap` 上）检出 tap；从 PyPI 元数据重写 `url`/`sha256` 并删除任何 `revision`；使用 `brew update-python-resources` 重新生成资源 pin（排除 brew 配方依赖和手工维护的 `google-antigravity` 节以保留它们）；运行 `brew style`/`brew audit` 作为健全性门禁；推送 `bump-omnigent-<version>` 并打开（或更新）tap PR。
- 从那里开始，tap 自身的机制接管：test-bot 在 PR 上构建 bottles；人工审查资源差异并应用 `pr-pull`；现有的发布工作流构建 bottles + 合并。每个 final 发布一次审查 + 一次标签点击——tap 已有的人工门禁，予以保留。

首次运行兼作**追赶**：使用 `tag=v0.5.1` 分发，将配方从 0.2.0 跳到 0.5.1（预计该资源差异会很大）。

## 谁可以触发发布（仅限维护者）

`workflow_dispatch` 任何具有写入权限的人都可以运行，这过于宽泛。每个发布工作流（`release.yml`、`finalize-release.yml`、`homebrew-tap-pr.yml` 的分发路径）都获得一个所有其他任务都 `need` 的 `authorize` 任务：

```
role=$(gh api "repos/$GITHUB_REPOSITORY/collaborators/${GITHUB_ACTOR}/permission" --jq .role_name)
case "$role" in admin|maintain) ;; *) fail "发布工作流需要维护者/管理员权限" ;; esac
```

分发时的 `github.actor` 是分发者，无法伪造；角色来自仓库设置，因此没有需要维护的手工允许列表。纵深防御堆叠了三个独立层：此参与者门禁（启动任何操作所需的最高仓库权限）、`v[
# Omnigent 机器人身份与署名设置

本文档说明了 `omnigent-ai/omnigent` 仓库中提交和自动化 PR 审查的署名方式，以及配套 GitHub App 的设置方法。这里存在**两个刻意区分的身份**——请勿混淆：

| 身份 | 用途 | 为何使用该身份 |
| --- | --- | --- |
| `omnigent <noreply@omnigent.ai>` | 由 **polly 的编码子代理**撰写的提交上的共同作者署名 | 这些提交由工作者的本地工作树中的 `git commit` 产生——它们**并非** GitHub Actions 运行，因此普通的组织共同作者署名是诚实的归属方式。不涉及任何 GitHub App 用户。 |
| `omnigent-ci[bot]`（GitHub App） | **CI 自动化**：锁文件重新生成的提交/PR **以及**自动化 PR 审查评论 | 这些操作确实在 GitHub Actions 内运行，App 的私钥存储于此，并且每次运行都会生成短期安装令牌。该 App 是组织拥有的、最小权限身份。 |

> **为什么需要两个身份而不是一个？** 此工作的早期草案曾尝试在所有场景中使用 `omnigent-ci[bot]`，包括子代理的提交署名。后来进行了修正：polly 的工作者不在 Actions 中运行，也从不接触 App 密钥，因此将其提交归属于 Actions 生成的机器人用户具有误导性。本地工作 → 普通的组织共同作者；Actions 生成的工作 → App 机器人。

---

## GitHub App：`omnigent-ci[bot]`

> **命名说明。** 该 App 注册为 **`omnigent-ci`**（裸名称 `omnigent` 不可用），因此 GitHub 将操作者显示为 **`omnigent-ci[bot]`**。

| 字段 | 值 |
| --- | --- |
| App 名称 | `omnigent-ci` |
| 机器人操作者 | `omnigent-ci[bot]` |
| App ID | `4082516` |
| 机器人数字用户 ID | `294685417` |
| CI git 作者邮箱 | `294685417+omnigent-ci[bot]@users.noreply.github.com` |

数字用户 ID（`294685417`）是将 GitHub 的 no-reply 提交邮箱关联回机器人个人资料的关键；它与 App ID（`4082516`）不同，后者仅用于生成安装令牌。

> **为什么使用 GitHub App（而不是 PAT 或普通机器用户）？** App 是组织拥有的身份，具有受限的、最小权限的权限，并且每次运行都会生成短期安装令牌——不存在需要保护的长期个人凭据。

---

## 组织管理员设置（一次性，已完成）

以下步骤需要组织管理员权限，且**已完成**。此处记录是因为这些信息未保存在仓库中的任何位置，否则将需要逆向工程才能获取。

### 1. 创建 App

在 `https://github.com/organizations/omnigent-ai/settings/apps/new` 创建：

- **GitHub App 名称：** `omnigent-ci` → 操作者 `omnigent-ci[bot]`。
- **主页 URL：** 任意有效 URL。
- **Webhook：** **Active** 不勾选——仅用于令牌生成，无 webhook。
- **仓库权限**（最小权限）：
  - **Contents：** 读写——推送分支/提交。
  - **Pull requests：** 读写——开启/更新 PR **以及发布审查**。
  - **Metadata：** 只读（必选）。
  - 其他所有权限 **无访问权限**。
- **此 App 可安装在哪里？** 仅限 `omnigent-ai`。
- 安装到 `omnigent-ai`，范围限定为 `omnigent` 仓库。

**App ID `4082516`。** 已生成私钥（`.pem`）并作为密钥存储（步骤 3）。

> 可选/外观性：App 设置 → **显示信息** → 上传方形徽标。纯视觉用途——不影响用户 ID、署名或配置。

### 2. 解析机器人的数字用户 ID

GitHub 的 no-reply 提交邮箱嵌入了安装后分配的数字用户 ID：

```bash
gh api users/omnigent-ci%5Bbot%5D --jq '.id'
# -> 294685417
```

（`%5Bbot%5D` 是 `[bot]` 的 URL 编码。）

### 3. 存储 App 凭据

在 **`omnigent-ai/omnigent` → Settings → Secrets and variables → Actions** 中：

- **变量** `OMNIGENT_BOT_APP_ID` = `4082516`
- **密钥** `OMNIGENT_BOT_APP_KEY` = App 的 `.pem` 私钥

> 工作流以 `vars.OMNIGENT_BOT_APP_ID != ''` 作为门控条件。如果变量不存在或命名错误，令牌生成步骤将被跳过，工作流将回退到 `GITHUB_TOKEN`（将操作归属于 `github-actions[bot]`）——因此确切的名称至关重要。

> **`omnigent-ci[bot]` 取代了旧的 OSS 重新生成机器人。** 之前的 `OSS_REGEN_APP_ID` / `OSS_REGEN_APP_KEY` 配置及其 App 已**退役**；仓库中不再有任何内容引用 `OSS_REGEN_*`。

---

## 仓库内配置（已随代码发布）

### 子代理提交的共同作者署名

polly 从不直接提交；其编码子代理（`claude_code`、`codex`、`pi`）在自己的工作树中执行 `git commit` / `gh pr create`。每个此类提交都以共同作者署名结尾，将其归属于组织：

```
Co-authored-by: omnigent <noreply@omnigent.ai>
```

此要求位于工作者的 IMPLEMENT 指令中：

- `examples/polly/agents/claude_code/config.yaml`
- `examples/polly/agents/codex/config.yaml`
- `examples/polly/agents/pi/config.yaml`

> `Co-authored-by` 署名是 GitHub 的轻量级归属机制——它在工作者作者之外将提交归属于组织，且无需签名密钥。它**不是**加密签名（GPG/sigstore），后者是另一个更重的关注点。

> `omnigent/resources/examples/polly/...` 下的打包副本是 `examples/polly/...` 源文件的**符号链接**，因此只有单一事实来源——无需维护双份副本。

### CI 提交/PR 以 `omnigent-ci[bot]` 身份执行

锁文件重新生成工作流（`.github/workflows/oss-regenerate-and-smoke.yml` 和 `oss-regen-on-comment.yml`）生成 App 令牌并设置 git 身份，使重新生成的提交/PR 由机器人创作：

```yaml
- name: Mint App token
  id: app-token
  if: vars.OMNIGENT_BOT_APP_ID != ''
  uses: actions/create-github-app-token@bcd2ba49218906704ab6c1aa796996da409d3eb1 # v3.2.0
  with:
    app-id: ${{ vars.OMNIGENT_BOT_APP_ID }}
    private-key: ${{ secrets.OMNIGENT_BOT_APP_KEY }}
```

```bash
git config user.name  "omnigent-ci[bot]"
git config user.email "294685417+omnigent-ci[bot]@users.noreply.github.com"
```

推送使用 `steps.app-token.outputs.token || secrets.GITHUB_TOKEN`，因此缺少 App 配置时会回退到 `github-actions[bot]` 而不是失败。

### 自动化 PR 审查以 `omnigent-ci[bot]` 身份发布

`.github/workflows/polly-review.yml` 对 PR 差异执行完整的跨供应商 Polly 审查（在 PR 开启/重新开启/就绪时、具有写权限的用户发表 `/review` 评论时，或 `workflow_dispatch` 时触发），并将结果作为 PR 评论发布。它生成 App 令牌并**以 `omnigent-ci[bot]` 身份**发布审查：

```yaml
- name: Mint App token
  id: app-token
  if: steps.trigger.outputs.skip != 'true' && steps.creds.outputs.available == 'true' && vars.OMNIGENT_BOT_APP_ID != ''
  uses: actions/create-github-app-token@bcd2ba49218906704ab6c1aa796996da409d3eb1 # v3.2.0
  with:
    app-id: ${{ vars.OMNIGENT_BOT_APP_ID }}
    private-key: ${{ secrets.OMNIGENT_BOT_APP_KEY }}

- name: Post review comment
  env:
    GH_TOKEN: ${{ steps.app-token.outputs.token || github.token }}
    # ...
```

> **设计上采用故障开放策略。** 如果 App 变量缺失，发布操作将回退到 `github.token`，审查仍然会发布（以 `github-actions[bot]` 身份）。无论署名者是谁，审查*内容*都是有价值的——这刻意与故障关闭的发布门控相反。工作流始终检出**可信的默认分支**并通过 API 获取 PR 差异；PR 编写的代码永远不会被执行，生成的令牌仅限定于发布步骤。

---

## 快速参考

| 表面 | 产物上的身份 | 配置位置 |
| --- | --- | --- |
| polly 子代理提交 | `omnigent <noreply@omnigent.ai>`（共同作者署名） | `examples/polly/agents/*/config.yaml` |
| 锁文件重新生成的提交/PR | `omnigent-ci[bot]` | `oss-regenerate-and-smoke.yml`、`oss-regen-on-comment.yml` |
| 自动化 PR 审查评论 | `omnigent-ci[bot]`（回退 `github-actions[bot]`） | `polly-review.yml` |

**配置：** 变量 `OMNIGENT_BOT_APP_ID` = `4082516`，密钥 `OMNIGENT_BOT_APP_KEY` = App 私钥。旧的 `OSS_REGEN_APP_*` 配置和 App 已退役。
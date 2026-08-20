# 面向 omnigent 的 AI 原生社区 Issue 分类

## 目标

最小化维护者处理每个 Issue 的成本。让 AI 机器人处理常规工作（分类、去重、路由、关闭陈旧 Issue），仅在机器人无法解决或需要决策时才升级给人工处理。

---

## 分类流水线

每个 Issue 都会经历以下阶段。AI 机器人自主处理阶段 1-2；维护者仅在阶段 3 介入。

```mermaid
flowchart LR
    S1["**阶段 1**\n接收"]
    S2["**阶段 2**\nAI 分类"]
    S3["**阶段 3**\n维护者队列\n（仅升级）"]
    S1 --> S2 --> S3
```

### 阶段 1 - 轻量级接收

Issue 模板提供结构而不构成障碍。仅描述为必填项 - 其他所有内容都是可选的提示，有助于机器人更好地分类。所有新 Issue 都会带有 `needs-triage` 标签。

如果报告者跳过可选字段，机器人仍可仅根据描述进行分类。如果无法分类，则标记 `needs-info`，报告者稍后补充详细信息。

两种模板：

| 模板 | 自动标签 | 必填项 | 可选提示 |
|---|---|---|---|
| Bug 报告 | `bug`, `needs-triage` | 仅描述 | 组件、复现步骤、版本、操作系统 |
| 功能请求 | `Feature`, `needs-triage` | 仅问题/用例 | 建议方案、替代方案 |

问题咨询将重定向到 GitHub Discussions（通过 `config.yml` 联系链接）——它们不是可操作的工作，会堵塞 Issue 跟踪器。启用空白 Issue 以处理不符合模板的任何内容。


### 阶段 2 - AI 分类

在每个新 Issue 上触发。机器人进行分类、去重、尽可能解决，并将其余升级。它会发布一条简洁的重复检查评论，以便作者始终了解 Issue 被关闭或保持打开的原因。

**机器人执行的操作：**

1. **移除** `needs-triage`，**添加** `triaged`
2. **分类组件** - 一个 `comp:*` 标签（例如 `comp:server`、`comp:runner`、`comp:repr`、`comp:web-ui`、`comp:policies`、`comp:harnesses`）
3. **分配优先级** - `P0-critical`、`P1-high`、`P2-medium`、`P3-low` 之一
4. **路由给贡献者** - 为范围明确、自包含的 Issue 添加 `good-first-issue`；为需要更多上下文的社区帮助的 Issue 添加 `help-wanted`
5. **标记不完整的 Issue** - 如果缺少复现步骤或描述过于模糊，则添加 `needs-info`（替换优先级标签）
6. **检测重复** - 将多个简短标题搜索与显式引用的 Issue 合并，对候选进行排名，并评论精确、相似或无匹配结果；当验证的候选达到至少 0.92 置信度并通过独立的确定性词汇近似副本检查时，添加 `duplicate`，然后在启用发布标志时使用 GitHub 原生重复链接关闭

**机器人不执行的操作：**
- 发布超出重复检查结果的建议或冗长回复
- 关闭 Issue，除非它们是经过验证的高置信度重复项
- 初始分类后重新分类（维护者可自由覆盖）

**工具：** 通过 GitHub Actions 工作流运行 `omnigent run .github/triage/`，触发条件为 `on: issues: [opened]`。分类代理是一个无工具的 Claude SDK 封装，输出结构化 JSON；所有 GitHub 变更（打标签、分配、评论）都发生在受信任的工作流步骤中，这些步骤会根据允许列表进行验证。LLM 凭据通过 Databricks 网关路由（`LLM_API_KEY` + `GATEWAY_BASE_URL`）。权限：仅 `issues: write`。

**大多数 Issue 永远不需要维护者。** 机器人 + 生命周期自动化可解决它们：

| Issue 状态 | 处理方式 | 需要人工？ |
|---|---|---|
| **重复** | 使用规范 Issue 进行评论和打标签；默认保持打开，或在启用发布标志时关闭 | 否 |
| **相似 Issue** | 评论最多三个相关 Issue → 保持打开 | 否 |
| **`needs-info`**，报告者回复 | 机器人移除 `needs-info`，重新添加 `needs-triage`，机器人重新分类 | 否 |
| **`needs-info`**，14 天无回复 | 标记为 `stale` → 7 天后关闭 | 否 |
| **`good-first-issue`** | 贡献者通过评论认领，开始工作 | 否（直到 PR 审查） |
| **陈旧**（30 天无活动） | 标记为 `stale` → 14 天后关闭 | 否 |
| **`P0-critical` 或 `P1-high`** | 保持打开，豁免于陈旧机器人 | **是 - 升级** |
| **`P2-medium` bug** 带复现步骤 | 保持打开供贡献者接手或维护者确定优先级 | **可能** |
| **机器人不确定** | 保留 `needs-triage`，不应用优先级 | **是 - 升级** |

### 阶段 3 - 维护者队列（升级）

维护者只看到机器人无法完全解决的 Issue。升级标准：

- **`P0-critical` / `P1-high`** - 始终升级；豁免于陈旧机器人
- **仍存在 `needs-triage`** - 机器人分类信心不足
- **重复有争议** - 报告者评论称报告存在实质性差异
- **复杂功能请求** - 标记为 `Feature` + `P2-medium` 或更高

维护者从筛选视图工作：`is:issue is:open label:P0-critical,P1-high,needs-triage -label:stale`。其他所有内容要么由机器人/生命周期处理，要么由贡献者接手。

#### 自动分配

机器人根据**领域专长（按负载平衡）**将升级的 Issue 分配给维护者：

1. **按领域路由。** `comp:*` 标签映射到文件路径模式，该模式通过 CODEOWNERS 映射到团队 - “谁拥有什么”的单一事实来源，同时用于 PR 审查和 Issue 分配。无需维护单独的配置。

2. **领域内平衡。** 在 CODEOWNERS 团队成员中，分配给打开的已分配 Issue 最少的人。如果没有领域匹配，则回退到完整的维护者列表，采用相同的最少负载逻辑。

维护者始终可以重新分配。机器人在初始路由后不会重新分配。

#### 此阶段维护者的操作
- 如果机器人标签或分配有误，则覆盖
- 实施修复/功能
- 应用 `wontfix` 并附上说明关闭

---

## 关键决策

### 决策：一条简洁的重复检查评论

机器人在每个新 Issue 上只发布一条重复检查评论。该评论识别精确重复项，链接可能相关的 Issue，或说明未找到高置信度匹配。它不建议修复或尝试持续对话。

**原因：** 作者需要理解自动化关闭决策，并且即使匹配不确定时也能从发现相关工作受益。保持回复简短、模板化并仅限于重复检测，避免冗长、推测性的行为，这种行为曾引发对 Dosu 等机器人的反弹（[讨论 #25153](https://github.com/langchain-ai/langchain/discussions/25153)）。

### 决策：使用 Omnigent 分类代理而非 `claude-code-action`

使用 `omnigent run .github/triage/` 作为分类引擎——一个无工具的 Claude SDK 封装，输出结构化 JSON，所有 GitHub 变更都在受信任的工作流步骤中执行。

**原因：** `claude-code-action` 需要直接的 Anthropic API 密钥（`ANTHROPIC_API_KEY`），我们没有——我们的 LLM 访问通过 Databricks 网关路由。更关键的是，`claude-code-action` 赋予 LLM shell 访问权限和 GitHub 令牌，造成提示注入 → 秘密窃取的攻击面（精心构造的 Issue 正文可能诱骗代理运行 `printenv` → `gh issue comment`）。Omnigent 方法从结构上消除了这一点：LLM 没有工具、没有 shell、没有 `GH_TOKEN`——它只输出 JSON，在任何 GitHub 变更发生之前，该 JSON 会针对允许列表进行验证。

**考虑的替代方案：**

| 替代方案 | 为何不用 |
|---|---|
| `claude-code-action` | 需要直接的 Anthropic API 密钥；赋予 LLM shell + GH_TOKEN（提示注入风险） |
| Dosu（SaaS） | 外部依赖；LangChain 社区对其嘈杂回复的反弹 |
| GitHub 原生 AI 分类 | 仍处于预览阶段；提示控制可定制性较低 |
| Pullfrog AI | 模型无关的 BYOK（Zod 作者，2026 年 5 月）。不错的后备方案，但较新且在大规模下验证较少 |
| 仅人工 | 无法扩展到当前量级以上 |

### 决策：高置信度重复关闭

仅当分类器选择预取候选、报告至少 0.92 置信度，且确定性词汇检查发现标题和文档高度重叠时，重复项才有资格立即关闭。词汇门控有意保守，但不是提示注入边界：Issue 文本仍受攻击者控制。模型置信度本身不能授权破坏性操作，任何未通过门控的匹配都会作为相似项链接并保持打开。公开理由是固定模板而非模型撰写的散文。先前的机器人评论否决重新运行，因此维护者重新打开 Issue 是持久的。

自动关闭还由仓库变量 `ISSUE_TRIAGE_CLOSE_DUPLICATES` 控制。它默认为 `false`，因此验证的重复项会被打标签、链接并保持打开，同时维护者衡量精确度和影响范围。将该变量设置为精确字符串 `true` 即可启用原生重复关闭，无需其他代码更改。两种模式下的分类和评论相同，只是处置语句说明 Issue 是保持打开还是已关闭。

**原因：** 重复检测是高 ROI 的自动化，但误报会侵蚀信任。候选允许列表、保守的置信度阈值、独立的词汇近似副本门控、降级为相似行为、严格的单对象 JSON 解析、干净退出门控、模板化的公开理由以及持久的人工覆盖否决权，即使在 Issue 内容具有对抗性时也能保持自动关闭的狭窄性和可审查性。

### 决策：带豁免的陈旧生命周期

30 天 → 陈旧，再 14 天 → 关闭。P0/P1、GFI 和 help-wanted Issue 豁免。

**原因：** 防止 Issue 腐烂而不丢失重要工作。豁免列表确保高优先级 bug 和贡献者就绪的 Issue 保持打开。任何人都可以重新打开因陈旧而关闭的 Issue。

---

## 标签分类法

| 类别 | 标签 | 用途 |
|---|---|---|
| **类型** | `bug`, `Feature`, `Docs` | Issue 的种类 |
| **分类** | `needs-triage`, `triaged`, `needs-info`, `duplicate`, `wontfix` | 分类状态 |
| **优先级** | `P0-critical`, `P1-high`, `P2-medium`, `P3-low` | 严重程度 |
| **组件** | `comp:server`, `comp:runner`, `comp:repr`, `comp:web-ui`, `comp:policies`, `comp:harnesses`, ... | 哪个子系统（镜像 CODEOWNERS） |
| **贡献者** | `good-first-issue`, `help-wanted` | 贡献者路由 |
| **生命周期** | `stale`, `in-progress` | 自动化生命周期 |

---

## 贡献者漏斗

### CODEOWNERS

添加一个 `.github/CODEOWNERS` 文件，将文件路径映射到团队。这有双重作用：门控 PR 审查（GitHub 原生）并驱动 Issue 自动分配（分类机器人读取它来将 `comp:*` 标签路由到正确的团队）。

### 更新 CONTRIBUTING.md

扩展现有的 `CONTRIBUTING.md`（涵盖开发设置和基本 PR 指南），增加：
- 如何找到工作：按 `good-first-issue` 或 `help-wanted` 筛选
- 通过评论“我想处理这个”来认领 Issue
- Fork PR 的 CI 期望（安全扫描 → 廉价测试自动 → 关键测试的 `e2e-approved` 标签，详见 [ci-external-contributors-proposal](ci-external-contributors-proposal.md)）

### 首次贡献者欢迎

使用 `actions/first-interaction` 在贡献者的第一个 PR 上发布简短的欢迎消息，解释 CI 流程（安全扫描 → 自动测试 → 维护者审查 → 如果需要则 `e2e-approved`）。

---

## 安全考虑

- **结构性提示注入防御** - 分类代理没有工具、没有 shell 访问权限、没有 `GH_TOKEN`。它只输出结构化 JSON。所有 GitHub 变更（打标签、分配、重复评论）都发生在受信任的工作流步骤中，这些步骤会针对硬编码的允许列表验证 JSON。即使成功的提示注入也无法窃取秘密或执行未经授权的操作。
- **受信任/不受信任步骤分离** - Issue 内容由受信任步骤获取（通过 `gh issue view`）并作为数据传递给 LLM。LLM 的输出由受信任步骤解析，该步骤只接受来自允许列表的值（`ALLOWED_TYPES`、`ALLOWED_COMPONENTS`、`ALLOWED_PRIORITIES`）。任何受攻击者控制的字符串都不会被插入到 shell 命令或工作流表达式中。
- **LLM 凭据通过网关路由** - `LLM_API_KEY` + `GATEWAY_BASE_URL` 通过 Databricks，而非直接的 Anthropic API 密钥。`GH_TOKEN` 仅在受信任步骤中可用，绝不在 LLM 步骤中。
- **工作流仅具有 `issues: write`** - 无代码访问权限，无 `contents: write`
- **无机器人驱动的代码更改** - 所有代码更改都通过现有的 PR + 维护者批准 + 安全扫描流水线
- **重复关闭保守且可逆** - 仅允许列表中的匹配项在 ≥0.92 时关闭；作者可以评论，维护者可以重新打开
- **陈旧关闭可逆** - 任何人都可以重新打开
- **欢迎机器人中的 `pull_request_target` 安全** - 仅静态评论，不检出 Fork 代码
- **跳过机器人打开的 Issue** - 工作流检查 `!endsWith(github.event.issue.user.login, '[bot]')` 以防止反馈循环

---

## 指标

跟踪以验证流水线是否正常工作：

- **机器人分类率** - 无需人工干预即可完全分类的 Issue 百分比（目标：>80%）
- **分类时间** - 从打开到 `triaged` 标签的中位时间（目标：<5 分钟）
- **重复准确率** - 机器人标记的重复项中正确的百分比（目标：>90%）
- **陈旧率** - 未解决而变陈旧的 Issue 百分比
- **贡献者漏斗** - GFI 标记 → 认领 → PR 打开 → 合并
- **升级率** - 到达阶段 3 的 Issue 百分比（越低越好）

每月审查：抽样机器人标签，检查准确性，调整提示。如果某个标签类别的错误率 >20%，则优化提示或删除该类别。

---

## 同行项目如何处理

### Claude Code (anthropic/claude-code) - 黄金标准

规模：约 6K 个打开的 Issue，约 2K-2.5K 个新 Issue/周。

| 组件 | 工作方式 |
|---|---|
| **AI 分类机器人** | `claude-issue-triage.yml` 通过 `claude-code-action`。仅打标签，无评论。 |
| **去重** | 专用去重机器人；49-71% 的关闭由机器人驱动。报告者可以用 👎 否决。 |
| **Issue 生命周期** | `issue-lifecycle.ts` 管理标签超时。非机器人评论阻止自动关闭。 |
| **斜杠命令** | `.claude/commands/triage-issue.md` 用于手动重新分类。 |

### LangChain (langchain-ai/langchain)

- Dosu 机器人用于自动打标签、去重和预览回复
- **警示说明：** 社区反弹（[#25153](https://github.com/langchain-ai/langchain/discussions/25153)）- dosubot 被批评为“无帮助”和“用冗长评论污染 Issue”。验证了我们仅打标签的方法。
- 关键测试仅 `on: schedule` + `workflow_dispatch`

### 观察到的其他模式

- **HuggingFace Transformers**：140 个标签，分层贡献者路由（`Good First Issue` → `Good Second Issue` → `Good Difficult Issue`）。还有 `Code agent slop` 标签用于低质量的 AI 生成提交。
- **vLLM**：10 个 Issue 模板，`closed-as-slop` 标签。所调查项目中结构最完善的接收流程。
- **OpenClaw**：命令门控的实时检查（`@openclaw-mantis`），关键测试仅在夜间计划运行。

### 共同要点

1. AI 分类评论应**简洁、模板化且针对决策**
2. **重复检测**是最高 ROI 的自动化（在 Claude Code 中驱动大多数关闭）
3. **“AI 垃圾”正在出现** - HF 和 vLLM 都为其创建了明确的标签
4. **结构化模板**是任何大规模项目的基本要求

---

## 与现有提案的关系

本提案补充了 [ci-external-contributors-proposal.md](ci-external-contributors-proposal.md)：

- **该提案**：Fork PR 如何安全运行 CI（安全扫描 → 廉价测试 → 关键测试的 `e2e-approved`）
- **本提案**：Issue 如何以最小的维护者工作量从“已打开”到“有人在处理”
- **共同**：完整的贡献者生命周期 - Issue → 分类 → 认领 → Fork → PR → CI → 审查 → 合并
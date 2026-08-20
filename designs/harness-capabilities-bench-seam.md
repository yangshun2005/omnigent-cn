# Seam：harness 能力 → harness 基准测试

**目标读者：** 负责将 harness 基准测试（`tests/harness_bench/`，`#1787 → #1790 → #1792` 栈）接入声明式能力模型的开发者。
**状态：** 能力模型为 PR #1847（开放中，基于 `main` 分支）。本说明是后续工作的契约，旨在让基准测试从该模型派生。目前尚未修改任何基准测试代码。

---

## 一句话概述

当前基准测试在 `tests/harness_bench/manifest.py` 中手工维护了一份“声明支持矩阵”（`_P0_ALL_SUPPORTED` 判定 + `_STATIC` 列）。这是“每个 harness 支持什么”的*第二份副本*。PR #1847 新增了*第一份、权威的*副本——`harness_capabilities()`。**让 manifest 从 `harness_capabilities()` 派生，并删除手工键入的字典**，从而确保单一事实来源，并将基准测试的职责从“实时探测 vs 键入猜测”提升为“**harness 是否真正实现了其公开声明的能力？**”。

---

## 两层能力——切勿混淆

现在有*两处*描述 harness 能力的地方。基准测试必须读取**静态**层。

| 层级 | 位置 | 性质 | 可观测性 |
|---|---|---|---|
| **静态**（使用此层） | `omnigent.harness_plugins.harness_capabilities()` → `dict[str, HarnessCapabilities]` | *声明*的特质/主张，在启动前 | 立即可用，无需子进程 |
| 运行时 | `omnigent.inner.executor.Executor.supports_streaming()` / `interrupt_session()` … | *实际*的子进程内行为 | 仅在启动后 |

Manifest 声明的是**预期**，因此它从**静态**层派生。基准测试的*探测*已经实时测量运行时行为——这是验证环节，保持原样。

---

## 数据位置（PR #1847）

- 类型：`omnigent/harness_capabilities.py` → `HarnessCapabilities`（冻结数据类）+ 枚举 `IntegrationMode`、`Elicitation`、`Resume`、`EffortFamily`、`ModelFamily`、`AuthModel`。导入安全（无 onboarding/provider 导入），类似 `harness_install_spec.py`。
- 数据：每个 harness 的 `HarnessContribution.capabilities`；内置项位于 `harness_plugins._BUILTIN_CAPABILITIES`（全部 23 个 harness）。
- 访问器：`harness_plugins.harness_capabilities() -> dict[str, HarnessCapabilities]`（跨贡献合并，因此社区插件的功能也会流入）。
- 序列化：`HarnessCapabilities.as_dict()` 以及每个 `harness_catalog()` 行的 `"capabilities"` 键（已在 `GET /v1/harnesses` 上）。

字段：`integration_mode`、`elicitation`、`resume`、`effort`、`model_family`、`auth`、`subagents`、`interrupt`、`streaming`。

---

## 轴映射（这是最不直观的部分）

基准测试的轴与能力并非一一对应：探测测量的是**行为**，能力描述的是**特质**。分为三组：

### A. 描述性列 → 直接从能力派生
替换手工键入的 `manifest._STATIC`：

| `manifest._STATIC` 列 | 能力字段 | 备注 |
|---|---|---|
| `implementation` | `integration_mode` | 例如 `SDK_IN_PROCESS` → “SDK 进程内”。在一个辅助函数中实现枚举到散文的映射。 |
| `auth` | `auth` | `OMNIGENT_CREDENTIAL` / `OWN_AUTH` / `SESSION_SCOPED_CONFIG`。旧的自由文本（“Anthropic key / Databricks gateway”）更丰富；如需保留精确措辞，可保留一个小型枚举到字符串的映射，或简化处理。 |
| *（新增列，免费可用）* | `model_family`、`effort`、`resume`、`elicitation`、`subagents` | 纯元数据，报告现在无需新增管道即可展示。 |

### B. 声明判定 → 在能力支持探测时派生
替换 `manifest._P0_ALL_SUPPORTED`：

| 基准探测 | 支撑能力 | 声明判定规则 |
|---|---|---|
| `interrupt` | `interrupt: bool` | `True` → `SUPPORTED`，`False` → `UNSUPPORTED` |
| `streaming` | `streaming: bool` | `True` → `SUPPORTED`（增量），`False` → `UNSUPPORTED`（见备注） |
| `model_override` | `SDK_MODEL_OVERRIDE_HARNESSES`（已通过 `model_env_keys()` 存在于注册表中）或 `native` 元数据 | 已可从 #1756 派生；无需新字段 |

> **修正（已实现，取代了原先的 `False → PARTIAL` 方案）。**
> `streaming` 是**二值的**：`False → UNSUPPORTED`，而非 `PARTIAL`。`PARTIAL`
> 仅是*探测观测值*——流式探测在针对 `SUPPORTED` 声明时，对模糊的合并单增量场景返回该值——并且**永远不会是声明值**。将非流式 harness 声明为 `PARTIAL`
> 会与现实产生漂移，因为探测会将零增量报告为
> `UNSUPPORTED`。这一发现来自实际运行：kiro/cursor/qwen-native 观测到 0 增量，并被声明为 `False → UNSUPPORTED`（无漂移）。现在的规则是：**仅当实时观测到 0 增量时，才声明 `streaming=False`**——静态的“转发器不发布增量”grep 检查不足够（pi-native 没有发布增量的转发器，但仍能实时流式输出）。

### C. 仅探测——无能力支撑；保留手工声明
这些行为没有单一特质可依据。在 manifest 中保持原样（或使用小型显式表）：

- `basic_turn` — 每个 harness 都应能完成一轮对话；这不是差异化能力。
- `tool_calling` — 未建模为能力轴（所有 P0 harness 均支持；若情况变化，需新增轴）。
- `policy_deny` — 与 `elicitation` 相关但*不完全相同*（策略 DENY 是执行机制，elicitation 是 ASK 界面）。**不要**从 `elicitation` 派生 `policy_deny`；除非新增专用轴，否则保持显式声明。

**经验法则：** 派生 A 和 B；保留 C。如果发现需要将仅探测行为强行映射到某个特质上，应新增能力轴（见下文）。

---

## 接入后的语义变化

`verdict.reconcile()` 比较声明值与实时探测值。当前“声明”是键入的猜测。接入此 seam 后，“声明”= harness 的**已发布能力**。因此，DRIFT 现在意味着**“harness 的能力声明是虚假的”**——这使得能力表具有自执行性（无法在 `_BUILTIN_CAPABILITIES` 中撒谎而不被基准测试在下一次实时运行时捕获）。在 reconcile 输出中明确说明这一点，使信号清晰可读。

---

## 置信度注意事项（对正确性至关重要）

目前只有**四个 P0 SDK harness**——`claude-sdk`、`codex`、`pi`、`openai-agents`——的 `interrupt`/`streaming` 已由基准测试**实时验证**（声明为 `True/True`；`test_harness_capabilities.py` 中的测试固定了这一点）。其余 19 个 harness 的 `interrupt`/`streaming` 值是**按集成模式声明的最佳努力值**，尚未经探测验证。这是合理且有意的——正是“先声明后 reconcile”的工作流——但基准测试接入时不得将这 19 个值视为地面真值。随着 phase-2 harness 的传输驱动落地，其实时判定要么确认声明，要么触发 DRIFT（进而修正声明）。不要静默假设最佳努力值是正确的。

---

## 新增轴（当仅探测行为需要支撑时）

1. 在 `omnigent/harness_capabilities.py` 的 `HarnessCapabilities` 中添加字段（+ `as_dict()`）。
2. 在 `_BUILTIN_CAPABILITIES` 中为全部 23 个 harness 填充该字段。
3. 如果可从现有常量派生，在 `tests/test_harness_capabilities.py` 中添加守卫测试，断言声明与其来源一致（参见 `test_model_family_matches_model_override_sets`）。
保持模型精简——仅在真实消费者（探测）需要时新增轴。

---

## 建议实施顺序

1. #1847 合并（能力模型 + `interrupt`/`streaming` 轴）。
2. 后续基准测试 PR：
   - 在 `manifest.py` 中添加辅助函数 `_declared_from_capabilities(harness) -> dict[dimension, Verdict]` 用于 B 组，以及枚举到散文的辅助函数用于 A 组；
   - 删除 `_P0_ALL_SUPPORTED` 和 `_STATIC` 中可派生的部分；
   - 保留 C 组维度为显式声明；
   - 更新 `reconcile()` 措辞为“声明能力 vs 观测结果”。
3. Phase-2 harness 上线后即可免费获得元数据（全部 23 个已声明）——基准测试侧仅剩传输驱动的工作。

---

## 注意事项清单

- [ ] 读取**静态**的 `harness_capabilities()`，而非 `Executor.supports_*`。
- [ ] 仅派生 A + B 组；保留 `basic_turn` / `tool_calling` / `policy_deny` 为显式声明。
- [ ] 不要将 `policy_deny` 等同于 `elicitation`。
- [ ] 在探测验证前，将非 P0 的 `interrupt`/`streaming` 视为最佳努力值。
- [ ] 社区插件 harness 也通过 `harness_capabilities()` 流入——manifest 应容忍无声明能力的 harness（稀疏字典），而非抛出 `KeyError`。
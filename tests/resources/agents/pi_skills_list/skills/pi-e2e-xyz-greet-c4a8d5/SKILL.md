---
name: pi-e2e-xyz-greet-c4a8d5
description: 测试问候器 — Pi 技能端到端测试。技能名称中包含唯一后缀 c4a8d5，因此代理输出中的字符串匹配可证明 Pi 已加载此技能。
---

# Pi 端到端问候（c4a8d5）

这是 `tests/e2e/test_pi_skills_filter_e2e.py` 的固定技能。技能主体本身并不重要 — 测试断言的是技能名称（`pi-e2e-xyz-greet-c4a8d5`）是否出现在代理枚举技能的响应中。
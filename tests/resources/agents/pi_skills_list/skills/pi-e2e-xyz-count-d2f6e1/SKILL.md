---
name: pi-e2e-xyz-count-d2f6e1
description: 测试计数器 — pi 技能端到端测试。技能名称中包含唯一后缀 d2f6e1，因此代理输出中的字符串匹配可证明 Pi 已加载此技能。
---

# Pi 端到端计数（d2f6e1）

这是 `tests/e2e/test_pi_skills_filter_e2e.py` 的测试夹具技能。技能正文本身无关紧要——测试断言的是技能名称（`pi-e2e-xyz-count-d2f6e1`）是否出现在代理枚举技能的响应中。
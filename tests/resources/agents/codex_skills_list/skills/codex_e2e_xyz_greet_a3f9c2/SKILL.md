---
name: codex_e2e_xyz_greet_a3f9c2
description: 测试问候器 — codex 技能端到端测试。技能名称中包含唯一后缀 a3f9c2，因此代理输出中的字符串匹配可证明 codex 已加载此技能。
---

# Codex 端到端问候（a3f9c2）

这是 `tests/e2e/test_codex_skills_filter_e2e.py` 的测试夹具技能。技能主体内容无关紧要 — 测试断言的是 SKILL 名称（`codex_e2e_xyz_greet_a3f9c2`）是否出现在代理枚举技能的响应中。
---
name: codex_e2e_xyz_count_b8d4e7
description: 测试计数器 — codex 技能端到端测试。唯一后缀 b8d4e7 出现在技能名称中，因此代理输出中的字符串匹配可证明 codex 已加载此技能。
---

# Codex 端到端计数（b8d4e7）

这是 `tests/e2e/test_codex_skills_filter_e2e.py` 的测试夹具技能。技能主体本身并不重要 — 测试断言的是 SKILL 名称（`codex_e2e_xyz_count_b8d4e7`）是否出现在代理枚举技能的响应中。
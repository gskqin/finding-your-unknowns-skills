# 流水线状态

- 内容：长文《A field guide to Claude Fable: finding your unknowns》(找出你不知道的) / Thariq Shihipar (Anthropic)
- 文本：C:\Users\qindream\cangjie-library\raw\找出你不知道的.txt
- 来源URL：https://claude.com/blog/a-field-guide-to-claude-fable-finding-your-unknowns
- 图片目录：C:\Users\qindream\cangjie-library\raw\找出你不知道的_images(11 张；mineru 识别成功 3 张)
- 创建：2026-07-16T00:17:50
- 完成：2026-07-16（全部 5 阶段完成）

## 阶段进度（全部完成 ✓）

- [x] 阶段0 整书理解 -> BOOK_OVERVIEW.md
- [x] 阶段1 并行提取 -> candidates/(framework 16 + principle 19 + case 10 + counter-example 16 + glossary 15 = 76)
- [x] 阶段1.5 三重验证 -> verified.md(12 通过) + rejected/REJECTED.md(9 淘汰降级)
- [x] 阶段2 RIA++构造 -> 12 个 SKILL.md(R/I/A1/A2/E/B 六段)
- [x] 阶段3 Zettelkasten链接 -> INDEX.md + GLOSSARY.md + 12 个 related_skills 回填
- [x] 阶段4 压力测试 -> 12 个 test-prompts.json + 独立 sub-agent 盲测(72 条,12 个 100% 通过,instruction-calibration 修 description 后重测全对) + 12 个 test-results.md
- [x] 阶段5 交付 -> DIGEST.md(约 6500 字) + 安装方式：只仓库不装(用户选)

## 12 个 skill slug

元层: unknowns-tetrachotomy, instruction-calibration, starting-point-context
Pre: blind-spot-pass, brainstorm-scope, prototype-unknown-knowns, reverse-interview, reference-over-description, implementation-plan-volatile-first
During: implementation-notes-deviation
Post: pitch-explainer-handoff, quiz-merge-gate

## 安装方式

用户选"只仓库不装"。skill 保留在 cangjie-library\books\找出你不知道的\。如需安装，INDEX.md 有 PowerShell 命令复制到 ~/.claude/skills/。

## 后续

- 可喂 darwin-skill 进化：darwin evolve books/找出你不知道的/

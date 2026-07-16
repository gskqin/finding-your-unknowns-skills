# Finding Your Unknowns — Skills for collaborating with Claude

> 12 个可被 Claude Code 直接调用的 skill,蒸馏自 Anthropic 博客《A field guide to Claude Fable: finding your unknowns》(Thariq Shihipar, 2026-07-06)。
>
> A set of 12 skills, distilled from Anthropic's blog post on collaborating with Claude Fable, that Claude Code can invoke automatically to help you discover and handle the "unknowns" that bottleneck your work.

## 这是什么

与强 AI agent(如 Claude)协作时,工作质量的瓶颈往往不在模型,而在**你有没有把自己的"未知(unknowns)"讲清楚**。原作者 Thariq Shihipar 把"发现和处理未知"的方法总结成 **3 个元原则 + 9 个模式**。

本项目用 [cangjie-skill](https://github.com/...) 的 RIA-TV++ 流水线,把这 12 个方法分别做成独立的 skill 文件。装进 Claude Code 后,你日常协作遇到对应场景会**自动触发**;想强制用某招就 `/skill名`。

## 定位

本仓库是**底层思维技能库(Thinking Skills)**--教 AI 在动手前发现 unknowns、识别盲点、追问需求。它**不是完整的 Agent 框架**:没有 Verification 闭环、Adversarial 审查、长期 Memory、领域知识 checklist(这些原文未覆盖)。如需扩展为完整 Agent 框架,见 [EXTENSIONS.md](./EXTENSIONS.md)。

## 12 个 skill

| 组 | skill | 一句话 |
|---|---|---|
| 元框架 | `unknowns-tetrachotomy` | 未知四分类,先分类再选发现模式 |
| 元原则 | `instruction-calibration` | 指令太具体/太模糊两头失败的校准 |
| 元原则 | `starting-point-context` | 给 Claude 起点上下文当 thought partner |
| 实现前 | `blind-spot-pass` | 找 unknown unknowns,字面词触发 |
| 实现前 | `brainstorm-scope` | 双向校准防 scope 过窄/过宽 |
| 实现前 | `prototype-unknown-knowns` | 廉价暴露"看到才知道"的隐性偏好 |
| 实现前 | `reverse-interview` | Claude 反向访谈你暴露 unknowns |
| 实现前 | `reference-over-description` | 源码>截图>文档,描述不出时用 |
| 实现前 | `implementation-plan-volatile-first` | 易变在前、机械在后 |
| 实现中 | `implementation-notes-deviation` | 偏离选保守+记 Deviations+继续 |
| 实现后 | `pitch-explainer-handoff` | 复用 unknowns 发现过程加速评审 |
| 实现后 | `quiz-merge-gate` | perfectly 通过 quiz 才 merge |

## 快速开始

```powershell
# 复制到 Claude Code 用户级 skills 目录(所有项目可用)
$dst = "$env:USERPROFILE\.claude\skills"
$slugs = @("unknowns-tetrachotomy","instruction-calibration","starting-point-context","blind-spot-pass","brainstorm-scope","prototype-unknown-knowns","reverse-interview","reference-over-description","implementation-plan-volatile-first","implementation-notes-deviation","pitch-explainer-handoff","quiz-merge-gate")
foreach ($s in $slugs) { Copy-Item -Recurse ".\$s" "$dst\$s" -Force }
```

装好后,正常和 Claude 说话即可,遇到对应场景自动触发。例如说"我接手一个陌生项目,连该问什么都不知道"→ 自动触发 `blind-spot-pass`。

## 文档导览

- **[DIGEST.md](./DIGEST.md)** — 精华长文(约 6500 字)。不想读全文只想看精华的看这篇
- **[INDEX.md](./INDEX.md)** — skill 总览 + 引用图 + 推荐学习顺序
- **[GLOSSARY.md](./GLOSSARY.md)** — 15 个术语共享词典(unknowns 四分类、map/territory、blind spot pass 等)
- **[BOOK_OVERVIEW.md](./BOOK_OVERVIEW.md)** — 整书理解(主旨/骨架/批判)
- 每个 skill 目录含 `SKILL.md`(R/I/A1/A2/E/B 六段) + `test-prompts.json`(darwin 兼容) + `test-results.md`(盲测通过率)

## 触发机制

- **被动自动触发**(主要):Claude 读你的话,匹配 skill 的 `description` 字段,命中则加载该 skill 全文按其"执行步骤(E 段)"回应
- **主动触发**(辅助):`/blind-spot-pass` 这样显式调用
- 每个 skill 的 `description` 都中英双写 trigger 词,经 72 条独立 sub-agent 盲测验证(12 个全部 100% 通过)

## 质量保证

- 76 条候选 -> 三重验证(V1 跨域 / V2 预测力 / V3 独特性)-> 12 个通过(57%)
- 9 个元层单元(根隐喻/三阶段结构/格言等)降级到 DIGEST/INDEX/GLOSSARY,不硬凑成 skill
- 72 条 test case(每个 skill 6 条:3 应触发 + 2 诱饵[含 1 跨 skill 混淆] + 1 边界),独立 sub-agent 盲测,12 个全部 100% 通过
- `instruction-calibration` 首轮 83%(1 条诱饵判错),修 description 突出"方向性偏离 vs 粒度偏离"判据后重测 100%

## 来源与版权

- 源文:《A field guide to Claude Fable: finding your unknowns》by Thariq Shihipar,Anthropic 博客,2026-07-06
- 本仓库是**方法论蒸馏**(框架/原则/可执行步骤),非原文转载。所有英文引用均 ≤100 词(fair use)
- 源文版权归原作者/Anthropic 所有,完整原文请阅读 [Anthropic 博客原文](https://claude.com/blog/a-field-guide-to-claude-fable-finding-your-unknowns)

## 更新说明 (v1.1)

根据社区反馈(8.8/10 点评)优化,本次改动:

- **12 个 SKILL.md** 的 A2(触发场景)和 E(执行步骤)补充**法律/商业跨领域举例**
- `blind-spot-pass` / `reference-over-description` 的 B 段补"外部验证提醒"(Claude 输出 ≠ 事实,关键 unknown 需权威源核实)
- `unknowns-tetrachotomy` / `starting-point-context` 强化 meta reflection(unknowns 可能否定问题本身 / 定期回问目标)
- `DIGEST.md` 新增"局限与延伸方向"节
- 新增 `EXTENSIONS.md`(扩展为完整 Agent 框架的 9 步路线图)
- `README.md` 补定位声明

### ⚠️ 关于举例:是示范,不是限定

补充的法律/商业举例**只是示范**,帮助理解如何把通用方法迁移到具体领域。**skill 本身是通用方法论,不限定任何领域**。

- 你如果是医学 / 教育 / 科研 / 工程等其他领域,可以**按同样方式**在 A2/E 段补充自己领域的举例
- 举例加在 A2(触发场景)和 E(执行步骤),**方法论骨架(R 原文 / I 方法论 / A1 书中案例 / B 边界)不变**
- 想要领域特化 checklist(如法律的举证责任/时效、医学的证据等级),建议**新建领域 skill** 组合本仓库通用 skill 使用,而非塞进现有 skill(见 [EXTENSIONS.md](./EXTENSIONS.md))

### 不在本次改动范围(保持蒸馏定位)

社区反馈提到的 Verification 闭环 / Adversarial 审查 / 长期 Memory,原文未覆盖,不属于本仓库蒸馏范围。这些作为"延伸方向"写在 EXTENSIONS.md,欢迎 PR 贡献。

## 致谢

- 原文作者 [Thariq Shihipar](https://claude.com/blog/a-field-guide-to-claude-fable-finding-your-unknowns)(Anthropic)
- 蒸馏流水线 [cangjie-skill](https://github.com/...)(RIA-TV++ methodology)
- 欢迎点评、issue、PR — 这是分享的目的之一

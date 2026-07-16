---
name: implementation-notes-deviation
description: |
  实现阶段中 agent 遇到 edge case 被迫偏离计划时使用：让 agent 选保守默认选项，记入 implementation-notes.md 的 Deviations 段，然后继续前进。承认 unknown unknowns 必然在实现中潜伏，提供"不阻塞 + 不冒险 + 留痕"的可控应对协议，并为下次迭代留下可学习的决策轨迹。不适用于：pre 阶段规划（用 implementation-plan-volatile-first）、post 阶段验证理解（用 quiz-merge-gate）、已知风险的常规处理、极简一次性任务。触发词：edge case / 边界情况、deviate from plan / 偏离计划、implementation notes / 实现笔记、Deviations / 偏离记录。
source_book: 《A field guide to Claude Fable: finding your unknowns》 Thariq Shihipar
source_chapter: During implementation / Implementation notes
tags: [decision-framework, implementation-notes, deviation, learning-loop, conservative-default]
related_skills:
  - slug: implementation-plan-volatile-first
    relation: depends-on
  - slug: pitch-explainer-handoff
    relation: composes-with
---

# Implementation Notes 记录偏离

## R - 原文 (Reading)

> No matter how much planning you do, there are always unknown unknowns lurking. The agent may find during its work that it needs to take a different tack due to an edge case it found in the code. I ask Claude Code to keep a temporary 'implementation-notes.md' file where it keeps track of decisions it makes. If you hit an edge case that forces you to deviate from the plan, pick the conservative option, log it under Deviations, and keep going.
>
> - Thariq Shihipar, During implementation / Implementation notes

---

## I - 方法论骨架 (Interpretation)

无论 plan 做得多充分，实现中总有 unknown unknowns 潜伏--agent 可能在代码里发现 edge case，被迫偏离原计划。这个 skill 的核心是三步协议：**选保守选项 -> 记入 Deviations -> 继续前进**。

"保守"意味着选风险更小、更可逆、副作用更可控的方案，而非信息不足状态下无法确认的"最优"方案。

"记 Deviations"不是事后总结，而是实现中即时留痕：偏离了什么、为什么、选了什么、可能有什么影响。这让偏离不被无声吞没，变成可审计、可学习的资产。

"继续"意味着不因局部偏离而阻塞整体推进--但这是 learning loop 的一环：本次的 Deviations 是下次 attempt 的输入，帮你在下一次 plan 里预先覆盖同类 edge case。

本质：**不试图消灭实现中的意外（不可能），而是给意外一个可控的应对协议**。

---

## A1 - 书中的应用 (Past Application)

### 案例 1: 让 Claude Code 维护 implementation-notes.md 记录偏离决策

- **问题**: 作者在实现阶段发现，无论 plan 多充分，agent 总会在代码里遇到 edge case 需要换方向。如果没有机制记录这些偏离，下一次 attempt 会重蹈覆辙--同类 edge case 反复出现却从未被沉淀。
- **方法论的使用**: 作者要求 Claude Code 维护一个临时的 implementation-notes.md（或 .html）文件，记录它所做的所有决策。配套规则明确：遇到迫使偏离 plan 的 edge case 时，选保守选项，在"Deviations"标题下记录偏离，然后继续推进。
- **结论**: 这套协议承认"实现中一定会有 unknown unknowns"（作者用"the truth is...lurking"强调这是必然而非偶发），不试图消灭意外，而是把意外的处理记录成可学习的资产。
- **结果**: 作者将此作为习惯做法持续使用，用于跨 attempt 学习--每次迭代的 Deviations 成为下一次 plan 的输入，逐步把 unknown unknowns 转化为已知风险。

---

## A2 - 触发场景 (Future Trigger) ★

### 用户会在什么情境下需要这个 skill?

1. **实现中 agent 发现 edge case 需要偏离 plan**：agent 在代码里遇到 plan 没覆盖的边界情况（如 API 行为与文档不符、数据格式有意外变体、依赖库版本兼容问题），需要做决策但不想停下来等用户。
2. **长 session 实现中遇到 unexpected 行为需要即时纠偏**：长程任务中 agent 发现某个假设不成立，需要调整方向，但不想中断整个 session 的推进节奏。
3. **多次 attempt 同一任务，需要从上次偏离中学习**：上一次实现留下的 Deviations 记录揭示了一类 edge case，本次 plan 应预先覆盖--notes 是 attempt 之间的学习桥梁。
4. **agent 自主决策权限范围内的偏离需要审计**：用户给了 agent 一定的自主决策空间，但要求偏离必须留痕，以便事后 review 时知道 agent 在哪里做了什么选择。
5. **法律文书起草中 agent 发现法条冲突/规则竞合需要偏离原方案**：起草起诉状、代理意见时，agent 在研究中发现你指示适用的法条与另一法条存在冲突或竞合（如特别法与一般法、新法与旧法、地方司法裁判口径不一致），需要选最保守的处理口径（如同时引述新旧规定、把数值裁量留给法院），记入 Deviations 继续起草，而不是停下来等用户或擅自改方案。
6. **商业合同审阅中 agent 发现条款间隐藏冲突需要即时处理**：审阅合同时，agent 发现某条款与另一条款存在潜在冲突（如违约金条款与免责条款相互矛盾），或与行业监管要求不符，需要选保守解释口径记入 notes 继续推进，而非自行修改合同条款。

### 语言信号 (用户的话里出现这些就应激活)

- "遇到 edge case / hit an edge case"
- "需要偏离计划 / deviate from the plan"
- "implementation notes / 实现笔记"
- "Deviations / 偏离记录"
- "没料到这个 / didn't expect this"
- "需要换方向 / take a different tack"
- "怎么不卡住又不留隐患"

### 与相邻 skill 的区分

- 与 `implementation-plan-volatile-first` 的区别：**plan 是 pre 阶段产出**（实现前聚焦易变部分供用户 review，暴露"你可能要改的决策点"）；**notes 是 during 阶段记录**（实现中遇到 edge case 的实际偏离留痕）。plan 是"预测哪里会变"，notes 是"记录实际变了什么"。先有 plan，实现中偏离 plan 时才用 notes。
- 与 `quiz-merge-gate` 的区别：**notes 是 during 阶段纠偏**（实现中记录偏离，保证当下不卡住）；**quiz 是 post 阶段验证**（交付后考你确认理解了所有改动）。notes 防止"偏离无痕累积"，quiz 防止"合并不懂的代码"。notes 是写给下一次 attempt 的，quiz 是写给当下合并决策的。

---

## E - 可执行步骤 (Execution)

当 skill 被激活后, agent 应按以下步骤执行:

1. **选保守选项**
   - 遇到迫使偏离 plan 的 edge case 时，在可选方案中选择风险更小、更可逆、副作用更可控的方案（conservative option），而非追求当前信息不足状态下无法确认的"最优"方案。
   - 完成标准: agent 明确表述了遇到什么 edge case、有哪些可选方案、为什么选了保守的那个。
   - 判停条件: 若 edge case 表明 plan 本身有根本性方向错误（不是局部偏离而是问题定义有误），则不能选保守方案继续--停下来，回到 pre 阶段重新规划（触发 `implementation-plan-volatile-first` 或 `blind-spot-pass`）。

2. **记入 Deviations**
   - 在 implementation-notes.md 的 Deviations 段下记录四要素：偏离了什么（原 plan 的哪部分）、为什么偏离（edge case 是什么）、选了什么保守方案、可能有什么影响。
   - 完成标准: Deviations 段新增一条记录，含上述四要素，可被下次 attempt 直接读取学习。
   - 判停条件: 若偏离涉及安全、数据完整性、不可逆副作用等高风险领域，则不能"记录后继续"--必须停下来请用户决策，不能由 agent 自主选保守选项。

3. **继续前进**
   - 记录偏离后，按调整后的方向继续推进实现，不因局部偏离而阻塞整体进度。
   - 完成标准: agent 在记录 Deviations 后恢复推进，未在偏离点卡住。
   - 判停条件: 若同一任务累积 Deviations 超过合理阈值（如 3 次以上同类偏离），说明 plan 质量不足或 unknown unknowns 密集，应停下来重做 plan 而非继续打补丁。

### 跨领域应用举例：法律文书起草遇法条冲突

场景：起草民间借贷代理意见时，原 plan 指示按"年利率 24% 司法保护上限"主张利息。实现中 agent 发现 2020 年 LPR 改革后上限已改为"一年期 LPR 的 4 倍"（约 13.8%），原 plan 引用的 24% 标准已失效。

- **选保守选项**：不按原 plan 主张 24%（会被法院直接驳回），也不擅自改为 4 倍 LPR（超出用户指示范围），而是选保守处理--在文书中同时说明新旧标准，主张"按当时有效的司法保护上限计算，具体以法院认定为准"，把数值裁量留给法院。
- **记入 Deviations**：在 implementation-notes.md 记录"偏离原 plan 的利息主张标准：原 plan 引 24% 上限已失效（LPR 改革），选保守处理同时引新旧标准，可能影响当事人对利息金额的预期"。
- **继续前进**：不因此中断整个文书起草，记录后继续推进其余部分，事后向用户提示此偏离由用户定夺最终口径。

---

## B - 边界 (Boundary) ★

### 不要在以下情况使用此 skill

- **pre 阶段规划时**：此时还没开始实现，不存在"偏离"。要做的是 plan 本身--用 `implementation-plan-volatile-first` 聚焦易变部分供 review。
- **post 阶段验证理解时**：实现已完成，需要的是确认你理解了所有改动--用 `quiz-merge-gate` 考自己，不是记录偏离。
- **已知风险的常规处理**：plan 已覆盖的风险处理是执行计划，不是偏离--只有 plan 没覆盖的 edge case 才算偏离。
- **极简一次性任务**：对 1 小时内的小任务维护 implementation-notes.md 的开销可能超过收益，"cheap"是相对的。

### 作者在书中警告的失败模式

- **ce09: 再怎么规划也有 unknown unknowns 潜伏，无机制则重蹈覆辙**。作者用"the truth is...lurking"强调这不是偶发而是必然。失败信号：计划被视为"执行脚本"而非"可偏离的假设"；agent 偏离计划后没有留下任何记录；同一类 edge case 在不同任务里反复出现却从未被沉淀。没有 notes 机制，每次迭代都从零开始踩同样的坑。

### 作者的盲点 / 时代局限

- **"保守选项"如何界定未展开**：文章是 5 分钟博客形式，每个 pattern 只给 1-2 个 example prompt，无法展开适用边界。什么算"保守"、谁来定义"风险更小"，作者没有给出判断框架--对新手来说，可能无法判断哪个选项更保守。
- **假设记录者能准确描述偏离的影响**：Deviations 记录要求写"可能有什么影响"，但这假设记录者能预见偏离的下游后果。对不熟悉 codebase 的用户或 agent，影响预判可能不准，记录的"学习价值"打折扣。
- **维护 notes 文件本身有成本**：作者把 notes 归入"cheap way"，但维护 implementation-notes.md 消耗 token、注意力和 session 上下文。对预算受限或极简任务，这个开销未必值得。
- **案例集中于个人/小团队工作**：作者的经验来自视频剪辑、UI 设计等个人创意性工作。对企业级多人协作场景，notes 的维护、共享、跨人学习机制未涉及--团队里谁来记、谁来读、如何对齐，都是未展开的问题。

### 容易混淆的邻近方法论

- **与 `implementation-plan-volatile-first` 混淆**：两者都涉及"plan"，但 plan 是实现前的预测性产物（pre 阶段），notes 是实现中的实际偏离记录（during 阶段）。plan 预测哪里会变，notes 记录实际变了什么。
- **与 `quiz-merge-gate` 混淆**：两者都是"验证"机制，但 notes 验证的是"偏离是否被记录"（过程中纠偏），quiz 验证的是"你是否理解了改动"（交付后确认）。
- **与通用"写开发日志"混淆**：常规 dev log 是事后总结，不强调"保守默认"和"不阻塞"的协议；本 skill 的核心是"遇到偏离时即时选保守 + 留痕 + 继续"的三步动作，不是事后回忆。

---

## 相关 skills (阶段 3 填充)

- depends-on: `implementation-plan-volatile-first`（notes 记录的是对 plan 的偏离，需先有 plan）
- composes-with: `pitch-explainer-handoff`（notes 里记录的 Deviations 是 explainer 的素材，向评审者展示你处理过的 edge case）

---

## 审计信息

- **验证通过**: V10 ✓ (V1 跨域 ✓ / V2 预测力 ✓ / V3 独特性 ✓)
- **测试通过率**: 待测 (详见 test-prompts.json)
- **蒸馏时间**: 2026-07-16

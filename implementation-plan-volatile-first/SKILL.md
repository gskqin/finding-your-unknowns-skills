---
name: implementation-plan-volatile-first
description: |
  在探索收敛后、准备进入实现时调用。让 Claude 出实现计划（implementation plan），按变动可能性排序而非执行顺序--data model / type interface / UX flow 等易变决策前置供你审查，机械重构埋底部信任 Claude 不审。把 review 预算花在高杠杆决策点，投入实现前暴露需调整的 unknowns。plan 审查满意后开新 session 传 artifacts 进入实现。不适用于：仍在发散探索（用 brainstorm-scope）；实现中记录偏离（用 implementation-notes-deviation）；纯机械任务无易变决策点。trigger 词：implementation plan / 实现计划 / review 哪部分 / 让 Claude 出个 plan / plan 聚焦什么。
source_book: 《A field guide to Claude Fable: finding your unknowns》 Thariq Shihipar
source_chapter: Pre-implementation / Implementation Plans
tags: [decision-framework, implementation-plan, volatile-parts, review-budget]
related_skills:
  - slug: brainstorm-scope
    relation: depends-on
  - slug: starting-point-context
    relation: depends-on
  - slug: brainstorm-scope
    relation: contrasts-with
  - slug: implementation-notes-deviation
    relation: composes-with
  - slug: quiz-merge-gate
    relation: composes-with
---

# Implementation Plan 聚焦易变部分

## R - 原文 (Reading)

> "When I think I'm ready to implement, I tend to ask Claude to put together an implementation plan for me to review. The plan focuses on the parts that might be most likely to change such as data models, type interfaces, or UX flows. This allows Claude to surface things I might actually need to alter."
>
> "Write an implementation plan in HTML, but lead with the decisions I'm most likely to tweak: data model changes, new type interfaces, and anything user-facing. Bury the mechanical refactoring at the bottom, I trust you on that part."
>
> - Thariq Shihipar, Pre-implementation / Implementation Plans

---

## I - 方法论骨架 (Interpretation)

准备实现时，让 Claude 出一份 implementation plan（实现计划）供你审查--但计划的结构不是按执行步骤排序，而是按变动可能性排序：data model 变更、type interface、UX flow 等"改了会牵一发动全身"的易变决策前置（lead with），机械重构埋底部（bury at bottom）。计划的用途不是指导执行，而是 surfacing decisions to tweak--让你看到可能需要调整的决策点，在投入实现前暴露 unknowns。机械部分你信任 Claude，不需要 review；review 预算花在易变部分这个高杠杆处。plan 审查满意后，开新 session 把 planning artifacts 传入，给 Claude 干净上下文进入实现。

---

## A1 - 书中的应用 (Past Application)

### 案例 1: 实现前让 Claude 出 plan 聚焦易变部分

- **问题**: 作者认为可以开始实现，但不确定哪些决策点在实现中可能需要调整，也不确定自己的 unknowns 是否已充分暴露
- **方法论的使用**: 让 Claude 出 implementation plan，要求 plan 聚焦最可能变动的部分（data models、type interfaces、UX flows），把机械重构埋底部。plan 的目标是让 Claude 浮现作者可能需要调整的决策点，而非列出执行步骤
- **结论**: plan 的结构是"易变在前、机械在后"，把 review 预算花在高杠杆决策点而非浪费在确定的部分
- **结果**: 作为习惯做法持续使用，帮助作者在投入实现前暴露需调整的 unknowns，避免实现中才发现关键决策要改

### 案例 2: plan 满意后开新 session 传 artifacts

- **问题**: planning 阶段的探索性对话会稀释实现阶段的信号，如何在进入实现时既保留 planning 成果又不让上下文被噪音污染
- **方法论的使用**: plan 审查满意后，开一个新 session，把 planning 阶段产出的 artifacts（spec 文件、prototype 等）作为 prompt 传入新 session
- **结论**: 给 Claude 一个干净的 context window，同时保留 planning 阶段编译出的全部信息，实现"Pre -> During"阶段的干净过渡
- **结果**: 作为工作流习惯持续使用，用新 session 隔离上下文避免 planning 阶段的探索性噪音污染实现阶段

---

## A2 - 触发场景 (Future Trigger) ★

### 用户会在什么情境下需要这个 skill?

1. brainstorm / interview / prototype 等探索收敛后，准备进入实现--需要一份聚焦易变决策点的 plan 供审查，而非按步骤排列的执行清单
2. Claude 给了一份很长的实现计划，你不知道该重点 review 哪部分--需要按变动可能性重新排序，把 review 预算花在高杠杆处
3. 即将投入一个涉及 data model 变更或新 type interface 的大型实现--需要在动手前确认这些"改了牵一发动全身"的决策点
4. 长任务完成后结果出错，怀疑是计划阶段 unknowns 没覆盖够--需要诊断是 unknowns 定义不够还是计划不够适应 unknowns，可能需要重做一份允许适应的计划
5. **法律**：让 Claude 规划复杂文书起草（起诉状/答辩状/代理词），plan 要前置"诉讼请求怎么提（请求权基础、各项请求构成与顺位）/证据怎么组织（举证目录、证明目的、证据分组）/争议焦点回应顺序"这些改了牵一发动全身的决策供 review，法条引用格式规范等机械部分埋底部
6. **商业**：准备谈判或商业方案时，plan 要前置"核心诉求/让步梯度/关键条款取舍"这些谈判中易变的决策点供审查，标准模板套用、格式排版等机械部分埋底部

### 语言信号 (用户的话里出现这些就应激活)

- "implementation plan / 实现计划"
- "review 哪部分 / 该重点看哪块 / 哪些需要我审"
- "让 Claude 出个 plan / 让 Claude 规划一下"
- "plan 聚焦什么 / 计划重点放哪"
- "准备实现了 / ready to implement / 可以开始做了"
- "这个计划太长不知道看哪 / plan 里哪些重要"

### 与相邻 skill 的区分

- 与 `brainstorm-scope` 的区别: brainstorm 在更早的发散阶段，用 intent 定 scope 防过窄/过宽，目标是"探索有哪些可能"；plan 在收敛后聚焦易变部分做审查，目标是"确定要做什么后审查关键决策"。顺序：brainstorm -> interview/prototype -> plan -> 实现。
- 与 `implementation-notes-deviation` 的区别: plan 是 pre 阶段--实现前出计划审查易变决策，预判"哪些会变"；notes 是 during 阶段--实现中记录偏离计划的决策，记录"实际变了什么"。plan 是预判，notes 是事后留痕。
- 与 `reverse-interview` 的区别: interview 是 brainstorm 后仍有 unknowns 时让 Claude 问你以暴露 unknowns，方向是"Claude 问你"；plan 是 unknowns 基本明确后聚焦易变决策点做审查，方向是"你审 Claude 的计划"。interview 发现 unknowns，plan 审查已知 unknowns 的决策。

---

## E - 可执行步骤 (Execution)

当 skill 被激活后, agent 应按以下步骤执行:

1. **让 Claude 出 implementation plan，指定"易变在前、机械在后"的结构**
   - 指示 Claude：plan 要 lead with 最可能变动的决策（data model 变更、新 type interface、用户可见的 UX flow），机械重构 bury at bottom。明确告诉 Claude"机械部分我信任你，不需要我审"
   - 完成标准: plan 中易变部分在前且足够具体（能看到具体的数据模型/接口定义/流程决策），机械部分在底部且简略

2. **审查 plan 的易变部分，标记需调整的决策点**
   - 逐项审查前置的易变决策，对每个决策点问"这是否是我想要的？改了会牵动什么？"。对有异议的决策点与 Claude 协商调整
   - 完成标准: 你对所有易变决策无异议，或已与 Claude 协商调整到位
   - 判停条件: 若审查中发现大量 unknowns 仍未定义（你无法判断决策对错），说明尚未准备好出 plan，退回 `blind-spot-pass` 或 `reverse-interview` 先补 unknowns，再重新出 plan

3. **plan 满意后开新 session，把 planning artifacts 传入进入实现**
   - 新开 session，把 spec 文件、prototype、审查后的 plan 作为 artifacts 传入 prompt，让 Claude 在干净上下文中开始实现。不要在 planning 阶段的原 session 继续干活
   - 完成标准: 新 session 收到 artifacts 并开始实现，context 不含 planning 阶段的探索性噪音

### 跨领域应用举例

**法律文书起草（起诉状/代理词）**: plan 前置三类易变决策供审查--
- **诉讼请求怎么提**: 请求权基础选择（如违约 vs 侵权竞合）、各项请求的构成要件与顺位、诉请金额计算方式
- **证据怎么组织**: 举证目录、每份证据的证明目的、证据分组逻辑（按请求权要件分组 vs 按时间顺序分组）
- **争议焦点回应顺序**: 针对法官可能归纳的焦点（如合同效力、违约责任、损失认定）逐一回应的排序

底部埋机械部分：法条引用格式规范（条/款/项写法、引证核验）、文书格式模板套用、当事人信息栏填写等。

---

## B - 边界 (Boundary) ★

### 不要在以下情况使用此 skill

- **仍在发散探索阶段**: scope 未定、方向未收敛时出 plan 过早。plan 假设你已经知道要做什么，只是要审查怎么做。此时该用 `brainstorm-scope`。
- **纯机械任务无易变决策点**: 如果任务没有 data model / type interface / UX flow 级别的决策（如批量重命名、格式统一、依赖升级），plan 聚焦易变部分无意义，直接让 Claude 做。
- **任务足够简单**: 出 plan 的成本（token + 时间）可能超过直接做的成本。作者称这些 pattern 为"cheap way"但对简单任务未必成立，保险对低风险场景是浪费。

### 作者在书中警告的失败模式

- **ce04 - 把 plan 当终点**: 仅靠提前规划不够，unknowns 会藏在实现深处，或指向"你其实应该换一种方式解决问题"。plan 不是一次性执行脚本，而是可偏离的假设。警告信号：计划很完美但实现到一半频繁卡壳，或发现"其实这个问题该用完全不同的范式"。
- **ce09 - unknown unknowns 仍潜伏**: 再怎么规划也有 unknown unknowns 潜伏，实现中 edge case 会迫使改道。若没有 `implementation-notes-deviation` 机制记录偏离，下一次迭代重蹈覆辙。警告信号：计划被视为"执行脚本"而非"可偏离的假设"，agent 偏离后没留记录。
- **ce10 / p18 - 长任务出错诊断**: 长程任务回来错了，不要归因"模型不行"或"prompt 不行"而改措辞，要归因到两种根因之一：(1) unknowns 没定义够--回去花更多时间定义；(2) 计划不够适应 unknowns--重做一份允许你和 Claude 在 unknowns 上适应的计划。警告信号：反复微调 prompt 但长任务质量不提升，计划是线性脚本而非"允许中途适应"的结构。

### 作者的盲点 / 时代局限

- **博客形式限制**: 5 分钟阅读的博客只给 1-2 个 example prompt，无法展开 plan 的适用边界、失败案例和成本权衡。"易变部分"的判定标准未深入讨论，读者需自行判断哪些决策属于易变。
- **假设用户能区分易变与机械**: plan 聚焦易变部分的前提是用户能判断哪些决策易变、哪些是机械的。对新手或不熟悉 codebase 的用户，这个区分本身就是 unknown--可能把易变部分当机械跳过审查，或把机械部分当易变浪费 review 预算。
- **cheap 的相对性**: 出 plan 消耗 token 和时间，对预算受限用户或简单任务，"cheap way"未必成立。作者默认高频迭代低成本。
- **立场偏向**: 作者是 Anthropic 员工，把"计划不够好"归因于用户 unknowns 管理不足，淡化模型能力限制。最强反对意见认为这套方法论是"用更多 Claude 交互弥补 Claude 不可靠"的循环论证--若模型足够好，用户不该需要这么多层脚手架来审查计划。

### 容易混淆的邻近方法论

- **与 brainstorm-scope 混淆**: 两者都在实现前，但 brainstorm 是发散探索定 scope（"探索有哪些可能"），plan 是收敛后审查易变决策（"确定要做什么后审查关键决策"）。若用户还在"不知道要做多大"的阶段，应先 brainstorm 再 plan。
- **与 implementation-notes-deviation 混淆**: plan 是 pre 阶段预判易变点，notes 是 during 阶段记录实际偏离。plan 审查的是"我预判哪些会变"，notes 记录的是"实际变了什么"。两者互补：plan 给 notes 提供偏离基准，notes 验证 plan 的预判准确性。

---

## 相关 skills (阶段 3 填充)

- depends-on: `brainstorm-scope`（plan 在 brainstorm 收敛 scope 之后）、`starting-point-context`
- contrasts-with: `brainstorm-scope`（plan 收敛聚焦 vs brainstorm 发散探索）
- composes-with: `implementation-notes-deviation`（plan 产出的计划是 notes 记录偏离的基准）、`quiz-merge-gate`（plan->实现->quiz 验证）

---

## 审计信息

- **验证通过**: V09 ✓
- **测试通过率: 待测** (详见 test-prompts.json)
- **蒸馏时间**: 2026-07-16

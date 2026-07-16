---
name: pitch-explainer-handoff
description: |
  功能做完要交付评审、审批或交接时，在交付文档内嵌 pitch 和 explainer 工件，复用你在实现前/中发现 unknowns 的过程作为解释素材。触发词：pitch / explainer / 交付 / 评审 / 审批 / buy-in / handoff / review / approval / 交接。加速理解：让评审者从你的同一 unknowns 起点理解设计决策；加速审批：向专家证明你已考虑他们预见的 unknowns 和常见失败点。不适用于：纯个人项目无评审环节、交付对象只有自己、任务极简无设计决策需解释。与 quiz-merge-gate 区别：本 skill 帮别人理解，quiz 考自己理解。
source_book: 《A field guide to Claude Fable: finding your unknowns》 Thariq Shihipar
source_chapter: Post implementation / Pitches and explainers
tags: [decision-framework, pitch, explainer, buy-in, review-acceleration]
related_skills:
  - slug: quiz-merge-gate
    relation: contrasts-with
  - slug: implementation-notes-deviation
    relation: composes-with
---

# Pitches & Explainers（交付侧理解加速）

## R - 原文 (Reading)

> "Building pitch and explainer artifacts in the final document helps: Accelerate understanding when reviewers start with the same unknowns you did; Accelerate approvals when experts want to see you accounted for the unknowns and common failure points they would have anticipated."
>
> - Thariq Shihipar, Post implementation / Pitches and explainers

---

## I - 方法论骨架 (Interpretation)

交付时不只交产物，还要在最终文档里内嵌 pitch 和 explainer 两个工件。这里说的 pitch/explainer 不是独立的推销文档或科普文档，而是"打包进交付物"的组件，服务于两个目标。

第一是加速理解：评审者一开始和你有同样的 unknowns（地图与疆域之差），你把自己发现 unknowns 的过程复用为解释素材，等于替他们走了一遍发现之路，让他们从你的起点理解你为何做出这些设计决策。

第二是加速审批：专家审批慢，是因为他们想确认你是否考虑了他们能预见的 unknowns 和常见失败点。你在 explainer 里主动展示已处理这些，审批就不必再反复追问。

核心动作：把 prototype、spec、implementation notes 打包成单个文档，以成果展示（demo GIF）开头。本质是把"你的 unknowns 发现过程"变成"他人的理解起点"--你前置的探测工作同时服务交付。

---

## A1 - 书中的应用 (Past Application)

### 案例 1: 作者建议的打包交付用法（无亲自案例）

- **问题**: 功能做完了，要把成果交给评审者和审批专家，但他们对你的设计决策一无所知，评审反复打回追问"为什么这样做"。
- **方法论的使用**: 把 prototype、spec、implementation notes 合并为单个交付文档，以 demo GIF 开头（lead with demo GIF），在文档内嵌 explainer，从你实现过程中发现 unknowns 的起点出发解释关键设计决策，并显式列出已考虑的失败点。
- **结论**: 评审者能从你的同一 unknowns 起点理解 why（而非只看到 what），审批专家能看到你已考虑他们预见的 unknowns 和常见失败点，审批不再反复追问。
- **结果**: 作者在文中建议此做法并给出 example prompt，但书中无 pitch/explainer 的完整亲自应用案例（V1 验证标注证据中等，缺 Fable 案例直接应用）。Fable 视频案例涉及 prototype 和 implementation notes，但未展示交付侧的 pitch/explainer 闭环。

---

## A2 - 触发场景 (Future Trigger) ★

### 用户会在什么情境下需要这个 skill?

1. **功能做完要交技术评审**，评审反复打回问"为什么这样做""有没有考虑过 X 情况"，你想加速评审通过。
2. **向上级或利益相关方 pitch 一个技术方案**争取 buy-in，需要让他们快速理解你的设计决策依据。
3. **交接代码/项目给其他人**，需要解释 why 而非只交 what，让接手者从你的起点理解。
4. **跨团队交付**，对方团队不熟悉你的 codebase 和设计上下文，需要一份内嵌 explainer 的交付文档拉齐理解。
5. **法律文书交主办律师审批**，助理起草完代理词/答辩状后，附一份解说说明"我考虑过的几个论点取舍、检索到的反例、预判对方可能的抗辩及应对"，让主办律师不必从零推演你的思路，加速签发。
6. **案件交接给同事承办**，原承办律师把案卷和已拟文书打包交接，内嵌 explainer 解释"为何选这个诉讼策略、哪些证据线索已排查排除、哪些风险点已评估但暂缓处理"，接手者从你的判断起点继续而非重复摸索。

### 语言信号 (用户的话里出现这些就应激活)

- "评审总是卡住" / "review keeps getting blocked"
- "怎么让他们理解我的设计" / "how to explain my design"
- "需要 pitch 这个方案" / "need to pitch this approach"
- "交付文档" / "handoff document"
- "审批通不过" / "approval stuck"
- "争取 buy-in" / "get buy-in"
- "他们总是问一样的失败点" / "they keep asking the same failure modes"

### 与相邻 skill 的区分

- 与 `quiz-merge-gate` 的区别: 两者都在 post 阶段，但服务对象相反。pitch/explainer 是帮**别人**理解（服务评审者/审批者/接手者），quiz 是考**自己**理解（确认你真的懂了才 merge）。pitch/explainer 的产出给别人看，quiz 的测验给自己做。一个向外交付理解，一个向内验证理解。
- 与 `implementation-notes-deviation` 的区别: implementation notes 是实现**中**给自己记的偏离日志（输入端，记录 unknowns 的处理轨迹），pitch/explainer 是实现**后**给别人看的理解加速器（输出端，复用 unknowns 发现过程作解释素材）。前者是原始记录，后者是将记录转化为他人可理解的形式。

---

## E - 可执行步骤 (Execution)

当 skill 被激活后, agent 应按以下步骤执行:

1. **盘点 unknowns 发现过程**
   - 回顾你在 pre/during 阶段的产出：blind spot pass 结果、brainstorm 方向、interview 回答、prototype 反应、implementation notes 中的 Deviations 记录。
   - 整理成"我发现了什么 unknown -> 我如何处理"的清单。
   - 完成标准: 清单覆盖至少 3 个你在实现过程中处理过的 unknowns，且每个都标注处理方式。

2. **打包交付文档**
   - 把 prototype、spec、implementation notes 合并为单个文档，以成果展示（demo GIF / 截图 / 可运行链接）开头。
   - 内嵌 explainer：从你的 unknowns 起点解释关键设计决策，让评审者跟随你的发现路径理解 why。
   - 完成标准: 文档包含成果展示 + 从 unknowns 起点的设计解释 + 已处理失败点清单。
   - 判停条件: 若交付对象是纯技术同行且无审批需求，可跳过 pitch（推销展示）只保留 explainer（技术解释）。

3. **标注已考虑的 unknowns 和失败点**
   - 在文档中设专段，列出评审/审批专家可能预见的 unknowns 和常见失败点，说明你已如何处理或为何不适用。
   - 完成标准: 该段落覆盖至少 2 个"专家会问的问题"并附处理说明。
   - 判停条件: 若你无法预见专家会关心什么，回退到步骤 1 做一次从审批者视角的 blind spot pass（"审批这个方案的人会担心什么 unknown unknowns"），再继续。

### 法律应用举例

助理起草完一起合同纠纷的代理词后，不只把代理词 docx 丢给主办律师，而是 lead with 核心论点（"本案胜负手在于第 7 条格式条款的效力，我们主张无效"），随后附 explainer：列出起草过程中考虑过的 3 个 unknowns（条款效力不确定时的备位论点、对方可能援引的最高法相反裁判、己方证据链中一环较弱需补强），并标注每个的处理方式（备位论点已写入第二部分、相反裁判已检索到并作区分说明、证据弱点已申请调查令补强）。主办律师从助理的同一判断起点审视，不必反复追问"你考虑过 X 没有"，签发周期缩短。

---

## B - 边界 (Boundary) ★

### 不要在以下情况使用此 skill

- **纯个人项目无评审/审批环节**: pitch/explainer 的价值在于加速他人理解和审批，没有他人就无服务对象，做出来是给自己看（那应该用 quiz-merge-gate 考自己）。
- **交付对象只有自己**: 你不需要向自己解释自己刚做的设计决策。
- **任务极简、无设计决策需要解释**: 如果交付物只是一次机械改动、没有"为什么这样做"的决策点，explainer 无素材可写，强行写反而增加噪音。

### 作者在书中警告的失败模式

- **读 diff 只能给浅层理解（ce08）**: 长任务结束后只看 code diff 来确认"做了什么"是错觉式理解--diff 显示了改动，但改动的行为意义依赖既有代码路径，diff 本身不呈现这些上下文。这就是为什么交付时需要 explainer：补齐 diff 看不到的行为级因果，让评审者不只看到"改了什么"还理解"为什么这样改会产出这个行为"。若无 explainer，评审者只能像读 diff 一样获得浅层理解。

### 作者的盲点 / 时代局限

- **V1 证据中等，无亲自案例**: 作者在文中给出 example prompt 和建议用法（打包文档 + lead with demo GIF），但书中没有 pitch/explainer 的完整应用案例。Fable 视频案例用到了 prototype 和 implementation notes，却未展示交付侧的 pitch/explainer 闭环。本 skill 的效果缺乏作者亲身验证。
- **案例偏创意个人工作，企业级多人协作未涉及**: 作者的经验集中于个人/小团队创意性工作（视频剪辑、UI 设计）。企业级多人协作中，pitch/explainer 的受众更复杂（跨部门、跨层级、合规要求），审批流程也更长更结构化，作者未涉及这些场景下 explainer 该如何适配。
- **5min 博客形式无法展开适用边界和成本权衡**: 每个 pattern 只给 1-2 个 example prompt，pitch/explainer 的"何时只做 explainer 不做 pitch""explainer 的详细程度如何把握"等边界问题未展开。
- **"cheap"前提未必成立**: 作者把 explainer 视为廉价探测，但写一份高质量的 pitch+explainer 文档需要时间和 token；对预算受限或 deadline 紧迫的场景，投入产出比需自行评估。

### 容易混淆的邻近方法论

- **与 quiz-merge-gate 混淆**: 两者都在 post 阶段，容易都归为"交付后的事"。关键区分是服务对象：pitch/explainer 向**外**--帮评审者/审批者/接手者理解你的工作；quiz 向**内**--考自己是否真的理解了 Claude 做的改动。一个产出给别人看的文档，一个给自己做的测验。同一项工作可能两者都用：先 pitch/explainer 交付给评审者，再用 quiz 确认自己理解了再 merge。
- **与 implementation-notes-deviation 混淆**: implementation notes 是实现中的原始记录（给自己看、记偏离），pitch/explainer 是实现后的转化输出（给别人看、讲理解）。两者是原料与成品的关系：notes 是 explainer 的素材来源之一。

---

## 相关 skills (阶段 3 填充)

- contrasts-with: `quiz-merge-gate`（帮别人理解 vs 考自己理解，都在 post 但服务对象不同）
- composes-with: `implementation-notes-deviation`（notes 记录的 unknowns 发现过程是 explainer 的解释素材）

---

## 审计信息

- **验证通过**: V1 ✓ (证据中等) / V2 ✓ / V3 ✓
- **测试通过率: 待测试** (详见 test-prompts.json)
- **蒸馏时间**: 2026-07-16

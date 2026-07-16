---
name: quiz-merge-gate
description: |
  长 working session 后、合并/定稿代码前，用 quiz 考自己确认真的理解了所有改动时使用。Claude 先给 HTML 报告（含 context/intuition/what done），底部附 quiz，你必须完美通过才放行 merge--这是门禁不是学习测验。适用于：代码改动大、行为依赖既有 code path、diff 看完仍说不出副作用场景。不适用于：一眼看懂的小改动、非代码交付、预算极紧且改动简单。Trigger 词：quiz / 考我 / 考考我懂了没 / merge 前确认 / 定稿前验证 / 确认理解 / quiz me / pass perfectly / merge gate。
source_book: 《A field guide to Claude Fable: finding your unknowns》 Thariq Shihipar
source_chapter: Post implementation / Quizzes
tags: [decision-framework, quiz, verification, merge-gate, self-assessment]
related_skills:
  - slug: implementation-notes-deviation
    relation: depends-on
  - slug: implementation-plan-volatile-first
    relation: depends-on
  - slug: reverse-interview
    relation: contrasts-with
  - slug: pitch-explainer-handoff
    relation: contrasts-with
---

# Quizzes 自我验证（merge 前置关卡）

## R - 原文 (Reading)

> "After a long working session, Claude might have accomplished a lot more than I realized. Reading the code diffs can only give me a light understanding of what happened, since much of the behavior will depend on existing code paths. Asking Claude to quiz me about the change after giving me a bunch of context helps me understand what happens. I only merge after I pass the quiz perfectly."
>
> - Thariq Shihipar, Post implementation / Quizzes

---

## I - 方法论骨架 (Interpretation)

长 session 后 Claude 可能做了远超你理解量的改动。读 code diff 只能给浅层理解--很多行为依赖既有 code path，diff 本身不呈现这些上下文（这是 ce08 警告的"diff 错觉"）。做法分两步：先让 Claude 给一份 HTML 报告（含 context、intuition、what was done），让你带着上下文理解变更；再让 Claude 在报告底部出 quiz 考你。quiz 是 merge 的门禁（g15），不是辅助学习的小测验--你必须 perfectly pass 才放行合并，答错就不 merge。用反向测验确认你真的掌握了行为级影响，而非"看懂了 diff"的错觉。这是一道防止你 approve 自己不懂的代码的自我关卡。

---

## A1 - 书中的应用 (Past Application)

### 案例 1: 作者要求"quiz 完美通过后才 merge"
- **问题**: 长 session 后 Claude 可能做了远超作者理解量的改动，读 code diff 只能给浅层理解（大量行为依赖既有 code path），作者不确定自己是否真的理解了所有改动
- **方法论的使用**: 先让 Claude 给一份带 context/intuition/what was done 的 HTML 报告供阅读，再让 Claude 出 quiz 考自己，硬性规则是必须完美通过 quiz 才 merge
- **结论**: 用反向测验作为 merge 的质量门--答对说明你掌握了改动，答不对说明还有 unknowns 没消除，不该 merge
- **结果**: 作者以此作为 merge 的硬性门槛持续使用，把"我是否真的理解了这次改动"变成合并前的必过关卡

---

## A2 - 触发场景 (Future Trigger) ★

### 用户会在什么情境下需要这个 skill?

1. 长 working session 后 Claude 改了大量代码，你准备 merge 但不确定自己是否真的理解所有改动的行为影响
2. Claude 实现了一个复杂功能，涉及多个既有 code path 的修改，你想在合并前确认自己掌握行为级因果而非只看了 diff
3. 多轮迭代后 code diff 很长，你看完 diff 觉得"大概懂了"但说不出具体会在哪些场景触发副作用
4. 你需要 approve 自己提交的改动并 push 到主干，想在定稿前自我验证理解，避免"approve 了自己不懂的代码"
5. **法律场景**: Claude 大幅改写代理词或答辩状，定稿前让它出题考你——"法官问 X 你怎么回应""这段论证依赖哪个证据""对方抗辩 Y 你如何反驳"，答对才定稿提交法院
6. **商业场景**: Claude 重写商业计划书核心论证链，定稿前出题考你——"投资人质疑 X 你怎么回答""这个市场估算依赖哪个假设""竞品 Y 入场你的护城河在哪"，答对才对外发出

### 语言信号 (用户的话里出现这些就应激活)

- "给我出个 quiz / quiz me on the changes"
- "考我一下 / 考考我懂了没"
- "merge 前先确认我理解了 / make sure I understand before merging"
- "定稿前验证一下 / verify before finalizing"
- "确认理解 / confirm my understanding"
- "pass perfectly 才合并 / only merge after I pass"

### 与相邻 skill 的区分

- 与 `reverse-interview` 的区别: 两者都是"Claude 问你"，但方向和时机相反。quiz 是 post 阶段--Claude 考你，验证你对已完成改动的理解，目的是确认已知；interview 是 pre 阶段--Claude 问你，暴露你开始前的 unknowns，目的是发现未知。quiz 验证你已经懂了，interview 逼你发现自己还没懂。
- 与 `pitch-explainer-handoff` 的区别: 受众和目的不同。quiz 考自己（确认我自己懂了才 merge），是门禁；pitch/explainer 帮别人（让评审者从你的同一起点理解），是加速器。quiz 不通过就卡住合并，pitch 做得好则加速别人 approve。
- 与"review 代码再合并"的常识区别: review diff 是浅层理解（ce08：diff 只显示改动，不显示行为依赖的既有 code path），quiz 是行为级验证--考的是"这个改动在哪些场景会产生什么行为"，不是"改了哪一行"。

---

## E - 可执行步骤 (Execution)

当 skill 被激活后, agent 应按以下步骤执行:

1. **生成 HTML 报告**
   - 让 Claude 生成一份 HTML 报告，包含三部分：context（改动的上下文和背景）、intuition（为什么这样改、设计思路）、what was done（具体做了什么）
   - 完成标准: 报告覆盖本次 session 的所有改动，你能读完并形成对变更的整体理解

2. **出 quiz**
   - 让 Claude 在报告底部附 quiz，题目考行为级理解：改动会在哪些场景触发什么行为、与既有 code path 如何交互、有哪些副作用边界
   - 完成标准: quiz 题目覆盖行为影响和副作用场景，而非"改了哪一行"的代码风格题
   - 判停条件: 若 quiz 题目只在考代码风格或行级细节，要求 Claude 重出行为级题目后再作答

3. **perfectly 通过才 merge**
   - 你作答，Claude 判分；只有全部答对（perfectly pass）才放行 merge
   - 完成标准: 全部答对，无任何错误
   - 判停条件: 若有任何答错，不允许 merge--重读报告对应部分后重考，直到完美通过

### 法律领域应用举例

Claude 大幅改写了一起民事案件的代理词，补充了违约金调整抗辩和新证据引用。定稿前按本 skill 三步走：先让 Claude 出 HTML 报告说明改写思路（为何调整论证顺序、新增抗辩的法律依据、引用了哪几份证据）；再让 Claude 在报告底部出 quiz--"法官问'违约金是否过分高于损失'你怎么回应""第二段论证依赖哪份证据""对方主张诉讼时效经过你如何反驳"；你作答，Claude 判分，全部答对才定稿提交。答错说明你对改写后的论证链仍有 unknowns，重读报告对应部分后重考。

---

## B - 边界 (Boundary) ★

### 不要在以下情况使用此 skill

- 一眼看懂的小改动（如改 typo、调常量、重命名变量）--quiz 是过度流程，直接 merge 即可，门禁成本超过收益
- 非代码交付（如写文档、配置文件、纯文本产物）--没有"行为依赖既有 code path"的问题，diff 浅层理解已足够，quiz 价值低
- 预算极紧且改动简单的场景--quiz 消耗额外 token 和时间，对低风险改动是浪费（ce16 的"cheap 未必成立"同样适用于 quiz）

### 作者在书中警告的失败模式

- **ce08 - 读 code diffs 只能给浅层理解**: 长任务结束后只看 diff 来确认"做了什么"是错觉式理解。diff 显示了改动，但改动的行为意义依赖既有代码路径，diff 本身不呈现这些上下文。警告信号：看完 diff 觉得"懂了"但说不出这次改动会在哪些场景触发副作用；review 时只能评价代码风格而非行为正确性；合并后线上出 bug 才发现 diff 里早有伏笔。quiz 模式正是为对治这个失败模式而存在。

### 作者的盲点 / 时代局限

- **quiz 题目和答案都由 Claude 生成**: 若 Claude 对改动或既有 code path 的理解本身有误，quiz 会用看似合理的错误信息强化你的错误理解，形成"错误确认闭环"。作者假设 Claude 能可靠地出题和判分，但 BOOK_OVERVIEW 批判指出"Claude 自身有盲区，可能用看似合理却错误的信息填补"。
- **假设用户能判断自己是否真懂**: quiz 假设答对 = 理解，但新手可能机械答对却仍不理解行为因果，或答错却不知道为什么。作者假设用户有元判断能力，对领域外用户不一定成立。
- **"cheap"对预算受限用户未必成立**: quiz 是额外开销，每个 pattern 都消耗 token 和时间（ce16）。对简单任务，不做 quiz 反而更经济。
- **最强反对意见**: 真正强的 agent 应该主动自我验证并暴露理解差距，而不是等用户要求 quiz 才触发。quiz 的存在本身就说明模型还不能可靠地让用户理解其产出--这是用更多用户侧脚手架弥补模型局限。

### 容易混淆的邻近方法论

- 与 `reverse-interview` 混淆：两者都是"Claude 问你"，但 interview 在 pre 阶段暴露 unknowns，quiz 在 post 阶段验证理解。用错阶段会让 pre 阶段的 quiz 无物可考、post 阶段的 interview 错过验证窗口。
- 与 `pitch-explainer-handoff` 混淆：quiz 考自己（门禁），pitch 帮别人（加速器）。把 quiz 当 explainer 会失去门禁强度，把 explainer 当 quiz 会缺少对自身的验证。
- 与"review diff 再合并"的常识混淆：review diff 是浅层理解（ce08），quiz 是行为级验证。用 review 替代 quiz 会产生"看懂了 diff = 理解了改动"的错觉。

---

## 相关 skills (阶段 3 填充)

- depends-on: `implementation-notes-deviation`（quiz 在实现后，notes 是实现过程的记录）、`implementation-plan-volatile-first`
- contrasts-with: `reverse-interview`（post 阶段考你确认理解 vs pre 阶段 Claude 问你暴露 unknowns）、`pitch-explainer-handoff`（考自己理解 vs 帮别人理解）

---

## 审计信息

- **验证通过**: V12 ✓
- **测试通过率**: 待测 (详见 test-prompts.json)
- **蒸馏时间**: 2026-07-16

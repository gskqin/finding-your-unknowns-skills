---
name: starting-point-context
description: |
  用户开启新 session、进入不熟悉领域、或同一段 prompt 前后效果差异大时使用。核心是给 Claude 你的起点上下文——你在思考过程的哪个位置、对问题和 codebase 的经验——让它当 thought partner 而非纯执行器。不适用于：已有充分上下文的延续 session、纯信息查询、明确的一次性执行任务。Trigger 词：起点上下文 / starting point / thought partner / 思维伙伴 / 我在哪 / where I am / 我是谁 / who I am / 我对这个 codebase 的经验 / experience with codebase。本 skill 是所有其他模式（blind spot pass / interview / brainstorm 等）的前置元原则。
source_book: 《A field guide to Claude Fable: finding your unknowns》 Thariq Shihipar
source_chapter: Help Claude help you
tags: [mental-model, collaboration, thought-partner, starting-context]
related_skills:
  - slug: instruction-calibration
    relation: contrasts-with
  - slug: blind-spot-pass
    relation: composes-with
---

# 起点上下文 / Thought Partner

## R - 原文 (Reading)

> "The most important part of this process is to give Claude context about your starting point. For example, tell it where you are in your thought process; disclose your experience with the problem and codebase; and let it work with you like a thought partner."
>
> - Thariq Shihipar, Help Claude help you

---

## I - 方法论骨架 (Interpretation)

作者把"给 Claude 你的起点上下文"称为整个过程中"最重要的一步"。起点上下文包含三要素：(1) 你在思考过程的哪个位置——刚起步探索、已有方向在验证、还是收尾阶段；(2) 你对这个问题和 codebase 的经验程度——是新手、有部分经验、还是深度同步；(3) 让 Claude 以 thought partner（思维伙伴）而非纯执行器的姿态协作。这不是"附上背景资料"，而是主动暴露"我是谁、我知道什么、我卡在哪"。没有起点上下文，Claude 只能按"行业默认用户"假设你，后续所有模式——blind spot pass 找盲点、interview 反向访谈、brainstorm 定 scope——都会因不了解你而失准。这是一条元原则，优先于所有具体 pattern。

---

## A1 - 书中的应用 (Past Application)

### 案例 1: Fable 视频——从已知起步 (c01)

- **问题**: 作者作为非视频专家，要把 Fable 发布视频的整个剪辑流程交给 Claude Code，这是一个全新领域
- **方法论的使用**: 没有直接下达完整指令，而是"从已知起步"（started with what I did know）——先交代自己确实知道的事（Claude 能用代码剪辑视频、能转录），再逐项暴露不确定的部分（转录精度、UI 同步可行性、调色标准）
- **结论**: 用已知作为锚点，让 Claude 当 thought partner 向 unknown 系统扩展，而非假装知道或盲目下达指令
- **结果**: 完成并发布了 Fable 的 launch video，文章本身即是产物佐证；整个过程印证了"用已知起步→发现具体 unknown→用对应模式消除"的完整迭代循环

### 案例 2: 让 Claude 解释 Whisper——给上下文当 thought partner (c02)

- **问题**: 面临"转录是否足够精确以切除 ums 和长停顿"这一 known unknown，不确定技术路径可行性
- **方法论的使用**: 没有直接让 Claude 去试，而是先请 Claude 解释 Whisper 的工作原理，并评估用 ffmpeg 精确切除的可行性——把 Claude 当 thought partner 来评估技术路径，而非当执行器直接干活
- **结论**: 通过让 Claude 充当解释者/思维伙伴，在动手实现前先评估了可行性，避免盲目试错
- **结果**: 文中未明确写出结论，但作者据此继续推进了后续步骤（Remotion 原型、调色），暗示可行性评估通过

---

## A2 - 触发场景 (Future Trigger) ★

### 用户会在什么情境下需要这个 skill?

1. **开启新 session 或新项目时**——Claude 对你一无所知，此时第一条消息就该交代起点上下文而非直接下指令
2. **进入不熟悉的技术领域或 codebase 区域时**——需要让 Claude 知道你的经验边界，它才能选择教学、提问还是直接做
3. **同一段 prompt 前后效果差异大时**——可能不是 prompt 变了，而是起点上下文变了（对 codebase 熟悉度提升、思考位置不同），需补起点而非改 prompt
4. **感觉 Claude 的回应"太基础"或"太跳步"时**——这是 Claude 不了解你起点的信号，回应太基础说明它假设你是新手，跳步说明它假设你已懂
5. **接手案卷或新案件时**--开头交代"我是原告代理人，争议焦点在合同解除后的损害赔偿，查过《民法典》第 566 条但没查过类案"，让 Claude 知道你的角色、已做功课和经验边界，才能针对性补强而非从零普法
6. **商业决策进入陌生领域时**--交代"我是技术方，对财务模型不熟，正在评估一个 SaaS 项目的可行性"，让 Claude 判断该教你概念、帮你建模型还是直接给结论

### 语言信号 (用户的话里出现这些就应激活)

- "我不知道从哪开始" / "I don't know where to start"
- "我对这个 codebase 不熟" / "I'm not familiar with this codebase"
- "我是新手 / 我不懂这个领域" / "I'm new to this"
- "昨天同样的 prompt 今天不好用了" / "the same prompt stopped working"
- "它把我当新手 / 它跳步了" / "it's treating me like a beginner / skipping steps"
- "和我一起想 / 帮我想想" / "work with me / think with me"

### 与相邻 skill 的区分

- **与 `instruction-calibration` 的区别**: 起点上下文回答"我是谁、我在哪"（身份 + 经验 + 思考阶段），是 self-disclosure（自我披露）；指令平衡回答"指令该多具体"（太具体 vs 太模糊），是 instruction-tuning（指令调参）。先交代起点，再校准指令——**本 skill 优先于 instruction-calibration**。多数人以为具体指令才最重要，但作者把"给起点上下文"称为"最重要的一步"，这是反直觉排序。
- **与 `blind-spot-pass` 的区别**: blind spot pass 是起点上下文交代之后的具体动作（用字面词找 unknown unknowns），本 skill 是它的前置条件——没有起点上下文，blind spot pass 的字面词触发也无法让 Claude 有效协作（p07 规则要求"给 Claude 关于你是谁、你知道什么的上下文"）。
- **本 skill 是所有模式的前置元原则**: blind spot pass / interview / brainstorm / prototype 都依赖于 Claude 知道你是谁、你在哪。不交代起点，所有后续模式都会退化为"按行业默认用户"执行。

---

## E - 可执行步骤 (Execution)

当 skill 被激活后, agent 应按以下步骤执行:

1. **交代思考位置——你在思考过程的哪个阶段**
   - 用一句话说明你当前处于哪个阶段：刚起步探索（"我只有一个模糊想法"）、已有方向在验证（"我想用 X 方案但不确定可行性"）、还是收尾阶段（"实现完了想确认理解"）
   - 完成标准: prompt 中包含明确的阶段定位语句

2. **披露经验程度——你对这个问题和 codebase 的熟悉度**
   - 明确说出你是新手 / 有部分经验 / 深度同步，以及具体熟悉哪些部分、不熟哪些部分
   - 完成标准: prompt 中包含具体的经验自述（不是泛泛的"我有点懂"，而是"我熟悉前端但不熟 auth 模块"这种级别）
   - 判停条件: 若你完全无法判断自己的经验程度（彻底陌生的领域），直接说"我对这个领域完全陌生"，让 Claude 从教学姿态起步——这本身就是一个有效的起点上下文

3. **建立 thought partner 姿态——明确邀请 Claude 以思维伙伴协作**
   - prompt 中包含"和我一起想""帮我想想""当我的 thought partner"类信号，而非纯执行指令
   - 完成标准: Claude 的回应从"执行结果"转为"协作思考"——它会问你问题、教你概念、或主动指出你可能的盲区

### 应用举例: 法律案件中的起点上下文

> "我是彭燕燕民间借贷案的原告代理人。我熟悉《民法典》借款合同章和最高法民间借贷司法解释，但没查过本地法院近三年的类案判决；当前在举证阶段，卡在'现金交付无转账记录'的举证思路上。和我一起想想怎么补强证据链。"

这条 prompt 同时覆盖三要素：思考位置（举证阶段、卡在现金交付举证）、经验程度（熟悉法条但不熟类案）、thought partner 姿态（和我一起想）。Claude 据此能判断：不该普法讲什么是民间借贷，而该直奔类案检索方向和举证策略。

### Meta reflection

**起点上下文不是一次性的**。长任务中应定期回问"我的目标还是对的吗?是不是在解决错误的问题?"，避免在错误方向越走越远。案件从立案到庭审可能跨度数月，中途证据情况、法律关系认定都可能变化--每隔关键节点重新交代一次起点，比固守开局时的假设更有效。

---

## B - 边界 (Boundary) ★

### 不要在以下情况使用此 skill

- **已有充分上下文的延续 session**——Claude 已经知道你是谁、你在哪，重复交代起点上下文是噪音，浪费 context window
- **纯信息查询**（如"Python 的 GIL 是什么"）——不涉及你的起点，不需要 thought partner 姿态，直接问即可
- **明确的一次性执行任务**（如"把这个函数改名为 X"）——执行器姿态足够，交代起点上下文是过度协作

### 作者在书中警告的失败模式

- **把 Claude 当纯执行器而非 thought partner（ce11）**: 只给任务不给起点上下文，Claude 无法针对性帮你发现 unknowns，只能按通用模式回应。Warning signs: Claude 的回应太基础（你觉得被当新手）或太跳步（它假设你已懂）；你从未在 prompt 里提过自己对 codebase / 问题的熟悉度；协作感觉是"我下指令-它执行"而非"一起想"。作者把"给起点上下文"称为"最重要的一步"——没有它，Claude 不知道你是新手还是专家、是探索期还是收尾期，于是无法判断哪些 unknowns 对你重要。

### 作者的盲点 / 时代局限

- **假设用户能语言化自己的起点**: 作者说"tell Claude where you are in your thought process"，但这假设用户有足够的元认知能力来定位自己。对完全的新手或领域外用户，连"unknown unknowns 存在"都不知道，更说不清"我在思考过程的哪个位置"——本 skill 的三要素对这类用户可能不成立。（来自 BOOK_OVERVIEW 批判：假设用户有能力把 unknowns 语言化，但新手可能连"起点"本身都描述不清。）
- **案例集中于个人/小团队创意性工作**: 对企业级多人协作场景未涉及——在多人协作中"你的起点"可能牵涉团队的整体上下文状态，单一个体的起点披露可能不够。
- **反直觉排序的适用性**: 作者称起点上下文是"最重要的一步"，优先于具体指令——但这对简单任务可能过度，对预算受限用户每次都交代起点上下文消耗 token。（来自 BOOK_OVERVIEW 批判：每个 pattern 都消耗 token 和时间，对预算受限用户"cheap"未必成立。）

### 容易混淆的邻近方法论

- **与 instruction-calibration 混淆**: 两者都涉及"给 Claude 什么"，但起点上下文是"我是谁"（身份/经验/思考阶段），指令平衡是"指令多具体"（精度/抽象度）。典型误判：用户觉得"Claude 不懂我"时去改指令措辞，实际问题是没交代起点上下文。
- **与 blind-spot-pass 混淆**: blind spot pass 是本 skill 的直接下游——先交代起点，再做 blind spot pass 才有效。典型误判：用户直接用字面词"blind spot pass"但没交代是谁在做、经验如何，导致 Claude 的盲点扫描脱离用户实际。

---

## 相关 skills (阶段 3 填充)

- contrasts-with: `instruction-calibration`（起点上下文是"我是谁/我在哪"，指令平衡是"指令多具体"，两者互补）
- composes-with: `blind-spot-pass`（blind spot pass 必须配套起点上下文；本 skill 是所有模式的前置元原则）

---

## 审计信息

- **验证通过**: V1 ✓ / V2 ✓ / V3 ✓
- **测试通过率**: 待测 (详见 test-prompts.json)
- **蒸馏时间**: 2026-07-16

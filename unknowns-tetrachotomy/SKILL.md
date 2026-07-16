---
name: unknowns-tetrachotomy
description: |
  启动新工作、任务返工、或团队对需求理解不一时，用四分类（Known Knowns/Known Unknowns/Unknown Knowns/Unknown Unknowns）盘点未知，再为每类选对应发现模式（UU->blind spot pass / UK->prototype / KU->interview）。不适用于纯信息查询、极简单或预算极紧任务、领域完全外行无法判断输出质量时。Trigger 词："不知道该问什么 / I don't know what questions to ask"（UU）、"看到才知道 / I'll know it when I see it"（UK）、"知道没搞清楚但问题已成形 / I know I haven't figured out X yet"（KU）、"该用哪个方法找 unknowns / which approach should I use"（先分类再选模式）。
source_book: 《A field guide to Claude Fable: finding your unknowns》 Thariq Shihipar
source_chapter: Knowing your unknowns
tags: [mental-model, unknowns, classification, four-quadrant]
related_skills:
  - slug: starting-point-context
    relation: depends-on
  - slug: instruction-calibration
    relation: contrasts-with
  - slug: blind-spot-pass
    relation: composes-with
  - slug: prototype-unknown-knowns
    relation: composes-with
  - slug: reverse-interview
    relation: composes-with
---

# 未知四分类

## R - 原文 (Reading)

> "When I come to Claude with a problem I tend to break it down in 4 ways: Known Knowns: This is essentially what is in my prompt. What do I tell the agent that I want? Known Unknowns: What haven't I figured out yet, but I'm aware that I haven't? Unknown Knowns: What's so obvious I'd never write it down, but would recognize it if I saw it? Unknown Unknowns: What haven't I considered at all? What knowledge am I not aware of?"
>
> - Thariq Shihipar, Knowing your unknowns

---

## I - 方法论骨架 (Interpretation)

作者把任何问题的未知按"可表述性 x 意识性"二维划分为四象限：

- **Known Knowns（已知已知）**：已写进 prompt 的部分--你明确知道并已向 agent 表达的内容。判据是"已表达进 prompt"，不是"你知道"；知道但没写进去的不算此类。
- **Known Unknowns（已知未知）**：你意识到自己没搞清楚，且问题已成形（能表述成具体问题），只是答案未定--"questions you know to ask"。
- **Unknown Knowns（未知已知）**：太明显不会写下、但看到实物就能认出的隐性偏好--"看到才知道"，需实物触发，无法靠冥想发现。
- **Unknown Unknowns（未知未知）**：完全没考虑过的事--连问什么都不知道；作者特别包含"不知道好的标准是什么"这个子类，不只扫描风险坑，还扫描"好的可能性"盲区。

分类的价值不在分类本身，而在每类绑定不同发现策略：UU -> blind spot pass，UK -> prototype，KU -> reverse interview。先分类，再选对应模式，避免用错工具。它是导航框架--作者用它组织全文九模式。

**meta reflection**：unknowns 不仅修正路径，还可能否定问题本身--盘点时若大量 UU 指向"这个问题不该这么问"（如"怎么打赢这场官司"但 UU 集中在"案子本身是否该接/是否过了时效/诉求是否成立"），应回退重新定义问题，而非继续在原问题框架内分类。

---

## A1 - 书中的应用 (Past Application)

### 案例 1: Boris/Jarred 观察--顶尖者也假设 unknowns 存在

- **问题**: 作者观察 Boris、Jarred 等 expert agentic coder，他们 prompt 时对想要的东西了如指掌，与 codebase 和模型行为深度同步（known 相对多）。那他们还需要处理 unknowns 吗？
- **方法论的使用**: 用四分类视角看--顶尖者的 Known Knowns 多（prompt 精确）、Known Unknowns 少（问题清晰），但关键在于他们"仍假设 unknowns 存在"--即承认 UU 和 UK 必然潜伏，所以仍会主动用发现模式。四分类帮作者说明：unknowns 的多少是相对的，但处理 unknowns 的意识是绝对的。
- **结论**: 减少 unknowns 是 agentic coding 的核心技能，但即便 unknowns 最少的顶尖者也不跳过发现步骤。
- **结果**: 这条观察成为作者核心论断"减少 + 规划 unknowns = agentic coding 核心技能，且即便 expert 也假设 unknowns 存在"的经验佐证。

### 案例 2: 四分类作为导航框架组织全文九模式

- **问题**: 作者有九个发现模式，如何知道每个场景该用哪个？
- **方法论的使用**: 四分类是导航框架--作者用它把九模式绑定到四类 unknown 上：UU -> blind spot pass（字面词触发找未知未知），UK -> prototype（用低成本实物让隐性偏好显化），KU -> reverse interview（Claude 反向访谈逼你澄清）。先判断当前 unknown 属于哪类，再选对应模式。
- **结论**: 四分类不是终点而是入口--分类的目的是选对发现策略。
- **结果**: 全文九模式按此结构组织，四分类成为理解所有后续模式的基础框架。

---

## A2 - 触发场景 (Future Trigger) ★

### 用户会在什么情境下需要这个 skill?

1. 启动一项新工作（新 codebase 区域或不熟悉领域），需要判断"我有哪些类型的不知道"以选对发现模式时
2. 任务做到一半卡住或返工，想诊断"是哪类 unknown 没处理"--是漏了 UU 风险？还是 UK 偏好没显化？还是 KU 问题没澄清？
3. 团队成员对同一需求理解不一，需要盘点差异在哪--哪些 KK（已写进文档对齐）、哪些 KU（都知道没定但各自以为不同）、哪些 UK（各自隐性标准未暴露）、哪些 UU（都没考虑）
4. 面对一个需求，不确定该用 blind spot pass / prototype / interview 哪个模式时--先用四分类定位
5. 长 session 后任务结果不对，想回到"是哪类 unknown 没定义够"做归因时
6. **法律工作者接手新案子盘点未知**：哪些事实已查明且双方无争议（KK）、哪些知道该查但还没取证（KU，如"对方转账目的到底是还款还是借款"）、哪些看到类似案件裁判要点才意识到本案关键（UK，如"法官可能关注合同履行细节而非合同效力"）、哪些完全没想到的诉讼风险或抗辩点（UU，如"诉讼时效已过"或"对方可能提反诉"）
7. **团队对诉讼策略理解不一**：合伙人、承办律师、客户对"胜诉关键"各有隐性假设，需盘点哪些已对齐成书面策略（KK）、哪些都知道没定但各自以为不同（KU，如"举证责任分配各人有不同判断"）、哪些各自的隐性标准未暴露（UK，如"什么程度算'证据充分'"）、哪些都没考虑（UU，如"二审可能的改判风险"）

### 语言信号 (用户的话里出现这些就应激活)

- "我不知道该问什么 / I don't know what questions to ask" -> 可能是 UU
- "看到才知道想要什么 / I'll know it when I see it" -> 可能是 UK
- "我知道这个问题但还没答案 / I know I haven't figured out X yet" -> 可能是 KU
- "这个需求大家都理解但各做各的 / we're not aligned on what we mean" -> 四分类盘点
- "该用哪个方法找 unknowns / which approach should I use" -> 先分类再选模式

### 与相邻 skill 的区分

- 与 `blind-spot-pass` 的区别: 四分类是导航框架（先判断 unknown 属于哪类），blind-spot-pass 是针对 UU 的具体执行模式。四分类告诉你"该用 blind spot pass 了"，blind spot pass 告诉你"怎么找 UU"。四分类在前，blind-spot-pass 在后。分水岭：问题未成形（连问什么都不知道）-> UU -> blind spot pass。
- 与 `prototype-unknown-knowns` 的区别: 四分类定位到 UK 后，prototype-unknown-knowns 是执行模式。四分类回答"这是哪类 unknown"，prototype 回答"怎么用低成本实物让 UK 显化"。四分类在前，prototype 在后。分水岭：看到才知道 -> UK -> prototype。
- 与 `reverse-interview` 的区别: 四分类定位到 KU 后，reverse-interview 是执行模式。四分类区分"问题已成形"（KU -> interview）vs"问题未成形"（UU -> blind spot pass）--这是 interview 和 blind spot pass 的关键分水岭。
- 与 `starting-point-context` 的区别: starting-point-context 是所有模式的前置条件（给 Claude 起点上下文当 thought partner），四分类是在有了起点上下文后判断"接下来用哪个发现模式"。起点上下文在前，四分类在中，执行模式在后。
- 与 `instruction-calibration` 的区别: instruction-calibration 处理"指令太具体或太模糊"的校准，四分类处理"unknowns 属于哪类"的分类。两者互补：校准指令后仍可能有 unknowns，用四分类盘点剩余的 unknowns。

---

## E - 可执行步骤 (Execution)

当 skill 被激活后, agent 应按以下步骤执行:

1. **盘点四类 unknowns**
   - 针对当前问题逐类自问：
     - KK：已写进 prompt、明确告诉 agent 的是什么？
     - KU：哪些我意识到没搞清楚、且问题已成形（能表述成具体问题）？
     - UK：哪些"太明显不会写下但看到能认出"的隐性偏好或标准？
     - UU：哪些我完全没考虑过（连问什么都不知道，或不知道"好"能是什么样）？
   - 完成标准：四类各至少有一项，或明确标注"此类当前为空"
   - 法律应用举例：接手民间借贷案子时，KK="借条金额、出借方式、已还款项"，KU="对方抗辩'已现金还款'但无凭证，需举证反驳"，UK="看到类似案例法官关注'款项实际交付'而非借条形式，才意识到本案交付凭证不足"，UU="没想到诉讼时效从'催款之日'起算而本案已超期"--四类盘点后，KU 优先走 reverse-interview（逼自己澄清举证策略），UU 优先走 blind-spot-pass（系统性扫描时效、管辖、反诉等盲区）

2. **判断各类 unknown 的优先级**
   - 对每个 unknown 判断：它若不被处理，会在实现中造成多大代价？（UU 和 UK 在实现后期最贵，KU 次之）
   - 完成标准：能指出最该先处理的 1-2 类 unknown
   - 判停条件：若所有 unknown 都是 KU（问题已成形），跳到步骤 3 选 reverse-interview；若主要是 UU，跳到选 blind-spot-pass；若主要是 UK，跳到选 prototype

3. **为每类 unknown 选对应的发现模式**
   - UU -> `blind-spot-pass`（字面词触发，让 Claude 帮你找未知未知）
   - UK -> `prototype-unknown-knowns`（低成本实物让隐性偏好显化）
   - KU -> `reverse-interview`（Claude 反向访谈逼你澄清）
   - 完成标准：每类需要处理的 unknown 都绑定了一个具体模式，或明确标注"此类暂不处理"

---

## B - 边界 (Boundary) ★

### 不要在以下情况使用此 skill

- **纯信息查询**（你只是问 Claude 一个事实、语法或用法）--没有"agent 需要猜测的决策点"，四分类无的放矢。
- **任务极简单或预算极紧**--全套四分类盘点加下游模式的叠加成本可能超过"直接做错再改"的成本。四分类是导航工具，对低风险场景是额外开销。
- **领域完全外行且无法判断输出质量**--四分类需要你能把 unknowns 语言化并分类；新手可能连"UU 存在"都不知道，分类本身就需要一定元认知能力，这是四分类的隐性门槛。

### 作者在书中警告的失败模式

- **两头失败（ce03）**：不处理 unknowns 会双盲--既不知道前方有障碍（该谨慎时盲冲），也不知道前方通畅但你本该让 Claude 转向（该 pivot 时没给信号）。四分类的价值正是避免"把方向盘交给 Claude 猜测"的双盲；跳过分类等于放弃诊断哪一类 unknown 在制造风险。
- **unknown unknowns 必然潜伏（ce09）**：再怎么规划也有 UU 潜伏，edge case 会迫使改道。四分类不是一次性盘点--实现中发现的 UU 应触发重新分类。若把四分类当"规划一次就完"，会重蹈"plan-then-execute"的陷阱，同一类 edge case 在不同任务里反复出现却从未被沉淀。

### 作者的盲点 / 时代局限

- **四分类非作者原创**：借自 Rumsfeld 分类法（Known Knowns 等四象限）。作者贡献在于把它绑定到 agentic coding 的具体发现策略上，但框架本身的哲学渊源未交代，读者可能误以为是作者原创。
- **假设用户有能力语言化 unknowns**：四分类要求用户能识别并表述"哪类 unknown 存在"，但对新手或领域外用户，连"unknown unknowns 存在"都不知道。分类本身预设了一定元认知能力，这是隐性的使用门槛。
- **静态快照 vs 动态 unknowns**：四分类是某一时刻的快照，但 unknowns 是动态的--实现中会暴露新的 UU，UK 会随 prototype 转化为 KU。作者虽提到三阶段迭代，但四分类本身没有内建"何时重新分类"的更新机制。

### 容易混淆的邻近方法论

- **与 Rumsfeld 原版四分类的区别**：Rumsfeld 用于情报和风险管理（强调 UU 的威胁性），作者用于 agentic coding（强调每类绑定不同发现策略，且包含"不知道好的标准"这个子类）。不要按风险管理直觉只用四分类扫描风险坑，还要扫描"好的可能性"盲区。
- **与"把不知道的事列出来"的区别**：常识是单向度列清单；四分类是二维划分（可表述性 x 意识性），且每类绑定不同策略。列清单无法告诉你"该用哪个模式发现它"，四分类可以。

---

## 相关 skills (阶段 3 填充)

- depends-on: `starting-point-context`（四分类需要先给 Claude 起点上下文才能有效盘点）
- contrasts-with: `instruction-calibration`（校准指令 vs 盘点 unknowns，互补关系）
- composes-with: `blind-spot-pass` / `prototype-unknown-knowns` / `reverse-interview`（四分类是这三个执行模式的导航入口）

---

## 审计信息

- **验证通过**: V1 跨域 ✓ / V2 预测力 ✓ / V3 独特性 ✓
- **测试通过率**: 待测 (详见 test-prompts.json)
- **蒸馏时间**: 2026-07-16

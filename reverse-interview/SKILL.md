---
name: reverse-interview
description: |
  当 brainstorm 之后仍有 unknowns 残留、你隐约觉得需求有漏洞但说不清在哪时调用。让 Claude 反过来访谈你--一次只问一个问题，优先问"答案会改变架构"的高杠杆问题，通过回答被迫澄清自己的 known unknowns。触发词："interview me / 反向访谈 / 一次一个问题 / 访谈我"。不适用于：你连问什么都不知道的 unknown unknowns（用 blind-spot-pass）、看到才知道的 unknown knowns（用 prototype）、实现后确认理解（用 quiz-merge-gate）。需先给 Claude 问题上下文引导提问方向，否则问题会失焦。
source_book: 《A field guide to Claude Fable: finding your unknowns》 Thariq Shihipar
source_chapter: Pre-implementation / Interviews
tags: [decision-framework, interview, unknowns, architecture, socratic]
related_skills:
  - slug: starting-point-context
    relation: depends-on
  - slug: brainstorm-scope
    relation: depends-on
  - slug: blind-spot-pass
    relation: contrasts-with
  - slug: quiz-merge-gate
    relation: contrasts-with
  - slug: brainstorm-scope
    relation: composes-with
  - slug: implementation-plan-volatile-first
    relation: composes-with
---

# Interview 反向访谈

## R - 原文 (Reading)

> "Once I've done sufficient brainstorming, I likely still have unknowns. In this case, I ask Claude to interview me about any unknowns or ambiguities. When asking Claude to interview you, try and give it context about your problem to guide its questions. 'Interview me one question at a time about anything ambiguous, prioritize questions where my answer would change the architecture.'"
>
> - Thariq Shihipar, Pre-implementation / Interviews

---

## I - 方法论骨架 (Interpretation)

brainstorm 之后你仍残留 known unknowns（你意识到没搞清楚、且问题已成形）时，启用 interview 模式--把提问方向反转：不是你问 Claude，而是 Claude 问你。这是 interview 术语的核心（g11：方向反转），与常识中"面试"的方向相反。

三个操作约束决定了它能否暴露高价值 unknowns：(1) 一次只问一个问题，避免批量抛出让你无法深入任何一个；(2) 优先问"你的答案会改变架构"的高杠杆问题，不纠缠细枝末节；(3) 你需先给 Claude 关于问题的上下文以引导它的提问方向。

机制：你回答 Claude 提问的过程，就是被迫澄清自己 unknowns 的过程--Claude 的提问会触及你自己都没意识到的假设和空白。它针对的是 known unknowns（你知道该问但答案未定），不是 unknown unknowns（你连问什么都不知道，那是 blind-spot-pass 的领地）。

---

## A1 - 书中的应用 (Past Application)

### 案例 1: 作者建议的 example prompt 用法（无亲自案例）

- **问题**: brainstorm 之后仍有 unknowns 残留，作者需要一个结构化方式把残余 unknowns 逼出来
- **方法论的使用**: 作者给出明确的 example prompt--"Interview me one question at a time about anything ambiguous, prioritize questions where my answer would change the architecture."，并建议给 Claude 问题上下文引导提问方向
- **结论**: 作者将 interview 列为九模式之一，定位在 brainstorm 之后、implementation plan 之前的 pre-implementation 阶段，专门处理 known unknowns
- **结果**: 文中无作者亲自使用 interview 模式的完整案例（verified.md V07 标注"证据中等，缺 Fable 案例直接应用"）。作者仅提供了 example prompt 和操作规则，未展示实际对话过程和效果

### 案例 2: c02 部分相关--让 Claude 解释 Whisper 以消除 known unknown

- **问题**: 作者不确定转录是否足够精确以切除 ums 和长停顿（known unknown：问题已成形，答案未定）
- **方法论的使用**: 作者请 Claude 解释 Whisper 的工作原理并评估 ffmpeg 精确切除的可行性--这与 interview 的精神部分相关：都是 Claude 充当思维伙伴帮助你澄清 unknowns。但 c02 的方向是"你问 Claude 解释"而非"Claude 问你"，更接近 blind-spot-pass / 解释式提问，不是严格的 interview（方向未反转）
- **结论**: Claude 作为思维伙伴帮助你评估技术路径可行性
- **结果**: 文中未写明结论，但作者据此继续推进，暗示可行性评估通过

> **说明**: interview 是九模式中唯一没有作者亲自案例直接佐证的。A1 以作者建议的 example prompt 用法为主要素材，c02 作为部分相关的旁证（同为 Claude 充当思维伙伴暴露 unknown，但方向未反转）。

---

## A2 - 触发场景 (Future Trigger) ★

### 用户会在什么情境下需要这个 skill?

1. **brainstorm 后仍有残余 unknowns**：你已经做过探索/brainstorm，scope 大致清晰，但仍有若干模糊点说不清，需要一个结构化方式把它们逐个逼出来
2. **需求有漏洞但说不清在哪**：你隐约觉得需求或设计有漏洞，但自己理不出头绪，希望 Claude 通过提问帮你定位
3. **架构决策点未定**：你有多个架构选项尚未拍板，需要 Claude 通过追问暴露每个选项背后的假设和 trade-off
4. **pre-implementation 最后盘点**：在进入 implementation plan 之前，做一次结构化的 unknowns 盘点，确保没有遗漏高杠杆的 known unknowns
5. **策划诉讼方案觉得有漏洞但说不清**（法律）：你草拟了诉讼/答辩策略，隐约觉得哪里不对但理不出头绪，让 Claude 反向访谈逼出诉讼时效、举证责任分配、管辖权异议等未定假设--这些都是"答案会改变整体策略"的高杠杆点
6. **起草商业合同/法律意见书前核心条款仍模糊**（法律/商业）：违约金计算基准、争议解决条款（诉讼 vs 仲裁）、责任上限等关键条款尚未拍板，需要 Claude 逐个追问暴露你未覆盖的风险点

### 语言信号 (用户的话里出现这些就应激活)

- "interview me / 反向访谈 / 访谈我"
- "一次一个问题 / one question at a time"
- "问我问题帮我理清 / ask me questions to clarify"
- "brainstorm 完了但还有不清楚的 / still have unknowns after brainstorming"
- "帮我把漏洞问出来 / 帮我想清楚还有哪些没定"

### 与相邻 skill 的区分

- 与 `blind-spot-pass` 的区别：interview 针对的是 **known unknowns**（你意识到没搞清楚、问题已成形），Claude 通过提问**逼你自己发现**并澄清；blind-spot-pass 针对的是 **unknown unknowns**（你连问什么都不知道），Claude **直接告诉你**你不知道的事。对象不同（KU vs UU），机制不同（逼你发现 vs 直接告知），触发词也不同（"interview me" vs "blind spot pass"）。
- 与 `quiz-merge-gate` 的区别：interview 在 **pre 阶段**使用，目的是**暴露 unknowns**（你回答问题来发现自己没想清楚的地方）；quiz 在 **post 阶段**使用，目的是**验证理解**（Claude 考你确认你真的懂了这次改动）。虽然都是"Claude 问你"，但时机和目的完全不同。
- 与 `brainstorm-scope` 的区别：brainstorm 是**发散式探索**用以定义 scope（Claude 列方案你选）；interview 是**聚焦式追问**用以澄清残余 unknowns（Claude 逐个问你回答）。brainstorm 在前、interview 在后，是流程上的先后关系。
- 与 `starting-point-context` 的区别：starting-point-context 是 interview 的**前置条件**--你必须先给 Claude 起点上下文（你是谁、你知道什么），interview 的提问才能聚焦；没有起点上下文，Claude 的问题会失焦或太基础。

---

## E - 可执行步骤 (Execution)

当 skill 被激活后，agent 应按以下步骤执行：

1. **收集问题上下文**
   - 向用户索取：你要解决的问题是什么、已经 brainstorm/探索过什么、你的经验水平和 codebase 熟悉度
   - 完成标准：用户提供了问题概述 + 已有探索的摘要 + 起点上下文（至少知道用户是新手还是专家）
   - 判停条件：若用户说"没什么上下文，直接问吧"，则跳到步骤 2 但提示"Claude 的问题可能不够聚焦，随时补充上下文"

2. **启动反向访谈，一次一个问题**
   - 告诉用户："我会一次问一个问题，优先问答案会改变架构的问题。"然后提出第一个问题
   - 每轮：提出一个问题 -> 等待用户回答 -> 基于回答追问或进入下一个问题
   - 完成标准：每轮只问一个问题（不批量抛出列表），且问题聚焦于"答案会改变架构/设计决策"的高杠杆点
   - 判停条件：若用户连续三个问题都答"不确定/没想过"，说明可能触碰到 unknown unknowns，建议切换到 blind-spot-pass

3. **总结暴露的 unknowns 并确认澄清状态**
   - 访谈结束后，汇总这次访谈暴露了哪些 unknowns、哪些已澄清、哪些仍开放
   - 完成标准：产出一份 unknowns 清单，每条标注"已澄清"或"仍开放"，并建议下一步（进入 implementation plan / 需 prototype / 需 blind-spot-pass）

### 跨领域应用举例（法律）

- **场景**：你策划一起民间借贷诉讼的请求权基础，brainstorm 后仍觉得策略有漏洞
- **Claude 提问（一次一个）**："如果对方主张时效抗辩，你打算怎么回应？请求权时效起算点你定在哪？"
- **你的回答暴露 unknown**：你被迫回答时发现其实没想清时效起算点（借期届满日 vs 催告主张之日），而这会直接决定是否已过诉讼时效--一个"答案会改变整个诉讼策略"的高杠杆 known unknown 被逼出来
- **后续**：该点澄清后，建议进入 implementation-plan（写起诉状）或需 prototype（先做时效计算备忘录验证起算点）

---

## B - 边界 (Boundary) ★

### 不要在以下情况使用此 skill

- **你连问什么都不知道时（unknown unknowns）**：interview 的前提是你有已成形的问题（known unknowns），只是答案未定。如果你连该问什么都不知道，interview 会让 Claude 问出一堆无关痛痒的问题--这时该用 blind-spot-pass 让 Claude 直接告诉你未知未知。
- **看到才知道的隐性偏好（unknown knowns）**：interview 是语言化提问，但 unknown knowns（如视觉品味、交互手感）无法靠回答问题显化，需要用 prototype 让你"看到才知道"。用 interview 处理 unknown knowns 会陷入"说得出但说不清"的死循环。
- **实现后确认理解**：post 阶段让 Claude 考你以确认你懂了改动，那是 quiz-merge-gate 的领地，不是 interview。
- **简单任务**：对 1 小时内的小任务走全套 interview 是过度流程（ce16），直接做可能更经济。

### 作者在书中警告的失败模式

- **ce02（指令太模糊导致 Claude 乱假设）**：如果你不给 Claude 问题上下文就要求"interview me"，Claude 会按行业最佳实践猜测你关心什么，问出一堆不贴合你实际问题的标准问题--这与"太模糊指令导致不合适假设"是同一机制。interview 必须配套问题上下文。
- **ce11（把 Claude 当纯执行器而非 thought partner）**：interview 的有效性依赖 thought partner 关系姿态--Claude 需要知道你是谁、你在思考过程的哪一步，才能问出触及你盲区的问题。如果只说"interview me"而不交代起点上下文，Claude 退化为按模板提问的执行器，问题不会触及你真正的 unknowns。

### 作者的盲点 / 时代局限

- **V1 证据中等，文中无亲自案例**：interview 是九模式中唯一没有作者亲自使用案例直接佐证的（verified.md V07 标注"证据中等，缺 Fable 案例直接应用"）。作者只给了 example prompt 和操作规则，未展示实际对话过程。模式的实际有效性未经作者亲自验证。
- **博客形式限制**：5 分钟阅读的博客无法展开 interview 的适用边界、失败案例和成本权衡--比如问多少个问题合适、什么信号说明该停止、与 brainstorm 的边界在哪。
- **假设用户能回答**：interview 假设用户对 Claude 的问题能给出有意义的回答来澄清 unknowns。但对新手或领域外用户，可能被问住后只能说"不知道"，interview 退化为无效循环。作者未讨论这种退化情况。
- **token 成本未提及**：每个 interview 轮次都消耗 token 和时间，作者称这些模式为"cheap way"但对预算受限用户未必成立（BOOK_OVERVIEW 批判 + ce16）。

### 容易混淆的邻近方法论

- **blind-spot-pass**：最易混淆。两者都是 Claude 主动、都在 pre 阶段、都暴露 unknowns。区分关键：interview 是 Claude **提问逼你发现** known unknowns（你有问题但答案未定）；blind-spot-pass 是 Claude **直接告知** unknown unknowns（你连问题都没有）。触发词也不同："interview me" vs "blind spot pass"。
- **quiz-merge-gate**：都是"Claude 问你"，但 interview 在 pre 阶段暴露 unknowns，quiz 在 post 阶段验证理解。时机和目的不同。
- **brainstorm-scope**：brainstorm 是发散探索（Claude 列方案你选），interview 是聚焦追问（Claude 问你答）。brainstorm 在前、interview 在后。

---

## 相关 skills (阶段 3 填充)

- depends-on: `starting-point-context`（interview 的前置条件：必须先给 Claude 起点上下文）
- contrasts-with: `blind-spot-pass`（KU 用 interview 提问逼发现，UU 用 blind-spot-pass 直接告知）
- composes-with: `brainstorm-scope`（brainstorm 在前定 scope，interview 在后澄清残余 unknowns）-> `implementation-plan-volatile-first`（interview 澄清后进入实现计划）

---

## 审计信息

- **验证通过**: V1 ✓（证据中等）/ V2 ✓ / V3 ✓
- **测试通过率**: 待测 (详见 test-prompts.json)
- **蒸馏时间**: 2026-07-16

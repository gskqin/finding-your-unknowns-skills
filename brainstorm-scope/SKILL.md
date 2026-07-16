---
name: brainstorm-scope
description: |
  用户开始一个 coding session 或新需求，需要确定做什么、不做什么时使用。尤其当需求可大可小、方向不止一个、或担心自己思路太窄/太宽时。触发词："先头脑风暴/brainstorm"、"这个该做多大/how big should this be"、"scope 太大太小/scope too wide/narrow"、"不知道该做哪些/what should be in scope"、"有没有别的方向/what other approaches are there"。不适用于：已有明确 spec 的纯执行任务、预算极紧的简单小任务、纯信息查询。核心动作：让 Claude 列出从最便宜到最有野心的干预点，你选哪些 resonate，双向校准防过窄漏高价值、防过宽被见树不见林带偏。
source_book: 《A field guide to Claude Fable: finding your unknowns》 Thariq Shihipar
source_chapter: Pre-implementation / Brainstorms and prototypes
tags: [reasoning-method, brainstorm, scope, diverge-converge]
related_skills:
  - slug: starting-point-context
    relation: depends-on
  - slug: implementation-plan-volatile-first
    relation: contrasts-with
  - slug: reverse-interview
    relation: composes-with
---

# Brainstorm 定 Scope

## R - 原文 (Reading)

> "I also start almost every coding session with an exploration or brainstorming phase. This helps me start with intent to define the project's scope. Claude often finds high-value approaches I would have missed, and sometimes misses the forest through the trees. Brainstorming prevents me from setting too narrow or too wide a scope."
>
> - Thariq Shihipar, Pre-implementation / Brainstorms and prototypes

---

## I - 方法论骨架 (Interpretation)

brainstorm and prototype（g10）不是通用发散讨论，而是用"意图（intent）"来定义项目 scope 的特定手法。作者几乎每个 coding session 都以 brainstorm 起步——这是默认动作，不是可选优化。核心价值在于**双向校准**：Claude 能找到你没想到的高价值方向（防止 scope 过窄），但也会"见树不见林"（防止 scope 过宽被带偏）。做法是让 Claude 摸 codebase 并列出从最便宜到最有野心的干预点，你选出哪些 resonate，以此校准 scope。这是"先发散再收敛"的推理——用 agent 的发散能力对抗你自己的认知窄化，同时用你的判断力对抗 agent 的局部最优。

---

## A1 - 书中的应用 (Past Application)

### 案例 1: 作者几乎每次 coding session 都先 brainstorm

- **问题**: 作者在每个 coding session 开始时需要确定项目 scope——做什么、不做什么。跳过这一步会导致 scope 过窄（漏掉高价值相邻可能）或过宽（摊子铺太大）。
- **方法论的使用**: 作者以 intent 起步做 brainstorm，让 Claude 摸 codebase 并列出多个可干预点（从最便宜到最有野心），然后自己选出哪些 resonate。关键是他同时警惕 Claude 的双向偏差——既利用 Claude 发现高价值方向的能力，也防备 Claude 见树不见林把自己带偏。
- **结论**: brainstorm 能双向校准 scope——防过窄（Claude 找到你漏掉的高价值方向）和防过宽（你判断 Claude 的方向是否击中核心问题）。作者用"几乎每次都做"强调这不是可选步骤。
- **结果**: 作者把它作为习惯做法持续使用，帮助 scope 校正。这不是一次性事件，而是常态化的 session 开场动作。

---

## A2 - 触发场景 (Future Trigger) ★

### 用户会在什么情境下需要这个 skill?

1. **需求可大可小**：一个需求既可做成小工具也可做成平台，需要定 scope（如"加个导出功能"——是导出当前页还是做全套报表系统？）
2. **新 coding session 开场**：开始一个新 session，需要确定这次做什么不做什么，避免直接锁定一个方向
3. **多个方向不确定哪个值得做**：想到几个方向但不确定哪个最高价值，需要发散探索后再收敛
4. **担心自己思路太窄或太宽**：自觉可能漏掉高价值相邻可能，或摊子铺太大
5. **当事人维权，干预档位可轻可重**：维权手段从发律师函、行政投诉、谈判和解到诉讼+财产保全+反诉，力度与代价差异巨大，当事人拿不准该做到哪一档，需要先把从轻到重的干预点列出来再选
6. **商业新业务方向，试水规模不定**：一个新业务方向既可小范围内测验证，也可全面铺开做多端多市场，scope 拿捏不准时先发散列档再收敛

### 语言信号（用户的话里出现这些就应激活）

- "先头脑风暴一下" / "let's brainstorm first"
- "这个该做多大" / "how big should this be"
- "scope 太大了" / "scope too wide"
- "不知道该做哪些" / "what should be in scope"
- "有没有别的方向" / "what other approaches are there"
- "这个需求可大可小" / "this could be small or big"

### 与相邻 skill 的区分

- 与 `prototype-unknown-knowns` 的区别：brainstorm 是**定 scope/范围**——在多个方向中选出哪些 resonate，决定做什么不做什么；prototype 是**暴露 unknown knowns 隐性偏好**——做出实物让你"看到才知道"自己喜欢什么。brainstorm 在 scope 层面发散收敛，prototype 在偏好层面用实物触发反应。
- 与 `implementation-plan-volatile-first` 的区别：brainstorm 在**更早的发散阶段**——还不确定做什么，需要探索方向定 scope；plan 在**收敛后**——已确定做什么，聚焦怎么做、哪些部分最易变动需要 review。brainstorm 是"选哪些做"，plan 是"选定的怎么做"。
- 与 `blind-spot-pass` 的区别：blind-spot-pass 是找你**不知道自己不知道的**（unknown unknowns），用字面词请 Claude 帮你发现盲区；brainstorm 是在**已知方向上发散探索**定 scope，你知道大概要做什么但不确定范围。
- 与 `reverse-interview` 的区别：interview 是 brainstorm **之后**仍有 unknowns 时让 Claude 反向访谈你，通过提问逼你澄清；brainstorm 是让 Claude 列方向你来选，方向是"Claude 发散、你收敛"。

---

## E - 可执行步骤 (Execution)

当 skill 被激活后，agent 应按以下步骤执行：

1. **给 Claude 你的 intent 和 codebase 上下文，让它列出干预点**
   - 告诉 Claude 你想做什么（intent），让它摸 codebase 并列出从最便宜到最有野心的可干预点
   - 完成标准：得到一个按代价/野心排序的干预点列表（至少 3-5 个方向）

2. **你选出哪些 resonate，哪些排除**
   - 逐个审视列表，标记哪些方向在 scope 内、哪些排除，并说出理由
   - 完成标准：scope 内/外分明，且你能说出每个选择的理由
   - 判停条件：若所有方向都不 resonate，说明 intent 不够清晰——回到步骤 1 重新给 intent，或先用 `starting-point-context` 补充你的起点上下文

3. **双向校准 scope**
   - 检查是否**过窄**：Claude 列出的高价值方向你是否因惯性排除了？是否有相邻可能被漏掉？
   - 检查是否**过宽**：选入的方向是否都击中核心问题，还是有些是 Claude 见树不见林带偏的？
   - 完成标准：scope 既有 Claude 的高价值发现，又没有被带偏，每个方向都指向你的核心 intent

### 法律应用举例：当事人维权定档位

当事人来询"对方拖欠货款，我该怎么办"，律师不直接给单一方案，而是让 Claude 依据案情列出从最便宜到最有野心的干预档位：

1. **发律师函催告**（成本最低，施压为主，不产生诉讼时效中断的确定效果）
2. **律师函 + 同时申请支付令**（程序轻量，但需对方无异议）
3. **诉讼（一审）+ 财产保全冻结对方账户**（代价中等，既施压又保障执行）
4. **诉讼 + 保全 + 同时提反诉（如对方有违约在先）+ 追加担保人/股东为被告**（最有野心，最大化追偿面但复杂度与时间成本最高）

当事人逐档审视，选出哪些 resonate（如"先发函探虚实，若对方无回应再走 3 档"），律师据此校准 scope--既防过窄（漏掉保全导致胜诉也执行不到），也防过宽（争议金额不大却铺满全套反诉+追加被告，费用倒挂）。

---

## B - 边界 (Boundary) ★

### 不要在以下情况使用此 skill

- **已有明确 spec 的纯执行任务**：spec 已定、方向已锁，直接执行即可，brainstorm 是多余开销
- **预算/时间极紧的简单小任务**：每个 brainstorm 消耗 token 和时间，对 1 小时的小任务，"cheap"未必成立
- **纯信息查询**：不涉及 scope 定义，无需发散收敛

### 作者在书中警告的失败模式

- **ce05 - Claude 见树不见林**：即使 brainstorm 阶段，Claude 也可能陷入局部细节而漏掉全局方向。brainstorm 产出的方向都很"巧"但都没击中你心里的核心问题——不能默认 brainstorm 产出就是全面的，需要你做双向校准。
- **ce12 - 不做 brainstorm 导致 scope 过窄或过宽**：跳过 brainstorm 直接开干，scope 过窄会漏掉高价值相邻可能，过宽会摊子铺太大。作者用"几乎每次都做"强调这不是可选步骤。

### 作者的盲点 / 时代局限

- **brainstorm 本身偏常识**："先头脑风暴再动手"是默认常识，作者的差异化在"双向校准"和"almost every session 的高频默认动作"。但"5min 阅读"的博客篇幅限制使这些独特点的论证不充分——双向校准具体怎么操作、何时该信任 Claude 的方向 vs 何时该警惕，缺少展开。
- **"cheap"的相对性**：作者称 brainstorm 为廉价保险，但默认用户与 Claude 的高频迭代是低成本的。对预算受限用户，每个 brainstorm 的 token/时间成本可能超过"直接做错再改"的成本。
- **案例集中于个人/小团队创意性工作**：对企业级多人协作、严格合规场景的 scope 定义未涉及，brainstorm 在这些场景的适用性未经验证。

### 容易混淆的邻近方法论

- **与 prototype-unknown-knowns 混淆**：brainstorm 定范围（选哪些做），prototype 暴露偏好（看到才知道喜欢什么）。前者在 scope 层面，后者在偏好层面。
- **与 implementation-plan-volatile-first 混淆**：brainstorm 在发散阶段定 scope（做什么），plan 在收敛后定实现（怎么做、哪些易变）。

---

## 相关 skills (阶段 3 填充)

- depends-on: `starting-point-context`（brainstorm 前需给 Claude 起点上下文，否则发散方向失焦）
- contrasts-with: `implementation-plan-volatile-first`（brainstorm 是发散探索定 scope，plan 是收敛后聚焦易变部分，一前一后）
- composes-with: `reverse-interview`（brainstorm 定 scope 后，interview 澄清残余 unknowns）

---

## 审计信息

- **验证通过**: V1 ✓ / V2 ✓ / V3 ✓
- **测试通过率**: 待测 (详见 test-prompts.json)
- **蒸馏时间**: 2026-07-16

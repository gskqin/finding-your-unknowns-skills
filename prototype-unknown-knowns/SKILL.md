---
name: prototype-unknown-knowns
description: |
  当你涉及"看到才知道"的隐性偏好（unknown knowns）时调用——如 UI 视觉感觉、交互手感、布局品味、"好的样子"。用多个不同方向的廉价 prototype（fake data、单文件、可抛弃）让你"反应"而非"描述"，在实现前把隐性偏好显化，避免实现后 spec 小改动引发代码大改且 agent 回退困难。Trigger 词："看到才知道 / I'll know it when I see it"、"说不清想要什么感觉 / can't describe the feel"、"做个原型看看 / make a prototype to see"、"看到实物才能判断 / need to see it to judge"。不适用于：能明确描述的需求直接写 spec；未知未知（UU）用 blind-spot-pass；scope 未定用 brainstorm-scope；已知未知有具体问题用 reverse-interview。
source_book: 《A field guide to Claude Fable: finding your unknowns》 Thariq Shihipar
source_chapter: Pre-implementation / Brainstorms and prototypes
tags: [reasoning-method, prototype, unknown-knowns, low-cost-probe]
related_skills:
  - slug: starting-point-context
    relation: depends-on
  - slug: unknowns-tetrachotomy
    relation: depends-on
  - slug: blind-spot-pass
    relation: contrasts-with
  - slug: reverse-interview
    relation: contrasts-with
  - slug: reference-over-description
    relation: contrasts-with
  - slug: blind-spot-pass
    relation: composes-with
---

# Prototype 针对未知已知

## R - 原文 (Reading)

> "When I'm working in an area with a lot of unknown knowns, involving criteria I only know to define when I see it, I like to ask Claude to brainstorm and prototype with me. It's extremely valuable to identify and verbalize unknown knowns early during prototyping, because finding them out during implementation can be (relatively) expensive. Small changes in a feature or spec can cause drastically different implementations in code, and it can be more difficult for your agent to revert previous changes."
>
> - Thariq Shihipar, Pre-implementation / Brainstorms and prototypes

---

## I - 方法论骨架 (Interpretation)

Unknown Knowns（g06）是四分类中最反直觉的一类——"太明显以至于不会写下来、但看到实物就能认出的隐性偏好"，典型如视觉品味、UI 期望、"好的样子"。它的关键机制是"看到才知道"（I'll know it when I see it），需要实物触发，无法靠冥想或提问发现。

这条方法论的核心是一条成本曲线：prototype 阶段是廉价发现窗口，过了窗口成本陡升。原因是 spec 的小改动（"加个按钮""换个布局"）在代码层会放大成完全不同的实现——数据流、状态管理、路由可能全要重做；而 agent 回退已有改动困难，它倾向在已有结构上叠加而非推倒重来。

做法不是做单一原型看效果，而是要多个 wildly different 方向的 prototype（如 4 种截然不同的设计），用 fake data、单文件、可抛弃的方式，逼你对每个方案产生"反应"——喜欢什么、不喜欢什么、为什么。你"反应"的过程就是隐性偏好显化的过程，把"看到才知道"变成能写入 spec 的明确标准。

---

## A1 - 书中的应用 (Past Application)

### 案例 1: 用 Remotion 原型验证"文字同步 UI"可行性

- **问题**: 作者想要 Fable 发布视频中"UI 与所说文字同步"的效果，但不确定技术上是否可行——这是 unknown knowns：他知道自己想要什么效果（看到就知道），但无法预判能否实现。
- **方法论的使用**: 他没有把"文字同步 UI"直接写进最终实现的 spec，而是让 Claude 用 Remotion + 转录文本先做一个 prototype 视频来验证可行性。用低成本原型在实现前探测"我想要的能不能做出来"。
- **结论**: prototype 验证了可行性——低成本试探确认了技术路径可行，不必在实现阶段才承担"做不出来要全部重来"的风险。
- **结果**: 作者据此进入下一阶段（color grading 调色），表明原型验证通过，unknown knowns 在廉价窗口期内被显化并消除。

---

## A2 - 触发场景 (Future Trigger) ★

### 用户会在什么情境下需要这个 skill?

1. **做 UI/页面但说不清想要什么视觉感觉**——你知道想要"某种感觉"但无法用语言精确描述布局、间距、配色的标准，需要看到实物才能判断对不对。
2. **设计交互流程时"看到才知道对不对"**——交互手感、动画节奏、过渡效果这类偏好无法提前写进 spec，只有看到运行中的原型才能反应。
3. **不确定某个技术方案能否实现想要的效果**——如"文字同步 UI""实时滤镜"等效果，想要但不确定可行性，需要低成本原型验证而非直接全量实现。
4. **多个设计方案间犹豫不决**——理性列举优缺点理不出头绪，因为真正的判断标准是隐性偏好，需要看到实物对比才能选出"对的那个"。
5. **反复让 Claude 调整同一处但始终不满意**——你说不出"哪里不对"只能反复要求"再改改"，说明真正的标准是 unknown knowns，需要用多方向原型逼出偏好而非在同一方案上微调。
6. **写法律文书时说不清想要什么说理风格**——你知道代理词/答辩状"读起来要对味"但无法描述是激昂陈词还是理性克制、铺陈还是简练，需要看到几个不同风格的成稿才能选出想要的调性。
7. **设计诉讼策略时对叙事呈现"看到才知道"**——案件事实和法条都在，但"怎么组织叙事让法官更容易接受"的偏好说不清，需要对比不同切入角度的草稿才能判断哪种打法更对路。

### 语言信号 (用户的话里出现这些就应激活)

- "看到才知道 / I'll know it when I see it"
- "说不清想要什么感觉 / can't describe the feel"
- "做个原型看看 / make a prototype to see"
- "看到实物才能判断 / need to see it to judge"
- "我也不知道想要什么但看到就知道了 / I don't know what I want but I'll know it when I see it"
- "再改改……不对，再改改 / keep tweaking... no, tweak again"（反复微调同一处却说不出标准）

### 与相邻 skill 的区分

- **与 `brainstorm-scope` 的区别**: brainstorm-scope 的目标是"用 intent 界定项目 scope，防止过窄或过宽"——处理的是"做多大/做哪些"的边界问题，通过让 Claude 搜 codebase 列出从最便宜到最有野心的干预点来校准。prototype-unknown-knowns 的目标是"用实物让隐性偏好显化"——处理的是"想要什么感觉/标准但说不清"的偏好问题，通过多个不同方向的实物让你"反应"。区分信号：在纠结"做多大范围"→ brainstorm-scope；在纠结"想要什么感觉但说不清"→ prototype-unknown-knowns。时序上通常先 brainstorm-scope 定边界，再在边界内 prototype-unknown-knowns 显化偏好。

- **与 `blind-spot-pass` 的区别**: blind-spot-pass 针对 Unknown Unknowns（UU）——你完全没考虑过、连问什么都不知道，让 Claude 帮你发现"该问什么"。prototype-unknown-knowns 针对 Unknown Knowns（UK）——你意识到自己有偏好/标准，只是说不出来，需要看到实物才能识别。关键判据：你是否意识到自己有偏好。意识到有偏好但说不清 = UK → prototype；完全没意识到这个维度的存在 = UU → blind-spot-pass。混淆风险：对 UU 场景做 prototype 会失败——你连"好"的标准都没有，看再多原型也选不出来（参见 c04 color grading 案例，作者出变体让 Claude 挑却选不出，因为那是 UU 而非 UK）。

- **与 `reverse-interview` 的区别**: reverse-interview 针对 Known Unknowns（KU）——你有具体问题只是答案未定，让 Claude 反向访谈你以澄清。prototype-unknown-knowns 针对 UK——你有偏好但无法表述成问题，需要实物触发。区分信号：能表述成问题 → KU → interview；只能表述成"某种感觉" → UK → prototype。

---

## E - 可执行步骤 (Execution)

当 skill 被激活后, agent 应按以下步骤执行:

1. **确认这是 UK 场景而非 UU 或 KU**
   - 检查：你是否有"某种感觉/标准"但说不出来？如果你意识到自己有偏好但无法描述 → UK → 继续步骤 2。如果你连有没有标准都不知道、面对领域完全陌生 → UU → 跳到 `blind-spot-pass`。如果你有具体问题只是答案未定 → KU → 跳到 `reverse-interview`。
   - 完成标准：你能说出"我想要某种感觉/效果但需要看到实物才能识别和判断"。

2. **要求多个不同方向的廉价 prototype**
   - 让 Claude 做 3-4 个 wildly different 方向的原型，用 fake data，单文件，可抛弃。关键约束是"不同方向"而非"同一方向的微调变体"——只有方向差异足够大，才能逼出你真实的偏好反应。明确告诉 Claude："给我几个截然不同方向的方案，用假数据，不用考虑代码质量，我要看效果。"
   - 完成标准：拿到 3-4 个可对比的、方向各异的实物方案。
   - 判停条件：若看完全部原型仍说不出任何偏好（连"好"与"不好"的标准都没有），说明这不是 UK 而是 UU——你缺的不是"看到实物"而是"判断坐标系"。此时跳到 `blind-spot-pass`，先让 Claude 教你该领域的判断标准。

3. **对每个 prototype 反应并语言化偏好**
   - 逐个看原型，强迫自己说出"喜欢什么/不喜欢什么/为什么"。把反应记录下来，提炼成可写入 spec 的明确标准（如"间距太紧→至少 24px""动画太快→duration 改 300ms""这个方向不对→换方案 B 的布局"）。语言化的偏好就是 prototype 的产出物——它把"看到才知道"变成"现在能写进 spec 了"。
   - 完成标准：能说出具体的、可执行的偏好标准，可写入 spec 进入实现阶段，不再需要"再改改"的模糊迭代。

### 举例：写代理词时的 UK 显化

你说"帮我写份代理词"，但说不清想要什么风格--这是典型的 UK（有偏好但说不清）。按上述步骤：

1. 确认是 UK：你知道"好的代理词读起来要对味"，但说不出是激昂还是理性、铺陈还是简练。
2. 要求多方向原型：让 Claude 出三个截然不同方向的版本--A 激昂陈词（强情感、排比、呼告）、B 理性克制（严密逻辑链、法条引证为主、情感收敛）、C 简练直击（短句、要点式、只讲核心争点）。用 fake 案情，单文件，可抛弃。
3. 反应并语言化：看完三版你反应--"A 太煽情像营销稿""B 的逻辑链舒服但开篇太慢""C 的简练对路但结尾缺一锤"。提炼出可写入 spec 的标准："基调理性克制 + 开篇 3 句内点明争点 + 结尾要有力度收束"。隐性偏好显化，进入正式起草。

---

## B - 边界 (Boundary) ★

### 不要在以下情况使用此 skill

- **能明确描述的需求**——如果你能用语言写出清晰的 spec（"登录页，用户名密码，居中卡片布局，蓝色主按钮"），直接写 spec 进入实现，不需要 prototype 探测偏好。prototype 是"描述失败时的替代方案"，不是所有任务的前置步骤。
- **完全陌生的领域（UU 而非 UK）**——如果你连"好"的标准都没有（不知道 color grading 是什么、不知道某事能做多好），做 prototype 也选不出来。此时应先用 `blind-spot-pass` 让 Claude 教你建立判断坐标系，再回到 prototype。c04 案例中作者对 color grading 出变体让 Claude 挑却选不出，正是误把 UU 当 UK 的弯路。
- **scope 未定时**——如果还在纠结"做多大/做哪些"，应先用 `brainstorm-scope` 定边界。在未定 scope 的区域做 prototype 会浪费精力探测边界外的偏好。
- **预算极紧且任务简单**——对 1 小时能完成、偏好风险低的任务，直接做的成本可能低于走 prototype 流程的成本。"廉价"是相对的（ce16）。

### 作者在书中警告的失败模式

- **ce06 — 在实现阶段才发现 unknown knowns 较昂贵**: 把"看到才知道"的隐性偏好留到实现阶段才暴露，会触发大幅重写。spec 的小改动（"加个按钮"）在代码层放大成完全不同的实现——数据流、状态管理、路由可能全要重做。agent 回退成本高是因为它倾向在已有结构上叠加而非推倒重来。警告信号：实现到一半才说"其实我希望它是 X 那样的"；一个小调整引发远超预期的代码改动；agent 反复 patch 同一处但始终不满意。

- **ce15 — prototype 保真度不够时仍会漏 unknown knowns**: prototype 是为廉价暴露 unknown knowns，但保真度不够时，那些"看到真东西才暴露"的隐性偏好仍会漏。低 fidelity 的 mock 触发不了真实使用感受——HTML 静态 mock 看不出现实数据量下的卡顿，fake data 看不出真实数据分布的边界情况。unknown knowns 推迟到真实现场才暴露，prototyping 的"廉价"优势被抵消。警告信号：prototype 看着挺好但接真实数据后大量返工；mock 用的都是"开心路径"数据没覆盖边界；把 prototype 当决定性验证而非"还需真实验证"的中间态。

### 作者的盲点 / 时代局限

- **prototype 保真度与成本的权衡曲线未展开**（来自 BOOK_OVERVIEW 批判）：作者假设"unknown knowns 能在 prototyping 阶段廉价识别"，但"看到才知道"的隐性偏好往往要看到真实产出才暴露。保真度与成本正相关——高保真 prototype 本身就不廉价了，低保真 prototype 又可能漏掉关键偏好。作者没有给出"保真度调到多少才够"的判断标准，这是方法论的实际操作盲区。
- **"cheap"是相对的**（来自 BOOK_OVERVIEW 批判）：作者称 prototype 是"cheap way"，但每个 prototype 都消耗 token、时间和注意力。对预算受限用户，prototype 的叠加成本可能超过"直接做错再改"的成本。保险对低风险场景是浪费。
- **案例集中于创意性工作**：作者的 prototype 经验集中在视频剪辑、UI 设计等视觉/交互领域——这些领域"看到才知道"的特征最明显。对后端架构、数据管道、合规逻辑等非视觉领域，unknown knowns 的形态和 prototype 的有效性可能不同，作者未涉及。

### 容易混淆的邻近方法论

- **与 `blind-spot-pass` 混淆**：把 UU 误判为 UK。区分判据：你是否意识到自己有偏好。UK 是"有偏好但说不清"——做 prototype 让你"看到"从而说出来；UU 是"连有没有标准都不知道"——做 prototype 也选不出，需要先让 Claude 教你建立判断坐标系。误判代价：对 UU 做 prototype 会浪费一轮原型却什么偏好都没逼出来（c04 color grading 弯路）。
- **与 `brainstorm-scope` 混淆**：两者都涉及"探索"且都在 Pre-implementation 阶段，容易混用。brainstorm-scope 处理"做多大"的边界问题（scope 过窄/过宽），prototype-unknown-knowns 处理"想要什么感觉"的偏好问题。混淆代价：对 scope 问题做 prototype 会在边界外浪费探测精力；对偏好问题做 brainstorm 会停留在语言讨论层面，永远显化不了"看到才知道"的隐性标准。

---

## 相关 skills (阶段 3 填充)

- depends-on: `starting-point-context`、`unknowns-tetrachotomy`（四分类定位到 UK 后才用 prototype）
- contrasts-with: `blind-spot-pass`（UK 看到才知道 vs UU 完全没考虑过）、`reverse-interview`（UK 需实物显化 vs KU 问题已成形用提问）、`reference-over-description`（出多个新原型让你反应 vs 指现成物让 Claude 学）
- composes-with: `blind-spot-pass`（blind spot pass 发现 unknown 后，prototype 验证 UK）

---

## 审计信息

- **验证通过**: V06 ✓ (V1 跨域 ✓ / V2 预测力 ✓ / V3 独特性 ✓)
- **测试通过率**: 待测 (详见 test-prompts.json)
- **蒸馏时间**: 2026-07-16

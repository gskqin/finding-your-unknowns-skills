---
name: blind-spot-pass
description: |
  启动新工作（尤其陌生 codebase 或不熟悉领域）时，若连"该问什么"都不知道，用字面词"blind spot pass"和"unknown unknowns"请 Claude 帮你找出并解释你的未知未知（Unknown Unknowns），同时给 Claude 你是谁、你知道什么的起点上下文。扫描不只找风险坑，还找"好的可能性"盲区（你不知道某事能做多好、好的标准是什么）。不适用于：你已能明确表述问题（那是 Known Unknowns，用 reverse-interview）；任务简单或你已深度熟悉（直接做更经济）；你无法判断 Claude 输出质量（会退化为用一份清单替换另一份盲区）。Trigger：blind spot pass / unknown unknowns / 我不知道该问什么 / I don't know what questions to ask / 我不知道好的标准 / I don't know what good looks like。
source_book: 《A field guide to Claude Fable: finding your unknowns》 Thariq Shihipar
source_chapter: Pre-implementation / Blind Spot Pass
tags: [decision-framework, blind-spot, unknown-unknowns, kickoff]
related_skills:
  - slug: starting-point-context
    relation: depends-on
  - slug: unknowns-tetrachotomy
    relation: depends-on
  - slug: reverse-interview
    relation: contrasts-with
  - slug: prototype-unknown-knowns
    relation: contrasts-with
  - slug: brainstorm-scope
    relation: contrasts-with
  - slug: prototype-unknown-knowns
    relation: composes-with
---

# Blind Spot Pass（盲点扫描）

## R - 原文 (Reading)

> "When starting work, one of the most useful things you can do is understand your blind spots. You're likely to have a lot of unknown unknowns. You may not know what questions to ask, what good looks like, what historical work has been done, or what potholes to avoid. I like to use the literal words 'blind spot pass' and 'unknown unknowns.' Giving it context on who you are and what you know is usually important for Claude to understand the best way to start collaborating with you."
>
> - Thariq Shihipar, Pre-implementation / Blind Spot Pass

---

## I - 方法论骨架 (Interpretation)

当你连"该问什么问题"都不知道时——即面对 Unknown Unknowns（g07：你完全没考虑过的事，包含"不知道好的标准是什么"这个子类，不只是没考虑过的风险，还包括好的可能性盲区）——不要试图自己提问，而是让 agent 帮你发现该问什么。

这就是 blind spot pass（g08）：作者命名的专用 prompt 模式，用字面词"blind spot pass"和"unknown unknowns"触发（作者强调他"喜欢用字面词"，这是经过验证的触发短语，像咒语一样可靠），同时必须配套"你是谁、你知道什么"的起点上下文，否则 Claude 无法判断该从哪开始协作。

扫描范围是双向的：既找风险坑（历史上的坑、常见失败、该避开的雷），也找"好的可能性"盲区（你不知道某事能做多好、好的标准是什么）。后者是作者特别强调而常识容易漏的——blind spot pass 不只是风险盘点，还是可能性探测。

适用时机：进入新 codebase 区域、做不熟悉的工作、unknown unknowns 多的时候。核心判断是"我连问什么都不知道"，而非"我知道我没搞清楚 X"（后者是 Known Unknowns，该用 reverse-interview）。

---

## A1 - 书中的应用 (Past Application)

### 案例 1: color grading——从"出变体失败"切换为"让 Claude 教自己"

- **问题**: Fable 发布视频偏暗沉，作者知道这属于 color grading 问题但不真正懂 color grading。这是典型的 Unknown Unknowns——连"好的标准"是什么都不知道（g07 的"不知道好的标准"子类），不只是"没考虑过的风险"。
- **方法论的使用**: 作者第一次尝试是让 Claude 出几个变体让他挑——这是对待 Unknown Knowns（看到才知道）的常规打法。但他立刻意识到：自己不知道"good"长什么样，挑不出来。于是切换策略，改为让 Claude 教他 color grading，主动暴露自己的 unknowns。这是从"产出导向"切换到"学习导向"的典型纠偏，也是 blind spot pass 的核心动作——当你连判断标准都没有时，先让 agent 帮你发现该问什么。
- **结论**: 通过让 Claude 教自己 color grading，作者发现了在该领域的 unknowns（好的标准是什么、可调的维度有哪些、判断依据是什么），建立了判断坐标。
- **结果**: 完成调色，视频最终发布。

### 案例 2: 从已知起步向 unknown 扩展的完整循环

- **问题**: 作者作为非视频专家，要把 Fable 发布视频的整个剪辑流程交给 Claude Code 完成，面对大量 Unknown Unknowns。
- **方法论的使用**: 作者没有一上来就下达完整指令，而是走"从已知起步 → 教学发现 unknown → prototype 验证 → 教自己标准"的循环：先列出自己确实知道的事（Claude 能用代码剪辑视频、能转录）作为锚点；请 Claude 解释 Whisper 工作原理以评估转录精度（教学发现 unknown）；用 Remotion 做原型验证"文字同步 UI"可行性（prototype 验证）；遇到 color grading 时发现"不知道 good 长什么样"，转向让 Claude 教自己判断标准（教自己标准）。每一步发现的 unknown 决定下一步用哪个模式。
- **结论**: blind spot pass 不是一次性动作，而是循环的起点——从已知起步让 Claude 帮你向 unknown 系统扩展，每发现一个 unknown 就选对应的发现模式（prototype/interview/reference）继续推进。
- **结果**: 完成并发布了 Fable 的 launch video，文章本身即为其产物佐证。

---

## A2 - 触发场景 (Future Trigger) ★

### 用户会在什么情境下需要这个 skill?

1. 接手一个陌生技术栈的旧项目，你不知道这个项目的历史决策、约定、坑、好的标准是什么，第一步不知从何入手
2. 进入完全不熟悉的新领域做开发（如视频剪辑、音频处理、设计迭代），连领域基础词汇都说不清，不知道该问什么问题
3. 需求模糊但你连"哪里模糊"都说不出来——不是"我知道我没搞清楚 X"，而是"我根本不知道自己不知道什么"
4. 对某个领域连"好的标准"都说不出，让 Claude 出了几个变体也挑不出来（如不知道 color grading 的 good 长什么样）
5. 长任务结果出错，怀疑是 unknowns 没定义够但不知道具体漏了什么，需要回头做一次盲点扫描
6. 第一次办某类案件（如知识产权案、跨境仲裁、反垄断），接手陌生领域案卷，连该问什么都不知道--不知道举证规则、程序节点、管辖规则有哪些差异，更不知道该领域"好的标准"是什么
7. 商业上首次接手一个陌生行业的尽调或合规审查（如医疗器械流通合规、跨境电商税务），不知道该扫哪些法规、哪些监管口径、哪些行业惯例是坑

### 语言信号 (用户的话里出现这些就应激活)

- "做个 blind spot pass" / "do a blind spot pass"
- "帮我找 unknown unknowns" / "help me find my unknown unknowns"
- "我对 X 一无所知" / "I know nothing about X"
- "我不知道该问什么" / "I don't know what questions to ask"
- "我不知道好的标准是什么" / "I don't know what good looks like"
- "这领域我完全外行" / "I'm completely new to this"

### 与相邻 skill 的区分

- 与 `reverse-interview` 的区别: blind spot pass 是 Claude **直接告诉你** unknowns 有哪些（你连问什么都不知道时用），interview 是 Claude **提问逼你自己发现** unknowns（你已有具体问题但答案未定时用）。前者是"Claude 说你听"，后者是"Claude 问你答"。判断信号：你能说出"我想搞清楚 X"用 interview，你说不出"我想搞清楚什么"用 blind spot pass。
- 与 `prototype-unknown-knowns` 的区别: blind spot pass 针对 **Unknown Unknowns**（你完全没考虑过的事，连问什么都不知道），prototype 针对 **Unknown Knowns**（看到才知道的隐性偏好，你能认出但说不出来）。前者是"发现你不知道什么"，后者是"让隐性偏好显化"。判断信号：你面对的是"没考虑过的盲区"用 blind spot pass，你面对的是"说不清但看到就认得"用 prototype。
- 与 `brainstorm-scope` 的区别: blind spot pass 是**扫描盲区发现 unknowns**（聚焦"我不知道什么"），brainstorm 是**发散探索多个方向以定义 scope**（聚焦"我可以做什么"）。前者是探测认知边界，后者是校准工作范围。

---

## E - 可执行步骤 (Execution)

当 skill 被激活后, agent 应按以下步骤执行:

1. **交代起点上下文**
   - 告诉 Claude 你是谁、你对问题/codebase 的经验、你在思考过程的哪个位置（是刚起步探索，还是已有方案在收尾）
   - 完成标准: Claude 已知道你的身份、经验水平、思考位置，能据此判断该用哪种方式协作（是教你、问你、还是直接做）

2. **用字面词触发，请 Claude 做 blind spot pass**
   - 用字面词"blind spot pass"和"unknown unknowns"，请 Claude 帮你找出并解释该领域的未知未知
   - 明确要求 Claude 同时扫描两类盲区：风险坑（历史上的坑、常见失败、该避开的雷）和"好的可能性"盲区（你不知道某事能做多好、好的标准是什么）
   - 完成标准: Claude 输出了一份 unknowns 清单，每项有解释，且包含风险坑和好的可能性两类
   - 判停条件: 若你连领域基础词汇都说不清（如不知道 color grading 是什么），跳到步骤 3 让 Claude 先教你该领域基础，再回来扫盲点

3. **逐项处理清单，对需要进一步深入的 unknown 选对应模式**
   - 对清单逐项判断：这是风险坑还是好的可能性？需要 prototype 验证还是 interview 澄清？还是让 Claude 教你该领域的判断标准？
   - 若发现"不知道 good 长什么样"类 unknown，切换为让 Claude 教你该领域的判断标准（如 color grading 案例）
   - 完成标准: 每一项 unknown 都已归入对应处理模式（prototype / interview / reference / 直接知道），或已通过学习消解
   - 判停条件: 若 Claude 的清单你完全无法判断合理性（领域零基础），不要当作 ground truth，找领域专家核实或换更高保真的验证方式

### 法律应用举例

- **情境**: 第一次办知识产权侵权案，接手案卷后连该问什么都不知道。
- **触发**: 对 Claude 说"我对知产诉讼是外行，做个 blind spot pass，帮我找 unknown unknowns。我是原告代理律师，民事侵权诉讼经验为主，知产程序法零经验，刚接案在起步探索阶段。"
- **典型 unknowns Claude 可能扫出**: 举证责任倒置（如方法专利侵权由被告举证未侵权）、管辖（知识产权法院/专门管辖 vs 一般管辖）、诉前禁令（行为保全的门槛与担保）、赔偿计算（实际损失/侵权获利/许可费倍数/法定赔偿的适用顺位）、证据保全与固定时点、技术鉴定与专家辅助人。
- **风险坑**: 知产案件证据易灭失，诉前禁令与证据保全的窗口期一旦错过不可逆；方法专利侵权的举证责任倒置是常被漏掉但可能决定案件走向的关键。
- **好的可能性盲区**: 不知道赔偿计算可以多种方式主张、不知道诉前禁令可以在诉讼前快速止损、不知道"先用权抗辩"等被告常见抗辩需提前准备反驳。

---

## B - 边界 (Boundary) ★

### 不要在以下情况使用此 skill

- **任务足够简单或你已深度熟悉该领域**: unknowns 少，直接做更经济，全套 blind spot pass 消耗的 token 和时间是浪费。作者称这些 pattern 为"cheap way"是相对的，对低风险场景保险是浪费。
- **你已能明确表述出问题**: 那是 Known Unknowns（问题已成形，只是答案未定），用 `reverse-interview` 让 Claude 反向访谈你，而非 blind spot pass。
- **你想要的是"看到才知道"的偏好判断**: 那是 Unknown Knowns，用 `prototype-unknown-knowns` 做多个不同方向的 prototype 让你反应，而非 blind spot pass。

### 作者在书中警告的失败模式

- **ce13 对无法判断输出质量的新手失效**: blind spot pass 假设用户能判断 Claude 找出的 unknowns 是否合理全面。对领域完全外行的新手，Claude 可能给出一份看似全面却有遗漏/误导的清单，用户却无法识别，反而产生"unknowns 已被全面发现"的虚假安全感。warning sign: 拿到结果只能说"看起来挺全"而非具体评价；不会追问"你还可能漏了什么"；把 Claude 的清单当作 ground truth 而非待验证假设。
- **ce14 Claude 用看似合理却错误的信息填补制造"已全面发现"假象**: Claude 能快速搜 codebase 和互联网、博学自信地输出，但自身有盲区，可能用看似合理却错误的信息填补，让用户误以为 unknowns 已被全面发现而停止追问。流畅自信 ≠ 正确，速度快 ≠ 全面。warning sign: 清单里没有一条"我不确定"或"需要你核实"的标注；你无法区分哪些是 Claude 检索到的、哪些是它推测的。
- **外部验证提醒**: blind spot pass 列出的 unknowns 是 Claude 基于通用知识给出的，**不等于事实**。关键 unknown（如法律时效、举证期限、医学证据等级、监管口径、行业合规标准）必须用权威来源（法条/司法解释/权威数据库/官方指南/专业意见）外部验证，不要把 Claude 的清单当 ground truth。Claude 扫出的价值是"提醒你这些维度该查"，而非"替你查准"--尤其法律时效、举证期限这类错过即失权或败诉的硬约束，必须落到现行有效条文核验，不能凭 Claude 一句"通常为 X 年"就采信。

### 作者的盲点 / 时代局限

- **假设用户有能力把 unknowns 语言化**: 作者假设用户能"tell Claude where you are in your thought process"，但对新手或领域外用户，连"unknown unknowns 存在"都不知道，blind spot pass 可能因用户无法判断 Claude 输出质量而失效。
- **字面词触发可能随模型迭代过时**: 文章写于 2026-07，Fable 刚发布。所有经验基于单一模型初期的协作行为，字面词"blind spot pass"的触发可靠性可能随模型迭代变化；但元方法论"发现 unknowns"相对稳定。
- **案例集中于个人/小团队创意性工作**: 视频剪辑、UI 设计、设计探索。对企业级多人协作、严格合规、大型遗留 codebase 场景的 unknowns 形态未涉及。
- **"cheap way"对预算受限用户未必成立**: 每个 blind spot pass 消耗 token 和时间，对预算受限用户，前置探测的累积成本可能超过"直接做错再改"。

### 容易混淆的邻近方法论

- 与 `reverse-interview`: blind spot pass 是 Claude 直接告诉你 unknowns（你说不出问题在哪时用），interview 是 Claude 提问逼你自己发现（你已有具体问题但答案未定时用）。方向相反：前者 Claude 说你听，后者 Claude 问你答。
- 与 `prototype-unknown-knowns`: blind spot pass 针对 Unknown Unknowns（完全没考虑过的事），prototype 针对 Unknown Knowns（看到才知道的隐性偏好）。前者探测认知边界，后者显化隐性标准。
- 与 `brainstorm-scope`: blind spot pass 聚焦"我不知道什么"（扫描盲区），brainstorm 聚焦"我可以做什么"（发散定义 scope）。前者是发现缺口，后者是校准范围。

---

## 相关 skills (阶段 3 填充)

- depends-on: `starting-point-context`（blind spot pass 必须配套"你是谁、你知道什么"的起点上下文，否则 Claude 不知从何协作）、`unknowns-tetrachotomy`（四分类定位到 UU 后才用 blind spot pass）
- contrasts-with: `reverse-interview`（UU 用 blind spot pass 让 Claude 直接告知，KU 用 interview 让 Claude 提问逼你发现）、`prototype-unknown-knowns`（UU 完全没考虑过 vs UK 看到才知道）、`brainstorm-scope`（扫描盲区"我不知道什么" vs 发散定义 scope"我可以做什么"）
- composes-with: `prototype-unknown-knowns`（Fable 案例：blind spot pass 发现 color grading 不懂->教自己->prototype 验证，循环推进）

---

## 审计信息

- **验证通过**: V04 ✓ (V1 跨域 ✓ / V2 预测力 ✓ / V3 独特性 ✓)
- **测试通过率: 待测** (详见 test-prompts.json)
- **蒸馏时间**: 2026-07-16

# 找出你不知道的 - 整书理解 (阶段 0 产出)

> 本文档是 cangjie-skill 流水线的阶段 0 产出, 后续所有 extractor 和 skill 都以此为全局上下文。

## 基本信息

- **标题**: A field guide to Claude Fable: finding your unknowns(找出你不知道的)
- **作者**: Thariq Shihipar(member of technical staff, Anthropic)
- **出版/发布时间**: 2026-07-06
- **内容类型**: 长文 / 博客(约 5 分钟阅读)
- **版本来源**: `C:\Users\qindream\cangjie-library\raw\找出你不知道的.txt`(转写自 https://claude.com/blog/a-field-guide-to-claude-fable-finding-your-unknowns)
- **配图识别**: 11 张配图中 3 张经 mineru 识别成功(img_2 map/territory 概念图、img_6 unknowns 四象限图、img_7 无文字),8 张为装饰图识别失败,不影响方法论
- **处理时间**: 2026-07-16

---

## 1. 结构 (Structural)

### 类型

实操方法论 / agentic coding 协作指南(博客长文形式,非学术)

### 一句话主旨

与强 AI agent(尤其 Claude Fable)协作时,工作质量的瓶颈已经转移到"你识别和澄清 unknowns(未知)的能力"上,作者提供了一套在实现前/中/后系统发现 unknowns 的模式集。

### 骨架 (主要论点及其关系)

1. **地图与疆域隐喻**:prompts/skills/context 是地图(工作的表征),codebase/真实世界/实际约束是疆域,两者之差就是 unknowns--agent 遇到 unknown 就得基于"对你想要什么的最佳猜测"做决策
2. **瓶颈转移**:Fable 是第一个让作者感到"工作质量被自己澄清 unknowns 的能力卡住"的模型;工作越多,unknown 越多
3. **Unknowns 四分类**:Known Knowns / Known Unknowns / Unknown Knowns / Unknown Unknowns(核心框架,借自 Rumsfeld 分类法)
4. **核心论断**:减少和规划 unknowns 就是 agentic coding 的核心技能,且可通过与 Claude 协作来提升(最好的 agentic coder 的 unknowns 相对少)
5. **指令的平衡艺术**:太具体则该 pivot 时不 pivot,太模糊则 Claude 按行业最佳实践做不合适的假设;不处理 unknowns 会两头失败
6. **三阶段九模式**:Pre-implementation(Blind spot pass / Brainstorms & prototypes / Interviews / References / Implementation plan)、During(Implementation notes)、Post(Pitches & explainers / Quizzes)--每模式配 example prompt,占文章主体
7. **案例验证**:Fable 发布视频端到端用 Claude Code 剪辑(转录/Remotion UI/color grading),从"用已知起步、发现 unknown、再教自己"的完整循环

**论点之间的关系**: 递进 + 总分。1-2 定义问题,3-4 给核心框架与论断,5 是指导原则,6 是操作手册(主体),7 是案例收束。最后回到元结论:每个 explainer/brainstorm/interview/prototype/reference 都是"在变贵之前发现你不知道什么"的廉价方式。

### 作者要解决的核心问题

如何在与强 AI agent 协作时,系统性地发现并消除那些阻碍工作质量的"未知",从而让 agent 真正发挥能力?

---

## 2. 解释 (Interpretive)

### 关键术语 (作者本人的用法)

| 术语 | 作者的定义 | 和常识用法的差异 |
|---|---|---|
| unknowns | 地图(prompts/skills/context)与疆域(codebase/真实世界/实际约束)之间的差距 | 常识泛指"不知道的事";作者特指"地图-疆域之差导致的、agent 必须猜测的决策点" |
| map | 你给 Claude 的东西--prompts、skills、context(对要做的工作的表征) | 常识指地图;作者指"工作的表征/你喂给 agent 的全部" |
| territory | 工作需要实际发生的地方--codebase、真实世界、实际约束 | 常识指疆域;作者指"实际约束所在的真实世界" |
| Known Knowns | 本质上是你 prompt 里的内容;你告诉 agent 你想要什么 | 你明确知道并已表达的部分 |
| Known Unknowns | 你还没搞清楚、但意识到自己没搞清楚的事(questions you know to ask) | 你知道你不知道 |
| Unknown Knowns | 太明显以至于你从不会写下来、但看到就能认出的事("I'll know it when I see it") | 你不知道你知道(隐性偏好/常识) |
| Unknown Unknowns | 你完全没考虑过的事("The pothole you didn't know the road could have") | 你不知道你不知道 |
| blind spot pass | 用字面词"blind spot pass"和"unknown unknowns"请 Claude 帮你找出未知未知 | 作者命名的专用 prompt 模式 |
| thought partner | 给 Claude 关于你起点的上下文,让它像"思维伙伴"而非纯执行器协作 | 关系姿态,不是工具用法 |

### 核心命题 (用自己的话)

1. agent 遇到 unknown 时必须基于"对你想要什么的最佳猜测"做决策;工作越多,遇到的 unknown 越多。
2. Fable 是第一个让作者发现"工作质量瓶颈在于自己澄清 unknowns 的能力"的模型--瓶颈从模型能力转移到了用户澄清能力。
3. 仅仅"提前规划"不够:unknowns 会藏在实现深处,或指向"你其实应该换一种方式解决问题"。
4. 与 Fable 协作是一个"在实现前/中/后迭代发现 unknowns"的过程。
5. 最好的 agentic coder 的 unknowns 相对少(他们深度同步于 codebase 和模型行为),但他们也假设 unknowns 存在。
6. 减少 + 规划 unknowns 就是 agentic coding 的核心技能,且可习得(通过与 Claude 协作来练)。
7. 指令要在"太具体"和"太模糊"间平衡:太具体则该 pivot 时不 pivot,太模糊则 Claude 按行业最佳实践做不合适的假设。
8. 不处理 unknowns 会两头失败:既不知道路径有障碍,也不知道路径通畅但你希望 Claude 转向。
9. Claude 能帮你更快发现 unknowns(快速搜 codebase 和互联网、比你更博学、从失败中更快迭代)。
10. 最重要的一步:给 Claude 关于你起点的上下文--你在思考过程的哪个位置、对问题和 codebase 的经验--让它当 thought partner。
11. 每一个 explainer/brainstorm/interview/prototype/reference 都是"在变贵之前发现你不知道什么"的廉价保险。

### 论证链

问题定义(map-territory 隐喻) → 为什么现在才关键(Fable 是瓶颈转移点) → 框架(四分类) → 谁做得好(expert coder unknowns 少) → 核心论断(减少 unknowns = agentic coding 技能,可习得) → 指导原则(指令平衡 + 给起点上下文) → 操作手册(三阶段九模式,每模式带 example prompt) → 案例验证(Fable 视频剪辑) → 收束(发现 unknowns 是廉价保险)。

证据类型:作者个人经验 + 对 Boris/Jarred 等专家的观察 + Fable 发布视频真实案例。属于"经验性论证 + 案例佐证",非实证研究,无对照实验。

---

## 3. 批判 (Critical) ★

### 作者的时代局限

- 文章写于 2026-07,Fable 刚发布。所有经验基于单一模型初期的协作行为,模型会迭代,具体 prompt 模式(如字面词"blind spot pass")可能很快过时;但元方法论"发现 unknowns"相对稳定。
- "5min 阅读"的博客形式决定了每个 pattern 只能给 1-2 个 example prompt,无法展开适用边界、失败案例和成本权衡。

### 作者的立场盲点

- 作者是 Anthropic 员工,写的是"如何更好用我们家的产品"。存在立场偏向:放大"unknowns 是瓶颈",淡化模型本身能力不足、上下文窗口限制、工具调用可靠性等同样是瓶颈的因素--把责任更多推向用户侧。
- 假设用户有能力把 unknowns 语言化("tell Claude where you are in your thought process")。但对新手或领域外用户,连"unknown unknowns 存在"都不知道,"blind spot pass"也可能因用户无法判断 Claude 输出质量而失效。
- 案例集中于个人/小团队创意性工作(视频剪辑、UI 设计、设计探索)。对企业级多人协作、严格合规、大型遗留 codebase 场景的 unknowns 形态未涉及。
- 默认用户与 Claude 的高频迭代是低成本的。每个 brainstorm/interview/prototype 都消耗 token 和时间,对预算受限用户,"cheap way"未必成立。

### 未被证明的假设

- 假设"减少 unknowns"与"工作质量"强相关,但无量化证据(没有高/低 unknowns 产出质量的对照)。
- 假设 Claude 能可靠地"帮你发现 unknowns"(搜 codebase、互联网),但 Claude 自身有盲区,可能用看似合理却错误的信息填补,制造"unknowns 已被全面发现"的假象。
- 假设"unknown knowns"能在 prototyping 阶段廉价识别,但"看到才知道"的隐性偏好往往要看到真实产出才暴露,prototype 保真度不够时仍会漏。
- 假设 expert coder 的优势主要是"unknowns 少",但可能混淆了"unknowns 少"与"codebase 熟/领域熟"的因果--也许 unknowns 少是结果而非可独立训练的技能。

### 最强反对意见

> "这套方法论是'用更多 Claude 交互来弥补 Claude 的不可靠'的循环论证。若模型足够好,用户不该需要 blind spot pass、interview、quiz 这么多层'发现 unknowns'的脚手架;这些 pattern 的存在本身就说明模型还不能可靠理解意图。把'让用户做更多元工作'包装成'提升用户技能',是把产品局限转嫁给用户。真正强的 agent 应该主动探测 unknowns(主动提问、主动盲点扫描),而不是等用户念对咒语('blind spot pass')才触发。"

> **以上批判会直接成为下游 skill 的 Boundary (B) 字段来源**

---

## 4. 应用潜力 (Applicability)

### 可 skill 化的内容

- [ ] unknowns 四分类(Known Knowns / Known Unknowns / Unknown Knowns / Unknown Unknowns)--核心框架,理解所有后续模式的基础
- [ ] Blind Spot Pass(启动工作时找 unknown unknowns)
- [ ] Brainstorms & Prototypes(针对 unknown knowns 的低成本试错)
- [ ] Interviews(让 Claude 反向访谈你以暴露 unknowns)
- [ ] References(用源码/参考资料代替描述)
- [ ] Implementation Plan(聚焦最可能变动的部分)
- [ ] Implementation Notes(实现中记录偏离决策)
- [ ] Pitches & Explainers(交付时帮评审者从同一起点理解)
- [ ] Quizzes(交付后让 Claude 考你以确认理解)
- [ ] 指令平衡原则(太具体 vs 太模糊的两头失败)
- [ ] 给 Claude"起点上下文"(thought partner 协作姿态)
- [ ] Map-Territory 隐喻(unknowns 的根源模型)

### 不适合 skill 化的内容

- Fable 发布视频案例的细节(Whisper 转录/Remotion/color grading)--作为 example 保留,不独立成 skill
- "最好的 agentic coder unknowns 少"的观察--是论断不是方法
- Anthropic 产品宣传段(newsletter / Transform how your organization operates)

### 预估 skill 数量

**约 6-9 个**(四分类框架是 1 个核心;九模式中部分高度同质可合并;指令平衡与起点上下文可成独立元原则 skill)。最终由阶段 1.5 三重验证决定。

### 优先级排序 (按"最能赋能普通人"的角度)

1. unknowns 四分类--所有模式的概念基础
2. Blind Spot Pass--最高频、最易上手、最反直觉价值
3. Brainstorms & Prototypes--unknown knowns 最难自觉
4. Interviews--通用、低成本、暴露架构级 unknowns
5. Implementation Plan--聚焦易变部分
6. Implementation Notes--实现中纠偏
7. References--源码作参考
8. Pitches & Explainers + Quizzes--交付侧
9. 指令平衡 / 起点上下文--元原则

---

## ✅ 质量门检查

- [x] 主旨能用一句话说清
- [x] 骨架列出 3–7 个一级论点(7 个)
- [x] 关键术语词典 ≥5 条(9 条)
- [x] 批判阶段列出 ≥3 条作者局限(4 类,每类多条)
- [ ] 已向用户展示并得到确认

**用户确认时间**: 待确认

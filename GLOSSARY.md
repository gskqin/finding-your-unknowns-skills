# 术语词典 (GLOSSARY) - 找出你不知道的

> 本文是所有 skill 的共享术语词典。作者用某个词的方式往往和字典不一样，若不统一术语，下游 skill 会把"unknown knowns"当成字典里的"潜意识已知"来用，完全失真。
> 来源：《A field guide to Claude Fable: finding your unknowns》(Thariq Shihipar, 2026-07-06)，配图 img_6 四象限图经 mineru 识别补充。
> 审计原始产出见 [candidates/glossary.md](./candidates/glossary.md)。

---

## 核心概念

### unknowns
- **作者定义**: "The difference between the map and the territory is what I call unknowns. When Claude runs into an unknown, it needs to make a decision based on its best guess of what I want."
- **与常识差异**: 常识泛指"我不知道的事"（静态知识缺口）。作者特指"地图（你给 Claude 的 prompts/skills/context）与疆域（codebase/真实世界/实际约束）之间的差距"--每当 agent 遇到这个差距，就必须基于"对你想要什么的最佳猜测"做决策。不是静态缺口，而是动态的"决策触发点"；工作越多，unknown 越多。
- **为什么重要**: 下游所有 skill 都建立在"unknowns = 地图-疆域之差"这个定义上。若按常识理解为"我不知道的事"，会漏掉"agent 遇到 unknown 必须猜测"这个关键机制。

### map（地图）
- **作者定义**: "The map, a representation of the work to be done, is my prompts and skills and context, it's what I give Claude."
- **与常识差异**: 常识指地理地图。作者特指"对要做的工作的表征"--由 prompts、skills、context 三部分构成，即你喂给 agent 的全部输入。
- **为什么重要**: 下游 skill 若把 map 理解为"文档"，会漏掉作者强调的"map 包含 prompts + skills + context"完整构成。

### territory（疆域）
- **作者定义**: "The territory is where the work needs to happen, the codebase, the real world, its actual constraints."
- **与常识差异**: 常识指地理疆域。作者特指"工作实际发生的地方"--codebase、真实世界、实际约束。map 可以不准确，但 territory 永远是它本身。
- **为什么重要**: 很多 unknowns 来源于 map 与 territory 不一致。skill 若混淆两者，会误导用户以为"改 map 就等于改 territory"。

---

## 未知四分类（四象限）

> 图 img_6 提供了精炼措辞，下方"图中文字"来自 mineru 识别。

### Known Knowns（已知已知）
- **作者定义**: 正文"This is essentially what is in my prompt." | 图中文字"what's in your prompt / What you tell the agent you want."
- **与常识差异**: 常识指"我知道的事"。作者特指"已写进 prompt 的部分"--关键判据是"已表达进 prompt"，不是"你知道"。知道但没写进去的不算此类。
- **为什么重要**: skill 需识别哪些是 KK（已在 prompt 里），避免重复澄清。把"知道但没写进 prompt"误归此类，其实是 Unknown Knowns 或漏掉的 context。

### Known Unknowns（已知未知）
- **作者定义**: 正文"What haven't I figured out yet, but I'm aware that I haven't?" | 图中文字"questions you know to ask / What you haven't figured out yet - and know it."
- **与常识差异**: 常识指"你知道你不知道的事"。作者强调"questions you know to ask"--问题已成形（能表述成问题），只是答案未定。
- **为什么重要**: `reverse-interview` 针对此类，前提是用户有具体问题。若把"意识到无知但问题未成形"也归此类，会错误地用 interview 模式（应该用 blind spot pass）。

### Unknown Knowns（未知已知）
- **作者定义**: 正文"What's so obvious I'd never write it down, but would recognize it if I saw it?" | 图中文字"'I'll know it when I see it' / Too obvious to write down, but you'd recognize it."
- **与常识差异**: 这是四分类中最反直觉、最有价值的类别。作者特指"太明显不会写下、但看到实物就能认出的隐性偏好/标准"--典型如视觉品味、UI 期望、"好的样子"。关键机制是"看到才知道"，需实物触发，无法靠冥想发现。
- **为什么重要**: `prototype-unknown-knowns` 专门针对此类，核心机制是"用低成本实物让隐性偏好显化"。若按常识理解为"潜意识的已知"，会用"冥想/提问"方式处理（错误），而作者明确说必须用 prototype 让用户"看到"才能识别。这是 skill 设计的分水岭。

### Unknown Unknowns（未知未知）
- **作者定义**: 正文"What haven't I considered at all? Do I know how good something can be?" | 图中文字"what you never considered / The pothole you didn't know the road could have."
- **与常识差异**: 常识指"你不知道你不知道的事"。作者用"路上的坑"比喻，且比常识多一层：特别包含"不知道好的标准是什么"（Do I know how good something can be?）--连"好"的可能性都不在认知范围内，不只是"没考虑过的风险"。
- **为什么重要**: `blind-spot-pass` 专门针对此类。skill 的盲点扫描必须包含"可能性探测"（不知道某事能做多好），不只"风险探测"。

---

## 作者命名的 prompt 模式

### blind spot pass
- **作者定义**: "I like to use the literal words 'blind spot pass' and 'unknown unknowns.' Giving it context on who you are and what you know is usually important."
- **与常识差异**: 常识中"盲点"是认知偏差术语。作者命名的特定 prompt 模式--用字面词"blind spot pass"和"unknown unknowns"触发，且必须配套"你是谁、你知道什么"的起点上下文。
- **为什么重要**: `blind-spot-pass` skill 必须保留字面词用法 + 强制要求起点上下文，否则模式失效。意译成"帮我找盲点"可能丢失字面词触发的可靠性。

### thought partner
- **作者定义**: "The most important part of this process is to give Claude context about your starting point... let it work with you like a thought partner."
- **与常识差异**: 常识指"头脑风暴伙伴"。作者特指与 Claude 的关系姿态--通过"透露你的思考位置 + 对问题和 codebase 的经验"让它像思维伙伴协作。作者称这是"most important part"。
- **为什么重要**: `starting-point-context` skill 的核心。把 thought partner 理解为"随便聊"会漏掉具体动作"透露起点上下文"。

### brainstorm and prototype
- **作者定义**: "When I'm working in an area with a lot of unknown knowns... I like to ask Claude to brainstorm and prototype with me." / "I also start almost every coding session with an exploration or brainstorming phase."
- **与常识差异**: 常识中 brainstorm 是发散讨论，prototype 是制作原型，两者独立。作者把两者绑定用于"识别 Unknown Knowns"--通过低成本试错让"看到才知道"的隐性偏好显化。brainstorm 还用于"定义 scope，防止过窄/过宽"。
- **为什么重要**: `brainstorm-scope` 和 `prototype-unknown-knowns` skill 需知道二者不是通用发散讨论，而是针对 Unknown Knowns / scope 的特定手法。

### interview
- **作者定义**: "I ask Claude to interview me about any unknowns or ambiguities." | 示例"Interview me one question at a time about anything ambiguous, prioritize questions where my answer would change the architecture."
- **与常识差异**: 常识指"面试"（你问对方）。作者命名的 prompt 模式--让 Claude 反向访谈你。三要素：方向反转（Claude 问你）、一次一个问题、优先架构级问题。
- **为什么重要**: `reverse-interview` skill 需知道方向和常识相反。若按常识理解为"你问 Claude"，skill 设计会完全相反。

### reference
- **作者定义**: "the best approach is a reference... the absolute best reference is source code." / "just point Fable at the folder and tell it what to look for, even if it's in a different language."
- **与常识差异**: 常识指"参考资料"（泛指）。作者特指"当无法用语言描述时，用现成物作为参考"，优先级：源码 > 截图/图 > 文档，且可跨语言。
- **为什么重要**: `reference-over-description` skill 应设计为"优先找源码参考"，而非"随便附文档"。

### implementation plan
- **作者定义**: "The plan focuses on the parts that might be most likely to change such as data models, type interfaces, or UX flows."
- **与常识差异**: 常识指"按执行步骤排列的计划"。作者特指"按变动可能性排序的计划"--易变部分（data model/type interface/UX flow）放最前，机械重构放底部。
- **为什么重要**: `implementation-plan-volatile-first` skill 的结构是"易变在前、机械在后"，目标是 surfacing decisions to tweak，不是指导执行。

### pitch/explainer
- **作者定义**: "Building pitch and explainer artifacts in the final document helps: Accelerate understanding when reviewers start with the same unknowns you did; Accelerate approvals when experts want to see you accounted for the unknowns and common failure points."
- **与常识差异**: 常识中 pitch 是推销、explainer 是科普，两者独立。作者把两者合并为"打包进交付物的工件"，目的是让评审者从你的同一起点理解 + 证明你已考虑 unknowns。
- **为什么重要**: `pitch-explainer-handoff` skill 应设计为"复用你之前的 unknowns 发现过程作为解释素材"，而非重新写解释。

### quiz
- **作者定义**: "Asking Claude to quiz me about the change after giving me a bunch of context helps me understand what happens. I only merge after I pass the quiz perfectly."
- **与常识差异**: 常识指"小测验"（辅助学习）。作者特指"交付后让 Claude 考你，以确认你理解了所有改动"，且作为合并的门禁（perfectly pass 才 merge）。
- **为什么重要**: `quiz-merge-gate` skill 的门禁属性是核心，不是可选。若理解为"小测验"会错过"perfectly pass 才 merge"的严格设计。

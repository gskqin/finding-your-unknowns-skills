# Glossary - 找出你不知道的
# 阶段 1 产出：关键概念词典（共享给所有下游 skill）
# source: C:\Users\qindream\cangjie-library\raw\找出你不知道的.txt
# 图片文字源: C:\tmp\cangjie-unknowns-img\img_6\full.md（四象限图）

- id: g01
  term: unknowns
  type: term
  source_chapter: 开头(map-territory) / Knowing your unknowns
  author_definition: |
    "The difference between the map and the territory is what I call unknowns. When Claude runs into an unknown, it needs to make a decision based on its best guess of what I want. The more work being done, the more unknowns Claude might run into."
  key_distinction: |
    常识泛指"我不知道的事"（静态的知识缺口）。作者特指"地图（你给 Claude 的 prompts/skills/context）与疆域（codebase/真实世界/实际约束）之间的差距"——每当 agent 遇到这个差距，就必须基于"对你想要什么的最佳猜测"做决策。不是静态缺口，而是动态的"决策触发点"；工作越多，unknown 越多。
  why_it_matters: |
    下游所有 skill 都建立在"unknowns = 地图-疆域之差"这个定义上。若按常识理解为"我不知道的事"，会漏掉"agent 遇到 unknown 必须猜测"这个关键机制——而正是这个机制让 unknowns 成为工作质量的瓶颈。skill 的 prompt 设计必须围绕"减少 agent 必须猜测的决策点"展开，而非"补全用户的知识"。
  tags: [term, core-concept, unknowns]

- id: g02
  term: map
  type: term
  source_chapter: 开头(map-territory)
  author_definition: |
    "The map, a representation of the work to be done, is my prompts and skills and context, it's what I give Claude."
  key_distinction: |
    常识指地理地图或示意图。作者特指"对要做的工作的表征"——具体由 prompts、skills、context 三部分构成，即你喂给 agent 的全部输入。是 agent 侧的视图，不是文档，不是计划，而是"你给 Claude 的一切"。
  why_it_matters: |
    下游 skill 若把 map 理解为"文档"或"计划书"，会漏掉作者强调的"map 包含 prompts + skills + context"这个完整构成。skill 设计需要考虑如何扩展/优化 map 的每一部分，而非只优化 prompt 文本。map-territory 隐喻是整篇文章的根模型。
  tags: [term, core-concept, metaphor]

- id: g03
  term: territory
  type: term
  source_chapter: 开头(map-territory)
  author_definition: |
    "The territory is where the work needs to happen, the codebase, the real world, its actual constraints."
  key_distinction: |
    常识指地理疆域。作者特指"工作实际发生的地方"——codebase、真实世界、实际约束。是 agent 之外的客观现实，不受你描述的影响。map 可以不准确，但 territory 永远是它本身。
  why_it_matters: |
    下游 skill 需要区分"map 上的工作"和"territory 上的工作"。很多 unknowns 来源于 map 与 territory 不一致（你以为的 codebase 和真实的 codebase 不同）。skill 若混淆两者，会误导用户以为"改 map 就等于改 territory"，而作者的核心论点正是两者的差距就是 unknowns 的来源。
  tags: [term, core-concept, metaphor]

- id: g04
  term: Known Knowns
  type: term
  source_chapter: Knowing your unknowns
  author_definition: |
    正文："This is essentially what is in my prompt. What do I tell the agent that I want?"
    图中文字："what's in your prompt / What you tell the agent you want."
  key_distinction: |
    常识指"我知道的事"。作者特指"已经写进 prompt 的部分"——你明确知道并且已经向 agent 表达的。关键判据是"已表达进 prompt"，不是"你知道"。知道但没写进 prompt 的，不算 Known Knowns。
  why_it_matters: |
    下游 skill 需要识别哪些是 Known Knowns（已在 prompt 里），避免重复澄清。若按常识理解为"你知道的"，会误把"知道但没写进 prompt"的归入此类——而那其实是 Unknown Knowns 或漏掉的 context。四分类的判据是"是否已表达给 agent"，不是"是否知道"。
  tags: [term, core-concept, unknowns, four-quadrant]

- id: g05
  term: Known Unknowns
  type: term
  source_chapter: Knowing your unknowns
  author_definition: |
    正文："What haven't I figured out yet, but I'm aware that I haven't?"
    图中文字："questions you know to ask / What you haven't figured out yet - and know it."
  key_distinction: |
    常识指"你知道你不知道的事"。作者强调"questions you know to ask"——你意识到自己没搞清楚，并且问题已经成形（能表述成问题）。重点是"问题已成形，只是答案未定"，不是泛泛的"意识到无知"。
  why_it_matters: |
    下游 skill（如 interview）针对的就是 Known Unknowns，需要用户能表述出问题。若按常识理解，会漏掉"问题已成形"这个前提——interview 模式的前提是用户有具体问题，只是答案未定。skill 若把"意识到无知但问题未成形"也归入此类，会错误地用 interview 模式处理（应该用 blind spot pass）。
  tags: [term, core-concept, unknowns, four-quadrant]

- id: g06
  term: Unknown Knowns
  type: term
  source_chapter: Knowing your unknowns
  author_definition: |
    正文："What's so obvious I'd never write it down, but would recognize it if I saw it?"
    图中文字："'I'll know it when I see it' / Too obvious to write down, but you'd recognize it."
  key_distinction: |
    这是四分类中最反直觉、最有价值的类别。常识容易按哲学化理解为"潜意识的已知"。作者特指"太明显以至于不会写下来、但看到实物就能认出的隐性偏好/标准"——典型如视觉品味、UI 期望、"好的样子"。关键机制是"看到才知道"，需要实物触发，无法靠冥想发现。
  why_it_matters: |
    下游 skill（brainstorm/prototype）专门针对 Unknown Knowns，核心机制是"用低成本实物让隐性偏好显化"。若按常识理解为"潜意识的已知"，会错过"需要看到实物才能识别"这个关键机制——skill 会错误地用"冥想/提问"方式处理 Unknown Knowns，而作者明确说必须用 prototype/brainstorm 让用户"看到"才能识别。这是 skill 设计的分水岭。
  tags: [term, core-concept, unknowns, four-quadrant]

- id: g07
  term: Unknown Unknowns
  type: term
  source_chapter: Knowing your unknowns
  author_definition: |
    正文："What haven't I considered at all? What knowledge am I not aware of? Do I know how good something can be?"
    图中文字："what you never considered / The pothole you didn't know the road could have."
  key_distinction: |
    常识指"你不知道你不知道的事"。作者用"路上的坑"比喻——你甚至不知道这条路可能有坑。比常识多一层：作者特别包含"不知道好的标准是什么"（Do I know how good something can be?）这个子类——即连"好"的可能性都不在认知范围内，不只是"没考虑过的风险"。
  why_it_matters: |
    下游 skill（blind spot pass）专门针对 Unknown Unknowns。若按常识理解，会漏掉作者强调的"不知道好的标准"这个子类——blind spot pass 不只扫描风险坑，还要扫描"好的可能性"盲区（用户不知道某事能做多好）。skill 的盲点扫描设计必须包含"可能性探测"，不只"风险探测"。
  tags: [term, core-concept, unknowns, four-quadrant]

- id: g08
  term: blind spot pass
  type: term
  source_chapter: Pre-implementation (Blind Spot Pass)
  author_definition: |
    "I like to use the literal words 'blind spot pass' and 'unknown unknowns.' Giving it context on who you are and what you know is usually important for Claude to understand the best way to start collaborating with you."
  key_distinction: |
    常识中"盲点"是认知偏差术语。作者命名的特定 prompt 模式——用字面词"blind spot pass"和"unknown unknowns"（像咒语般的关键词）请 Claude 帮你找出未知未知并解释给你。两个关键要素：(1) 必须用"literal words"（字面词触发）；(2) 必须配套"你是谁、你知道什么"的起点上下文，否则 Claude 不知如何协作。
  why_it_matters: |
    下游 skill 需要知道"blind spot pass"是作者命名的触发词组合，不是泛指"找盲点的活动"。skill 应保留字面词用法（"blind spot pass" + "unknown unknowns"），并强制要求用户提供起点上下文（身份、已知、经验），否则模式失效。若改成意译的"帮我找盲点"，可能丢失作者经验中字面词触发的可靠性。
  tags: [term, prompt-pattern, pre-implementation]

- id: g09
  term: thought partner
  type: term
  source_chapter: Help Claude help you
  author_definition: |
    "The most important part of this process is to give Claude context about your starting point. For example, tell it where you are in your thought process; disclose your experience with the problem and codebase; and let it work with you like a thought partner."
  key_distinction: |
    常识指"头脑风暴伙伴"或"讨论对象"。作者特指与 Claude 的关系姿态——不是把 Claude 当执行器，而是通过"透露你的思考位置 + 对问题和 codebase 的经验"让它像思维伙伴协作。thought partner 是"give Claude context about your starting point"这个动作的结果，不是随便聊天的姿态。作者称这是"most important part of this process"。
  why_it_matters: |
    下游所有 skill 的前置条件。若把 thought partner 理解为"随便聊"或"平等讨论"，会漏掉作者强调的具体动作——"透露起点上下文"（思考位置、经验、codebase 熟悉度）。skill 需要把"提供起点上下文"作为强制前置步骤，否则后续所有模式（blind spot pass / interview / brainstorm）都会因 Claude 不了解你而失效。这是元原则，不是单个模式。
  tags: [term, relationship, meta-principle]

- id: g10
  term: brainstorm and prototype
  type: term
  source_chapter: Pre-implementation (Brainstorms and prototypes)
  author_definition: |
    "When I'm working in an area with a lot of unknown knowns, involving criteria I only know to define when I see it, I like to ask Claude to brainstorm and prototype with me." / "I also start almost every coding session with an exploration or brainstorming phase. This helps me start with intent to define the project's scope."
  key_distinction: |
    常识中 brainstorm 是发散讨论，prototype 是制作原型，两者独立。作者把两者绑定用于"识别 Unknown Knowns"——通过低成本试错（HTML mock、多套设计方案、fake data）让"看到才知道"的隐性偏好显化。brainstorm 还用于"定义 scope，防止过窄或过宽"，且作者称自己"几乎每个 coding session 都以 brainstorm 起步"。两者的共同目标是"让隐性标准在变贵之前显化"。
  why_it_matters: |
    下游 skill 需要知道 brainstorm/prototype 不是通用发散讨论，而是针对 Unknown Knowns 的特定手法。若按常识理解为"先讨论再做原型"，会错过核心目标——"让隐性偏好显化"。skill 应设计为"多方案让用户反应"而非"讨论后做单一方案"。还需保留作者强调的"低成本、可抛弃、fake data"特征，以及"almost every session 都做"的高频定位。
  tags: [term, prompt-pattern, pre-implementation, unknown-knowns]

- id: g11
  term: interview
  type: term
  source_chapter: Pre-implementation (Interviews)
  author_definition: |
    "I ask Claude to interview me about any unknowns or ambiguities. When asking Claude to interview you, try and give it context about your problem to guide its questions." / 示例 prompt："Interview me one question at a time about anything ambiguous, prioritize questions where my answer would change the architecture."
  key_distinction: |
    常识指"面试"（你问对方）。作者命名的 prompt 模式——让 Claude 反向访谈你，以暴露 unknowns。三个关键要素：(1) 方向反转——Claude 问你，不是你问 Claude；(2) 一次一个问题（one question at a time）；(3) 优先"答案会改变架构"的问题。还需配套"问题上下文"引导 Claude 的提问方向。
  why_it_matters: |
    下游 skill 需要知道 interview 是"Claude 问你"，方向和常识相反。若按常识理解为"你问 Claude"，skill 设计会完全相反。还需保留三个细节：一次一个问题（不是批量列表）、优先架构级问题（不是随意问）、需提供问题上下文引导提问。这三个细节决定了 interview 模式能否真正暴露高价值 unknowns。
  tags: [term, prompt-pattern, pre-implementation]

- id: g12
  term: reference
  type: term
  source_chapter: Pre-implementation (References)
  author_definition: |
    "Sometimes you can't describe what you want in detail... In this case, the best approach is a reference. While you can include diagrams, documentation or pictures, the absolute best reference is source code." / "just point Fable at the folder and tell it what to look for, even if it's in a different language."
  key_distinction: |
    常识指"参考资料"（泛指任何参考物）。作者特指"当无法用语言描述时，用现成物作为参考"——且明确优先级：源码 > 截图/图 > 文档。关键点：(1) 源码是最好的参考，因为它提供比截图更丰富的 markup 和结构细节；(2) 可以跨语言（Rust crate 的语义可以重新实现到 TypeScript）；(3) 只需指向文件夹并告诉 Claude 找什么。reference 是"描述失败时的替代方案"，不是泛指"附上资料"。
  why_it_matters: |
    下游 skill 需要知道 reference 不是泛指"附上参考资料"，而是"无法描述时的替代方案"，且优先级是源码 > 图 > 文档。若按常识理解，会错过"源码作参考"和"跨语言可用"这两个关键点。skill 应设计为"优先找源码参考"，而非"随便附文档"。还需保留"指向文件夹 + 说明找什么"的最小交互模式。
  tags: [term, prompt-pattern, pre-implementation]

- id: g13
  term: implementation plan
  type: term
  source_chapter: Pre-implementation (Implementation Plans)
  author_definition: |
    "The plan focuses on the parts that might be most likely to change such as data models, type interfaces, or UX flows. This allows Claude to surface things I might actually need to alter." / 示例 prompt："Write an implementation plan in HTML, but lead with the decisions I'm most likely to tweak with: data model changes, new type interfaces, and anything user-facing. Bury the mechanical refactoring at the bottom, I trust you on that part."
  key_distinction: |
    常识指"实现计划"（按执行步骤排列的方案）。作者特指"按变动可能性排序的计划"——最可能变动的部分（data models, type interfaces, UX flows）放最前，机械重构放底部（信任 Claude）。目标是"surfacing decisions you might tweak"（让你看到可能要改的决策），不是"列出执行步骤"。结构是"易变在前、机械在后"，不是"按执行顺序"。
  why_it_matters: |
    下游 skill 需要知道 implementation plan 的结构是"易变部分在前，机械部分在后"。若按常识理解为"按执行步骤的计划"，会错过作者强调的"surfacing decisions you might tweak"这个目标——计划的用途是让用户审查关键决策，不是指导执行。skill 应设计为"按变动可能性排序"，并明确"机械部分信任 Claude，不需要用户审查"。
  tags: [term, prompt-pattern, pre-implementation]

- id: g14
  term: pitch/explainer
  type: term
  source_chapter: Post implementation (Pitches and explainers)
  author_definition: |
    "Building pitch and explainer artifacts in the final document helps: Accelerate understanding when reviewers start with the same unknowns you did; Accelerate approvals when experts want to see you accounted for the unknowns and common failure points they would have anticipated."
  key_distinction: |
    常识中 pitch 是推销（说服），explainer 是解释（科普），两者独立。作者把两者合并为"打包进交付物的工件"，有双重目的：(1) 加速理解——让评审者从你当初的同一个 unknowns 起点开始理解；(2) 加速审批——向专家证明你已考虑他们能预见的 unknowns 和常见失败点。关键：不是独立文档，是"打包进 final document"的组件；不是泛泛解释，是"从你的 unknowns 起点开始"的解释。
  why_it_matters: |
    下游 skill 需要知道 pitch/explainer 不是独立的推销文档或科普文档，而是"打包进交付物"的组件，且目的是"让评审者从你的同一起点开始 + 证明你已考虑 unknowns"。若按常识理解，会错过"审批加速机制"——作者的核心洞察是专家审批慢是因为要确认你考虑了 unknowns，预先展示能加速。skill 应设计为"复用你之前的 unknowns 发现过程作为解释素材"，而非重新写解释。
  tags: [term, prompt-pattern, post-implementation]

- id: g15
  term: quiz
  type: term
  source_chapter: Post implementation (Quizzes)
  author_definition: |
    "Asking Claude to quiz me about the change after giving me a bunch of context helps me understand what happens. I only merge after I pass the quiz perfectly." / 示例 prompt："Give me a HTML report on the changes for me to read and understand with context, intuition, what was done, etc. and a quiz at the bottom on the changes that I must pass."
  key_distinction: |
    常识指"小测验"（辅助学习的测验）。作者特指"交付后让 Claude 考你，以确认你理解了所有改动"——且作为合并的门禁（"I only merge after I pass the quiz perfectly"）。不是教学测验，是验收门禁；不是辅助学习，是确认理解。还配套"先给 HTML report 提供 context，再在底部附 quiz"的结构。
  why_it_matters: |
    下游 skill 需要知道 quiz 是"作者验收合并的门禁"，不是辅助学习的小测验。若按常识理解为"小测验"，会错过"perfectly pass 才 merge"这个严格门禁设计——quiz 的作用是防止用户合并自己不理解的改动。skill 应设计为"先提供 context report 再考"，且"必须完美通过才放行合并"，不是"考着玩"。门禁属性是核心，不是可选。
  tags: [term, prompt-pattern, post-implementation]

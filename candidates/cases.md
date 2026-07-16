# 阶段1 Case Extraction 候选 - 《找出你不知道的》

> Extractor: Case Extractor
> 来源: C:\Users\qindream\cangjie-library\raw\找出你不知道的.txt
> 说明: 作者亲自经历/操作/决策的真实事件 + 作者转述的他人案例。每条绑定到一个或多个方法论主题。example prompt 不计入案例(归对应 framework/principle)。

---

- id: c01
  title: 用 Claude Code 端到端剪辑 Fable 发布视频(整体循环)
  type: case
  source_chapter: How this comes together: launching Fable
  source_quote: |
    "The launch video for Fable was edited end-to-end using Claude Code. This was a new domain for me and I'm by no means an expert. So I started with what I did know. I knew that Claude could use code to edit videos and transcribe them, but I wasn't sure if it was accurate enough."
  summary: |
    作者 Thariq 作为非视频专家,把 Fable 发布视频的整个剪辑流程交给 Claude Code 完成。
    他没有一上来就下达完整指令,而是"从已知起步":先列出自己确实知道的事(Claude 能用代码剪辑视频、能转录),
    再逐项暴露并处理自己不确定的部分(转录精度、UI 同步可行性、调色标准)。
    整个过程是"用已知起步 → 在每一步发现具体的 unknown → 用对应模式(解释/原型/教学)消除"的完整迭代循环,
    直接印证文章三阶段九模式方法论的真实可用性。
  bound_to:
    - "用已知起步再发现 unknown"
    - "三阶段(前/中/后)迭代发现 unknowns"
    - "给 Claude 起点上下文(thought partner)"
  outcome: |
    完成并发布了 Fable 的 launch video,文章本身即为其产物佐证;作者以此案例作为整篇方法论的收束验证。
  tags: [case, video-editing, end-to-end, fable-launch]

- id: c02
  title: Fable 视频 - 通过让 Claude 解释 Whisper 来消除转录精度的 known unknown
  type: case
  source_chapter: How this comes together: launching Fable
  source_quote: |
    "I knew that Claude could use code to edit videos and transcribe them, but I wasn't sure if it was accurate enough. I then asked Claude to explain to me how transcription like Whisper worked, and whether I would be able to accurately cut out things like ums or large pauses using ffmpeg."
  summary: |
    作者面对"转录是否足够精确以切除 ums 和长停顿"这一 known unknown,没有直接让 Claude 去试,
    而是先请 Claude 解释 Whisper 的工作原理,并评估用 ffmpeg 精确切除的可行性。
    通过让 Claude 充当"解释者/思维伙伴",作者在动手实现前先评估了技术路径的可行性,避免盲目试错。
  bound_to:
    - "让 Claude 解释/教学以暴露 unknown"
    - "给 Claude 起点上下文,当 thought partner"
    - "References / 解释式提问"
  outcome: |
    文中未明确写出结论,但作者据此继续推进了后续步骤,暗示可行性评估通过。
  tags: [case, video-editing, transcription, whisper, ffmpeg, known-unknown]

- id: c03
  title: Fable 视频 - 用 Remotion 原型验证"文字同步 UI"可行性(prototype 模式)
  type: case
  source_chapter: How this comes together: launching Fable
  source_quote: |
    "I wanted Claude to create a UI that was timed with the words I was saying, but wasn't sure it was possible so I asked Claude to create a prototype video using Remotion and a transcription to see if it would work."
  summary: |
    作者想要"UI 与所说文字同步"的效果,但不确定技术上是否可行(unknown known / 可行性未知)。
    他没有把它直接写进最终实现,而是让 Claude 用 Remotion + 转录文本先做一个 prototype 视频来验证可行性。
    这是 Brainstorms & Prototypes 模式的典型应用:用低成本原型在实现前验证"我想要的能不能做出来"。
  bound_to:
    - "brainstorm/prototype 验证可行性"
    - "针对 unknown knowns 的低成本试错"
  outcome: |
    文中未写明结果数字,但作者据此进入下一阶段(调色),表明原型验证了可行性。
  tags: [case, video-editing, prototype, remotion, feasibility-check]

- id: c04
  title: Fable 视频 - color grading 从"试变体失败"转为"让 Claude 教自己"(blind spot pass)
  type: case
  source_chapter: How this comes together: launching Fable
  source_quote: |
    "the video itself looked a bit muted, which I knew was the result of color grading but I didn't really know what color grading was. My first pass attempt was to try and get Claude to do a few variations to pick, but I realized that I didn't know what 'good' looked like when it came to color grading. So instead, I asked Claude to teach me about color grading to discover my unknowns."
  summary: |
    视频偏暗沉,作者知道这属于 color grading 问题但不真正懂 color grading(unknown unknown:连"好"是什么样都不知道)。
    第一次尝试是让 Claude 出几个变体让他挑--这是对待 unknown known 的常规打法,
    但他立刻意识到:自己不知道"good"长什么样,挑不出来。于是切换策略,改为让 Claude 教他 color grading,
    主动暴露自己的 unknowns。这是 Blind Spot Pass 模式的典型应用,也展示了"当原型/变体法失效时,切换为教学式提问"的元判断。
  bound_to:
    - "Blind Spot Pass(找 unknown unknowns)"
    - "让 Claude 解释/教学以暴露 unknown"
    - "当 unknown knowns 法失效时切换策略"
  outcome: |
    作者通过学习 color grading 发现了自己的 unknowns 并完成调色,视频最终发布。
  tags: [case, video-editing, color-grading, blind-spot-pass, unknown-unknown, strategy-switch]

- id: c05
  title: 作者观察 Boris / Jarred 的 prompt 方式(转述他人)
  type: case
  source_chapter: Knowing your unknowns
  source_quote: |
    "Watching someone like Boris or Jarred prompt, it is obvious to me that they know what they want in-detail. They are deeply in-sync with both the codebase and the model behaviors. But they also assume unknowns."
  summary: |
    作者转述对 Boris、Jarred 等 expert agentic coder 的观察:他们 prompt 时对想要的东西了如指掌,
    与 codebase 和模型行为深度同步(unknowns 相对少)。但关键补充是:他们仍假设 unknowns 存在。
    这条观察同时支撑两条论断:(1)减少 unknowns 是 agentic coding 的核心技能;(2)即便最顶尖的人也假设 unknowns 存在,因此需要系统化的发现模式。
  bound_to:
    - "减少/规划 unknowns = agentic coding 核心技能"
    - "即便 expert 也假设 unknowns 存在"
    - "unknowns 四分类(顶尖者 known 多)"
  outcome: |
    无具体事件结果,作为方法论的经验性佐证。
  tags: [case, expert-observation, boris, jarred, transferred]

- id: c06
  title: 作者几乎每次 coding session 都先 brainstorm(个人习惯做法)
  type: case
  source_chapter: Pre-implementation > Brainstorms and prototypes
  source_quote: |
    "I also start almost every coding session with an exploration or brainstorming phase. This helps me start with intent to define the project's scope. Claude often finds high-value approaches I would have missed, and sometimes misses the forest through the trees. Brainstorming prevents me from setting too narrow or too wide a scope."
  summary: |
    作者自述几乎每个 coding session 都以探索/brainstorm 阶段开场,目的是用 intent 来界定项目 scope。
    他观察到双向价值:Claude 会找出他没想到的高价值方案,但也会"见树不见林"--brainstorm 帮他校正 scope 过窄或过宽。
    这是 Brainstorms & Prototypes 模式在作者工作流中的常态化应用,而非一次性事件。
  bound_to:
    - "brainstorm/prototype 验证可行性"
    - "用 intent 界定 scope,防止过窄/过宽"
    - "Brainstorms & Prototypes 模式"
  outcome: |
    作者把它作为习惯做法持续使用,帮助 scope 校正。
  tags: [case, habit, brainstorm, scope-definition, every-session]

- id: c07
  title: 作者实现前让 Claude 出 implementation plan 聚焦易变部分(个人习惯做法)
  type: case
  source_chapter: Pre-implementation > Implementation Plans
  source_quote: |
    "When I think I'm ready to implement, I tend to ask Claude to put together an implementation plan for me to review. The plan focuses on the parts that might be most likely to change such as data models, type interfaces, or UX flows. This allows Claude to surface things I might actually need to alter."
  summary: |
    作者在认为可以开始实现时,习惯先让 Claude 出 implementation plan 供自己 review。
    关键设计:plan 把"最可能变动的部分(数据模型、类型接口、UX 流程)"放在前面,让 Claude 浮现出作者可能需要调整的决策点。
    这是 Implementation Plan 模式的典型应用,体现"聚焦易变部分以暴露 unknown knowns / unknown unknowns"。
  bound_to:
    - "Implementation Plan(聚焦最可能变动的部分)"
    - "让 Claude 浮现你可能要改的决策点"
  outcome: |
    作为习惯做法持续使用,具体结果未单独说明。
  tags: [case, habit, implementation-plan, change-prone-parts]

- id: c08
  title: 作者满意 plan 后开新 session 传 artifacts 给 Claude(个人工作流决策)
  type: case
  source_chapter: During implementation > Implementation notes
  source_quote: |
    "Once I am satisfied with my plan, I make a new session and pass any artifacts to the prompt. This gives Claude a fresh context window but with all of the information it compiled from your planning. For example, I might pass in a spec file and a prototype and ask an agent to implement it."
  summary: |
    作者在 plan 满意后,会开一个新 session 把规划阶段产出的 artifacts(spec、prototype 等)传入 prompt。
    这样 Claude 拿到干净上下文窗口,同时保留规划阶段编译出的全部信息。
    这是作者在"Pre → During"过渡环节的工程决策:用新 session 隔离上下文,避免规划阶段的噪音污染实现阶段。
  bound_to:
    - "Implementation Plan 与实现阶段的衔接"
    - "用新 session + artifacts 隔离上下文"
    - "Pre-implementation → During implementation 过渡"
  outcome: |
    作为工作流习惯使用,无单一结果。
  tags: [case, habit, session-management, context-window, artifacts-handoff]

- id: c09
  title: 作者让 Claude Code 维护临时 implementation-notes.md 记录偏离决策(个人做法)
  type: case
  source_chapter: During implementation > Implementation notes
  source_quote: |
    "I ask Claude Code to keep a temporary 'implementation-notes.md' (or .html) file where it keeps track of decisions it makes so we can learn for our next attempt."
  summary: |
    作者在实现阶段要求 Claude Code 维护一个临时的 implementation-notes.md(或 .html),
    记录它所做的决策,以便下一次尝试时学习。
    文章配套 example prompt 进一步明确:遇到 edge case 被迫偏离 plan 时,选保守选项并在 'Deviations' 下记录后继续。
    这是 Implementation Notes 模式的应用:把实现中的 unknown unknowns(被迫偏离)显式化,供后续迭代。
  bound_to:
    - "Implementation Notes(实现中记录偏离决策)"
    - "把 unknown unknowns 显式化供下次学习"
    - "During implementation 阶段纠偏"
  outcome: |
    作为习惯做法持续使用,用于跨 attempt 学习。
  tags: [case, habit, implementation-notes, deviation-logging, during-implementation]

- id: c10
  title: 作者要求"quiz 完美通过后才 merge"(个人交付决策)
  type: case
  source_chapter: Post implementation > Quizzes
  source_quote: |
    "Asking Claude to quiz me about the change after giving me a bunch of context helps me understand what happens. I only merge after I pass the quiz perfectly."
  summary: |
    作者在长工作 session 后,因为代码 diff 只能给出浅层理解(大量行为依赖既有 code path),
    会先让 Claude 给一份带 context/intuition/what was done 的 HTML 报告供阅读,再让 Claude 出 quiz 考自己。
    硬性规则:只有完美通过 quiz 才 merge。这是 Quizzes 模式的应用,把"我是否真的理解了这次改动"作为 merge 的质量门。
  bound_to:
    - "Quizzes(交付后让 Claude 考你确认理解)"
    - "把理解确认作为 merge 质量门"
    - "Post implementation 阶段"
  outcome: |
    作者以此作为 merge 的硬性门槛持续使用。
  tags: [case, habit, quiz, merge-gate, post-implementation, understanding-check]

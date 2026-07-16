# Principle Extractor 候选产出
# 源文: 《A field guide to Claude Fable: finding your unknowns》(Thariq Shihipar, 2026-07-06)
# 范围: 原则 / 清单 / 规则 / 格言 (不含 framework / case / counter-example / glossary)

- id: p01
  title: 指令要避免太具体或太模糊
  type: principle
  source_chapter: Help Claude help you
  source_quote: |
    "Instructing Claude is a delicate balance. If you are too specific, Claude will follow your instructions even when a pivot may be more appropriate. If you are too vague, Claude will often make choices and assumptions based on industry best practices that may not be a fit for your task."
  summary: |
    给 Claude 的指令要在"太具体"和"太模糊"之间找平衡。
    太具体的指令会让 Claude 死板执行,即使情况已经变化、本该 pivot 时也不 pivot;
    太模糊的指令则让 Claude 按行业最佳实践自行假设,可能做出完全不符合你任务的决策。
    两种失败都源于没有把 unknowns 纳入考虑。
    实操含义:写指令时既要有足够的方向(避免 Claude 乱猜),又要留出 pivot 的空间(避免 Claude 死磕)。
  tags: [principle, instruction, balance, unknowns]

- id: p02
  title: 不处理 unknowns 会两头失败
  type: principle
  source_chapter: Help Claude help you
  source_quote: |
    "When you don't account for your unknowns, you fail both ways. You don't know when the path will be filled with obstacles, and you don't know when the path will be clear, but you still want Claude to veer."
  summary: |
    忽视 unknowns 不是只在一个方向上失败,而是两头都失败:
    一头是你不知道前方有障碍(还以为路径通畅);
    另一头是你不知道路径其实通畅,但本该让 Claude 转向时却没转。
    即"该停时不停"和"该转时没转"同时存在。
    这条原则说明 unknowns 的危害是双向的,不能靠"少给指令"或"多给指令"单边解决,必须主动识别。
  tags: [principle, failure-mode, unknowns]

- id: p03
  title: 最重要的一步是给 Claude 你的起点上下文
  type: principle
  source_chapter: Help Claude help you
  source_quote: |
    "The most important part of this process is to give Claude context about your starting point. For example, tell it where you are in your thought process; disclose your experience with the problem and codebase; and let it work with you like a thought partner."
  summary: |
    作者用"The most important part"明确强调:让 Claude 当 thought partner 的前提是给它你的起点上下文。
    包括三件事:你在思考过程的哪个阶段、你对这个问题和 codebase 的经验程度、让 Claude 以"思维伙伴"而非纯执行器协作。
    这是一条元原则,优先于所有具体 pattern--没有起点上下文,blind spot pass / interview / brainstorm 都会失准。
    实操:开头先交代"我是谁、我知道什么、我卡在哪"。
  tags: [principle, context, thought-partner, meta]

- id: p04
  title: 减少 + 规划 unknowns 是 agentic coding 的核心技能
  type: principle
  source_chapter: Knowing your unknowns
  source_quote: |
    "In many ways, reducing and planning for your unknowns is the skill of agentic coding. But luckily, this is a skill you can improve at, by working with Claude."
  summary: |
    作者把"减少和规划 unknowns"直接定义为 agentic coding 的核心技能(不是写代码本身,不是 prompt 工程)。
    关键支撑:最好的 agentic coder(如 Boris、Jarred)unknowns 相对少,他们深度同步于 codebase 和模型行为,但同时也假设 unknowns 存在。
    这条原则带有乐观色彩--技能可习得,通过与 Claude 协作来练。
    实操含义:不要追求"消除所有 unknowns",而是建立"识别 + 规划 + 应对"的循环能力。
  tags: [principle, core-skill, unknowns, learnable]

- id: p05
  title: 仅"提前规划"不够,unknowns 会藏在实现深处或指向换思路
  type: principle
  source_chapter: 开头(map-territory 引入)
  source_quote: |
    "Importantly, just planning ahead isn't always enough. You can find unknowns deep in implementation, or your unknowns may point you to the fact that you should actually be solving the problem in a different way altogether."
  summary: |
    反对"规划万能论":光靠 pre-implementation 规划无法覆盖所有 unknowns。
    unknowns 有两种被发现的位置:(1) 实现深处--边做边冒出来;(2) 指向元层面--你发现该换种方式解决问题,而不是继续当前路径。
    因此与 Fable 协作是"实现前/中/后"三阶段迭代发现 unknowns 的过程,不是一次性规划。
    实操:保留实现中和实现后的 unknowns 发现机制(implementation notes / quizzes),别只做 pre-planning。
  tags: [principle, iteration, planning, unknowns]

- id: p06
  title: 发现 unknowns 的三阶段九模式清单
  type: checklist
  source_chapter: Pre-implementation
  source_quote: |
    "Pre-implementation:
    - Blind spot pass
    - Brainstorms and prototype
    - Interviews
    - References
    - Implementation plan
    During implementation:
    - Implementation notes
    Post implementation
    - Pitches and explainers
    - Quizzes"
  summary: |
    作者把"发现 unknowns"的操作模式归为三阶段九项,是全文的主体结构:
    Pre-implementation(5 项):Blind spot pass / Brainstorms and prototypes / Interviews / References / Implementation plan;
    During implementation(1 项):Implementation notes;
    Post implementation(2 项):Pitches and explainers / Quizzes。
    这张清单本身是导航地图--遇到 unknowns 时按阶段选用对应模式。
    每项模式都有独立 example prompt,可单独 skill 化。
  tags: [checklist, structure, patterns, overview]

- id: p07
  title: 触发 blind spot pass 用字面词并交代你是谁
  type: rule
  source_chapter: Blind Spot Pass
  source_quote: |
    "I like to use the literal words 'blind spot pass' and 'unknown unknowns.' Giving it context on who you are and what you know is usually important for Claude to understand the best way to start collaborating with you."
  summary: |
    触发 blind spot pass 模式的具体规则:
    (1) 用字面词"blind spot pass"和"unknown unknowns"--作者强调他"喜欢用字面词",说明这是经过验证的触发短语;
    (2) 同时给 Claude 关于"你是谁、你知道什么"的上下文,否则 Claude 无法判断该从哪开始协作。
    适用场景:进入新 codebase 部分、做不熟悉的工作(如设计迭代)、unknown unknowns 多的时候。
    典型 prompt:"我对 auth 模块一无所知,做个 blind spot pass 帮我找出相关的 unknown unknowns。"
  tags: [rule, blind-spot-pass, trigger-phrase, context]

- id: p08
  title: 几乎每个编码 session 都以探索/brainstorm 起步
  type: rule
  source_chapter: Brainstorms and prototypes
  source_quote: |
    "I also start almost every coding session with an exploration or brainstorming phase. This helps me start with intent to define the project's scope. Claude often finds high-value approaches I would have missed, and sometimes misses the forest through the trees. Brainstorming prevents me from setting too narrow or too wide a scope."
  summary: |
    作者的个人规则:"almost every coding session"都以探索或 brainstorm 起步。
    作用:(1) 以 intent 起步来定义项目 scope;(2) 让 Claude 找出作者会漏掉的高价值方向;(3) 防止 Claude"见树不见林";(4) 防止 scope 设得太窄或太宽。
    这是一条高频默认动作,不是可选优化--作者几乎每次都做。
    实操:进入 session 先让 Claude brainstorm,再进入实现。
  tags: [rule, brainstorm, default-action, scope]

- id: p09
  title: 在 prototype 阶段早期识别 unknown knowns,避免实现中变贵
  type: principle
  source_chapter: Brainstorms and prototypes
  source_quote: |
    "It's extremely valuable to identify and verbalize unknown knowns early during prototyping, because finding them out during implementation can be (relatively) expensive. Small changes in a feature or spec can cause drastically different implementations in code, and it can be more difficult for your agent to revert previous changes."
  summary: |
    unknown knowns("看到才知道"的隐性偏好)必须在 prototyping 阶段尽早识别并语言化。
    原因:拖到实现阶段才发现,成本会急剧上升--feature/spec 的小改动可能导致代码实现的大改,
    而且 agent 回退之前的改动很困难。
    这条原则点出"廉价发现窗口"在 prototype 阶段,过了窗口成本曲线陡升。
    实操:用多个不同方向的 prototype(如 4 种 wildly different 设计)逼自己反应,把"I'll know it when I see it"说出来。
  tags: [principle, unknown-knowns, prototype, cost-curve]

- id: p10
  title: 让 Claude 访谈你时一次只问一个问题,优先架构级问题
  type: rule
  source_chapter: Interviews
  source_quote: |
    "Interview me one question at a time about anything ambiguous, prioritize questions where my answer would change the architecture."
  summary: |
    Interviews 模式的两条操作规则:
    (1) 一次只问一个问题--避免一次性抛出多问让你无法深入回答任何一个;
    (2) 优先问"你的回答会改变架构"的问题--即高杠杆问题,不是细枝末节。
    作者建议访谈时给 Claude 关于问题的上下文以引导它的提问方向。
    适用场景:brainstorm 之后仍有 unknowns 残留时,让 Claude 反向访谈你。
    这条规则把"被动回答"变成"主动暴露 unknowns"的结构化流程。
  tags: [rule, interview, one-question, architecture-priority]

- id: p11
  title: 最佳 reference 是源码,直接指文件夹让 Claude 读
  type: rule
  source_chapter: References
  source_quote: |
    "If you have a library that implements something in a certain way or a design component you really like, just point Fable at the folder and tell it what to look for, even if it's in a different language. This provides Claude much richer detail around the markup and structure, compared to for example a screenshot."
  summary: |
    当你无法用语言描述想要什么时,用 reference 代替描述。
    在所有 reference 类型(图、文档、截图)中,源码是最佳形式--因为它携带最丰富的 markup 和结构信息,
    远胜截图。而且源码可以是不同语言的(如 Rust crate 的语义可以让 Claude 在 TypeScript 里重实现)。
    规则:有现成实现就指文件夹给 Claude,告诉它要看什么,即使跨语言。
    这条规则解决"我知道我要什么但说不出来"的 unknown knowns 场景。
  tags: [rule, reference, source-code, cross-language]

- id: p12
  title: Implementation plan 要聚焦最可能变动的部分
  type: rule
  source_chapter: Implementation Plans
  source_quote: |
    "The plan focuses on the parts that might be most likely to change such as data models, type interfaces, or UX flows. This allows Claude to surface things I might actually need to alter."
  summary: |
    写 implementation plan 时的结构规则:把"最可能变动的部分"放在前面(lead with),
    典型包括 data model 变更、新的 type interface、用户可见的 UX 流程;
    把"机械重构"这类你信任 Claude 的部分埋在底部(bury at bottom)。
    目的:让 Claude 浮现你可能需要调整的决策点,而不是把 review 注意力浪费在确定的部分。
    这条规则把 plan 当成"变更点暴露器"而非"任务清单"。
  tags: [rule, implementation-plan, change-points, review-priority]

- id: p13
  title: 实现前开新 session 并把 planning artifacts 传入
  type: rule
  source_chapter: Implementation notes
  source_quote: |
    "Once I am satisfied with my plan, I make a new session and pass any artifacts to the prompt. This gives Claude a fresh context window but with all of the information it compiled from your planning. For example, I might pass in a spec file and a prototype and ask an agent to implement it."
  summary: |
    从 planning 阶段进入 implementation 阶段的具体动作:
    开新 session,把 planning 阶段产出的 artifacts(spec 文件、prototype 等)作为 prompt 传入。
    目的:给 Claude 一个干净的 context window,同时保留 planning 阶段编译出的全部信息。
    这条规则解决"context 污染"问题--planning 阶段的探索性对话会稀释实现阶段的信号。
    实操:plan 满意后别在原 session 继续干活,新开一个传 artifacts。
  tags: [rule, new-session, artifacts, context-window]

- id: p14
  title: 实现中遇到 edge case 偏离计划时选保守选项并记录
  type: rule
  source_chapter: Implementation notes
  source_quote: |
    "Keep an implementation-notes.md file. If you hit an edge case that forces you to deviate from the plan, pick the conservative option, log it under 'Deviations', and keep going."
  summary: |
    实现阶段的三步规则:(1) 让 Claude 维护一个 implementation-notes.md(或 .html)文件;
    (2) 遇到 edge case 不得不偏离 plan 时,选保守选项(不冒险);(3) 把偏离记录在"Deviations"标题下,然后继续推进。
    目的:为下一次尝试保留学习材料,同时不让偏离无声地累积。
    这条规则承认"实现中一定会有 unknown unknowns",并给出可控的应对协议--不阻塞、不冒险、留痕。
  tags: [rule, implementation-notes, deviation, conservative, logging]

- id: p15
  title: 交付物里要内嵌 pitch 和 explainer 帮评审者从同一起点理解
  type: principle
  source_chapter: Pitches and explainers
  source_quote: |
    "Building pitch and explainer artifacts in the final document helps:
    - Accelerate understanding when reviewers start with the same unknowns you did
    - Accelerate approvals when experts want to see you accounted for the unknowns and common failure points they would have anticipated"
  summary: |
    交付时不只交代码/产物,还要在最终文档里内嵌 pitch 和 explainer artifacts。
    两个作用:(1) 加速理解--评审者一开始和你有同样的 unknowns,explainer 帮他们快速补齐;
    (2) 加速审批--专家想看到你是否考虑到了他们预想的 unknowns 和常见失败点,explainer 主动展示这些。
    这条原则把"交付"从"交产物"升级为"交产物 + 交理解路径"。
    它把 post-implementation 的 explainer 也变成 unknowns 管理的延伸。
  tags: [principle, pitch, explainer, buy-in, review]

- id: p16
  title: 只在通过 quiz 后才合并代码
  type: rule
  source_chapter: Quizzes
  source_quote: |
    "Asking Claude to quiz me about the change after giving me a bunch of context helps me understand what happens. I only merge after I pass the quiz perfectly."
  summary: |
    合并前的硬性门禁规则:让 Claude 先给你一份 HTML 报告(含 context、intuition、what was done),
    再在底部出 quiz,你必须"perfectly"通过才能 merge。
    原因:长 session 后 Claude 可能做了比你意识到的更多改动,光看 diff 只能给浅层理解,
    因为很多行为依赖既有 code path。quiz 强迫你确认理解了所有变更。
    这条规则用"考自己"作为 merge gate,防止"我不知道我合并了什么"。
  tags: [rule, quiz, merge-gate, verification]

- id: p17
  title: 每个 explainer/brainstorm/interview/prototype/reference 都是变贵前发现 unknown 的廉价保险
  type: maxim
  source_chapter: Matching the Map and Territory
  source_quote: |
    "Every explainer, brainstorm, interview, prototype, and reference is a cheap way to find out what you didn't know before it gets expensive to fix."
  summary: |
    全文的元格言,作者在结尾用"Every ... is a cheap way"句式收束:
    所有 pre/during/post 模式(explainer、brainstorm、interview、prototype、reference)本质都是
    "在变贵之前发现你不知道什么"的廉价保险。
    这条格言把分散的九模式统一到一个经济逻辑下--发现 unknowns 的成本曲线是时间的单调递增函数,
    越早越便宜。
    它也是行动号召:不要跳过这些"看似多余的"探索步骤,它们是保险费,不是开销。
  tags: [maxim, cost-curve, cheap-insurance, unknowns, meta]

- id: p18
  title: 长程任务出错时回头补 unknowns 定义或做能适应 unknowns 的计划
  type: rule
  source_chapter: Matching the Map and Territory
  source_quote: |
    "When a long-horizon task comes back wrong, it's likely you need to spend more time defining your unknowns or creating an implementation plan that allows for you and Claude to adapt through them."
  summary: |
    诊断规则:当长程任务(long-horizon task)回来结果是错的,不要直接重试或微调,
    而要归因到两种根因之一:(1) unknowns 没定义够--回去花更多时间定义;
    (2) 计划不够适应 unknowns--重做一份允许你和 Claude 在 unknowns 上适应的实现计划。
    这条规则把"任务失败"的默认诊断从"模型不行"或"prompt 不行"重定向到"unknowns 管理不足"。
    实操:出错时别急着改 prompt,先问"我漏了哪些 unknowns"。
  tags: [rule, diagnosis, long-horizon, failure-recovery]

- id: p19
  title: 主动让 Claude 帮你发现 unknowns,它比你更快更博学
  type: principle
  source_chapter: Help Claude help you
  source_quote: |
    "Claude can help you discover your unknowns faster. It can search through your codebase and the internet extremely quickly, and it knows much more about the average topic than you. It can also iterate from failure faster."
  summary: |
    作者明确主张:不要只把 Claude 当执行器,要主动让它帮你发现 unknowns。
    三个理由:(1) 搜 codebase 和互联网比你快得多;(2) 在平均话题上比你博学;
    (3) 从失败中迭代比你快。
    这条原则是"用 Claude 发现 unknowns"的正当性基础--它不是偷懒,是利用 Claude 的比较优势。
    它支撑了 blind spot pass / interview / brainstorm 等所有"让 Claude 主动暴露 unknowns"的模式。
  tags: [principle, claude-as-discoverer, comparative-advantage, unknowns]

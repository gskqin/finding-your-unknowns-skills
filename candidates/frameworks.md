# 阶段1 Framework Extractor 候选产出
# 源文：《A field guide to Claude Fable: finding your unknowns》(Thariq Shihipar, 2026-07-06)
# 职责范围：思维模型 / 决策框架 / 推理方法。边界模糊宁错杀，阶段1.5去重。

- id: f01
  title: 地图与疆域隐喻
  type: mental-model
  source_chapter: 开头(map-territory 引入)
  source_quote: |
    "When working with Claude Code, I'm often reminded of the difference between the map and the territory. The map, a representation of the work to be done, is my prompts and skills and context, it's what I give Claude. The territory is where the work needs to happen, the codebase, the real world, its actual constraints. The difference between the map and the territory is what I call unknowns."
  summary: |
    把你给 agent 的东西（prompts/skills/context）当作"地图"——对要完成工作的表征；
    把 codebase、真实世界、实际约束当作"疆域"——工作真正发生的地方。
    两者之间的差距就是 unknowns。agent 遇到 unknown 时必须基于"对你想要什么的最佳猜测"做决策；
    工作越多，遇到的 unknown 越多。
    这个隐喻的可迁移价值在于：把注意力从"把指令写好"转移到"测量地图与疆域的差距"——
    unknowns 不是你忘了写，而是任何表征都必然无法穷尽真实世界这个结构性事实。
  tags: [mental-model, map-territory, unknowns]

- id: f02
  title: 未知四分类
  type: mental-model
  source_chapter: Knowing your unknowns
  source_quote: |
    "When I come to Claude with a problem I tend to break it down in 4 ways:
    Known Knowns: This is essentially what is in my prompt. What do I tell the agent that I want?
    Known Unknowns: What haven't I figured out yet, but I'm aware that I haven't?
    Unknown Knowns: What's so obvious I'd never write it down, but would recognize it if I saw it?
    Unknown Unknowns: What haven't I considered at all? What knowledge am I not aware of?"
  summary: |
    把任何问题的未知分成四象限：已知已知（你 prompt 里写的，你明确要的）、
    已知未知（你还没搞清楚但意识到没搞清楚——你知道该问什么）、
    未知已知（太明显不会写下、但看到就能认出的隐性偏好——"看到才知道"）、
    未知未知（完全没考虑过的事——你连问什么都不知道）。
    四分类的可迁移价值在于：不同类别的 unknowns 需要不同的发现策略——
    未知未知用 blind spot pass，未知已知用 prototype，已知未知用 interview。
    先分类，再选对应的发现模式，避免用错工具。
  tags: [mental-model, unknowns, classification, four-quadrant]

- id: f03
  title: Thought Partner 协作姿态
  type: mental-model
  source_chapter: Help Claude help you
  source_quote: |
    "The most important part of this process is to give Claude context about your starting point. For example, tell it where you are in your thought process; disclose your experience with the problem and codebase; and let it work with you like a thought partner."
  summary: |
    给 Claude 关于你"起点"的上下文：你在思考过程的哪个位置、对问题和 codebase 的经验、
    你知道什么不知道什么。这让 Claude 从"纯执行器"转为"思维伙伴"——
    它能根据你的位置选择最合适的协作方式（是教你、问你、还是直接做）。
    这是所有后续模式的前置条件：blind spot pass、interview、brainstorm 都依赖于
    Claude 知道你是谁、你在哪。不交代起点，Claude 只能按"行业默认用户"假设你。
  tags: [mental-model, collaboration, thought-partner, starting-context]

- id: f04
  title: 指令平衡框架（太具体 vs 太模糊）
  type: decision-framework
  source_chapter: Help Claude help you
  source_quote: |
    "If you are too specific, Claude will follow your instructions even when a pivot may be more appropriate. If you are too vague, Claude will often make choices and assumptions based on industry best practices that may not be a fit for your task. When you don't account for your unknowns, you fail both ways."
  summary: |
    给 agent 指令是在"太具体"和"太模糊"之间平衡的决策。
    太具体：Claude 死跟指令，即使该 pivot 也不 pivot——你锁死了路径。
    太模糊：Claude 按行业最佳实践做假设，可能不适合你的具体任务——你放弃了控制。
    不处理 unknowns 会两头失败：既不知道路径有障碍（该谨慎时莽撞），
    也不知道路径通畅但你希望 Claude 转向（该转向时直行）。
    决策信号：问自己"这个具体度是否留出了 pivot 空间？是否给了足够约束避免不合适假设？"
  tags: [decision-framework, instruction-balancing, calibration, pivot]

- id: f05
  title: Blind Spot Pass（盲点扫描）
  type: decision-framework
  source_chapter: Pre-implementation / Blind Spot Pass
  source_quote: |
    "When starting work, one of the most useful things you can do is understand your blind spots... you're likely to have a lot of unknown unknowns. You may not know what questions to ask, what good looks like, what historical work has been done, or what potholes to avoid. I like to use the literal words 'blind spot pass' and 'unknown unknowns.'"
  summary: |
    启动一项工作时（尤其在新 codebase 区域或不熟悉领域），先主动找"未知未知"。
    信号：你不知道该问什么、好的标准是什么、历史上做过什么、有哪些坑。
    做法：用字面词"blind spot pass"和"unknown unknowns"请 Claude 帮你找出并解释你的未知未知，
    同时给 Claude 关于你是谁、你知道什么的上下文。
    这是"你不知道自己不知道什么"时的专用入口——当你连问什么都不知道时，
    不要试图提问，而是让 agent 帮你发现该问什么。
  tags: [decision-framework, blind-spot, unknown-unknowns, kickoff]

- id: f06
  title: Prototype 针对未知已知
  type: reasoning-method
  source_chapter: Pre-implementation / Brainstorms and prototypes
  source_quote: |
    "When I'm working in an area with a lot of unknown knowns, involving criteria I only know to define when I see it, I like to ask Claude to brainstorm and prototype with me. It's extremely valuable to identify and verbalize unknown knowns early during prototyping, because finding them out during implementation can be (relatively) expensive."
  summary: |
    当涉及"未知已知"（看到才知道的隐性偏好，如视觉设计、布局感觉、交互手感）时，
    用 prototype 低成本试错。推理依据：在实现阶段才发现 unknown knowns 代价相对昂贵——
    功能或 spec 的小改动会导致代码实现的大幅不同，且 agent 回退之前的改动更难。
    做法：要几个不同方向的设计方案、用假数据 mock、只做单文件原型，
    让你"反应"而非"描述"——把隐性偏好在廉价阶段显性化。
  tags: [reasoning-method, prototype, unknown-knowns, low-cost-probe]

- id: f07
  title: Brainstorm 定 Scope
  type: reasoning-method
  source_chapter: Pre-implementation / Brainstorms and prototypes
  source_quote: |
    "I also start almost every coding session with an exploration or brainstorming phase. This helps me start with intent to define the project's scope. Claude often finds high-value approaches I would have missed, and sometimes misses the forest through the trees. Brainstorming prevents me from setting too narrow or too wide a scope."
  summary: |
    几乎每个 coding session 都先做探索/brainstorm 阶段，用"意图"来定义项目 scope。
    brainstorm 的双重校准价值：Claude 常找到你没想到的高价值方案（防止 scope 过窄），
    也可能只见树木不见森林（防止 scope 过宽被带偏）。
    做法：让 Claude 搜 codebase 并列出多个可干预点（从最便宜到最有野心），
    你选出哪些 resonate，以此校准 scope。
    这是"先发散再收敛"的推理——用 agent 的发散能力对抗你自己的认知窄化。
  tags: [reasoning-method, brainstorm, scope, diverge-converge]

- id: f08
  title: Interview 反向访谈
  type: decision-framework
  source_chapter: Pre-implementation / Interviews
  source_quote: |
    "Once I've done sufficient brainstorming, I likely still have unknowns. In this case, I ask Claude to interview me about any unknowns or ambiguities. When asking Claude to interview you, try and give it context about your problem to guide its questions. 'Interview me one question at a time about anything ambiguous, prioritize questions where my answer would change the architecture.'"
  summary: |
    brainstorm 之后仍有 unknowns 时，让 Claude 反过来访谈你。
    给 Claude 关于问题的上下文以引导它的提问方向。
    关键约束：一次只问一个问题；优先问"你的答案会改变架构"的问题。
    推理路径：你回答 Claude 提问的过程，就是被迫澄清自己 unknowns 的过程——
    Claude 的提问会触及你自己都没意识到的假设和空白。
    与 blind spot pass 的区别：blind spot pass 是让 Claude 直接告诉你 unknowns，
    interview 是让 Claude 通过提问逼你自己发现 unknowns。
  tags: [decision-framework, interview, unknowns, architecture, socratic]

- id: f09
  title: Reference 代替描述
  type: decision-framework
  source_chapter: Pre-implementation / References
  source_quote: |
    "Sometimes you can't describe what you want in detail... the best approach is a reference. While you can include diagrams, documentation or pictures, the absolute best reference is source code. If you have a library that implements something in a certain way or a design component you really like, just point Fable at the folder and tell it what to look for, even if it's in a different language."
  summary: |
    当你无法用语言详细描述想要什么（没有词汇，或太复杂描述耗时）时，用 reference 代替描述。
    reference 可以是图、文档、图片，但最佳 reference 是源码——
    指向一个实现了你想要行为的库或设计组件，告诉 Claude 找什么，即使不同语言。
    源码比截图提供更丰富的标记和结构细节。
    决策信号：当发现自己在费力描述某个行为/样式时，停止描述，转向"找一个已有实现指给 Claude 看"。
  tags: [decision-framework, reference, source-code, specification-by-example]

- id: f10
  title: Implementation Plan 聚焦易变部分
  type: decision-framework
  source_chapter: Pre-implementation / Implementation Plans
  source_quote: |
    "When I think I'm ready to implement, I tend to ask Claude to put together an implementation plan for me to review. The plan focuses on the parts that might be most likely to change such as data models, type interfaces, or UX flows. This allows Claude to surface things I might actually need to alter."
  summary: |
    准备实现时，让 Claude 出实现计划供你 review，但计划要聚焦"最可能变动"的部分：
    数据模型、类型接口、UX 流程。把机械重构埋在底部（你信任 Claude 的部分）。
    推理依据：让易变部分前置 review，能 surface 你实际需要改动的东西，
    在你投入实现前暴露 unknowns——这些是"改了会牵一发动全身"的决策点。
    这是"把 review 预算花在高杠杆处"的决策——机械部分不值得你 review，易变部分才值得。
  tags: [decision-framework, implementation-plan, volatile-parts, review-budget]

- id: f11
  title: Implementation Notes 记录偏离
  type: decision-framework
  source_chapter: During implementation / Implementation notes
  source_quote: |
    "no matter how much planning you do, there are always unknown unknowns lurking. The agent may find during its work that it needs to take a different tack due to an edge case it found in the code. I ask Claude Code to keep a temporary 'implementation-notes.md' (or .html) file where it keeps track of decisions it makes... 'If you hit an edge case that forces you to deviate from the plan, pick the conservative option, log it under Deviations, and keep going.'"
  summary: |
    无论规划多充分，实现中总有未知未知潜伏（agent 可能发现边界情况需要换方向）。
    做法：让 Claude Code 保留临时 implementation-notes.md，记录它做的决策。
    关键规则：遇到迫使偏离计划的边界情况时，选保守方案，记入"Deviations"部分，继续前进。
    这是"实现中纠偏 + 沉淀学习"的闭环——偏离不被隐瞒而是被记录，
    既保证当下不卡住，又为下次尝试留下可学习的决策轨迹。
  tags: [decision-framework, implementation-notes, deviation, learning-loop, conservative-default]

- id: f12
  title: Pitches and Explainers（交付侧理解加速）
  type: decision-framework
  source_chapter: Post implementation / Pitches and explainers
  source_quote: |
    "Building pitch and explainer artifacts in the final document helps:
    Accelerate understanding when reviewers start with the same unknowns you did;
    Accelerate approvals when experts want to see you accounted for the unknowns and common failure points they would have anticipated."
  summary: |
    交付物里内建 pitch 和 explainer 工件，服务两个目标：
    当评审者与你从同一起点（相同 unknowns）出发时加速理解——你替他们走了一遍发现 unknowns 的路；
    当专家想确认你已考虑他们预见的 unknowns 和常见失败点时加速审批——你主动展示了已处理。
    做法：把 prototype、spec、implementation notes 打包成单个文档，lead with demo GIF。
    推理：把"你的 unknowns 发现过程"变成"他人的理解起点"——你前置的探测工作同时服务交付。
  tags: [decision-framework, pitch, explainer, buy-in, review-acceleration]

- id: f13
  title: Quizzes 自我验证（merge 前置关卡）
  type: decision-framework
  source_chapter: Post implementation / Quizzes
  source_quote: |
    "After a long working session, Claude might have accomplished a lot more than I realized. Reading the code diffs can only give me a light understanding of what happened, since much of the behavior will depend on existing code paths. Asking Claude to quiz me about the change after giving me a bunch of context helps me understand what happens. I only merge after I pass the quiz perfectly."
  summary: |
    长 session 后 Claude 可能做了远超你理解的事，读 code diff 只能给浅层理解
    （很多行为依赖已有代码路径，diff 看不到）。
    做法：让 Claude 先给你 HTML 报告（含上下文、直觉、做了什么），底部附 quiz，
    你必须完美通过才 merge。
    推理：用反向测验确认你真的理解了变更——你能答对说明你掌握了，
    答不对说明还有 unknowns 没消除，不该 merge。
    这是一道"防止你 approve 自己不懂的代码"的自我关卡。
  tags: [decision-framework, quiz, verification, merge-gate, self-assessment]

- id: f14
  title: 三阶段迭代发现 unknowns
  type: mental-model
  source_chapter: 贯穿全文（开头点题 + 主体三阶段结构）
  source_quote: |
    "just planning ahead isn't always enough. You can find unknowns deep in implementation, or your unknowns may point you to the fact that you should actually be solving the problem in a different way altogether. I've found that working with Fable is an iterative process of discovering my unknowns before, during, and after implementation."
  summary: |
    与强 agent 协作是"在实现前/中/后迭代发现 unknowns"的过程，而非"规划一次然后执行"。
    关键洞察：仅提前规划不够——unknowns 会藏在实现深处，
    或指向"你其实应该换一种方式解决问题"（unknowns 可能否定问题本身）。
    三阶段对应不同发现策略：Pre（blind spot/brainstorm/interview/reference/plan）、
    During（implementation notes）、Post（pitch/quiz）。
    每个阶段发现的 unknowns 可能反指前面阶段需重做——这是迭代而非线性。
  tags: [mental-model, iterative, three-phases, unknowns, non-linear]

- id: f15
  title: 廉价探测推理（在变贵前发现 unknowns）
  type: reasoning-method
  source_chapter: Matching the Map and Territory
  source_quote: |
    "When a long-horizon task comes back wrong, it's likely you need to spend more time defining your unknowns or creating an implementation plan that allows for you and Claude to adapt through them. Every explainer, brainstorm, interview, prototype, and reference is a cheap way to find out what you didn't know before it gets expensive to fix."
  summary: |
    元推理：每个 explainer/brainstorm/interview/prototype/reference 都是
    "在变贵之前发现你不知道什么"的廉价方式。
    决策原则：当一项探测的代价比"到实现后期才发现同样 unknowns 的修复成本"低时，就值得做。
    这是把"发现 unknowns"从被动遭遇转为主动投资——
    用前置的小成本探测替换后置的大成本返工。
    成本不对称是核心：越晚发现的 unknown 修复越贵，越早发现的越便宜。
  tags: [reasoning-method, cheap-probe, cost-asymmetry, unknowns, insurance]

- id: f16
  title: 从已知起步，向 unknown 扩展
  type: reasoning-method
  source_chapter: How this comes together: launching Fable
  source_quote: |
    "So I started with what I did know. I knew that Claude could use code to edit videos and transcribe them, but I wasn't sure if it was accurate enough. I then asked Claude to explain to me how transcription like Whisper worked... I asked Claude to teach me about color grading to discover my unknowns."
  summary: |
    进入新领域时的推理路径：从你确实知道的起步（哪怕很少）->
    让 Claude 解释/教学以发现 unknowns -> 用 prototype 验证可能性 ->
    当发现"不知道 good 长什么样"时，转向让 Claude 教你该领域的判断标准，从而发现更深层 unknowns。
    关键：不要假装知道，而是用"已知"作为锚点，让 Claude 帮你向 unknown 系统扩展。
    这是 blind spot pass + prototype + interview 的综合应用循环——
    每一步发现的 unknown 决定下一步用哪个模式。
  tags: [reasoning-method, known-to-unknown, new-domain, learning-loop, anchor]

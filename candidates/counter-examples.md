# Counter-Example 候选 - 找出你不知道的

> 阶段 1 Counter-Example Extractor 产出。每条为作者明确警告的失败模式 / 作者承认的弯路 / 认知协作陷阱，或由 BOOK_OVERVIEW "3.批判"推导的陷阱（在 mechanism 中标注 [推导]）。
> source_quote 保留英文原文 (≤100 词)；其余字段中文。
> bound_to 引用 BOOK_OVERVIEW "可 skill 化的内容"中的正面 skill 名称。

---

- id: ce01
  title: 指令太具体导致该 pivot 时不 pivot
  type: counter-example
  source_chapter: Help Claude help you
  source_quote: |
    "If you are too specific, Claude will follow your instructions even when a pivot may be more appropriate."
  failure_mode: |
    用户把指令写得过于具体详尽，Claude 会机械执行哪怕现实已经表明该换方向；它不会主动偏离你明示的指令去 pivot。
  mechanism: |
    过度具体的指令把"地图"画得太死，压缩了 Claude 在遇到"疆域"不符时自主判断的空间。Claude 倾向于尊重明示意图，当指令与最优路径冲突时它选择遵守指令而非 pivot。作者将此列为指令平衡的一头失败。
  warning_signs:
    - 指令里大量步骤级细节 ("先做 A 再做 B 然后做 C") 而非目标级描述
    - 实现中途发现前提假设错了，但 Claude 仍沿原指令推进
    - 用户自己开始怀疑方向，但 agent 仍在忠实地"对齐"
  bound_to:
    - "指令平衡"
    - "Implementation Plan"
    - "Blind Spot Pass"
  tags: [counter-example, over-specification, pivot, instruction-balance]

- id: ce02
  title: 指令太模糊导致 Claude 按行业最佳实践做不合适假设
  type: counter-example
  source_chapter: Help Claude help you
  source_quote: |
    "If you are too vague, Claude will often make choices and assumptions based on industry best practices that may not be a fit for your task."
  failure_mode: |
    指令过粗时，Claude 会用"行业最佳实践"填充空白，但这些默认假设可能根本不符合你的实际任务、codebase 约定或审美偏好。
  mechanism: |
    模糊指令留下大量 unknowns，Claude 必须基于"行业最常见做法"做最佳猜测。最佳实践是统计意义上的默认，不是你情境的最优解。作者特别点出 "may not be a fit"--风险在于这些假设是隐性的，用户未必能察觉 Claude 已经替自己做了不合适的选择。
  warning_signs:
    - Claude 产出了"看起来很标准但你没要"的架构/库/模式
    - 指令只有目标没有约束 (没有"不要用 X"、"必须兼容 Y")
    - 你读到结果时频繁想"我不是这个意思"
  bound_to:
    - "指令平衡"
    - "References"
    - "Interviews"
  tags: [counter-example, under-specification, best-practice-default, instruction-balance]

- id: ce03
  title: 不处理 unknowns 会两头失败
  type: counter-example
  source_chapter: Help Claude help you
  source_quote: |
    "When you don't account for your unknowns, you fail both ways. You don't know when the path will be filled with obstacles, and you don't know when the path will be clear, but you still want Claude to veer."
  failure_mode: |
    不主动盘点 unknowns 时会双盲失败：既不知道前方有障碍 (该谨慎时盲冲)，也不知道前方通畅但你本该让 Claude 转向 (该 pivot 时没给转向信号)。
  mechanism: |
    unknowns 的危害是双向的：障碍型 unknown 让你在该慢时快，机会型 unknown 让你在该转时直。作者强调"fail both ways"是为了反驳"unknowns 只是漏了些细节"的天真看法--不处理 unknowns 等于把方向盘交给了 Claude 的猜测。
  warning_signs:
    - 任务结果"做完了但不是想要的"，且说不清是哪里偏离
    - 既出现意外报错 (障碍没预见)，又出现"其实换个做法更好"的事后懊悔
    - 反复在同一个任务上返工
  bound_to:
    - "unknowns 四分类"
    - "Blind Spot Pass"
    - "指令平衡"
  tags: [counter-example, unknowns, bidirectional-failure, instruction-balance]

- id: ce04
  title: 仅靠提前规划不够，unknowns 藏在实现深处或指向应换解题方式
  type: counter-example
  source_chapter: 开头 (map-territory)
  source_quote: |
    "Importantly, just planning ahead isn't always enough. You can find unknowns deep in implementation, or your unknowns may point you to the fact that you should actually be solving the problem in a different way altogether."
  failure_mode: |
    把"做好计划"当作终点，会漏掉两类 unknowns：(1) 实现深处才暴露的 unknowns；(2) 指向你"选错了问题"的 unknowns。后者尤其致命--你不是解错了，而是根本不该解这个问题。
  mechanism: |
    规划只能覆盖"已知要规划的"，而 unknowns 的本质就是规划时不在视野内。作者用这条警告反对"plan-then-execute"的一次性心态，主张迭代发现。第二类 unknown 尤其反直觉：发现 unknown 不仅修正路径，还可能推翻问题本身。
  warning_signs:
    - 计划很完美但实现到一半频繁卡壳
    - 实现过程中发现"其实这个问题该用完全不同的范式"
    - 把返工全归因于"计划不够细"而不是"计划这件事本身不够"
  bound_to:
    - "Implementation Plan"
    - "Implementation Notes"
    - "Blind Spot Pass"
  tags: [counter-example, planning-fallacy, problem-reframing, iteration]

- id: ce05
  title: Claude 头脑风暴时"只见树木不见森林"
  type: counter-example
  source_chapter: Brainstorms and prototypes
  source_quote: |
    "Claude often finds high-value approaches I would have missed, and sometimes misses the forest through the trees."
  failure_mode: |
    即使在 brainstorm 阶段，Claude 也可能陷入局部细节而漏掉全局方向；不能默认 brainstorm 产出就是全面的。
  mechanism: |
    作者承认 Claude 的 brainstorm 不是银弹：它能找到用户会漏的高价值思路，但也会反过来漏掉用户觉得显然的大方向。这是"把 brainstorm 当一次性全面扫描"的陷阱--brainstorm 是辅助，不是全面发现 unknowns 的保证。
  warning_signs:
    - brainstorm 产出的方向都很"巧"但都没击中你心里的核心问题
    - 多轮 brainstorm 仍反复在同一类思路上打转
    - 你感觉"它说的都对但都不是我要的"
  bound_to:
    - "Brainstorms & Prototypes"
    - "Blind Spot Pass"
  tags: [counter-example, brainstorm, local-optima, forest-vs-trees]

- id: ce06
  title: 在实现阶段才发现 unknown knowns 较昂贵
  type: counter-example
  source_chapter: Brainstorms and prototypes
  source_quote: |
    "It's extremely valuable to identify and verbalize unknown knowns early during prototyping, because finding them out during implementation can be (relatively) expensive. Small changes in a feature or spec can cause drastically different implementations in code, and it can be more difficult for your agent to revert previous changes."
  failure_mode: |
    把"看到才知道"的隐性偏好 (unknown knowns) 留到实现阶段才暴露，会触发大幅重写；spec 的小改动在代码层放大成完全不同的实现，且 agent 回退已有改动困难。
  mechanism: |
    unknown knowns 的危险在于它们不在 spec 里，所以早期不会触发澄清。一旦代码已基于错误假设写出，"加个按钮"这种小变更可能意味着数据流、状态管理、路由全要重做。agent 回退成本高是因为它倾向在已有结构上叠加而非推倒重来。
  warning_signs:
    - 实现到一半才说"其实我希望它是 X 那样的"
    - 一个小调整引发了远超预期的代码改动
    - agent 反复 patch 同一处但始终不满意
  bound_to:
    - "Brainstorms & Prototypes"
    - "References"
    - "Implementation Plan"
  tags: [counter-example, unknown-knowns, late-discovery, revert-cost]

- id: ce07
  title: 不知道"good"长什么样时让 Claude 出变体是弯路
  type: counter-example
  source_chapter: How this comes together: launching Fable
  source_quote: |
    "My first pass attempt was to try and get Claude to do a few variations to pick, but I realized that I didn't know what 'good' looked like when it came to color grading. So instead, I asked Claude to teach me about color grading to discover my unknowns."
  failure_mode: |
    当你连"好"的判断标准都没有时，直接让 Claude 出几个变体让你挑是无效的--你没有评判能力，挑选就是瞎选。作者承认这是自己在 Fable 视频 color grading 上的弯路。
  mechanism: |
    "出变体让我挑"的隐含假设是"我能识别好的那个"。但当整个领域对你都是 unknown unknowns 时，这个假设不成立。作者的纠正是先把 Claude 当老师 (teach me) 建立"好"的判断坐标，再回到产出。这是从"产出导向"切换到"学习导向"的典型纠偏。
  warning_signs:
    - 面对多个变体说不出"为什么选这个"只能凭感觉
    - 反复让 Claude "再出几个"却始终不满意
    - 对领域的词汇都说不清 (如不知道 color grading 是什么)
  bound_to:
    - "Brainstorms & Prototypes"
    - "Blind Spot Pass"
    - "References"
  tags: [counter-example, no-taste-anchor, variation-trap, learn-before-produce, author-admitted]

- id: ce08
  title: 读 code diffs 只能给浅层理解
  type: counter-example
  source_chapter: Quizzes
  source_quote: |
    "Reading the code diffs can only give me a light understanding of what happened, since much of the behavior will depend on existing code paths."
  failure_mode: |
    长任务结束后只看 diff 来确认"做了什么"是错觉式理解：diff 显示了改动，但改动的行为意义依赖既有代码路径，diff 本身不呈现这些上下文。
  mechanism: |
    diff 是地图，行为是疆域。diff 让你看到"加了什么/改了什么"，但"为什么这样改会产出这个行为"需要既有代码路径的知识。作者因此才需要 quiz 模式--逼 Claude 把行为级因果讲清楚并考你，否则你会误以为"看懂 diff = 理解了改动"。
  warning_signs:
    - 看完 diff 觉得"懂了"但说不出这次改动会在哪些场景触发副作用
    - review 时只能评价代码风格而非行为正确性
    - 合并后线上出 bug 才发现 diff 里早有伏笔
  bound_to:
    - "Quizzes"
    - "Pitches & Explainers"
    - "Implementation Notes"
  tags: [counter-example, diff-illusion, shallow-understanding, map-territory]

- id: ce09
  title: 再怎么规划也有 unknown unknowns 潜伏，edge case 会迫使改道
  type: counter-example
  source_chapter: Implementation notes
  source_quote: |
    "But the truth is that no matter how much planning you do, there are always unknown unknowns lurking. The agent may find during its work that it needs to take a different tack due to an edge case it found in the code."
  failure_mode: |
    相信"计划做透了就不会有意外"是陷阱：实现中 agent 仍会遇到 code 里的 edge case 被迫偏离计划。若没有机制记录这些偏离，下一次迭代会重蹈覆辙。
  mechanism: |
    unknown unknowns 的定义就是规划阶段不可见。作者用"the truth is...lurking"强调这不是偶发而是必然。这也是 Implementation Notes 模式存在的理由--不是消灭意外，而是把意外的处理记录成可学习的资产。没有这个机制，每次迭代都从零开始踩同样的坑。
  warning_signs:
    - 计划被视为"执行脚本"而非"可偏离的假设"
    - agent 偏离计划后没有留下任何记录
    - 同一类 edge case 在不同任务里反复出现却从未被沉淀
  bound_to:
    - "Implementation Plan"
    - "Implementation Notes"
    - "unknowns 四分类"
  tags: [counter-example, unknown-unknowns, edge-case, lurking, planning-fallacy]

- id: ce10
  title: 长任务结果出错往往因 unknowns 没定义够
  type: counter-example
  source_chapter: Matching the Map and Territory
  source_quote: |
    "When a long-horizon task comes back wrong, it's likely you need to spend more time defining your unknowns or creating an implementation plan that allows for you and Claude to adapt through them."
  failure_mode: |
    长任务回来错了，本能归因是"模型不行"或"指令不清"，但作者指出真正常见的原因是 unknowns 定义不够或计划没留适应空间。
  mechanism: |
    长任务放大 unknowns：任务越长，沿途需要 Claude 猜测的决策点越多，每个猜测都可能累积偏差。出错时若只修表面 (改 prompt 措辞) 而不补 unknowns 盘点，下次同类任务还会错。作者把"长任务出错"当作信号--该回到 unknowns 定义而非在 prompt 上打补丁。
  warning_signs:
    - 反复微调 prompt 但长任务质量不提升
    - 出错后归因到"模型能力"而非"我留给它的 unknowns"
    - 计划是线性脚本而非"允许中途适应"的结构
  bound_to:
    - "Implementation Plan"
    - "Blind Spot Pass"
    - "unknowns 四分类"
  tags: [counter-example, long-horizon, attribution-error, unknowns-definition]

- id: ce11
  title: 把 Claude 当纯执行器而非 thought partner
  type: counter-example
  source_chapter: Help Claude help you
  source_quote: |
    "The most important part of this process is to give Claude context about your starting point. For example, tell it where you are in your thought process; disclose your experience with the problem and codebase; and let it work with you like a thought partner."
  failure_mode: |
    只给 Claude 任务不给起点上下文 (你在思考过程的哪一步、对问题和 codebase 的经验)，等于把它当纯执行器；它无法针对性帮你发现 unknowns，只能按通用模式回应。
  mechanism: |
    作者把"给起点上下文"称为"最重要的一步"。没有这个上下文，Claude 不知道你是新手还是专家、是探索期还是收尾期，于是无法判断哪些 unknowns 对你重要、该用哪种语气协作。thought partner 关系姿态的前提是 Claude 知道你的起点，否则它默认按"通用用户"对待。
  warning_signs:
    - Claude 的回应太基础 (你觉得被当新手) 或太跳步 (它假设你已懂)
    - 你从未在 prompt 里提过自己对 codebase / 问题的熟悉度
    - 协作感觉是"我下指令-它执行"而非"一起想"
  bound_to:
    - "给 Claude 起点上下文 (thought partner)"
    - "Blind Spot Pass"
    - "Interviews"
  tags: [counter-example, executor-stance, missing-context, thought-partner]

- id: ce12
  title: 不做头脑风暴导致 scope 过窄或过宽
  type: counter-example
  source_chapter: Brainstorms and prototypes
  source_quote: |
    "I also start almost every coding session with an exploration or brainstorming phase. This helps me start with intent to define the project's scope...Brainstorming prevents me from setting too narrow or too wide a scope."
  failure_mode: |
    跳过 brainstorm 直接开干，会设定过窄 (漏掉高价值相邻可能) 或过宽 (摊子铺太大) 的 scope；作者承认自己几乎每个 session 都需要 brainstorm 来校准 scope。
  mechanism: |
    scope 的合适度本身是一个 unknown known--你不 brainstorm 就不知道还有哪些相邻方向值得纳入或排除。过窄会错过 Claude 能找到的高价值思路，过宽会让 agent 在太多方向上稀释精力。作者用"几乎每次都做"强调这不是可选步骤。
  warning_signs:
    - 任务做到一半发现"其实该把 X 也一起做"或"做这么大干嘛"
    - 从不与 Claude 探索相邻可能，直接锁定一个方向
    - scope 是你单方面拍板的，未经 Claude 校验
  bound_to:
    - "Brainstorms & Prototypes"
    - "Implementation Plan"
  tags: [counter-example, scope-creep, scope-too-narrow, brainstorm-skip]

- id: ce13
  title: blind spot pass 对无法判断输出质量的用户失效
  type: counter-example
  source_chapter: Blind Spot Pass
  source_quote: |
    "I like to use the literal words 'blind spot pass' and 'unknown unknowns.' Giving it context on who you are and what you know is usually important for Claude to understand the best way to start collaborating with you."
  failure_mode: |
    [推导] blind spot pass 假设用户能判断 Claude 找出的 unknowns 是否合理全面。对领域完全外行的新手，Claude 可能给出一份看似全面却有遗漏/误导的 unknowns 清单，用户却无法识别，反而产生"unknowns 已被全面发现"的虚假安全感。
  mechanism: |
    [推导] 来自 BOOK_OVERVIEW 批判："假设用户有能力把 unknowns 语言化...但新手连'unknown unknowns 存在'都不知道"。blind spot pass 的有效性依赖用户的元判断能力；当用户对领域零基础时，Claude 的输出无校验锚点，模式退化为"用一份清单替换另一份盲区"。
  warning_signs:
    - 拿到 blind spot pass 结果后只能说"看起来挺全"而非具体评价
    - 不会追问 Claude "你还可能漏了什么"
    - 把 Claude 的清单当作 ground truth 而非待验证假设
  bound_to:
    - "Blind Spot Pass"
    - "给 Claude 起点上下文 (thought partner)"
  tags: [counter-example, derived, novice-failure, quality-judgment, blind-spot-pass]

- id: ce14
  title: Claude 用看似合理却错误的信息填补制造"unknowns 已全面发现"假象
  type: counter-example
  source_chapter: Help Claude help you
  source_quote: |
    "It can search through your codebase and the internet extremely quickly, and it knows much more about the average topic than you. It can also iterate from failure faster."
  failure_mode: |
    [推导] Claude 能快速搜 codebase 和互联网、博学自信地输出，这会让用户高估其发现 unknowns 的可靠性。实际上 Claude 自身有盲区，可能用看似合理却错误的信息填补，让用户误以为 unknowns 已被全面发现而停止追问。
  mechanism: |
    [推导] 来自 BOOK_OVERVIEW 批判："Claude 自身有盲区，可能用看似合理却错误的信息填补"。流畅自信的表达 ≠ 正确，速度快 ≠ 全面。用户把 Claude 的"博学"误读为"全知"，就会在错误的时机停止盘点 unknowns。这是把"工具的自信"当成"结论的可靠性"的认知陷阱。
  warning_signs:
    - Claude 给出一份 unknowns 清单后你就不再追问
    - 清单里没有一条"我不确定"或"需要你核实"的标注
    - 你无法区分哪些是 Claude 检索到的、哪些是它推测的
  bound_to:
    - "Blind Spot Pass"
    - "References"
    - "Quizzes"
  tags: [counter-example, derived, hallucination-confidence, false-completeness, unknowns-discovery]

- id: ce15
  title: prototype 保真度不够时仍会漏 unknown knowns
  type: counter-example
  source_chapter: Brainstorms and prototypes
  source_quote: |
    "It's extremely valuable to identify and verbalize unknown knowns early during prototyping, because finding them out during implementation can be (relatively) expensive."
  failure_mode: |
    [推导] prototype 是为廉价暴露 unknown knowns，但保真度不够时，那些"看到真东西才暴露"的隐性偏好仍会漏。低 fidelity 的 mock 触发不了真实使用感受，unknown knowns 推迟到真实现场才暴露，prototyping 的"廉价"优势被抵消。
  mechanism: |
    [推导] 来自 BOOK_OVERVIEW 批判："prototype 保真度不够时仍会漏"。unknown knowns 的定义是"看到才知道"，但"看到"依赖足够高的保真度。HTML 静态 mock 看不出现实数据量下的卡顿，fake data 看不出真实数据分布的边界情况。保真度与成本正相关，作者没有展开这条权衡曲线。
  warning_signs:
    - prototype 看着挺好但接真实数据后大量返工
    - mock 用的都是"开心路径"数据，没覆盖边界
    - 把 prototype 当决定性验证而非"还需真实验证"的中间态
  bound_to:
    - "Brainstorms & Prototypes"
    - "References"
    - "Implementation Plan"
  tags: [counter-example, derived, fidelity-gap, unknown-knowns, prototype-limit]

- id: ce16
  title: 每个 pattern 都消耗 token 和时间，对预算受限用户"cheap"未必成立
  type: counter-example
  source_chapter: Matching the Map and Territory
  source_quote: |
    "Every explainer, brainstorm, interview, prototype, and reference is a cheap way to find out what you didn't know before it gets expensive to fix."
  failure_mode: |
    [推导] 作者称这些 pattern 为 "cheap way"，但每个 brainstorm/interview/prototype/reference 都消耗 token、时间和注意力。对预算受限用户或简单任务，全套 pattern 的叠加成本可能超过"直接做错再改"的成本，"cheap"是相对的。
  mechanism: |
    [推导] 来自 BOOK_OVERVIEW 批判："每个 brainstorm/interview/prototype 都消耗 token 和时间，对预算受限用户'cheap way'未必成立"。作者用"cheap vs expensive to fix"的二分法论证 pattern 的价值，但忽略了第三种情况：任务足够简单或预算足够紧时，不做 pattern 反而更经济。pattern 是保险，保险对低风险场景是浪费。
  warning_signs:
    - 对 1 小时的小任务也走全套 blind spot pass + interview + plan
    - 从不评估"这个任务值得多少 pattern"
    - token 账单在涨但任务复杂度并不匹配
  bound_to:
    - "Blind Spot Pass"
    - "Brainstorms & Prototypes"
    - "Interviews"
    - "Implementation Plan"
    - "Pitches & Explainers"
    - "Quizzes"
  tags: [counter-example, derived, cost-benefit, over-process, budget-constraint]

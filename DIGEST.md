# 找出你不知道的 - 精华 (DIGEST)

> 本文由 cangjie-skill 蒸馏生成，只呈现**通过三重验证**的方法论 - 不是全书摘要，是筛过水分的精华。
> 想深入某个方法论时，点小节末尾的 skill 链接；想看全貌，读 [INDEX.md](./INDEX.md)。
> 作者: Thariq Shihipar (Anthropic) | 2026-07-06 | 全文约 5500 字, 预计阅读 11 分钟

## 这本书在讲什么

Thariq Shihipar 是 Anthropic 的技术人员。这篇博客的起因是一个切身体验：用了 Claude Fable 之后，他第一次感到"工作质量的瓶颈不在模型，而在我自己澄清未知（unknowns）的能力"。模型越强，能替你猜测的决策点越多；但你没说清的那些"不知道"，也就越多地被它用"最佳猜测"填掉，最后产物偏离你要的东西。

作者借用地图与疆域的隐喻：你给 Claude 的 prompts、skills、context 是"地图"；codebase、真实世界、实际约束是"疆域"。两者之差就是 unknowns--每当 agent 遇到这个差距，就必须基于"最佳猜测"做决策。答案不是"把指令写得更清楚"，而是一套在实现**之前、之中、之后**系统发现并消化 unknowns 的模式集。核心论断：减少和规划 unknowns 就是 agentic coding 的核心技能，可习得；即便顶尖 agentic coder 也假设 unknowns 存在。下面按书骨架展开：四分类 -> 协作姿态与指令平衡 -> Pre / During / Post 三阶段九模式 -> Fable 案例收束。地图-疆域隐喻是底层模型，三阶段是组织结构，作为背景贯穿不单列。

---

## 四分类：给"不知道"分类，才能选对工具

**它解决什么问题**：面对新任务，你有一团模糊的"不太确定"，说不清是哪一种、该用什么方式消除。

**核心逻辑**：作者把未知按"可表述性 × 意识性"二维划分成四象限。Known Knowns 是已写进 prompt 的部分（判据是"已表达"不是"你知道"）；Known Unknowns 是问题已成形能表述、只是答案未定；Unknown Knowns 是"太明显不会写下、但看到实物就能认出"的隐性偏好--典型如视觉品味，靠冥想发现不了；Unknown Unknowns 是完全没考虑过的事，作者特别强调它包含"不知道好的标准是什么"，不只扫描风险坑，还扫描"好的可能性"盲区。分类的价值在每类绑定不同发现策略：UU -> blind spot pass，UK -> prototype，KU -> reverse interview。先分类，再选对应模式。

**书中的用法**：作者观察 Boris、Jarred 等专家 prompt 时"对想要的东西了如指掌"，但关键补充是--他们仍假设 unknowns 存在。四分类帮说明：unknowns 的多少是相对的，处理 unknowns 的意识是绝对的。它也是全文九模式的导航入口。

**什么时候会失效**：对纯信息查询、极简单或预算极紧任务是额外开销；对领域完全外行的新手，连"UU 存在"都不知道，分类本身就需要元认知能力。

-> 深入：[`unknowns-tetrachotomy`](./unknowns-tetrachotomy/SKILL.md)

---

## 协作的姿态：给起点上下文，当 thought partner

**它解决什么问题**：Claude 不知道你是谁、在思考过程的哪一步、对 codebase 多熟，只能按"行业默认用户"对待你。

**核心逻辑**：作者把"给 Claude 你的起点上下文"称为整个过程中"最重要的一步"，优先于具体指令。三要素：(1) 你在思考过程的哪个位置；(2) 你对问题和 codebase 的经验程度；(3) 让 Claude 以 thought partner 而非纯执行器的姿态协作。这不是"附上背景资料"，而是主动暴露"我是谁、我知道什么、我卡在哪"。没有它，blind spot pass、interview、brainstorm 全都会退化成按通用模式回应。这是反直觉排序--多数人以为具体指令才最重要。

**书中的用法**：Fable 视频案例中，作者作为非视频专家没有直接下达完整指令，而是"从已知起步"--先交代自己确实知道的事，再逐项暴露不确定的部分，让 Claude 当 thought partner 向 unknown 系统扩展。

**什么时候会失效**：已有充分上下文的延续 session 里重复交代是噪音；纯信息查询或明确的一次性执行任务，执行器姿态足够。

-> 深入：[`starting-point-context`](./starting-point-context/SKILL.md)

---

## 指令的平衡：太具体与太模糊的两头失败

**它解决什么问题**：Claude 产出"做完了但不是想要的"，你说不清是没写清楚还是写得太死。

**核心逻辑**：太具体，Claude 就机械执行--即便疆域已表明该换方向，它也不 pivot，因为明示意图压过了自主判断。太模糊，Claude 就用"行业最佳实践"填补空白--这些统计默认值未必贴合你的任务，且假设是隐性的，你未必察觉它已替你做了选择。关键论断：不主动盘点 unknowns 会**两头失败**--障碍型 unknown 让你在该慢时盲冲，机会型 unknown 让你在该转时直行却没给转向信号。两种失败方向相反，不能靠"多给"或"少给"单边解决，必须先识别属于哪一头再针对性校准。

**书中的用法**：反衬案例是 Boris/Jarred--他们的指令很具体却不犯"太具体"的错，因为具体度建立在已消除大量 unknowns 的基础上。新手直接模仿专家的具体指令而不先盘点 unknowns，反而会触发"该 pivot 不 pivot"。

**什么时候会失效**：方向已明确且无 pivot 可能的机械执行，"太具体"反而是优势；问题根源是"Claude 不知道你是谁"（方向性偏离）时，该先用起点上下文。

-> 深入：[`instruction-calibration`](./instruction-calibration/SKILL.md)

---

## 实现之前：探测与暴露 unknowns

Pre-implementation 占了九个模式中的六个，是全书主体--因为"在变贵之前发现 unknowns"是整套方法论的收束论点。三阶段本身是组织结构而非独立方法论，这里按模式逐个展开。

### Blind Spot Pass（盲点扫描）

**它解决什么问题**：启动新工作时，你连"该问什么问题"都不知道--这是 Unknown Unknowns 的领地。

**核心逻辑**：当你连问什么都不知道时，不要试图自己提问，而是让 agent 帮你发现该问什么。作者命名了一个专用 prompt 模式：用字面词"blind spot pass"和"unknown unknowns"触发（经过验证的触发短语），同时必须配套"你是谁、你知道什么"的起点上下文。扫描范围是双向的：既找风险坑，也找"好的可能性"盲区（你不知道某事能做多好、好的标准是什么）。后者是常识容易漏的--blind spot pass 不只是风险盘点，还是可能性探测。

**书中的用法**：Fable 视频偏暗沉，作者知道这属于 color grading 问题但不真正懂--连"好的标准"是什么都不知道。第一次尝试是让 Claude 出几个变体让他挑，但他立刻意识到自己不知道"good"长什么样，挑不出来。于是切换策略，改为让 Claude 教他 color grading，主动暴露 unknowns--从"产出导向"切换到"学习导向"的典型纠偏。

**什么时候会失效**：你已能明确表述问题（那是 KU，用 reverse-interview）；任务简单或你已深度熟悉；你无法判断 Claude 输出质量时会退化为"用一份清单替换另一份盲区"。

-> 深入：[`blind-spot-pass`](./blind-spot-pass/SKILL.md)

### Brainstorm 定 Scope

**它解决什么问题**：需求可大可小、方向不止一个，你担心自己思路太窄或太宽。

**核心逻辑**：brainstorm 不是通用发散讨论，而是用"意图（intent）"来定义项目 scope 的特定手法。作者几乎每个 coding session 都以 brainstorm 起步--这是默认动作。核心价值在于**双向校准**：让 Claude 摸 codebase 并列出从最便宜到最有野心的干预点，你选出哪些 resonate。Claude 能找到你没想到的高价值方向（防过窄），但也会"见树不见林"（防过宽被带偏）。用 agent 的发散能力对抗你的认知窄化，同时用你的判断力对抗 agent 的局部最优。

**书中的用法**：作者自述"几乎每个 coding session 都先 brainstorm"，用 intent 校准 scope，同时警惕 Claude 的双向偏差。这是常态化开场动作，非一次性事件。

**什么时候会失效**：已有明确 spec 的纯执行任务；预算极紧的简单小任务（"cheap"未必成立）。

-> 深入：[`brainstorm-scope`](./brainstorm-scope/SKILL.md)

### Prototype 针对未知已知

**它解决什么问题**：做 UI 或交互时你知道想要"某种感觉"但说不出来--这是 Unknown Knowns，"看到才知道"的隐性偏好。

**核心逻辑**：核心是一条成本曲线：prototype 阶段是廉价发现窗口，过了窗口成本陡升。spec 的小改动（"加个按钮"）在代码层会放大成完全不同的实现--数据流、状态管理、路由可能全要重做；而 agent 回退已有改动困难，它倾向在已有结构上叠加而非推倒重来。做法不是做单一原型看效果，而是要多个 wildly different 方向的 prototype，用 fake data、单文件、可抛弃的方式，逼你对每个方案产生"反应"--喜欢什么、不喜欢什么、为什么。你"反应"的过程就是隐性偏好显化的过程，把"看到才知道"变成能写入 spec 的明确标准。

**书中的用法**：作者想要 Fable 视频中"UI 与所说文字同步"的效果但不确定技术上是否可行，让 Claude 用 Remotion + 转录文本先做一个 prototype 视频验证可行性，低成本确认了技术路径可行。

**什么时候会失效**：能明确描述的需求直接写 spec；完全陌生的领域（那是 UU，做 prototype 也选不出来，应先让 Claude 教你建立判断坐标系）；保真度不够时仍会漏。

-> 深入：[`prototype-unknown-knowns`](./prototype-unknown-knowns/SKILL.md)

### Interview 反向访谈

**它解决什么问题**：brainstorm 之后你仍残留 unknowns，隐约觉得需求有漏洞但说不清在哪--这些是 Known Unknowns，问题已成形只是答案未定。

**核心逻辑**：把提问方向反转--不是你问 Claude，而是 Claude 问你。这是 interview 术语的核心，与常识中"面试"的方向相反。三个操作约束：(1) 一次只问一个问题，避免批量抛出让你无法深入；(2) 优先问"你的答案会改变架构"的高杠杆问题；(3) 你需先给 Claude 关于问题的上下文以引导提问方向。机制：你回答 Claude 提问的过程，就是被迫澄清自己 unknowns 的过程--它的提问会触及你自己都没意识到的假设和空白。

**书中的用法**：作者给出明确的 example prompt--"Interview me one question at a time about anything ambiguous, prioritize questions where my answer would change the architecture"。值得注意的是，interview 是九模式中唯一没有作者亲自案例直接佐证的。

**什么时候会失效**：你连问什么都不知道（那是 UU，用 blind-spot-pass）；看到才知道的隐性偏好（UK 需实物触发）；实现后确认理解（那是 quiz）。

-> 深入：[`reverse-interview`](./reverse-interview/SKILL.md)

### Reference 代替描述

**它解决什么问题**：你想要某个库/组件的交互效果，但费力用语言描述始终词不达意--"我知道要什么但说不出来"。

**核心逻辑**：当你发现自己在费力描述某个行为、样式或交互效果却始终词不达意时，停止描述，转向用一个现成实现作为参考指给 Claude 看。核心优先级：源码 > 截图/图 > 文档--源码携带最丰富的 markup 和结构细节。操作极简：指向一个已实现你想要行为的库或组件所在的文件夹，告诉 Claude 要找什么，即使源码是不同语言（如 Rust crate 的语义可让 Claude 在 TypeScript 中重实现）。关键不在"附上资料"，而在"描述失败时切换为指向现成物"这个动作本身。

**书中的用法**：作者建议的典型用法是 Rust -> TypeScript 移植--想要某个 Rust crate 的交互效果但描述不出细节，就指向源码文件夹让 Claude 直接读，即使语言不同。这是作者建议的示意用法，非已验证的亲自实践。

**什么时候会失效**：能用一句话说清的简单需求；没有任何现成实现可指（用 prototype 造新物或 interview 问你）；需求方向未定（先用 brainstorm）。

-> 深入：[`reference-over-description`](./reference-over-description/SKILL.md)

### Implementation Plan 聚焦易变

**它解决什么问题**：准备实现了，Claude 给了一份很长的计划，你不知道该重点 review 哪部分。

**核心逻辑**：让 Claude 出 implementation plan，但计划的结构不是按执行步骤排序，而是按**变动可能性**排序：data model 变更、type interface、UX flow 等"改了牵一发动全身"的易变决策前置（lead with），机械重构埋底部（bury at bottom）。计划的用途不是指导执行，而是 surfacing decisions to tweak--让你看到可能需要调整的决策点，在投入实现前暴露 unknowns。机械部分你信任 Claude 不需要 review；review 预算花在易变部分。plan 审查满意后，开新 session 把 planning artifacts 传入，给 Claude 干净上下文进入实现。

**书中的用法**：作者自述习惯先让 Claude 出 plan 供 review，配套 example prompt："lead with the decisions I'm most likely to tweak... Bury the mechanical refactoring at the bottom, I trust you on that part."

**什么时候会失效**：仍在发散探索阶段（scope 未定时出 plan 过早）；纯机械任务无易变决策点；任务足够简单。

-> 深入：[`implementation-plan-volatile-first`](./implementation-plan-volatile-first/SKILL.md)

---

## 实现之中：给意外一个可控的协议

### Implementation Notes 记录偏离

**它解决什么问题**：实现中 agent 遇到 plan 没覆盖的 edge case 被迫偏离--若无机制记录，下一次迭代会重蹈覆辙。

**核心逻辑**：无论 plan 做得多充分，实现中总有 unknown unknowns 潜伏。核心是三步协议：**选保守选项 -> 记入 Deviations -> 继续前进**。"保守"指选风险更小、更可逆、副作用更可控的方案，而非信息不足下无法确认的"最优"。"记 Deviations"不是事后总结，而是实现中即时留痕：偏离了什么、为什么、选了什么、可能有什么影响。"继续"意味着不因局部偏离而阻塞整体推进--但这是 learning loop 的一环：本次的 Deviations 是下次 attempt 的输入。本质是不试图消灭意外（不可能），而是给意外一个可控的应对协议。

> "no matter how much planning you do, there are always unknown unknowns lurking. ... If you hit an edge case that forces you to deviate from the plan, pick the conservative option, log it under Deviations, and keep going."
> - Thariq Shihipar, Implementation notes

**书中的用法**：作者要求 Claude Code 维护临时 implementation-notes.md，遇到迫使偏离的 edge case 时选保守选项、在"Deviations"下记录、然后继续。每次迭代的 Deviations 成为下一次 plan 的输入，逐步把 unknown unknowns 转化为已知风险。

**什么时候会失效**：pre 阶段规划时（不存在偏离）；post 阶段验证理解时（用 quiz）；已知风险的常规处理（plan 已覆盖的不算偏离）；极简一次性任务。

-> 深入：[`implementation-notes-deviation`](./implementation-notes-deviation/SKILL.md)

---

## 实现之后：让别人理解，让自己确认

Post 阶段两个模式服务对象相反：pitch/explainer 帮**别人**理解，quiz 考**自己**理解。

### Pitches & Explainers（交付侧理解加速）

**它解决什么问题**：功能做完了要交评审，评审反复打回问"为什么这样做""有没有考虑过 X 情况"，审批卡住。

**核心逻辑**：交付时不只交产物，还要在最终文档里内嵌 pitch 和 explainer 两个工件。第一是加速理解：评审者一开始和你有同样的 unknowns，你把自己发现 unknowns 的过程复用为解释素材，替他们走了一遍发现之路，让他们从你的起点理解你为何做出这些设计决策。第二是加速审批：专家审批慢，是想确认你是否考虑了他们能预见的 unknowns 和常见失败点；你在 explainer 里主动展示已处理这些，审批就不必反复追问。核心动作：把 prototype、spec、implementation notes 打包成单个文档，以成果展示（demo GIF）开头。本质是把"你的 unknowns 发现过程"变成"他人的理解起点"。

**书中的用法**：作者建议把 prototype、spec、implementation notes 合并为单个交付文档，以 demo GIF 开头，内嵌 explainer 从 unknowns 起点解释关键设计决策，并显式列出已考虑的失败点。书中无完整亲自应用案例。

**什么时候会失效**：纯个人项目无评审环节（无服务对象）；任务极简无设计决策需解释。

-> 深入：[`pitch-explainer-handoff`](./pitch-explainer-handoff/SKILL.md)

### Quizzes 自我验证（merge 前置关卡）

**它解决什么问题**：长 session 后 Claude 改了大量代码，你准备 merge 但不确定自己是否真的理解所有改动的行为影响--读 diff 只能给浅层理解。

**核心逻辑**：读 code diff 只能给浅层理解--很多行为依赖既有 code path，diff 本身不呈现这些上下文（这是"diff 错觉"）。做法分两步：先让 Claude 给一份 HTML 报告（含 context、intuition、what was done），让你带着上下文理解变更；再让 Claude 在报告底部出 quiz 考你。quiz 是 merge 的**门禁**，不是辅助学习的小测验--你必须 perfectly pass 才放行合并，答错就不 merge。用反向测验确认你真的掌握了行为级影响，而非"看懂了 diff"的错觉。这是一道防止你 approve 自己不懂的代码的自我关卡。

> "Reading the code diffs can only give me a light understanding of what happened, since much of the behavior will depend on existing code paths. ... I only merge after I pass the quiz perfectly."
> - Thariq Shihipar, Quizzes

**书中的用法**：作者要求"quiz 完美通过后才 merge"作为硬性门槛--先让 Claude 给 HTML 报告供阅读，再出 quiz 考自己，只有完美通过才放行。

**什么时候会失效**：一眼看懂的小改动；非代码交付；预算极紧且改动简单。

-> 深入：[`quiz-merge-gate`](./quiz-merge-gate/SKILL.md)

---

## 一个完整循环：Fable 视频案例

作者作为非视频专家，把 Fable 发布视频的整个剪辑流程交给 Claude Code，走的是"用已知起步 -> 发现具体 unknown -> 用对应模式消除"的完整循环：先列出自己知道的事作为锚点（起点上下文）；请 Claude 解释 Whisper 原理以评估转录精度（thought partner）；用 Remotion 做原型验证"文字同步 UI"可行性（prototype）；遇到 color grading 时发现"不知道 good 长什么样"，从"出变体失败"切换为"让 Claude 教自己"（blind spot pass）。每一步发现的 unknown 决定下一步用哪个模式。案例也暴露了边界：作者在 color grading 上误把 UU 当 UK，出变体却选不出--正是这种弯路让方法论从抽象规则变成可操作的判断。

---

## 陷阱与反例

作者明确警告的失败模式，以及由其立场推导的陷阱。每条讲清：陷阱是什么 -> 为什么人会掉进去（机制）-> 预警信号。

### 1. 不处理 unknowns 会两头失败

**陷阱**：以为"unknowns 只是漏了些细节"，不主动盘点也能凑合。**机制**：unknowns 的危害是双向的--障碍型 unknown 让你在该慢时快（前方有坑你不知道），机会型 unknown 让你在该转时直行却没给转向信号。不处理等于把方向盘交给 Claude 的猜测。**预警信号**：任务结果"做完了但不是想要的"且说不清哪里偏离；既出现意外报错又出现"其实换个做法更好"的事后懊悔；反复在同一任务上返工。

### 2. 不知道"good"长什么样时，让 Claude 出变体是弯路

**陷阱**：面对一个你连判断标准都没有的领域，直接让 Claude 出几个变体让你挑。**机制**："出变体让我挑"的隐含假设是"我能识别好的那个"，但当整个领域对你都是 UU 时这个假设不成立--你没有评判能力，挑选就是瞎选。作者在 color grading 上亲历这个弯路。**预警信号**：面对多个变体说不出"为什么选这个"只能凭感觉；反复让 Claude"再出几个"却始终不满意；对领域的词汇都说不清。

### 3. 读 code diffs 只能给浅层理解

**陷阱**：长任务结束后只看 diff 确认"做了什么"，以为看懂 diff = 理解了改动。**机制**：diff 是地图，行为是疆域。diff 让你看到"加了什么/改了什么"，但"为什么这样改会产出这个行为"需要既有代码路径的知识，diff 本身不呈现这些上下文。**预警信号**：看完 diff 觉得"懂了"但说不出这次改动会在哪些场景触发副作用；review 时只能评价代码风格而非行为正确性；合并后线上出 bug 才发现 diff 里早有伏笔。

### 4. 再怎么规划也有 unknown unknowns 潜伏

**陷阱**：相信"计划做透了就不会有意外"，把计划当执行脚本。**机制**：UU 的定义就是规划阶段不可见，作者用"the truth is...lurking"强调这是必然而非偶发。若没有机制记录偏离，下一次迭代会重蹈覆辙。**预警信号**：计划被视为"执行脚本"而非"可偏离的假设"；agent 偏离计划后没留记录；同一类 edge case 在不同任务里反复出现却从未被沉淀。

### 5. blind spot pass 对无法判断输出质量的用户失效

**陷阱**：新手拿到 blind spot pass 结果后当作 ground truth，产生"unknowns 已被全面发现"的虚假安全感。**机制**：blind spot pass 假设用户能判断 Claude 找出的 unknowns 是否合理全面。对领域完全外行的新手，Claude 可能给出看似全面却有遗漏/误导的清单，用户却无法识别--模式退化为"用一份清单替换另一份盲区"。**预警信号**：拿到结果只能说"看起来挺全"而非具体评价；不会追问"你还可能漏了什么"；把清单当作 ground truth 而非待验证假设。

### 6. Claude 用看似合理却错误的信息填补，制造"已全面发现"假象

**陷阱**：Claude 快速搜 codebase 和互联网、博学自信地输出，让用户高估其发现 unknowns 的可靠性，在错误的时机停止追问。**机制**：流畅自信的表达 ≠ 正确，速度快 ≠ 全面。Claude 自身有盲区，可能用看似合理却错误的信息填补。用户把"工具的自信"当成"结论的可靠性"。**预警信号**：Claude 给出清单后你就不再追问；清单里没有一条"我不确定"或"需要你核实"的标注；你无法区分哪些是 Claude 检索到的、哪些是它推测的。

---

## 作者的局限（读这本书要打的折扣）

只报喜不报忧的精华是软文，不是蒸馏。以下是从 BOOK_OVERVIEW 批判部分提炼的局限。

### 1. 时代局限：基于单一模型初期行为，字面词触发可能过时

文章写于 2026-07，Fable 刚发布。所有经验基于单一模型初期的协作行为--字面词"blind spot pass"的触发可靠性可能随模型迭代变化。但元方法论"发现 unknowns"相对稳定。读者应区分哪些是可能过时的具体 prompt 技巧，哪些是相对稳定的元方法论。此外"5 分钟阅读"的博客形式决定了每个 pattern 只能给 1-2 个 example prompt，无法展开适用边界和成本权衡。

### 2. 立场盲点：Anthropic 员工，把责任推向用户侧

作者是 Anthropic 员工，存在立场偏向：放大"unknowns 是瓶颈"，淡化模型本身能力不足、上下文窗口限制等同样是瓶颈的因素。最强反对意见认为：这套方法论是"用更多 Claude 交互来弥补 Claude 的不可靠"的循环论证。若模型足够好，用户不该需要 blind spot pass、interview、quiz 这么多层脚手架；这些 pattern 的存在本身就说明模型还不能可靠理解意图。真正强的 agent 应该主动探测 unknowns，而不是等用户念对咒语才触发。

### 3. 假设用户有能力把 unknowns 语言化，对新手不成立

作者假设用户能"tell Claude where you are in your thought process"、能识别"太具体"还是"太模糊"、能判断 Claude 输出质量。但对新手或领域外用户，连"unknown unknowns 存在"都不知道，blind spot pass 可能因用户无法判断输出质量而失效，四分类本身就需要元认知能力。这是隐性使用门槛--它赋能的是"已经知道自己不知道什么"的人，对"不知道自己不知道什么"的新手可能反而制造虚假安全感。

### 4. 案例集中于个人/小团队创意工作，"cheap"前提未验证

案例集中于视频剪辑、UI 设计等 pivot 成本低、试错快的场景。对企业级多人协作、严格合规、大型遗留 codebase 未涉及；在合规场景"该 pivot 时 pivot"可能不被允许。此外作者默认高频迭代是低成本的，称每个 pattern 为"cheap way"--但每个 brainstorm/interview/prototype 都消耗 token 和时间，对预算受限用户或简单任务，全套 pattern 的叠加成本可能超过"直接做错再改"。"cheap"是相对的，保险对低风险场景是浪费。

---

## 局限与延伸方向

上一节是作者本人的局限（时代/立场/假设/案例）；这一节是从"完整 Agent 闭环"视角看的缺口--本书止步于"发现 unknown"，再往外的验证、对抗、反思、记忆、领域特化都未覆盖。以下五条把缺点转化为有意识的边界，并给延伸建议。

### 1. Verification 缺口：发现后怎么验证，没闭环

本书教你怎么发现 unknown，但没给"发现后怎么确认答案"的闭环。`blind-spot-pass`/`reference` 的 B 段提醒了"需外部验证"，但没做成 skill。关键 unknown--法律时效、医学证据等级、商业数据--必须用权威源（MCP/知识库）外部验证，**Claude 给的清单 ≠ 事实**：它可能用看似合理却错误的信息填补，制造"已全面发现"的假象（见陷阱 6）。延伸：结合搜索 + 事实核查 + 权威知识库，要求 AI 引用来源、标注证据等级、冲突时更新。

### 2. Adversarial 缺口：没有反方/法官/竞争对手视角

本书的 quiz 是"考自己理解"，有对抗性，但只单向自查，无多视角审查。产出一个方案后，缺一道"如果我是对方律师/法官/竞争对手/审计，会怎么攻"的审查。延伸：可结合模拟法庭类对抗框架，在产出后做多视角审查；或用 nuwa-skill 蒸馏对抗思维的人。

### 3. Meta Reflection：种子在，但未展开

本书有 meta reflection 的种子--`unknowns-tetrachotomy` 和 `starting-point-context` 都暗示"unknowns 可能否定问题本身"--但没展开成独立动作。长任务里尤其需要：定期回问"目标还对吗？是不是在解决错误的问题？"。延伸：在 Pre/During/Post 之外加一个"定期抬头"动作，防止把"该换问题"误当成"该加 pattern"。

### 4. Long-term Memory 缺口：skill 无状态，不沉淀经验

本仓库的 skill 是无状态的--每次 session 都从零开始，不沉淀历史经验、案例、失败。同一类 edge case 在不同任务里反复出现却从未被沉淀（见陷阱 4 的预警信号）。延伸：结合 darwin-skill 对 skill 做 ratcheting 自动进化（本仓库每个 skill 都带 `test-prompts.json`，可直接接入）；长期案例库用外部知识库。

### 5. 领域特化缺口：通用方法论，无行业 checklist

本书是通用方法论，举例集中于视频/UI 等创意工作，无行业 checklist。落地到法律/商业/医学时，通用骨架不够--需要领域特化的"必查项"。延伸：法律（举证责任/时效/程序合法性/类案检索）、商业（商业模式/现金流/竞争壁垒）、医学（证据等级/RCT/临床指南）等领域，**建议新建领域特化 skill 组合本仓库通用 skill 使用，而非塞进现有 skill**--后者会污染通用骨架。

本书的 12 个 skill 适合作为完整 Agent 框架的"发现与澄清"层（对应 EXTENSIONS 的 ①②③⑦）。完整框架的扩展路线图见 [EXTENSIONS.md](./EXTENSIONS.md)。

---

## 关键术语速查

| 术语 | 作者的用法 | 和常识的差异 |
|---|---|---|
| unknowns | 地图与疆域之间的差距；agent 遇到它就必须基于"最佳猜测"做决策 | 常识泛指"不知道的事"（静态缺口）；作者特指动态的"决策触发点"，工作越多越多 |
| map / territory | map = 你给 Claude 的东西；territory = 工作实际发生的地方 | 常识指地理概念；作者指"工作的表征"与"实际约束所在的真实世界" |
| Known Knowns | 已写进 prompt 的部分--判据是"已表达进 prompt" | 常识指"我知道的事"；知道但没写进 prompt 的不算此类 |
| Known Unknowns | 问题已成形能表述、只是答案未定--"questions you know to ask" | 常识指"你知道你不知道"；作者强调问题已成形 |
| Unknown Knowns | 太明显不会写下、但看到实物就能认出的隐性偏好--"看到才知道" | 最反直觉的；常识理解为"潜意识已知"会用冥想/提问处理（错误），必须用 prototype |
| Unknown Unknowns | 完全没考虑过的事；特别包含"不知道好的标准是什么" | 常识指"你不知道你不知道"；作者多一层：不只扫描风险坑，还扫描"好的可能性"盲区 |
| blind spot pass | 作者命名的专用 prompt 模式：用字面词触发，配套起点上下文 | 常识中"盲点"是认知偏差术语；作者指特定的触发短语 + 协作动作 |
| thought partner | 通过"透露你的思考位置 + 经验"让 Claude 以思维伙伴姿态协作 | 常识指"头脑风暴伙伴"；作者特指具体动作"透露起点上下文"，称其为"最重要的一步" |

完整词典见 [GLOSSARY.md](./GLOSSARY.md)。

---

## 如果只带走三句话

1. **工作质量的瓶颈已经从模型能力转移到你识别和澄清 unknowns 的能力上**--地图与疆域之间的差距就是 agent 必须替你猜测的决策点；不处理 unknowns 会两头失败：既不知道前方有障碍，也不知道路径通畅但你本该让 Claude 转向。

2. **给 unknowns 分类，才能选对工具**--Unknown Unknowns（连问什么都不知道）用 blind spot pass 让 Claude 帮你发现该问什么；Unknown Knowns（看到才知道的隐性偏好）用多个不同方向的 prototype 让你"反应"显化；Known Unknowns（问题已成形答案未定）用 reverse-interview 让 Claude 反向访谈你逼你澄清。选错工具会白费力气。

3. **每一个 explainer、brainstorm、interview、prototype、reference 都是"在变贵之前发现你不知道什么"的廉价保险**--但"廉价"是相对的：保险对低风险场景是浪费，且这套脚手架的存在本身就说明模型还不能可靠理解意图。用它，但别把它当银弹。

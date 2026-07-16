---
name: instruction-calibration
description: |
  当 Claude 产出偏离预期且**方向对、只是粒度不对**时用此 skill 诊断：指令太具体（Claude 死跟指令该 pivot 不 pivot）还是太模糊（按行业最佳实践做不合适假设），并校准具体度。**关键判据**：方向对但做得太重/太轻=粒度偏离=本 skill；若 Claude **整个往错误方向跑**（如要 A 给了 B 的架构）=方向性偏离=起点上下文缺失，用 starting-point-context。不适用于：方向已明确的机械执行、纯信息查询。Trigger 词：太具体/太模糊 too specific/too vague、该 pivot 没 pivot should have pivoted、Claude 乱假设/made assumptions、做完了但不是想要的/not what I meant、行业最佳实践套上去了/industry best practices。
source_book: 《A field guide to Claude Fable: finding your unknowns》 Thariq Shihipar
source_chapter: Help Claude help you
tags: [decision-framework, instruction-balancing, calibration, pivot]
related_skills:
  - slug: starting-point-context
    relation: depends-on
  - slug: unknowns-tetrachotomy
    relation: contrasts-with
  - slug: brainstorm-scope
    relation: composes-with
---

# 指令平衡

## R - 原文 (Reading)

> "If you are too specific, Claude will follow your instructions even when a pivot may be more appropriate. If you are too vague, Claude will often make choices and assumptions based on industry best practices that may not be a fit for your task. When you don't account for your unknowns, you fail both ways. You don't know when the path will be filled with obstacles, and you don't know when the path will be clear, but you still want Claude to veer."
>
> - Thariq Shihipar, Help Claude help you

---

## I - 方法论骨架 (Interpretation)

给 Claude 的指令是在"太具体"和"太模糊"之间校准的决策。地图（你给 Claude 的 prompts/skills/context）画得太死，Claude 就机械执行--即便疆域（codebase/真实世界/实际约束）已表明该换方向，它也不 pivot，因为明示意图压过了自主判断。地图画得太粗，Claude 就用"行业最佳实践"填补空白--这些统计默认值未必贴合你的具体任务，且假设是隐性的，你未必察觉它已替你做了选择。

不主动盘点 unknowns 会两头失败：一头是障碍型 unknown（前方有坑你不知道，该慢时盲冲），一头是机会型 unknown（路径其实通畅但你希望 Claude 转向，却没给转向信号）。两种失败方向相反，不能靠"多给指令"或"少给指令"单边解决。

校准的核心信号：问自己"这个具体度是否留出了 pivot 空间？是否给了足够约束避免不合适假设？"

---

## A1 - 书中的应用 (Past Application)

### 案例 1: 作者诊断两头失败的元框架（基于"Help Claude help you"节论述，无直接应用案例）

- **问题**: 用户给 Claude 的指令经常产出偏离预期的结果，但说不清是哪里出了问题--是指令没写清楚，还是写得太死了？
- **方法论的使用**: 作者用"两头失败"框架诊断--不是简单的"指令没写好"，而是两种相反方向的失败：太具体导致该 pivot 不 pivot（机会型失败，Claude 在路径通畅该转向时直行），太模糊导致 Claude 按行业最佳实践做不合适假设（障碍型失败，Claude 在你没给约束的地方用统计默认填充）。作者进一步指出，不处理 unknowns 会**同时**犯两种错：既不知道前方有障碍（该谨慎时莽撞），也不知道路径通畅但该让 Claude 转向（该转向时没给信号）。
- **结论**: 指令问题不能用"多写点"或"少写点"单边解决；必须先识别属于哪一头失败，再针对性校准--太具体则放松约束留 pivot 空间，太模糊则补约束防不合适假设。两头同时失败时，根因是 unknowns 未盘点，需先用 unknowns-tetrachotomy 分类再补对应约束或放松对应细节。
- **结果**: 作者将此作为全文的元原则之一。后续所有模式（blind spot pass / interview / brainstorm 等）本质上都是在用不同方式减少 Claude 必须猜测的决策点，从而让指令自然落在合适的具体度区间--不是让用户把指令写到完美，而是通过发现 unknowns 让地图与疆域的差距缩小，指令的具体度才能匹配真实情况。

### 反衬: c05 - Boris/Jarred 的指令具体度

作者观察 Boris、Jarred 等 expert agentic coder prompt 时"对想要的东西了如指掌"，与 codebase 和模型行为深度同步。这说明 expert 的 unknowns 相对少，地图与疆域差距小，因此可以把指令写得具体而不犯"太具体"的错--因为他们的具体度建立在已消除大量 unknowns 的基础上。新手若直接模仿 expert 的具体指令而不先盘点 unknowns，反而会触发"该 pivot 不 pivot"的失败：指令很具体，但具体度建立在错误的假设上，Claude 死跟一条本该转向的路径。

---

## A2 - 触发场景 (Future Trigger) ★

### 用户会在什么情境下需要这个 skill?

1. **Claude 产出"做完了但不是想要的"**：结果偏离预期，但你说不清是 Claude 没听懂（太模糊致其乱假设）还是太听话（太具体致其不 pivot）
2. **下指令前主动评估具体度**：写完一段指令后犹豫"这是不是太细了/太粗了"，想系统判断而非凭感觉
3. **反复在同一任务上返工**：改了指令再试还是不对--可能是两头失败同时存在，单边调整（只加细节或只放宽）无效
4. **Claude 产出了"看起来很标准但你没要"的架构/库/模式**：这是太模糊的典型信号--Claude 用行业最佳实践填充了你没给的约束
5. **实现中途发现前提假设错了，但 Claude 仍沿原指令推进**：这是太具体的典型信号--Claude 不会主动偏离你明示的指令去 pivot
6. **让 Claude 起草法律文书但指令锁死了请求权基础**：起诉状/答辩状的诉讼请求和请求权基础写得太具体，起草中途案情变化（对方反诉、新证据出现）该调整请求方向时 Claude 仍死跟原指令不 pivot——法律场景下"太具体"的典型
7. **让 Claude 审查合同但没给关注点，结果加了一堆没要的标准条款**：指令只说"审查这份合同"，Claude 按行业最佳实践补了套话式不可抗力/通用争议解决条款，却没碰用户真正担心的特定风险（付款节点、违约金触发、知识产权归属）——法律场景下"太模糊"的典型

### 语言信号 (用户的话里出现这些就应激活)

- "做完了但不是想要的 / not what I meant"
- "Claude 乱假设了 / made assumptions / 自作主张"
- "该转向的时候它不转 / should have pivoted / won't veer"
- "太具体了 / too specific" 或 "太模糊了 / too vague"
- "行业最佳实践套上去了 / industry best practices"
- "Claude 不听话 / won't listen / 死跟指令"
- "反复返工还是不对 / keep reworking but still wrong"

### 与相邻 skill 的区分

- 与 `starting-point-context` 的区别：**指令平衡是"指令具体度"问题--这条指令写得太细还是太粗**；起点上下文是"你是谁"问题--你在思考过程的哪个位置、对 codebase 的经验。起点上下文是前置条件（Claude 不知道你是谁就无法判断该多具体），指令平衡是在起点上下文已给的前提下校准指令本身。先用 starting-point-context 交代起点，再用 instruction-calibration 校准具体度。分水岭：如果 Claude 的偏离是"方向性错误"（往完全错误的方向走），更可能是起点上下文缺失；如果是"粒度错误"（方向对但做得太重/太轻），才是指令具体度问题。
- 与 `unknowns-tetrachotomy` 的区别：四分类是**诊断工具**--把 unknowns 分成 KK/KU/UK/UU 四类以选对应策略；指令平衡是**校准动作**--根据 unknowns 的存在调整指令的具体度。四分类告诉你"有哪些 unknowns"，指令平衡告诉你"知道了 unknowns 后指令该写多具体"。两者互补：校准指令后仍可能有 unknowns，用四分类盘点剩余的；盘点 unknowns 后回头校准指令具体度。
- 与 `brainstorm-scope` 的区别：brainstorm-scope 是**双向校准 scope**（防过窄漏高价值 + 防过宽被带偏），针对的是"做多大"的问题；指令平衡是**校准单条指令的具体度**，针对的是"写多细"的问题。brainstorm 发生在 session 开头定 scope，指令平衡贯穿整个协作过程随时可用。分水岭：如果你纠结的是"做多大"，用 brainstorm-scope；如果你纠结的是"这条指令写多细"，用 instruction-calibration。

---

## E - 可执行步骤 (Execution)

当 skill 被激活后, agent 应按以下步骤执行:

1. **诊断属于哪一头失败**
   - 检查 Claude 产出偏离的方向：
     - 太具体的信号：指令含大量步骤级细节（"先做 A 再做 B 再做 C"）而非目标级描述、实现中途前提已错但 Claude 仍沿原指令推进、用户自己开始怀疑方向但 agent 仍在"对齐"
     - 太模糊的信号：Claude 产出了你没要的标准架构/库/模式、指令只有目标没有约束（没有"不要用 X""必须兼容 Y"）、读到结果时频繁想"我不是这个意思"
     - 两头同时失败：任务结果"做完了但不是想要的"且说不清哪里偏离、既出现意外报错又出现"其实换个做法更好"的事后懊悔、反复在同一任务上返工
   - 完成标准：能明确指出当前失败属于"太具体""太模糊"还是"两头失败"中的哪一种

2. **针对性校准指令具体度**
   - 若太具体：放松步骤级约束，改为目标级描述，留出 pivot 空间。检查"这个指令是否锁死了路径，以至于 Claude 遇到疆域不符时无法自主判断"
   - 若太模糊：补约束（"不要用 X""必须兼容 Y"）、补上下文（codebase 约定、审美偏好）、或用 reference 代替描述
   - 若两头失败：先盘点 unknowns（用 unknowns-tetrachotomy 分类），再根据 unknowns 类型补对应约束或放松对应细节
   - 完成标准：针对诊断结果完成了至少一处具体的指令调整（放松或补充），并能说明"这处调整如何消除对应的失败方向"
   - 法律应用举例：用户让 Claude 修改买卖合同的付款条款，原指令"把付款条款改严格一点"太模糊--Claude 按行业最佳实践加了"款到发货""逾期每日 0.5% 违约金"等通用加严，却没碰用户真正担心的"买方分期付款中途弃货"风险。校准方向（太模糊 -> 补约束）：改为"重点加严买方分期付款的中途违约责任，发货节点和逾期违约金不要动"，用约束收窄到用户真实关切，而非让 Claude 按通用模板填
   - 判停条件：若发现失败根源不是指令具体度而是"Claude 不知道我是谁"（如 Claude 的偏离是方向性错误而非粒度错误），跳到 `starting-point-context` 先补起点上下文，再回到本步骤

3. **验证校准后指令是否落在平衡区间**
   - 问自己两个问题：①这个具体度是否留出了 pivot 空间（Claude 遇到疆域不符时能自主换方向）？②是否给了足够约束避免不合适假设（Claude 不会在你没说的地方按行业默认猜测）？
   - 两个问题都答"是"则校准完成；任一答"否"则回到步骤 2 继续调整
   - 完成标准：指令既不锁死路径（允许 pivot），也不留空白让 Claude 按行业默认猜测（约束足够明确）

---

## B - 边界 (Boundary) ★

### 不要在以下情况使用此 skill

- **任务方向已明确且无 pivot 可能的机械执行**：当你确定要的就是 A->B->C 的线性执行，不需要 Claude 自主判断，"太具体"反而是优势。此 skill 校准的是"需要 Claude 灵活判断"的场景，机械执行不需要校准。
- **纯信息查询**：问 Claude 一个事实性问题（"X 库的 API 是什么"），指令具体度不构成问题，因为不存在 pivot 空间，也不存在不合适假设的空间。
- **问题根源是 Claude 不知道你是谁**：此时真正需要的是 `starting-point-context`（补起点上下文），不是校准指令具体度。先解决"你是谁"再解决"指令多具体"。区分方法：方向性偏离 -> 起点上下文缺失；粒度偏离 -> 指令具体度问题。

### 作者在书中警告的失败模式

- **ce01 - 指令太具体导致该 pivot 不 pivot**：过度具体的指令把地图画得太死，压缩了 Claude 在遇到疆域不符时自主判断的空间。Claude 倾向于尊重明示意图，当指令与最优路径冲突时它选择遵守而非 pivot。警告信号：指令含大量步骤级细节而非目标级描述、实现中途前提已错但 Claude 仍推进、用户自己怀疑方向但 agent 仍在忠实地"对齐"。
- **ce02 - 指令太模糊导致 Claude 按行业最佳实践做不合适假设**：模糊指令留下大量 unknowns，Claude 用"行业最常见做法"做最佳猜测--最佳实践是统计默认，不是你情境的最优解。风险在于这些假设是隐性的，用户未必察觉 Claude 已替自己做了不合适的选择。警告信号：Claude 产出"看起来很标准但你没要"的架构/库/模式、指令只有目标没有约束、读到结果时频繁想"我不是这个意思"。
- **ce03 - 不处理 unknowns 会两头失败**：unknowns 的危害是双向的--障碍型 unknown 让你在该慢时快，机会型 unknown 让你在该转时直。作者强调"fail both ways"是为了反驳"unknowns 只是漏了些细节"的天真看法--不处理 unknowns 等于把方向盘交给了 Claude 的猜测。警告信号：任务结果"做完了但不是想要的"且说不清哪里偏离、既出现意外报错又出现事后懊悔、反复在同一任务上返工。

### 作者的盲点 / 时代局限

- **假设用户有能力把 unknowns 语言化**（来自 BOOK_OVERVIEW 批判）：作者的诊断框架假设用户能识别"太具体"还是"太模糊"，并能把 unknowns 表达出来。但对新手或领域外用户，可能两头都做不到--既写不出足够具体的指令（不知道细节），也描述不出足够清晰的目标（不知道方向），更无法判断 Claude 的产出是太具体还是太模糊导致的偏离。新手连"unknown unknowns 存在"都不知道，"诊断属于哪一头失败"本身就需要他们不具备的元判断能力。
- **案例集中于个人/小团队创意性工作**（来自 BOOK_OVERVIEW 批判）：作者的经验基于视频剪辑、UI 设计等场景，这些场景 pivot 成本低、试错快。对企业级多人协作、严格合规场景，"该 pivot 时 pivot"可能不被允许--指令"太具体"反而是合规要求。此 skill 的"放松约束留 pivot 空间"建议在合规场景需谨慎。
- **立场偏向**（来自 BOOK_OVERVIEW 批判）：作者是 Anthropic 员工，把产出偏离的责任更多推向用户侧（"你的指令没校准好"），淡化了模型本身理解能力不足的可能。实际中，有时产出偏离不是指令问题而是模型能力问题，此 skill 的诊断框架可能让用户在模型问题上空耗时间校准指令。

### 容易混淆的邻近方法论

- **与 `starting-point-context` 混淆**：用户可能把"Claude 不听话"归因于指令具体度，实则是 Claude 不知道你是谁（没给起点上下文）。区分方法：如果 Claude 的偏离是"方向性错误"（它往完全错误的方向走），更可能是起点上下文缺失；如果是"粒度错误"（方向对但做得太重/太轻），才是指令具体度问题。两者是前置关系：先交代起点（starting-point-context），再校准具体度（instruction-calibration）。
- **与 `brainstorm-scope` 混淆**：用户可能用指令平衡去解决 scope 问题（"我该做多大"），但 scope 校准需要 brainstorm 双向发散，不是调指令具体度。区分方法：如果你纠结的是"做多大"，用 brainstorm-scope；如果你纠结的是"这条指令写多细"，用 instruction-calibration。
- **与 `unknowns-tetrachotomy` 混淆**：用户可能直接跳到"分类 unknowns"而跳过"先诊断指令属于哪头失败"。区分方法：四分类是诊断 unknowns 的工具，指令平衡是诊断指令的工具--先诊断指令（太具体/太模糊），若发现是 unknowns 没盘点再切到四分类。两者互补而非替代。

---

## 相关 skills (阶段 3 填充)

- depends-on: `starting-point-context`（指令平衡需要先给 Claude 起点上下文，否则无法判断该多具体）
- contrasts-with: `unknowns-tetrachotomy`（校准指令具体度 vs 盘点 unknowns 类型，互补关系）
- composes-with: `brainstorm-scope`（brainstorm 定 scope 后，指令平衡校准具体执行指令的粒度）

---

## 审计信息

- **验证通过**: V1 跨域 ✓ / V2 预测力 ✓ / V3 独特性 ✓
- **测试通过率**: 待测 (详见 test-prompts.json)
- **蒸馏时间**: 2026-07-16

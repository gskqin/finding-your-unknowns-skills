# 阶段1.5 三重验证产出 - 找出你不知道的

> 从阶段1 候选池(framework 16 + principle 19,去重合并后约 21 个独立单元)中,筛出通过三重验证的方法论单元。
> case(10)/counter-example(16)/glossary(15) 不参与"是否独立成 skill"的验证,分别作为阶段2 的 A1/B 段/共享词典素材。
> 通过 12 个 -> 进入阶段2。淘汰的见 [rejected/REJECTED.md](./rejected/REJECTED.md)。

## 通过的 12 个单元

---

### V01 - 未知四分类
- **候选合并**: f02
- **拟 skill slug**: `unknowns-tetrachotomy`
- **V1 跨域**: ✓ 通过。证据①"Knowing your unknowns"节定义四分类;证据②全文九模式各自对应一类 unknown(UU->blind spot pass / UK->prototype / KU->interview),构成独立第二语境;证据③ img_6 四象限图独立佐证(含"pothole"等图中措辞)。
- **V2 预测力**: ✓ 通过。新问题:"团队成员对同一需求理解不一,怎么诊断差异在哪?" 推导:用四分类盘点--哪些 KK(已写进文档对齐)、哪些 KU(都知道没定但各自以为不同)、哪些 UK(各自隐性标准未暴露)、哪些 UU(都没考虑)。分类后选对应模式消解。非平庸结论。
- **V3 独特性**: ✓ 通过。常识是"把不知道的事列出来";本单元独特在"按可表述性×意识性二维划分,且每类绑定不同发现策略"的操作映射--这是作者的差异化贡献,非任何聪明人的默认常识。
- -> 进入阶段2

---

### V02 - 指令平衡
- **候选合并**: f04 + p01 + p02
- **拟 skill slug**: `instruction-calibration`
- **V1 跨域**: ✓ 通过。证据①"Help Claude help you"节;证据② ce01/ce02/ce03 三个独立反例分别佐证太具体/太模糊/两头失败;证据③ p02 的双向失败论断。
- **V2 预测力**: ✓ 通过。新问题:"Claude 把一个简单功能做得很重,是它的问题还是我的问题?" 推导:可能是指令太模糊致其按"行业最佳实践"堆架构(ce02),诊断方向是检查指令是否留了不合适假设的空间,而非归因模型能力。
- **V3 独特性**: ✓ 通过。常识是"指令要写清楚";独特在"两头失败"--太具体该 pivot 不 pivot(机会型失败)、太模糊乱假设(障碍型失败),且不处理 unknowns 会同时犯两种错。双向诊断非常识。
- -> 进入阶段2

---

### V03 - 起点上下文 / Thought Partner
- **候选合并**: f03 + p03
- **拟 skill slug**: `starting-point-context`
- **V1 跨域**: ✓ 通过。证据①"Help Claude help you"节"最重要的一步";证据② blind spot pass(p07)要求"你是谁、你知道什么";证据③ interview 要求"问题上下文"引导提问;证据④ Fable 案例"started with what I did know"。
- **V2 预测力**: ✓ 通过。新问题:"同一段 prompt 昨天好用今天不好用,可能原因?" 推导:可能起点上下文变了(对 codebase 熟悉度/思考位置不同)而 prompt 没变。诊断方向是补起点上下文而非改 prompt。
- **V3 独特性**: ✓ 通过(边缘)。常识是"给 AI 上下文";独特在作者称其为"最重要的一步"+ 三要素(思考位置+经验+codebase 熟悉度)+ thought partner 关系姿态,反直觉排序(多数人以为具体指令才最重要)。
- -> 进入阶段2

---

### V04 - Blind Spot Pass
- **候选合并**: f05 + p07
- **拟 skill slug**: `blind-spot-pass`
- **V1 跨域**: ✓ 通过。证据①"Blind Spot Pass"节定义;证据② c04 Fable 案例 color grading 直接应用(从"出变体失败"切换为"让 Claude 教自己");证据③ g08 glossary;证据④ p07 触发规则。
- **V2 预测力**: ✓ 通过。新问题:"接手一个陌生技术栈的旧项目,第一步该做什么?" 推导:做 blind spot pass--用字面词请 Claude 帮你找 unknown unknowns(历史决策、约定、坑、好的标准),而非直接开始改代码。
- **V3 独特性**: ✓ 通过。常识是"先了解项目";独特在"当你连问什么都不知道时,不提问而让 agent 帮你发现该问什么"+"字面词触发"+"同时扫描风险坑和好的可能性盲区(g07)"。
- -> 进入阶段2

---

### V05 - Brainstorm 定 Scope
- **候选合并**: f07 + p08
- **拟 skill slug**: `brainstorm-scope`
- **V1 跨域**: ✓ 通过。证据①"Brainstorms and prototypes"节;证据② c06 作者"almost every session"习惯;证据③ ce12 反例(不做导致 scope 过窄/过宽)。
- **V2 预测力**: ✓ 通过。新问题:"一个需求可做成小工具也可做成平台,怎么定 scope?" 推导:让 Claude 搜 codebase 列出从最便宜到最有野心的干预点,你选哪些 resonate,双向校准(防过窄漏高价值+防过宽被"见树不见林"带偏)。
- **V3 独特性**: ✓ 通过(边缘)。常识是"先头脑风暴";独特在"双向校准(Claude 见树不见林也要防)"+ "almost every session 的默认动作"+ "用 intent 定 scope"。
- -> 进入阶段2

---

### V06 - Prototype 针对未知已知
- **候选合并**: f06 + p09
- **拟 skill slug**: `prototype-unknown-knowns`
- **V1 跨域**: ✓ 通过。证据①"Brainstorms and prototypes"节;证据② c03 Fable 案例 Remotion 原型验证可行性;证据③ ce06 反例(实现中发现 UK 昂贵);证据④ ce15 反例(保真度不够仍漏)。
- **V2 预测力**: ✓ 通过。新问题:"做一个 UI 但说不清想要什么感觉,怎么办?" 推导:这是 unknown knowns,做多个 wildly different 的 prototype 用 fake data 让你"反应"而非"描述",在廉价窗口期把隐性偏好显化,避免实现后大改。
- **V3 独特性**: ✓ 通过。常识是"先做原型看看";独特在"明确绑定 unknown knowns + 廉价窗口期成本曲线(小 spec 改动->大代码改动+回退难)+ 看到才知道的机制"。
- -> 进入阶段2

---

### V07 - Interview 反向访谈
- **候选合并**: f08 + p10
- **拟 skill slug**: `reverse-interview`
- **V1 跨域**: ✓ 通过(证据中等)。证据①"Interviews"节定义+ example prompt;证据② g11 glossary;证据③ ce02/ce11 bound_to 引用。缺 Fable 案例直接应用,但作者明确命名为九模式之一且有完整操作规则。
- **V2 预测力**: ✓ 通过。新问题:"brainstorm 后还是觉得需求有漏洞但说不出在哪,怎么办?" 推导:让 Claude 反向访谈你,一次一个问题,优先"答案会改变架构"的问题,通过回答被迫澄清自己的 unknowns。
- **V3 独特性**: ✓ 通过。常识是"问 Claude 问题";独特在"方向反转--Claude 问你"+ "一次一个+架构级优先",反直觉(多数人只会自己问 AI)。
- -> 进入阶段2

---

### V08 - Reference 代替描述
- **候选合并**: f09 + p11
- **拟 skill slug**: `reference-over-description`
- **V1 跨域**: ✓ 通过(证据中等)。证据①"References"节+ example prompt;证据② g12 glossary;证据③ ce02/ce15 bound_to 引用。缺 Fable 案例直接应用。
- **V2 预测力**: ✓ 通过。新问题:"想要某库的交互效果但描述不出来,怎么办?" 推导:停止描述,指向该库源码文件夹告诉 Claude 找什么(即使跨语言),源码比截图提供更丰富 markup/结构。
- **V3 独特性**: ✓ 通过。常识是"附参考资料";独特在"源码>截图>文档的优先级 + 跨语言可用 + 描述失败时的替代方案"。
- -> 进入阶段2

---

### V09 - Implementation Plan 聚焦易变
- **候选合并**: f10 + p12
- **拟 skill slug**: `implementation-plan-volatile-first`
- **V1 跨域**: ✓ 通过。证据①"Implementation Plans"节;证据② c07 作者习惯;证据③ ce04/ce09/ce10 反例。
- **V2 预测力**: ✓ 通过。新问题:"Claude 给的实现计划很长,该重点 review 哪部分?" 推导:重点 review 易变部分(data model/type interface/UX flow),机械重构埋底部信任 Claude,把 review 预算花在高杠杆决策点。
- **V3 独特性**: ✓ 通过。常识是"按步骤写计划";独特在"按变动可能性排序而非执行顺序 + surfacing decisions to tweak + 机械部分信任 Claude 不需 review"。
- -> 进入阶段2

---

### V10 - Implementation Notes 记录偏离
- **候选合并**: f11 + p14
- **拟 skill slug**: `implementation-notes-deviation`
- **V1 跨域**: ✓ 通过。证据①"Implementation notes"节;证据② c09 作者习惯;证据③ ce09 反例(无机制则重蹈覆辙)。
- **V2 预测力**: ✓ 通过。新问题:"实现中发现 edge case 要偏离原计划,怎么不卡住又不留隐患?" 推导:选保守选项,记入 Deviations,继续前进。既不阻塞也不冒险,偏离被记录成下次学习资产。
- **V3 独特性**: ✓ 通过。常识是"记录遇到的问题";独特在"保守默认 + Deviations 留痕 + 不阻塞"的协议,承认 unknown unknowns 必然潜伏并给可控应对。
- -> 进入阶段2

---

### V11 - Pitches & Explainers
- **候选合并**: f12 + p15
- **拟 skill slug**: `pitch-explainer-handoff`
- **V1 跨域**: ✓ 通过(证据中等)。证据①"Pitches and explainers"节+ example prompt;证据② ce08 bound_to(diff 浅层理解需 explainer)。缺 Fable 案例直接应用。
- **V2 预测力**: ✓ 通过。新问题:"做的功能技术评审总被卡,怎么加速?" 推导:在交付文档内嵌 pitch+explainer,复用你发现 unknowns 的过程作解释素材,让评审者从你的同一起点理解+证明你已考虑他们预见的 unknowns/失败点。
- **V3 独特性**: ✓ 通过。常识是"写文档解释";独特在"复用 unknowns 发现过程作解释素材 + 审批加速机制(专家想确认你考虑了 unknowns)"。
- -> 进入阶段2

---

### V12 - Quizzes merge 门禁
- **候选合并**: f13 + p16
- **拟 skill slug**: `quiz-merge-gate`
- **V1 跨域**: ✓ 通过。证据①"Quizzes"节;证据② c10 作者习惯;证据③ ce08 反例(diff 浅层理解)。
- **V2 预测力**: ✓ 通过。新问题:"长 session 后 Claude 改了很多,怎么确认我真的懂了再合并?" 推导:让 Claude 先给 HTML 报告(context/intuition/what done),底部附 quiz,必须 perfectly 通过才 merge。用反向测验确认理解。
- **V3 独特性**: ✓ 通过。常识是"review 代码再合并";独特在"考自己 + perfectly pass 才 merge 的门禁 + diff 只给浅层理解所以需行为级 quiz"。
- -> 进入阶段2

---

## 通过单元的结构概览

通过 12 个 = **3 个元原则/框架** + **9 个模式**(对应文章九模式):

| 组 | slug | 来源候选 |
|---|---|---|
| 元框架 | unknowns-tetrachotomy | f02 |
| 元原则 | instruction-calibration | f04+p01+p02 |
| 元原则 | starting-point-context | f03+p03 |
| Pre 模式 | blind-spot-pass | f05+p07 |
| Pre 模式 | brainstorm-scope | f07+p08 |
| Pre 模式 | prototype-unknown-knowns | f06+p09 |
| Pre 模式 | reverse-interview | f08+p10 |
| Pre 模式 | reference-over-description | f09+p11 |
| Pre 模式 | implementation-plan-volatile-first | f10+p12 |
| During 模式 | implementation-notes-deviation | f11+p14 |
| Post 模式 | pitch-explainer-handoff | f12+p15 |
| Post 模式 | quiz-merge-gate | f13+p16 |

通过率:12/21 ≈ 57%(方法论密集短文,符合预期偏上区间)。

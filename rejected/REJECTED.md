# 阶段1.5 淘汰记录 - 找出你不知道的

> 这里记录未独立成 skill 的候选单元及原因。分两类:
> - **V 验证不通过**: 某一项三重验证未过
> - **降级**: 通过验证但不适合独立 skill 化(纯论断/导航/经济学依据/与已通过单元重叠),降级为 DIGEST/INDEX/GLOSSARY 或并入已通过 skill 的某段。
> 这些内容不会被丢弃,会以 example/引用/术语/导航形式保留在最终产出中。

---

## V 验证不通过

### f01 - 地图与疆域隐喻
- **不通过项**: V3 独特性
- **原因**: "地图不是疆域"是 Korzybski(1933)的经典常识隐喻,抹掉作者名任何聪明人都会说。作者虽给了特定构成(map=prompts+skills+context),但隐喻本身不独特。
- **去向**: 降级为 GLOSSARY(g02 map / g03 territory)核心条目 + DIGEST 根隐喻引用。它作为全文根模型在 DIGEST 开篇交代,不独立成 skill。

---

## 降级(通过验证但不独立 skill 化)

### p04 - 减少+规划 unknowns 是 agentic coding 核心技能
- **降级原因**: 这是作者的元论断/主张("reducing unknowns IS the skill"),不是可执行方法。没有 trigger 和 E 段可言。
- **去向**: DIGEST 的"这本书在讲什么"节,作为作者核心主张呈现。

### p05 + f14 - 仅提前规划不够 / 三阶段迭代发现 unknowns
- **降级原因**: 这是全文的元结构(Pre/During/Post 三阶段迭代),是"框架的框架",非单一可执行单元。其可执行内容已被 12 个通过单元(九模式)承载。
- **去向**: INDEX.md 的"推荐学习顺序"+ 引用图(三阶段是导航骨架);DIGEST 的结构组织依据。p05 的"unknowns 可能否定问题本身"这个反直觉点收入 DIGEST 的"作者的局限/反例"节。

### p06 - 发现 unknowns 的三阶段九模式清单
- **降级原因**: 这是目录/导航,不是方法本身。九个模式各自已独立成 skill,清单本身无独立 trigger。
- **去向**: INDEX.md 的 skill 列表分组(按 Pre/During/Post 三阶段分组)。

### p13 - 实现前开新 session 传 artifacts
- **降级原因**: V3 边缘("开新 session 给干净上下文"接近常识工作流)。且它是 Implementation Plan -> 实现的过渡动作,不独立。
- **去向**: 并入 `implementation-plan-volatile-first` skill 的 E 段(作为 plan 满意后的下一步:开新 session 传 artifacts)。

### f15 + p17 - 廉价探测推理 / 廉价保险 maxim
- **降级原因**: 这是所有模式的"经济学依据"(为什么这些模式值得做),回答"为什么"而非"怎么做"。无独立 trigger(它不是被调用的模式,是支撑所有模式的理论)。
- **去向**: DIGEST 的"如果只带走三句话"(作为元格言);各模式 skill 的 I 段引用此成本不对称原理作为方法论依据。

### p18 - 长程任务出错时回头补 unknowns
- **降级原因**: E 段过短(就"问自己漏了哪些 unknowns"),且与 Implementation Plan 的 B 段(计划不能覆盖一切)高度重叠。独立成 skill 偏薄。
- **去向**: DIGEST 的诊断建议 + `implementation-plan-volatile-first` skill 的 B 段(任务出错时的归因诊断)。

### p19 - 主动让 Claude 帮你发现 unknowns(它更快更博学)
- **降级原因**: 这是"用 Claude 发现 unknowns"的正当性论证(三个比较优势理由),不是方法。无独立可执行步骤。
- **去向**: DIGEST 的"这本书在讲什么"节,作为作者立论基础。

### f16 - 从已知起步,向 unknown 扩展
- **降级原因**: 与 `blind-spot-pass` 重叠严重。它是 Fable 视频案例(c01/c04)的推理路径抽象,本质是 blind spot pass + prototype + interview 的综合应用循环,非独立新模式。
- **去向**: 并入 `blind-spot-pass` skill 的 A1 段(Fable color grading 案例即"从已知起步->教自己->发现 unknown"的完整循环)。

---

## 淘汰统计

- V 不通过: 1 个(f01,V3)
- 降级: 8 个单元(涉及 p04/p05/f14/p06/p13/f15/p17/p18/p19/f16 共 10 个原始候选)
- 合计淘汰: 9 个独立单元
- 通过: 12 个
- 通过率: 12/21 ≈ 57%

## 降级内容的去向汇总(确保不丢失)

| 内容 | 去向 |
|---|---|
| map/territory 隐喻 | GLOSSARY + DIGEST 开篇 |
| 核心技能论断(p04/p19) | DIGEST 立论 |
| 三阶段元结构(p05/f14) | INDEX 导航 + DIGEST 结构 |
| 九模式清单(p06) | INDEX 分组 |
| 开新 session(p13) | implementation-plan skill 的 E 段 |
| 廉价保险格言(f15/p17) | DIGEST 结语 + 各 skill I 段依据 |
| 长任务诊断(p18) | DIGEST 诊断 + implementation-plan skill 的 B 段 |
| 从已知起步(f16) | blind-spot-pass skill 的 A1 段 |

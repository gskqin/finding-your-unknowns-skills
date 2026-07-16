---
name: reference-over-description
description: |
  当你无法用语言详细描述想要的行为、样式或交互效果时（"描述不出来/can't describe"、"像XX那样/like X"、"reference/参考"、"源码/source code"），停止描述，转向用一个现成实现作为参考指给 Claude 看。优先级：源码 > 截图 > 文档；源码可跨语言（如 Rust crate 让 Claude 在 TypeScript 里重实现）。指向文件夹并告诉 Claude 找什么。不适用于：能用一句话说清的简单需求；没有现成实现可指的场景（此时用 prototype 或 interview）。
source_book: 《A field guide to Claude Fable: finding your unknowns》 Thariq Shihipar
source_chapter: Pre-implementation / References
tags: [decision-framework, reference, source-code, specification-by-example]
related_skills:
  - slug: starting-point-context
    relation: depends-on
  - slug: prototype-unknown-knowns
    relation: contrasts-with
---

# Reference 代替描述

## R - 原文 (Reading)

> "Sometimes you can't describe what you want in detail. In this case, the best approach is a reference. While you can include diagrams, documentation or pictures, the absolute best reference is source code. If you have a library that implements something in a certain way or a design component you really like, just point Fable at the folder and tell it what to look for, even if it's in a different language. This provides Claude much richer detail around the markup and structure, compared to a screenshot."
>
> - Thariq Shihipar, Pre-implementation / References

---

## I - 方法论骨架 (Interpretation)

当你发现自己费力用语言描述某个行为、样式或交互效果却始终词不达意时，reference（参考）是描述的替代方案。
核心优先级：源码 > 截图/图 > 文档——源码携带最丰富的 markup 和结构细节，远胜截图。
操作极简：指向一个已实现你想要行为的库或组件所在的文件夹，告诉 Claude 要找什么，即使源码是不同语言（如 Rust crate 的语义可让 Claude 在 TypeScript 中重实现）。
reference 解决的是 unknown knowns 的一类子问题——"我知道我要什么但说不出来"，
此时不再硬描述，而是用现成物让 Claude 自己读出你无法表达的细节。
关键不在"附上资料"，而在"描述失败时切换为指向现成物"这个动作本身。

---

## A1 - 书中的应用 (Past Application)

### 案例 1: Rust crate 的交互效果重实现为 TypeScript（作者建议用法，无亲自案例）

- **问题**: 想要某个 Rust crate 实现的交互效果，但无法用语言精确描述该效果的细节（动画时序、状态流转、边界处理），需要在 TypeScript 项目中复现
- **方法论的使用**: 停止描述，指向该 Rust crate 的源码文件夹，告诉 Claude 要找什么（如"看它的状态机实现和动画时序逻辑"），让 Claude 直接读源码理解目标行为，即使源码语言（Rust）与目标语言（TypeScript）不同
- **结论**: 源码比截图或文档提供了更丰富的 markup 和结构信息，Claude 能从中提取你无法用语言表达的实现细节，跨语言不构成障碍
- **结果**: 作者在文中以此作为 reference 模式的示意用法，未记录具体亲自执行结果。本案例为作者建议的典型用法，非已验证的亲自实践——verified.md 标注 V08 的 V1 跨域验证为"证据中等，缺 Fable 案例直接应用"

---

## A2 - 触发场景 (Future Trigger) ★

### 用户会在什么情境下需要这个 skill?

1. 想要复现某个库/组件的交互效果或行为，但说不清细节（动画时序、状态流转、错误处理方式）
2. 看到一个喜欢的 UI/设计，截图给 Claude 但它反复做不出你要的感觉，你想用源码级别的参考替代截图
3. 需要在不同语言/框架间移植某段行为逻辑（如 Rust->TS、Python->Go），但描述不出语义细节
4. 你心里有“像 XX 那样”的参照物，但 XX 是一个现成项目/库而非一句话能描述的特征
5. 想要复刻某份胜诉判决书的论证结构来写代理词/答辩状，但描述不出“那种论证节奏与举证编排”——直接把判决书指给 Claude 学（法律）
6. 看到竞品的商业提案或合同条款结构很好，想模仿但说不清“那个框架感”——把竞品文档指给 Claude 参考（商业）

### 语言信号 (用户的话里出现这些就应激活)

- "描述不出来 / 我说不清 / can't describe / can't put into words"
- "像XX那样 / like X / make it like [library]"
- "reference / 参考 / 参照"
- "源码 / source code / 看它的实现"
- "截图给了但它还是不懂 / screenshot isn't enough"

### 与相邻 skill 的区分

- 与 `prototype-unknown-knowns` 的区别: reference 是指向一个**现成已有**的实现让 Claude 读中学，解决"我知道要什么但描述不出"；prototype 是让 Claude **新建多个**不同方向的原型让你反应，解决"看到才知道我要什么"。前者物已存在，后者物待生成。判断信号：你心里有没有一个"像 XX 那样"的具体参照物——有则 reference，没有则 prototype
- 与 `brainstorm-scope` 的区别: brainstorm 是发散探索"该做什么/scope 多大"，用 intent 校准方向；reference 是收敛到"具体要像什么"，用现成物锚定标准。brainstorm 在方向未定时用，reference 在方向已定但描述不出时用

---

## E - 可执行步骤 (Execution)

当 skill 被激活后, agent 应按以下步骤执行:

1. **识别描述失败**
   - 完成标准: 你发现自己在费力描述某个行为/样式，或反复改 prompt 仍词不达意，或用户说出 trigger 词（"描述不出来/像XX那样/reference/源码"）

2. **寻找现成参考物**
   - 完成标准: 找到一个已实现你想要行为的库、组件或项目文件夹
   - 判停条件: 若找不到任何现成实现可指，则退出本 skill，转用 `prototype-unknown-knowns`（让 Claude 出新原型让你反应）或 `reverse-interview`（让 Claude 问你以暴露 unknowns）

3. **指向文件夹并说明找什么**
   - 完成标准: 把文件夹路径给 Claude，并用一句话说明"看什么"（如"看它的状态机"、"看动画时序逻辑"），即使源码语言与目标不同也直接给——跨语言不构成障碍

### 跨领域应用举例

- **法律**: 想写一份代理词但描述不出想要的论证结构，指向一份同类案件胜诉判决书的 docx/文本，告诉 Claude“看它的请求权基础论证顺序和举证质证编排”，让 Claude 学其论证结构来起草代理词。reference 在此跨域同样成立——判决书的论证逻辑即“源码”，比口头描述“要写得有说服力”丰富得多

---

## B - 边界 (Boundary) ★

### 不要在以下情况使用此 skill

- 能用一句话说清的简单需求——直接说比找参考更快，reference 是描述失败时的替代方案，不是默认动作
- 没有任何现成实现可指——此时该用 prototype（新建原型让你反应）或 interview（让 Claude 问你）
- 需求本身尚未成形、方向未定——此时该用 `brainstorm-scope` 先发散探索

### 作者在书中警告的失败模式

- **ce02 指令太模糊导致 Claude 按行业最佳实践做不合适假设**: 当你描述不出又不给 reference，Claude 会用"行业最佳实践"填补空白，产出"看起来标准但不是你要的"结果。reference 正是对抗这种模糊指令的武器——用现成物替代模糊描述，压缩 Claude 乱假设的空间
- **ce15 保真度不够仍漏 unknown knowns**: reference（尤其源码）比低保真 prototype 提供更丰富的结构和 markup 细节，能在一定程度上弥补 prototype 的保真度缺口。但若 reference 本身与目标场景差异大（如不同领域的库），或源码中混入大量无关逻辑，Claude 仍可能提取不到关键细节

### 作者的盲点 / 时代局限

- **V1 证据中等，无亲自案例**: verified.md 标注 V08 的 V1 跨域验证为"证据中等"，缺 Fable 案例直接应用。A1 段的 Rust->TS 用法是作者建议的示意，非已验证的亲自实践，实际效果未经验证
- **假设用户能找到合适的 reference**: 作者假设用户手上总有"一个实现了你想要行为的库或组件"可指。现实中，如果你要做的是全新东西，或参考物分散在多个项目中难以定位，reference 模式就无法直接启动
- **源码可读性假设**: 作者假设 Claude 能从源码中准确提取意图。但若源码本身复杂、缺乏注释、或实现混入了大量无关逻辑，Claude 可能提取出错意图，reference 反而误导——作者未讨论这条风险
- **立场盲点（来自 BOOK_OVERVIEW 批判）**: 作者是 Anthropic 员工，把"描述不出"归因为用户侧的 unknowns 管理不足，淡化了模型自身理解能力可能是瓶颈之一

### 容易混淆的邻近方法论

- **prototype-unknown-knowns**: 两者都处理"说不出来"的偏好，但 reference 用现成物、prototype 造新物。混淆会导致：明明有现成参考却让 Claude 从零造原型（浪费），或明明没有参考却硬找（找不到还卡着）
- **brainstorm-scope**: brainstorm 探索“做什么”，reference 锚定“像什么”。若连方向都没定就急着找 reference，会把 scope 锁死在一个未必对的方向上

### 外部验证提醒

reference 让 Claude 学现成实现的语义，**不验证其正确性**。若参考源本身有错或过时（如被撤销的判例、已被修订的法条、过时的 API 用法），Claude 会继承这些错误。关键场景需先核实参考源的权威性与时效性，再让 Claude 学习——reference 解决“描述不出”，不解决“参考源靠不靠谱”。

---

## 相关 skills (阶段 3 填充)

- depends-on: `starting-point-context`
- contrasts-with: `prototype-unknown-knowns`（指现成实现让 Claude 学 vs 出多个新原型让你反应）

---

## 审计信息

- **验证通过**: V1 ✓ (证据中等) / V2 ✓ / V3 ✓
- **测试通过率**: 待测
- **蒸馏时间**: 2026-07-16

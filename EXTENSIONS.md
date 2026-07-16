# 扩展路线图 - 从 Thinking Skills 到完整 Agent 框架

> 本仓库的定位是**底层思维技能库(Thinking Skills)**--教 AI 在动手前发现 unknowns、识别盲点、追问需求。它**不是完整的 Agent 框架**。
>
> 社区反馈指出:从"发现未知"到"完整闭环"还差几层。本文说明缺口与扩展方向,供想在此基础上构建完整框架的人参考。

## 本仓库覆盖了什么(原文蒸馏范围)

Anthropic 博客《finding your unknowns》的核心方法论:3 个元原则 + 9 个发现/处理 unknowns 的模式。这些 skill 解决"动手前怎么发现未知、怎么澄清需求、怎么留痕"。

## 缺口(社区反馈指出,原文未覆盖)

| 缺口 | 说明 | 本仓库现状 |
|---|---|---|
| Verification Loop | 发现 unknown 后,需要 Search->Evidence->Verify 闭环 | 未覆盖。`blind-spot-pass`/`reference` 的 B 段提醒了"需外部验证",但没做成 skill |
| Adversarial Thinking | 反方/法官/竞争对手视角审查 | 未覆盖。`quiz-merge-gate` 有"考自己"的对抗性,但无多视角审查 |
| Meta Reflection | "我是不是问错问题/方向错了" | 部分覆盖。`unknowns-tetrachotomy`/`starting-point-context` 强化了"unknowns 可能否定问题本身" |
| Long-term Memory | 历史经验/案例/失败的 Knowledge Evolution | 未覆盖。skill 无状态。可结合 darwin-skill 进化 |
| Domain Knowledge | 行业特化(法律时效/医学证据等级/商业模式) | 未覆盖。本仓库是通用方法论,加举例帮助迁移,但不内置 checklist |

## 扩展为完整 Agent 框架的 9 步流程

```
User Request
      │
      ▼
① Interview              ← reverse-interview skill ✅
      │
      ▼
② Unknown Discovery      ← unknowns-tetrachotomy skill ✅
      │
      ▼
③ Blindspot Pass         ← blind-spot-pass skill ✅
      │
      ▼
④ Research / Search      ← 证据收集(本仓库未覆盖,需扩展)
      │
      ▼
⑤ Verification           ← 事实与证据验证(本仓库未覆盖,需扩展)
      │
      ▼
⑥ Adversarial Review     ← 反方/法官/竞争者视角(未覆盖,可结合模拟法庭)
      │
      ▼
⑦ Self Reflection        ← quiz-merge-gate skill ✅(meta reflection 需扩展)
      │
      ▼
⑧ Final Answer
      │
      ▼
⑨ Memory Update          ← 沉淀经验(未覆盖,可结合 darwin-skill 进化)
```

✅ = 本仓库已覆盖的层;其余层需在此基础上扩展。

## 各缺口的扩展建议

- **④ Research / ⑤ Verification**:新增搜索 + 事实核查 skill。要求 AI 引用来源、标注证据等级、冲突时更新。关键事实(法律条文、医学指南)必须用权威源(MCP/知识库)外部验证,不盲信 Claude 输出。
- **⑥ Adversarial Review**:让 AI 切换视角审查自己的产出(如果我是对方律师/法官/竞争对手/审计,会怎么攻)。可参考"模拟法庭"类对抗框架,或用 nuwa-skill 蒸馏对抗思维的人。
- **⑨ Memory Update**:用 darwin-skill 对 skill 做 ratcheting 自动进化(本仓库每个 skill 都带 `test-prompts.json`,可直接接入 darwin)。长期案例库用外部知识库。

## 领域特化建议

本仓库是通用方法论。落地到具体领域时,建议在 B 段(边界)补领域 checklist:

- **法律**:举证责任 / 法律依据 / 程序合法性 / 时效 / 类案检索(可用 pkulaw 等 MCP)
- **商业**:商业模式 / 现金流 / 竞争壁垒 / 市场验证
- **医学**:证据等级 / RCT / 临床指南 / 适应症

加 checklist 的方式:不是塞进现有 skill(会污染通用骨架),而是**新建领域特化 skill** 组合本仓库的通用 skill 使用。

## 边界声明

以上扩展是"基于本 Thinking Skills 构建的完整 Agent 框架",**不是本仓库的蒸馏范围**(本仓库只蒸馏 Anthropic 博客原文方法论)。但本仓库的 12 个 skill 可作为完整框架的 ①②③⑦ 层直接复用。

欢迎在这些问题上贡献 PR:新增 Verification/Adversarial skill、领域 checklist、Memory 集成方案。
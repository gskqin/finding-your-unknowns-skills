# 找出你不知道的 - Skill Index

> 本书由 cangjie-skill 蒸馏, 共产出 **12** 个 skills。
> 处理时间: 2026-07-16

## 关于这本书

- **标题**: A field guide to Claude Fable: finding your unknowns(找出你不知道的)
- **作者**: Thariq Shihipar(member of technical staff, Anthropic)
- **发布时间**: 2026-07-06(约 5 分钟博客)
- **一句话主旨**: 与强 AI agent 协作时,工作质量瓶颈已转移到"你识别和澄清 unknowns(未知)的能力",作者给了一套实现前/中/后系统发现 unknowns 的模式集。
- **整书理解**: 见 [BOOK_OVERVIEW.md](./BOOK_OVERVIEW.md)
- **精华长文**(不读全书看这篇): [DIGEST.md](./DIGEST.md)(阶段5 产出)
- **术语词典**: 见 [GLOSSARY.md](./GLOSSARY.md)

---

## Skill 列表 (按主题分组)

### 元层 - 框架与原则(3 个)

- [`unknowns-tetrachotomy`](./unknowns-tetrachotomy/SKILL.md) - 未知四分类,先分类再为每类选发现模式(导航框架)
- [`instruction-calibration`](./instruction-calibration/SKILL.md) - 指令太具体/太模糊两头失败的校准(元原则)
- [`starting-point-context`](./starting-point-context/SKILL.md) - 给 Claude 起点上下文当 thought partner(所有模式前置元原则)

### Pre-implementation - 实现前模式(6 个)

- [`blind-spot-pass`](./blind-spot-pass/SKILL.md) - 找 unknown unknowns,字面词触发(针对 UU)
- [`brainstorm-scope`](./brainstorm-scope/SKILL.md) - 双向校准防 scope 过窄/过宽
- [`prototype-unknown-knowns`](./prototype-unknown-knowns/SKILL.md) - 廉价暴露"看到才知道"的隐性偏好(针对 UK)
- [`reverse-interview`](./reverse-interview/SKILL.md) - Claude 反向访谈你暴露 unknowns(针对 KU)
- [`reference-over-description`](./reference-over-description/SKILL.md) - 源码>截图>文档,描述不出时用现成物
- [`implementation-plan-volatile-first`](./implementation-plan-volatile-first/SKILL.md) - 易变在前、机械在后

### During implementation - 实现中模式(1 个)

- [`implementation-notes-deviation`](./implementation-notes-deviation/SKILL.md) - 偏离选保守+记 Deviations+继续

### Post implementation - 实现后模式(2 个)

- [`pitch-explainer-handoff`](./pitch-explainer-handoff/SKILL.md) - 复用 unknowns 发现过程加速评审/审批
- [`quiz-merge-gate`](./quiz-merge-gate/SKILL.md) - perfectly 通过 quiz 才 merge

---

## 引用图

```mermaid
graph LR
    subgraph 元层
        SPC[starting-point-context]
        TET[unknowns-tetrachotomy]
        IC[instruction-calibration]
    end
    subgraph Pre实现前
        BSP[blind-spot-pass]
        BS[brainstorm-scope]
        PT[prototype-unknown-knowns]
        RI[reverse-interview]
        RD[reference-over-description]
        IP[implementation-plan-volatile-first]
    end
    subgraph During实现中
        IN[implementation-notes-deviation]
    end
    subgraph Post实现后
        PE[pitch-explainer-handoff]
        QM[quiz-merge-gate]
    end

    SPC -->|前置| BSP
    SPC -->|前置| BS
    TET -->|导航UU| BSP
    TET -->|导航UK| PT
    TET -->|导航KU| RI
    BS -->|收敛后| IP
    RI -->|澄清后| IP
    IP -->|偏离基准| IN
    IP -->|验证| QM
    IN -->|交付素材| PE
    IN -->|考你| QM

    BSP -.->|对比 UU/KU| RI
    BSP -.->|对比 UU/UK| PT
    BS -.->|对比 发散/收敛| IP
    PE -.->|对比 别人/自己| QM
    SPC -.->|互补| IC
```

图例:
- `-->` depends-on(A 的使用前提是先理解 B)
- `-.->` contrasts-with(A 和 B 是可选方案,看情境选)
- `===>` composes-with(A 和 B 经常配合使用,图中省略以保持清晰,详见各 skill 的"相关 skills"段)

---

## 推荐学习顺序

(从依赖图的叶子节点开始,向上;大致对应一次协作的时间线:开头交代起点 -> 分类 -> 实现前探测 -> 实现中纠偏 -> 实现后验证)

1. **`starting-point-context`** - 最基础,所有模式的前置(开头先交代"我是谁、我在哪")
2. **`unknowns-tetrachotomy`** - 分类框架,判断当前 unknown 属于哪类再选模式
3. **`instruction-calibration`** - 元原则,下指令时校准具体度
4. **`blind-spot-pass`** - 进入陌生领域/连问什么都不知道时(UU)
5. **`prototype-unknown-knowns`** - 心里有偏好但说不出来时(UK)
6. **`reverse-interview`** - brainstorm 后仍有 unknowns 残留时(KU)
7. **`brainstorm-scope`** - 需求可大可小时定 scope
8. **`reference-over-description`** - 描述不出想要什么时用现成物
9. **`implementation-plan-volatile-first`** - 收敛后准备实现,聚焦易变部分出 plan
10. **`implementation-notes-deviation`** - 实现中遇到 edge case 偏离计划时
11. **`pitch-explainer-handoff`** - 交付时帮评审者从同一起点理解
12. **`quiz-merge-gate`** - 合并/定稿前考自己确认理解

---

## 安装使用

本目录是构建产物,宿主(Claude Code / Cursor)不会从这里加载 skill。要让 agent 真正调用,把 skill 目录复制到宿主的 skills 目录:

```bash
# 用户级(所有项目可用)
cp -r unknowns-tetrachotomy ~/.claude/skills/
# ...对其余 11 个同理

# 或项目级
cp -r unknowns-tetrachotomy <project>/.claude/skills/    # Claude Code
cp -r unknowns-tetrachotomy <project>/.cursor/skills/    # Cursor
```

(阶段5 交付时会询问安装位置并执行)

---

## 接入 darwin-skill

所有 skill 均带有 `test-prompts.json`(darwin-skill 兼容格式,阶段4 产出),可直接接入自动进化:

```
darwin evolve books/找出你不知道的/
```

---

## 审计轨迹

- 候选单元池: [candidates/](./candidates/)(framework 16 + principle 19 + case 10 + counter-example 16 + glossary 15 = 76 条)
- 被淘汰的候选(含原因): [rejected/REJECTED.md](./rejected/REJECTED.md)(9 个降级到 DIGEST/INDEX/GLOSSARY)
- 通过三重验证的单元: [verified.md](./verified.md)(12 个)
- BOOK_OVERVIEW: [BOOK_OVERVIEW.md](./BOOK_OVERVIEW.md)
- 术语词典: [GLOSSARY.md](./GLOSSARY.md)

# Antigravity 内置 Swarm Skill 研究

研究 Google Antigravity 随产品发布在 `~/.gemini/antigravity/builtin/skills/` 下的 swarm 技能组，弄清各 Skill 分别针对什么场景、彼此如何分工、规则背后的成本模型是什么，为本仓库的多智能体编排 Skill 提供参照。

## 研究边界

- 事实源是本机该目录下五个 `SKILL.md` 原文，全程只读，未修改任何 Antigravity 文件。
- 研究对象是 Skill 文本本身。Swarm 的 board、`swarm`／`post_message`／`read_board`／`swarm_wait` 工具实现与 `<swarm_worker>` 注入块都在 Antigravity 插件与宿主侧，本次不可见，其真实行为只按 Skill 文本的自述记录，属未验证。
- 未运行 `/swarm`，未启动任何 swarm 会话，本目录全部结论都是静态阅读分析，不含运行时验证。
- 同目录其余 12 个技能全文无 `swarm` 引用，因此 swarm 组是自闭合的，不在本次范围内展开。

## 时间线

| 日期 | 阶段 | 记录 | 阶段结果 |
|---|---|---|---|
| 2026-12-15 | 事实基线取证 | [01-事实基线.md](01-事实基线.md) | 确认五个文件的构成、调用闸门、对外工具面与成员状态机；发现其中两个对外声明同一个 Skill 名 `swarm` |
| 2026-12-15 | 角色与场景分析 | [02-角色与场景分析.md](02-角色与场景分析.md) | 归纳出「推进／活性／可读性」三条正交职责轴，并确认唤醒成本模型是所有规则的共同来源 |
| 2026-12-15 | 变体差异与冲突点 | [03-变体差异与冲突点.md](03-变体差异与冲突点.md) | 量化两版 `swarm` 的正文分叉；定位 `swarm_narrator` 与 `swarm_pane` 的指令直接对撞 |
| 2026-12-15 | 中文分段转译与评价 | [04-中文分段解读与评价.md](04-中文分段解读与评价.md) | 按原文小节顺序给出中文职责说明与逐段评价，并汇总可迁移做法与脆弱点 |

## 结论摘要

- 五个文件不是五个并列 Skill：对外只有**一个**名为 `swarm` 的入口，它有两份互斥的编排文本；另外三个是只允许被点名加载的角色或展示 Skill。
- 场景按"谁加载"切分：协调者（`native_swarm` 或 `native_swarm_coordination`）、停滞哨兵（`swarm_monitor`）、Overview 维护者（`swarm_narrator`）、Overview 替代方案（`swarm_pane`）。
- 整套规则的真正约束是**唤醒成本**：每个 `@mention` 消耗被点名者一个 turn，每个空闲 worker 持续计费，等待本身免费。因此协调者被禁止亲自执行、narrator 与 monitor 被禁止正常发言、`kill` 不能当暂停用。
- 与本仓库 `herdr-parallel-orchestration` 在"协调者该不该动手"上给出相反答案，差异根源是协作介质（共享黑板 vs 可见终端），见 [02-角色与场景分析.md](02-角色与场景分析.md) 末节。
- 五份英文原文的逐段中文职责说明与逐段评价见 [04-中文分段解读与评价.md](04-中文分段解读与评价.md)。

## 结构关系

```mermaid
flowchart TD
    USER["用户显式调用 /swarm"]
    ENTRY["skill: swarm（入口）<br/>实现一 native_swarm<br/>实现二 native_swarm_coordination"]
    COORD["swarm coordinator<br/>只通过 board 四工具协调"]
    WORKERS["task workers<br/>各自独立会话，own 一片文件"]
    VERIF["verifier workers<br/>只报告不修改"]
    HELPERS["worker 自加的 helper<br/>向 adder 汇报"]
    MON["swarm_monitor 角色<br/>定时检测停滞"]
    NAR["swarm_narrator 角色<br/>写 view.json 供 Swarm UI"]
    PANE["swarm_pane 方案<br/>协调者自写 plan.json 取代 narrator"]
    BOARD[("共享 message board<br/>持久、有序、全员可读")]

    USER --> ENTRY --> COORD
    COORD -->|"add + 公开 brief"| WORKERS
    COORD --> VERIF
    WORKERS --> HELPERS
    WORKERS --- BOARD
    COORD --- BOARD
    VERIF --- BOARD
    MON -->|"仅破停滞时点名一人"| BOARD
    COORD -.->|"条件满足时创建"| MON
    COORD -.->|"条件满足时创建"| NAR
    NAR -->|"读 board，写文件，绝不上 board"| BOARD
    COORD -.->|"UI 类任务改用此方案"| PANE
    PANE -.->|"与 narrator 互斥"| NAR
```

## 事实源

- `~/.gemini/antigravity/builtin/skills/native_swarm/SKILL.md`
- `~/.gemini/antigravity/builtin/skills/native_swarm_coordination/SKILL.md`
- `~/.gemini/antigravity/builtin/skills/swarm_monitor/SKILL.md`
- `~/.gemini/antigravity/builtin/skills/swarm_narrator/SKILL.md`
- `~/.gemini/antigravity/builtin/skills/swarm_pane/SKILL.md`

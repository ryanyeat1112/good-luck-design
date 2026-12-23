# good-luck-design（好运设计）

An Agent Skill for hit-driven goals: turn one big, slow bet into many cheap, survivable, visible attempts, without fooling yourself with the math.

一个 Agent Skill：在“少数成功的回报远大于多次廉价失败的成本”的场景里（独立项目、开源、内容、科研套磁、申请等），把一次性憋大招，改成多次低成本、可承受、公开可见的尝试；同时把数学假设摆上桌面，不自我欺骗。

## What it does / 它做什么

- **Fit check / 适用性检查**：先判断问题属于幂律（重尾）、门槛型还是线性领域；只有幂律部分才适合“多次廉价下注”。
- **Floor first / 先守底线**：钱、健康、睡眠、学业、签证身份、重要关系，任何可能击穿底线的选项先砍掉或缩小。
- **Honest odds / 诚实的概率**：`P(至少命中一次) = 1 − (1 − p)^N` 只在尝试相互独立、p 已知时成立。同一个人的尝试往往一起失败，所以公式给出的是上限；每个数字都标成假设，并给出敏感性。
- **Barbell & scoping / 杠铃与切范围**：约 80% 守底盘、20% 做小而可见、可复用的下注；迭代周期按领域调整（软件 1–3 周，硬件 4–8 周，科研约每月一个里程碑）。
- **Two-level stop rules / 两层止损**：每次下注开始前先写好止损线（看哪个领先指标、到什么水平、截止哪天），停掉的下注进搁置清单，卡点变了才重启；整体策略每约 5 次或 2 个月复盘一次，指标长期不动就换方向，而不是默认“继续发”。

## When not to use / 不适用

Health, legal, investing or money-management decisions, relationship decisions, crises or burnout, and pure threshold goals (exams, GPA cutoffs, visa paperwork) beyond setting a pass line.

健康、法律、投资理财、感情决策，以及危机或过劳状态，都不适用。纯门槛型目标（考试、绩点线、签证材料）只用它来定一条“过线即止”的线，不套用整套框架。

## Files / 文件

```
good-luck-design/
├── SKILL.md                         # trigger description + workflow + output rules
└── references/
    └── decision-templates.md        # fit check, 5 gates, option matrix, odds table, review and shelf log
```

## Install / 安装

- **Claude Code**: copy the `good-luck-design/` folder into `~/.claude/skills/` (personal) or `.claude/skills/` in a project.
- **Claude app**: zip the `good-luck-design/` folder and upload it as a skill, where your plan and organization allow custom skills.
- **Other agents** that read `SKILL.md`-style skills: point them at the same folder.

使用 Claude Code：把 `good-luck-design/` 文件夹复制到 `~/.claude/skills/`（个人）或项目里的 `.claude/skills/`。使用 Claude 应用：把该文件夹打包成 zip 后作为 skill 上传（需你的套餐和组织允许自定义 skill）。

## Caveats / 声明

This is a thinking lens, not financial, legal or career advice. Probabilities it produces are only as good as the assumptions behind them; survivor stories (indie hackers, big tech bets) illustrate the structure, not the odds. Visa and policy facts change often and should be checked at the time of use.

这只是一个思考框架，不构成财务、法律或职业建议。它给出的概率取决于背后的假设；独立开发者、大公司下注这类成功故事只说明结构，不代表概率。签证和政策信息变化很快，使用时请重新核实。

## Name / 命名

Named after Shi Tiesheng's essay 《好运设计》, which, after trying to design a perfectly lucky life, places good luck in the process rather than the outcome. The skill uses that idea to make repeated failure bearable, not to explain away clear negative signal.

命名来自史铁生的散文《好运设计》：文章试图设计一个完美幸运的人生，最终把好运落在过程本身而非结果上。这个 skill 借这个想法让人扛得住反复失败，但不用它来无视明确的负面信号。

## License

MIT

# 像素传染 V3 — 双树战争（激进实验版）

> 激进实验版：起点 Y 可不同；有只会直线冲撞的蠢虫、每方最多2名强个体冠军；普通士兵更少但更强；进攻/游击会佯攻、突袭和走侧翼。原版保持原规则，地址：https://chaojidafanshu.github.io/pixel-infection/ 。本版用于对比实验，不替换原版。

V3 是“像素传染”的当前实现。它是一个单文件 Canvas/JS 模拟：两棵固定的树在 180×180 环面陆地上生长、争夺领土、生产士兵、修建建筑并互相消耗。V1/V2 是独立保留分支，不覆盖。

当前主文件是 [index.html](index.html)，没有依赖、没有构建步骤。

## 实验版改动

- 起点：随机/手动都允许双方 Y 不同；列仍左右镜像；手动双方 Y 可编辑。
- 兵种：基础 HP `[7,10,6,1,1,11,2,6,12,5]`（最后是蠢虫）；近战伤害 `[2,3,2,1,1,3,1,2,4,2]`；移动间隔 `[4,2,3,5,4,6,4,5,7,2]` tick/步；攻坚/射手/爆破射手伤害也上调。
- 蠢虫：工厂每 90 tick 产出 2 只，每方最多 8 只；5 HP、2 伤害、2 tick/步；不排队、不寻路、不进 AI 编制，战争期只朝最近敌核/敌巢/结构/士兵直线冲撞（无视树叶），和平期不出巢。
- 冠军：每方同时最多 2 名攻坚兵冠军，基础攻坚兵 +40 HP、+5 伤害、体型放大、金冠；阵亡后每 900 tick 补到 2 名。精锐 +4 HP、+2 伤害、20% 概率。
- 数量：普通士兵初始 4、出生间隔 30、攻击波上限 10；没有普通兵硬上限（`animalCap` 仍为 Infinity），数量由 energy、brood、出生间隔和攻击波共同决定。冠军每方 2 名、蠢虫每方 8 只是强个体/虫群的设计目标，不是普通士兵的人数上限。
- 驻军：守卫到达岗位休息点后稳定休息；只有岗位结构被毁才回 home，不再在岗位/家两个休息点之间来回抖动。
- 外观：9 个兵种有不同体型、头饰、背包装备和武器轮廓；蠢虫是分节虫形，冠军有金冠和更大体型。
- AI：进攻/游击分主攻/佯攻/突袭；佯攻打高防高价值目标，突袭打低防经济/炮塔；佯攻/突袭先走偏离直路的侧翼 via；目标评分按 9×9 扇区防守密度，不再只看最近距离。三队按 squad 路由（激进时忽略生产 frontSector），不会全部被吸到同一目标。激进计划锁定 180 tick，ThinkTank 不再覆盖激进三轴；到达 via 后锁定，不再来回；健康士兵不再每次受击就后退，HP≤45% 才撤，撤退时把敌炮/弩塔/远程单位当威胁并保持 40 tick。

## 运行

直接打开 `index.html`。如果浏览器限制本地文件，在当前目录运行：

```bash
python -m http.server 8000
```

然后打开 `http://localhost:8000/`。

本仓库只包含 V3；V1/V2 不在本仓库。

## 界面

- 顶部控制栏：开始交战、暂停/继续、重置场景、换种子、速度、游戏说明。
- 当前 Seed 显示在“轮次”旁边；换种子会随机重开地图。
- 地图右侧的战况栏里，青栎/赤枫两列并排；手动增援和工事按钮在各自的阵营面板里。
- 全局轮次、Seed 和事件日志在战况栏下方。
- “游戏说明”按钮打开规则、图例、起点设置和调试项；主界面不直接显示长规则。
- 每个阵营面板的“详细状态”默认折叠。

## 当前规则摘要

### 地图与目标

- 180×180 全陆地环面，无海洋；默认视野约 120×120。
- 实验版双方起点列左右镜像、Y 可不同；随机模式距离约 40–50 格。
- 胜利看全部活体灭绝：一方的主核、枝、叶、工厂、士兵、孢子都归零；静态结构不计为活着。
- 胜利后不再播放重炮庆祝：胜者城市解除能源/领土/道路/建设半径限制，继续疯狂扩张；败者冻结，手动增援与工事被拒绝。
- 开局 3000 tick 停战；点击顶部“开始交战”可跳过停战，立即开战。实验场和“全工种模拟战斗”豁免。

### 两棵树与繁殖

- 核永久固定；主核/主工厂与分工厂共同构成层级。
- 孢子是唯一繁殖来源，由成熟叶簇和根尖产生；新核只能由孢子萌发。
- 死组织不复活；没有移动核、P 核或复活主干。
- 主工厂被毁时由最老分工厂继承；主核失去时主工厂就近重新绑定核心。

### 九个工种

| 工种 | HP | 主要职责 |
|---|---:|---|
| 步兵 | 4 | 工厂/城步兵、预备队、巡逻 |
| 突击兵 | 7 | 近战攻击、目标推进 |
| 爆破兵 | 5 | 爆炸拆除与范围伤害 |
| 施工兵 | 1 | 施工与维修 |
| 维修兵 | 1 | 工厂间维修/支援 |
| 攻坚兵 | 7 | 远程拆除方块/炮台 |
| 工程兵 | 2 | 筑造、结构维修 |
| 射手 | 5 | 远程反士兵 |
| 爆破射手 | 8 | 远程、范围溅射、兼顾结构与士兵 |

士兵由工厂生产，不自行繁殖。没有侦察兵、新兵种或巨型单位。

### 战术编制（role quota）

- 生产不再使用“固定最低编制 + 固定分支”：`roleQuota(f)` 按 strategy、敌方可打击结构/士兵数量、防御子脑的 `coverage/corePressure/signals` 给出 guard/engineer/worker/carrier/raider/bomber/siege/spitter/heavy 的目标数；`roleQuota(f, frontSector)` 可消费对应 9×9 扇区的 `frontProfiles`；`chooseRole` 现在通过 `frontSectorForProduction` 选择总缺口最大的 front 调用它，而不是固定主目标扇区。另有 `frontPools`：每个 9×9 扇区独立记录 pressure、size、target 角色数、assigned 名单计数、roleDeficit、`productionBudget`（按 75% 阵营可用能量与 pressure 份额分配的扇区生产能量，最低 4 energy）和 `commander` 元数据（`front:<sector>`，含目标落在该扇区的 TACTICAL ATTACK commandIds，以及来自 defenseAllocation 的 defenseBudget/defenseWeight）；战斗兵出生会从所选 front 的 productionBudget 扣款，所有 front 预算耗尽后拒绝继续生产战斗兵（非战斗兵不受此预算限制）；生产先选缺口最大的 front 计算 roleQuota，战斗兵出生时再按目标角色缺口分配到某个 front，`a.frontSector` 记录所属 front，`battleAxisFor` 会优先选择目标落在该扇区的 TACTICAL ATTACK 命令；没有匹配攻击命令时，若该扇区有局部 `frontCommandRoots`，单位会使用该扇区的局部命令目标。活跃扇区（最多 3 个）会生成独立 STRATEGIC DEFEND root + TACTICAL DEFEND 子命令，目标是扇区中心；扇区安静后取消根与子命令。commander 已带扇区的 defenseBudget/defenseWeight，front 还有 productionBudget；它仍是第一版：还没有独立建设预算。
- `guardTarget` 按姿态变化：attack 低、guerrilla 次低、balanced 中性、defend 高；同时读取防御子脑，coverage 空缺/核心危急/结构信号高时把目标拉回去。最低守卫由兵营驻军容量、核心、重炮和少量常备兵共同保底，不会被 attack 清零。
- `engineerTarget` 同样按 attack/guerrilla/defend 调整，维修积压会提高目标；维修子系统仍可继续叠加维修压力。
- quota 不是强制动作：生产仍受能量、工坊和局部敌情约束；局部敌情、敌人堡垒、损坏结构、计划未完成等只改变“先补哪个缺口”的权重。
- `getRoleQuotas()` 返回每方 quota、姿态、敌人压力/结构数、share 与 guard/engineer 系数；`getFrontProfiles()` 返回 81 个 9×9 扇区的 own/enemy 单位、结构、核心、信号、pressure、axes 和 roleDemand；`getFrontPools()` 返回每扇区的 target/assigned/roleDeficit/productionBudget/commander；`front-role-quota` 覆盖扇区局部敌人结构提高 siege 份额，`front-pool` 覆盖新兵按缺口分到 front，`front-command` 覆盖活跃扇区局部 DEFEND 命令根的创建与清理。`getGuardRecall()` 返回当前召回比例、已召回人数、巡逻/驻军人数。`carrier-no-donor`、`role-posture`、`role-recall` 覆盖最低物流编制、姿态/防御约束与部分召回。

### 当前脑层分工

- `TreeBrain`：战略目标、policy、预算/储备、战役目标、major-offensive 项目、进攻波次。
- `领域子脑`：每方 economy / defense / operations / horizon 四个专职子脑，每个 tick 汇总不同时间/空间尺度：前三个每 60 tick 看当前/局部，horizon 每 300 tick 存快照并回看 1800 tick、9×9 空间扇区。它们产出独立轴并通过 `brainMessages` 定向与其他脑沟通；不拥有最终决策权。见下文。
- `GrandBrain`：消费领域子脑的实力/节奏/压力/势头（其中节奏、压力来自子脑轴）、economy 的资源约束和 horizon 的长期相位；horizon deadlock 时惩罚当前策略偏置并提高探索。用试错奖励修改 balanced/attack/defend/guerrilla 权重并锁定策略；维护 enemy intel。实力优势与节奏僵持可同时出现。
- `ThinkTank`：候选目标/路径风险评估、弱点与经济目标、目标停滞记忆、`press / switch / retarget / hold` 建议、三轴改写、己方暴露点与炮位调整；向 grand/tree/front/city 广播目标诊断，并接受四脑回执。
- `FrontBrain`：battle plan、三条进入轴、SquadGroup、攻击信号派兵。
- `CityBrain`：每城七类顾问 + CityCouncil，处理城市结构和本地预算。
- `战地汇报`：unit / squad / structure 向 FrontBrain 汇报，属于反馈通道而不是第六个脑；FrontBrain 分诊后再把摘要交给 CityBrain / TreeBrain / GrandBrain。见下文。

七类 CityBrain 顾问：

```text
Defense / Assault / Growth / Energy / Production / Logistics / Patrol
```

Patrol 是步兵的 `patrolDuty` 行为，不是新兵种。

TreeBrain 与 CityBrain 是同级并行层：TreeBrain 用 policy、reserve、目标和项目影响；CityBrain 自行授权本地预算；没有 TreeBrain 的最后审批。

### 核心选址与设施配套

- 核心不再是盲随机落点：`coreSupportScore` 在候选位置评估周边可建设施空间，包括能量站、住房、兵营、工坊、重炮、弩塔，以及现有设施、附近工厂和敌方压力。
- 孢子落点不再是纯随机：`sporeSpot` 读取 TreeBrain `corePlacementPlan` 的姿态/紧急度/目标，按己方领土、核心密度、支援设施、敌方压力、目标方向和 immediate core/turret 可行性打分；敌方领土、道路、动物占位、已有孢子和占用格直接拒绝。`brains[f].lastSporePick` 记录 mode/emergency/far/origin/chosen/candidates/score/target，`getSporePlacement()` 可审计；候选按 `plantQualityPick` 在高质量区间内加权，保留采样变化。
- 新孢子萌发时在短距离内选择 support 分数最高的空位，至少要有 2 类设施可建设空间；不再把落地格直接当核心。当前 normal 搜索半径仍为 1，emergency 为 8；落点阶段 smarter，萌发阶段仍由 `corePlacementDecision` 检查 support/密度/暴露。
- 起始点按各自 Y 从候选中按 support 分数选取；随机只用于候选采样，最终位置由场地能力决定。
- 核/工厂选址读取 `coreSupport`；没有分工厂、前哨或新城概念；核心不是新建城市，城市只在既有城市内新建结构。
- 所有核心（初始与后续孢子）统一走同一个**原子配套包**生成路径：核心 + 上/下/左/右四座 1×1 小炮；四格必须为空、陆地、无道路、无士兵、非敌方领土；四炮是核心的组成部分，不额外收费；四格不满足则换候选；初始开局核先装炮包，再让开局枝避开炮位。
- 新核落点由 **TreeBrain core plan** 管理，不再让孢子只按局部 support 盲发芽。`corePlacementPlan(f)` 由 strategy 推导 `desired / range`，`corePlacementDecision` 检查 support、密度、暴露度和包格；不再检查新工厂位、贴工厂半径或“必须在工厂范围”，`desired = max(6, nests + cities + 3)` 是软目标（overTarget 只进入审计）。
- 落点范围随 posture 变化：defend 12、balanced 18、guerrilla 20、attack 24；位置不固定。孢子仍在局部选点，但必须通过 TreeBrain 的 placement decision；被拒的孢子继续等待/衰减。
- `core-package` 测试验证核心和四座 T_FORT 小炮同时生成，成本扣 soil，配套位置严格正交。
- `core-support` 调试入口可看到每个核心的设施空间、现有设施、邻近工厂和压力。
- 设施配套包目前是**可选加成**，不是硬性前置；位置不固定，只看半径 20 格内是否存在支持结构：
  - 能量站 + 储能池：能量站容量 +25%；
  - 兵营 + 住房：每座兵营 guard 容量 +1；
  - 工坊 + 能量站：每座工坊 engineer 容量 +1；
  - 重炮 + 工坊：重炮伤害 +1。
- `bestCitySite` 会在合法选址中加入 support 权重，让 CityBrain 自动把有配套关系的设施尽量放在一起；`structureReport` 和世界结构报告会带 `support`（package/radius/supports/active/bonus）。
- 支持设施不再完全等玩家或偶然选址：`bestSupportPartnerSite` 会为一个缺少配套的基地结构找最近合法 partner 格，并交给对应 advisor 形成正常提案（Growth→住房、Energy→能量站、Production→工坊；Logistics 在本地电池已满时给储能池传 near 锚点）。它仍经过 CityCouncil 预算和施工队列，不是绕过预算的自动建造。`support-auto` 覆盖“无住房的兵营 → Growth 提 support-house-for-barracks”。

### 实体状态记录

- 士兵有稳定 `id`；每次状态快照（约 40 tick 的决策阶段）刷新 `entityState / stateChangedAt / everPatrol / deadAt`。
- `refreshWorldState()` 生成完整状态快照：
  - animals：阵营、工种、HP、位置、层、home、状态、任务、巡逻、buildJob、repairJob、ai queue/emergency；
  - cores：位置、阵营、type、HP、sugar；
  - nests：owner、royal、homeCore、energy/cap、cells、nextSpawnAt、chamber；2×2 永久工厂，同一城市可多座，但每方仍只有一个城市/CityBrain；
  - spores、structures、cities、projects、attack signals、field summary、subBrains / active brainMessages；
- 快照还记录 `strategy`、每方 `strategyScores`、`field`（战地汇报摘要）与 `fieldVoices`（士兵提案摘要）便于审计。
- 历史只保留最近 24 个压缩摘要（`stateHistory`），完整个体快照保存最近一份 `worldState`。
- 每次记录 stateHistory 时，比较前后完整快照，产生有界 `worldEvents`（最近 1024 条）：`structure-built/lost`、`structure-damaged`、`core-built/lost`、`animal-born/died/role`、`task-changed`、`project-started/status`、`energy-spent`、`signal-created`、`signal-resolved`；命令层另记录 `command-issued/ended`；`getWorldEvents()` 可审计。能量扣款按 snapshot 间隔按 reason 聚合；这已覆盖主要世界事件，但仍未对每一条内部计算/绘制调用做完整事件化。
- 事件开始反向驱动决策：Defense 子脑读取近期己方结构/核心损失，在攻击信号过期后仍提高信号/核心压力；Patrol 在 600 tick 内出现己方损失时提高巡逻兵力比例；ThinkTank 对近期己方损失所在 9×9 扇区施加目标风险惩罚。这些输入都来自 stateHistory 的差分，而不是临时通知。
- `patrolAudit()` 记录 guards、patrolDuty、patrolTasks、everPatrolled、garrisonDuty、everGarrison、garrisonStructures、所属工厂。
- 状态快照除了记录，还通过 worldEvents 差分影响 Defense/Patrol/ThinkTank；patrol/garrison duty 本身会改变步兵任务目标。战地汇报的 task-stuck 仍由 FrontBrain 清路径重试，见下文。
- 最近 6000 tick 审计：青栎 guards 0（步兵已战损），赤枫 guards 2，驻军 2、巡逻 0；步兵不足时不再硬塞巡逻。早期审计曾出现青栎 patrol 2/tasks 2，说明巡逻路径本身有效。

### 驻军

- 步兵可进入 `garrisonDuty`：不是新兵种，只是把步兵从工厂旁/巡逻改派到关键结构；
- 目标优先级：cannon > energy > barracks > workshop > house；兵营每 tier 2 个驻军槽，其余结构 1 个；驻军默认不进入进攻 squad，受击时优先作为增援候选；
- 驻军步兵围绕结构 anchor 的 2 格内站位；结构被摧毁时 duty 清除；
- 驻军可以使用 field reserve，因为驻守在结构旁也是防御；巡逻可分配数会扣除已驻军步兵；
- CityBrain 的 patrol advisor 同时提出 patrol 与 garrison；CityCouncil 不创建新单位、不额外收费；
- `city.garrison`、`city.audit.garrison`、`patrolAudit.garrisonDuty` / `everGarrison` / `garrisonStructures` 可观察；驻军状态会同步清理，不会继续显示已死亡步兵；
- 普通 `attack` 会按比例召回一部分巡逻/非关键驻军；重炮与兵营驻军保留，防御子脑的 `coverage/corePressure/signals` 可以否决或缩小召回比例；major/desperation 才整体释放；`a.frontRecall`、`getGuardRecall()` 可审计；
- 防御预算先按 9×9 扇区战线分组，再按目标类型/HP/伤害/攻击者/未满足缺口权重；核心受重击的战线比普通结构多拿份额。`getBrains().defenseAllocation`、`getAttackSignals().frontKey/defenseWeight/frontBudget/defenseQuota` 可审计；
- 当前测试覆盖：两名步兵分别占据 energy/barracks，且不会叠到同一结构。
- 最近 6000 tick 审计：赤枫 2 名步兵分别驻守 2 个不同结构；青栎无存活步兵，城市 garrison 报告同步为 0，没有残留计数。

### 双脑互相监督（peer supervision）

- CityBrain 每轮写 `city.audit`：`repairBacklog / repairPressure / deferredOffers / offenseDeferred / defenseNeeded / idle / queued / localEnergy`；
- TreeBrain 汇总到 `brain.supervision` 与 `feedback`，并据此计算：

```text
repairPressure → engineerTarget 的维修工程兵增量
city defense/offense demand → defensePriority / cannonReserve / project decision
```

- TreeBrain 把 `strategy` 转成 `guidance`：

```text
attack/defend/guerrilla/balanced → defense/assault/growth/energy/production/logistics/patrol 权重
```

- CityCouncil 用 `guidance` 调整提案优先级，但 TreeBrain 不拥有最终审批权；城市仍自行决定在当前城市内新建结构。
- `brain-supervision` 验证：guidance 随 strategy 改变、CityBrain 的维修/防御/进攻压力反馈会改变 guidance、维修压力能提高 engineerTarget；命令系统另有战略→战役→战术父子树；peer 监督不是命令树本身。
- 6000 tick 审计：双方存活；一方 attack、一方 balanced；city audit 报告了 repairBacklog/deferredOffers/offenseDeferred/defenseNeeded/idle，TreeBrain supervision 与 guidance 已生成并影响下一轮 council 权重。


### 领域子脑与跨脑消息（economy / defense / operations / horizon）

- 每方 `subBrains[f]` 包含四个子脑：`economy`、`defense`、`operations`、`horizon`。它们不是新的动作所有者，只负责把数据压成轴和定向消息；TreeBrain / CityBrain / FrontBrain / GrandBrain 仍掌握各自最终权限。
- 前三个每 60 tick（`SUB_THINK_EVERY`）更新；`horizon` 每 300 tick 抽样，样本最多 10 份，回看 `HORIZON_WINDOW=1800` tick。`updateGrandBrains()` 发现本 tick 尚未更新时会补一次，但同 tick 幂等，不会重复累计。
- 四个子脑输出的轴：

| 子脑 | 轴 |
|---|---|
| economy | `energy` rising/steady/falling；`reserve` deep/thin/empty；`stress` low/medium/high；`repair` clear/queued/backlog；`growth` open/tight/blocked |
| defense | `corePressure` calm/warning/critical；`signals` low/medium/high；`coverage` covered/thin/exposed；`repair` clear/queued/backlog |
| operations | `tempo` …；`target` quiet/unknown/progress/steady/stalled；`attrition` favorable/even/unfavorable；`squads` quiet/progress/mixed/stalled/pressured/steady |
| horizon | `phase` warmup/breakout/collapse/deadlock/grinding/buildup/quiet；`balance` widening/narrowing/flat；`territory` advancing/receding/flat；`space` static/oscillating/moving；`activity` busy/quiet |

- **horizon 的长时/空间判据**：用 `factionPower`、双方领土、核心数、累计击杀/损失和 9×9 扇区（20×20 格/扇区）的历史快照；`territory` 用 % 份额变化而不是单方绝对扩张，避免“两边同时扩张”被误读成突破。`space` 比较各扇区己方领土变化总绝对量（gross）与净变化（net）：net 小、gross 大表示空间振荡。**dynamic equilibrium/deadlock** 的条件是：回看至少 1800 tick、局部仍忙碌（窗口内交战事件 ≥6，或 field 活跃/进展达到阈值）、power 比率变化 <0.04、领土份额变化 <1%、核心份额变化 <2%；不是“某个单位没动”，而是整体在动但状态不变。horizon 不做动作，只提供长窗口轴和消息。
- **消息总线**：`brainMessages[f]` 保存 active，`brainMessageHistory[f]` 保存 resolved 历史；每个 `(from,to,topic)` 同一时刻只有一条 active。消息包含 `level`（info / warn / alert / opportunity）、`summary`、`evidence`、`confidence`、`urgency`、`ackAt/ackBy/ackAction`。源条件消失时进入 history 并标记 `resolved`。
- **定向关系**：
  - economy：`energy-stress` → city/tree/grand；`reserve-low` → tree/grand；`repair-backlog` → city/tree；`growth-blocked` → city/tree。GrandBrain 读取 economy 的 `stress/reserve/repair` 轴改变 attack/balanced/defend 偏置，并通过 `ackBy=grand` 记录收据。
  - defense：`core-threat`、`coverage-gap`、`signal-load` → front/tree/city；`repair-debt` → city/tree。FrontBrain 用它调防御 reserve，TreeBrain 用它调 `reserveEnergy/defensePriority`，CityCouncil 用它提高 defense 优先级。
  - operations：`front-stall` → tree/city；`front-retreat` → front/tree/city；`front-progress` → city；`front-mixed` → tree；`attrition-heavy` → front/tree/city。CityCouncil 用它调整 production/defense/assault 优先级，FrontBrain 在退守或伤亡偏高时保留更多防御兵力。
  - horizon：`macro-deadlock` → grand/thinktank；`macro-breakout`、`macro-collapse` → grand。GrandBrain 在 deadlock 时惩罚当前策略偏置并提高 UCB 探索，breakout/collapse 加 attack/defend 偏置；ThinkTank 在 deadlock 时惩罚上一目标所在 9×9 扇区，并把第二弱点换到不同扇区，避免长期同一战线互刷。两处都写 ack。
  - GrandBrain 的全局节奏/压力来自 operations/defense 的轴，不直接重算全部原始 field/signal；消息和轴都有 evidence，决策侧写 ack 作为接收收据。
- **界面与调试**：面板四轴条下显示子脑摘要（经济压力 / 防务覆盖 / 作战目标 / 长期相位），悬停“实力”可看全部子脑轴；`getSubBrains()`、`getBrainMessages()`、`getSubBrainCapabilities()` 可审计；`worldState` 增加 `subBrains` 与 active `brainMessages`，`stateHistory` 增加子脑摘要。
- **边界**：仍无逐条消息执行权，消息只能改变现有 brain 的优先级/预算/预备队/目标偏置，不创建新动作 owner；子脑目前是每方全局，不是每战线、每班组一份；长期轴仍需更多实际局面校准阈值。

### 高级脑（GrandBrain / ThinkTank）

- 每方独立对象：`grandBrains[f]` 与 `thinkTanks[f]`，不新增兵种、不新增城市/CityBrain。
- GrandBrain 每 600 tick 决策：读取双方核心/工厂/军营/结构/位置和战力比；实力/势头由自己计算，节奏/本土压力直接取 operations/defense 子脑的轴，economy 子脑的能源/储备/维修约束再修正策略偏置。它不再每次自己重算全部原始 field/attack signal：
  - **实力 `axes.power`**：`winning/advantage/even/behind/losing`，由战力比阈值决定；
  - **节奏 `axes.tempo`**：`advancing/stalemate/mixed/retreating/steady/quiet`，由 operations 子脑汇总战地汇报的班组进展/卡住/压制、目标掉血与停滞、击杀/损失变化、核心受攻；
  - **本土压力 `axes.threat`**：`calm/warning/critical`，由 defense 子脑汇总敌方攻击信号、己方核心 HP 与结构信号；停战期恒为 `calm`；
  - **势头 `axes.momentum`**：`up/flat/down`，由双方战力比在相邻 GrandBrain 更新周期（180 tick）之间的变化判定（±0.02 窗口）。
  - 例如“实力=优势、节奏=僵持”是合法状态：有战力优势但前线没有取得进展。`state` 保留为实力轴的旧接口别名，`axes` 才是完整维度集合；`getGrandBrains()` 还会返回 `tempo/threat/momentum/macroPhase/tempoScores/ratioTrend/axisEvidence`，其中 `axisEvidence.subBrains` 记录四个子脑轴。
  - 节奏与压力会参与决策：僵持时提高 attack/guerrilla 偏置，退守时提高 defend，核心危急时加防御权重；economy 的 stress/reserve/repair 会压低 attack 偏置、提高 balanced/defend；horizon 的 deadlock 会惩罚当前策略偏置并扩大 UCB 探索，breakout/collapse 分别提高 attack/defend；试错奖励也包含节奏项。通过试错奖励更新四种策略权重；决策后用 `commitUntil` 锁定，覆盖普通 `strategyChoice`，但保留 UCB 探索。
- GrandBrain 的 `intel` 记录敌方核心、工厂、结构、军力坐标，以及己方对应位置；这是本版本新增的对手位置信息层。
- ThinkTank 每 120 tick 扫描敌方核心/工厂/结构候选（临时野战掩体/兵营不作为战略候选），计算目标价值、局部防御、路径风险、距离、未完成进度、附近战地汇报和“脏目标”经济弱点奖励；输出 `plan`、`candidates`、`ownExposure` 与 `cannonTarget`。`focus` 每个 `BRAIN_DECISION_EPOCH=600` tick 结算一次：有效伤害少于 `max(0.75, maxHp×6%)` 会进入 `focus.stalled`，单点 chip 伤害不会重置停滞时钟；`progressNeed/progressWindow` 可审计；`plan.stalledTarget`、`plan.stuckTargets`、`plan.alternative`、`plan.recommendation` 记录诊断。`press` 表示当前目标被加分后仍最优，`switch` 表示已有其他候选反超，`retarget` 表示当前目标未停滞但被更好的目标替换。收到 `macro-deadlock` 时仍对上一目标所在 9×9 扇区加惩罚，并把第二弱点换到不同扇区（`plan.macroDeadlock`、`reason=deadlock-sector-diversify` 可审计）。
- ThinkTank 把前沿三轴改写为“弱点 + 第二弱点 + 敌核”，并持久化在 `brain.thinkTankPlan`；均势计划会复用它，`battleGoalFor` 对 core/nest/turret/energy 等所有轴都真正寻路。激进实验版的 attack/guerrilla 会改用“主攻 + 佯攻 + 突袭”三轴，不再复用 ThinkTank 的三轴；只有主动 major 才覆盖成三轴同核。己方暴露点用于防守炮位偏置，所选弱点用于进攻炮目标。
- 目标诊断通过消息总线发给 grand/tree/front/city：`target-stuck`、`target-press`、`target-switch`、`target-better`；四个脑都会回执。GrandBrain 在 press 时提高 attack 偏置；CityBrain 根据 press 目标把 siege/bomber（结构）或 raider/bomber（核心/工厂）加入生产 quota；FrontBrain 在防御允许时把普通 attack 的驻军召回比例提高 0.15；TreeBrain 在非 alert 防御下释放 2 点普通 reserve。目标停滞会保留历史记忆，避免在 6 个 epoch 内重复回到同一个已知停滞目标。
- 目标完成情况：`plan.target` 带 `hp / maxHp / progress`，面板显示目标进度百分比。
- 同类对比：`grandBrains[f].comparison` 保存双方 9 种角色计数、核心、工厂、军力、结构、能量、领土、击杀/损失；面板显示“同类”。
- 学习与权重：`weights / trials / lastReward / history` 可审计；`setGrandWeights()` 修改策略权重，`setGrandAdvisorWeights()` 修改顾问权重；`advisorWeights` 直接进入 CityCouncil 的 `weightedPriority`。
- `getGrandBrains()`、`getThinkTanks()` 可审计；面板用独立多轴条显示“实力 / 节奏 / 压力 / 势头”，并在下面显示子脑摘要“经济压力 / 防务覆盖 / 作战目标 / 长期相位”，另有“智囊 / 同类”；悬停实力可看各轴证据、比率趋势、节奏分和全部子脑轴。

### 子脑提案所有权与反馈

- `ADVISOR_CAPABILITIES` 把 advisor 能提的 action 明确固定：
  - Defense：defense cannon、turret；
  - Assault：offense cannon；
  - Growth：house build/upgrade/replace；
  - Energy：energy build/upgrade/replace；
  - Production：barracks/workshop build/upgrade/replace；
  - Logistics：storage；
  - Patrol：patrol/garrison；
- `advisorCanPropose` 会过滤不属于该 advisor 的提案，并写入 `city.invalidProposals`，防止“任何顾问都能提任何东西”；
- `constructionFeedback` 的执行结果按 advisor 聚合为 `city.advisorFeedback`：attempts / built / failed / confidence / bias / lastReason；
- `bias = (confidence - 0.5) × 6`，限制在 [-3, 3]，直接进入该 advisor 下一轮 council weightedPriority；刚失败多的 advisor 降权，成功多的升权；
- 这是简单的子脑反馈回路：提案 → 执行结果 → 该 advisor 的历史 → 下一轮排序；不是让一个全局权重代替子脑记忆。
- TreeBrain 的动作仍归 TreeBrain：strategy、reserve、major-offensive 项目、`corePlacementPlan` / `corePlacementDecision`；CityBrain 归 city plan、council、queue；advisor 只管上表内的转换提案。
- 顶层 ownership 也在 `BRAIN_CAPABILITIES` 中：tree=strategy/reserve/major-offensive/core-placement/core-package/field-supervision；grand=global-state/weight-learning/strategy-override/enemy-intel/field-morale；city=city-plan/council/queue/support-packages/structure-report/field-audit；front=battle-plan/squad/defense/attack-signal/field-inbox/field-triage；advisor=ADVISOR_CAPABILITIES。`getBrainCapabilities()` 可读取。领域子脑是分析型能力，另有 `SUB_BRAIN_CAPABILITIES`（economy=energy/reserve/stress/repair/growth/advisor-priority；defense=core-pressure/signals/coverage/repair/front-reserve；operations=tempo/target/attrition/squads/front-feedback；horizon=phase/balance/territory/space/activity/sector-window/macro-deadlock），由 `getSubBrainCapabilities()` 读取。
- TreeBrain actionFeedback：major-offensive 的 saving / target-replaced / cancelled / success / no-damage 写入 `brains[f].actionFeedback`；取消或失败进入 `majorCooldownUntil = t+1200`，自动提案会等待，测试/强制项目可绕过；结果仍保留 `lastOffensiveResult`。
- CityBrain 不再有 outpost/new-city 动作；所有城市增长都是既有城市内 build/upgrade/replace/repair。
- `getActionFeedback()` 可看 TreeBrain 与 CityBrain 的动作结果；advisor 的 construction 结果仍由 `advisorFeedback` 记录。

### 动作选择微调

- `proposalFeedback` 以 `advisor:type:kind:purpose` 为 key，按 exact action 聚合 constructionFeedback 的 attempts/built/failed/confidence/bias/lastReason；下一轮 weightedPriority 同时加 advisor bias 与 action bias；
- 连续失败的旧提案不再无限涨优先级：attempts 加成从 `min(10, attempts*1.5)` 降为 `min(2, attempts*0.25)`；失败经验由 action/advisor feedback 处理；
- `conveneCityCouncil` 每轮建立 `city.activeSiteClaims`：部署炮、生产、成长、能量等 advisor 顺序选择地块，并使用 `bestCitySiteForProposal`、`cannonSiteOptions(..., claims)` 占据 footprint，避免同一轮不同动作都选同一个最佳格；
- `cityConstructionKey` 对 `replace` 只按 kind/r/c 归一，不再把不同 clearIds 变体当多个独立动作；convene 后按 key 去重，相同替换目标只保留一个队列项；
- 仍保留跨轮队列和延迟重试，但旧失败提案不再凭 attempts 压过最新有效提案。

### 动作接口（ACTION_INTERFACE）

`ACTION_INTERFACE` 定义每个 action 的 label、owner、category、basis（依赖信息）、feedback（结果去哪）和 effect；`getActionInterface()` 可读取。

| owner | 动作 | 主要 basis | feedback |
|---|---|---|---|
| player | reinforce、manual-fortify、manual-turret、manual-cannon | victory、energy、soil、nest、animalCap、factionSugar、freeSpot | playerActionFeedback + notify |
| advisor | build、upgrade、replace、clear-structure、patrol、garrison | cityPlan、structureReport、energy、soil、site/siteBlocks、support、patrolDuty | constructionFeedback + advisorFeedback（及 siteBlocks） |
| city | spawn-brood、repair | brood、animalCap、structureReports、support、factionSugar、threat | lastBuild、repairReports、actionFeedback |
| tree | core-placement、major-offensive、retarget-project、strategy、reserve | strategy、target、cores/nests/cities、support、power、lastOffensiveResult、majorCooldownUntil、defenseNeed | corePlan/lastCoreDecision/coreFeedback、actionFeedback/lastOffensiveResult、treePolicies |
| front | dispatch-defense、attack-signal、attack-wave、field-triage | attackSignal、reserve、squad、threat、waveCap、rolePackage、fieldProposal | lastDefenseReports、lastWave、fieldBoard |

- advisor 的 build/upgrade/replace 用 `ownerByKind` 把 house→growth、energy→energy、barracks/workshop→production、storage→logistics、cannon→defense/assault、turret→defense 固定。
- **援兵 reinforce 归 player**：手动按钮现在调用 `performPlayerAction(f, "reinforce", {role})`；成功/失败写 `playerActionFeedback`，失败还会给出 no-nest / animal-cap / no-energy / no-spot / victory 等 reason；未授权 owner 返回 not-a-player-action。
- 手动工事按钮同样通过 manual-fortify / manual-turret / manual-cannon 接口进入。
- AI 的同类能力不是“玩家援兵”权限：征兵由 city 的 spawn-brood 负责，战斗增援由 front 的 dispatch-defense / attack-wave 负责；动作 ownership 不混用。
- 当前只有 player 动作通过 dispatcher 实际执行；AI 动作仍由各自 brain 的原执行路径运行并写回对应 feedback。接口已经先定义全部动作和所有权，下一步再把 AI 执行路径也统一接到 dispatcher。

### 统一 action event 账本

- `actionEvents` 是跨 owner 的统一结果流；每次 `recordBrainAction` / `recordCityAction` / `recordPlayerAction` / advisor construction outcome 都会写一条：
  ```js
  { at, owner, faction, cityId?, action, ok, reason, basis?, ...detail }
  ```
- `basis` 自动从 `ACTION_INTERFACE[action].basis` 补全，使每条结果能回指该动作依赖的信息；`getActionEvents()` 返回最近 32 条。
- 统一 event 不替代各自的决策账本：TreeBrain 仍看 `brain.actionFeedback/coreFeedback`，CityBrain 仍看 `city.actionFeedback`，advisor 仍看 `city.advisorFeedback`；actionEvents 是跨脑审计和后续 dispatcher 的统一入口。
- 当前事件来源：player 援兵/工事、TreeBrain major/retarget、advisor build/upgrade/replace/cannon/turret/storage/patrol/garrison、FrontBrain `field-triage`；城市只记录建设/维修事件。

### 战地汇报（自下而上提案）

这是底层到上层的汇报通道，不新增 CityBrain，也不新增兵种。每方在 `brains[f].fieldBoard` 维护 active / history / summary。

- **作者**：`unit`（单个士兵）、`squad`（同一班组至少 2 个战斗成员的共识）、`structure`（城市结构/野战结构）。每个作者在同一时刻只保留一条当前最紧急提案，防止消息风暴。
- **刷新**：每 `FIELD_THINK_EVERY=40` tick 更新，由 tick 在策略/TreeBrain/CityBrain/FrontBrain 之前调用。
- **四类提案**：

| kind | 作者 | intent | 生成条件 | 重点关注/处理 |
|---|---|---|---|---|
| `suppressed` | unit/squad/structure | alert | 士兵近期受击、低血、近敌或正在撤离；结构正在受击 | FrontBrain 标为已关注，复用现有防御信号/派兵 |
| `task-stuck` | unit/squad/structure | decision | 单位有任务但 200 tick 无位移/伤害/维修/建造进展；班组 35% 成员卡住；结构的维修 job 停摆 | unit/squad：FrontBrain 清缓存路径重试最多 3 次，写 `actionEvents.field-triage`；structure：转 CityBrain 维修 |
| `long-idle` | unit/squad | availability | 无驻军/巡逻且 600 tick 以上没有移动；班组全体成员空闲 | 路由给 CityBrain 作为可用人力信号 |
| `progress-good` | unit/squad/structure | report | 最近 120 tick 有实际位移、伤害、维修或建造进展；班组过半成员进展 | 确认并记录，用于净士气/正向反馈 |

- **班组共识**：警戒/卡住类至少 `max(2, ceil(成员数×0.35))` 人；进展类至少 `max(2, ceil(成员数×0.5))`；空闲类要求全员。单成员班组只报单位级，不重复造班组提案。
- **证据**：每条带 author、kind、位置、urgency、confidence、证据（HP/受击时间/敌人附近数/任务类型/无进展 tick/维修 job 状态等）。
- **生命周期**：条件持续时更新 `seenAt`/证据；条件消失进入 history（`closeReason=condition-cleared`）；同类条件换成另一类时旧条目 `superseded`。每方 history 最近 48 条。
- **上层接收**：FrontBrain 汇总为 summary/`top`（活跃、urgent、positive、net、班组计数）；`city.audit.field`、`brain.supervision.field`、`grand.field` 分别进入 CityBrain、TreeBrain、GrandBrain 的审计；前线 `front.field` 也带摘要。每条报告的 `route` 记录默认关注层（city/tree），但当前各上层读取同一份摘要视图。
- **设计取舍**：负面与正面同样上报；作者一次只发一条；个人级提案保留，班组级只在多名成员有同类状态时升级；证据由客观状态算出，不是自由文本。提案不是命令，不会绕过 CityBrain/TreeBrain 的预算与决策权；在战地汇报通道内 FrontBrain 唯一的自动动作是任务卡住时的路径重试；设施建设属于独立 fieldVoice 通道，FrontBrain 作为 owner 执行。
- **GrandBrain 使用**：班组级 progress/stuck/suppressed 计数先进入 operations 子脑，再进入 GrandBrain 的 `tempo` 轴；`long-idle` 和大多数个体报告仍主要作为摘要/审计输入，尚未逐条改变任务。
- 调试：`getFieldProposals()`（active/history/summary/triage/各层 seenAt）、`getFieldProposalTypes()`；侧栏“汇报”显示 `压/卡/闲/顺` 计数，鼠标悬停看当前最高优先级条目。
- 跨脑审计：`getSubBrains()`（四个子脑 axes/evidence）、`getBrainMessages()`（active/history + ack）、`getSubBrainCapabilities()`；子脑摘要也出现在面板和 `getGrandBrains().axisEvidence`。

### 士兵提案（fieldVoice）

战地汇报回答“现在发生什么”；`fieldVoice` 是另一条更重的自下而上通道，回答“士兵建议改什么”。它不是第六个脑，也不是命令流；执行仍由 CityBrain / FrontBrain 完成。

- **角色提案**：由真实 FrontBrain 班组提出。班组缺 siege 且目标/附近有工事 → 建议增加 `siege`；面对近战群且缺 ranged → 建议增加 `spitter`；面对远程群且缺 heavy → 建议增加 `heavy`；班组过半低血且防御子脑吃紧 → 建议增加 `guard`。每条建议同时给出 `reduce=raider`。受损/受攻结构也可以作为作者提出 `engineer`（维修）或 `guard`（防御吃紧）角色提案；每方最多 2 条结构角色提案。
- **设施提案**：由受击或低血的战斗士兵提出。附近无掩体 → `field-cover`；已有掩体但仍重伤 → `field-barracks`。最多每方同时 4 条士兵设施提案，按位置去重。受损/受攻结构也可在附近有受伤守军时提出 `field-barracks`（优先）或 `field-cover`，每方最多 2 条结构设施提案；FrontBrain 仍是建造 owner。
- **状态**：`heard → accepted/rejected/built`；`decision` 与 `status` 分开保存，历史留 32 条。CityBrain 对本轮 quota 已有缺口且不违背 posture/defense 的角色提案写 accepted；`quota-satisfied`/`defend-posture`/`attack-defense-covered`/`no-structure-target` 写 rejected。被拒绝的提案保留到 TTL，之后若条件仍在会再次提出。
- **生效**：每个 accepted 角色提案给 focus +1、reduce −1 的 quota 偏置（总量每方每角色限制 ±3），由 `roleQuota` 合并；`voiceBias` 可在 `getRoleQuotas()` 审计。FrontBrain 对自己领域内的设施提案直接执行或排队：成功写 `field-voice-build`，capacity/site 不足写 `build-queued`/`build-pending`。
- **调试**：`getFieldVoices()` 返回 active/history/summary/lastDecision；`getActionEvents()` 含 `field-voice`（City 接受/拒绝）和 `field-voice-build`（Front 建成）；面板“汇报”尾部显示 `提N` 与角色/设施提案计数。测试：`field-voice-role`、`field-voice-build`、`field-voice-structure`、`field-voice-structure-build`。

### 当前结构

| 结构 | 尺寸 | 关键点 |
|---|---|---|
| 兵营 | 4×4 | 步兵容量 |
| 能量站 | 3×3 | 本地能量上限 +80，本地回复 +0.02/tick |
| 住房 | 2×2 | 士兵容量 |
| 工坊 | 2×2 | 工程兵容量/效率 |
| 重炮 | 2×2 | 当前建造 7 energy + 4 soil |
| 弩塔 | 1×1 | 点防御 |
| 储能池 | 1×1 | 旧 T_FORT 兼容，能量容量 +40 |
| 方块 | 1×1 | 通用 T_FORT，不是自动城墙 |

所有多格结构使用完整 footprint 与整体 HP；`structureReport` 记录 HP、damaged、状态、格数、功能产出等。

取消自动围城、自动城墙、固定地块容量、发育等级、建设批次等硬门槛；结构由顾问在合法 footprint 中直接查询，CityCouncil 处理预算/占位冲突。当前有跨轮施工队列、驻军和结构升级；仍不支持拆除。

### energy

- 资源定义：**能量是唯一经济资源**；糖、粮仓、饥饿与运粮已删除，`factionSap` 恒为 Infinity、`spendLocal` 为兼容 no-op；工厂是 2×2 建筑，每工厂最多 1 兵/15 tick，多工厂叠加生产上限；没有硬兵力上限（animalCap=Infinity），没有营地/城镇/城市等级门槛；targetAnimalCap 只作软规划目标；停战期不生产进攻兵种（raider/bomber/siege/spitter/heavy），只保留步兵、施工兵、工程兵和维修兵；raider/bomber 也不会在停战期前往 battle axis，而是在己方核心/工厂待命；根系/枝叶/孢子繁殖按旧糖成本×1.0扣能量，能量为零时不再长新组织。
- 全局 `energy[f]`：初始 40，上限 200，核心代谢 +0.024 × 自己的核心数/tick（GROWTH_SCALE=2）。
- 每城本地 `nest.energy`：上限 = 120 + 160×能量站 + 80×储能池（GROWTH_SCALE=2）。
- 没有道路输能、能量车或运输网络；全局和本地之间自动分拨。
- 士兵维持 0.0008/tick/只；每个 T_FORT 格 0.0005/tick。
- `reserveEnergy` 是防御/项目储蓄目标；`cannonReserve` 是战略炮队列的保留款。
- 城市普通预算使用全局 treasury（不再是均分后每城一个小份额）；城市按顺序执行，实际 shared treasury 会随支出下降。项目保存期间，基准 reserve 会作为项目下限被真正保留；没有项目时它不锁普通建设。
- 如果有 major-offensive 项目，`fundEnergyProjects` 优先把全局自由 energy 存进项目；`free = energy - reserveEnergy - cannonReserve`。期间停止每 tick 自动灌满本地。
- 城市结构缺口会形成“建设保留”（缺口单位×0.5，最多 20 energy）；进攻兵出生、军队/工事维持不能把能量压到保留以下，建设/升级/维修可以使用。胜势/优势时保留全量，均势半量，败势/不利时清零，把能量释放给反扑军队。
- 非常劣势（behind/losing 且核心少于敌方+2）时，TreeBrain 提高核心 desired、放宽核心 support/暴露检查、延长孢子寻找核心位半径，城市普通建设预算降到 15%，新增兵优先。
- 正在存钱的 major-offensive 还会获得一份**核心代谢新收入专款**：每 tick 核心回复的 50% 直接计入项目 `saved`；它来自新收入，不扣 reserve/cannonReserve。这避免了项目在 reserve 下限之上长期为 0/50。
- 防御预算：只要有未满足的 structural signal，`cityDefenseNeedEnergy = max(ENERGY_CANNON, need×ENERGY_TURRET)` 仍作为需求指标；`CityBudget.defenseEnergy` 是该需求的预算上限。**它不再从全局 treasury 整额扣除**，否则一次未解决攻击会锁死全部成长资金。当前 defense/cannon 需求是 next-round claim，防御提案按优先级竞争；实际防御数量由 `city.plan.defense` 的威胁覆盖目标限制（GROWTH_SCALE=2；turret≈4起、cannon≈4起、offenseCannon 2/4），避免无限堆炮耗尽经济。animal 信号只派兵、不生成防御工事预算。
- 战略炮采购队列：TreeBrain 读取每城 `cityPlanning().defense.offenseCannons`、现有 offensive cannon 数和当前 offense offer；**只有存在 offer 时**才为未满槽位建立 `cannonQueue` 订单（城市、目标方向、cost=7），避免和平/建设期无凭据锁能量；`cannonReserve = 7 × 队列订单数`，CityBudget 的 `cannonEnergy` 只允许 offense cannon 使用。无 major 时全队列保留；major active 时保留 1 门；major saving 且进度 <70% 时保留 1 门，≥70% 时释放队列保留让项目先完成；队列按 offer priority 排序。审计含 `fundingMode/reserveCount/majorProgress/orders.priority`。
- 常驻能量账本 `energyLedger[f]`：income = regen / station / refund；spent 按 build:<kind>、cannon、turret、repair、birth、nest、upkeep、project、defense-shot 等类别累计；全局/本地消耗都记录，但能量传输仍是内部调拨，不产生运输机制。
- 账本新增近期净流 `recentIncome/recentSpent/recentNet`（每 tick 衰减 0.98）；`energyConstructionStress` 把近期赤字转成 0~0.5 的普通建设折扣，`cityBudget.treasuryShare` 与 `share` 按 stress 降低，防御/cannon/project 预算不被挤占；`city.audit.constructionStress` 记录该压力；
- `cityEnergyCapFor` 和城市储能数量按 tick 缓存，结构建/毁立即失效；这解决后期每只士兵、每一格 T_FORT 重复扫描全图造成的卡顿。
- 环面坐标 `wrapR/wrapC` 改用 `Int16Array` 查表（覆盖 -2N..3N，越界回退 modulo）；`cellAt` 改为单一 `cellGrid` 缓存（`setCell` 同步写入、reset 清空），不再每次同时读取 air/ground 两层。后续同状态 500 tick 基准进一步从约 1.73–1.77s 降到 1.15–1.24s，约快 30–35%。速度标签继续显示实际 tick/s。

### 大型进攻项目

`brain.energyProjects` 当前有一种大项目：

```text
purpose: major-offensive
cost: 50
```

- 目标存在、非停战、`strategy=attack`、GrandBrain 的**实力轴**为 `winning/advantage`、至少 12 名战斗兵、且没有 active major 时才建立项目；不再每 50 能量自动开一次。节奏轴不影响该门槛，因此“优势+僵持”仍可发起大进攻。
- 精锐（elite）是同一 9 工种上的高能量特质，不是新兵种：额外 0.6 energy，+2 HP、+1 伤害，金环标记。只在 major 或实力轴 winning/advantage + attack 时训练，劣势方不买精锐，先把能量换更多兵和新核。
- 先积累到 50；期间普通建设不能从项目专款里花。
- 存钱期间目标持续重校验：目标核心消失会立即重选；没有合法目标时取消并退款。
- 完成后设置 `majorOffensive`，持续 1800 tick。
- 攻击波 cap 提高 2；三个 battle axis 全部集中到目标核心。
- 复用现有单位、攻击波、FrontBrain、预备队；没有新增兵种。
- 每次 major 结束后进入 3600 tick 恢复期（失败另有 1200 tick 重试失败冷却），成功也不会立刻开始下一个项目。
- 项目结束生成 `lastOffensiveResult`；目标提前被摧毁也会在下一个 brain tick 判为成功结束；失败目标会降低后续目标评分。

### 前线临时掩体与野战兵营

- FrontBrain 拥有前线临时结构建造权；不需要新建 CityBrain 或城市。
- `field-cover`：2×2、2 energy、14 HP、1200 tick 后过期；覆盖半径 5 格内的己方地面士兵，受到伤害 ×0.65（减伤 35%）；低血/受击士兵在 `evadeStepFor` 中会优先选择己方掩体覆盖格。远程单位（射手/爆破射手）在同等距离优先选择无掩体保护的目标；位于掩体且在野战兵营半径内的单位获得 1.45× 治疗。受射手/爆破射手命中的单位会进入 `suppressedUntil`：在压制期内其下一次伤害 -1（最低 1），掩体中的目标压制时长 ×0.6。目标若在掩体半径外、且攻击线与目标阵营的野战掩体相交，会被 `rangedLineBlocked` 判定为遮挡：远程目标选择优先有效视线，实际射击被遮挡时不造成伤害，只施加压制。
- `field-barracks`：2×2、4 energy、18 HP、1800 tick 后过期；半径 5 格内己方地面士兵每 tick 回复 0.035 HP。
- FrontBrain 只在有接触或 aggressive 状态下建造；以 **FrontBrain 实际班组质心**而不是单个最前士兵为选址中心，允许己方/中立的 2×2 空位；把 neutral turf 归己，失败回滚。设施提案优先于普通班组选址；当前实验取消每方掩体/野战兵营数量上限和每次最多 2 个的上限，只受 energy、2×2 合法空位、班组/voice 与 1200/1800 tick 生命周期约束。6000 tick 审计已看到无上限实验下双方合计 33 个活跃临时设施（含掩体与野战兵营），后续需要按战略价值再决定是否加入软预算。
- 设施由 FrontBrain 执行，CityBrain 仍管城市结构；`field-cover`/`field-barracks` 不进入 city plan，也不产生新城市。FrontBrain 的设施提案交接、容量排队和缺 site 失败分别写入 `field-voice-build` / `build-queued` / `build-pending`，避免“做了但没说”。

### 占领与领土

- 士兵（地面层战斗工种）站在**敌人所有、空、无敌人近邻**的领土格上，持续 `OCCUPY_HOLD=24` tick 后，该格 `turf` 翻成己方；离开后 hold 每 tick 衰减 2。
- 结构/核心/植物所在格不参与占领；敌方士兵进入 1 格内则 contested，不能推进。
- 占领只改领土所有权，不新建城市/CityBrain；但 CityBrain 后续可以在己方新领土上选择结构位（原本要求 own turf）。
- `getOccupation()` 可审计 counts/active/cells。

### 战略目标

- `pickWarTarget` 不再只遍历敌方核心：
  - core：价值最高；
  - nest：低于 core，但仍是活体生产目标；
  - T_FORT/结构：按 energy/barracks/workshop/house/cannon 的价值作为工具性目标；
- 目标分数 = 距离 + 周边工事成本 - 目标价值 + 受损/连续性/噪声修正；
- `onlyCore=true` 用于 major-offensive，大项目目标仍必须是主核；
- 只要还有敌方工厂，主核全部消失后会继续以 nest 作为战略目标；结构只在低价值位置参与评分；
- 孢子目前不是 T_FORT/target 选择对象，仍主要靠领土/时间/自然死亡处理。

### 攻击信号与反馈

- 目标受击生成 AttackSignal；CityBrain 和 TreeBrain 都能看到。
- FrontBrain 派最近战斗单位，写 `defenseRequest`；需要增援时释放预备队。普通结构信号保留 45% 战斗单位，核心/工厂或低于 40% HP 的结构保留 70%。多信号合计受 `defenseGoal` 总预算限制，不会再把整支军队抽干。major 或实力轴 losing 的 desperate 状态会释放全部驻军/巡逻，保住进攻兵力并真正投入反击；普通 attack 只按防御子脑约束召回一部分巡逻/非关键驻军，重炮与兵营驻军保留。重炮/爆破射手造成的结构伤害会携带 source，距离 7 格外的远程攻击也能生成有效防御需求。
- 信号到期或目标存亡时生成 DefenseReport：`targetAlive / success / need / answered / reason`。
- 结构受损生成结构级 repair job；工程兵修复后 `structureReport` 恢复。
- `lastDefenseReports`、`lastOffensiveResult`、`cannonReports`、`cannonSummary`、`repairReports` 是当前反馈通道。

### 重炮与维修

- Defense 提出防守炮；Assault 提出进攻炮，目标来自 `battle.target`。
- 炮位候选按压力、到核心/目标距离、分数记录；每类最多 3 个。
- CityCouncil 选择后 `ensureCityStructures` 建炮。
- 受损结构生成结构级 repair job；重炮按 damage/threat 选择 1/2/4 名工程兵共同维修，普通结构固定 1 名。
  - 轻度损伤/低威胁 → 1 人；
  - 中度损伤或周边有敌情 → 2 人；
  - 重度损伤或高压 → 4 人；
  - 这只是同一门炮的 crew target；多门重炮的 1/2/4 门批次见下。
- 多门重炮批次：`updateRepairBatches` 按可用工程兵数把关卡分成 1/2/4 门批次（4 工程兵+4 损伤 → 4，2+2 → 2，否则 1）；只有 active batch 内的炮 job 能被新工程兵 claim；已经在修的 job 保留现有 crew；`city.repairBatch` 记录 active / pending / engineers / batchId。
- 6000 tick 实际审计中，一门进攻炮 HP 17/18 时 `crewTarget=1`，实际 crew=1；轻损不浪费工程兵。crewTarget 会随损伤和附近敌军压力变为 2 或 4。
- 当前实测（修复前）炮位提案会持续生成但 `selected` 可能为 0；加入城市共享 treasury、战略炮预购款和项目 base reserve 后，实测 4000 tick 已有 2 门进攻炮，6000 tick 有 4 门进攻炮并完成一次 major-offensive。防守炮仍按 active structural signal 的 defenseEnergy 竞争，不会无条件优先。

### 施工队列

- 资源不足、土地/占位冲突而被 CityCouncil defer 的建设提案不直接消失，进入 `city.constructionQueue`；
- 队列项保存 `key / type / kind / purpose / r / c / cost / priority / queuedAt / attempts`；
- 下一轮 council 若顾问重新提出同一 key，会继承 `queuedAt` 与 `attempts`；顾问不再提出时，只要 footprint/合法性仍成立，队列项会继续参与；
- 队列等待通过 `attempts` 产生有限优先级加成，而不是每 tick 重新按新提案打分；
- 被批准或失效时离开队列；队列不预扣能量，仍是先到预算先执行；
- `constructionQueue` 会出现在 city 状态、worldState 和 `getCityBrains()` 中；`city.audit.queued` 记录长度。
- 6000 tick 审计中双方存活（756 / 611），6 座城市队列长度 1~7；部分提案 attempts 已累计到 105，说明跨轮保留确实在发生，队列没有因为一轮无预算而消失。

### 结构升级

- 已有 footprint 结构有 `tier`，初始 1；无固定等级上限；
- 当某类结构已经没有合法新地块时，Growth/Energy/Production advisor 会提出 `upgrade` 提案，而不是直接放弃建设；
- 升级费用按当前 tier 放大：`base energy × tier`、`base soil × tier`；
- 升级不占新 footprint，增加最大 HP；house/energy/barracks/workshop 的对应容量或加成按 tier 累加，能量站本地回复也按 tier 累加；
- CityCouncil 仍按共享预算选择；升级也可进入 constructionQueue；`ensureCityStructures` 执行 `upgradeCityStructure`；
- 自动清障已实现：没有 site 时 CityBrain 可拆除低价值 house/workshop 生成 replace；手动拆除已实现：地图悬停目标格后按该阵营“拆”按钮，或调用 `performPlayerAction(f,"manual-demolish",{r,c})`，只允许己方城市/野战结构；手动重建已实现：`manual-rebuild` / 该阵营“复建”按钮会在旧位置重建最近手动拆除的己方 house/energy/barracks/workshop（若旧位已占用或能量不足则失败）；手动门已实现：`manual-door` / 该阵营“门”按钮把悬停的己方普通墙改成门，己方地面兵可通行、敌方地面兵仍被阻挡，设门花 1 energy。

### CityBrain 中央规划

- `buildCityPlan` 直接计算 `desired / actual / gap / focus`，不再只靠顾问各自提议；
- 需求是**战略容量目标**，不只看当前人口：
  - `GROWTH_SCALE = 2` 全局缩放；`targetAnimalCap = round((baseAnimalCap + ambition(posture) + floor(pop/4)) * GROWTH_SCALE)`；ambition = balanced4 / defend5 / guerrilla6 / attack8；
  - house gap 由 `targetAnimalCap - baseAnimalCap` 推导；即使人口为 0，城市也会先建住房以追求目标容量；
  - energy/barracks/workshop 随 targetAnimalCap 增长；兵营目标 = max(2, 1+floor(targetAnimalCap/12))，不再允许全程只有一个；
  - actual 使用每个结构的 `tier`，升级会减少缺口；
  - `plan.targetAnimalCap / baseAnimalCap / ambition / defense` 进入 city planning；
  - 选址半径 `cityBuildRadius = max(16, ceil(sqrt(targetAnimalCap)*4))`，随城市容量扩大，不再固定 ±16；
  - 兵营选址使用前向军事带 `barracksBand = min(12, cityBuildRadius*0.5)`，不再选前向边缘最远点；
- 选址会读取敌方重炮：`citySiteCannonDanger` 以敌炮 `TURRET_CANNON_RANGE+3` 为硬危险半径、`+8` 为软缓冲区；`bestCitySite` 在存在硬危险半径外候选时优先安全候选，只有全被覆盖才回退到风险最低的候选；`fieldSiteFor` 也优先安全野战设施格；这修复了兵营/住房/工坊在敌炮旁边被建出的问题；
- 已有危险区建筑：`relocateDangerStructures` 每 120 tick 最多重定位一座己方 house/energy/barracks/workshop；先按安全选址建好替代结构，成功后才拆旧结构，避免城市白丢建筑；审计 `city.dangerRelocations` 与 `city.audit.dangerRelocations`；
- 反炮兵：重炮在射程内发现敌方重炮时优先打敌方重炮，其次才按原逻辑打普通结构/核心/工厂/士兵；`nearestEnemyCannonFor` 覆盖；
- `plan.defense` 根据 active structural attacks 与 posture 计算 turret/cannon/offenseCannon 目标；advisor 只有低于目标才继续提出防御工事，旧队列中超过目标的历史防御提案会被 `cityPlanningWants` 丢弃；
- Growth/Energy/Production 顾问只有 `plan.gap[category] > 0` 才提出建设；没有合法新地块时改为升级；
- CityCouncil 对当前 `plan.focus` 对应的类别给有限优先加成；
- 队列中旧的 build/upgrade 提案若 plan 已不再需要，不再复活；
- 没有合法新地块时，CityBrain 还会评估 clearance：在中心 12 格范围内找一块可由低价值 house/workshop 腾出的目标 footprint；`clearanceProposalFor` 生成 `replace`，`ensureCityStructures` 先拆除再在该位置建目标结构；拆除退一半 soil；
- `city.planning` 进入 city context、worldState 和 `getCityBrains()`；`city-plan` 验证建筑四类后 gaps 归零，顾问不再继续提议。
- 观察审计（seed 11，t=8000，多工厂 + 无糖 + GrandBrain/ThinkTank + 受击撤离）：双方核心 20/22、士兵 151/148，势均；劣势侧核心从 12 增到 22、士兵从 81 增到 148，说明紧急新核心和兵力动员在真实情况中被使用。

### 建造反馈回路

- 每次 build/upgrade/replace/cannon/turret/storage 决策都在 `ensureCityStructures` 写入 `city.constructionFeedback`：
  `type / kind / purpose / r / c / advisor / ok / reason`；失败 reason 现区分 `no-site / preferred-blocked / no-energy / no-soil / no-nest / no-eligible-city / missing-structure / clear-failed / placement-failed`；
- 所有 council 提案在进入 council 前统一补 `purpose`：`housing / energy-capacity / guard-capacity / engineer-capacity / defense / offense / energy-storage / upgrade:kind / replace:kind`；`city.budgetRequest.byPurpose` 按目的汇总成本和动作数；
- 仅 `preferred-blocked / no-site / placement-failed / clear-failed` 这类**选址失败**会让站点进入 `siteBlocks`；`no-energy / no-soil` 不再误伤合法位置；
- `plan.feedback.byPurpose` 按目的累计 built / failed / lastReason；`city.audit.buildFailureReasons` 与 TreeBrain `supervision.feedback.buildFailureReasons` 汇总失败原因；
- 失败站点进入 600 tick 冷却，`bestCitySite` 与队列有效性都会跳过；
- `city.lastBuild.outcomes` 保存本轮逐项结果；`buildCityPlan.feedback` 汇总近 1200 tick 的 built / failures / lastFailure / blockedSites；
- `city.audit` 增加 `buildFailures / buildSuccess`；TreeBrain 的 `supervision.feedback` 也会收到 buildFailures；
- 现有回路：资源/预算 → 提案 → council → 执行结果 → plan gap/队列/冷却 → 顾问下一轮；维修报告 → engineerTarget；炮提案 → cannonReserve；攻击信号 → 防御派兵 → defense report；major project → lastOffensiveResult；能量账本 → 预算审计。

### 战役与移动

- `strategy` 不再强制 balanced：`strategyChoice` 从 power ratio、core threat、core damage、active structural signals、majorOffensive 计算 balanced/attack/defend/guerrilla 分数，取最高者；
- 激进实验版：attack/guerrilla 时 battle plan 把三队拆成主攻（薄弱目标）、佯攻（高防高价值，吸守军）、突袭（低防经济/炮塔，走侧翼 via）；三队按 `a.squad` 路由，激进时忽略生产 `frontSector`，避免全部被吸到同一目标；激进计划锁定 180 tick，ThinkTank 不再覆盖激进三轴；到达 via 后锁定；balanced 仍用 ThinkTank/breach/gate 轴；majorOffensive 仍为三个 core 轴；
- 旧投票菜单已移除；当前使用连续分数，不是固定阈值；
- 6000 tick 审计：青栎进入过 attack，双方仍存活；大多数时刻仍 balanced，不是每 tick 乱切。
- `buildBattlePlan` 生成三轴；均势计划为 ThinkTank/目标轴 + breach/gate 分散轴；激进实验版的进攻/游击为主攻 + 佯攻 + 突袭（带侧翼 via）；大进攻为三轴 core 集中。
- 攻击波现在是**混编包**而不是单刷突击兵：`ATTACK_ROLE_PACKAGES` 按总攻/强攻/突击兵/进攻/反击/大进攻配置，包含突击兵、攻坚兵、爆破兵、射手、爆破射手；目标为 fort/其他结构时优先 siege+bomber，目标为 nest 时优先 spitter+heavy archer。
- 攻击波以 waveCap 和 energy 为真实限制，允许超出 standing army cap 形成有限波次；出厂通知会列出本次角色组合。
- 多工厂是生产上限：每工厂实际出生由 `NEST_SPAWN_INTERVAL=15` 硬限制，多工厂独立冷却并叠加；`wavePerNest = max(2, ceil(waveCap / nestCount))`；`NEST_BROOD_RATE` 仍作为 brood 积累率。
- **Squad 混编协作**：同一 squad 内含 2 种以上战斗职业时，基础攻击、攻坚兵、射手、爆破射手伤害 +1；缓存按 tick 刷新。
- 正常育幼仍按局部敌情、fort/animal 需求选择专家，不强制编队；wave 只负责把混编直接送上前线；工厂不再占用旧粮仓资源。
- 重炮可以攻击敌方重炮、核心、工厂和结构；攻坚兵除了攻击工事，也会用近战 animalAttack 自卫近身敌方士兵；结构 HP 与重炮 HP 使用同一套 damageStructure 结算。士兵不再有攻击自伤、离境扣血、饥饿或 1000 tick 寿终；HP 条只反映可见战斗/结构伤害。
- 士兵按 SquadGroup 和任务板执行；没有随机闲逛离开领土。受击 18 tick 内或 HP≤35% 时，`evadeStepFor` 向远离 `lastHitFrom` 的空格撤离，并写 `nextEvadeAt` 防抖；低血且命中源已远去时不再继续逃，必须回到正常任务，避免被旧 lastHitFrom 驱动到地图边缘。
- 无任务的士兵到达休息点后会一直待命，不会每 `IDLE_REST_TICKS` 自动换点；休息点选择会避开其他士兵的位置和已占据的休息点，防止多人叠在同一格抖动；休息点绑定所属工厂/岗位 `centerKey`，岗位或归属变化后旧点失效并重新选点。`idle-rest-spread` 测试覆盖 6 个同格空闲士兵分散休息和跨周期不移动。
- 战斗目标 600 tick 没有达到有效进度阈值会标记 stalled 并重选；单点 chip 伤害不再重置停滞时钟。
- 道路是隐藏地面路；士兵在 ground 层；结构会阻挡地面士兵。

### 视觉与界面

- 主背景改为**低饱和暮色林地**：暖灰到深苔绿渐变，减少荧光和发光；不再使用近黑底。
- 地表使用 24 阶低饱和苔地/草甸调色板，叠加草簇、野花、卵石、三叶草和蕨类；它们在空地绘制，不改变任何碰撞或资源规则。
- 树：枝条改成带连接的细枝节点，叶片为带叶脉、阴影和高光的圆润叶形；**无旋转、无朝向**。双方配色改为“灰绿 × 陶土”：青栎用灰绿/青灰/橄榄/苔绿/枯草，赤枫用陶土/赭石/铜/灰褐/枯金；每阵营 5 个色族按树级色相 + 平滑场 + 轻微抖动混合，17% 叶片带镶边副叶作为新组合，避免随机撞色。
- 建筑：兵营、住房、工坊、能量站、工厂、墙/弩塔和重炮都重画；加入屋顶层、木梁、烟囱、窗光、旗帜、烟气和层级小标记。
- 实验版士兵：9 个兵种有不同体型、头饰、背包装备和武器轮廓；移动更快的兵种走步动画也更频繁。蠢虫画成分节虫形，冠军有金冠、发光和明显更大的体型。
- 地图 HUD、小地图、图例和战况栏里的两个阵营面板同步到森林主题；面板背景不再是纯黑。
- 渲染从固定 30 fps 改为自适应 16/24/32 ms：便宜时 60 fps，重局时自动回落到 40/30 fps，避免堆积帧。
- 战争开始时间：`PEACE_TICKS=3000`。
- 种子质量控制：`plantQualityPick` 先丢弃开放度最低的候选，再在保留候选里做加权种子抽取；`qualityRolePick` 只从仍有缺口的兵种中选，不会制造超编/无效的“垃圾”兵种。

### 氧气与视野

- 物质总量/守恒上限已删除；土壤不再阻止根系、建筑、士兵或孢子。
- 氧气是独立气体场，不纳入物质守恒。
- 缩放 1–6 倍、拖动平移；悬停格显示类型、HP、枝级、O₂、根深和领土。
- 页面右侧面板显示 9 工种、炮台/重炮、major-offensive 项目进度、energy 总量/容量、城市和结构信息。

## 页面外内容

`index.html` 中非 Canvas 部分与主模拟同步：

- 标题/页眉：PIXEL INFECTION · V3；
- 右侧战况/顾问/工事面板；
- 9 工种手动增援与统计（包含爆破射手）；
- 地图 HUD、图例、规则面板；
- 炮台/重炮/项目信息；
- 速度滑块显示请求的 tick/s，并在运行中追加约 1 秒窗口的实际 tick/s；
- “全工种模拟战斗”9 工种说明。

本轮已重写页面内规则面板，移除“8 工种/2000 tick 停战/global cap 100/auto wall/基础版”等旧说法。

## 验证

```js
window.__dbg.runRoleExperiments()
```

当前 **175 项实验全部通过**。

**旧代码清理与 bug 修复（本轮）：**

- 删除了供应基因维度、`SUPPLY_GENE_SPEC`、`supplyGenes` 及相关 UI/库组合字段；
- 删除了 Worker/Carrier 的旧采集/运料函数、`larder`/`hunger`/`carrying` 字段和配置项；
- `buildTurrets` 不再检查旧 `coreSugar`，手动弩塔只付 energy；新增 `turret-no-sugar` 回归；
- Carrier 不再要求旧粮仓 donor；新增 `carrier-no-donor` 回归；
- 植物核心扩张不再读取已废弃的 `coreSugar` 概率因子；
- 删除了未调用的 `updateSap`、`nearestDonorNest`、`larderCapFor` 和 `COMMAND_TYPE.SUPPLY`。

新增/关键测试：

- `global-scale`：同一个 GROWTH_SCALE=2 同时缩放 energy 容量/回复、土壤兼容值（已无实际门槛）、brood/wave、目标容量、防御目标与搜索半径；
- `shared-sugar`：局部核心糖为 0、阵营糖池有 50 时仍可扣费，出生不再被局部糖锁死；
- `seed-expansion`：孢子可在远离首都工厂的位置建立新核，不再被工厂位/工厂半径拦截；
- `path-stale`：pathKey 不匹配或当前位置不在缓存 path 上时丢弃旧路径并重新寻路，不静默复用旧 route；
- `spore-brain`：孢子落点读取 TreeBrain core plan，拒绝敌方领土，记录 mode/chosen/score，并保持候选采样；
- `cap-experiment`：当前实验移除储能池/工事数量上限，并把野战掩体/野战兵营上限改为无限制；
- `no-matter-cap`：土壤为 0 时仍可建房，物质总量 UI/函数已不存在；
- `cannon-duel`：两门重炮互相攻击并各自扣结构 HP；
- `no-hidden-animal-loss`：近战攻击者不再自伤，高龄/离境不再隐式扣血；
- `ranged-defense-signal`：12 格重炮/爆破射手打结构时仍生成来源与需求；`defense-reserve`：危险结构保留 70% 战斗单位；`defense-front-budget`：核心受击信号权重高于普通建筑且 9×9 战线键独立；`barracks-plan`：兵营目标至少 2、兵营落在前向军事带；
- `wave-production`：单工厂在资源足够时生成 6 只混编波，不再被每工厂 2 只硬截断；

- `city-build-radius`：城市搜索半径随 targetAnimalCap 从16增长到32，不再固定；
- `no-new-city`：每个 faction 只有一座既有城市；ACTION_INTERFACE 不存在 found-outpost，BRAIN_CAPABILITIES 不存在 city-expansion；新增 CityBrain/outpost 为零；

- `proposal-feedback`：同一 advisor 下不同 action（如 assault:cannon:offense）分开统计，失败 no-energy 会让该 exact action bias=-3；
- `site-claims`：同一轮两个 house 选址会因 footprint claim 选择不同地块；
- `site-cannon-safety`：把敌重炮放在前向军事带时，兵营选址会避开其硬危险半径并选择安全候选；
- `danger-relocation`：危险区的旧住房会被先建后拆地迁移到安全区；
- `counter-battery`：重炮目标选择优先返回射程内敌方重炮；
- `replace-dedupe`：同一 kind/r/c 的 replace 提案即使 clearIds 不同也归一成同一个 construction key；
- `city-ambition`：city targetAnimalCap 高于 baseAnimalCap，house gap >0；defense.turrets/cannons/offenseCannons 由 posture 与 active structural attacks 推导；`action-event-ledger`：player reinforce 与 TreeBrain major-offensive 都进入统一 actionEvents；owner/action/ok/reason 从各自账本归一化；basis 自动关联 ACTION_INTERFACE；
- `action-interface`：reinforce 在 ACTION_INTERFACE 中归 player，basis/feedback 完整；performPlayerAction 成功写 playerActionFeedback；build 等非 player 动作返回 not-a-player-action；
- `brain-action-feedback`：major project 取消/失败写入 TreeBrain actionFeedback 并进入 1200 tick 重试冷却；强制项目可绕过冷却；CityBrain repair 也写 actionFeedback；
- `advisor-feedback`：advisor 只能提自己拥有的 action；最近失败 outcome 会降低该 advisor 的下一轮排序权重；防御/进攻炮的 cannon purpose 不能互换；
- `core-placement-policy`：balanced/attack range 不同；低 support 站点被拒绝；core plan 进入 TreeBrain 状态；
- `attack-package`：大进攻包含 5 种进攻职业；fort 目标包前置 siege+bomber；squad 内有 2 种职业时 mixed 协作生效；
- `start-core-package`：labReset 后 6 个初始核心全部有上下左右四座小炮；
- `energy-budget-feedback`：近期 energy 净流为负时，普通建设 free treasury 按 stress 降额，防御资金仍独立；
- `defense-allocation`：两座城市各自有结构攻击需求时，defenseEnergy 仍是本城 claim，但 free treasury 不再被全体 defenseNeed 整额锁住，成长资金仍可用；
- `facility-package`：能量站 20 格内的工坊获得 energy 配套，engineer 加成进入 support 与 structureReport；
- `purpose-feedback`：house/energy/cannon 提案按 purpose 归一，`budgetRequest.byPurpose` 正确分组；
- `construction-feedback`：成功/失败 outcome 写入 feedback，失败 site 进入 600 tick siteBlocks 冷却；重复占用 site 的失败 reason 为 `preferred-blocked`；
- `core-package`：新核心与上下左右四座 1×1 小炮原子生成，走统一 buildCorePackage 路径；
- `layout-clearance`：4 个 house 中清退 1 个后，在清出的 4x4 范围成功建造 barracks；拆除退 half soil；
- `city-plan`：building house/energy/barracks/workshop 后 desired gap 全部归零，Growth/Energy/Production 不再提议，focus 进入 stable；
- `structure-upgrade`：能量站 tier1→2，能量容量 +80、maxHP 提升，费用按 tier 放大；
- `multi-cannon-batch`：4 门损伤重炮在 4/2/0 工程兵下分别得到 4/2/1 门 active batch，验证批次大小与工程兵数联动；
- `victory-city-unlock`：胜者产生后城市解锁，60 tick 内领土与结构继续增长；
- `victory-no-shell`：胜利不启动炮击庆祝；
- `support-auto`：缺少住房的兵营会让 Growth 自动提出临近住房配套提案；
- `seed-quality`：种子随机先过滤低质量候选，再在剩余优质候选中变化；
- `project-income`：项目从核心代谢新收入获得 50% 专款；
- `project-retarget`：保存期间目标核心消失会立即重选；
- `major-early-result`：大进攻目标提前被摧毁仍生成成功反馈；
- `role-death-stats`：死亡士兵在 `ageAnimals()` 移除前计入 `roleDeaths`；
- `energy-cap-cache`：同 tick 建能量站后本地容量缓存立即失效并更新；
- `idle-rest-spread`：6 个同格空闲士兵会分散到不同休息点，跨多个休息周期不再原地换点；
- `garrison`：步兵被分配到不同关键结构，task=garrison，不会叠到同一结构，且岗位变化后会丢弃旧休息点；
- `role-posture`：attack/defend 改变 guard/engineer 目标与份额，防御子脑信号/暴露会把守卫目标拉高，维修积压会提高工程师目标；
- `front-role-quota`：扇区 front profile 的敌方结构数会提高该扇区 roleQuota 的 siege 份额，全局调用保持 `frontSector=null`；
- `front-pool`：每个 9×9 扇区有独立 target/assigned/roleDeficit/commander，新兵被分配到缺口最大的 front；
- `front-command`：活跃 front 生成独立 STRATEGIC DEFEND root + TACTICAL DEFEND 子命令，单位在无匹配攻击命令时使用局部命令目标，安静后清理；
- `front-budget`：战斗兵出生从所选 front 的 productionBudget 扣款，所有 front 预算耗尽后拒绝继续生产战斗兵；
- `manual-demolish`：玩家 action 可在指定格拆除己方城市结构，并写入 playerActionFeedback；
- `manual-rebuild`：拆除最近手动拆除的己方 house/energy/barracks/workshop 后，复建按钮会在原位置重建；
- `command-tree`：strategic→operational→tactical 父子关系、rootId/children、终态汇总；
- `attack-command`：战斗计划建立 STRATEGIC ATTACK root 与每轴 TACTICAL ATTACK 子命令，`battleAxisFor` 返回命令目标；
- `retreat-command`：核心紧急时建立 STRATEGIC DEFEND root + TACTICAL RETREAT，`battleGoalFor` 返回撤退目标，恢复后清理命令树；
- `regroup-command`：班组过半低血时建立 STRATEGIC REGROUP root + TACTICAL REGROUP，恢复后清理；
- `manual-door`：把己方普通墙改成门后，己方地面单位可通行、敌方仍被阻挡；
- `role-recall`：普通 attack 按比例召回巡逻/非关键驻军，重炮与兵营驻军保留，暴露防御时召回比例为 0；
- `field-voice-role`：班组用局部敌人/目标证据提出 siege 角色调整，Front 听到、City 接受后 siege quota +1；
- `field-voice-build`：低血受击士兵提出掩体请求，FrontBrain 实际建造、写入 Voice history/actionEvents，并验证当前无数量上限实验；
- `field-voice-structure`：受损结构提出 engineer 调整，City 接受后 engineer quota +1；
- `field-voice-structure-build`：受损结构在附近有受伤守军时提出 field-barracks，FrontBrain 作为 owner 接收；
- `thinktank-stuck`：目标连续 600 tick 无有效进展后进入 focus.stalled/stuckTargets，产出 press/switch 建议与消息；
- `thinktank-progress-window`：600 tick 内的 sub-threshold chip 伤害不重置 stalled，有意义伤害才清除停滞记忆；
- `cover-ranged-target`：同等距离下射手/爆破射手优先暴露目标；
- `cover-heal-synergy`：掩体 + 野战兵营范围内的单位治疗量高于仅兵营；
- `cover-suppression`：掩体中的目标被压制时间更短，压制单位伤害 -1（最低 1）；
- `cover-los`：目标在掩体半径外且攻击线穿过目标阵营掩体时被判定遮挡；掩体内/无掩体时不遮挡；
- `thinktank-coordination`：target-press 让 City 提高 siege/bomber quota、Front 提高召回比例，并暴露 thinkTankBias；
- `grand-axes`：实力轴 advantage 与节奏轴 stalemate 可同时成立；拉锯/退守/停战和本土压力 calm/warning/critical 分别分类；
- `sub-brains`：energy=0 + 核心受攻时前三个子脑产出轴和定向消息；GrandBrain 消费子脑轴；主脑写 ack，条件消失后消息 resolved；
- `sub-brain-decisions`：economy 的 energy-stress 消息改变 CityCouncil 的 advisor 偏差；defense 的 core-threat 改变 TreeBrain 的 defensePriority/reserve；City/Tree/Front 都写入 ack；
- `horizon-brain`：1800 tick 窗口内局部交战仍在、但 power/领土份额/核心份额平坦且 9×9 扇区净变化为 0、gross 变化非 0 时得到 `phase=deadlock`、`space=oscillating`；GrandBrain/ThinkTank 消费该 macro 状态并写 ack，breakout/collapse 分类也正确；
- `horizon-adaptive`：上一相位为 deadlock 且样本跨度足够时窗口扩到 2400 tick，busy 阈值按比例提高，并记录 adaptiveReason；
- `field-proposals`：单位可上报卡住/空闲/被压制/进展顺利四种条件，每个作者同一时刻只保留一条；任务卡住会清路径重试并写 `field-triage` 事件；条件消失后进入 history；
- `field-squad-structure`：4 个同班卡住成员形成班组级共识；结构在受击、维修停摆、修复进展三个阶段分别上报 suppressed/task-stuck/progress-good；
- `construction-queue`：连续两轮低预算 council 后，同一 queued key 保留 `queuedAt`，且 `attempts` 递增；
- `repair-crew-target`：重炮在轻/中/重损伤下分别选择 1/2/4 名工程兵，crewMax 仍为 4；
- `energy-ledger`：消耗按 reason 记入常驻账本，不改变能量传输/预算规则；
- `brain-supervision`：strategy guidance 随姿态改变，CityBrain 的维修/防御/进攻反馈会改变 guidance，维修压力可提高 engineerTarget；
- `strategy-mode`：power/threat/damage/signals 分别能产生 attack/defend/guerrilla/balanced 分数并选出对应 posture；
- `target-diversity`：敌方主核全部移除后，战略目标会转移到 nest，而不是直接返回空；
- `defense-budget`：一个 need=1 的结构攻击也会给出 ≥7 的 defenseEnergy，避免防御炮被 turret 价格锁死；
- `entity-state`：士兵/核心/工厂/城市统一快照，士兵有 id、状态、HP、任务和巡逻记录；
- `world-event-trace`：snapshot 差分产生 structure-built/lost，Defense 子脑消费近期己方损失；
- `world-event-animals`：snapshot 差分产生 animal-died，命令树发出 command-issued/ended；
- `world-event-richer`：snapshot 差分产生 task-changed、energy-spent，信号创建/解决写入 signal-created/resolved；
- `core-support`：核心/候选位置评出 ≥2 类设施空间，核心周边支撑数据可读；
- `cannon-role`：防守/进攻炮候选、用途、报告、2 人同修重炮、crewMax=4（当前损伤对应 crew target=2）；
- `cannon-reserve`：有进攻炮缺口时保留 7 energy 战略预购款，项目保存只使用扣除 reserve/cannonReserve 后的自由 energy；
- `cannon-dynamic`：major saving 10/50 时保留一门、40/50 时释放队列并进入 finish 模式，队列按 offer priority 排序；
- `cannon-receipt`：新增 offense cannon 后旧队列订单进入历史，summary 暴露完成数/最后回执；
- `cannon-queue`：城市计划有 2 个进攻炮槽位时建立 2 单城市/方向队列，`cannonReserve=14`，并且每条订单保留目标方向；
- `energy-project`：50 energy 项目专款 → majorOffensive；
- `feedback-loop`：DefenseReport / OffensiveResult；
- `structure-state`：建筑受损 → CityBrain/TreeBrain 报告 → repair job；
- `city-advisors`：7 类顾问；
- `asymmetry`：双方非强制镜像。

## 调试入口

```js
window.__dbg.setPlaying(false);
window.__dbg.advance(600);
window.__dbg.getBrains();
window.__dbg.getCityBrains();
window.__dbg.getTreePolicies();
window.__dbg.getStructures();
window.__dbg.getCoreSupport();
window.__dbg.getWorldState();
window.__dbg.getStateHistory();
window.__dbg.getWorldEvents();
window.__dbg.getCommandTree();
window.__dbg.getFieldProposals();
window.__dbg.getFieldProposalTypes();
window.__dbg.getFieldVoices();
window.__dbg.getSporePlacement();
window.__dbg.getPathSearchSeq();
window.__dbg.getPatrolAudit();
window.__dbg.getSupervision();
window.__dbg.getStrategicGuidance();
window.__dbg.getCannonReports();
window.__dbg.getRepairReports();
window.__dbg.getEnergyProjects();
window.__dbg.getEnergyLedger();
window.__dbg.getFeedback();
window.__dbg.getAttackSignals();
window.__dbg.getRoleDeaths();
window.__dbg.getSubBrains();
window.__dbg.getThinkTanks();
window.__dbg.getRoleQuotas();
window.__dbg.getFrontProfiles();
window.__dbg.getFrontPools();
window.__dbg.getFrontCommands();
window.__dbg.getGuardRecall();
window.__dbg.getBrainMessages();
window.__dbg.getSubBrainCapabilities();
window.__dbg.runRoleExperiments();
```

## 当前边界

仍然没有完成：

- 命令树已支持 STRATEGIC / OPERATIONAL / TACTICAL 父子关系、rootId/children、子命令终态向 root 汇总；城市 BUILD root 下挂 BUILD/REPAIR，战斗计划另建 STRATEGIC ATTACK root 和每轴 TACTICAL ATTACK 子命令，`battleAxisFor` 读取命令目标；核心紧急时建立 STRATEGIC DEFEND root + 每班组 TACTICAL RETREAT 子命令，`battleGoalFor` 读取 RETREAT 目标；一个班组过半成员 HP<45% 时建立 STRATEGIC REGROUP root + 该班组 TACTICAL REGROUP，恢复后清理；门已实现手动设门；
- 手动门已实现（“悬停 + 门”，己方通行/敌方阻挡）；门仍只是手动单格，未做自动门规划或敌军破门；
- 防御预算按 9×9 扇区权重和单信号紧迫度分配；`frontProfiles` 提供每扇区兵力/结构/核心/信号/角色需求轴，`roleQuota(f, sector)` 已按主目标扇区影响生产 mix；`frontPools` 已给每扇区独立 target/assigned/roleDeficit 和 commander 元数据，新兵按缺口分配到 front；活跃扇区已有独立局部 STRATEGIC DEFEND root + TACTICAL DEFEND 子命令和 defenseBudget/defenseWeight；front 另有 productionBudget，战斗兵出生会扣该预算并在耗尽后拒绝继续生产战斗兵。仍没有每战线独立建设预算；
- 战略炮采购已有每城/每方向的 `cannonQueue`、按 offer priority 排序、major 进度驱动的动态保留（70% 门槛），以及订单完成回执：实际新增 offense cannon 时，匹配的旧队列订单进入 `cannonQueueHistory`，`cannonQueueSummary.completedTotal/lastCompleted` 可审计；仍未实现跨城/多方向的加权预算和按目标收益切换（每方当前只有一个城市）；
- 核心仍自动生成四炮包；其他支持设施现在由对应 advisor 自动提“缺少配套”的临近 site 提案，但仍需过 CityCouncil；储能池提案只有在本地电池满时才具备建造条件，因此并非所有支持包都能立刻补齐；
- 实体快照已通过 `worldEvents` 驱动 Defense/Patrol 和 ThinkTank 的近期损失风险；事件差分已覆盖结构建毁/受损、核心建毁、动物出生/死亡/转职、任务变更、项目状态、能量扣款聚合、攻击信号创建/解决和命令生命周期；仍没有逐内部计算/绘制的完整事件化；巡逻/防御的主体输入仍是实时数组和战地摘要；
- 双脑已有 peer audit/guidance/feedback 和 engineerTarget 响应；economy/defense/operations/horizon 四个子脑与消息总线仍是每方全局，`frontProfiles` 是每 9×9 扇区的分析轴并已进入 roleQuota，`frontPools` 记录扇区级 target/assigned/commander 元数据，活跃 front 已有局部 DEFEND 命令根、defenseBudget/defenseWeight 和 productionBudget（战斗生产预算）；但仍不是每战线独立子脑/独立建设预算；命令树已有父子层级，但还不是完全战术化执行；
- 战地汇报（条件）已进入 CityBrain audit / TreeBrain supervision / GrandBrain；班组级 progress/stuck/suppressed 经 operations 子脑进入 GrandBrain 节奏轴，`task-stuck` 仍触发 FrontBrain 清路径重试，`long-idle` 仍主要是摘要信号。战地汇报本身不承载逐条接受/拒绝；角色/设施类提案改由独立 `fieldVoice` 通道记录 accepted/rejected/queued/built 回执；
- horizon 已能检测“局部忙碌但宏观动态平衡”，并在上一相位为 deadlock 时把确认窗口从 1800 延长到 2400 tick，同时按窗口比例放大 busy 阈值；`sub.adaptive`、`evidence.adaptiveWindow/adaptiveReason` 可审计。基础窗口和放大系数仍是手工参数，尚未根据大量对局分布学习；
- 重炮与 major-offensive 的长期预算比例/交替：已有按 major 进度分阶段释放队列的动态保留（<70% 保 1 门、≥70% 释放）、按 offer priority 排序和订单完成回执；仍未实现多阶段收益比较、冷却/回收和跨城加权分配（每方当前只有一个城市）。
- 战术编制 quota 的计数仍是每方全局；`frontPools` 把新兵按扇区角色缺口分配到某个 front（`a.frontSector`），活跃扇区已有独立局部 DEFEND 命令根与 defenseBudget/defenseWeight；但全局 roleQuota 仍偏每方总量；front 已有自己的 productionBudget（战斗生产能量）并在耗尽后拒绝战斗生产，建设预算仍未按 front 独立。普通 attack 召回以 0.45 为基准，先乘防御子脑系数，target-press 再加 0.15 并封顶 0.68。角色提案只改变 quota 偏置（每角色 ±3），不直接产兵；设施提案当前实验取消 6 掩体/3 野战兵营数量上限和每次 2 个上限，仍受 2×2 合法性、能量和生命周期约束；重炮/储能/工事的固定数量上限也移除，资源与占地仍是约束。ThinkTank 已加入 per-epoch 有效进度阈值与 chip 伤害区分，但场支援权重、press/switch 判定、阈值和 6 个 epoch 的停滞记忆仍是手工启发式；掩体已有伤害减免、低血撤离偏好、远程目标偏好、掩体-兵营治疗协同、远程命中后的压制（`suppressedUntil`，掩体内持续时间更短、被压制者伤害 -1），以及掩体遮挡后的严格视线判定（遮挡射击转为压制、不造成伤害）。

这些边界会直接影响后续行为，不能把当前状态当成“完整游戏”。

## 相关文件

- [ARCHITECTURE.md](ARCHITECTURE.md)：当前架构、数据流、回路。
- [CODE_MAP.md](CODE_MAP.md)：主要状态与函数索引。
- [MILITARY_INFRASTRUCTURE.md](MILITARY_INFRASTRUCTURE.md)：工种、结构、炮、维修。
- [ENERGY_HIERARCHY.md](ENERGY_HIERARCHY.md)：energy、reserve、项目、预算。
- [AGENTS.md](AGENTS.md)：维护规则与验证要求。

## AI 协助

规则设计、迭代取舍和最终版本由作者负责；代码与文档在 DeepSeek Harness 的协助下完成，并用 `window.__dbg.runRoleExperiments()` 做回归检查（当前 175/175）。没有第三方素材。





















































































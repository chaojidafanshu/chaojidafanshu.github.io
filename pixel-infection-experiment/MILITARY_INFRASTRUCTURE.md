# 军事基础设施 — 当前状态

当前实现已从“城墙/驻军提案”推进到 footprint 结构、顾问提案、结构级维修、重炮 crew target、多炮 1/2/4 批次、结构 tier 升级、自动清障 replace 与设施配套加成；另有 GrandBrain 元战略脑与 ThinkTank 目标/僵局脑。门/手动重建仍未实现；手动拆除已通过“悬停 + 拆”/`manual-demolish` 实现，不在本文冒称门或重建已实现。

## 1. 工种

| role id | 工种 | 基础 HP | 职责 |
|---:|---|---:|---|
| 0 | 步兵 | 7 | 工厂/城步兵、预备队、巡逻 |
| 1 | 突击兵 | 10 | 近战、目标推进 |
| 2 | 爆破兵 | 6 | 爆炸拆除、范围伤害 |
| 3 | 施工兵 | 1 | 施工/维修 |
| 4 | 维修兵 | 1 | 工厂间维修/支援 |
| 5 | 攻坚兵 | 11 | 远程拆除方块/炮台 |
| 6 | 工程兵 | 2 | 筑造/结构维修 |
| 7 | 射手（射手） | 6 | 远程反士兵 |
| 8 | 爆破射手 | 12 | 远程、范围溅射、结构与士兵 |
| 9 | 蠢虫（非智慧生物） | 5 | 不排队/不寻路；和平期也会在巢边刷出但不移动，战争期直线冲撞敌核/敌巢/结构/士兵；每方上限8，每90 tick 产2只 |

- 士兵不育，只能由工厂生产。
- 冠军是攻坚兵上的强个体特质（+40 HP/+5 伤害/体型放大/金冠），不是新兵种；每方同时最多2名，阵亡后每900 tick 补到2名。
- 蠢虫不属于 AI 编制；`isCombatRole` 返回 false，`chooseRole`/角色配额/攻击波不会生产它；由工厂按 `BUG_SPAWN_EVERY` 独立产出。普通士兵没有硬上限（`animalCap` 仍为 Infinity）；数量由 energy、brood 积累率、出生间隔和攻击波共同约束。
- 步兵可被 PatrolAdvisor 分配 `patrolDuty`；不是新兵种。
- 没有侦察兵、巨型单位或空壳。
- 所有 9 工种都在全工种模拟战斗中生成。
- 生产比例由 `roleQuota(f)` 决定：strategy + 敌方结构/士兵数量 + defense 子脑 coverage/corePressure/signals → guard/engineer/raider/bomber/siege/spitter/heavy 目标；`chooseRole` 按缺口×局部证据选择。`guardTarget` 在 attack 下降低、defend 下提高，兵营驻军容量/核心/重炮给最低保底；`engineerTarget` 随 posture 与维修积压变化。普通 attack 按比例召回巡逻/非关键驻军，cannon/barracks 驻军保留；major/desperation 全部释放。详见 `ARCHITECTURE.md` 4.1。
- 士兵有独立 `fieldVoice` 行动提案：班组提 role-change（siege/spitter/heavy/guard），受损结构可提 engineer/guard，低血/受击单位提 field-cover/field-barracks；City 按 quota/姿态/防御接受拒绝，Front 执行或排队。掩体为 2×2/2 energy/14 HP/1200 tick，半径 5 减伤 35%；野战兵营 2×2/4 energy/18 HP/1800 tick，半径 5 回复；以 FrontBrain 班组质心选址。当前 cap-removal 实验取消每方数量上限和每次最多 2 个上限，只保留 energy/空位/生命周期约束；低血 evade 优先己方掩体格，远程单位同等距离优先无掩体目标，掩体 + 野战兵营治疗 ×1.45；远程命中施压（`suppressedUntil`），掩体半径外遮挡攻击线、目标选择优先有效视线、遮挡射击转为压制；掩体内压制时间 ×0.6。详见 `ARCHITECTURE.md` 2.4.1、7。

## 2. 结构规格

```text
barracks 4×4
energy 3×3
house 2×2
workshop 2×2
cannon 2×2
turret 1×1
wall 1×1 legacy T_FORT
storage 1×1 legacy T_FORT
```

结构记录：

```text
id / f / kind / purpose
anchor / footprint / cells
hp / maxHp / state
nestId
energyCap / energyRegen
animalCap / guardBonus / engineerBonus
```

- 重炮有 `purpose: defense|offense`。
- `structureReport` 会列出 HP、damaged、用途、格数和功能产出。
- `structureReports` 在 TreeBrain 侧按城聚合。
- 重炮建造当前为 7 energy + 4 soil；弩塔 2 energy + 1 soil；储能池 6 energy + 2 soil。
- 重炮 20 格内有工坊时触发设施配套包，伤害 +1；位置不固定，structureReport 会记录 support。
- 能量站、兵营、住房、工坊、重炮、弩塔都由 CityBrain/顾问提议，再经 CityCouncil。

## 3. 建设路径

```text
DefenseAdvisor / AssaultAdvisor / Growth / Energy / Production / Logistics / Patrol
→ CityBrain advisors
→ CityCouncil（预算 + footprint 冲突）
→ ensureCityStructures
→ buildHeavyTurret / buildCityTurret / buildCityStructure / buildEnergyStorage
```

当前没有：

- 固定地块容量；
- 发育等级门槛；
- 建设批次硬上限；
- maxOutposts 概念不存在；没有新城/前哨；
- TreeBrain 最终审批。

位置由直接合法 footprint 查询给定；CityCouncil 记录 selected、deferred、budgetLedger。自动城墙/自动围城已移除。

## 4. 炮

### 提案

- `defenseAdvisor`：防守炮，候选来自 `cannonSiteOptions().defense`，按压力/核心距离评分；
- `assaultAdvisor`：进攻炮，候选来自 `cannonSiteOptions().offense`，目标来自 `battle.target`；非停战时存在；
- 每类最多 3 个候选；一个候选 2×2 footprint；
- CityCouncil 同时看到防守炮、进攻炮、弩塔；
- 当前 `cannonReport` 记录 candidates/offers/selected/deferred/built；TreeBrain 有 `cannonReports` 和 `cannonSummary`。

### 维修

- 受损结构生成 `repair:s:<id>` 结构级 job；
- 重炮 `crewMax = 4`，普通结构 1；重炮按损伤/威胁选择 `crewTarget = 1/2/4`；
- `claimRepairJob` 只允许最多 crewTarget 个工程兵共同 claim 同一重炮 job；
- 每个工程兵单独支付 `CFG.ENERGY_REPAIR` 与 `CFG.REPAIR_COST`；
- `finishRepairJob` 在结构 HP 满时完成并清空 crew；
- `repairReports` 记录 crew/crewMax、HP、priority。

### 升级

- 结构 tier 初始 1；无合法新地块时 Growth/Energy/Production advisor 提 `upgrade`；
- 费用 = base energy×tier、base soil×tier；
- tier+1 增加 maxHP，house/energy/barracks/workshop 的容量/加成和能量站回复按 tier 累加；
- 升级不占新 footprint，可进入 constructionQueue。

### 当前缺口

- 同一门重炮有 1/2/4 人 crew target；多门炮按可用工程兵组成 1/2/4 门 active batch，只有 active batch 的炮 job 允许新工程兵 claim；4/2/0 工程兵下 4 门损伤炮对应 4/2/1；
- TreeBrain 已根据每城 `offenseCannons` 计划缺口建立 `cannonQueue`（城市/目标/cost=7，逐单保留款）；major 保存/active 时只保下一门炮；尚无队列内重排、逐单完成回执和动态跨城分配；
- 城市共享 treasury 和战略炮队列已经为多个进攻炮槽位保留能量；防守炮仍依赖 active structural signal 的 defenseEnergy，可能继续 deferred；
- 炮的进攻用途目前通过目标选择和集中轴体现，没有独立炮击任务队列。

## 5. 攻击信号与战役

- 目标受击生成 AttackSignal；
- FrontBrain 派最近单位，写 defenseRequest；
- 需要增援时 `reserveRequest`，TreeBrain 释放预备队；
- 信号到期或目标存亡生成 DefenseReport；
- 大进攻项目完成后 target 锁定、1800 tick、三轴 core、waveCap +2；
- 目标评分会参考上次 majorOffensive 失败结果；
- strategy 由 power/threat/damage/signals 连续评分选 balanced/attack/defend/guerrilla；attack 模式会集中两个目标轴；
- 战略目标已扩展到 core/nest/T_FORT； spores 仍不是直接战斗目标；

## 6. 当前缺口

- 完整命令树与战术重分配；
- 门；
- 拆除、结构改建；
- 重炮批量维修的队列化、战略炮队列的优先级重排和逐单完成回执；
- 多子脑监督与跨城预算优化；
- 单位角色/位置/任务选择的更细粒度策略。

验证：`cannon-role`、`cannon-reserve`、`attack-signal`、`attack-reserve`、`feedback-loop`、`structure-state`、`repair-jobs`、`repair-crew-target`、`multi-cannon-batch`、`structure-upgrade`、`heavy-archer`、`victory-city-unlock`、`victory-no-shell`、`seed-quality`、`field-proposals`、`field-squad-structure`、`grand-axes`、`sub-brains`、`sub-brain-decisions`、`horizon-brain`、`horizon-adaptive`、`role-posture`、`role-recall`、`field-voice-role`、`field-voice-build`、`field-voice-structure`、`field-voice-structure-build`、`thinktank-stuck`、`thinktank-progress-window`、`thinktank-coordination`、`cover-ranged-target`、`cover-heal-synergy`、`defense-front-budget`、`cannon-queue`、`support-auto`、`world-event-trace`、`cover-suppression`、`cover-los`、`cannon-dynamic`、`front-role-quota`、`front-pool`、`front-command`、`front-budget`、`manual-demolish`、`site-cannon-safety`、`danger-relocation`、`counter-battery`、`manual-rebuild`、`manual-door`、`cannon-receipt`、`command-tree`、`city-command-root`、`attack-command`、`retreat-command`、`regroup-command`、`world-event-animals`、`world-event-richer`、`spore-brain`、`cap-experiment`、`path-stale`；当前 175 项全部通过。























































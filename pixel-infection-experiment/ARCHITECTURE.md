# 像素传染 V3 — 当前实现架构

本文件描述 `index.html` 的当前实现事实。历史设计和旧实验不再作为实现依据；函数/API 索引见 [CODE_MAP.md](CODE_MAP.md)。

## 1. 整体分层

```text
渲染层 / 页面外 UI
        ↑
模拟世界（cell / animals / nests / structures / energy）
        ↑
执行层（FrontBrain → SquadGroup → animal task/build/repair/combat）
        ↑
决策层（GrandBrain 元战略 + ThinkTank 建议 + TreeBrain + CityBrain 并行）
        ↑ 轴 / 定向消息
领域子脑层（economy / defense / operations / horizon）
        ↑
世界、CityBrain audit、attack signals、fieldBoard、fieldVoice、battle plan
```

TreeBrain 与 CityBrain 是同级并行：

- TreeBrain：战略目标、policy、reserve、major-offensive 项目、攻击波策略；
- CityBrain：每城本地的七类顾问、CityCouncil、建设预算与结构生成；
- 领域子脑：每方 economy / defense / operations / horizon，只产出领域轴和定向消息，不拥有最终决策权；ThinkTank 产出目标建议和协同消息，不拥有生产/预算最终权；
- 两者通过 policy、预算、目标、报告、反馈互相影响；没有 TreeBrain 最终审批。
- FrontBrain 负责把 battle plan 和防御请求落到单位；它是战役执行层，不是 TreeBrain 下属的审批层。

## 2. 世界状态

主要数组/对象：

```text
terrain / cell / hp / turf / rootAt / age
nests[]                    2×2 工厂工厂、cells、本地 energy、homeCore、nextSpawnAt（永久、多工厂）
animals[]                  所有士兵、role、home、task、repairJob/buildJob
structures[]               footprint 结构：兵营/能量站/住房/工坊/重炮/弩塔
structureIdAt[]            每格指向 structure id
energy[2]                  阵营全局 treasury
brains[2]                  TreeBrain
cityBrains[f][]            CityBrain
treePolicies[2]
strategy[2]                当前 posture：strategyChoice 连续评分
attackSignals / feedback   通过 brain/城市对象存放
energyProjects             挂在 brain 上
```

固定底层规则：

- 地面/空中层分离；道路是隐藏地面路；地面士兵不能站结构。
- 结构使用 footprint 与整体 HP；每个 T_FORT 格仍是底层占位与维护成本来源；胜利不再使用炮火销毁，而是胜者城市解禁扩张。
- 没有 P 核、移动核、复活；孢子是唯一繁殖来源，士兵不育。
- 能量是唯一经济资源；糖/粮仓/饥饿/运粮已删除：`factionSap` 恒为 Infinity，`spendLocal` 为兼容 no-op；多工厂每工厂 15 tick 一兵，工厂不可摧毁且不计入活体灭绝；`spendPlantEnergy` 让根系/枝叶/孢子繁殖按旧糖成本×1.0扣能量，能量为零时停止新增组织。
- 物质总量与有限土壤门槛删除；`takeSoil()` no-op，土壤不再阻止根系、建筑、士兵或孢子。
- 士兵不再有攻击自伤、离境扣血或寿终；HP 只来自战斗、饥饿、结构/炮火或明确效果。重炮在射程内优先攻击敌方重炮（反炮兵），其次攻击普通结构/核心/工厂/士兵。

## 2.1 核心选址与设施配套

- `coreSupportScore(f,r,c,radius,existingCore)` 使用现有 `cityStructureSpec` 与 footprint 规则评估周边能量站、住房、兵营、工坊、重炮、弩塔的可建设空间，并记录现有设施、邻近工厂、敌方压力。
- 所有核心统一经 `buildCorePackage` 生成：`coreTurretPackageOk` 检查上/下/左/右四格，核心与四座 1×1 T_FORT 小炮一起创建；四炮是核心组成部分，不额外收费；初始核安装炮包后，开局枝避开炮位；
- TreeBrain 核心落点：`corePlacementPlan(f)` 由 strategy 推导 desired/range/target，`corePlacementDecision` 检查 support、clustered、exposed；不再检查 hasNestSpot、redundant-near-nest、isolated-from-nests；desired 是软目标，overTarget 只进审计（不再 core-budget 硬拒绝）；`updateSpores` 必须通过该决策才能萌发；`corePlan`/`lastCoreDecision` 保留在 brain 上供审计；
- 设施配套包（加成而非硬前置，半径 20 格，位置不固定）：`FACILITY_PACKAGES` 定义 energy/storage、barracks/house、workshop/energy、cannon/workshop；`structureSupportInfo` 计算 active/bonus；energy cap、guardTarget、engineerTarget、cannon damage 读取它；`bestSupportPartnerSite` 为缺少配套的基地结构找最近合法 partner site，并交给 Growth/Energy/Production/Logistics advisor 形成正常提案（仍需 CityCouncil 预算）；`bestCitySite` 对合法 site 加 support 权重，并以 `enemyCannonsFor`/`citySiteCannonDanger` 避开敌重炮危险区；`structureReport` 和 world `structureRecords` 带 support。
- 孢子落点先过 TreeBrain：`sporeSpot` 读取 `corePlacementPlan` 的 mode/emergency/target，按己方领土、核心密度、支援设施、敌压、目标方向和 immediate core/turret 可行性给候选打分；敌方领土、道路、动物占位、已有孢子和占用格被拒绝。`plantQualityPick` 只在高质量区间加权，保留采样变化；`brains[f].lastSporePick` 记录 mode/far/origin/chosen/candidates/score/target，`getSporePlacement()` 可审计。
- 新孢子萌发在前述落点附近（`bestCoreSiteNear`）再选择最高 support 的空位；至少需要 2 类设施空间；不是直接使用落地格。正常搜索半径 1，emergency 8；`updateSpores` 仍必须通过 `corePlacementDecision`。`sporeCells` 是孢子占位 Set，随 add/remove/reset 维护，候选查询不再逐个扫描 spores。
- 实验版起始点 `findStartPair` 按各自 Y 选择、列左右镜像；手动起点保持用户指定的 Y/列。原版保持双方同 y。
- 没有分工厂/前哨/新城概念；每个 faction 一座既有城市，增长只通过新建/升级既有城市结构。
- CityBrain context 的 `coreSupport` 暴露当前核心位置支持。
- 这是**选址/容量评分**，不是自动施工；设施仍由 CityBrain/顾问建设。

## 2.2 实体状态记录

- 士兵有稳定 `id`；`refreshEntityStatuses()` 写入 `entityState`、`stateChangedAt`、`everPatrol`、`deadAt`。
- `buildWorldState()` 生成 animals / cores / nests / spores / structures / cities / projects / signals / field / fieldVoices / subBrains / brainMessages 的统一快照；记录 alive、HP、任务、巡逻、build/repair job、AI queue/emergency 等。
- `refreshWorldState(true)` 每 40 tick 记录一次；完整快照保存最近一份，`stateHistory` 保留最近 24 个摘要（含 field、fieldVoices 与子脑摘要）；同时对比前后完整快照产生有界 `worldEvents`（structure/core built/lost、structure-damaged、animal-born/died/role、task-changed、project-started/status、energy-spent，最多 1024 条），命令/信号层写 command-issued/ended、signal-created/resolved；`getWorldEvents()` 可审计。
- `patrolAudit()` 记录 guards / patrolDuty / patrolTasks / everPatrolled / patrolOwners。
- 快照不再只记录：worldEvents 差分驱动 Defense 子脑的 `recentWorldLosses`、Patrol 的近期损失比例、ThinkTank 的扇区 `eventRisk`；事件类型已扩展到动物、任务、结构损伤、项目、能量扣款、信号与命令；其余主体仍以实时数组和战地摘要为输入。
- 士兵死亡在 `ageAnimals()` 移除尸体前记录到 `roleDeaths/roleDeathsF`；同 tick 晚段死亡由 `trackRoleDeaths()` 补齐，避免统计只覆盖炮塔击杀。

## 2.3 双脑互相监督

- CityBrain 输出 `city.audit`（repairBacklog/repairPressure/deferredOffers/offenseDeferred/defenseNeeded/idle/localEnergy）；
- TreeBrain 聚合 `brain.supervision`，把 city demand 转成 defensePriority、cannonReserve、repairPressure 等策略输入；
- `strategicGuidance(mode, audits)` 把 strategy 转成 advisor 权重，同时吸收 CityBrain 的维修/防御/进攻/闲置反馈；
- `conveneCityCouncil` 使用 policy.guidance 调整提案优先级；TreeBrain 不最终批准建设，CityBrain 仍拥有自己的执行权；
- 子脑提案所有权：`ADVISOR_CAPABILITIES` 限定 defense/assault/growth/energy/production/logistics/patrol 的 action 类型；`advisorCanPropose` 过滤越权项并记录 `city.invalidProposals`；
- 子脑反馈：`advisorFeedbackStats` 从 `city.constructionFeedback` 按 advisor 聚合 attempts/built/failed/confidence/bias/lastReason；bias 进入 council weightedPriority，形成 提案→执行→该 advisor 历史→下一轮优先级 的闭环；
- leader action feedback：`recordBrainAction` 写入 `brains[f].actionFeedback`；major-offensive 取消/失败写入 `majorCooldownUntil=t+1200`；没有 found-outpost/新城市动作。
- action interface：`ACTION_INTERFACE` 枚举 label/owner/basis/feedback/effect；player 动作走 `performPlayerAction`（reinforce/manual-fortify/manual-turret/manual-cannon）并写 `playerActionFeedback`；AI 动作仍由 owner 自己的路径执行并回写各自 feedback；FrontBrain 还拥有 `field-inbox`/`field-triage`，处理下层战地汇报；
- action event ledger：`recordActionEvent` 把 player/tree/city/advisor 的 outcome 归一成 owner/action/faction/cityId/ok/reason/basis/detail，写入 actionEvents（环形 256）；各 owner 决策账本保留；advisor outcome 也写入统一流；
- action selection：`city.proposalFeedback` 按 exact action 聚合；attempts 加成限 2；`conveneCityCouncil` 顺序生成 advisor 并 claim footprint，`bestCitySiteForProposal`/`cannonSiteOptions(..., claims)` 避免同轮重复选址；replace 的 key 忽略 clearIds，council 末尾去重；
- `engineerTarget` 在维修压力存在时提高工程兵目标；这是 peer report 驱动的生产响应，不是树脑命令。

## 2.4 战地汇报（自下而上提案）

- 通道：`unit`、`squad`、`structure` → FrontBrain inbox → CityBrain audit / TreeBrain supervision / GrandBrain audit。它是报告与分诊通道，不是新的决策层，不创建城市或兵种。
- `brains[f].fieldBoard` 保存 `active`（每作者最多一条当前最紧急提案）、`history`（最近 48 条关闭/替代记录）、`summary` 和各层 `seenAt`。`FIELD_THINK_EVERY=40`，由 tick 在策略/大脑/城市/前线更新前调用 `updateFieldBoards()`。
- 四类：`suppressed`（近期受击/低血/近敌/撤离；结构被攻击）、`task-stuck`（有任务但 200 tick 无位移/伤害/维修/建造进展；班组有 35% 成员卡住；维修 job 停摆）、`long-idle`（无驻军/巡逻且 600 tick 无移动；结构不报此类）、`progress-good`（最近 120 tick 有实际进展）。
- 每个作者只报一条，因此不产生“每个 tick 每名单位一条消息”的风暴。班组级是共识层：警戒/卡住至少 `max(2,ceil(成员数×0.35))` 人，进展至少过半，空闲要求全员。
- 每条提案带 author/kind/位置/urgency/confidence/evidence；条件持续时刷新 `seenAt` 与证据，条件消失进入 history，类别变化标记 `superseded`。FrontBrain triage 对 `task-stuck` 清缓存路径并重试（最多 `FIELD_RETRY_LIMIT=3`），写入 `ACTION_INTERFACE["field-triage"]` 的 actionEvents 记录；其他类型只做确认/路由并向 summary 提供计数。
- 上层取得的是摘要：`city.audit.field`、`brain.supervision.field`、`grand.field`、`front.field`；`getFieldProposals()` 返回 active/history/summary/triage 及各层 seenAt。设计上保留正向 `progress-good`，防止上层只听见坏消息；同时保留 `summary.net`、urgent/positive 和 squad 计数。
- 当前只把 `task-stuck` 的 FrontBrain 重试接到执行；班组级 `suppressed`/`progress-good`/`task-stuck` 计数先进入 operations 子脑，再进入 GrandBrain 的 `tempo` 轴，`long-idle` 仍主要作为上层审计输入；fieldBoard 本身仍无逐条 accept/reject 回执队列。单位每条的作者反馈记录在 `handling` 数组中。
- 相关行动：FrontBrain 的 `field-triage`；每条汇报不是命令，不改变 CityBrain/TreeBrain 的预算与策略所有权。

## 2.4.1 士兵提案（fieldVoice）

- `brains[f].fieldVoice` 是独立于条件汇报的行动提案通道，每 `FIELD_VOICE_EVERY=40` tick 刷新，history 32 条。它只提出问题，仍由现有 owner 决定：角色提案由 CityBrain 处理，设施提案由 FrontBrain 处理。
- 角色提案来自真实 FrontBrain 班组（author=squad）：目标/附近有工事且没有 siege → focus siege；面对近战群缺 spitter → spitter；面对远程群缺 heavy → heavy；过半成员低血且 defense 子脑吃紧 → guard；reduce 都是 raider。受损/受攻结构（author=structure）也可提 engineer（HP<72%）或 guard（防御子脑吃紧）；每方最多 2 条结构角色提案。
- 设施提案有两种作者：受击/低血的战斗单位（author=unit）附近 10 格无己方掩体 → `field-cover`，已有掩体但重伤且无近距野战兵营 → `field-barracks`，每方最多 4 条士兵设施提案，按位置 7 格去重；受损/受攻结构（author=structure）在附近 8 格有受伤守军时也可提 `field-barracks`（无近距野战兵营时优先）或 `field-cover`（无近距掩体时），每方最多 2 条结构设施提案。结构设施请求仍由 FrontBrain 建造，不授予结构执行权。
- 状态：`status=open/heard/accepted/rejected/built/resolved` 与 `decision=pending/accepted/rejected` 分离；City 对接受的角色提案写 `role-mix`，拒绝写 quota-satisfied/defend-posture/attack-defense-covered/no-structure-target；Front 建设施写 `field-voice-build`，容量不足写 `build-queued`，无 site/建造失败写 `build-pending`。
- 效果：`resolveFieldRoleVoices` 只在 `target > count` 且不与 posture/defense 冲突时接受；`fieldRoleVoiceBias` 将 accepted 提案合并为每方 focus +1/reduce −1（每角色 ±3），`roleQuota` 直接读取。被拒绝的角色提案保留到 TTL，条件仍在时刷新提案；TTL 到后重新提出。设施建成后从 active 进入 history。
- 降级：当防御子脑 exposed/critical 时，Front 的普通 attack 召回、角色 push 和设施选址都受到覆盖/能量约束；field voice 不授予新动作权限，也不创建新兵种或城市。

## 2.5 终局

- `victoryWinner >= 0` 后 `tickVictoryExpansion()` 继续推进胜者的领土与城市建设；`victoryUnlock` 解除能源、领土、道路与建设半径限制。
- 胜者城市按 BFS 扩大 turf/根，并循环建造 house/workshop/barracks/energy/turret，同时继续 CityBrain/枝叶增长；败者冻结。
- 不再启动胜利炮火；手动增援/工事按钮仍被拒绝；重置或换种子重新开局。

## 3. TreeBrain

主要职责：

- `pickWarTarget`：扫描敌方 core/nest/T_FORT；core/nest/结构按价值与距离/防御成本评分；onlyCore 用于 major-offensive；
- `buildBattlePlan`：三轴进入方案、目标、stalled 检测；
- `buildTreePolicy`：生成 reserve、defensePriority、targetCore 等 policy；
- 能量项目：创建/执行 `major-offensive`；
- 攻击波：`updateWaves` 使用 strategy、waveCap、major offensive 效果；`wavePerNest=max(2,ceil(waveCap/nestCount))`，单工厂也能生成完整波；`NEST_BROOD_RATE=0.03*GROWTH_SCALE=0.06` 继续积累 brood，但每工厂实际出生由 `NEST_SPAWN_INTERVAL=15` 硬限制，多工厂叠加；
- 攻击波混编：`ATTACK_ROLE_PACKAGES` 为 大进攻/总攻/强攻/突击兵/进攻/反击 定义角色包；`attackRolePackage(label,targetKind)` 对 fort/结构前置 siege/bomber、nest 前置 spitter/heavy；`spawnAnimal(...,forcedSquad)` 让每波按 id/序号分配到 squad；`lastWave` 记录 roles；
- 协作伤害：`squadHasMixedRoles` 以 tick 缓存 squad 内战斗职业集合，≥2 种时基础攻击、siege、spitter、heavy archer 伤害 +1；
- 接收 CityBrain 报告和反馈。

当前 strategy 由 `strategyChoice` 对 power ratio、core threat、core damage、active structural signals、major offensive 计算连续分数后选择；不是固定 balanced。attack 模式把两个 squad 放到目标轴；major offensive 仍三轴 core。

大进攻：

```text
major-offensive cost = 50
核心代谢新收入 50% + reserve 之上的自由能量 → saved
saving 中目标失效 → 重选 / 取消退款
project saved → ready
→ brain.majorOffensive
→ 目标锁定 + 1800 tick + 三轴 core + waveCap +2
→ 到时或目标提前被毁 → lastOffensiveResult
```

## 3.1 领域子脑与消息总线（economy / defense / operations / horizon）

- 每方 `subBrains[f]` 包含 `economy`、`defense`、`operations`、`horizon`；前三个每 60 tick，horizon 每 300 tick 抽样、最多 10 份、基础窗口 1800 tick；上一相位为 deadlock 且样本跨度足够时把确认窗口扩到 2400 tick，并按窗口比例放大 busy 阈值（`sub.adaptive` / `evidence.adaptiveWindow/adaptiveReason`）；不新增 action owner。`updateGrandBrains()` 发现本 tick 尚未更新时会补一次，同 tick 幂等。
- 轴：
  - economy：`energy` rising/steady/falling、`reserve` deep/thin/empty、`stress` low/medium/high、`repair` clear/queued/backlog、`growth` open/tight/blocked；来源 energyLedger、CityBrain audit、repairJobs。
  - defense：`corePressure` calm/warning/critical、`signals` low/medium/high、`coverage` covered/thin/exposed、`repair` clear/queued/backlog；来源 attackSignals、自有核心 HP、structure signals、defenseRequest、近期 worldEvents 发生的己方结构/核心损失。
  - operations：`tempo` advancing/stalemate/mixed/retreating/steady/quiet、`target` quiet/unknown/progress/steady/stalled、`attrition` favorable/even/unfavorable、`squads` quiet/progress/mixed/stalled/pressured/steady；来源 battle、fieldBoard、击杀/损失、目标掉血/停滞。
  - horizon：`phase` warmup/breakout/collapse/deadlock/grinding/buildup/quiet、`balance` widening/narrowing/flat、`territory` advancing/receding/flat、`space` static/oscillating/moving、`activity` busy/quiet；基础窗口 1800 tick，上一相位为 deadlock 时自适应到 2400 tick，9×9 扇区、相对领土份额和核心份额判断。deadlock = 局部仍忙碌但 power 比率/领土份额/核心份额净变化低于阈值；不是“某个单位没动”。
- 消息总线：`brainMessages[f]` active + `brainMessageHistory[f]` resolved；每个 `(from,to,topic)` 一条 active；带 `level`（info/warn/alert/opportunity）、summary、evidence、confidence、urgency、ackAt/ackBy/ackAction。条件消失时 resolved 至 history，最近 64 条。
- 消费关系：
  - GrandBrain 只组装子脑轴：power/momentum 自算，tempo 取 operations，threat 取 defense，economy 的 stress/reserve/repair 修正策略偏置，horizon 的 deadlock 惩罚当前模式偏置并提高 UCB 探索，breakout/collapse 加 attack/defend；`axisEvidence.subBrains` 保存四轴。
  - CityCouncil 把 economy/defense/operations 的消息转成 advisor 优先级（energy-stress、repair-backlog/debt、core-threat、coverage-gap、signal-load、front-retreat/stall/progress、attrition-heavy、growth-blocked）；写 `ackBy=city`；audit 保存 `subBrains/subBrainMessages`。
  - TreeBrain 把 core-threat/coverage-gap/signal-load/repair-debt、energy-stress/reserve-low/repair-backlog/growth-blocked、front-stall/retreat/mixed/attrition-heavy 转成 `reserveEnergy` 与 `defensePriority`；写 `ackBy=tree`；`supervision.subBrainMessages` 留痕。
  - FrontBrain 用 defense core/coverage/signal 与 operations retreat/attrition 消息调整 `frontReserveFraction` 和 `attackReserveFraction`；写 `ackBy=front`。
  - ThinkTank 收到 horizon 的 `macro-deadlock` 后惩罚上一目标所在 9×9 扇区，并让第二弱点换扇区；写 `ackBy=thinktank`。ThinkTank 自己产出 target-stuck/target-press/target-switch/target-better，发给 grand/tree/front/city；四脑分别以 target-memory/role-mix/press-recall/tree reserve 响应并写 ack。
- 权限边界：消息只改变现有 brain 的优先级/预算/预备队/目标偏置，不执行新动作；四个 domain 子脑 axes 仍是每方全局；`frontProfiles` 是每 9×9 扇区的分析轴并已进入 roleQuota，`frontPools` 记录扇区级 target/assigned/roleDeficit/productionBudget/commander 元数据（含 defenseBudget/defenseWeight）且新兵按缺口分配，战斗兵出生扣该扇区 productionBudget 并在全部耗尽后拒绝继续战斗生产，活跃 front 另有局部 STRATEGIC DEFEND root + TACTICAL DEFEND 子命令；但仍不是独立子脑/独立建设预算；horizon 阈值仍需更多对局校准。
- `getSubBrains()`、`getBrainMessages()`、`getSubBrainCapabilities()` 可审计；worldState 含 subBrains 与 active brainMessages，stateHistory 含子脑摘要；面板四轴条下显示子脑摘要（含长期相位），悬停看全部子脑轴。

## 3.2 GrandBrain（元战略脑）

- 每方独立 `grandBrains[f]`；每 600 tick 重新决策，其余 STRATEGY_EVERY 更新状态/intel。
- 多轴状态：`axes.power`（winning/advantage/even/behind/losing，战力比阈值，自算）；`axes.tempo`（advancing/stalemate/mixed/retreating/steady/quiet，取 operations 子脑；其来源是战地汇报的班组进展/卡住/压制、目标掉血与停滞、击杀/损失、核心受攻，不受 threat 轴硬覆盖）；`axes.threat`（calm/warning/critical，取 defense 子脑的攻击信号/核心 HP/结构信号；停战期恒为 calm）；`axes.momentum`（up/flat/down，以 180 tick 更新之间的双方战力比变化判定）。各轴独立，`power=advantage + tempo=stalemate`、`tempo=advancing + threat=critical` 都是合法组合。
- `gb.state` 保留为 power 轴的旧别名；完整维度在 `gb.axes`，并附 `tempoScores`、`axisEvidence` 以便审计。`axisEvidence.subBrains` 保存四个子脑轴；`getGrandBrains()` 返回全部轴与 `macroPhase`。
- 决策使用组合轴：tempo=stalemate 提高 attack/guerrilla 偏置，mixed/advancing/retreating 各有不同偏置；threat 提高防御/巡逻权重；momentum 给小幅倾向；economy 的 stress/reserve/repair 会压低 attack、提高 balanced/defend；horizon 的 deadlock 惩罚当前模式偏置并提高 UCB 探索，breakout/collapse 分别加 attack/defend；reward 包含节奏项。major-offensive 的门槛仍看 power=winning/advantage，不把“僵持”当作实力等级。
- 权重：四种策略各有 weight 与 trial 计数；每次用上轮分数变化、比例、状态（及节奏）生成 reward 更新 weight，并用 UCB 探索。
- 权威：决策后设置 `commitUntil`，期间 `updateStrategies` 直接采用 GrandBrain 锁定策略；同时暴露 enemy intel 位置。
- `getGrandBrains()` 可审计。

## 3.3 ThinkTank（智囊/目标与僵局脑）

- 每方 `thinkTanks[f]`，每 120 tick 评估敌方 core/nest/结构候选；临时 `field-cover`/`field-barracks` 不进入战略候选。收到 horizon 的 `macro-deadlock` 时对上一目标所在 9×9 扇区加惩罚，并让第二弱点换到不同扇区。
- 候选价值 = 目标价值 - 局部防御 - 路径风险 - 距离 + 经济弱点的“脏目标”奖励 + `progress*8` 未完成进度奖励 + 附近战地汇报的 progress 奖励（每次最多 6 条） − 附近 stuck/suppressed 惩罚；路径风险沿己方首都到目标采样敌方压力；近期己方损失所在扇区的候选带 `eventRisk` 并受 -2.5 惩罚。
- `tt.focus` 记录当前目标的 `lastHp/lastProgressAt/progressWindowAt/damageAccum/stalledFor`；每 `BRAIN_DECISION_EPOCH=600` tick 结算一次，只有有效伤害达到 `max(0.75, maxHp×6%)` 才重置停滞时钟，sub-threshold chip 不重置，达到阈值才恢复。`plan.progressNeed/progressWindow` 与 `target-stuck`/`target-press` 消息使用“无有效进展”表述。`stuckTargets` 保存最近已知停滞目标（6 epoch 的软记忆）；候选在评分时带 `stuckPenalty`，所以“仍被选中 → press”、“被其他候选反超 → switch”是两条不同的诊断。
- 输出 `plan`、`candidates`、`ownExposure`、`cannonTarget`、`cannonPlan`；`plan` 增加 `recommendation(press/switch/retarget/hold/none)`、`targetStuck`、`stalledFor`、`stalledTarget`、`stuckTargets`、`alternative`、`fieldSupport`。改写 FrontBrain 三轴为弱点 + 第二弱点 + 敌核；己方暴露点进入防守炮位评分、所选弱点进入进攻炮目标。
- 协同消息：`target-stuck`/`target-press`/`target-switch`/`target-better` 发给 grand/tree/front/city；Grand 在 press 时 attack bias +0.08；City 对结构目标加 siege/bomber、对 core/nest 加 raider/bomber；Front 在防御允许时召回比例 +0.15；Tree 在非 alert 防御时 reserve−2。四个脑都写入 ack；Front/Tree/City 通过领域约束仍可拒绝极端动作。
- `getThinkTanks()` 返回 plan/focus/stalled/history；`getBrainMessages()` 可审计消息与 ack；`getCityBrains().audit.thinkTank` 提供本轮的推荐摘要。
## 4. CityBrain

每座主城/分工厂的 CityBrain 包含：

```text
city.context       policy/strategy/local/feedback 快照
city.plan          城市计划：核心、front/side 朝向
city.policy        当前 faction policy
city.advisor       七类顾问输出
city.council       本轮所有提案
city.decisions     被预算选中的提案
city.deferredDecisions
city.constructionQueue 跨轮 deferred 建设项（key/cost/priority/queuedAt/attempts）
city.budget / budgetLedger
city.planning       desired/actual/gap/focus，由 buildCityPlan 每 tick 计算
city.structureReport
city.cannonReport / cannonCandidates
city.garrison     当前驻军结构/步兵报告
city.lastBuild / lastReport / feedback
```

顾问：

- Defense：防守炮/弩塔；
- Assault：进攻炮，使用 FrontBrain/TreeBrain battle target；
- Growth：住房；
- Energy：能量站；
- Production：兵营/工坊；
- Logistics：储能池；
- Patrol：步兵巡逻行为 + 关键结构驻军分配。

CityCouncil 处理：

- 兵营目标 = max(2, 1+floor(targetAnimalCap/12))；兵营选址用前向军事带 `barracksBand=min(12, cityBuildRadius*0.5)`，但 `bestCitySite` 先过滤敌重炮硬危险半径（`citySiteCannonDanger.hard`，射程+3）内候选，存在安全候选时不选危险格；
- 危险区迁移：`relocateDangerStructures` 每 120 tick 最多迁一座危险区己方 house/energy/barracks/workshop；先建安全替代结构，成功后再拆旧；`city.dangerRelocations` / `city.audit.dangerRelocations` 保留历史；
- 先由 `buildCityPlan` 计算 energy/house/barracks/workshop 的 desired/actual/gap/focus；desired 来自 targetAnimalCap = round((baseAnimalCap + ambition(posture) + floor(pop/4)) * GROWTH_SCALE)，而非结构数量或新城数；plan 同时给出 defense.turrets/cannons/offenseCannons/activeStructural；
- Growth/Energy/Production 只有对应 gap>0 才提议建设，无地块时转为 upgrade；
- plan.focus 给 council 排序加有限权重；不再需要的 queued build/upgrade 不再复活；
- 无 site 时可 `findClearanceSite` 清退 house/workshop 生成 replace；
- 执行结果写入 `city.constructionFeedback`，失败 reason 细分；选址类失败 600 tick siteBlocks；提案按 purpose 归一并写入 `budgetRequest.byPurpose`、`plan.feedback.byPurpose`、`city.audit.buildFailureReasons` 与 TreeBrain feedback；

- footprint 冲突；
- 自由预算 / defenseEnergy；
- 结构提案排序；
- 记录 selected/deferred；
- deferred 建设项进入 `constructionQueue`，后续 council 继承 queuedAt/attempts，按 waiting age 加权重试；队列不预扣能量；
- Patrol advisor 还提出 garrison：步兵按 cannon>energy>barracks>workshop>house 驻防关键结构；兵营每 tier 2 个槽，其余结构 1 个；默认不进进攻 squad，受击时优先作为增援候选；普通 attack 按比例召回部分巡逻/非关键驻军，cannon/barracks 驻军保留；结构被毁会清除 duty；
- 不要求 TreeBrain 最终批准。

## 4.1 战术编制与驻军召回

- `roleQuota(f)` 是生产侧的新配额：guard/engineer/worker/carrier + raider/bomber/siege/spitter/heavy；输入为 strategy、敌方可打击结构/士兵数量、防御子脑 `coverage/corePressure/signals`、fieldVoice 的 accepted 角色提案和 ThinkTank 的 target-press。份额不是固定比例，而是按战略方向、敌情与防御压力归一化。`updateFrontProfiles(f)` 每 60 tick 汇总 81 个 9×9 扇区的 own/enemy 单位、结构、核心、攻击信号、field 状态并生成 threat/tempo 轴与 roleDemand；`roleQuota(f, sector)` 用该扇区的敌人结构/士兵与局部 threatBias；`chooseRole` 通过 `frontSectorForProduction(f)`（总缺口最大的扇区）调用；`updateFrontPools(f)` 另生成每扇区 target/assigned/roleDeficit、productionBudget（75% 阵营能量按 pressure 份额，最低 4）与 `commander` 元数据（含该扇区 TACTICAL ATTACK commandIds、defenseBudget/defenseWeight），新兵按目标角色缺口写入 `a.frontSector`，`battleAxisFor` 优先选目标在该扇区的 TACTICAL ATTACK；无匹配攻击命令时用该扇区局部命令目标。`ensureFrontCommands` 为最多 3 个活跃扇区建 STRATEGIC DEFEND root + TACTICAL DEFEND 子命令，`frontCommandFor` 供单位读取，安静后取消。quota 计数仍是每方总量；战斗生产已按 front 的 productionBudget 扣款并在耗尽后拒绝；建设预算仍未独立。
- `guardTarget(f)`：attack 系数 0.58、guerrilla 0.68、balanced 1、defend 1.28；防御子脑可以强制拉高（exposed/critical/core warning/signals high）。最低守卫 = 兵营驻军容量的一半 + 核心/重炮上限 + 2，保证 attack 不会清空关键岗位。`engineerTarget(f)`：attack/guerrilla 降低、defend 提高；维修积压（economy/defense repair backlog 或 repairPressure）会覆盖压低并增加目标。
- `chooseRole(f, nest)` 不再按固定最低编制或分支顺序返回；它按各 role 的 quota 缺口乘以局部权重（局部敌情、附近堡垒、损坏结构、计划需求、驻军/巡逻请求、维修压力）选择。局部权重只改变“先补哪一个缺口”，不取消 quota。
- 防御预算按战线：`dispatchAttackSignals` 先按 9×9 扇区的 `attackSignalFrontKey` 分组并把 `defenseGoal` 拆给各战线，再按 `attackSignalWeight`（核心/工厂/工事/士兵、HP 比例、累计伤害、攻击者数和 sourceIds、未满足缺口）拆到单信号；`b.defenseAllocation`、`s.frontKey/defenseWeight/frontBudget/defenseQuota` 可审计。仍是 FrontBrain 的统一派兵与总预算；frontPools 提供扇区 roster/commander 元数据、defenseBudget/defenseWeight 与 productionBudget，活跃 front 已有局部 DEFEND 命令根，但还不是每战线独立建设预算。
- 驻军休息点：守卫在 `garrisonDutyPoint(a)` 返回 null 时先分辨“已在岗位休息”还是“岗位结构死亡/失效”，只有后者才回退 `patrolNear(homeNest)`；此前所有 null 都回退 home，导致守卫在岗位/家两个 restSpot 之间反复切换形成开场抖动；
- 驻军召回：`updateFrontBrains` 对普通 attack 只从 patrolDuty + 非关键 garrison 中按 `guardDutyRecallFraction` 选一部分；`cannon`/`barracks` 驻军受保护；defense 的 exposed/core critical 直接返回 0，thin/warning/signals high 会降低比例。`a.frontRecall` 让这些步兵在移动侧改用 battleGoal；`patrolAdvisor` 和 garrison 分配会扣除/跳过 frontRecall 步兵，避免刚召回又被重新驻防。major/desperation 保留全部释放。
- 多源剩余生产：所有 quota 满足后，attack/balanced/guerrilla 的剩余兵尝试 raider，defend 尝试 guard；停战期剩余兵尝试 raider 并被 `spawnAnimal` 的停战规则拒绝，避免把所有剩余出生都变成 guard。

城市选址直接查询合法 footprint：

- 重炮：`heavyFootprintOk`；
- 其他结构：`cityStructureFootprintOk`；
- 不再有固定地块容量、目标批次、等级门槛；没有新城/outpost。

## 5. 结构与维修

结构种类：

```text
barracks 4×4 / energy 3×3 / house 2×2 / workshop 2×2
cannon 2×2 / turret 1×1 / storage 1×1 legacy / wall 1×1
```

状态：

- HP/maxHP、damaged、state；
- footprint、anchor、nestId；
- 能量容量/回复、士兵容量、步兵/工程兵加成；
- 重炮 purpose（defense/offense）。

维修：

- `ensureRepairJobs` 为受损 cell 和受损结构生成 job；
- 普通结构 crewMax=1；重炮 crewMax=4，按损伤/威胁选择 crewTarget=1/2/4；
- `claimRepairJob` 只允许最多 crewTarget 个工程兵共同 claim 同一重炮 job；
- `updateRepairBatches` 按 city/工程兵数选择 1/2/4 门 active batch，batch 外 cannon job 不接收新工程兵；
- 每个工程兵支付自身 repair energy，推进 HP；糖已删除；
- `upgradeCityStructure`：无合法新地块时 advisor 提 `upgrade`；结构 tier+1，费用 base×tier，容量/HP/回复按 tier 累加；
- `repairReports` 汇总给 TreeBrain。

## 6. 能量层级

详见 [ENERGY_HIERARCHY.md](ENERGY_HIERARCHY.md)。当前实现要点：

```text
global energy[f] → 核心回复（saving major 项目取 50%）→ upkeep → 本地/项目/预算
```

- GROWTH_SCALE=2；全局 initial 40，cap 200，+0.024 × cores/tick；
- 每城 local cap = 120 + 160×energy stations + 80×storage；
- 没有 transport；
- energy station 本地回复 0.02/tick；
- 项目存在时停止无条件填满本地，`fundEnergyProjects` 保存；free = energy - reserveEnergy - cannonReserve；
- 正在 saving 的 major-offensive 同时获得核心代谢新收入的 50% 作为专款；ledger 记为 regen 收入 + project 支出；
- `cityEnergyCapFor` 和城市储能数量按 tick 缓存，结构建/毁立即失效；
- 项目保存时基准 reserve 是项目下限；无项目时它不锁普通建设；
- 城市预算使用共享 treasury（非均分），按城市顺序消耗；
- `CityBudget.defenseEnergy` 是 next-round claim，不再从 free treasury 整额扣除；`factionDefenseNeedEnergy` 仍汇总城市需求；战斗单位的防御派兵已按 9×9 扇区战线拆分，但能源型 defense / cannon claim 仍按 faction 汇总，未按战线拆分；
- 任何未满足的 structural signal 仍给出 `ENERGY_CANNON=7` 的 defenseNeed 指标；实际防御数量由 plan.defense 的威胁覆盖目标限制，避免无限堆炮；
- TreeBrain 根据每城 `cityPlanning().defense.offenseCannons`、现有 offensive cannon 的缺口及当前 offer 建立 `cannonQueue`（没有 offer 不建单，城市/目标/cost=7），`cannonReserve` 由 major 阶段动态决定：无项目全队列，major active 保 1 门，major saving 进度 <70% 保 1 门、≥70% 释放；队列按 offer priority 排序；CityBudget 暴露 `cannonEnergy`，只给 offense cannon；队列是采购/保留队列，不是 CityBrain 建设权；实际新增 offense cannon 时按旧订单 r/c 匹配写入 `cannonQueueHistory`，summary 暴露 `completedTotal/lastCompleted`；
- animal signal 不增加防御设施预算；
- 常驻 `energyLedger[f]` 记录 regen/station/refund 收入与按 reason 分类的消耗；`recentIncome/recentSpent/recentNet` 按 0.98 衰减，`energyConstructionStress` 转为 0~0.5 普通建设折扣；不改变能量传输；

## 7. FrontBrain 与战斗

- `buildBattlePlan` 生成 target、三轴、squad 数量；
- 均衡：core + breach/gate 或 ThinkTank 弱点轴；
- 激进实验版进攻/游击：主攻薄弱目标 + 佯攻高防高价值 + 突袭低防经济/炮塔；佯攻/突袭带侧翼 via，目标评分按 `frontProfiles` 防守密度；激进计划按 `a.squad` 路由并忽略生产 `frontSector`，`issueCommand` 保留 `via`；激进计划 `AGGRESSIVE_PLAN_HOLD=180`，ThinkTank 不再覆盖 `battle.aggressive` 的三轴，`withFlankVia` 到 via 后锁定；健康单位不再每次受击就后退，`evadeStepFor` 只在 HP≤45% 时撤离，威胁包含敌炮/弩塔/远程单位并保持 40 tick；
- 实验版非智慧单位：`ROLE_BUG` 不在 `isCombatRole`/`chooseRole`/角色配额/攻击波内，`moveAnimal` 直接转 `moveBug`（不排队/不寻路，朝最近敌核/敌巢/结构/士兵直线移动，可穿枝叶）；`spawnBugPack` 每90 tick 每方2只、上限8，和平期也会在巢边刷新但不移动；冠军是攻坚兵 `champion` 特质，每方2名、900 tick 补员，+40 HP/+5 伤害/更大/金冠；普通兵初始4、出生阈值30、波上限10，没有普通兵硬上限（`animalCap` 仍为 Infinity）；
- 大进攻：core + core + core 集中；
- `dispatchAttackSignals` 给最近单位写 `defenseRequest`；信号到期或目标存亡生成 `lastDefenseReports`；
- SquadGroup v1 三班组 + 任务板；
- 前线临时设施由 FrontBrain 拥有：`field-cover`（半径 5、伤害×0.65；远程单位在同等距离优先选择无覆盖目标；远程命中后会压制目标，`suppressedUntil` 期间伤害 -1、掩体内持续时间 ×0.6；目标在掩体半径外且攻击线穿过目标阵营掩体时 `rangedLineBlocked` 标记遮挡，目标选择优先有效视线，遮挡射击只施加压制、不造成伤害）与 `field-barracks`（半径 5、+0.035 HP/tick；同时处于掩体覆盖内的单位治疗 ×1.45）。选址以实际班组质心为准，优先执行士兵 `field-voice` 设施请求；`fieldSiteFor` 同样优先选择敌重炮硬危险区外的 2×2 格。当前 cap-removal 实验取消每方数量与每次最多2个上限，只受 energy、2×2 合法空位、班组/voice 和生命周期约束；`lastFieldAttempt.maxCovers/maxBarracks` 记录为 Infinity。并记录 `voiceBuilds`、capacity/site 队列反馈。低血/受击士兵的 `evadeStepFor` 对己方掩体覆盖格加权，使掩体真正进入移动决策；
- 单位任务包括进攻/防守/维修/建造/施工/休息；
- 无任务单位在 restSpot 停滞，不会周期性重新选点；restSpot 用 `centerKey` 绑定所属工厂/岗位，岗位或归属变化后失效并重新选点；休息点选择避让其他士兵当前位置和已占用 restSpot，避免叠格抖动；
- 寻路缓存：`pathNextStep` 发现 pathKey 不匹配或当前位置不在缓存 path 上时丢弃旧路径并重新寻路；`path-stale` 覆盖，避免单位静默复用 stale route；
- 环境边界（领土、道路、结构、地面层）是硬规则。

## 8. 反馈回路

当前已有：

### 防御

```text
target hit → AttackSignal → dispatch → resolveAttackSignal
→ lastDefenseReports / city.defenseReports
→ TreeBrain defensePriority/reserve
```

### 进攻

```text
project saved → majorOffensive
→ target/loss/startHp recorded
→ resolveMajorOffensive
→ lastOffensiveResult
→ pickWarTarget penalizes failed target
```

### 建筑

```text
damaged structure → structureReport.damaged
→ repair job → repair → structureReport normal
```

### 炮

```text
assault/defense project → cannonReport (candidates/offers/selected/deferred)
→ TreeBrain cannonReports / cannonSummary
```

这些是 v1 回路，不是完整控制回路；TreeBrain 目前主要用它们调整目标、优先级和 reserve，还不能做完整的战略重新分配。

## 9. 当前边界

- 战略目标扩展到 core/nest/T_FORT，但 spores 仍不是直接目标；strategy 已有连续评分，但还没有完整战役计划/后勤约束；
- 双脑已有 peer audit / guidance / feedback 与 engineerTarget 响应；economy/defense/operations/horizon 四个领域子脑与定向消息总线仍是每方全局；每扇区 `frontProfiles` 已进入 roleQuota，`frontPools` 提供第一版扇区征兵分配、productionBudget 战斗生产预算与 commander 元数据（含 defenseBudget/defenseWeight），活跃 front 有局部 DEFEND 命令根，但仍没有每战线独立子脑/独立建设预算；命令树已有父子层级，且攻击计划通过 STRATEGIC ATTACK root + TACTICAL ATTACK 子命令驱动 squad axes；核心紧急时通过 STRATEGIC DEFEND root + TACTICAL RETREAT 驱动撤退；班组过半 HP<45% 时通过 STRATEGIC REGROUP + TACTICAL REGROUP 驱动重组；horizon 的 1800 tick/9×9 扇区阈值仍为手工校准；
- 战地汇报已覆盖 unit/squad/structure，并进入 FrontBrain / CityBrain / TreeBrain / GrandBrain 摘要；task-stuck 会触发 FrontBrain 清路径重试，班组级 suppressed/progress-good/task-stuck 计数经 operations 子脑进入 GrandBrain 节奏轴并间接影响策略；fieldBoard 本身仍无逐条接受-拒绝回执，long-idle 仍主要是摘要信号；角色/设施行动由独立 fieldVoice 通道承载，带有 heard/accepted/rejected/built 与 build-queued/build-pending；
- ThinkTank 已具备目标停滞记忆、press/switch/retarget 建议与四脑协同，但停滞阈值、附近战地汇报权重、备选分差和 6 epoch 的软记忆仍为手工启发式；目标选择仍是每 120 tick 的静态候选快照，不模拟未来兵力消耗；
- 掩体已实现低血撤离偏好、班组质心选址、设施提案、掩体感知的远程目标选择和掩体-兵营治疗协同；当前实验取消数量/每次建造上限，因此高能量时会出现大量活跃掩体（6000 tick 审计双方合计 33 个临时设施），仍需决定是否加 soft budget；掩体遮挡射击与压制射击已实现；仍没有定向射击/持久压制状态机；
- cap-removal 实验同时取消 `ENERGY_STORE_MAX` 与 `FORT_MAX` 的每方固定数量限制（设为 Infinity）；这改变的是数量门槛，不改变 energy/空位/footprint 合法性和成本，仍需要后续平衡实验；
- 孢子落点已有 TreeBrain 打分和非法地格过滤，但落点只看落点附近支援/敌压近似，normal 萌发搜索半径仍是 1；更远的 global nursery 规划、长期目标距离和跨回合孢子记忆仍未实现；`sporeSpot` 的策略评分仍是本地启发式而非完整路线推演；
- 手动门：`manual-door` 把己方普通 T_FORT 墙设为 `doorFlag`；`pathCellPassable` 允许己方地面单位通过/停留，敌方仍视为阻挡；门花 1 energy；`setCell`/重置会清 doorFlag；当前没有自动门规划或敌军破门；
- 命令树已有父子层级、rootId/children 和终态汇总，城市持有 STRATEGIC BUILD root；实际 BUILD/REPAIR 运营命令挂在 root 下；战斗计划有 STRATEGIC ATTACK root + 每轴 TACTICAL ATTACK 子命令并由 squad axes 读取；核心紧急时建 STRATEGIC DEFEND root + TACTICAL RETREAT 并由 battleGoalFor 读取；班组过半低血时建 STRATEGIC REGROUP + TACTICAL REGROUP；手动门已实现（己方普通墙转门，己方地面单位可通行、敌方阻挡）；手动拆除/复建已实现（`manual-demolish` / `manual-rebuild`，先拆己方结构，再在旧位重建 house/energy/barracks/workshop）；施工队列跨轮保留 deferred 提案但还不预扣资源；结构升级与自动清障 replace 已实现；
- 同一门重炮有 1/2/4 人 crew target；多门炮按可用工程兵组成 1/2/4 门 active batch，batch 外的炮 job 不接收新工程兵；
- 项目/防御/战略炮队列之间已有按 major 进度释放队列保留下来的动态交替和 offer priority 排序；已完成订单回执；仍没有跨城加权或按目标收益切换（每方当前单城）；常驻账本已通过 recent net → constructionStress 反向降低普通建设额度；
- 炮位提案会持续生成；战略炮队列已让多个进攻炮槽位有保留款，但 defense cannon 仍依赖 active structural signals 对应的 defenseEnergy；
- 防御预算不是严格按城市/战线分配。

修改架构相关代码时，必须同时更新本文件、[CODE_MAP.md](CODE_MAP.md) 和 [AGENTS.md](AGENTS.md)。


























































## 视觉与渲染

- 主题：低饱和暮色林地；页面使用暖灰/深苔绿，面板/按钮/输入框统一到灰绿、青灰和陶土；减少荧光和发光。
- 地形：24 阶低饱和苔地调色板；静态地表点缀草、花、卵石、三叶草、蕨；这些只是绘制层，不参与碰撞/资源。
- 树：枝叶使用带连接的短枝节点和叶形叶片（叶脉、阴影、高光）；叶片无旋转、无朝向，为圆润叶形；配色为灰绿（青栎）对陶土（赤枫）；每个阵营 5 个编辑色族；树级色相 + 平滑场 + 轻微抖动混合，少量叶片使用镶边副叶组合。
- 建筑：兵营/住房/工坊/能量站/工厂/墙/弩塔/重炮分别绘制；临时掩体和兵营保留野战样式。
- 渲染节流自适应 16/24/32ms；战斗逻辑仍固定在 30 tick/s。
- 开局停战：PEACE_TICKS=3000。








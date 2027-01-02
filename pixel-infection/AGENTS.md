# V3 Agent Notes

本项目是单文件 Canvas/JS 模拟，主文件 `index.html`。

## 每次改代码前

1. 先读 [ARCHITECTURE.md](ARCHITECTURE.md)、[CODE_MAP.md](CODE_MAP.md)、[MILITARY_INFRASTRUCTURE.md](MILITARY_INFRASTRUCTURE.md)、[ENERGY_HIERARCHY.md](ENERGY_HIERARCHY.md) 和 README；
2. 以当前代码和 `runRoleExperiments()` 结果为准，不依赖旧记忆；
3. 不修改 V1/V2 目录，保留独立分支；
4. 页面外内容（HUD、面板、规则、文档）与实际实现同步，不写“设计提案”冒充实现。

## 固定不变量

- 固定 tick；渲染插值不影响碰撞/命中。
- 士兵只有地面/空中层，结构阻挡地面士兵。
- 孢子是唯一繁殖；士兵由工厂生产，不自行繁殖；死组织不复活；胜利看全部活体灭绝；工厂是永久建筑，不参与灭绝判定。
- 核永久固定，没有移动核、P 核。
- 开局 3000 tick 停战；实验场/全工种战斗豁免。
- 实验版：起点列左右镜像，双方 Y 可不同；手动双方 Y 可编辑。原版保持同 y、赤枫 Y 只读。
- 没有侦察兵、空壳；冠军是攻坚兵上的强个体特质，不是新兵种；蠢虫是非智慧生物。
- 建筑不能建在道路格；墙/建筑受 footprint/领土/空位约束。
- 士兵不能站在地面上任何结构上；唯一例外是己方门（door）允许己方地面单位通过/停留，敌方仍阻挡；自动层不能在有士兵的格子建墙；工程兵自建脚下墙要退到相邻空格。
- 结构可升级；CityBrain 可自动拆除低价值 house/workshop 做清障 replace；手动拆除已实现（地图悬停后“拆”按钮 / `manual-demolish` action，只允许己方结构）；手动重建已实现（`manual-rebuild` / “复建”按钮，在旧位置重建最近手动拆除的 house/energy/barracks/workshop）；手动门已实现（`manual-door` / “门”按钮，己方普通墙转门，己方地面单位可通行、敌方仍阻挡，1 energy）；炮位是可选，不是强制每局出现。
- 没有新城/outpost 概念：每个 faction 只有既有城市；增长只表现为新建/升级结构，不创建新城市或新 CityBrain；同一城市内允许多个 2×2 工厂。
- 胜利解禁：胜者产生后不再播放炮火庆祝；胜者城市解除能源/领土/道路/建设半径限制，继续疯狂扩张；失败方冻结且 CityBrain 清空；手动增援与工事被拒绝。

## 当前结构

- `brains[f]` = TreeBrain；
- `cityBrains[f]` = CityBrain；
- `treePolicies[f]` = 当前自动政策；
- 命令树：`issueCommand` 支持 STRATEGIC/OPERATIONAL/TACTICAL 层级与 parentId/rootId/children；子命令终态向父级/root 汇总；每城有 STRATEGIC BUILD root，BUILD/REPAIR 运营命令挂在 root 下；城市 BUILD root 下挂 BUILD/REPAIR；战斗计划建 STRATEGIC ATTACK root 与每轴 TACTICAL ATTACK 子命令，`battleAxisFor` 读取命令目标；核心紧急时建 STRATEGIC DEFEND root + 每班组 TACTICAL RETREAT，`battleGoalFor` 读取撤退目标；班组过半 HP<45% 时建 STRATEGIC REGROUP root + TACTICAL REGROUP；活跃 front 另建局部 STRATEGIC DEFEND root + TACTICAL DEFEND 子命令，`frontCommandFor` 供无匹配攻击命令的单位读取，安静后取消；`getCommandTree()` 可审计；
- 地面 A* 寻路；FrontBrain/SquadGroup 是轻量 v1（3 班组 + 任务板）；命令树已有层级，但 FrontBrain 的战术命令执行仍是轻量 v1；
- 城市脑七类顾问：Defense / Assault / Growth / Energy / Production / Logistics / Patrol；
- 实体状态：士兵稳定 id + entityState/stateChangedAt/everPatrol/deadAt；`buildWorldState` 记录 animals/cores/nests/spores/structures/cities/projects/signals/field/fieldVoices/subBrains/brainMessages；每 40 tick refreshWorldState(true)，完整快照最新一份 + 24 个压缩摘要；`refreshWorldState(true)` 还会对比前后快照产生有界 `worldEvents`（structure/core built/lost、structure-damaged、animal-born/died/role、task-changed、project-started/status、energy-spent，最多 1024 条），命令/信号层另写 command-issued/ended、signal-created/resolved；`getWorldEvents()` 可审计；`patrolAudit` 记录 patrolDuty/patrolTasks/everPatrolled；
- 战地汇报（自下而上）：`brains[f].fieldBoard` 保存 active/history/summary；作者为 unit/squad/structure，每作者同时只保留一条最紧急提案；每 40 tick `updateFieldBoards()` 计算任务卡住(200 tick 无进展)/长时间无事(600 tick 无驻军巡逻且无移动)/被压制/进展顺利；班组按 35%/过半/全员共识升级；FrontBrain `field-triage` 对 task-stuck 清路径重试最多 3 次并写 actionEvents；`city.audit.field`、`brain.supervision.field`、`grand.field`、`front.field` 接收摘要；`getFieldProposals()` 可审计；
- 士兵提案（fieldVoice）：`brains[f].fieldVoice` 是独立于 fieldBoard 的行动提案通道；班组提 role-change（siege/spitter/heavy/guard + reduce=raider），受损/受攻结构也可提 engineer/guard（每方最多 2 条），低血/受击士兵提 front-build（field-cover/field-barracks），附近有受伤守军的受损结构同样可提 field-barracks/field-cover（每方最多 2 条结构设施）；每 40 tick 刷新，每方最多 3 条班组角色+2 条结构角色+4 条士兵设施+2 条结构设施，状态 heard/accepted/rejected/built，history 32，rejected 在 TTL 后可重提。`resolveFieldRoleVoices` 由 City 按 quota 缺口/姿态/防御接受或拒绝，accepted 给 `roleQuota` focus+1/reduce−1（每角色 ±3）；Front 直接建设施或写 build-queued/build-pending；`getFieldVoices()` 可审计；
- 领域子脑与消息总线：`subBrains[f]` = economy/defense/operations/horizon；前三个每 60 tick，horizon 每 300 tick 抽样最多 10 份、基础回看 1800 tick、9×9 扇区；上一相位为 deadlock 且样本跨度足够时把确认窗口扩到 2400 tick，并按窗口比例放大 busy 阈值，`sub.adaptive` / `evidence.adaptiveWindow` 可审计；不新增 action owner。`brainMessages[f]` active + `brainMessageHistory[f]` resolved，按 `(from,to,topic)` 去重，带 level/summary/evidence/confidence/urgency/ack；条件消失 resolved。GrandBrain 只组装子脑轴（tempo=operations、threat=defense、horizon deadlock 惩罚当前偏置并提高探索）；CityCouncil 用 economy/defense/operations 消息改 advisor 优先级；TreeBrain 用消息改 reserveEnergy/defensePriority；FrontBrain 用 defense/operations 消息改防御/攻击预备队；ThinkTank 收到 horizon 的 macro-deadlock 后惩罚上一 9×9 扇区并把第二弱点换扇区；ThinkTank 的 target-stuck/target-press/target-switch/target-better 发给 grand/tree/front/city，四脑均 ack；`getSubBrains()`、`getBrainMessages()`、`getSubBrainCapabilities()` 可审计；`getCityBrains().audit` 含 subBrains/subBrainMessages/fieldVoice/thinkTank；
- 双脑监督：CityBrain 写 `city.audit`；TreeBrain 聚合 `brain.supervision` 并生成 `guidance`；CityCouncil 用 policy.guidance 调权但不经 TreeBrain 审批；维修压力可提高 `engineerTarget`；
- 子脑提案所有权：`ADVISOR_CAPABILITIES` 明确 defense=cannon/turret、assault=offense cannon、growth=house、energy=energy、production=barracks/workshop、logistics=storage、patrol=patrol/garrison；`advisorCanPropose` 过滤越权提案到 `city.invalidProposals`；
- advisor feedback：`city.advisorFeedback` 按 advisor 聚合 constructionFeedback 的 attempts/built/failed/confidence/bias/lastReason；bias=(confidence-0.5)×6 限制 [-3,3]，进入下一轮 weightedPriority；`city.proposalFeedback` 按 advisor:type:kind:purpose 进一步区分 exact action；attempts 加成上限 2，不再让旧失败提案无限涨权；TreeBrain 独占 strategy/reserve/major/corePlacement；CityBrain 独占 plan/council/queue；
- action selection：`conveneCityCouncil` 每轮建立 `city.activeSiteClaims`，`bestCitySiteForProposal` 与 `cannonSiteOptions(..., claims)` 顺序 claim footprint，防止不同顾问选同一格；`cityConstructionKey` 对 replace 只按 kind/r/c，忽略 clearIds 变体；council 末尾按 key 去重；`cityBuildRadius=max(16,ceil(sqrt(targetAnimalCap)*4))` 不再固定 16；
- 战术编制：`roleQuota(f)` 按 strategy、敌方可打击结构/士兵数量、防御子脑 coverage/corePressure/signals 给出 guard/engineer/worker/carrier/raider/bomber/siege/spitter/heavy 目标数；`updateFrontProfiles(f)` 每 60 tick 生成 81 个 9×9 扇区的 own/enemy 单位/结构/核心/信号/pressure/axes/roleDemand，`roleQuota(f, sector)` 消费对应扇区，`chooseRole` 用 `frontSectorForProduction`（总缺口最大的扇区）；`updateFrontPools(f)` 为每扇区生成 target/assigned/roleDeficit、productionBudget（按 75% 阵营能量和 pressure 份额，最低 4）与 commander 元数据（`front:<sector>`，含目标在该扇区的 TACTICAL ATTACK commandIds 与来自 defenseAllocation 的 defenseBudget/defenseWeight），战斗兵出生扣该扇区 productionBudget，全部耗尽后拒绝继续生产战斗兵；新兵按角色缺口分配到 `a.frontSector`，`battleAxisFor` 优先选目标在该扇区的 TACTICAL ATTACK；无匹配攻击命令时用该扇区 `frontCommandRoots` 的局部命令目标；`updateFrontPools` 调 `ensureFrontCommands`，为最多 3 个活跃扇区建 STRATEGIC DEFEND root + TACTICAL DEFEND 子命令；quota 计数仍为每方总量；`getFrontProfiles()`、`getFrontPools()`、`getFrontCommands()` 可审计；`front-role-quota`、`front-pool`、`front-command`、`front-budget` 覆盖；`chooseRole` 按缺口×局部权重选择；`guardTarget` attack 低/defend 高并由兵营驻军容量、核心、重炮保底；`engineerTarget` 按 posture 与 repair backlog 调整；`frontRecall` 标记普通 attack 部分召回；`getRoleQuotas()`、`getGuardRecall()` 可审计；
- 顶层能力表：`BRAIN_CAPABILITIES` = tree(strategy/reserve/major-offensive/core-placement/core-package/field-supervision)、grand(global-state/weight-learning/strategy-override/enemy-intel/field-morale)、thinktank(attack-path/weak-point/own-position/cannon-placement/route-risk)、city(city-plan/council/construction-queue/support-packages/structure-report/field-audit)、front(battle-plan/squad-dispatch/defense-dispatch/attack-signal/field-inbox/field-triage)、advisor(ADVISOR_CAPABILITIES)；`getBrainCapabilities()` 可审计；`SUB_BRAIN_CAPABILITIES` 另列领域子脑的分析能力，`getSubBrainCapabilities()` 读取；
- 战斗命令：`buildBattlePlan` 经 `ensureBattleCommands` 建 STRATEGIC ATTACK root + 每轴 TACTICAL ATTACK 子命令；`battleAxisFor` 优先从 `battleCommands` 读取目标，命令变化时取消旧战役/战术命令；`attack-command` 覆盖；`ensureRetreatCommands` 在核心 urgent/critical 且非 major 时建 STRATEGIC DEFEND + TACTICAL RETREAT，`battleGoalFor` 消费 RETREAT 目标；`ensureRegroupCommands` 对过半低血班组建 STRATEGIC REGROUP + TACTICAL REGROUP，`battleGoalFor` 优先读取；`retreat-command`、`regroup-command` 覆盖；
- 高级脑：`grandBrains[f]` 每 600 tick 观察全局位置/战力，输出多轴状态：`state/axes.power` = winning/advantage/even/behind/losing（战力比），`tempo` = advancing/stalemate/mixed/retreating/steady/quiet（取 operations 子脑），`threat` = calm/warning/critical（取 defense 子脑），`momentum` = up/flat/down（180 tick 更新之间的双方战力比变化，±0.02），`macroPhase` = horizon 的 phase；各轴独立，优势与僵持、推进与核心危急可同时存在。`state` 是 power 轴旧别名，`getGrandBrains()` 返回 axes/tempo/threat/momentum/macroPhase/tempoScores/axisEvidence；tempo/economy/horizon 参与策略偏置与奖励（horizon deadlock 惩罚当前模式偏置并提高 UCB 探索），power 仍决定 major/精英/预备队等硬门槛；`thinkTanks[f]` 每 120 tick 评估敌方目标/路径风险/经济弱点/进度/附近战地汇报，临时野战结构不作为战略候选；focus 每 600 tick 按有效伤害是否达到 `max(0.75, maxHp×6%)` 判定进度，sub-threshold chip 不重置 stalled；计划含 recommendation(press/switch/retarget/hold)、targetStuck、stalledTarget、stuckTargets、alternative、progressNeed/progressWindow；消息广播给四脑并 acks；Grand 在 press 时 attack bias +0.08，City 在 press 对结构目标增 siege+2/bomber+1、对 core/nest 增 raider+2/bomber+1，Front 在防御约束允许时召回比例 +0.15，Tree 在非 alert 防御时 reserve−2；计划持久化在 `brain.thinkTankPlan`，均势计划复用它，攻击/游击由激进主攻/佯攻/突袭三轴覆盖，`battleGoalFor` 对 core/nest/结构轴都寻路，major 才强制三轴同核；GrandBrain 有 comparison、weights/trials/history、advisorWeights；
- leader action feedback：TreeBrain major-offensive 的 saving/target-replaced/cancelled/success/no-damage 写入 `brains[f].actionFeedback`，取消/失败后 `majorCooldownUntil=t+1200`；每次 major 结束另给 3600 tick 恢复期；自动创建要求 strategy=attack、GrandBrain 实力轴 winning/advantage、至少 12 名战斗兵；
- action interface：`ACTION_INTERFACE` 为每个动作定义 label/owner/basis/feedback/effect；player=reinforce/manual-fortify/manual-turret/manual-cannon/manual-demolish/manual-rebuild/manual-door；advisor=build/upgrade/replace/clear-structure/patrol/garrison；city=spawn-brood/repair；tree=core-placement/major-offensive/retarget-project/strategy/reserve；front=dispatch-defense/attack-signal/attack-wave/field-triage；`performPlayerAction` 当前执行 player 动作并写 `playerActionFeedback`；
- action event ledger：`actionEvents` 统一记录跨 owner 的 owner/action/faction/cityId/ok/reason/basis/detail；`recordBrainAction`/`recordCityAction`/`recordPlayerAction` 和 advisor outcome 都写入；`basis` 从 `ACTION_INTERFACE` 自动补全；`getActionEvents()` 可审计；
- 施工队列：CityCouncil deferred 建设项进入 `city.constructionQueue`；跨轮保留 queuedAt/attempts，按等待加成重试，不预扣能量；
- 全局规模：`GROWTH_SCALE=2` 同时作用于 energy 容量/回复、目标容量、防御目标与搜索半径；不是单独调某个兵种；
- 资源/旧限制：糖、粮仓、饥饿已删除，不参与任何成本/出生/兵种门槛；`factionSap` 恒为 Infinity，`spendLocal` 兼容 no-op；物质总量与有限土壤门槛删除（`takeSoil` no-op）；能量是唯一经济资源；停战期不生产进攻兵种（isOffensiveRole 会被 spawnAnimal 拒绝），且 raider/bomber 等进攻兵在停战期不会前往敌方 battle axis，而是在己方核心/工厂附近待命；避免未开战先堆满军队、把能量吃空或与敌人碰面后站着；建设保留（缺口×0.5，最多20）在胜势/优势全量、均势半量、败势/不利清零；不再有 animalCap 硬兵力上限；animalCap 返回 Infinity；cityLevel 恒为 0，城市等级 UI 已移除；targetAnimalCap 只作软规划目标，不限制出生；根系/枝叶/孢子繁殖用 `spendPlantEnergy` 按旧糖成本 ×1.0 扣能量，零能量会阻止新增组织；
- 工程兵任务：`claimBuildJob`/`claimRepairJob` 跳过目标格被其他单位占用、墙/炮位不可建、或当前能量/土壤不足的任务；目标被占或任务失败而释放后设置 `jobCooldownUntil=t+90`；避免每 tick release/reclaim 让工程兵在两个格之间来回抖动。
- 士兵/炮：`pathNextStep` 对 pathKey 不匹配或当前位置不在缓存 path 上的情况丢弃旧 path 并重新寻路（`path-stale` 覆盖）；士兵不再自伤、离境扣血或 1000 tick 寿终；重炮可攻击敌方重炮/核心/工厂/结构；攻坚兵在停战外若近身遇到敌方士兵，会用 animalAttack 自卫，不再只盯着工事；受击/低血且命中源仍在 8 格内时用 evadeStepFor 撤离；低血但命中源已远去时不再逃，避免士兵带着旧 lastHitFrom 走到地图边缘后堆积。重炮在射程内优先攻击敌方重炮（`nearestEnemyCannonFor`/`counter-battery`），其次普通结构；
- 快照事件消费：Defense 子脑读取 600 tick 内己方 `structure-lost/core-lost`，在攻击信号过期后提高 signals/corePressure，并写入 `evidence.recentWorldLosses`；Patrol 在近期己方损失时提高 `patrolFieldRatio`；ThinkTank 对近期己方损失所在 9×9 扇区加 `eventRisk` 惩罚（-2.5）；事件差分还覆盖 structure-damaged、animal-born/died/role、task-changed、project-started/status、energy-spent，命令/信号层写 command-issued/ended、signal-created/resolved；仍不是逐内部计算的完整 event sourcing；`world-event-trace`、`world-event-animals`、`world-event-richer` 覆盖；
- 防御预算分配：`dispatchAttackSignals` 先按 9×9 扇区战线（`attackSignalFrontKey`）权重拆分 `defenseGoal`，再按 `attackSignalWeight`（目标类型/HP/伤害/攻击者/缺口）拆分到信号；`b.defenseAllocation`、`s.frontKey/defenseWeight/frontBudget/defenseQuota` 可审计；已有每扇区 frontProfiles、front-aware roleQuota、第一版 frontPools（扇区 target/assigned/roleDeficit + commander 元数据，新兵按缺口分 front）和活跃 front 的局部 DEFEND 命令根、defenseBudget/defenseWeight 和 productionBudget（战斗生产能量，耗尽后拒绝战斗生产）；仍没有每战线独立建设预算；
- 防御响应：结构/核心攻击信号追踪 `sourceIds`，7 格外的重炮/爆破射手也能计入 attackers；`dispatchAttackSignals` 不再只补 `need`，普通信号保留 45% 战斗单位、核心/工厂或 HP≤40% 的结构保留 70% 作为 defense reserve；多信号合计受 defenseGoal 总预算限制。major 或实力轴 losing 的 desperate 会释放全部 patrolDuty/garrisonDuty 进入进攻 squad；普通 attack 按 `guardDutyRecallFraction` 召回部分巡逻/非关键驻军，cannon/barracks 驻军保留，防御子脑 coverage/corePressure/signals 可缩小或否决召回；
- 选址安全：`enemyCannonsFor(f)` 缓存敌重炮结构；`citySiteCannonDanger` 给出 `hard`（敌炮射程 +3 内）和 `soft`（+8 内）风险；`bestCitySite` 有两层选择：有硬安全候选时优先安全候选，否则才用带风险扣分的回退；`fieldSiteFor` 同样优先远离敌炮硬危险区的 2×2 格；`site-cannon-safety` 覆盖；这是对“兵营被建在敌炮旁边”的根因修复；`relocateDangerStructures` 每 120 tick 最多重定位一座危险区己方 house/energy/barracks/workshop，先建安全替代再拆旧，`danger-relocation` 覆盖；
- 兵营规划：`desired.barracks=max(2,1+floor(targetAnimalCap/12))`；`barracksBand=min(12,cityBuildRadius*0.5)`，`bestCitySite` 将兵营放到前向军事带而不是前向边缘最远点；
- CityBrain 中央规划：`buildCityPlan` 计算 energy/house/barracks/workshop 的 desired/actual/gap/focus；targetAnimalCap = round((baseAnimalCap + ambition(posture) + floor(pop/4)) * GROWTH_SCALE)，house/energy/barracks/workshop 按 target 容量推导；plan 还记录 defense={turrets,cannons,offenseCannons,activeStructural}；Growth/Energy/Production 只有 gap>0 才提议；focus 加有限排序权重；旧 queued build/upgrade 若 plan 不需则不再复活；无 site 时 `findClearanceSite`/`clearanceProposalFor` 可清退 house/workshop 生成 `replace`；build/upgrade/replace 结果写入 `city.constructionFeedback`，失败 reason 区分 no-site/preferred-blocked/no-energy/no-soil/no-nest/no-eligible-city/missing-structure/clear-failed/placement-failed；所有 council 提案补 `purpose`，`budgetRequest.byPurpose`、`plan.feedback.byPurpose`、`city.audit.buildFailureReasons` 与 TreeBrain feedback 聚合；只有选址类失败写 `siteBlocks`（600 tick）；
- 驻军：guard 可持 `garrisonDuty` 驻守关键结构（cannon/energy/barracks/workshop/house）；兵营每 tier 提供 2 个驻军槽，其余结构 1 个；默认不进入进攻 squad，受击时优先作为增援候选；major/desperation 全部释放，普通 attack 按 `guardDutyRecallFraction` 只召回一部分巡逻/非关键驻军（cannon/barracks 驻军保留，coverage exposed/core critical 时不召回）；使用 field reserve，结构死亡清除；不是新兵种；到达岗位休息点后 `garrisonDutyPoint` 返回 null 不代表结构消失，只有 `structureId` 对应结构死亡/失效才回退 `patrolNear(homeNest)`，否则守卫会在岗位/家两个休息点之间每几 tick 来回换位；
- 结构升级：footprint 结构有 tier，初始1；无合法新地块时 Growth/Energy/Production 会提 upgrade；费用 base×tier，容量/HP/回复按 tier 累加；
- 核心选址：`coreSupportScore` 评估周边能量站/住房/兵营/工坊/重炮/弩塔空间、现有设施、邻近工厂、压力；新孢子选择短距最高 support 候选，起始镜像点按 support 评分，所有核心统一经 `buildCorePackage` 生成：核心 + 上/下/左/右四座 1×1 小炮，四格必须空/陆地/无路/无士兵/非敌领土；四炮是核心组成部分，不额外收费；初始核先装炮包，开局枝避开炮位；额外核选点要求四个正交格可放；
- TreeBrain core placement：`corePlacementPlan(f)` 的 desired=max(6,nests+cities+3) 为软目标，range 随 posture（defend12/balanced18/guerrilla20/attack24）；behind/losing 且 own cores < enemy+2 时进入 emergency：desired 提高到 max(10,nests+cities+5)，support 门槛降到0/1、允许更暴露、孢子搜索半径8并加速萌发；`corePlacementDecision` 不再因 core-budget 硬拒绝，overTarget 仅进入审计；仍拒绝 low-support/clustered/exposed；不再使用 no-nest-spot、redundant-near-nest、isolated-from-nests 这些旧工厂/前哨门槛；`brains[f].corePlan` 与 `lastCoreDecision` 可审计；
- 城市结构：4×4 兵营、3×3 能量站、2×2 住房、2×2 工坊、2×2 重炮、1×1 弩塔；墙/储能仍是 T_FORT 兼容；
- 设施配套包：加成而非硬前置，半径 20 格内支持结构生效；能量站+储能池 cap +25%，兵营+住房 guard +1，工坊+能量站 engineer +1，重炮+工坊 damage +1；`bestSupportPartnerSite` 会为缺少配套的基地结构找最近合法 partner 并交给对应 advisor 形成正常提案（Growth→house、Energy→energy、Production→workshop、Logistics 电池满时 storage+near）；仍过 CityCouncil/预算；`support-auto` 覆盖；`bestCitySite` 加 support 权重；structureReport/world structures 带 support；core 仍是生成时强制四炮包；
- 重炮当前 cost 7 energy + 4 soil；crewMax=4，按损伤/威胁选择 crewTarget=1/2/4；多门炮按工程兵数组成 1/2/4 门 active batch；
- 结构状态：CityBrain `structureReport`、TreeBrain `structureReports`、`repairReports`；
- 炮信息：`cannonSiteOptions`、`cannonReport`、`cannonReports`、`cannonSummary`；
- energy：GROWTH_SCALE=2；全局 cap 200、初始 40、本地 cap 120+160×能量站×配套倍率+80×储能池、无运输；reserve 是防御/项目目标；CityBudget 不再用全体 defenseNeed 或 deferred cannon 整额锁死 free treasury，defense/cannon 是 next-round claim，成长资金保持可用；项目保存时基准 reserve 作为项目下限；TreeBrain 的 `cannonReserve` 来自 `cannonQueue`（每单7 energy；all→full，major active→1，saving <70%→1，≥70%→0）；任何未满足的结构攻击信号仍给出 ENERGY_CANNON=7 的 defenseNeed 指标；saving major 另获核心代谢新收入的 50% 专款；
- 能量账本：`energyLedger` 记录 income（regen/station/refund）与按 reason 分类的 spent；`recentIncome/recentSpent/recentNet` 每 tick ×0.98，`energyConstructionStress` 将近期赤字转为 0~0.5 普通建设折扣并降低 `cityBudget.share`；防御/cannon/project 不挤占；`city.audit.constructionStress` 可审计；
- 精锐：同一 9 工种上的高能量特质，不是新兵种；额外 0.6 energy，+4 HP/+2 伤害，金环，实验版出现率20%；只在 major 或实力轴 winning/advantage + attack 时训练；劣势方不买精锐。冠军是攻坚兵上的强个体特质（+40 HP/+5 伤害/更大/金冠），每方2名，900 tick 补员。
- 紧急新核心/兵力：behind/losing 且核心少于敌方+2 时，corePlacementPlan.desired 提高、support/暴露门槛放宽、孢子搜索半径扩大、孢子萌发加速；城市普通建设预算降到15%，chooseRole 优先警卫/射/突/爆并压低工程兵计划生产；核心/兵力优先于城市扩张。
- 孢子落点大脑：`sporeSpot` 读取 TreeBrain `corePlacementPlan` 的 mode/emergency/target，对候选按己方领土、核心密度、支援设施、敌压、目标方向和 immediate core/turret 可行性打分；敌方领土、道路、动物占位、既有孢子/占用格拒绝；`brains[f].lastSporePick` 记录 mode/far/origin/chosen/candidates/score/target，`getSporePlacement()` 可审计；`sporeCells` 是 spores 的归属格 Set，随 add/remove/reset 维护，避免每候选扫描全部孢子。
- 种子质量：`plantQualityPick` 丢弃开放度最低候选后在优质候选中加权随机；`qualityRolePick` 只从仍有编制缺口的兵种中抽取；新增 `seed-quality`。
- 视觉主题：低饱和暮色林地（深色、低饱和，暖灰 + 苔绿 + 陶土）；地表 24 阶苔地调色板 + 草/花/石/蕨；树为带连接细枝和圆润叶形叶片（无旋转/朝向）；双方配色为“灰绿 × 陶土”（青栎：灰绿/青灰/橄榄/苔绿/枯草；赤枫：陶土/赭石/铜/灰褐/枯金）；减少荧光和发光；叶色按树级色相、平滑场与轻微抖动混合，少量镶边副叶是新增组合；建筑、工厂、墙/炮、HUD/小地图/面板同步换色；棋盘格状 turf 纹理改为平滑苔色变化；渲染自适应 16/24/32ms。
- 旧代码清理：已移除供应基因维度、Worker/Carrier 旧采集运料分支、`larder`/`hunger`/`carrying` 与旧配置、未调用的 `updateSap`/`nearestDonorNest`/`larderCapFor`/`COMMAND_TYPE.SUPPLY`；`buildTurrets` 不再用旧 `coreSugar` 卡手动弩塔；Carrier 不再要求旧粮仓 donor；植物扩张不再读取旧核心糖概率因子。新增测试 `turret-no-sugar`、`carrier-no-donor`。
- 战略炮采购队列：`brains[f].cannonQueue` 只在当前有 offense offer 时，按每城 `cityPlanning().defense.offenseCannons` 的未满槽位建单（city/target/cost=7/priority/status offer-ready|planning），按 offer priority 降序排序；`cannonReserve` 按 major 阶段动态保留（full→全部，major active→1，saving progress<70%→1，≥70%→0），`fundingMode/reserveCount/majorProgress` 可审计；`cannonQueueSummary`、`getTreePolicies().cannonQueue`、`getBrains().cannonQueue` 可审计；实际新增 offense cannon 时按旧订单 r/c 匹配，写入有界 `cannonQueueHistory`，summary 暴露 `completedTotal/lastCompleted`；`cannon-queue`、`cannon-dynamic`、`cannon-receipt` 覆盖；仍无跨城加权/按收益切换（每方当前单城）；
- cap-removal 实验：`ENERGY_STORE_MAX` 与 `FORT_MAX` 设为 Infinity，储能池/工事不再受每方固定数量上限，只受 energy/空位/footprint/成本约束；`cap-experiment` 验证；这是实验值，不是最终平衡结论；
- 前线结构：FrontBrain 可建临时 `field-cover`（2×2，2 energy，14 HP，1200 tick，半径5内己方地面兵受伤×0.65）和 `field-barracks`（2×2，4 energy，18 HP，1800 tick，半径5内每 tick +0.035 HP）；以实际班组质心选址、优先士兵设施提案；当前 cap-removal 实验取消每方掩体/野战兵营数量上限和每次最多 2 个上限，只受 energy/2×2 空位/班组 voice/生命周期约束（`maxCovers/maxBarracks=Infinity`）；可在 own/neutral 的 2×2 空位建，建时中立格归己，失败回滚；不进入 CityBrain plan，不新增城市；`lastFieldAttempt`/voice history/actionEvents 可审计；低血 evade 优先己方掩体覆盖格；远程单位在同等距离优先选择无掩体保护的目标；受射手/爆破射手命中后 `suppressedUntil` 生效，被压制者下一次伤害 -1（最低 1），掩体内压制时长 ×0.6；目标若在掩体半径外且攻击线穿过目标阵营掩体，`rangedLineBlocked` 判定遮挡，目标选择优先有效视线、实际射击转为压制而不造成伤害；掩体+野战兵营内治疗 ×1.45；
- 占领：地面战斗兵站在敌人所有且为空、无敌军近邻的格子上，连续 `OCCUPY_HOLD=24` tick 后 `turf` 翻成己方；离开每 tick 衰减2；结构/植物格不参与；不新建城市；`getOccupation()` 可审计。
- 项目：major-offensive 50 energy；不是每 50 能量自动开：要求 strategy=attack、GrandBrain 实力轴 winning/advantage、≥12 战斗兵、无 active major、恢复期已过；存钱中目标失效会重选或取消，完成后目标锁定 1800 tick、三轴 core、waveCap +2；结束进入 3600 tick 恢复期；
- 终局：`victoryWinner>=0` 后 `tickVictoryExpansion()` 继续推进胜者城市扩张，败者冻结；角色死亡在 `ageAnimals()` 移除前按工种补记；
- 性能：`cityEnergyCapFor` 与城市储能数量按 tick 缓存，结构建/毁时失效；`wrapR/wrapC` 使用 `Int16Array` 查表（-2N..3N，越界回退 modulo）；`cellAt` 读取单一 `cellGrid`（setCell 同步、reset 清空）替代 air/ground 双读；后续同状态 500 tick 基准约从 1.73–1.77s 降至 1.15–1.24s；速度标签显示约 1 秒窗口的实际 tick/s；
- 待命：无任务士兵到达休息点后保持原位置（不再每 IDLE_REST_TICKS 自动换点）；`quietSpot` 避开其他士兵当前位置和已占用的 restSpot，避免多人叠格抖动；restSpot 的 `centerKey` 绑定所属工厂/岗位，驻军或主核绑定变化时会丢弃旧点并重新选点；
- 攻击信号：target → AttackSignal → FrontBrain dispatch → resolveAttackSignal → `lastDefenseReports`；
- 攻击波：`ATTACK_ROLE_PACKAGES` 按 label 生成混编角色包；目标 fort/结构前置 siege/bomber，nest 前置 spitter/heavy；wave 允许超出 standing cap，受 waveCap 与资源限制；`wavePerNest=max(2,ceil(waveCap/nestCount))`，单工厂也能出完整波；`lastWave` 记录 roles；squad 内 ≥2 种战斗职业时基础/攻坚兵/射手/爆破射手伤害 +1（`squadHasMixedRoles`，tick 缓存）；`NEST_BROOD_RATE=0.02*GROWTH_SCALE=0.04` 继续作为 brood 积累率；每工厂实际出生硬上限由 `NEST_SPAWN_INTERVAL=30` 控制；攻击波上限10；普通兵没有硬上限（`animalCap` 仍为 Infinity），数量由 energy、brood、出生间隔和攻击波共同决定；多工厂各自独立冷却并按工厂数叠加生产上限；
- 战略目标：`pickWarTarget` 扫描敌方 core/nest/T_FORT；core 价值最高、nest 次之，结构按辅助价值参与；onlyCore 用于 major-offensive；主核全灭后 nest 仍可作为目标；
- 大型进攻：`resolveMajorOffensive` → `lastOffensiveResult` → 目标评分；
- strategy 由 strategyChoice 连续评分选择 balanced/attack/defend/guerrilla；GrandBrain 在实力轴为 losing/behind 且核心无直接威胁时强制 guerrilla（desperation），核心受直接攻击时优先 defend；guerrilla 会生产 raider/bomber/spitter 并释放建设保留和驻军。
- 实验版激进：`ROLE_HP=[7,10,6,1,1,11,2,6,12,5]`、`ROLE_MELEE_DAMAGE=[2,3,2,1,1,3,1,2,4,2]`、`ROLE_MOVE_EVERY=[4,2,3,5,4,6,4,5,7,2]`；9 兵种有不同体型/头饰/装备，另有非智慧蠢虫（不排队/不寻路，和平期也会在巢边刷新但不冲锋，战争期直线冲敌；8 只/方，5 HP/2 伤害/2 tick）和每方 2 名冠军攻坚兵（+40 HP/+5 伤害/更大/金冠，900 tick 补员）；普通兵初始4/出生阈值30/攻击波上限10，没有普通兵硬上限；精锐 +4 HP/+2 伤害/20%；进攻/游击 plan 分主攻/佯攻/突袭，佯攻/突袭带侧翼 via，目标评分按 `frontProfiles` 防守密度；激进计划下 `battleAxisFor` 按 `a.squad` 路由并忽略生产 `frontSector`，`issueCommand` 保留 `via`；激进计划锁定 180 tick，ThinkTank 不再覆盖激进三轴；到达 via 后锁定不再回头；健康单位不再每次受击就后退，HP≤45% 才撤，撤退时把敌炮/弩塔/远程单位当威胁并保持 40 tick；攻击波/角色权重更偏 raider/bomber/siege。
- 当前 9 类角色（含爆破射手）+ 非智慧蠢虫 + 冠军特质；当前 175 项实验全部应通过。

## 页面外内容

标题/页眉、地图 HUD、图例、右侧面板、规则 `<details>`、9 工种统计、炮/项目信息、调试说明和 README/架构文档必须与代码同步。

当前重点：

- 规则面板不再写“8 工种 / 2000 tick 停战 / cap 100 / 自动墙 / 基础版”；
- 标题为 PIXEL INFECTION · V3 AGGRESSIVE（激进实验版）；
- 面板包含爆破射手、重炮、major-offensive 项目；
- 文档中“设计提案”和“已实现”必须分开写。

## 验证

```js
window.__dbg.runRoleExperiments()
```

结果应为 175 项通过。新增测试必须保持原测试通过。

无 UI 调试：

```js
window.__dbg.setPlaying(false);
window.__dbg.advance(600);
window.__dbg.advanceToEnd();
window.__dbg.getCityBrains();
window.__dbg.getTreePolicies();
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
window.__dbg.getSubBrains();
window.__dbg.getRoleQuotas();
window.__dbg.getFrontProfiles();
window.__dbg.getFrontPools();
window.__dbg.getFrontCommands();
window.__dbg.getGuardRecall();
window.__dbg.getBrainMessages();
window.__dbg.getSubBrainCapabilities();
window.__dbg.getPatrolAudit();
window.__dbg.getSupervision();
window.__dbg.getStrategicGuidance();
window.__dbg.getCannonReports();
window.__dbg.getRepairReports();
window.__dbg.getEnergyLedger();
window.__dbg.getActionFeedback();
window.__dbg.getAdvisorFeedback();
window.__dbg.getGrandBrains();
window.__dbg.getThinkTanks();
window.__dbg.getBrainCapabilities();
window.__dbg.getActionInterface();
window.__dbg.getPlayerActions();
window.__dbg.getActionEvents();
```

## 改动后

- 改架构、命令、城市脑、energy、结构、战役、测试数量：同步更新
  `ARCHITECTURE.md`、`CODE_MAP.md` 和相关文档；
- 改用户可见玩法/HUD/规则：更新 `README.md` 及页面外内容；
- 保持主文件为单文件；不引入依赖或构建步骤。

## 历史分支

- V1：策略菜单/多脑投票/核心迁移；
- V2：基因参数版；
- 当前 V3 以结构、energy、CityBrain、FrontBrain、项目与反馈回路为主。
- 回看 V1/V2 只作参考，不把旧机制直接搬入 V3。






















































































# 代码索引

主文件是 [index.html](index.html)。所有内容在一个文件中；本文件用函数名索引，不依赖行号。

## 启动与主循环

- `tick()`：模拟主循环；按固定 tick 执行资源、战地汇报、士兵提案、子脑/消息总线、大脑、城市、FrontBrain、移动、战斗、反馈；胜利后走 `tickVictoryExpansion()`，胜者城市解禁扩张，败者冻结。
- `updateFieldBoards()`：每 40 tick 收集 unit/squad/structure 战地汇报、FrontBrain 分诊和路径重试、刷新 summary。
- `updateFieldVoices()`：每 40 tick 收集班组 role-change 与 unit front-build 提案；City/ Front 分别在城市/前线更新里 resolve。
- `updateSubBrains()` / `updateEconomySubBrain()` / `updateDefenseSubBrain()` / `updateOperationsSubBrain()` / `updateHorizonSubBrain()`：每 60 tick 更新领域子脑；horizon 每 300 tick 抽样、最多 10 份、回看 1800 tick、9×9 扇区；`horizonSectorOf()` / `horizonSampleFor()` / `horizonAnalysis()` 是空间/时间分类辅助。
- `updateEnergy()`：energy 回复、维持、本地回复、项目/预算分配。
- `updateBrain()`：TreeBrain 更新、目标/政策/项目。
- `updateCityBrains()`：CityBrain 更新、CityCouncil、结构生成、报告。
- `updateFrontBrains()`：攻击信号派兵、战斗计划执行。
- `updateWaves()`：攻击波生产。
- `updateStrategies()` / `strategyChoice()`：按 power/threat/damage/signals 连续评分选择 balanced/attack/defend/guerrilla。
- `updateGrandBrains()` / `updateThinkTanks()`：GrandBrain 组装子脑轴（实力/节奏/压力/势头/宏观相位）、试错权重并锁定 strategy；ThinkTank 评估目标/路径风险/经济弱点/进度/附近战地汇报、维护 focus/stalled、输出 recommendation 与四脑消息、改写 battle axes、输出 cannonTarget/ownExposure；`macro-deadlock` 时扇区多样化目标。
- `updateTurrets()` / `updateShells()` / 战斗更新：炮台与炮弹。
- `render()` / `draw...`：Canvas 渲染。

## 世界与基础数据

```text
terrain / cell / hp / age / turf / rootAt
nests[]
animals[]
structures[] / structureIdAt[]
energy[2]
brains[2]
cityBrains[f][]
treePolicies[2]
attackSignals / repairJobs / buildJobs
```

关键工具：

- `cellOf` / `typeOf` / `facOf` / `cellAt` / `setCell`（`cellGrid` 单一缓存，setCell 同步写入）
- `torusDist` / `torusDelta` / `wrapR` / `wrapC`（坐标查表 Int16Array，-2N..3N，越界回退 modulo）
- `localEnemyPressure` / `localThreatDir`
- `factionSap` / `spendLocal`（糖已删除；Infinity / 兼容 no-op）
- `spendPlantEnergy`（植物生长改为扣能量）
- `countRole` / `countNests` / `ownCore` / `capital`

## TreeBrain

- `updateBrain`
- `pickWarTarget`
- `buildBattlePlan`
- `buildTreePolicy`
- `updateWaves`
- `maybeStartMajorProject`
- `createMajorProject`
- `fundEnergyProjects`
- `resolveEnergyProjects`
- `cancelEnergyProject` / `majorTargetValid`
- `resolveMajorOffensive`
- `factionPower`

当前：

- 目标扫描敌方 core/nest/T_FORT，core/nest 为活体目标，结构为工具目标；
- 三轴 battle plan；
- major-offensive 50 energy，三个轴集中到目标；
- lastOffensiveResult 反馈目标评分；
- strategy 由 strategyChoice 连续评分选择；attack 模式集中两个目标轴。

## 实体状态

- `animalStateLabel`
- `refreshEntityStatuses`
- `animalRecord`
- `patrolAudit`
- `buildWorldState`
- `refreshWorldState`

## 双脑监督

- `strategicGuidance`
- `strategyChoice`
- `newGrandBrain` / `highIntel` / `highPathRisk` / `newThinkTank` / `grandPowerLevel` / `grandTempoAxis` / `grandThreatLevel` / `grandMomentumLevel`
- `newSubBrain` / `newSubBrainSet` / `brainMessageKey` / `postBrainMessage` / `emitBrainMessage` / `closeUnsentBrainMessages` / `brainMessageLevel` / `ackBrainMessage`
- `updateSubBrains` / `updateEconomySubBrain` / `updateDefenseSubBrain` / `updateOperationsSubBrain` / `updateHorizonSubBrain`
- `subBrainAdvisorBias`（CityCouncil 用子脑消息调 advisor 优先级）
- `roleQuota` / `guardPostureFactor` / `engineerPostureFactor` / `repairBacklogFor`（战略与防御驱动的编制）
- `thinkTankRoleBias`（ThinkTank target-press → City quota）
- `guardDutyRecallFraction` / `guardDutyProtected`（普通 attack 的部分驻军召回与关键岗位保护）
- `fieldVoiceRoleCondition` / `fieldVoiceStructureCondition` / `fieldVoiceStructureBuildCondition` / `fieldVoiceBuildCondition` / `updateFieldVoices` / `fieldRoleVoiceBias` / `resolveFieldRoleVoices`
- `nearestEnemyAnimalForRanged`（掩体感知的远程目标选择） / `updateFieldStructures`（野战兵营 + 掩体治疗协同）
- `buildTreePolicy` 的 `cannonQueue` 优先级排序、`majorProgress` 阶段保留（`fundingMode/reserveCount`）与 `cannonQueueHistory` 完成回执
- `markSuppressed` / `suppressedDamage`（远程命中后的压制、掩体内压制时长缩短、被压制伤害 -1）
- `rangedLineBlocked`（掩体在半径外遮挡攻击线；目标选择优先有效视线，遮挡射击转为压制）
- `bestSupportPartnerSite`（缺少配套时寻找 partner site，交给对应 advisor） / `FACILITY_PACKAGES` / `structureSupportInfo`
- `updateFrontProfiles` / `updateFrontPools` / `ensureFrontCommands` / `frontCommandFor` / `sectorCenterForCommand` / `assignFrontSector` / `frontSectorForProduction` / `primaryFrontSector` / `roleQuota(f, sector)`（扇区目标/征兵分配、productionBudget 战斗生产预算、局部 DEFEND 命令根与 front-aware 生产）
- `manualDemolishAt` / `manualRebuildLast` / `manualDoorAt` / `performPlayerAction("manual-demolish"/"manual-rebuild"/"manual-door")`（己方结构拆除/复建、普通墙转门；门己方地面通行、敌方阻挡）
- `attackSignalFrontKey` / `attackSignalWeight` / `dispatchAttackSignals`（按 9×9 战线与单信号权重分配防御预算）
- `fieldVoiceSummary` / `fieldVoiceClose` / `fieldVoiceFinish` / `fieldVoiceView`
- `updateThinkTanks`（target memory/stall/recommendation/messages）；`nearestFriendlyFieldStructure` / `deployFieldStructures`（班组质心掩体与设施提案）
- `getGrandBrains` / `getThinkTanks`
- `city.audit`
- `brain.supervision`
- `engineerTarget` 的 repairPressure 增量

## 核心选址

- `coreSiteValid`
- `coreSupportSite`
- `coreSupportScore`
- `bestCoreSiteNear`
- `sporeLandingValid` / `sporeBrainContextFor` / `sporeBrainScore` / `sporeSpot`（TreeBrain 孢子落点评分）
- `sporeAt` / `sporeCells`（孢子占位 Set） / `addSpore` / `removeSpore`
- `findStartPair`

- `createNest` / `nestFootprintOk` / `freeNestSpot` / `bestNestSite` / `ensureNests`（2×2 工厂工厂、多工厂、规划、15 tick 上限）
- `getCoreSupport`（调试）
- `pushWorldEvent` / `recordStateEvents` / `recentWorldLossesFor`（snapshot 差分：结构/核心/伤害/动物/任务/项目/能量/信号/命令事件，1024 环与防御/巡逻/目标消费）

## CityBrain 与顾问

- `syncCityBrains`
- `buildCityContext`
- `cityPlanFor`
- `cityMasterPlan`
- `cityBrains` one city per faction; no new-city creation
- `defenseAdvisor`
- `basicDefenseAdvisor`
- `assaultAdvisor`
- `growthAdvisor`
- `energyAdvisor`
- `productionAdvisor`
- `logisticsAdvisor`
- `patrolAdvisor`
- `isConstructionProposal` / `cityConstructionKey` / `queuedProposalValid` / `cityQueueRecord`
- `buildCityPlan` / `cityPlanning` / `cityPlanningWants` / `cityPlanCategoryForProposal`
- `findClearanceSite` / `clearanceProposalFor` / `demolishCityStructure`
- `coreTurretPackageOk` / `placeCoreTurrets` / `buildCorePackage`
- `energyConstructionStress` / recent net ledger budget feedback
- `attackRolePackage` / `ATTACK_ROLE_PACKAGES` / `squadHasMixedRoles`
- `corePlacementPlan` / `corePlacementDecision`
- `ADVISOR_CAPABILITIES` / `advisorCanPropose` / `advisorFeedbackStats`
- `proposalFeedbackStats` / `proposalFeedbackMap` / `proposalFeedbackKey`
- `bestCitySiteForProposal` / `claimCityCells` / `claimCityStructure` / `city.activeSiteClaims`
- `cityConstructionKey` replace normalization and council key dedupe
- `ACTION_INTERFACE` / `performPlayerAction` / `playerActionFeedback` / `reinforceResult`
- `recordBrainAction` / `recordCityAction` / `majorCooldownUntil`
- `recordActionEvent` / `actionEvents` / `getActionEvents`
- `findCommand` / `issueCommand` / `rollupCommandParent` / `finishCommand` / `commandTreeView`（战略→战役→战术父子树、root 汇总、城市 BUILD root）
- `buildBattlePlan` / `ensureBattleCommands` / `ensureRetreatCommands` / `ensureRegroupCommands` / `battleAxisFor` / `battleGoalFor`（攻击/撤退/重组命令树驱动 squad axes）
- `getActionFeedback` / `getAdvisorFeedback` / `getBrainCapabilities` / `getActionInterface` / `getPlayerActions`
- `factionDefenseNeedEnergy` / `cityBudget` defense/cannon claims without global treasury lock; `buildCityPlan` targetAnimalCap/defense; `cityBuildRadius` adaptive build envelope
- `FACILITY_PACKAGES` / `countSupportKindNear` / `structureSupportInfo` / `structureSupportCountForSite`
- `conveneCityCouncil`
- `assignCityPatrols`
- `assignCityGarrison` / `syncCityGarrison` / `garrisonDutyPoint`
- `ensureCityStructures`
- `approveConstruction`

七类顾问：

```text
defense / assault / growth / energy / production / logistics / patrol
```

CityCouncil 输出：

```text
city.advisors
city.council
city.decisions / directDecisions / deferredDecisions
city.budget / budgetLedger
city.lastBuild
```

## 结构

- `cityStructureSpec`
- `cityStructureReport`
- `cityStructureTotal`
- `cityStructureTargets`
- `cityStructureFootprintOk`
- `heavyFootprintOk`
- `enemyCannonsFor` / `nearestEnemyCannonFor` / `citySiteCannonDanger`（敌重炮危险区缓存、反炮兵目标、选址避让）
- `relocateDangerStructures`（危险区旧结构先建安全替代再拆旧，每 120 tick 最多一座）
- `bestCitySite`
- `cannonSiteOptions`
- `buildCityStructure`
- `upgradeProposalFor` / `structureUpgradeCost` / `upgradeCityStructure`
- `structureTier` / `structureTierCount`
- `buildHeavyTurret`
- `buildCityTurret`
- `buildEnergyStorage`
- `farm...`（旧逻辑兼容）
- `ensureRepairJobs`
- `repairJobNeeds` / `repairJobHp` / `repairJobMaxHp`
- `repairJobCrewMax`
- `repairJobCrewTarget`
- `updateRepairBatches`
- `claimRepairJob`
- `releaseRepairJob`
- `finishRepairJob`

重炮：

- `assault` / `defense` 用途；
- cost 7 energy；
- crewMax 4；
- `city.cannonReport` 与 `brain.cannonReports` / `brain.cannonSummary`。

## 能量

- `energyCapFor`
- `cityEnergyCapFor`
- `factionEnergyTotal`
- `factionEnergyCapacity`
- `cityDefenseNeedEnergy`
- `fundCityEnergy`
- `spendCityEnergy`
- `collectCitySurplus`
- `allocateCityBudgets`
- `cityBudget`
- `fundEnergyProjects`
- `resolveEnergyProjects`
- `invalidateEnergyCapacityCache` / `energyStoreCountsFor`（容量与储能计数按 tick 缓存，结构变化时失效）
- `recordEnergyIncome` / `recordEnergySpend` / `energyLedgerSnapshot`
- `policy.cannonReserve`（TreeBrain 战略炮预购款）

详见 [ENERGY_HIERARCHY.md](ENERGY_HIERARCHY.md)。

## FrontBrain / 战斗

- `updateFrontBrains`
- `buildBattlePlan`（Tree 侧）
- `dispatchAttackSignals`
- `attackSignalTargetAlive`
- `resolveAttackSignal`
- `FrontBrain` / `SquadGroup` 相关函数
- `updateFieldBoards` / `ensureFieldBoard`：战地汇报刷新与 board 初始化；
- `fieldUnitCondition` / `fieldSquadCondition` / `fieldStructureCondition`：unit、squad、structure 条件判定；
- `triageFieldBoard` / `fieldReportView` / `fieldCreateReport` / `fieldRefreshReport` / `fieldCloseReport`：FrontBrain 分诊、路径重试、报告合并与公开视图；
- `unitEmergencyFor`
- `moveAnimals`
- `animalAttack` / `fireHeavyArcher` / `detonateBomber`
- `spawnAnimal`
- `startAllRoleBattle`

攻击信号：

```text
queueAttackSignal / emitStructureAttackSignal / emitAnimalAttackSignal / emitCellAttackSignal
```

## 反馈

- `lastDefenseReports`：AttackSignal 解析结果；
- `lastOffensiveResult`：majorOffensive 结束结果；
- `lastEnergyProject`：项目历史；
- `cannonReports` / `cannonSummary`：炮位候选/提案/选择/延迟；
- `repairReports`：维修 crew/HP/优先度；
- `structureReport(s)`：建筑 HP/受损/功能；
- `brains[f].fieldBoard`：底层战地汇报的 `active` / `history` / `summary` / `triage` / `citySeenAt` / `treeSeenAt` / `grandSeenAt`；`city.audit.field`、`brain.supervision.field`、`grand.field` 与 `front.field` 是上层收到的摘要；
- `roleDeaths / roleDeathsF`：按工种/阵营的死亡普查；`ageAnimals()` 移除前由 `recordRoleDeath` 记录。

## 试验与调试

`runRoleExperiments()` 是统一入口，当前 175 项实验。

常用 `window.__dbg`：

```js
runRoleExperiments()
setPlaying(false)
advance(600)
getT()
getEnergy()
getEnergyCaps()
getEnergyTotals()
getEnergyLedger()
getCityEnergy()
getCityBrains()
getTreePolicies()
getBrains()
getStructures()
getRepairJobs(f)
getRepairReports()
getCoreSupport()
getWorldState()
getStateHistory()
getWorldEvents()
getCommandTree()
getFieldProposals()
getFieldProposalTypes()
getFieldVoices()
getSporePlacement()
getPathSearchSeq()
getSubBrains()
getThinkTanks()
getRoleQuotas()
getFrontProfiles()
getFrontPools()
getFrontCommands()
getGuardRecall()
getBrainMessages()
getSubBrainCapabilities()
getPatrolAudit()
getSupervision()
getStrategicGuidance()
getCannonReports()
getEnergyProjects()
getFeedback()
getAttackSignals()
getRoleDeaths()
getKills() / getLosses()
getBattlePlans()
getFrontBrains()
renderOnce()
resetSim()
```

## UI（非 Canvas）

- 页眉/标题/地图 HUD/图例；
- 右侧战况面板：
  - 9 工种统计与手动按钮；
  - 7 类顾问信息；
  - 炮台/重炮/项目信息；
  - energy、城市、结构；
  - 战地汇报计数（压/卡/闲/顺/提）与悬停 top 列表；
- 四轴条（实力/节奏/压力/势头）、子脑摘要（经济/防务/作战）与长期相位（warmup/breakout/collapse/deadlock/grinding/buildup/quiet）；悬停实力看全部子脑轴；
- 规则面板（`<details class="note">`）；
- “全工种模拟战斗”9 工种说明；
- 起点/速度/图层控制；速度标签显示请求值及约 1 秒窗口的实际 tick/s；
- 战斗/事件日志与重大事件栏。

## 关键测试

```text
worker / carrier / energy-approval / energy-storage / city-energy / city-building
city-growth / city-sites / structure-state / energy-project / feedback-loop / cannon-role / cannon-reserve / core-support / entity-state / defense-budget / target-diversity / strategy-mode / brain-supervision / energy-ledger / repair-crew-target / multi-cannon-batch / structure-upgrade / city-plan / layout-clearance / core-package / construction-feedback / purpose-feedback / facility-package / support-auto / world-event-trace / cover-suppression / cover-los / cannon-dynamic / front-role-quota / front-pool / front-command / front-budget / manual-demolish / manual-rebuild / manual-door / cannon-receipt / command-tree / city-command-root / attack-command / retreat-command / regroup-command / world-event-animals / world-event-richer / site-cannon-safety / danger-relocation / counter-battery / defense-allocation / energy-budget-feedback / start-core-package / attack-package / core-placement-policy / advisor-feedback / proposal-feedback / brain-action-feedback / action-interface / action-event-ledger / city-ambition / site-claims / replace-dedupe / construction-queue / garrison
city-advisors / city-patrol / attack-signal / attack-reserve / cannon / ordinary-cannon
multi-nest / nest-production-cap / nest-indestructible / grand-brain / grand-axes / think-tank
sub-brains / sub-brain-decisions / horizon-brain / horizon-adaptive
role-posture / role-recall
field-voice-role / field-voice-build / field-voice-structure / field-voice-structure-build
thinktank-stuck / thinktank-progress-window / thinktank-coordination
cover-ranged-target / cover-heal-synergy
city-tuning / city-budget / front-squad / asymmetry / pathfinding / path-stale / defense-advisor / cannon-queue
unit-preemption / heavy-archer / repair-jobs / city-brain-input / no-new-city / city-build-radius / wave-production / global-scale / ranged-defense-signal / defense-reserve / barracks-plan / shared-sugar / seed-expansion / no-matter-cap / cannon-duel / no-hidden-animal-loss
start-layout / spore-territory / spore-brain / defense-front-budget / battle-stall-retarget / army-cap / map-wrap
rest-idle / idle-rest-spread / field-proposals / field-squad-structure / territory-access / battle-hierarchy / visible-territory
peace-window / peace-no-combat / role-hp / engineer-repair / guard / raider-local
raider-advance / bomber / siege / spitter / chamber / core-fixed / combined
threat-direction / plan-reorient / nest-score / command-spine
victory-city-unlock / victory-no-shell / seed-quality / project-income / project-retarget / major-early-result / role-death-stats / energy-cap-cache / cap-experiment
```

## 文档同步要求

改架构、命令、城市脑、energy、结构、战役、测试数量或起点时，同步更新：

- 本文件；
- [ARCHITECTURE.md](ARCHITECTURE.md)；
- 相关 `README.md` / `ENERGY_HIERARCHY.md` / `MILITARY_INFRASTRUCTURE.md` / `AGENTS.md`；
- 以 `runRoleExperiments()` 结果为准，不依赖记忆。


































































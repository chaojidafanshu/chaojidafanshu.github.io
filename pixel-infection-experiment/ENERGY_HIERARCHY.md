# 能量层级与预算

最后核对：当前 `index.html` 实现。这里是当前状态，不是设计提案。

## 1. 池子

### 全局 treasury

```text
energy[f]
初始 40，上限 200，回复 0.024 × 本阵营核心数 / tick（GROWTH_SCALE=2）
```

全局池承担：

- 全局建设/防御预算；
- major-offensive 项目专款；
- 本地池不足时的城市支出补足；
- 本地池溢出回收。

### 每城本地电池

```text
nest.energy
cap = 120 + 160 × Σ(energy 结构 tier × 配套倍率) + 80 × storage 结构数（GROWTH_SCALE=2）
```

- 能量站 20 格内有 storage 时，该站 cap 倍率为 1.25（设施配套包，位置不固定）；没有 storage 为 1；
- 能量站每个 tier 每 tick 本地 +0.02；tier 升级会提高本地 cap 和回复；
- 本地电池是城市运营层；
- 每城可以有不同 cap 和存量；
- 没有运输网络；全局/本地只是自动分拨。

## 2. 消耗

每 tick：

```text
士兵维持   0.0008 / 只
T_FORT 格  0.0005 / 格
```

维修按行动扣：

```text
CFG.ENERGY_REPAIR = 0.5 / 次
REPAIR_COST = energy（糖已删除）
```

建设成本：

```text
能量站 10 energy + 4 soil
兵营 8 energy + soil
住房 4 energy + soil
工坊 5 energy + soil
重炮 7 energy + 4 soil
弩塔 2 energy + 1 soil
储能池 6 energy + 2 soil
```

当前 cap-removal 实验把 `ENERGY_STORE_MAX` 与 `FORT_MAX` 设为 Infinity：储能池、墙/工事不再受每方固定数量上限，只受 energy、空位、footprint 与结构成本约束。该项是实验，不是已证明平衡的最终数值。

结构升级费用 = 对应基础 energy/soil × 当前 tier；例如能量站 T1→T2 为 10 energy + 4 soil。

## 3. policy reserve

`treePolicies[f].reserveEnergy` 当前由 TreeBrain 生成：

```text
reserveEnergy = min(60, 5 + defenseNeed)
```

其中：

```text
defenseNeed = Σ active structural attack signal 的 max(0, need - answered) × ENERGY_TURRET
if any structural need: defenseNeed = max(ENERGY_CANNON, defenseNeed)
```

- 只计入非 animal 目标的结构/核心/工厂/信号；
- animal 受击信号不生成新的防御设施预算，只由 FrontBrain 派兵；
- reserve 是项目/墙/防御的储蓄目标。

TreeBrain 还会生成战略炮采购队列和保留款：

```text
每城有 offense offer 时才计算 gap = cityPlanning().defense.offenseCannons - 现有 offensive cannon
每城每缺口建一单 cannonQueue（city / target / cost=7）
cannonReserve = 7 × 队列订单数
major 保存或 active 时：只保下一门炮
```

## 4. CityBudget

`cityBudget(f, city)` 当前：

```text
defenseNeed = cityDefenseNeedEnergy(f, city)
hasDeferredCannon = city.cannonReport.deferred 中存在 offense 炮位
cannonHold = hasDeferredCannon ? min(policy.cannonReserve, energy[f]) : 0
projectActive = brain.energyProjects.length > 0
baseHold = projectActive
  ? max(0, policy.reserveEnergy - defenseNeed)
  : 0
spendReserve = defenseNeed + baseHold
treasury = max(0, energy[f] - spendReserve - cannonHold)
share = treasury
defenseEnergy = min(energy[f], defenseNeed)
cannonEnergy = cannonHold
energy = local + share
```

含义：

- 城市普通建设使用**同一个全局 treasury**，不再按 cityCount 均分；城市按顺序执行，实际支出会立即降低后续城市看到的 treasury；
- 项目保存期间，基准 reserve 作为项目下限会被真正保留；没有项目时它不锁普通建设；
- 防御提案可使用自由预算，再使用 `defenseEnergy`；
- offense 炮提案可使用自由预算，再使用 `cannonEnergy`；
- defense 炮使用自由预算 + `defenseEnergy`，不使用战略炮预购款；
- `defenseNeed` 由 `cityDefenseNeedEnergy` 计算；
- CityCouncil 记录 `spentEnergy / spentDefense / spentCannon / spentSoil` 和 `budgetLedger`。

注意：共享 treasury 按城市顺序消耗，先决策的城市有优先级；还没有严格的跨城分配优化。

## 5. 项目专款

当前项目在 `brain.energyProjects`：

```text
purpose: major-offensive
cost: 50
status: saving / ready
```

流程：

```text
有项目 → updateEnergy 不再 allocateCityBudgets 自动灌满本地
→ 核心代谢新收入：saving 的 major 项目直接获得 0.5 × (0.024 × cores)
→ fundEnergyProjects：free = energy - policy.reserveEnergy - policy.cannonReserve
→ saved 达到 cost → ready
→ updateBrain 的 resolveEnergyProjects 执行 majorOffensive
```

- 代谢专款只取新收入，不会减少既有 reserve/cannonReserve；ledger 记为 regen 收入 + project 支出。
- 存钱期间目标持续重校验；目标消失立即重选，无合法目标则取消退款。
- `cityEnergyCapFor` 与城市储能数量按 tick 缓存；结构建/毁时主动失效。

项目执行：

```text
b.majorOffensive = {
  target,
  at,
  until: t + 1800,
  targetHpAtStart,
  lossesAtStart
}
```

- 普通攻击波使用当前 strategy；
- 大进攻三轴全部指向目标核心；
- waveCap 增加 2；
- 复用现有单位/FrontBrain/预备队；
- 目标在存钱或执行途中消失会重选/取消；执行途中目标提前被摧毁也会生成成功的 `lastOffensiveResult`。

## 6. 防御预算

- `reserveEnergy` 来自 active structural signals；
- `CityBudget.defenseEnergy` 单独可视；
- 防御提案可使用自由预算延展到 defenseEnergy；
- animal target 信号不生成防御设施预算；
- 防御优先级还受 threat/pressure/active structural signals 影响。

## 7. 能量账本

- `energyLedger[f]` 是常驻记录器：

```text
income: regen / station / refund
spent: build:<kind> / cannon / turret / repair / birth / nest /
       upkeep-animal / upkeep-structure / project / defense-shot / chamber / storage
```

- 收入记录实际增量（考虑 cap）；支出记录成功的 spend；项目退款记录为 refund；
- 全局 treasury 与本地 battery 之间的调拨仍是内部转移，不新增运输；
- `recentIncome/recentSpent/recentNet` 每 tick ×0.98；`energyConstructionStress` 将近期赤字转为 0~0.5 的普通建设折扣，降低 `cityBudget.share`；防御/cannon/project 预算不被挤占；
- `getEnergyLedger()` 返回两方账本；`worldState.energyLedger` 每 40 tick 记录；`city.audit.constructionStress` 记录压力。

## 8. 当前缺口

- 没有 UI 直接展示每 tick 收入/支出/阻塞原因（可用 getEnergyLedger 审计）；
- 项目专款、战略炮队列、防御预算之间有 major 时只保下一门炮的首版交替；仍没有完整动态比例和收益比较；
- 共享 treasury 按城市顺序消耗，尚无按需求的预算分配；
- 防御派兵预算已按 9×9 扇区战线拆分；能源型 defense/cannon claim 仍按 faction 汇总，不是严格按城市/战线分配；
- 战略炮队列按城/目标槽位保留下单，但队列内重排、逐单完成回执和动态跨城分配尚未实现；防守炮仍依赖 defenseEnergy/自由预算；
- 没有拆除，仍有结构改建/重建等能量出口未做；
- 极高储备或没有合法结构时，能量仍可能没有出口。

## 9. 验证

`energy-project` 验证 50 项目专款：

```text
energy 60 → fund 50 → majorOffensive
```

`cannon-reserve` / `cannon-queue` 验证：

```text
有 offense 炮位缺口 → 每城每槽位一单，cannonReserve=7×订单数
→ project 保存只使用其余自由 energy
→ major 保存/active 时队列只保下一门炮
```

`structure-state`、`cannon-role`、`city-budget` 验证结构状态、炮位与预算行为；`energy-ledger` 验证 reason 分类账本；`energy-budget-feedback` 验证近期赤字降低普通建设额度；`project-income` 验证核心代谢专款，`project-retarget` 验证目标重选，`energy-cap-cache` 验证同 tick 结构变更后的容量刷新。当前全套 175 项通过。糖/粮仓已删除；植物组织生长通过 spendPlantEnergy 按旧糖成本×1.0扣能量；GrandBrain/ThinkTank 可通过 getGrandBrains/getThinkTanks 审计。























































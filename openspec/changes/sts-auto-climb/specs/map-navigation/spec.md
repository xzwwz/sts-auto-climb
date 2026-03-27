## ADDED Requirements

### Requirement: 地图路径选择
系统应当能够自动选择前进路径。

#### Scenario: 选择下一个房间
- **WHEN** 需要选择下一个房间
- **THEN** 根据策略选择最优路径（优先精英/商店/休息点）

#### Scenario: 避免危险路径
- **WHEN** 玩家 HP < 50%
- **THEN** 优先选择休息点，避免精英战

### Requirement: 休息点决策
系统应当能够在休息点做出合适选择。

#### Scenario: 低血量时选择休息
- **WHEN** 玩家 HP < 70%
- **THEN** 选择休息（回血）而非锻造

#### Scenario: 高血量时选择锻造
- **WHEN** 玩家 HP >= 70% AND 有关键牌可升级
- **THEN** 选择锻造（升级牌）

### Requirement: 商店交互
系统应当能够在商店进行购物。

#### Scenario: 购买防御牌
- **WHEN** 商店有防御牌 AND 玩家防御牌 < 5 张 AND 金币足够
- **THEN** 购买防御牌

#### Scenario: 购买关键牌
- **WHEN** 商店有关键牌（如易伤、高伤害攻击）AND 金币足够
- **THEN** 购买关键牌

#### Scenario: 休息点优先于商店
- **WHEN** 同时有商店和休息点可选 AND 玩家 HP < 50%
- **THEN** 优先选择休息点

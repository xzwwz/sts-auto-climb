## ADDED Requirements

### Requirement: 读取手牌信息
系统应当能够读取当前手中的所有卡牌信息。

#### Scenario: 战斗开始时读取手牌
- **WHEN** 战斗开始
- **THEN** 能够获取手牌列表，包含每张牌的 ID、名称、费用、类型

#### Scenario: 手牌变化时更新
- **WHEN** 玩家抽牌、出牌、弃牌
- **THEN** 手牌信息能够实时更新

### Requirement: 读取敌人状态
系统应当能够读取战场上所有敌人的状态信息。

#### Scenario: 读取敌人基础属性
- **WHEN** 进入战斗
- **THEN** 能够获取敌人的 HP、最大 HP、护甲值

#### Scenario: 读取敌人意图
- **WHEN** 敌人回合开始
- **THEN** 能够获取敌人下回合的行动意图（攻击、防御、Buff 等）及数值

### Requirement: 读取玩家状态
系统应当能够读取玩家的当前状态信息。

#### Scenario: 读取玩家属性
- **WHEN** 任何时候
- **THEN** 能够获取玩家的 HP、最大 HP、护甲值、当前能量、最大能量

#### Scenario: 读取玩家 Buff/Debuff
- **WHEN** 玩家获得或失去效果
- **THEN** 能够获取当前所有的 Buff 和 Debuff 列表

### Requirement: 读取遗物信息
系统应当能够读取玩家当前拥有的遗物。

#### Scenario: 读取遗物列表
- **WHEN** 任何时候
- **THEN** 能够获取遗物 ID 列表及每个遗物的层数/充能状态

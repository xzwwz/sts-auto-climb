## ADDED Requirements

### Requirement: 自动出牌
系统应当能够自动选择并打出卡牌。

#### Scenario: 选择目标牌
- **WHEN** 规则引擎决策完成
- **THEN** 能够选中指定的卡牌

#### Scenario: 选择敌方目标
- **WHEN** 卡牌需要选择目标
- **THEN** 能够点击正确的敌人作为目标

#### Scenario: 确认出牌
- **WHEN** 卡牌和目标选择完成
- **THEN** 能够确认出牌操作

### Requirement: 回合结束管理
系统应当能够正确管理回合流程。

#### Scenario: 自动结束回合
- **WHEN** 所有决策完成 OR 无牌可出
- **THEN** 能够点击结束回合按钮

#### Scenario: 等待回合开始
- **WHEN** 敌方回合
- **THEN** 等待直到玩家回合才开始操作

### Requirement: 药剂使用
系统应当能够在适当时机使用药剂。

#### Scenario: 血量危急时使用生命药水
- **WHEN** 玩家 HP < 30% AND 有生命药水
- **THEN** 使用生命药水

#### Scenario: 能量不足时使用能量药水
- **WHEN** 能量 = 0 AND 手牌有高价值牌 AND 有能量药水
- **THEN** 使用能量药水

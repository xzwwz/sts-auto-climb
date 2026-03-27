## ADDED Requirements

### Requirement: 保命优先规则
当玩家血量危急时，应当优先使用防御牌和疗伤牌。

#### Scenario: 下回合伤害足以致命
- **WHEN** 敌人意图伤害 >= 玩家当前 HP
- **THEN** 优先打出所有防御牌，直到护甲 >= 敌人伤害

#### Scenario: 血量低于 30%
- **WHEN** 玩家 HP < 最大 HP 的 30% AND 手牌有疗伤牌
- **THEN** 优先使用疗伤牌

#### Scenario: 护甲不足
- **WHEN** 敌人意图攻击 AND 玩家当前护甲 < 敌人伤害
- **THEN** 优先出防御牌直到护甲 >= 敌人伤害

### Requirement: 击杀优先规则
当能够击杀敌人时，应当优先输出。

#### Scenario: 能够斩杀
- **WHEN** 手牌伤害总和 >= 敌人当前 HP
- **THEN** 优先出攻击牌，确保击杀

#### Scenario: 多敌人时的目标选择
- **WHEN** 场上有多个敌人
- **THEN** 优先攻击血量最低能够击杀的敌人

### Requirement: 能量效率规则
应当最大化每点能量的价值。

#### Scenario: 选择费用效率最高的牌
- **WHEN** 有多张牌可出
- **THEN** 优先出 费用/效果 比最高的牌

#### Scenario: 易伤/虚弱的使用顺序
- **WHEN** 手牌有易伤/Debuff 牌 AND 攻击牌
- **THEN** 先上 Debuff 再出攻击

### Requirement: 过牌规则
当手牌不足时，应当优先过牌。

#### Scenario: 手牌少于 3 张
- **WHEN** 手牌数量 < 3 AND 手牌有过牌牌
- **THEN** 优先出过牌牌

#### Scenario: 关键牌搜索
- **WHEN** 需要特定牌（如疗伤）AND 手牌有检索牌
- **THEN** 使用检索牌寻找目标牌

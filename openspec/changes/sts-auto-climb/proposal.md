## Why

想要一个能够自动爬塔的杀戮尖塔机器人，先从 STS 1 开始练手，实现能够自动通过 Act 1 的基础功能，为后续学习功能和 STS 2 迁移打下基础。

## What Changes

- 新增 STS 1 Mod 框架，支持读取游戏状态（手牌、敌人意图、血量、能量等）
- 新增规则引擎决策系统，实现基础战斗 AI
- 新增自动化执行模块，模拟出牌操作
- 新增地图导航逻辑，自动选择路径和休息点行为
- 新增日志和调试系统，记录决策过程便于迭代

## Capabilities

### New Capabilities
- `game-state-reader`: 读取游戏运行时状态（手牌、敌人、玩家属性）
- `rule-engine`: 基于规则的决策引擎，实现战斗出牌逻辑
- `auto-play`: 自动执行出牌、选择目标等操作
- `map-navigation`: 地图路径选择和休息点决策

### Modified Capabilities
- (无，这是新项目)

## Impact

- 需要安装 STS 1 和 ModLoader
- 依赖 Java 运行环境
- 后续可扩展学习功能（强化学习/模仿学习）
- 未来可迁移到 STS 2（如果 Mod 支持成熟）

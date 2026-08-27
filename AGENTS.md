# 东方狂想｜Agent 接管规则

## 当前工程入口

- 产品主仓：`guilaile95/SillyTavern`
- 当前重启分支：`dongfang/restart-v0`
- 上游基线：`SillyTavern/SillyTavern` 的 `release`
- 产品规格：`DONGFANG_PRODUCT.md`
- 旧仓 `guilaile95/Dongfang-World-Engine`：Historical / Parts Bin only，不是当前产品主线。

## 最高优先级

**Playable First。**

项目第一目标是让 Owner 亲手打开并持续游玩。不要因为架构、测试、抽象或未来扩展延迟可玩交付。

## V0 唯一目标

在尽量不改 SillyTavern 核心的前提下，实现最薄 World Mode：

`选择世界 → 创建/随机玩家 → 开始人生 → 原生 Chat`

World Package 第一版只组合现有 Character Card、Persona、WorldInfo/Lorebook、Prompt/Preset 和开局内容。

角色卡、世界书、Prompt、Persona、模型配置必须始终允许 Owner 随时编辑；不要把它们封装成只有开发者能修改的内部格式。

## V0 禁止范围

没有 Owner 真实试玩证据，不得主动引入或移植：

- Fact / Claim / CharacterKnowledge
- Authority / Commit Kernel
- World State DB
- Canon Compiler
- Scheduler / always-on NPC agents
- 新 Memory / RAG
- 新 Prompt Engine
- 新角色卡/世界书格式
- 大规模 UI 重写
- Dongfang-World-Engine 整体模块

发现这些能力“以后可能有用”不构成实施理由。

## 工作方式

- 先检查 SillyTavern 是否已有对应能力，优先复用。
- 一个工作包只解决当前可玩路径上的一个明确问题。
- 修改保持最小侵入，优先扩展/薄包装，避免无关重构。
- 测试只验证本次变化和关键回归，不为覆盖率扩张范围。
- 自动测试、CI、模型自测都不能替代 Owner 真实试玩。
- Owner 试玩 V0 通过前，不开启第二阶段。

## 完成定义

V0 只有在 Owner 可以完成以下路径时才可提交产品验收：

`Windows 打开东方狂想 → 选择世界 → 创建/随机人物 → 自然语言游玩 → 随时编辑角色卡/世界书/Prompt → 保存 → 关闭 → 再打开继续`

做到后停止，等待 Owner verdict。

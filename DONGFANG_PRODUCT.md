# 东方狂想｜个人 AI 文游客户端

## 当前 Owner 决策

2026-08-28，文游项目正式重启。

旧 `guilaile95/Dongfang-World-Engine` 的“从零自研持久世界模拟器 / World Engine”路线停止作为产品主体。旧仓只保留为历史、失败经验和可选零件库，不因沉没成本默认复用。

本仓 `guilaile95/SillyTavern` 成为新的产品工程底座。

## 产品定位

**东方狂想 = 一个比现有酒馆更适合 Owner 自己长期玩的个人 AI 文游客户端。**

第一优先级不是构建完整世界模拟器，而是：

> Playable First：Owner 能打开、能玩、愿意继续玩；真实游玩暴露什么问题，再解决什么问题。

## 直接复用 SillyTavern

以下成熟能力优先直接复用，不重新开发：

- Chat / Streaming
- Provider / OpenAI-compatible API
- Chat History / Save / Resume
- Character Card
- Persona
- World Info / Lorebook
- Prompt / Preset
- Edit / Regenerate / Swipe / Continue
- 现有本地数据与配置能力

这些能力不能为了“简化”而锁死。Owner 必须始终可以查看、修改、导入导出角色卡、世界书、Prompt、Persona、模型参数和世界配置。

## V0：World Mode

V0 只增加一个尽量薄的“世界模式”。

默认路径从：

`选择 Character → 手工组合 WorldInfo / Prompt → Chat`

改成：

`选择 World → 创建/随机 Player → 开始人生 → Chat`

第一版 World Package 只负责组合/引用 SillyTavern 已有资产，不创造新的角色卡、Lorebook 或 Prompt 格式：

- 世界名称
- 世界运行 Prompt
- WorldInfo / Lorebook
- Character Cards / NPC
- Persona / 玩家创建规则
- 开局内容
- 可选模型 / Preset 配置

第一阶段只需要一个真实世界跑通整条路径，优先《龙族》。内容完整度不是 V0 目标，只用于验证 World Mode。

## V0 验收

Owner 在 Windows 上能够：

`打开东方狂想 → 选择世界 → 创建/随机人物 → 直接自然语言游玩 → 随时编辑角色卡/世界书/Prompt → 保存 → 退出 → 再打开继续`

Owner 实际试玩通过之前，不进入第二阶段。

## V0 明确不做

除非 Owner 真实游玩暴露直接阻塞，否则 V0 不实现或移植：

- Fact / Claim / CharacterKnowledge
- Authority Gate / Commit Kernel
- 独立 World State DB
- Canon Compiler / 完整 Canon Database
- NPC Scheduler / always-on agent loops
- 完整后台世界模拟
- 新 Memory 系统
- 新 RAG
- 新 Prompt Engine
- 新 Character Card / Lorebook 格式
- 大规模 UI 重写
- 旧 Dongfang-World-Engine 的模块整体移植

## 开发纪律

1. Playable First：每个阶段必须直接产生 Owner 能亲手使用的结果。
2. Borrow First：SillyTavern 已经成熟的能力不重写。
3. Editable by Owner：配置资产始终可见、可改、可导入导出。
4. Real-play Driven：只解决 Owner 实际玩出来的问题。
5. Minimal Intrusion：优先薄扩展/包装，避免大改上游核心，保留跟随上游能力。
6. CI / 测试通过只能证明局部工程正确，不能替代 Owner 产品验收。
7. V0 完成后立即停止扩张并交给 Owner；下一步由真实游玩决定。

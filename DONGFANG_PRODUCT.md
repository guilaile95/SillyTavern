# 东方狂想 v1｜个人 AI 文游客户端

## Owner 决策

2026-08-30，原有文游项目冻结。

旧 `guilaile95/Dongfang-World-Engine` 不再作为产品主线，只保留为 Historical / Research / Parts Bin。只有新项目出现已验证的具体缺口，且旧实现正好解决该缺口时，才按最小范围复用。

本项目名称：**东方狂想 v1**。

## 产品定义

> **一个个人 AI 文游客户端：既能直接运行用户上传的文游 Prompt，也能把小说、设定集等原始文本自动转换成可编辑、可长期游玩的 AI 世界。**

产品不绑定任何特定 IP。题材与世界来自用户输入。

最高优先级：**Playable First**。先证明真实可玩，再根据真实游玩和真实导入暴露的问题扩张能力。

## 两条一等入口

### A. Prompt Play｜直接游玩

适用于已经可以直接发给 AI Chat 开玩的 TXT / Prompt。

路径：

`上传/粘贴 Prompt → 选择模型 → 开始 Chat → AI 按原 Prompt 主持 → 保存/恢复/编辑后继续`

关键原则：

- 不强制把现成 Prompt 先转换成内部世界模型。
- 尽量保留“直接把这份文本发给 Gemini / ChatGPT 类聊天页”时的自然体验。
- 客户端的价值是更适合长期文游：保存、恢复、Prompt 编辑、模型切换、角色卡、世界书等，而不是替 Prompt 重写玩法。

### B. World Import｜从资料生成可玩世界

适用于小说、设定集、世界观资料、人物资料等原始文本。

路径：

`上传资料 → 解析世界 → 抽取/整理人物、势力、地点、物品、规则、能力体系、历史等 → 区分原文事实与 AI 补全 → 形成可编辑 World Package → 生成可玩的主持 Prompt / 世界配置 → 创建角色 → 开始游玩`

World Import 是核心能力，必须保留。

它的职责是“把资料制作成游戏”，不是在开局前把整个宇宙完整实时模拟出来。

## World Import 最小结果

第一版至少能生成并允许 Owner 修改：

- 世界简介与基调
- 世界规则
- 主要时间/历史信息
- 地点
- 势力
- 主要人物与关系
- 关键物品/资源
- 能力/技术/超自然体系
- 重要事件
- 叙事/主持风格
- 游戏运行 Prompt
- 原文支持项与 AI 补全项的区分

不要求第一版把所有人物、所有地点、完整经济、天气、政治和后台世界全部建模。

## 直接复用 SillyTavern

优先直接复用成熟能力，不重新开发：

- Chat / Streaming
- Provider / OpenAI-compatible API
- Chat History / Save / Resume
- Character Card
- Persona
- World Info / Lorebook
- Prompt / Preset
- Edit / Regenerate / Swipe / Continue
- 现有本地数据与配置能力

Owner 必须始终能够查看、修改、导入导出：

- 原始文游 Prompt
- Character Card
- Persona
- WorldInfo / Lorebook
- Prompt / Preset
- World Package / 导入生成结果
- 模型与生成参数

不要为了“简化”把成熟资产锁成开发者专用内部格式。

## 第一阶段验收

必须证明两条真实用户路径。

### 验收 1：Prompt Play

拿一份现成可玩的文游 TXT，在同一模型下：

`上传 → 开始 → 创角/剧情正常进行 → 连续游玩 → 保存 → 关闭 → 恢复继续`

核心游玩体验不应明显劣于把同一文本直接发送给普通 AI Chat 页面。

### 验收 2：World Import

拿一份小说/设定资料：

`上传 → 自动生成可编辑世界包 → 检查主要人物/势力/地点/核心规则 → 生成可玩主持配置 → 创建角色 → 开始游玩`

要求主要世界信息没有明显错位，并清楚区分“原文支持”和“AI 补全”。

这两条链路没有成立以前，不进入高级世界模拟阶段。

## 当前明确不做

除非真实试玩或真实导入暴露直接阻塞，否则不主动建设或移植：

- 完整 World Engine / 全世界实时模拟
- Fact / Claim / CharacterKnowledge 全套 Authority 架构
- 独立 Canon Database / 完整知识图谱
- always-on NPC agents / 通用 Scheduler
- 新 Memory / 新 RAG 基础设施
- 大规模 UI 重写
- 旧 `Dongfang-World-Engine` 整体模块迁移

“以后可能有用”不构成实施理由。

## 开发纪律

1. **Playable First**：每阶段必须产生 Owner 能亲手使用的结果。
2. **Borrow First**：先确认 SillyTavern 已有实现，再决定新增。
3. **Two-path Product**：Prompt Play 和 World Import 都是正式产品能力，不能把其中一个降成临时脚本。
4. **Editable by Owner**：生成资产始终可见、可改、可导入导出。
5. **Real-play / Real-import Driven**：只解决真实使用暴露的问题。
6. **Minimal Intrusion**：优先薄扩展/包装，避免无关重构，尽量保留跟随上游能力。
7. CI / 自动测试只能证明局部工程正确，不能替代 Owner 产品验收。
8. 第一阶段两条闭环跑通后停止扩张，等待 Owner verdict。

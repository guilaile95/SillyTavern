# 东方狂想 v1｜Agent 接管规则

## 当前工程入口

- 产品主仓：`guilaile95/SillyTavern`
- 当前产品重置分支：`dongfang/v1-product-reset`
- 上游基线：`release`
- 产品规格：`DONGFANG_PRODUCT.md`
- 旧 `guilaile95/Dongfang-World-Engine`：Frozen / Historical / Research / Parts Bin，不是当前产品主线。

## 产品 North Star

**东方狂想 v1 = 一个个人 AI 文游客户端：既能直接运行用户上传的文游 Prompt，也能把小说、设定集等原始文本自动转换成可编辑、可长期游玩的 AI 世界。**

产品不绑定特定 IP。

## 两条一等产品路径

### Prompt Play

`上传/粘贴现成文游 Prompt → 选择模型 → 开始 Chat → 保存/恢复/编辑继续`

不得为了架构统一，强制先把现成 Prompt 转换成内部 World Model。

### World Import

`上传小说/设定资料 → 抽取世界信息 → 区分原文事实与 AI 补全 → 可编辑 World Package → 生成主持 Prompt/世界配置 → 创建角色 → 开始游玩`

World Import 必须保留，但第一版只做到足以支持真实游玩的最小世界结构，不预先建设完整宇宙模拟器。

## 第一阶段顺序

1. 先审查 SillyTavern 现有能力，明确哪些可以直接复用。
2. 先跑通 Prompt Play 最小闭环，目标体验至少不明显劣于同模型普通 AI Chat 直接贴 Prompt。
3. 再跑通 World Import 最小闭环，使用真实小说/设定资料验证抽取与生成结果。
4. 两条闭环都交给 Owner 真实使用后，再根据首个真实阻塞决定下一轮。

这里的“先后”是交付顺序，不代表 World Import 是可删除的第二阶段功能。

## 必须复用/保持可编辑

优先复用 SillyTavern 已有 Chat、Streaming、Provider、History、Save/Resume、Character Card、Persona、WorldInfo/Lorebook、Prompt/Preset、Edit/Regenerate/Swipe/Continue 等成熟能力。

Owner 必须始终能够查看、修改、导入导出原始 Prompt、角色卡、Persona、世界书、Preset、World Package 和模型配置。

## 当前禁止范围

没有真实试玩或真实导入证据，不得主动引入或移植：

- 完整 World Engine
- Fact / Claim / CharacterKnowledge 全套 Authority
- 完整 Canon Database / 知识图谱
- 通用 Scheduler / always-on NPC agents
- 新 Memory / 新 RAG 基础设施
- 大规模 UI 重写
- `Dongfang-World-Engine` 整体模块

旧项目代码只能在新项目已经出现具体问题、旧实现确实能解决该问题时，按最小范围复用。

## 开发纪律

- Playable First；先交付可玩的真实路径。
- Borrow First；先检查现有实现和成熟原生能力。
- 一个工作包只解决当前最高价值的一个明确问题，可修改完成该问题所需的多个文件。
- 不为了“更完整、更优雅、未来可能扩展”扩张范围。
- 测试服务于本次变化和关键回归，不为覆盖率制造工作。
- 自动测试、CI、开发 AI 自测不能替代 Owner 真实试玩/真实导入。
- 不自动合并重要 PR，不部署生产，不做不可逆外部操作。

## 第一阶段完成定义

只有下面两条都成立，才可以请求 Owner 进行阶段验收：

1. **Prompt Play**：真实文游 TXT 可直接开玩、连续对话、保存恢复、编辑后继续，核心体验不明显劣于同模型普通 AI Chat。
2. **World Import**：真实小说/设定资料可生成可编辑世界包，主要人物/势力/地点/核心规则没有明显错位，原文支持与 AI 补全可区分，并能据此直接开玩。

达到后停止扩张，等待 Owner verdict。

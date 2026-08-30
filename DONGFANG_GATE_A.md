# 东方狂想 v1｜Gate A — Prompt Play 交付说明

分支：`dongfang/gate-a-prompt-play`（stacked on `dongfang/v1-product-reset` / PR #2）
状态：开发完成 + 工程验证通过，等待 Owner 真实试玩验收。

## 一、原生能力审查结论

Gate A 目标路径：`上传/粘贴文游 Prompt → 选择模型 → 开始游戏 → 多轮游玩 → 保存 → 退出 → 恢复继续`。

逐项审查 SillyTavern 原生能力后确认：**除一项外全部原生覆盖，零代码可用**。

| Gate A 要求 | 原生能力 | 结论 |
|---|---|---|
| 选择模型 / Provider | API 连接面板（Chat Completion / Text Completion / 各家 API） | 直接复用 |
| 开始游戏 + 多轮自然语言游玩 | Chat / Streaming / Regenerate / Swipe / Continue | 直接复用 |
| 保存 | 每条消息实时写入 `data/default-user/chats/<角色>/`（jsonl） | 直接复用 |
| 退出 → 恢复继续 | 重启后点击角色即恢复最近一次聊天 | 直接复用 |
| Prompt / Persona / 角色卡 / WorldInfo / Provider 可编辑 | 全部字段 UI 可查看、可修改、可导入导出 | 直接复用 |
| 粘贴 Prompt 开玩 | 「创建角色」面板 → Prompt 粘入 system_prompt 字段（界面原生暴露，作用为替换该角色默认 Main Prompt） | 直接复用 |
| **.txt / .md 文件直接导入** | 原生导入仅支持 json / png / yaml / yml / charx / byaf | **唯一缺口 → 本次实现** |

## 二、本次修改（最小侵入，3 个文件）

1. `src/endpoints/characters.js`
   - 新增 `importFromTxt()`：读取 UTF-8 文本原样存入角色卡 `data.system_prompt`；角色名取文本首个非空行（剥除 Markdown `#` 前缀，回退文件名，上限 100 字）；`creator_notes` 记录来源文件名；`first_mes` 留空；空文件拒绝（HTTP 400）。
   - `/api/characters/import` 的格式表注册 `txt` / `md` → `importFromTxt`。
2. `public/script.js`
   - `importCharacter()` 扩展名白名单加 `txt` / `md`（文件选择按钮与窗口拖拽共用此函数）。
   - `processDroppedFiles()` 的拖拽扩展名白名单加 `txt` / `md`。
3. `public/index.html`
   - 角色导入文件选择器 `accept` 增加 `.txt, .md`。

### 设计理由：Prompt 原样直达模型

- 文游 Prompt 全文存入角色卡 `system_prompt` 字段：Chat Completion 模式下该字段**替换默认 Main Prompt**（默认仅一句 "Write {{char}}'s next reply in a fictional chat..." RP 框架），因此模型收到的主指令与"直接把这份文本发给普通 AI Chat"等价，不混入 RP 腔默认指令。
- 导入器不做任何改写、包装、摘要、分块；Markdown 当纯文本。
- 不自动生成开场白（不产生任何模型调用）：进入聊天后由 Owner 发送"开始"触发主持，保持 Prompt 规则主导。
- `system_prompt` 字段在角色编辑面板（Advanced Definitions）原生可见可编辑，符合 Editable by Owner。

## 三、工程验证（已完成，未产生任何模型调用）

- `eslint` 对三个改动文件通过；`node --check` 通过。
- 本地启动服务（`node server.js`），通过 API 完成真实导入链路测试：
  - 导入《凡人修仙人生模拟器》TXT → 返回 `{"file_name":"凡人修仙人生模拟器"}`（角色名自动取自文本首行）；
  - 解析生成的 PNG 角色卡：`spec=chara_card_v2 2.0`，`system_prompt` 18290 字符与原文逐字一致（首尾核对），`first_mes=""`，`description=""`，`creator_notes="Imported from 修仙世界 .txt"`；
  - `.md` 导入成功（标题行 `# 测试世界` → 角色名"测试世界"）；
  - 空文件导入被拒绝（HTTP 400）；
  - 重名导入自动去重、删除角色 API 均正常。
- 验证过程中发现并修复一处缺陷：`creator_notes` 最初误用 multer 临时文件名，改为 `request.file.originalname`。

## 四、Owner 验收步骤（Gate A 产品 Gate）

1. 在 `E:/AI Projects/Dongfang-Rhapsody/SillyTavern` 运行 `node server.js`，浏览器打开 `http://127.0.0.1:8000/`。
2. API 连接面板配置你已有的 Provider / 模型（沿用你自己的配置；我未接触任何 Key）。
3. 角色面板 → 导入角色 → 选择《凡人修仙人生模拟器》TXT（样本在 `C:/Users/DINOL/Downloads/修仙世界 .txt`）。
4. 点击导入的"凡人修仙人生模拟器"角色 → 开始新聊天 → 发送"开始"（或任意开场指令）。
5. 按验收标准真实游玩：多轮自由交互、Prompt 规则持续有效、编辑 Prompt/Persona/配置后继续、保存 → 关闭 → 重开 → 恢复同一场游戏。
6. 判定标准：同模型、同 Prompt 下，体验不明显劣于直接发给 Gemini/ChatGPT 普通 Chat。

## 五、边界声明

- 未做：World Import（Gate B）、龙族内容恢复、UI 改版、Memory/RAG、任何旧引擎迁移。
- 未接触：API Key、付费调用（全流程无模型请求）；`data/` 与龙族 WIP 备份不进 Git。
- 《龙族》5 个未提交文件已备份至 `E:/AI Projects/Dongfang-Rhapsody/backup/longzu-wip-20260830/` 并 stash 保存现场，未进入 v1。

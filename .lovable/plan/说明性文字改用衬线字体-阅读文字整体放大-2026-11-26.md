# 说明性文字改用衬线字体 + 阅读文字整体放大

## 目标
1. 所有说明性/阅读性文字（小字、副标题、分析正文）改为衬线字体，提升可读性。
   - 例：Workbench「A · Job Profile」下的「把一份 JD 变成一张能力地图」、Key Points「这个岗位最看重的三项能力」、各维度 Analysis / Evidence 正文、Match / Compare / Delivery 的说明与正文。
2. 保留手写体的位置：首页「work find YOU」标题图、页面大标题、栏目英文标题（如 A · Job Profile）、按钮与状态标记等品牌元素。
3. 所有阅读文字放大 1–2 号，原有大小层级关系保持不变（例：10px→12px、11px→13px、14px→16px；30px 等大标题不变）。

## 适用页面
首页说明文字、Workbench（岗位/候选人画像）、Match、Compare、Delivery、Snapshot、扩展连接页。

## 技术说明
- 新增衬线字体 token：英文 Source Serif 4 / 中文 Noto Serif SC，回退 Georgia, serif。同步更新 `design-tokens.json`、`src/styles/tokens.ts`、`swiss.css` 变量（按 AGENTS.md 三处同步规则）。
- 取消 `swiss.css` 中 `body * { font-family: var(--hand) !important }` 的全局强制，改为：默认正文 = 衬线；标题/按钮/标记类 = 手写体。
- 字号 token 整体上调（caption 10→12、small 11→13、body 14→16），逐页检查硬编码 px 字号同步上调。
- 打印/PDF 导出样式同步使用衬线字体。
- 更新项目记忆：阅读文字用衬线体、手写体仅用于品牌元素。

## 验证
Playwright 截图检查各页明暗模式与手机宽度，确认无文字溢出、层级清晰。

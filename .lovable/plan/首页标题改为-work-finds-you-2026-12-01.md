# 首页标题改为「Work finds YOU」

## 要做的
- 以首页现有手写字母（尤其是同一单词里的 f、i、n、d）为风格参考，用 Gemini 2.5 图像模型生成一个小写字母「s」：同样的黑色手绘笔触、粗细、透明背景、大小和基线与「d」一致。
- 把「s」接在「find」后面，标题变为「Work finds YOU」，其余字母、日期、花朵、START 按钮位置不变。
- 新字母同样支持鼠标悬停左右摇摆，和其他字母一致。
- 生成后先截图对比，若笔触或大小不协调就重新生成/调整，直到与原字母看起来是同一套。

## 技术细节
- 参考图：src/assets/home/l4–l7（f i n d），以 imagegen--edit_image 传入参考生成，模型使用 Gemini 2.5 Flash Image。
- 去背、裁切到与现有字母相同的留白规则，上传为 src/assets/home/l11.png.asset.json。
- src/pages/Home.tsx：WORDS 第二组追加 { a: l11, c: "s" }，h1 aria-label 改为 "Work finds YOU"。
- Playwright 截图首页（明/暗、桌面与手机宽度）检查是否换行或溢出，必要时微调 home.css 字母间距。

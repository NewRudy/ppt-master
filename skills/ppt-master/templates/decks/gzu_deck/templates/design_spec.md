---
deck_id: gzu_deck
kind: deck
category: brand
summary: 贵州大学科研汇报（研究计划、开题报告、进展汇报、结题答辩与学术交流），用于向导师、评审专家与答辩委员会讲解研究工作并推进评审结论；采用贵大红与白色线框的校园学术视觉。
keywords: [贵州大学, 科研汇报, 开题答辩, 学术汇报, 红色校色]
primary_color: "#A0040B"
canvas_format: ppt169
canvas_width: 1280
canvas_height: 720
canvas_viewbox: "0 0 1280 720"
source_canvas_width: 960
source_canvas_height: 540
source_viewbox: "0 0 960 540"
replication_mode: fidelity
native_structure_mode: structured
page_count: 6
---

# 贵州大学科研汇报模板 — Design Specification

## I. Template Overview

| Application context | Definition |
| --- | --- |
| Recurring presentation family | 研究计划/开题报告、课题进展汇报、结题答辩、学术交流与来访汇报等贵州大学科研场景 |
| Intended audiences and outcomes | 面向导师、评审专家、答辩委员会与合作同行；帮助受众理解研究思路与基础、建立学术信任，并推进评审结论或合作下一步 |
| Delivery and reading assumptions | 以现场投喂讲解为主，兼顾会后独立阅读；深红页面承载结构与节奏，白底内容页承载证据与细节 |
| Representative narrative/page roles | 当前原型覆盖封面、目录、章节、开放内容、带小标题内容与结束致谢；具体选页、重复、顺序与内容处理由当前项目的 Strategist 根据材料决定 |

- 视觉以贵大红（#A0040B）、白色圆角描边框、红白交界缺口圆点与封面学士帽水印为识别核心，传达校园学术的庄重与秩序感。
- 结构上分为两个可复用 Master 家族：GZU Red 服务封面、目录、章节与结束页，GZU Light 服务白底正文页；按深浅视觉体系分工，不是按单个 Layout 拆分出的重复 Master。
- 源模板的深红背景、白框、圆点、条带全部以原生形状重绘（导出后完全可编辑）；仅校徽保留官方位图。

## II. Color Scheme

| Role | Color | Application |
| --- | --- | --- |
| GZU red（主色） | #A0040B | 深色页面基色、目录编号、上下条带、点缀方块（承自源模板直接采样） |
| White | #FFFFFF | 白区背景、描边框、分隔线、深色页面文字与 Light Master 背景 |
| Accent gold | #EEB54B | 内容页可用的暖金点缀（承自源，原型固定元素未使用） |
| Text dark | #000000 | 白底页面标题与正文 |
| Text gray | #333333 | 封面日期等白底次级文字 |
| Page gray | #999999 | 页码与内容槽占位提示 |
| Avatar gray | #D8D6D7 | 封面汇报人头像底色 |

## III. Typography

| Role | Font stack | Size | Application |
| --- | --- | --- | --- |
| 全部文字（中文与西文统一） | `Microsoft YaHei, SimHei, sans-serif` | — | 标题、正文、目录项、编号、英文标签、页码（Windows 微软雅黑，源模板同款） |

模板全栈统一使用微软雅黑：西文与数字由微软雅黑自带的拉丁字形渲染，不引入第二西文字体，保证导出 PPTX 后 latin / ea 字体槽位一致。仅使用常见系统字体，不依赖额外字体安装。

审定字号（槽位 carrier）：封面主标题 64px(48pt)、结束致谢/结束副题 80px(60pt)、章节标题 48px(36pt)、章节编号与 PART 标签 64px(48pt)、页标题 36px(27pt)、小标题 28px(21pt)、封面副标题 28px(21pt)、封面汇报人 28px(21pt)、封面日期 20px(15pt)、目录大字 72px(54pt)、幽灵 CONTENTS 68px(51pt)、目录条目 32px(24pt)、目录编号 44px(33pt)、内容槽 24px(18pt)、页码 16px(12pt)。

## IV. Signature Design Elements

- **白色圆角描边框**：深红页面的统一外框（x=25, y=30, 宽 1230，描边 2.5，圆角 12），目录/章节页红区较矮（框高随之变化）。
- **红白交界缺口圆点**：白芯红环圆点（白芯 r=11、红环描边 5）骑在红白分界线上，是全套模板的识别记号。
- **深红页三段式**：封面/结束页红区到 y=540，其下白色横带（540–700）与底部红条（700–720）；目录红区到 y=232、章节红区到 y=336，其下为白区与底部红条。
- **学士帽水印**：封面/结束页红区中央的白 8% 透明度学士帽（菱形台帽 + 倒梯形帽冠 + 流苏竖线 + 线穗圆球），全部为原生形状。
- **内容页条带**：GZU Light Master 上下各一条 20px 贵大红条带（y=0–20、700–720），无页眉饰件，页脚仅保留居中灰色小页码。
- **章节页语法**：红区居中 PART 标签 + 章节编号（白 64px，编号下有白色短线），白区居中黑色章节标题。
- **目录语法**：红区大字「目录」叠 10% 白幽灵 CONTENTS，白区 2×2 编号条目（红色 44px 编号 + 黑色 32px 标题）。
- **结束页语法**：顶部居中校徽，红区两行居中大字致谢与副题（承源同字号层级）。
- 通用正文 carrier 从 slot bounds 左上角开始、左对齐换行；封面、章节、目录、结束页以及编号/页码属于短焦点内容，允许在完整 bounds 内居中。

## V. Page Roster

| File | Master | Layout key | PowerPoint picker name | Visual character | Reusable slots |
| --- | --- | --- | --- | --- | --- |
| `01_cover.svg` | GZU Red | cover | Cover | 深红全幅 + 白框 + 学士帽水印 + 顶部居中校徽，中央主标题/副标题，白带汇报人与日期 | 主标题、副标题、汇报人、日期 |
| `02_toc.svg` | GZU Red | agenda | Agenda | 红区「目录」+ 幽灵 CONTENTS，白区 2×2 红色编号条目 | 四条目录项标题（每条 ≤9/≤13 字） |
| `03_section.svg` | GZU Red | section | Section Header | 红区 PART + 编号 + 白色短线，白区居中章节标题 | 章节号（≤4 字符）、章节标题（≤13 字） |
| `04_content.svg` | GZU Light | content | Title and Content | 白底 + 上下红条带，页标题 + 开放内容面板 + 页码 | 页面标题、内容对象、页码 |
| `04b_content_sub.svg` | GZU Light | content_sub | Title Subtitle and Content | 同上条带，标题下红色小方块 + 小标题行 | 页面标题、小标题、内容对象、页码 |
| `05_ending.svg` | GZU Red | ending | Closing | 深红全幅 + 白框 + 学士帽水印 + 顶部居中校徽，两行居中大字致谢 | 感谢标题（≤9 字）、致谢副题（≤12 字） |

## VI. Assets

| File | Intended usage |
| --- | --- |
| `logo_gzu.png` | 贵州大学官方校徽横标（圆形徽志 + 书法「贵州大学」+ GUIZHOU UNIVERSITY），封面与结束页顶部居中 |

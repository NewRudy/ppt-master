---
deck_id: gyec_deck
kind: deck
category: brand
summary: 中国电建·贵阳勘测设计研究院（数智工程院）技术方案、成果与业务汇报，用于向评审领导、业主客户与行业同行讲解方案并推进评审或合作；采用电建蓝与工程线稿的品牌视觉。
keywords: [中国电建, 贵阳院, 数智工程院, 技术汇报, 工程数字化]
primary_color: "#1A79D5"
canvas_format: ppt169
canvas_width: 1280
canvas_height: 720
canvas_viewbox: "0 0 1280 720"
source_canvas_width: 1280
source_canvas_height: 720
source_viewbox: "0 0 1280 720"
replication_mode: fidelity
native_structure_mode: structured
page_count: 6
placeholders:
  05_ending: ["{{THANK_YOU}}", "{{ENDING_SUBTITLE}}"]
---

# 中国电建·贵阳院 数智工程院汇报模板 — Design Specification

## I. Template Overview

| Application context | Definition |
| --- | --- |
| Recurring presentation family | 技术方案汇报、成果汇报、业务交流、评审汇报与来访接待 |
| Intended audiences and outcomes | 面向评审领导、业主客户、合作伙伴与行业同行；帮助受众理解方案与成果、建立专业信任，并推进评审结论或合作下一步 |
| Delivery and reading assumptions | 以现场投喂讲解为主，兼顾会后独立阅读；深色页面承载章节节奏，白底内容页承载证据与细节 |
| Representative narrative/page roles | 当前原型覆盖封面、目录、章节、开放内容、带小标题内容与结束页；具体选页、重复、顺序与内容处理由当前项目的 Strategist 根据材料决定 |

- 视觉以电建亮蓝、彩色渐变细线、PowerChina 菱形标识与蓝色工程线稿背景（楼宇/风机/光伏）为识别核心，传达工程与数字化气质。
- 结构上分为两个可复用 Master 家族：GYEC Dark 服务封面、目录、章节与结束页，GYEC Light 服务白底正文页；按深浅视觉体系分工，不是按单个 Layout 拆分出的重复 Master。
- 源模板的左上科技角标在正文 Master 上以简化的括线 + 金色圆点重绘，保留识别特征的同时保证导出后全部为可编辑原生形状。

## II. Color Scheme

| Role | Color | Application |
| --- | --- | --- |
| GYEC blue（主色） | #1A79D5 | 深色页面基色、目录编号、强调与结构线 |
| Deep blue | #2E75B6 | 内容页标题、深蓝文字 |
| Mid blue | #5B9BD5 | 辅助强调、次级结构线 |
| Light blue | #9DC3E6 | 装饰线、次级点缀 |
| Accent gold | #FFC000 | 章节标题、角标圆点、高亮点缀 |
| Cover peach | #F8CBAD | 封面主标题（承自源模板封面用色） |
| Text dark | #333333 | 白底页面正文 |
| Gray | #AFABAB | 页码、弱化信息 |
| Chip gray | #D9D9D9 | 页脚页码框描边 |
| White | #FFFFFF | 深色页面文字与 Light Master 背景 |

## III. Typography

| Role | Font stack | Application |
| --- | --- | --- |
| 全部文字（中文与西文统一） | `Microsoft YaHei, SimHei, sans-serif` | 标题、正文、目录项、编号、英文标签、页码与联系信息（Windows 微软雅黑，源模板同款） |

模板全栈统一使用微软雅黑：西文与数字由微软雅黑自带的拉丁字形渲染，不引入第二西文字体，保证导出 PPTX 后 latin / ea 字体槽位一致，用户输入的任何文字都落在微软雅黑上。仅使用常见系统字体，不依赖额外字体安装。

## IV. Signature Design Elements

- **彩色渐变细线**：源模板签名元素（蓝→青→橙→红全宽细线，`gradient_strip.png`），Light Master 固定于页眉下方 y=80，全宽 1280×5。
- **页眉系统（Light Master）**：左上蓝色括线角标 + 金色圆点，右上公司 logo 横幅（`logo_banner.png`），页眉下渐变细线；页脚仅保留居中灰色小页码，不加边框饰件。
- **深色页面**：GYEC Dark Master 以 #1A79D5 为基色，各 Layout 分别承载全幅品牌背景图（封面 `bg_cover.jpeg`、目录/章节 `bg_section.jpeg`、结束页 `bg_ending.jpeg`——蓝色工程线稿：楼宇、风机、光伏）。
- **章节页语法**：左下 10% 透明度巨型编号压底，右上白色英文 PART 标签，中部金色章节标题；左下角保留 "Guikan Digital®" 小字品牌行。
- **目录语法**：左侧固定「目录 / CONTENTS」竖排标识区，右侧 4 条编号条目（金色 Arial 编号 + 白色标题 + 白色 25% 分隔线）。
- **结束页语法**：PowerChina 菱形标识居中在上，感谢语与副标题居中；公司地址 / 电话 / 传真 / 邮编为固定品牌信息（非占位符），与「中国电建 贵阳院」二维码（`qr_gyec.jpeg`）一同居中排布。
- 通用正文 carrier 从 slot bounds 左上角开始、左对齐换行；封面、章节、目录、结束页以及编号/页码属于短焦点内容，允许在完整 bounds 内居中。

## V. Page Roster

| File | Master | Layout key | PowerPoint picker name | Visual character | Reusable slots |
| --- | --- | --- | --- | --- | --- |
| `01_cover.svg` | GYEC Dark | cover | Cover | 全幅品牌封面背景（白顶部 + 蓝色工程影像），左侧桃橙主标题，左下角单位与日期成组 | 主标题、副标题、单位、日期 |
| `02_toc.svg` | GYEC Dark | agenda | Agenda | 蓝色线稿背景，左「目录/CONTENTS」标识，右 4 条金色编号条目 | 四条目录项标题 |
| `03_section.svg` | GYEC Dark | section | Section Header | 蓝色线稿背景，巨型半透明编号 + 金色章节标题 + 英文 PART 标签 | 章节号、章节标题、英文标签 |
| `04_content.svg` | GYEC Light | content | Title and Content | 白底、角标页眉 + logo + 渐变细线，开放内容面板 | 页面标题、内容对象、页码 |
| `04b_content_sub.svg` | GYEC Light | content_sub | Title Subtitle and Content | 同上页眉，标题下增加金色方块小标题行 | 页面标题、小标题、内容对象、页码 |
| `05_ending.svg` | GYEC Dark | ending | Closing | 蓝色线稿背景，居中菱形标识 + 感谢语，固定联系方式与二维码 | 感谢标题、副标题 |

## VI. Assets

| File | Intended usage |
| --- | --- |
| `logo_banner.png` | Light Master 页眉右上公司标识（中国电建·贵阳勘测设计研究院有限公司） |
| `powerchina_diamond.png` | 结束页居中主标识（PowerChina 菱形） |
| `qr_gyec.jpeg` | 结束页「中国电建 贵阳院」二维码 |
| `gradient_strip.png` | Light Master 页眉下彩色渐变细线（签名元素） |
| `bg_cover.jpeg` | 封面全幅背景（含 baked logo、口号「责任、务实、创新、进取」与蓝色工程影像） |
| `bg_section.jpeg` | 目录页与章节页全幅背景（蓝色工程线稿） |
| `bg_ending.jpeg` | 结束页全幅背景（蓝色工程线稿，楼宇/风机/光伏） |

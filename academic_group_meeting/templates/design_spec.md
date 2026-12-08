---
deck_id: academic_group_meeting
kind: deck
display_name: Academic Group Meeting
display_name_zh: 简约学术组会
category: scenario
summary: 科大蓝学术组会与论文精读模板：固定页框与配色，正文和表达自由，排版与文字都尽量像人做的。
keywords: [学术, 组会, 论文精读, 研究进展, 答辩]
primary_color: "#004098"
canvas_format: ppt169
canvas_width: 1280
canvas_height: 720
canvas_viewbox: "0 0 1280 720"
replication_mode: standard
native_structure_mode: structured
page_count: 12
---

# 简约学术组会

## I. Template Overview

用于论文精读、组会汇报、研究进展和答辩。**只固定配色、字体、校徽和正文页框；章节数、页数、讲法顺序和正文怎么排都按研究内容自己定**，不合手时直接从 `04f_content_free.svg` 开始。

## II. Color Scheme

- 主色 `#004098`（科大蓝）：标题带、当前导航、封面/侧栏色带、页脚左区、强调线。
- 底色 `#FFFFFF`；正文 `#1A2B3C`；次要文字 `#5C6F84`；未选中导航 `#4A627D`。
- 浅底 `#F4F7FB`（细框 `#DCE5F0`，只给图区、公式带或小块结论打底）；页脚右区 `#DFEAF6`；细线 `#D4DFEC`。
- 可选强调 `#B84A27`：只在图或表里标一个关键差异或反例，不拿来装饰。

## III. Typography

字体统一 `Microsoft YaHei, PingFang SC, sans-serif`（Windows 微软雅黑，macOS 苹方，Linux 用 Noto Sans CJK SC）。
字号（px）：封面/尾页标题 `48` 粗体（副标题 `26`）；目录/章节/总结标题 `44` 粗体；正文标题 `34` 粗体；栏标题 `26–28` 粗体；正文 `24–25`（行距 1.45–1.55）；图注/表格/文献 `19–22`；导航 `19`；页脚 `17`。

## IV. Signature Design Elements

**固定页框（正文 `04*` 统一沿用）**
- 画布 `1280 × 720`，正文区 `x=48..1232, y=120..672`，和标题 `x=48` 左对齐。
- 顶部导航 `y=0..30`：全宽按实际章节数等分（通常 3–6 段，不用硬凑 4 段）；当前章 `#004098` 底白字加粗，其余白底 `#4A627D`。
- 标题带 `y=30..98`：`#004098` 底，左标题、右白底圆衬校徽。
- 双区页脚 `y=692..720`：`x=640` 分界；左 `#004098` 白字显示单位「大数据分析与应用安徽省重点实验室 · 认知智能全国重点实验室」（可按实际单位在母版修改）；右 `#DFEAF6` 蓝字右对齐本页出处和页码。

**排版与文字原则（像人做的组会，不像 AI 生成）**
- **版面**：靠对齐、留白、字重和 `1px` 细线分清主次；别把每条文字都装进圆角卡片、彩色色块、阴影或渐变里，不加装饰图标、Emoji 和彩虹标签。浅底 `#F4F7FB` 保持锐角或 `≤2px` 微圆角；数据优先三线表或高清原图（保留比例、坐标轴与图例）；公式或关键结论可用左 `4–5px` 蓝线 + 浅底的 Beamer 样式。
- **文字**：用组会口头讲论文的平实语气，直说现象、改动、数字和局限。少用套话和空词（如「核心瓶颈」「赋能」「闭环」「显式区分」「机制拆解」「稳定超越」「综上所述」），不硬凑对仗标题或三段式排比，也不把图里已经画明白的东西再逐句复述。一页只讲一件事，留白比塞满好看。

## V. Page Roster

12 页共用母版 `academic`（简约学术 · 深蓝），按需要选用、重复或跳过：

| File | Layout | 参考用途 |
| --- | --- | --- |
| `01_cover.svg` | 封面 | 校名 + 深蓝标题带 + 汇报人与日期 |
| `02_toc.svg` | 目录 | 左蓝栏 + 右编号细线目录（条目数随章节改） |
| `03_chapter.svg` | 章节过渡 | 浅蓝章节号、本节问题 + 底部深蓝标题带 |
| `04a_content_figure.svg` | 左文右图 | 左边讲要点，右边放主图和图注 |
| `04b_content_wide.svg` | 上图下文 | 宽幅架构图或大图 + 底部结论条 |
| `04c_content_compare.svg` | 双栏对照 | 左右两栏对比方法、观点或双图 |
| `04d_content_results.svg` | 实验与结果 | 左三线表或主图 + 右侧指标和结论 |
| `04e_content_method.svg` | 公式与机制 | 上方公式/定理带 + 下方两栏解释 |
| `04f_content_free.svg` | 自由内容 | 只有固定页框，中间完全自己排 |
| `05_summary.svg` | 总结 | 左蓝栏 + 右侧结论、局限和想法 |
| `06_references.svg` | 参考文献 | 宽文献区 + 右侧竖排标题 |
| `07_ending.svg` | 致谢与讨论 | 校名 + 对称深蓝致谢带与联系信息 |

## VI. Assets

`images/ustc-emblem.png`（校徽）用于目录、章节、正文、总结、文献页；`images/ustc-wordmark.png`（校名）用于封面与尾页。保持原始比例和颜色。

## VII. Placeholder Overrides

占位符以各 SVG 为准。`{{SOURCE}}` 填本页论文出处、图号或短链接（可留空）；`{{PAGE_NUM}}` 写 `当前页/总页数`（含封面与尾页）；`{{NAV_1..N}}` 按实际章节改名并切换高亮；参考文献页 `{{PAGE_TITLE}}` 按「参/考/文/献」四行竖排。

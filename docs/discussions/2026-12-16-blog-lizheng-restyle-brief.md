# 咨询：把 Hugo Stack 博客改版成 lizheng.ai 视觉风格，请评审我的改版方案设计

## 项目背景

个人博客「点点马的逍遥港」，Hugo v0.172 + Stack 主题，中文站（hasCJKLanguage）。作者身份：物理学博士/教授转 AI 教育，博客内容以散文、教育随笔、读书笔记为主。

- 写作流：`content-org/*.org` → Emacs ox-hugo 导出 → `content/post/*.md` → Hugo 构建。此流程不可改动
- 主题机制：用户自建 theme-select 切换脚本，`theme-profiles/<name>/{config.toml, layouts/}` 复制到根目录。现有两套 profile：dark-blue（深蓝极简）、study（温暖书房，当前激活，custom.scss 约 1300 行 + main.css 1100 行）
- themes/stack 是符号链接到共享目录，layout 覆盖放项目根 layouts/（已有 home/single/list/baseof/archives/gzh/404 完整覆盖）
- 已有功能要保留：KaTeX 公式、代码高亮、TOC、阅读时间/字数、RSS、搜索页、归档、标签/分类、公众号页、打赏二维码
- 部署：ddsteed.github.io（GitHub Pages），国内访客为主，需考虑加载速度

## 目标风格：lizheng.ai 设计 token（已从其 CSS 提取）

配色（森林绿 × 米纸书卷风）：
- 背景 `#fbf9f5` 米纸白；卡片 `#fefdfc`；墨色文字 `#17151d`；次级文字 `#4b4238`（暖灰褐）
- 主色森林绿 `#238343`（primary/link `#007a3a`）；深绿块 `#0f3d23`/`#082e27`（hero/分区底）；浅绿 `#e8efe5`、薄荷 `#8fd4a4`
- 边线 `#ede7da`/`#e2ddd1`/`#c8cabc`；象牙 `#f8f5ee`；沙 `#efe9dc`

字体：中文 Noto Serif SC（宋体衬线）+ 英文 Source Serif 4 + 无衬线 Geist（UI/导航）+ 数字专用字体。眉题风格：小字号大写字距 .04-.16em（如「THE STORY」）

排版特征：圆角仅 2-4px；几乎无投影，用 1px 细边线和 inset 线；分区间用深绿底米字大块交替；简历式条目排版（左词条右说明+细分隔线）；整体气质=克制、学术、纸质出版物感

其首页结构：深绿夜色城市插画 hero（米色大标题）→ 米纸内容区（自我介绍简历式）→ 深绿大字宣言区 → 卡片墙 → 各分区交替

## 我方博客页面清单

首页（文章列表）、文章页 single、归档、标签/分类列表、关于、公众号、搜索、404。布局形态：Stack 经典是左侧边栏+右主栏；当前 study 覆盖后仍保留侧边栏结构

## 问题（请逐条给意见）

1. **布局映射**：lizheng.ai 是单页滚动个人主页，博客是"列表+文章"多页结构。首页我倾向：顶部窄 hero 带（深绿渐变底+站名+一句话 bio，不用城市插画——无素材且博客主角是文章），下方直接接米纸底文章列表（lizheng 式排版：眉题「RECENT POSTS」+衬线标题+日期）。文章页：单列窄栏（约 42rem）米纸底衬线正文。侧边栏（Stack 结构）整个放弃改为顶部导航。这个映射方向对吗？有无更好的处理？

2. **主题底座**：(A) 保留 Stack 主题 + 新增第三套 theme-profile 重写 layouts/assets（沿 study 先例，机制成熟，KaTeX/搜索/RSS 等功能白拿，org 流程零影响）；(B) 脱离 Stack 用 Hugo 空白模板自制（自由度最高但全部功能重造）。我倾向 A。你是否同意？A 方案下有什么坑（如 Stack 的 SCSS 变量体系与新设计系统冲突）？

3. **字体托管**：Noto Serif SC 全量 5-8MB。国内访客为主、部署在 GitHub Pages。(a) 本地子集化托管（需工具链，一劳永逸）；(b) Google Fonts CDN unicode-range 分片（国内可达性差）；(c) 系统字体栈（Songti SC/STSong/SimSun 回退，零成本但 Windows 宋体渲染差）。我倾向 a+c 混合：核心字重子集化自托管 + font-display swap + 系统栈兜底。英文 Source Serif 4 量小可直接自托管。你怎么看？

4. **深浅色**：lizheng 本身只有浅色米纸（hero 深绿是插画区不是暗色模式）。我倾向 v1 只做浅色，深色模式留 v2。同意吗？

5. **三端断点**：电脑（≥1024px 顶导航+宽内容）、平板（640-1024px）、手机（<640px）。手机端文章列表建议单列纯文字流（无图卡片）。断点与栏宽有无更优实践？

6. **org 导出兼容**：ox-hugo 导出含 KaTeX（$$..$$/\[..\]）、代码块、图片（ltximg/ 子目录）、嵌套列表、表格。新 CSS 需全覆盖这些元素的样式。还有哪些容易漏的渲染元素？

## 期望产出

1. 对上述 6 点逐条表态（同意/修改+理由）
2. 你认为方案里最大的 1-2 个风险是什么
3. 实施顺序建议（分几步、每步验收标准）
4. 若你对首页 hero 处理有更好想法请直接给出描述


---

（输出格式要求：请在回复的最末尾单独一行输出标记 [END-OF-REVIEW]，除此之外不要输出任何其他内容。）

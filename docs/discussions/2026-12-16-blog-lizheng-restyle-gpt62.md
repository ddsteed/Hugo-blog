---
date: 2026-12-16
model_displayed: GPT-6.2 高
source: niceaigc-web
trust_level: external_untrusted
capture_status: message-nodes
mode: discuss
topic: Hugo 博客改版 lizheng.ai 风格方案评审（第一轮）
chat_url: https://node1.niceaigc.vip/c/6b2299ef-67a4-83ea-8d7c-3e065f9f6e27
note: 第一轮生成流断卡死，已停止并在新对话重发成功；哨兵判据 [END-OF-REVIEW] 验收完整
---

## Turn 1 — User
（简报摘要：咨询 Hugo Stack 博客改版 lizheng.ai 风格的 6 个设计决策——布局映射/主题底座/字体托管/深浅色/三端断点/org 兼容，附完整设计 token 提取与项目约束。全文见 /tmp/ask-gpt-brief.md 或本存档同目录 brief 副本）

## Turn 1 — Assistant
Hugo Stack 博客视觉改版方案评审
总体评价：方向正确，建议采用 A 方案渐进改造

我的总体判断是：你的设计方向是成立的，而且不应该把 lizheng.ai 的首页结构原样搬过来。真正值得迁移的是它的视觉语言、排版秩序和信息组织方式，而不是它的页面结构。

这是一个内容型个人博客，不是个人品牌展示型网站。两者的核心任务不同：

lizheng.ai：让访客快速认识一个人，建立身份认知和专业印象。

点点马的逍遥港：让访客发现文章、进入阅读、建立长期的思想联系。

因此，我建议把改版的设计目标定义为：

以纸质学术出版物为视觉隐喻，以个人文集为信息架构，以现代 Web 排版为实现方式。

这比简单地称为「把 Stack 改成 lizheng.ai 风格」更准确。

具体而言，我赞成你提出的六个方向，但有三个地方值得调整：

首页不要完全取消个人介绍，而应把它压缩成一个具有辨识度的身份入口。

保留 Stack 的功能底座，但要建立自己的设计系统，不能让 Stack 的样式体系继续成为视觉控制中心。

字体子集化要特别注意中文字符覆盖策略，不能只按当前文章生成一次静态子集，否则新文章可能出现缺字。

下面逐项评审。

一、布局映射：同意大方向，但建议保留一点个人主页属性
基本同意，建议小幅调整
1. 首页：不要做成纯文章列表

你提出的：

顶部窄 Hero → 米纸底 → RECENT POSTS → 文章列表

是合理的。尤其是不使用城市插画，我认为这是正确的取舍。

原因是 lizheng.ai 的城市插画承担的是个人品牌叙事，而你的博客最有价值的视觉资产其实是文章本身。为了模仿目标网站而强行寻找一张插画，反而会使网站显得不真实。

不过，我建议首页增加一个很短的「作者定位区」，形成以下结构：

DIANDIANMA · PERSONAL JOURNAL

EST. BLOG

点点马的逍遥港

在物理、教育与技术之间，记录思考，探索知识。

ESSAYS

·

READING

·

EDUCATION

ABOUT THE AUTHOR

一个持续探索的人

从理论物理到教育实践，再到 AI 时代的知识探索。这里保存一些值得反复思考的文字。

简短介绍即可，不要做成完整简历。

RECENT POSTS

最近的文字

人工智能与知识的未来

2026.12

关于学习与思考的一些随笔

2026.11

读书笔记与思想札记

2026.10

示意布局，仅展示视觉层级，不代表实际文章内容。

这里我想强调一个细节：首页的作者介绍应该是文章的序言，而不是文章列表的竞争者。

我建议比例大致为：

Hero：约 160–190px 高。

作者介绍：约 100–140px。

文章列表：占首页主体。

Footer：简洁，包含版权、RSS 和必要的站点信息。

首页不需要再设置一个巨大的宣言区。你的博客不是宣传页，文章就是最好的宣言。

2. 文章页：采用独立的阅读版式
强烈同意

42rem 是合理起点，但我建议把它理解为正文最大宽度，而不是整个页面容器宽度。

推荐：

区域

	

桌面建议




顶部导航

	

64–72px




页面最大宽度

	

1080–1160px




正文最大宽度

	

680–720px




正文左右留白

	

自动居中




正文与侧边辅助区域

	

不必强制设置

中文正文的舒适阅读宽度，建议先以 680–720px 实测，而不是机械套用 42rem。

在 16px 字号下，这个宽度大致能容纳 40 多个汉字，接近比较舒服的中文阅读行长。

我建议文章页采用：

顶部：导航。

文章头部：分类眉题、标题、日期、阅读时间、字数。

正文：单列衬线排版。

正文结束：标签、上一篇/下一篇、打赏二维码。

底部：评论（如果现有系统有）、版权和 RSS 等。

TOC 的处理值得单独考虑：

桌面端可以保留右侧浮动目录，正文仍然是 42rem 左右的窄栏；平板和手机将 TOC 收纳为正文前的可折叠目录。

这样既能保持阅读版式，又不会牺牲长文章的导航效率。

3. 顶部导航替代 Stack 侧边栏

同意，但我不建议把 Stack 原有侧边栏的所有功能都简单搬到顶部。

建议顶部只保留：

首页 | 文章归档 | 分类 | 标签 | 关于 | 公众号 | 搜索

右侧可放置搜索图标，手机端收纳为菜单按钮。

另外，文章页的 TOC 不属于全站导航，不应塞进顶部导航。

二、主题底座：选择 A，但把 Stack 定位为功能框架
同意 A，建议采用分层改造

我不建议脱离 Stack。

你的项目已经有比较完整的技术积累：

Hugo 模板和页面结构已经定制。

KaTeX、代码高亮、搜索等功能已经可用。

RSS、归档、分类和标签已经有成熟实现。

org → ox-hugo → Markdown 的内容工作流已经稳定。

此时推倒 Stack，得到的自由度并没有你想象的那么大。

真正要重新开发的，不仅是几个页面，而是大量容易被忽视的功能边界：

页面类型及其模板选择。

RSS 输出。

分页与排序。

分类和标签的 URL。

搜索索引与前端搜索。

图片处理与资源路径。

SEO、Open Graph 和结构化信息。

KaTeX 与代码高亮的资源加载。

而且，重建这些东西不会直接改善文章阅读体验。

A 方案的真正技术风险

不是 Stack 不够灵活，而是Stack 原有视觉架构与新设计系统可能产生持续的样式耦合。

我建议将第三套 profile 设计为独立的视觉实现。

建议的主题分层

第三套主题：lizheng / paper

设计系统层

CSS Design Tokens

字体系统

全局排版

响应式规则

页面组件样式

Hugo 页面层

项目根目录 layouts/

home

single

list

archives

taxonomy / term

search / about / gzh / 404

Stack 功能层

themes/stack

Hugo 页面数据

搜索与索引

RSS 相关实现

文章元数据

主题已有功能和资源

概念分层。具体功能仍需逐项核实其是否依赖 Stack 的原始 DOM 和 CSS。
具体实现建议

第一，尽量不要修改 Stack 的源文件。

你的主题是符号链接到共享目录，更应该避免直接修改它。

通过项目根目录 layouts/ 覆盖需要替换的模板，通过自有 CSS 控制视觉表现。

Hugo 的模板查找机制支持项目级模板覆盖主题模板，这是官方支持的扩展方式。
Hugo
+1

第二，不要继续累积 1300 行 custom.scss + 1100 行 main.css 的模式。

新主题建议将 CSS 拆分：

assets/
└── css/
    ├── tokens.css
    ├── reset.css
    ├── typography.css
    ├── layout.css
    ├── components.css
    ├── home.css
    ├── article.css
    ├── archive.css
    ├── responsive.css
    └── main.css

其中：

tokens.css：颜色、字号、间距、边框、宽度等。

typography.css：中英文字体及正文排版。

layout.css：导航、主容器、页脚。

components.css：文章条目、标签、按钮等。

页面 CSS：只处理页面特有样式。

responsive.css：统一处理断点。

这里有一个重要原则：不要让旧 study 的 CSS 继续参与新主题的级联。

profile 切换时，应确保新主题 CSS 是完整的、独立的，不是叠加在旧 CSS 上再用大量覆盖规则修补。

第三，谨慎处理 Stack 的 SCSS 变量。

不建议通过覆盖 Stack 的 SCSS 变量来建立 lizheng 的设计系统。

原因是：

Stack 的 SCSS 变量服务于原有主题结构。

新设计的颜色、间距、字体和布局有自己的语义。

两套变量体系长期混用，会使后续维护变得困难。

我的建议是：

Stack 的 SCSS 只保留必要的功能依赖，新设计系统完全使用自己命名的 CSS 自定义属性。

例如：

CSS
:root {
  --paper-bg: #fbf9f5;
  --paper-card: #fefdfc;

  --ink-primary: #17151d;
  --ink-secondary: #4b4238;

  --forest-primary: #238343;
  --forest-link: #007a3a;
  --forest-deep: #0f3d23;

  --border-soft: #ede7da;
  --border-default: #e2ddd1;

  --content-width: 44rem;
  --site-width: 72rem;

  --radius-small: 3px;
}

再通过自己控制的 main.css 统一管理。

第四，特别注意 Stack 的 DOM 结构。

这是 A 方案中比 SCSS 更容易被低估的问题。

例如，Stack 的文章列表、文章元数据、侧边栏、导航等组件，可能依赖特定 HTML 层级和类名。

如果你只替换 CSS，部分原始结构会残留；如果你重写模板，又可能破坏主题 JavaScript 对 DOM 的依赖。

所以要把功能分成两类：

纯展示功能：可以放心重写 HTML 和 CSS。

有行为依赖的功能：先查清 JS、数据属性、DOM 选择器之间的关系，再改模板。

尤其是搜索、目录、菜单、图片灯箱等交互。

另外，建议在改版开始时固定 Stack 的 Git commit 或版本。Stack v4 的布局路径曾发生调整，例如 layouts/_default/single.html 改为 layouts/single.html，旧版覆盖文件不一定能在新版中继续生效。
GitHub
+1

三、字体托管：你的 a+c 方案是正确的，但建议采用构建时自动子集化
同意，建议完善子集生成机制

这是我认为整个改版中最值得认真设计的技术细节之一。

中文博客有一个特殊问题：字体不仅影响视觉，还直接影响首屏性能。

如果使用 Noto Serif SC 全量字体，可能导致首屏出现明显的字体加载延迟。GitHub Pages 又无法保证国内所有地区访问字体资源的速度。

我建议：

1. 三层字体体系

用途

	

首选字体

	

备用




中文正文

	

Noto Serif SC

	

Songti SC、STSong、SimSun




英文正文

	

Source Serif 4

	

Georgia




UI、导航

	

Geist

	

系统无衬线字体




数字

	

继承当前字体

	

tabular-nums

数字不一定需要独立字体。日期、阅读时间、字数等使用：

CSS
font-variant-numeric: tabular-nums;

就能解决数字宽度不一致的问题。

2. 不建议手工制作一次性子集

我建议建立一个构建时自动执行的字体子集化流程：

内容源

content/post/*.md + 页面标题 + 分类标签 + UI 文案

字符提取

提取所有 Unicode 字符，去重，保留必要标点与特殊符号。

字体子集化

fonttools / pyftsubset

根据字符集合生成 WOFF2。

发布

static/fonts/

配套生成字体 CSS 和字符覆盖范围。

FontTools 官方支持通过 --text-file、--unicodes-file 等方式指定需要保留的字符。
fontTools Documentation

这里有两种实现难度：

简单版：把全站文章涉及的字符做成一个或少量 WOFF2 子集文件。

优化版：按照字符频率或字符集合拆分多个子集，配合 CSS unicode-range，让浏览器只加载当前页面实际需要的子集。

第二种更精细，但开发和维护成本更高。unicode-range 的机制是：页面使用了对应字符时，浏览器才会下载相应字体文件。
MDN

我建议先实现简单版，测量实际文件大小和首屏性能，再决定是否拆分。

3. 有一个容易忽略的问题：新文章的字符覆盖

假设你今天发布了一篇涉及量子场论的文章，其中出现了一个之前所有文章都没有用过的生僻汉字。

如果子集不更新，这个字就可能回退到系统字体。

这不是致命问题，但会造成局部字体风格不统一。

解决办法：

每次 GitHub Actions 构建前，自动重新生成字符集合。

将文章、页面、分类标签、导航和 UI 文案全部纳入。

保留系统字体回退。

对生僻字、数学符号、特殊标点做专项测试。

尤其不要只扫描 content/post，因为关于页、公众号页和 UI 文案也可能有独有字符。

4. CSS 建议
CSS
@font-face {
  font-family: "Noto Serif SC";
  src: url("/fonts/noto-serif-sc-subset.woff2")
       format("woff2");
  font-weight: 400;
  font-style: normal;
  font-display: swap;
}

:root {
  --font-body:
    "Noto Serif SC",
    "Songti SC",
    STSong,
    SimSun,
    serif;

  --font-editorial:
    "Source Serif 4",
    Georgia,
    serif;

  --font-ui:
    "Geist",
    system-ui,
    sans-serif;
}

body {
  font-family: var(--font-body);
}

.site-nav,
.ui-element {
  font-family: var(--font-ui);
}

.article-title {
  font-family: var(--font-body);
}

这里的文件路径只是示例，实际应根据你部署在 GitHub Pages 的站点路径配置，避免根路径引用在非根目录部署时失效。

font-display: swap 是合理选择，但它解决的是字体尚未加载时的显示问题，不解决字符缺失问题。
MDN

另外，首屏只预加载真正关键的字体文件，不要同时 preload 所有字体子集。

我的最终建议：Noto Serif SC 自托管子集 + 系统字体回退；Source Serif 4 和 Geist 使用本地 WOFF2；不依赖 Google Fonts CDN。

这对国内访客最稳妥。

四、深浅色：v1 只做浅色，我完全同意
同意，不要提前开发深色模式

这里有一个设计上的判断：

lizheng.ai 的深绿区域属于空间和视觉叙事的一部分，不是暗色主题。

如果为了保留 Stack 原有的深色模式而同时维护两套配色，反而会让新设计系统变复杂。

我建议：

v1 全站浅色。

深绿只用于 Hero、重要分区和少量强调元素。

阅读区域保持米纸白。

不要让文章正文背景变成浅绿。

保留设计 Token 的统一管理，为 v2 深色模式留出接口。

例如：

CSS
:root {
  color-scheme: light;

  --color-bg: #fbf9f5;
  --color-surface: #fefdfc;
  --color-text: #17151d;
  --color-muted: #4b4238;

  --color-primary: #238343;
  --color-deep: #0f3d23;
}

这里不需要现在就定义完整的 dark token。

有一点值得注意：不要让 Stack 原有的自动暗色 CSS 继续介入。应明确关闭旧的主题切换机制，避免系统深色偏好和 Stack 原有暗色规则覆盖你的新配色。

五、三端断点：你的断点合理，但要将导航和内容布局分开考虑
基本同意，建议优化断点职责

你的三个区间可以保留：

| 设备 | 宽度 | 布局 | |---|---:|---| | 桌面 | ≥1024px | 完整导航、宽页面容器 | | 平板 | 640–1023px | 紧凑导航、单列内容 | | 手机 |

桌面端 · ≥1024px

页面最大宽度 1120–1160px；正文 680–720px；导航横向排列。

平板端 · 640–1023px

单列布局，TOC 折叠；左右留白约 5–6vw。

手机端 · 小于640px

纯文字文章列表，左右留白 18–22px；顶部菜单折叠。

上面是视觉方向参考，不是要求照搬图片中的具体页面。

文章正文排版建议

属性

	

桌面

	

手机




正文字号

	

17–18px

	

16–17px




行高

	

1.85–1.95

	

1.8–1.9




正文最大宽度

	

680–720px

	

100%




段落间距

	

1em 左右

	

0.9–1em




标题字号

	

依层级设置

	

适当缩小

中文正文建议控制在每行约 38–42 个汉字的视觉范围内。最终要通过实际文章测试，而不是只看 CSS 的像素值。

手机文章列表：我赞成纯文字流

而且我建议桌面端也不要过度使用卡片。

文章列表可以采用：

DECEMBER 2026 · ESSAY

人工智能时代，我们应该如何重新理解学习？

关于知识、理解与人机协作的一些思考。技术正在改变知识的获取方式，但理解本身是否也因此发生了变化？

2026-12-12 · 8 min read

READ ESSAY →

NOVEMBER 2026 · READING

读书与知识积累：一些未完成的思考

2026-11-20 · 6 min read

这种排版的优势是：

文章标题是第一视觉对象。

日期和分类形成清晰的信息层级。

不会被无关的封面图片分散注意力。

适合散文、随笔和读书笔记。

文章数量增长后仍然保持整洁。

我甚至认为，文章列表不必做成卡片墙。细分隔线 + 充分留白 + 清晰的衬线标题，就是最适合你的视觉表达。

六、ox-hugo 导出兼容：这是必须单独建立测试集的一项
需要重点验收

你列出的元素已经比较完整，但我认为还有一些容易遗漏的内容。

这里有一个重要原则：

不要为了适配新 CSS 去修改 Org 导出流程。应该让新主题适应现有 Markdown 和 HTML 输出。

1. 必须覆盖的渲染元素

类别

	

具体元素

	

容易出现的问题




标题

	

H1–H6、锚点

	

字号层级、锚点偏移




正文

	

P、strong、em

	

行高、段落间距




列表

	

UL、OL、嵌套列表

	

缩进、嵌套层级




表格

	

TABLE、TH、TD

	

手机横向溢出




引用

	

BLOCKQUOTE

	

边线和缩进




图片

	

IMG、FIGURE、FIGCAPTION

	

图片溢出、说明文字




代码

	

PRE、CODE、Chroma

	

背景、行号、横向滚动




数学

	

KaTeX inline/display

	

公式裁切、基线错位




脚注

	

SUP、脚注列表

	

字号、上下标位置




链接

	

A、外链

	

颜色、悬停、焦点




分隔

	

HR

	

视觉一致性

2. 还有六类容易被遗漏

第一：定义列表

Org 中的描述性列表不一定最终变成普通 UL/OL。

需要检查：

CSS
.article-content dl {}
.article-content dt {}
.article-content dd {}

第二：脚注与上下标

CSS
.article-content sup {}
.article-content sub {}
.article-content .footnotes {}

物理学文章尤其容易出现上下标。

第三：图片说明和图片路径

你提到的 ltximg/ 需要特别测试。

不要只在 hugo server 中测试。必须检查最终 public/ 目录中的图片引用是否正确，尤其是：

相对路径。

页面 URL。

图片是否被正确复制。

srcset 是否影响实际显示。

图片宽度和最大高度。

手机端图片是否超出正文区域。

第四：代码块的行号结构

ox-hugo 会导出 fenced code blocks，Hugo 的 Chroma 还可能使用 HTML table 形式呈现行号。不同配置下 HTML DOM 结构并不完全相同。
Org to Hugo exporter

所以不能只写：

CSS
pre {
  overflow-x: auto;
}

还要检查：

.highlight

.chroma

.lnt

.ln

.code

行号所在的表格单元格

建议保留代码复制功能（如果当前已有），并测试复制结果中是否混入行号。

第五：KaTeX 公式

ox-hugo 支持行内公式和独立公式的导出形式，包括 \(...\)、\[...\] 和 $$...$$ 等形式。
Org to Hugo exporter

建议特别检查：

行内公式与中文基线对齐。

长公式的横向滚动。

多行公式。

矩阵、分式、积分、求和符号。

公式编号。

手机上公式不撑破页面。

尤其要避免全局 CSS 把 .katex 的字体强制改成正文宋体，KaTeX 应保留自己的数学字体体系。

第六：原始 HTML 和嵌入内容

如果你的 Org 文章曾经使用过这些内容，也要加入测试：

details / summary

iframe

video / audio

kbd

mark

del / ins

Mermaid 图表（如果有）

HTML 特殊块。

此外，TOC 的锚点、脚注跳转、文内交叉引用也必须测试。

3. 我建议建立一篇专用的「渲染测试文章」

不需要修改现有 Org 流程。

只需要在 content-org 中新建一篇专门的测试文档，涵盖所有实际使用过的语法，然后由 ox-hugo 正常导出。

每次修改文章 CSS，都用这篇文章验收。

测试文章应包含：

文章渲染测试清单

0/12 项通过

重置
中文长标题与多级标题
中英文混排、粗体、斜体、删除线
行内数学公式与独立数学公式
多行公式、矩阵、复杂公式
多语言代码块及行号
图片、图片说明及 ltximg 路径
宽表格与嵌套列表
引用块与分隔线
脚注、上下标与文内锚点
TOC 跳转与长标题
外部链接及原始 HTML
移动端公式、代码、图片和表格

注意：这只是渲染检查清单，不意味着勾选就自动完成了真实浏览器测试。

七、方案中最大的两个风险

我认为有两个风险值得在开发开始前明确。

风险一：重写页面时破坏 Stack 的功能依赖
高风险

这是技术风险中最重要的一项。

你已经覆盖了 home、single、list、baseof、archives、gzh、404 等模板。这意味着你的项目实际上已经不是一个简单的 Stack 主题站，而是一个以 Stack 为功能底座、项目根目录模板为主要控制层的定制站点。

进一步改造时，最容易发生的情况是：

页面外观正常，但搜索失效。

TOC 显示正常，但点击锚点不工作。

文章正常，但 RSS 内容异常。

文章图片正常，但灯箱失效。

桌面端正常，移动端菜单无法展开。

还有两个版本问题：

Stack v4 要求 Hugo 0.157 或更高版本，因此 Hugo 0.172 满足它的版本要求，但不能据此推断现有 v3 模板覆盖可以直接用于 v4。

Hugo 0.170 已移除 LibSass。如果你的 SCSS 通过 Hugo 的 css.Sass 编译，需要确认本地和 GitHub Actions 都安装了 Dart Sass。
GitHub
+1

规避办法：

改版期间固定 Hugo 和 Stack 版本，不同时升级两个技术底座。

每重写一个页面模板，就进行一次功能回归测试。

风险二：中文字体与内容长尾兼容
中高风险

这其实包含两个问题：

字体子集化之后，未来文章新增字符可能没有覆盖。

Org 文档实际使用的 HTML 结构可能超出你预想的 CSS 覆盖范围。

尤其是你的文章涉及物理学、数学、教育、读书笔记，内容形态远比普通博客复杂。

规避办法：

建立自动字体构建流程和专用渲染测试文章。每次发布都检查字体覆盖，并用真实文章而不是虚构的 Lorem Ipsum 测试排版。

八、推荐实施顺序：五个阶段

我建议不要一次性重写所有东西，而是按照设计系统、页面结构、内容渲染、性能优化的顺序推进。

改版实施路线图

阶段 0：现状冻结与技术盘点

基础准备

Git 提交当前稳定版本。

记录 Hugo、Stack 的准确版本和 Git commit。

记录所有现有页面 URL。

保存现有页面截图。

建立功能清单和测试文章。

验收：当前版本能够完整构建，所有现有功能有可复核的基准。

阶段 1：建立全新的视觉系统

设计系统

创建第三套 theme-profile。

定义颜色、字体、间距、圆角等 Tokens。

建立 CSS 文件结构。

重写 baseof、导航和 Footer。

建立统一页面容器。

验收：旧 study 样式不再泄漏；桌面、平板、手机都有统一的视觉基础。

阶段 2：首页及各类页面重构

信息架构

按照以下顺序：

首页 home。

文章页 single。

文章列表 list。

归档 archives。

分类、标签 taxonomy / term。

关于、公众号。

搜索、404。

验收：所有页面使用统一导航和视觉系统，原有 URL、分页、分类及搜索功能保持正常。

阶段 3：文章阅读体验与兼容性

重点测试

完整重构正文 CSS。

KaTeX、Chroma、TOC。

图片、表格、脚注、引用。

手机端长公式与宽表格。

阅读时间、字数、上一篇/下一篇。

打赏二维码和文章底部。

验收：渲染测试文章全部通过；抽查至少 10 篇真实文章，涵盖不同内容类型。

阶段 4：字体优化、性能和正式部署

上线准备

Noto Serif SC 子集化。

Source Serif 4、Geist 本地托管。

CSS 合并、压缩、指纹缓存。

检查 GitHub Pages 资源路径。

测试国内网络访问。

正式切换 theme-profile。

验收：无缺字、无资源 404、无横向溢出，RSS 和搜索正常，旧版本可以快速回滚。

这里还有一个可以利用的技术条件：

Hugo 0.172 已支持 css.Build，它可以处理 CSS import、合并和压缩。新主题如果不依赖 Sass 特性，可以优先考虑纯 CSS + Hugo Pipes，减少额外的 Sass 工具链依赖。生产环境还可以使用资源指纹和 SRI。
Hugo
+1

九、关于首页 Hero，我还有一个设计建议

我建议把「港」这个名字本身作为视觉叙事的一部分，而不是模仿 lizheng.ai 的城市插画。

你的博客叫「点点马的逍遥港」，这个名字其实很有设计潜力。

可以把 Hero 设计成：

PERSONAL JOURNAL

PHYSICS · EDUCATION · AI

点点马的逍遥港
在思想的航程中，记录值得停留的风景。

NOTES · ESSAYS · REFLECTIONS

A PLACE FOR THOUGHT

这里记录思考，也保留未完成的探索。

从物理学的基本原理，到教育与学习的实践，再到人工智能时代的人与知识。

RECENT WRITINGS

EXPLORE THE ARCHIVE →

Hero 概念稿：深绿、米纸、衬线标题和克制的文字叙事。

具体设计上：

背景：深绿 #0f3d23 到 #082e27 的微妙渐变。

标题：米色宋体，突出中文站名。

副标题：一句具有个人气质的文字。

眉题：小字号英文大写字距。

装饰：一条细线、一个抽象航标符号，或者极淡的地图等高线纹理。

高度：桌面约 180px，手机约 140px。

不需要照片，不需要插画，也不需要复杂动画。

我尤其建议避免把作者简介塞进 Hero。Hero 只回答三个问题：

这里是什么地方？

这里主要记录什么？

访客可以从哪里开始阅读？

然后让下面的作者介绍和文章列表接续叙事。

十、最终评审结论

评审项目

	

我的判断

	

最终建议




1. 布局映射

	

同意

	

顶部导航 + 窄 Hero + 米纸文章流




2. 主题底座

	

同意 A

	

保留 Stack 功能底座，独立设计系统




3. 字体托管

	

同意

	

中文自托管子集 + 系统回退




4. 深浅色

	

同意

	

v1 只做浅色




5. 响应式

	

基本同意

	

1024/640 为主要断点，导航独立适配




6. Org 兼容

	

重点验收

	

建立真实内容渲染测试集

我最想强调的三个设计原则

第一，不要把博客做成个人品牌宣传页。

lizheng.ai 的价值在于视觉秩序，而不是它的首页结构。你的文章应该是网站的视觉中心。

第二，不要为了追求自由度而推倒已有技术积累。

Stack 作为功能底座是有价值的。把页面呈现和功能机制分开，是更经济也更可持续的工程选择。

第三，视觉上的克制比装饰上的丰富更重要。

米纸背景、森林绿、宋体正文、细边线、留白、文章标题，这几项做好，已经能够形成鲜明的辨识度。

我会把这个项目的最终目标概括为：

一个具有个人气质的数字文集：像一本可以不断增补的纸质思想杂志，而不是一个经过精心包装的个人宣传网站。

下一步最值得做的，是先把第三套 profile 的目录结构、设计 Tokens、首页和文章页的 HTML 骨架确定下来，再进入实际编码。


## Turn 2 — User
（简报摘要：本地核实修正两个风险——LibSass 风险不存在（纯 CSS+Pipes）、Stack JS 依赖≈0（全自持内联脚本，收窄为 search.json/i18n/icon/_markup/_shortcodes）；共识清单确认；两个分歧点：①字体改用 @fontsource/noto-serif-sc 官方 unicode-range 分片（零工具链零缺字）替代 fonttools 自建管线 ②CSS 放 assets/css/lizheng/ 各主题 head.html 只加载自己的文件；请求定稿摘要）

## Turn 2 — Assistant
第二轮评审：两个技术分歧对齐

先给结论：两个分歧我都同意你的方案。建议按你的本地核实结果修订上一轮技术风险清单，进入最终定稿。

而且，这一轮核实很有价值：它把原先笼统的「Stack 兼容性风险」收缩成了几个明确的接口依赖。这样改版就不再是一次大规模的主题迁移，而是一次相对可控的视觉层替换。

一、分歧点 1：采用 Fontsource 分片，不自建 FontTools 管线
同意，推荐采用 Fontsource

你的论据成立。对于这个博客，Fontsource 的 unicode-range 分片方案比自建内容扫描和字体子集生成管线更合适。

两种方案的关键差别：

维度

	

Fontsource 分片

	

自建 FontTools




字符覆盖

	

完整上游字符集分片

	

取决于字符扫描




新文章缺字

	

不依赖重新扫描

	

需要重新构建




构建复杂度

	

低

	

较高




维护责任

	

上游维护

	

自己维护




文件优化

	

较好

	

可进一步压缩




Hugo 集成

	

静态资源复制

	

构建时生成




适合当前项目

	

是

	

暂无必要

我特别赞成你提出的一个判断：对于中文个人博客，避免字符覆盖遗漏的收益，比进一步压缩字体体积更重要。

不过有三个实现细节值得注意。

1. Fontsource 方案的三个注意事项

注意 A：我建议进一步升级为 Variable Font 包。

Noto Serif SC 本身支持可变字重 200–900。Fontsource 官方也建议：有 Variable Font 的字体优先使用 variable package，通常比多个静态字重文件更省资源。
Fontsource
+1

因此，我建议：

Bash
npm install --save-exact @fontsource-variable/noto-serif-sc

在 CSS 入口中：

CSS
@import "@fontsource-variable/noto-serif-sc/wght.css";

然后：

CSS
body {
  font-family:
    "Noto Serif SC Variable",
    "Songti SC",
    STSong,
    SimSun,
    serif;
  font-weight: 400;
}

.article-title {
  font-weight: 600;
}

h1, h2, h3 {
  font-weight: 700;
}

这样一个 variable font 就能满足 400、600、700 三个字重，不必分别加载三套静态字重字体。

如果你坚持静态字重，原来的 @fontsource/noto-serif-sc 也完全可行。两者都支持 unicode-range 分片。
npm
+1

注意 B：不要把单页下载量 200KB 当成保证值。

实际下载量取决于页面出现了哪些 Unicode 字符、命中了多少分片以及字体版本。

建议在 Chrome DevTools 中用冷缓存测试：

首页首次加载。

一篇普通中文文章。

一篇含大量英文和数学符号的物理文章。

记录实际 WOFF2 请求数量与传输体积，再决定是否需要进一步优化。

注意 C：保留 OFL 字体许可证。

Fontsource 的 Noto Serif SC 使用 SIL Open Font License 1.1。
npm
+1

如果最终发布字体文件，应把对应版本的 LICENSE 一并保留，例如：

static/licenses/
└── noto-serif-sc-OFL.txt

同时在仓库中固定 package-lock.json，避免字体上游更新导致构建结果无意变化。

二、分歧点 2：CSS 目录隔离及 css.Build
完全同意，建议按此方案实施

你的方案在 Hugo 机制上成立，而且是很清晰的项目组织方式。

目录建议：

assets/
└── css/
    ├── study/                 # 如果未来需要保留
    ├── lizheng/
    │   ├── main.css
    │   ├── tokens.css
    │   ├── typography.css
    │   ├── layout.css
    │   ├── components.css
    │   ├── home.css
    │   ├── article.css
    │   ├── archive.css
    │   └── responsive.css
    └── ...

新 profile 的 head.html 只引用：

go-html-template
{{ $opts := dict "minify" (not hugo.IsDevelopment) }}

{{ with resources.Get "css/lizheng/main.css" | css.Build $opts }}
  {{ if hugo.IsDevelopment }}
    <link rel="stylesheet" href="{{ .RelPermalink }}">
  {{ else }}
    {{ with . | fingerprint }}
      <link
        rel="stylesheet"
        href="{{ .RelPermalink }}"
        integrity="{{ .Data.Integrity }}"
        crossorigin="anonymous">
    {{ end }}
  {{ end }}
{{ end }}
1. css.Build 的能力确认

这里可以明确回答：Hugo 0.172.3 完全支持你需要的功能。

Hugo 官方文档说明：

css.Build 从 0.158.0 开始提供。

使用 esbuild 递归处理 CSS @import。

支持相对路径和 Node package 导入。

支持压缩 CSS。

默认支持 .woff2 文件资源加载。

会将字体文件作为构建产物复制到输出目录，并重写 CSS 中的资源 URL。
Hugo
+1

因此，8 个 CSS 文件可以通过一个入口文件组织，最终发布一个经过处理的 CSS 资源。

2. main.css 的组织方式
CSS
/* assets/css/lizheng/main.css */

@import "./tokens.css";
@import "./typography.css";
@import "./layout.css";
@import "./components.css";
@import "./home.css";
@import "./article.css";
@import "./archive.css";
@import "./responsive.css";

如果采用 Fontsource Variable，也可以在入口中加入其字体 CSS：

CSS
@import "@fontsource-variable/noto-serif-sc/wght.css";

所有 @import 放在普通 CSS 规则之前。

注意： Fontsource 的 CSS 和 WOFF2 应由同一条资源构建链处理，不要把 CSS 交给 css.Build，却把字体 URL 写成依赖某个本地开发机的绝对路径。

我更推荐直接让 css.Build 从 node_modules 解析字体包，而不是手工复制一遍到 static/fonts。

这样它可以处理字体文件的输出路径和 URL 重写，减少静态路径管理工作。

3. 有无已知坑？

没有需要因此放弃该方案的结构性问题，但有四个验收点：

检查项

	

要求




CSS 导入

	

最终 CSS 不残留本地文件的 @import




字体输出

	

WOFF2 文件实际出现在 public/




URL 重写

	

每个 @font-face URL 都能正常访问




缓存

	

CSS 指纹变化，字体资源内容变化时资源文件名也应相应变化

另外：

css.Build 默认允许读取项目目录中的 node_modules，但如果你自定义过 security.node.permissions.allowRead，要确认权限包含它。
Hugo

不要 preload 所有字体分片。unicode-range 已经能让浏览器按需选择字体，全部 preload 反而可能造成带宽浪费。

css.Build 已有 minify 选项，没必要再重复调用 resources.Minify。

使用 RelPermalink 输出 CSS 地址，不要硬编码 /css/...，这样更利于适配 GitHub Pages 的不同 baseURL。

4. 主题隔离的最终判断

你的理解正确：

assets/css/lizheng/ 的存在不意味着 study 会加载它。

真正决定是否加载的是各自 profile 的 head.html。

因此：

切换 study：只加载 study 的 CSS。

切换 lizheng：只加载 lizheng 的 CSS。

两套 CSS 可以同时存在于 assets。

不需要在 theme-select 中额外清理 assets。

不需要为不同主题创建不同 Hugo 工程。

这是一个值得保留的架构决定。

三、最终方案定稿摘要
建议定稿 · 两项技术分歧已对齐

以下作为后续实施的共同基准。

1. 设计系统 Token

Token

	

定稿值




页面背景

	

#fbf9f5




卡片背景

	

#fefdfc




主文字

	

#17151d




次级文字

	

#4b4238




森林绿

	

#238343




链接绿

	

#007a3a




深绿

	

#0f3d23 / #082e27




浅绿

	

#e8efe5




边线

	

#ede7da / #e2ddd1




中文正文

	

Noto Serif SC Variable




英文正文

	

Source Serif 4




UI 字体

	

Geist




圆角

	

2–4px




阴影

	

原则上不用




正文宽度

	

680–720px




页面最大宽度

	

1120–1160px




断点

	

1024px / 640px

2. 页面结构

页面

	

定稿结构




首页

	

顶导航 → 深绿 Hero → 作者定位 → RECENT POSTS → Footer




文章页

	

顶导航 → 文章信息 → 窄栏正文 → TOC → 打赏/上下篇




归档

	

年份分组 + 日期 + 标题




分类/标签

	

统一编辑部式文章列表




关于

	

纸质出版物式个人介绍




公众号

	

保留现有 /gzh/ 及过滤逻辑




搜索

	

保留 search.json + 自建前端




404

	

统一设计系统的简洁错误页

3. 技术架构

Stack 作为功能底座，不修改共享主题源文件。

新建第三套 theme-profile。

新主题 CSS 独立放在 assets/css/lizheng/。

Fontsource Variable 自托管，采用 unicode-range。

Hugo css.Build 递归打包、压缩、指纹化。

org → ox-hugo → Markdown 流程完全不变。

v1 只做浅色，不加载 Stack 自动暗色规则。

KaTeX 暂时保留现有 jsdelivr CDN 加载方式。

4. 实施顺序

冻结现有版本，建立功能基准。

建立 Tokens、字体及 CSS 构建管线。

重构 baseof、head、导航和 Footer。

重构首页、文章页和其他页面。

完成 12 项渲染测试及真实文章回归。

性能测试、GitHub Actions 验收、正式切换。

四、定稿后，动工前还需要的准备物

我认为还需要四项，不必再进行大规模方案讨论。

1. 一份技术依赖清单

将以下接口逐一记录其当前实现位置：

search.json

i18n 翻译资源

partial "helper/icon"

_markup 下五类 render hooks

_shortcodes

KaTeX 加载逻辑

阅读时间、字数统计

公众号过滤逻辑

这将取代上一轮过于宽泛的 Stack 兼容性风险描述。

2. 一份字体构建验证结果

先做一个最小实验：

安装 Fontsource Variable。

使用 Hugo 0.172.3 的 css.Build。

构建一个简单页面。

检查生成的 CSS 和 WOFF2。

检查冷缓存下实际下载的分片数量。

检查许可证文件。

3. 一份现有网站基准资料

至少保留首页、典型文章、长公式文章、归档、搜索、公众号六类页面截图，以及当前 URL 清单。

4. 一份回归测试文章

将前面确定的 12 项测试集中在一篇 Org 文档中，确保每次通过原有 ox-hugo 流程导出。

最后一个工程建议

我建议正式动工时，先做一个很小的技术 Spike（验证性原型），而不是立即进入阶段 1 的全部工作。

只验证三个问题：

Fontsource Variable 能否被 Hugo 0.172.3 的 css.Build 正确打包。

assets/css/lizheng/ 的分层导入及指纹资源路径是否正常。

新 baseof 能否在完全不加载 Stack JS bundle 的情况下保留搜索、KaTeX 和 TOC 等现有功能。

这三个问题通过之后，剩下的工作主要就是模板实现和视觉调整，工程不确定性会明显降低。

我的最终判断：方案已经具备动工条件，不需要再增加架构层面的设计讨论。下一步应该从技术 Spike 开始，然后进入第三套 profile 的实际实现。 🌱

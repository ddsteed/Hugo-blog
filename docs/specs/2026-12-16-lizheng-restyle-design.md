# 博客改版设计文档：lizheng.ai 风格第三套主题（paper 港意象）

日期：2026-12-16
状态：已批准（F1 决策页 blog-lizheng-restyle-go · 选择 A）
依据：docs/discussions/2026-12-16-blog-lizheng-restyle-gpt62.md（GPT-6.2 两轮评审存档）

## 1. 目标与定位

把 hugo.stack 博客的视觉改版为 lizheng.ai 风格：森林绿 × 米纸书卷风、衬线排版、克制装饰。

设计目标一句话：**以纸质学术出版物为视觉隐喻，以个人文集为信息架构，以现代 Web 排版为实现方式。**

不做的事：
- 不把博客做成个人品牌宣传页（文章是视觉中心）
- 不模仿 lizheng.ai 的城市插画 hero（无素材且博客主角是文章）
- 不修改 Stack 主题源文件（符号链接共享目录）
- 不改动 content-org → ox-hugo → content 写作流程
- v1 不做深色模式

## 2. 设计 Token（tokens.css）

```
颜色
--paper-bg:        #fbf9f5   页面背景（米纸白）
--paper-card:      #fefdfc   卡片背景
--ink-primary:     #17151d   主文字（墨色）
--ink-secondary:   #4b4238   次级文字（暖灰褐）
--forest-primary:  #238343   森林绿主色
--forest-link:     #007a3a   链接绿
--forest-deep:     #0f3d23   深绿（Hero/分区底）
--forest-night:    #082e27   深绿渐变终点
--forest-pale:     #e8efe5   浅绿淡彩
--paper-on-dark:   #f8f1e4   深绿底上的米色文字
--border-soft:     #ede7da   柔边线
--border-default:  #e2ddd1   默认边线

字体
--font-body:  "Noto Serif SC Variable", "Songti SC", STSong, SimSun, serif
--font-editorial: "Source Serif 4", Georgia, serif
--font-ui:    "Geist", system-ui, sans-serif
（代码字体沿用 jetbrains-mono 自托管）

排版与布局
--content-width: 700px       正文最大宽度（定值；区间 680-720 实测后可微调）
--site-width:    1140px      页面最大宽度（区间 1120-1160 取中）
--radius-small:  3px         圆角 2-4px
阴影：原则上不用，用 1px 边线
```

## 3. 字体系统

| 用途 | 首选 | 回退 |
|---|---|---|
| 中文正文 | Noto Serif SC Variable（@fontsource-variable，unicode-range 分片自托管） | Songti SC / STSong / SimSun |
| 英文正文 | Source Serif 4（本地 woff2） | Georgia |
| UI/导航 | Geist（本地 woff2） | system-ui |
| 数字 | 继承正文字体 + font-variant-numeric: tabular-nums | — |

- 字体文件经 css.Build 从 node_modules 解析打包（不手工拷贝到 static/fonts）
- font-display: swap；不 preload 字体分片（unicode-range 已按需加载）
- 保留 OFL 许可证文件；package-lock.json 固定版本
- KaTeX 数学字体保持自身体系，禁止全局覆盖 .katex 字体

## 4. 信息架构（页面结构）

全站：顶导航（首页/归档/分类/标签/公众号/关于 + 搜索图标；手机折叠为汉堡菜单）。放弃侧边栏。

| 页面 | 结构 |
|---|---|
| 首页 | 顶导航 → 深绿 Hero → 作者定位区 → RECENT POSTS 编辑部式列表 → Footer |
| 文章页 | 顶导航 → 文章头（分类眉题/标题/日期/阅读时间/字数）→ 窄栏衬线正文 → 标签 → 上一篇/下一篇 → 打赏 → TOC（桌面右浮动/移动折叠正文前） |
| 归档 | 年份分组 + 日期 + 标题时间线 |
| 分类/标签 | 统一编辑部式文章列表 |
| 关于 | 纸质出版物式个人介绍 |
| 公众号 | 保留现有 /gzh/ 页与「公众号：」全角冒号过滤逻辑（home/archives/list 三处 + RSS 不过滤） |
| 搜索 | 保留 search.json + 自建前端 + helper/icon partial |
| 404 | 设计系统内简洁错误页 |

首页 Hero（港意象）：
- 背景 --forest-deep → --forest-night 微渐变；高约 180px（手机 140px）
- 米色宋体站名「点点马的逍遥港」+ 一句副标题 + 小字号大字距英文眉题
- 装饰：细线 + 抽象航标符号（CSS 实现，无图片无插画无动画）
- 不放作者简介（作者定位区在 Hero 下方，100-140px，一句身份陈述）

文章列表（编辑部式条目，全站统一）：
- 日期眉题（小字大写/字距）+ 衬线标题 + 可选一行摘要 + meta（分类/阅读时间）
- 细分隔线分隔，充分留白，不做卡片墙，无封面图

正文排版：桌面 17-18px/行高 1.85-1.95；手机 16-17px/1.8-1.9；段落间距约 1em。

## 5. 技术架构

### 5.1 主题 profile（theme-select 机制第三套）

```
theme-profiles/paper/          # 主题名定为 paper（纸感直译，不绑定 lizheng 品牌）
├── config.toml                # 基于 study 精简版 + 新参数
└── layouts/
    ├── baseof.html            # 顶导航骨架（港意象 Hero 仅首页引入）
    ├── home.html  single.html  list.html  archives.html
    ├── gzh.html  404.html
    └── partials/
        ├── head/head.html     # 只加载 paper CSS（css.Build 指纹）
        ├── footer/custom.html # KaTeX auto-render + 导航 JS（自持内联）
        └── helper/paginator.html
```

### 5.2 CSS（assets/css/paper/，与 study 零交叉）

```
assets/css/paper/
├── main.css        # 入口：@import 以下全部（置顶）
├── tokens.css      # 设计 token（--paper-*/--ink-*/--forest-*）
├── typography.css  # 字体栈与正文排版
├── layout.css      # 导航/容器/Footer
├── components.css  # 条目/标签/按钮/打赏/分页
├── home.css        # Hero/作者定位/首页列表
├── article.css     # 文章页正文元素
├── archive.css     # 归档/分类/标签
└── responsive.css  # 断点统一（1024px / 640px）
```

加载链：head.html → `resources.Get "css/paper/main.css" | css.Build (minify) | fingerprint`。
css.Build（Hugo ≥0.158，本地 0.172.3）用 esbuild 递归处理 @import、自动复制 woff2 并重写 URL。验收 4 点：无残留 @import、woff2 落到 public/、@font-face URL 可访问、指纹随内容变化。
v1 只浅色：`color-scheme: light`，不引 Stack 自动暗色规则。

### 5.3 对 Stack 的功能依赖清单（保留引用，不改源）

- search.json OutputFormat（搜索页数据）
- i18n 翻译资源、partial "helper/icon"
- _markup 渲染钩子：render-image / render-link / render-heading / render-blockquote / render-codeblock-mermaid
- _shortcodes（ox-hugo 文章可能引用）
- 分类/标签 taxonomy、RSS（项目自覆盖 _default/rss.xml）
- KaTeX：jsdelivr CDN + 内联 auto-render（现状保留）

### 5.4 主题命名与现有机制

- theme-select 脚本不改（profile 动态发现）
- .active-theme、hugo.toml.backup 机制照旧；切换随时可回滚
- dark-blue 时代死文件 assets/scss/custom.scss（study 未引用）顺带清理

## 6. 实施阶段与验收

**阶段 0 冻结盘点**：git 提交稳定版；记录 Hugo/Stack 版本；六类基准页截图（首页/典型文章/长公式/归档/搜索/公众号）+ URL 清单。
验收：基准可复核。

**阶段 0.5 技术 Spike**（先验证三个不确定性）：
1. @fontsource-variable/noto-serif-sc 经 css.Build 正确打包（CSS 无残留 import、woff2 进 public/、URL 可访问）
2. css/paper/ 分层导入 + 指纹路径正常
3. 新 baseof 不加载 Stack JS bundle，搜索/KaTeX/汉堡菜单可用
验收：Spike 三问全过，冷缓存记录单页字体下载数。

**阶段 1 设计系统**：tokens/typography/layout + baseof/head/导航/Footer + 统一容器。
验收：study 样式零泄漏；三端视觉基础统一。

**阶段 2 页面重构**：home → single → list → archives → taxonomy/term → about/gzh → search/404（公众号过滤逻辑原样搬运并逐一验证）。
验收：所有页面统一导航与视觉；URL/分页/分类/搜索功能正常。

**阶段 3 阅读体验**：正文 CSS 全元素覆盖 + KaTeX/Chroma/TOC/图片/表格/脚注/引用 + 移动端长公式宽表格。
验收：渲染测试文章 12 项全过；抽查 ≥10 篇真实文章。

**阶段 4 字体性能与部署**：字体管线收尾（OFL 许可证/lock 固定）、CSS 合并压缩指纹、GitHub Pages 资源路径核对、国内访问抽查。
验收：无缺字/无 404/无横向溢出；RSS/搜索正常；可快速回滚。

## 7. 渲染测试文章（12 项验收清单）

在 content-org/ 新建专用测试文档（走正常 ox-hugo 导出，不改导出流程）：
1. 中文长标题与多级标题
2. 中英文混排、粗体、斜体、删除线
3. 行内与独立数学公式
4. 多行公式、矩阵、复杂公式
5. 多语言代码块及行号
6. 图片、图片说明及 ltximg 路径
7. 宽表格与嵌套列表
8. 引用块与分隔线
9. 脚注、上下标与文内锚点
10. TOC 跳转与长标题
11. 外部链接及原始 HTML（details/kbd/mark 等）
12. 移动端公式、代码、图片和表格

## 8. 风险与回滚

| 风险 | 缓解 |
|---|---|
| 重写模板破坏功能（搜索/TOC/公式/菜单） | 依赖清单 5.3 逐项核对；每页面重写后功能回归 |
| 字体长尾缺字 | unicode-range 全字符集分片，不依赖内容扫描 |
| Hugo/Stack 版本漂移 | 改版期间冻结版本，不同时升级两个底座 |
| css.Build 打包异常 | 阶段 0.5 Spike 前置验证 |
| 整体不满意 | ./theme-select study 一键回滚（profile 机制原生支持） |

## 9. 明确不做（YAGNI）

- 深色模式（v2）、深绿城市插画、个人宣言大字区、封面卡片墙
- 数字独立字体（tabular-nums 足够）
- Google Fonts CDN（国内可达性差）
- 字体极致压缩（fonttools 自建管线）

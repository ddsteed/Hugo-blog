# Paper 主题改版实施计划（lizheng.ai 风格第三套 profile）

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 新建第三套 theme-profile `paper`，把博客视觉改版为 lizheng.ai 风格（森林绿×米纸×衬线），写作流程与全部现有功能不变。

**Architecture:** Stack 仅作功能底座（渲染钩子/短码/搜索索引/i18n/icon）；新 profile 拥有全套 layouts 与独立 CSS 设计系统（`assets/css/paper/` 8 文件，css.Build 打包指纹）；中文 Noto Serif SC Variable 官方分片自托管；模板逻辑（公众号过滤等）从 study 原样搬运。

**Tech Stack:** Hugo 0.172.3（css.Build/esbuild）、@fontsource-variable/* 字体包、纯 CSS（无 Sass）、theme-select 机制。

**Spec:** `docs/specs/2026-12-16-lizheng-restyle-design.md`

## Global Constraints

- 写作流程不动：`content-org/` → ox-hugo → `content/post/`，禁止批量改 content front matter
- 不修改 `themes/stack` 源文件（符号链接共享目录）
- 配置与模板只改 `theme-profiles/paper/`，应用走 `./theme-select paper`（项目 CLAUDE.md 规定）
- 公众号过滤判据：标题前缀「公众号：」（全角冒号）；home/list/archives 过滤、gzh 收录、RSS 不过滤
- 设计 token：`--paper-bg:#fbf9f5 --ink-primary:#17151d --forest-primary:#238343 --forest-deep:#0f3d23 --forest-night:#082e27`（全表见 spec §2）
- 正文宽 `--content-width:700px`；页面容器 `--site-width:1140px`；断点 1024px/640px；圆角 2-4px；无阴影
- v1 只浅色：根元素 `color-scheme: light`，不引入 Stack 自动暗色
- KaTeX 走 jsdelivr CDN + 内联 auto-render（现状保留）；禁止全局覆盖 `.katex` 字体
- 中文正文 "Noto Serif SC Variable"，回退 Songti SC/STSong/SimSun；UI "Geist Variable"，system-ui；英文 "Source Serif 4 Variable"，Georgia；代码 JetBrains Mono（沿用 static/fonts）
- 开发验证：`hugo server` 起服务 + headless Chrome 三端截图（1440/820/390）+ curl 功能检查

---

### Task 1: 阶段 0 — 冻结盘点与基准截图

**Files:**
- Create: `docs/baseline-2026-12-16.md`（版本与 URL 记录）
- Create: `/tmp/paper-baseline/`（基准截图，不入库）

**Interfaces:**
- Produces: 基准截图 6 张 + 版本记录，供 Task 12 回归对照

- [ ] **Step 1: 记录版本与 URL**

```bash
hugo version > /tmp/paper-baseline-versions.txt 2>&1
(cd /Users/fengh/Documents/RDS/BLOG/source/themes/stack && git rev-parse HEAD 2>/dev/null || echo "no-git") >> /tmp/paper-baseline-versions.txt
```

写入 `docs/baseline-2026-12-16.md`：Hugo 版本、Stack commit、六类页面 URL（`/`、`/post/金庸小说里我最喜欢的三句话/`、一篇含公式文章、`/archive/`、`/search-page/`、`/gzh/`）。

- [ ] **Step 2: 基准截图（study 主题现状）**

确认 `hugo server` 运行（`curl -s -o /dev/null -w "%{http_code}" http://127.0.0.1:1398/` 应为 200；未运行则 `hugo server --port 1398` 后台启动）。然后：

```bash
C="/Applications/Google Chrome.app/Contents/MacOS/Google Chrome"
mkdir -p /tmp/paper-baseline
for size in "1440,900" "820,1180" "390,844"; do
  W="${size%,*}"; H="${size#*,}"
  "$C" --headless --disable-gpu --screenshot=/tmp/paper-baseline/study-home-$W.png --window-size=$size --hide-scrollbars --virtual-time-budget=8000 "http://127.0.0.1:1398/" 2>/dev/null
done
```

对文章页/归档页各截一张 1440 宽。注意：截图需等页面动画结束，用 `--virtual-time-budget=8000`。

- [ ] **Step 3: Commit**

```bash
git add docs/baseline-2026-12-16.md && git commit -m "docs: paper 改版阶段0基线记录（版本/URL/截图清单）"
```

---

### Task 2: 技术 Spike — 字体包 + css.Build 管线验证

**Files:**
- Create: `package.json`（项目根）
- Create: `assets/css/paper/spike-test.css`（临时，Task 4 删除）
- Modify: `layouts/partials/head/head.html`（临时注入 spike CSS，Task 4 重写）

**Interfaces:**
- Produces: 可用的 npm 依赖清单（三包确切名/版本）；验证过的 css.Build 引用模式：
  `{{ with resources.Get "css/paper/main.css" | css.Build (dict "minify" (not hugo.IsDevelopment)) | fingerprint }}`

- [ ] **Step 1: 安装字体包**

```bash
cd /Users/fengh/Documents/RDS/BLOG/hugo.stack
npm init -y
npm install --save-exact @fontsource-variable/noto-serif-sc @fontsource-variable/source-serif-4 @fontsource-variable/geist
```

Expected: 三个包装入 node_modules/，package-lock.json 生成。若 `@fontsource-variable/geist` 不存在（npm view 已确认存在 5.3.1，若仍报错则用 `@fontsource/geist-sans` 静态包并在计划执行记录中注明）。

- [ ] **Step 2: 写 spike 测试 CSS**

`assets/css/paper/spike-test.css`：

```css
@import "@fontsource-variable/noto-serif-sc/wght.css";
@import "@fontsource-variable/source-serif-4/wght.css";
@import "@fontsource-variable/geist/wght.css";
.spike-probe { color: #238343; font-family: "Noto Serif SC Variable", serif; }
```

- [ ] **Step 3: 临时挂到页面验证**

在 `layouts/partials/head/head.html` 末尾追加（临时）：

```html
{{ $spike := resources.Get "css/paper/spike-test.css" | css.Build (dict "minify" false) }}
{{ with $spike }}<link rel="stylesheet" href="{{ .RelPermalink }}">{{ end }}
```

运行（study 仍在用 assets/css/，spike 注入不影响其样式）：

```bash
hugo --minify -d /tmp/paper-spike-public 2>&1 | tail -5
```

Expected: 构建无 ERROR。检查：

```bash
ls /tmp/paper-spike-public/css/paper/ | head
grep -c "unicode-range" /tmp/paper-spike-public/css/paper/spike-test.css 2>/dev/null || find /tmp/paper-spike-public -name "spike-test*.css" | head -3
```

再检查 woff2 落盘与 URL 可访问：

```bash
find /tmp/paper-spike-public -name "*.woff2" -path "*noto*" | head -3
```

启动临时服务 `python3 -m http.server 1399 -d /tmp/paper-spike-public` 后 `curl -s -o /dev/null -w "%{http_code}" <某个woff2 URL>` 应为 200。若 css.Build 报 import 解析错误：检查 esbuild 是否从 `assets/css/paper/` 向上找到项目根 `node_modules`（Hugo 0.172 支持）；仍失败则回退方案——把三包的 `wght.css` 与 `files/` 目录手工拷贝到 `assets/fonts-vertex/` 并改用相对路径 import（执行时记录实际做法）。

- [ ] **Step 4: 记录冷缓存下载量（手动抽查项）**

`curl -s http://127.0.0.1:1398/ | grep -c "woff2"` 记录首页引用的分片数到执行记录。完整冷缓存实测在 Task 12 用 DevTools 做。

- [ ] **Step 5: 清理 spike 并 Commit**

```bash
git add package.json package-lock.json && git commit -m "build: 引入 fontsource variable 字体包（spike 验证 css.Build 打包）"
```

spike-test.css 与 head.html 临时注入在 Task 4 一并移除/重写。

---

### Task 3: paper profile 骨架与切换

**Files:**
- Create: `theme-profiles/paper/config.toml`
- Create: `theme-profiles/paper/layouts/`（空目录占位，Task 4+ 填充）

**Interfaces:**
- Consumes: study/config.toml 为基础模板
- Produces: `./theme-select paper` 可切换；config 含全部现有菜单/参数

- [ ] **Step 1: 生成 paper config.toml**

复制 study config 并修改头部注释与主题标识：

```bash
cp theme-profiles/study/config.toml theme-profiles/paper/config.toml
```

然后编辑 `theme-profiles/paper/config.toml`：
1. 首行注释改为 `# Paper 主题配置（lizheng.ai 风格：森林绿×米纸×衬线）`
2. `[params.colorScheme]` 节改为 `toggle = false`、`default = "light"`（paper 只浅色）
3. 其余（baseURL/permalinks/menus/params/markup/highlight style=monokai）原样保留

- [ ] **Step 2: 切换验证**

```bash
./theme-select paper && cat .active-theme && hugo --minify -d /tmp/paper-dryrun 2>&1 | grep -E "ERROR|WARN" | head -5; echo "build exit: $?"
```

Expected: `.active-theme` 内容 `paper`；构建零 ERROR（layouts 为空时 Hugo 回退到 Stack 默认模板，页面会变丑但必须能构建——这是切换机制的验证点）。

- [ ] **Step 3: Commit**

```bash
git add theme-profiles/paper/ && git commit -m "feat(paper): 主题 profile 骨架（config 继承 study，light-only）"
```

---

### Task 4: 设计系统核心 — tokens/typography/main + head.html 管线

**Files:**
- Create: `assets/css/paper/tokens.css`
- Create: `assets/css/paper/typography.css`
- Create: `assets/css/paper/main.css`
- Modify: `theme-profiles/paper/layouts/partials/head/head.html`（新建，覆盖根 layouts/）
- Delete: `assets/css/paper/spike-test.css`（Task 2 临时件）

**Interfaces:**
- Consumes: Task 2 的 css.Build 引用模式与字体包
- Produces: token 变量全表（后续所有 CSS 依赖）；`--paper-bg --paper-card --ink-primary --ink-secondary --forest-primary --forest-link --forest-deep --forest-night --forest-pale --paper-on-dark --border-soft --border-default --font-body --font-ui --font-editorial --font-mono --content-width --site-width --radius-small`

- [ ] **Step 1: 写 tokens.css（全文）**

```css
/* Paper 设计 token — lizheng.ai 风格 */
:root {
  color-scheme: light;

  /* 色：米纸 × 墨 × 森林绿 */
  --paper-bg: #fbf9f5;
  --paper-card: #fefdfc;
  --ink-primary: #17151d;
  --ink-secondary: #4b4238;
  --forest-primary: #238343;
  --forest-link: #007a3a;
  --forest-deep: #0f3d23;
  --forest-night: #082e27;
  --forest-pale: #e8efe5;
  --paper-on-dark: #f8f1e4;
  --border-soft: #ede7da;
  --border-default: #e2ddd1;
  --ivory: #f8f5ee;
  --sand: #efe9dc;

  /* 字体 */
  --font-body: "Noto Serif SC Variable", "Songti SC", STSong, SimSun, serif;
  --font-ui: "Geist Variable", system-ui, -apple-system, sans-serif;
  --font-editorial: "Source Serif 4 Variable", Georgia, serif;
  --font-mono: "JetBrains Mono", Menlo, Monaco, Consolas, monospace;

  /* 布局 */
  --content-width: 700px;
  --site-width: 1140px;
  --radius-small: 3px;
  --header-height: 64px;
}
```

- [ ] **Step 2: 写 typography.css（全文）**

```css
/* Paper 排版系统 */
body {
  font-family: var(--font-body);
  font-size: 17px;
  line-height: 1.85;
  color: var(--ink-primary);
  background-color: var(--paper-bg);
  font-kerning: normal;
  font-optical-sizing: auto;
  -webkit-font-smoothing: antialiased;
  font-variant-numeric: tabular-nums;
}

h1, h2, h3, h4, h5, h6 {
  font-family: var(--font-body);
  font-weight: 600;
  line-height: 1.4;
  color: var(--ink-primary);
}

a { color: var(--forest-link); text-decoration: none; }
a:hover { color: var(--forest-primary); text-decoration: underline; text-underline-offset: 3px; }

/* 眉题：小字号大写大字距（lizheng 语言） */
.kicker {
  font-family: var(--font-ui);
  font-size: 13px;
  font-weight: 600;
  letter-spacing: .08em;
  text-transform: uppercase;
  color: var(--forest-primary);
}

code, kbd { font-family: var(--font-mono); }
```

- [ ] **Step 3: 写 main.css 入口 + 删 spike 文件**

```css
/* Paper 主入口 — css.Build 递归打包 */
@import "./tokens.css";
@import "./typography.css";
```

（后续 Task 5-11 逐行追加 layout/components/home/article/archive/responsive 的 @import。）

```bash
rm assets/css/paper/spike-test.css
```

- [ ] **Step 4: 写 paper 的 head.html**

`theme-profiles/paper/layouts/partials/head/head.html`（全文，基于 study 版去掉 fonts.css/main.css 旧引用、去掉 spike 注入）：

```html
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>{{ if .IsHome }}{{ .Site.Title }}{{ else }}{{ .Title }} | {{ .Site.Title }}{{ end }}</title>
<meta name="description" content="{{ with .Description }}{{ . }}{{ else }}{{ .Site.Params.description }}{{ end }}">
<link rel="icon" href="{{ .Site.Params.favicon | relURL }}">

{{/* Paper 设计系统：css.Build 打包 + 生产指纹 */}}
{{ $cssOpts := dict "minify" (not hugo.IsDevelopment) }}
{{ with resources.Get "css/paper/main.css" | css.Build $cssOpts }}
  {{ if hugo.IsDevelopment }}
    <link rel="stylesheet" href="{{ .RelPermalink }}">
  {{ else }}
    {{ with . | fingerprint }}
    <link rel="stylesheet" href="{{ .RelPermalink }}" integrity="{{ .Data.Integrity }}" crossorigin="anonymous">
    {{ end }}
  {{ end }}
{{ end }}

{{/* KaTeX 按需加载（现状保留） */}}
{{ $shouldLoadMath := or .Site.Params.article.math .Params.math }}
{{ if $shouldLoadMath }}
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/katex@0.16.9/dist/katex.min.css">
{{ $katexCSS := resources.Get "css/katex.css" }}
{{ $katexStyle := $katexCSS | resources.Minify | resources.Fingerprint }}
<link rel="stylesheet" href="{{ $katexStyle.RelPermalink }}">
{{ end }}
```

- [ ] **Step 5: 同步并验证 token 生效**

```bash
./theme-select paper
```

确认 hugo server 仍在跑（配置变更会自动重启）。验证：

```bash
curl -s http://127.0.0.1:1398/ | grep -o "paper-bg" | head -1
curl -s http://127.0.0.1:1398/css/paper/main.css | grep -c "forest-primary"
```

Expected: HTML 引用 main.css 且包含 forest-primary 定义。此时页面半成品（baseof 还是 study 的复制品），属预期。

- [ ] **Step 6: Commit**

```bash
git add assets/css/paper/ theme-profiles/paper/ layouts/ && git commit -m "feat(paper): 设计 token 与排版系统 + css.Build 样式管线"
```

---

### Task 5: layout.css + baseof.html — 顶导航/容器/Footer

**Files:**
- Create: `assets/css/paper/layout.css`
- Create: `theme-profiles/paper/layouts/baseof.html`
- Create: `theme-profiles/paper/layouts/partials/footer/custom.html`
- Modify: `assets/css/paper/main.css`（追加 `@import "./layout.css";`）

**Interfaces:**
- Consumes: tokens（--header-height --site-width --font-ui）
- Produces: DOM 约定——`nav.site-nav > .nav-container > a.site-brand + button.hamburger + .nav-menu`；`main.site-main`；`footer.site-footer`；汉堡菜单 JS（三段，自 study 原样搬运：菜单开关/打赏 toggle/TOC toggle）

- [ ] **Step 1: 写 baseof.html（全文）**

```html
<!DOCTYPE html>
<html lang="{{ .Site.Language.Lang }}">
<head>
    {{ partial "head/head.html" . }}
</head>
<body>
    <nav class="site-nav">
        <div class="nav-container">
            <a href="/" class="site-brand">
                <span class="brand-mark">港</span>
                <span class="brand-text">{{ .Site.Title }}</span>
            </a>
            <div class="nav-menu" id="nav-menu">
                {{ range .Site.Menus.main }}
                <a href="{{ .URL }}" class="nav-link">{{ .Name }}</a>
                {{ end }}
            </div>
            <button class="hamburger" id="hamburger-btn" aria-label="打开菜单">
                <span></span><span></span><span></span>
            </button>
        </div>
    </nav>

    <main class="site-main">
        {{ block "main" . }}{{ end }}
    </main>

    <footer class="site-footer">
        <div class="footer-inner">
            <p class="footer-copy">&copy; 2012–{{ now.Year }} {{ .Site.Title }}</p>
            <p class="footer-meta">
                <a href="/index.xml">RSS</a>
                <span class="footer-sep">·</span>
                <a href="https://github.com/ddsteed">GitHub</a>
            </p>
        </div>
    </footer>

    {{ partial "footer/custom.html" . }}
</body>
</html>
```

- [ ] **Step 2: 写 layout.css（全文）**

```css
/* Paper 布局：导航 / 容器 / Footer */
.site-nav {
  position: sticky;
  top: 0;
  z-index: 100;
  background: rgba(251, 249, 245, .92);
  backdrop-filter: blur(8px);
  border-bottom: 1px solid var(--border-soft);
}

.nav-container {
  max-width: var(--site-width);
  margin: 0 auto;
  height: var(--header-height);
  padding: 0 24px;
  display: flex;
  align-items: center;
  gap: 32px;
}

.site-brand {
  display: flex;
  align-items: center;
  gap: 10px;
  color: var(--ink-primary);
  text-decoration: none;
}

.site-brand .brand-mark {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 32px;
  height: 32px;
  border-radius: var(--radius-small);
  background: var(--forest-deep);
  color: var(--paper-on-dark);
  font-size: 17px;
  font-weight: 600;
}

.site-brand .brand-text {
  font-family: var(--font-body);
  font-size: 17px;
  font-weight: 600;
  letter-spacing: .02em;
}

.nav-menu {
  display: flex;
  align-items: center;
  gap: 26px;
  margin-left: auto;
}

.nav-link {
  font-family: var(--font-ui);
  font-size: 15px;
  font-weight: 500;
  color: var(--ink-secondary);
  text-decoration: none;
  padding: 4px 0;
  border-bottom: 2px solid transparent;
}

.nav-link:hover {
  color: var(--ink-primary);
  border-bottom-color: var(--forest-primary);
  text-decoration: none;
}

.hamburger {
  display: none;
  flex-direction: column;
  gap: 5px;
  background: none;
  border: none;
  padding: 8px;
  cursor: pointer;
}

.hamburger span {
  width: 20px;
  height: 1.5px;
  background: var(--ink-primary);
  transition: transform .2s ease, opacity .2s ease;
}

.hamburger.active span:nth-child(1) { transform: translateY(6.5px) rotate(45deg); }
.hamburger.active span:nth-child(2) { opacity: 0; }
.hamburger.active span:nth-child(3) { transform: translateY(-6.5px) rotate(-45deg); }

.site-main { min-height: calc(100vh - var(--header-height)); }

.site-footer {
  border-top: 1px solid var(--border-soft);
  margin-top: 64px;
  padding: 32px 24px;
}

.footer-inner {
  max-width: var(--site-width);
  margin: 0 auto;
  display: flex;
  justify-content: space-between;
  align-items: baseline;
  flex-wrap: wrap;
  gap: 8px;
}

.footer-copy, .footer-meta {
  font-family: var(--font-ui);
  font-size: 13.5px;
  color: var(--ink-secondary);
}

.footer-meta a { color: var(--ink-secondary); }
.footer-meta a:hover { color: var(--forest-link); }
.footer-sep { margin: 0 6px; }

@media (max-width: 1023px) {
  .nav-container { padding: 0 20px; gap: 20px; }
  .nav-menu { gap: 20px; }
}

@media (max-width: 639px) {
  .hamburger { display: flex; margin-left: auto; }
  .nav-menu {
    display: none;
    position: absolute;
    top: var(--header-height);
    left: 0;
    right: 0;
    flex-direction: column;
    align-items: stretch;
    gap: 0;
    margin: 0;
    background: var(--paper-bg);
    border-bottom: 1px solid var(--border-soft);
    padding: 8px 20px 16px;
  }
  .nav-menu.active { display: flex; }
  .nav-link { padding: 12px 0; border-bottom: none; font-size: 16px; }
}
```

- [ ] **Step 3: 写 footer/custom.html（全文，JS 自 study 原样搬运）**

```html
{{/* KaTeX 按需加载（现状保留） */}}
{{ $shouldLoadMath := or .Site.Params.article.math .Params.math }}
{{ if $shouldLoadMath }}
<script src="https://cdn.jsdelivr.net/npm/katex@0.16.9/dist/katex.min.js" defer></script>
<script src="https://cdn.jsdelivr.net/npm/katex@0.16.9/dist/contrib/auto-render.min.js" defer></script>
<script>
document.addEventListener('DOMContentLoaded', function() {
  renderMathInElement(document.body, {
    delimiters: [
      {left: '$$', right: '$$', display: true},
      {left: '\\[', right: '\\]', display: true},
      {left: '$', right: '$', display: false},
      {left: '\\(', right: '\\)', display: false}
    ],
    throwOnError: false
  });
});
</script>
{{ end }}

{{/* Paper 交互：汉堡菜单 / 打赏 / TOC（逻辑自 study 搬运） */}}
<script>
(function() {
  const hamburger = document.getElementById('hamburger-btn');
  const menu = document.getElementById('nav-menu');
  if (hamburger && menu) {
    hamburger.addEventListener('click', function() {
      hamburger.classList.toggle('active');
      menu.classList.toggle('active');
    });
    document.addEventListener('click', function(e) {
      if (!hamburger.contains(e.target) && !menu.contains(e.target)) {
        hamburger.classList.remove('active');
        menu.classList.remove('active');
      }
    });
    menu.querySelectorAll('a').forEach(function(link) {
      link.addEventListener('click', function() {
        hamburger.classList.remove('active');
        menu.classList.remove('active');
      });
    });
  }

  const tipToggle = document.getElementById('tip-toggle');
  const tipQrCodes = document.getElementById('tip-qr-codes');
  if (tipToggle && tipQrCodes) {
    tipToggle.addEventListener('click', function() {
      const isHidden = tipQrCodes.style.display === 'none';
      tipQrCodes.style.display = isHidden ? 'flex' : 'none';
      tipToggle.querySelector('.tip-text').textContent = isHidden ? '收起' : '赞赏';
    });
  }

  const tocToggle = document.getElementById('toc-toggle');
  const tocContent = document.getElementById('toc-content');
  if (tocToggle && tocContent) {
    if (window.innerWidth <= 1024) {
      tocToggle.classList.add('collapsed');
      tocContent.classList.add('hidden');
    }
    tocToggle.addEventListener('click', function() {
      tocToggle.classList.toggle('collapsed');
      tocContent.classList.toggle('hidden');
    });
  }
})();
</script>
```

- [ ] **Step 4: main.css 追加 import，同步验证**

main.css 追加一行 `@import "./layout.css";`（import 必须全在文件顶部区块）。

```bash
./theme-select paper && sleep 2
curl -s http://127.0.0.1:1398/ | grep -c "site-nav"
```

Expected: 首页 HTML 含 site-nav。三端截图检查导航：

```bash
C="/Applications/Google Chrome.app/Contents/MacOS/Google Chrome"
"$C" --headless --disable-gpu --screenshot=/tmp/paper-t5-desktop.png --window-size=1440,900 --hide-scrollbars --virtual-time-budget=8000 "http://127.0.0.1:1398/" 2>/dev/null
"$C" --headless --disable-gpu --screenshot=/tmp/paper-t5-mobile.png --window-size=390,844 --hide-scrollbars --virtual-time-budget=8000 "http://127.0.0.1:1398/" 2>/dev/null
```

Read 两张截图目视验收：桌面横排导航（「港」绿块标识 + 站名 + 菜单）、手机汉堡按钮出现（菜单点击展开属 JS，静态截图看到按钮即可）。

- [ ] **Step 5: Commit**

```bash
git add assets/css/paper/ theme-profiles/paper/ layouts/ && git commit -m "feat(paper): 顶导航/容器/Footer 布局与交互脚本"
```

---

### Task 6: home.css + home.html — 港意象 Hero + 作者定位 + 文章列表

**Files:**
- Create: `assets/css/paper/home.css`
- Create: `theme-profiles/paper/layouts/home.html`
- Modify: `assets/css/paper/main.css`（追加 `@import "./home.css";`）

**Interfaces:**
- Consumes: layout 的 baseof 骨架；tokens 全表；公众号过滤逻辑（自 study home.html 搬运：`hasPrefix .Title "公众号："`）
- Produces: 首页 DOM——`.home-hero`（深绿渐变）+ `.home-intro`（作者定位）+ `.home-posts`（编辑部式列表）+ `.home-archive-link`

- [ ] **Step 1: 写 home.html（全文）**

```html
{{ define "main" }}
<div class="home-page">
    <section class="home-hero">
        <div class="hero-inner">
            <p class="hero-kicker">PHYSICS · EDUCATION · AI</p>
            <h1 class="hero-title">点点马的逍遥港</h1>
            <p class="hero-subtitle">在思想的航程中，记录值得停留的风景。</p>
            <div class="hero-rule" aria-hidden="true"><span class="hero-mark">⚓</span></div>
        </div>
    </section>

    <div class="home-container">
        <section class="home-intro">
            <p class="intro-kicker">ABOUT THIS HARBOUR</p>
            <p class="intro-text">
                一个自由自在的狐狸驻留的港口：F-Ai 工作室联合创始人，物理学博士与教授，
                在物理、教育与 AI 之间记录思考。
            </p>
        </section>

        <section class="home-posts">
            <p class="posts-kicker">RECENT POSTS</p>
            <h2 class="posts-title">最近的文字</h2>
            {{ $pages := where .Site.RegularPages "Type" "post" }}
            {{ $recent := slice }}
            {{ range $pages }}
                {{ if not (hasPrefix .Title "公众号：") }}
                    {{ $recent = $recent | append . }}
                {{ end }}
            {{ end }}
            <div class="post-list">
                {{ range first 10 $recent }}
                <article class="post-entry">
                    <a href="{{ .RelPermalink }}" class="entry-link">
                        <time class="entry-date" datetime="{{ .Date.Format "2006-01-02" }}">
                            {{ .Date.Format "Jan 02 · 2006" }}
                        </time>
                        <h3 class="entry-title">{{ .Title }}</h3>
                        {{ with .Description }}
                        <p class="entry-summary">{{ . }}</p>
                        {{ end }}
                        <p class="entry-meta">
                            {{ with .Params.categories }}{{ range . }}<span class="entry-cat">{{ . }}</span>{{ end }}{{ end }}
                            <span class="entry-reading">{{ .ReadingTime }} min</span>
                        </p>
                    </a>
                </article>
                {{ end }}
            </div>
            <div class="home-archive-link">
                <a href="/archive/">全部文章与归档 →</a>
            </div>
        </section>
    </div>
</div>
{{ end }}
```

- [ ] **Step 2: 写 home.css（全文）**

```css
/* Paper 首页：港意象 Hero + 作者定位 + 编辑部式列表 */
.home-hero {
  background: linear-gradient(160deg, var(--forest-deep) 0%, var(--forest-night) 100%);
  color: var(--paper-on-dark);
}

.hero-inner {
  max-width: var(--site-width);
  margin: 0 auto;
  padding: 44px 24px 40px;
  text-align: center;
}

.hero-kicker {
  font-family: var(--font-ui);
  font-size: 12px;
  font-weight: 600;
  letter-spacing: .16em;
  color: var(--forest-pale);
  opacity: .8;
  margin-bottom: 14px;
}

.hero-title {
  font-family: var(--font-body);
  font-size: clamp(30px, 5vw, 46px);
  font-weight: 600;
  letter-spacing: .06em;
  color: var(--paper-on-dark);
  margin: 0 0 12px;
}

.hero-subtitle {
  font-family: var(--font-body);
  font-size: clamp(15px, 2vw, 17px);
  color: var(--paper-on-dark);
  opacity: .82;
  letter-spacing: .04em;
}

.hero-rule {
  margin: 22px auto 0;
  max-width: 280px;
  display: flex;
  align-items: center;
  gap: 12px;
}

.hero-rule::before, .hero-rule::after {
  content: "";
  flex: 1;
  height: 1px;
  background: rgba(248, 241, 228, .28);
}

.hero-mark { font-size: 14px; opacity: .75; }

.home-container {
  max-width: var(--content-width);
  margin: 0 auto;
  padding: 40px 24px 0;
}

.home-intro {
  padding: 20px 0 28px;
  border-bottom: 1px solid var(--border-default);
}

.intro-kicker, .posts-kicker {
  font-family: var(--font-ui);
  font-size: 12px;
  font-weight: 600;
  letter-spacing: .14em;
  color: var(--forest-primary);
  margin-bottom: 8px;
}

.intro-text {
  font-size: 16.5px;
  line-height: 1.8;
  color: var(--ink-secondary);
  margin: 0;
}

.home-posts { padding-top: 36px; }

.posts-title {
  font-size: 22px;
  font-weight: 600;
  margin: 0 0 20px;
}

.post-list { display: flex; flex-direction: column; }

.post-entry { border-bottom: 1px solid var(--border-soft); }

.entry-link {
  display: block;
  padding: 22px 0;
  color: inherit;
  text-decoration: none;
}

.entry-link:hover { text-decoration: none; }
.entry-link:hover .entry-title { color: var(--forest-link); }

.entry-date {
  font-family: var(--font-ui);
  font-size: 12.5px;
  letter-spacing: .06em;
  color: var(--ink-secondary);
  display: block;
  margin-bottom: 6px;
}

.entry-title {
  font-family: var(--font-body);
  font-size: 20px;
  font-weight: 600;
  line-height: 1.45;
  color: var(--ink-primary);
  margin: 0 0 6px;
  transition: color .15s ease;
}

.entry-summary {
  font-size: 15px;
  line-height: 1.7;
  color: var(--ink-secondary);
  margin: 0 0 8px;
  display: -webkit-box;
  -webkit-line-clamp: 1;
  -webkit-box-orient: vertical;
  overflow: hidden;
}

.entry-meta {
  font-family: var(--font-ui);
  font-size: 13px;
  color: var(--ink-secondary);
  display: flex;
  gap: 14px;
  margin: 0;
}

.entry-cat {
  color: var(--forest-link);
  letter-spacing: .04em;
}

.home-archive-link {
  padding: 24px 0 8px;
  text-align: center;
}

.home-archive-link a {
  font-family: var(--font-ui);
  font-size: 14.5px;
  font-weight: 500;
  color: var(--forest-link);
  letter-spacing: .02em;
}

@media (max-width: 639px) {
  .hero-inner { padding: 34px 20px 30px; }
  .home-container { padding: 30px 20px 0; }
  .entry-title { font-size: 18px; }
  .entry-summary { display: none; }
}
```

- [ ] **Step 3: 同步 + 三端截图验收**

```bash
./theme-select paper && sleep 2
C="/Applications/Google Chrome.app/Contents/MacOS/Google Chrome"
for pair in "1440,900:desktop" "820,1180:tablet" "390,844:mobile"; do
  size="${pair%:*}"; name="${pair#*:}"
  "$C" --headless --disable-gpu --screenshot=/tmp/paper-t6-$name.png --window-size=$size --hide-scrollbars --virtual-time-budget=8000 "http://127.0.0.1:1398/" 2>/dev/null
done
```

Read 三张截图。验收点：①Hero 深绿渐变+米色宋体站名+眉题+细线锚标 ②作者定位一句陈述+细分隔线 ③文章列表日期眉题+衬线标题+meta，无卡片无阴影 ④手机端 Hero 变矮、摘要隐藏。首页不含公众号文章：

```bash
curl -s http://127.0.0.1:1398/ | grep -c "公众号："
```

Expected: 0。

- [ ] **Step 4: Commit**

```bash
git add assets/css/paper/ theme-profiles/paper/ layouts/ && git commit -m "feat(paper): 首页港意象 Hero + 编辑部式文章列表（含公众号过滤）"
```

---

### Task 7: single.html + article.css — 文章页版式

**Files:**
- Create: `theme-profiles/paper/layouts/single.html`
- Create: `assets/css/paper/article.css`（本任务写版式骨架；渲染元素补全在 Task 9）
- Modify: `assets/css/paper/main.css`（追加 `@import "./article.css";`）

**Interfaces:**
- Consumes: baseof/footer JS（tip-toggle/toc-toggle id 契约）；tokens
- Produces: 文章页 DOM——`.article-page > .article-head + .article-body + .article-foot`；`.article-toc`（桌面右浮动/移动折叠）

- [ ] **Step 1: 写 single.html（全文，功能元素自 study 搬运）**

```html
{{ define "main" }}
<div class="article-page">
    <article class="article">
        <header class="article-head">
            {{ with .Params.categories }}
            <p class="article-kicker">{{ range . }}{{ . }}{{ end }}</p>
            {{ end }}
            <h1 class="article-title">{{ .Title }}</h1>
            <p class="article-meta">
                <time datetime="{{ .Date.Format "2006-01-02" }}">{{ .Date.Format "2006年1月2日" }}</time>
                {{ if .Site.Params.article.readingTime }}
                <span class="meta-sep">·</span><span>{{ .ReadingTime }} 分钟</span>
                {{ end }}
                {{ if .Site.Params.article.wordcount }}
                <span class="meta-sep">·</span><span>{{ .WordCount }} 字</span>
                {{ end }}
            </p>
        </header>

        <div class="article-body">
            {{ .Content }}
        </div>

        <footer class="article-foot">
            {{ with .Params.tags }}
            <div class="article-tags">
                {{ range . }}<a href="{{ "/tags/" | relURL }}{{ . | urlize }}/" class="tag-chip">#{{ . }}</a>{{ end }}
            </div>
            {{ end }}

            {{ if .Site.Params.article.tip.enabled }}
            <div class="article-tip">
                <button class="tip-toggle" id="tip-toggle">
                    <span class="tip-icon">☕</span>
                    <span class="tip-text">赞赏</span>
                </button>
                <div class="tip-qr-codes" id="tip-qr-codes" style="display: none;">
                    <p class="tip-caption">If you like it, buy me a coffee</p>
                    <div class="tip-qr-item">
                        <img src="{{ .Site.Params.article.tip.wechat | relURL }}" alt="WeChat" class="tip-image">
                        <span class="tip-label">微信</span>
                    </div>
                    <div class="tip-qr-item">
                        <img src="{{ .Site.Params.article.tip.alipay | relURL }}" alt="Alipay" class="tip-image">
                        <span class="tip-label">支付宝</span>
                    </div>
                </div>
            </div>
            {{ end }}

            <nav class="article-nav">
                {{ with .PrevInSection }}
                <a class="nav-prev" href="{{ .RelPermalink }}">
                    <span class="nav-label">← 上一篇</span>
                    <span class="nav-title">{{ .Title }}</span>
                </a>
                {{ end }}
                {{ with .NextInSection }}
                <a class="nav-next" href="{{ .RelPermalink }}">
                    <span class="nav-label">下一篇 →</span>
                    <span class="nav-title">{{ .Title }}</span>
                </a>
                {{ end }}
            </nav>
        </footer>
    </article>

    {{ $toc := .TableOfContents }}
    {{ if and .Site.Params.article.toc (findRE "<li" $toc) }}
    <aside class="article-toc" id="article-toc">
        <button class="toc-toggle" id="toc-toggle" aria-label="切换目录">
            <span class="toc-icon">≡</span><span class="toc-label">目录</span>
        </button>
        <div class="toc-content" id="toc-content">
            {{ .TableOfContents }}
        </div>
    </aside>
    {{ end }}
</div>
{{ end }}
```

- [ ] **Step 2: 写 article.css（版式骨架）**

```css
/* Paper 文章页：版式骨架（渲染元素补全见 Task 9） */
.article-page {
  max-width: var(--site-width);
  margin: 0 auto;
  padding: 40px 24px 0;
  position: relative;
}

.article {
  max-width: var(--content-width);
  margin: 0 auto;
}

.article-head {
  padding: 16px 0 28px;
  border-bottom: 1px solid var(--border-default);
  margin-bottom: 32px;
  text-align: center;
}

.article-kicker {
  font-family: var(--font-ui);
  font-size: 12.5px;
  font-weight: 600;
  letter-spacing: .12em;
  color: var(--forest-primary);
  margin-bottom: 12px;
}

.article-title {
  font-size: clamp(24px, 4vw, 32px);
  font-weight: 600;
  line-height: 1.35;
  margin: 0 0 14px;
}

.article-meta {
  font-family: var(--font-ui);
  font-size: 13.5px;
  color: var(--ink-secondary);
  margin: 0;
}

.meta-sep { margin: 0 8px; opacity: .6; }

.article-foot {
  margin-top: 48px;
  padding-top: 24px;
  border-top: 1px solid var(--border-default);
}

.article-tags { display: flex; flex-wrap: wrap; gap: 10px; margin-bottom: 28px; }

.tag-chip {
  font-family: var(--font-ui);
  font-size: 13px;
  color: var(--ink-secondary);
  border: 1px solid var(--border-default);
  border-radius: var(--radius-small);
  padding: 3px 10px;
  text-decoration: none;
}

.tag-chip:hover {
  color: var(--forest-link);
  border-color: var(--forest-primary);
  text-decoration: none;
}

.article-tip { text-align: center; margin-bottom: 36px; }

.tip-toggle {
  font-family: var(--font-ui);
  font-size: 14px;
  display: inline-flex;
  align-items: center;
  gap: 8px;
  background: none;
  border: 1px solid var(--border-default);
  border-radius: var(--radius-small);
  padding: 8px 18px;
  cursor: pointer;
  color: var(--ink-secondary);
}

.tip-toggle:hover { border-color: var(--forest-primary); color: var(--forest-link); }

.tip-qr-codes {
  justify-content: center;
  gap: 28px;
  margin-top: 18px;
  flex-wrap: wrap;
}

.tip-caption { font-size: 13.5px; color: var(--ink-secondary); width: 100%; }
.tip-qr-item { display: flex; flex-direction: column; align-items: center; gap: 6px; }
.tip-image { width: 140px; height: 140px; border: 1px solid var(--border-soft); }
.tip-label { font-size: 13px; color: var(--ink-secondary); }

.article-nav {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 16px;
}

.article-nav a {
  display: flex;
  flex-direction: column;
  gap: 4px;
  border: 1px solid var(--border-soft);
  border-radius: var(--radius-small);
  padding: 14px 16px;
  text-decoration: none;
}

.article-nav .nav-label {
  font-family: var(--font-ui);
  font-size: 12px;
  letter-spacing: .08em;
  color: var(--ink-secondary);
}

.article-nav .nav-title {
  font-family: var(--font-body);
  font-size: 15px;
  font-weight: 600;
  color: var(--ink-primary);
  display: -webkit-box;
  -webkit-line-clamp: 1;
  -webkit-box-orient: vertical;
  overflow: hidden;
}

.article-nav a:hover { border-color: var(--forest-primary); text-decoration: none; }
.nav-next { text-align: right; }

/* TOC：桌面右浮动，≤1024px 折叠到正文前 */
.article-toc {
  position: absolute;
  top: 56px;
  right: 0;
  width: 240px;
}

.toc-toggle {
  display: none;
  font-family: var(--font-ui);
  font-size: 14px;
  align-items: center;
  gap: 6px;
  background: none;
  border: 1px solid var(--border-default);
  border-radius: var(--radius-small);
  padding: 6px 12px;
  cursor: pointer;
  color: var(--ink-secondary);
}

.toc-content { font-size: 13.5px; }
.toc-content ul { list-style: none; padding-left: 0; }
.toc-content ul ul { padding-left: 14px; }
.toc-content li { margin: 6px 0; }
.toc-content a {
  color: var(--ink-secondary);
  font-family: var(--font-ui);
  text-decoration: none;
  border-left: 2px solid transparent;
  padding-left: 10px;
  display: block;
}
.toc-content a:hover { color: var(--forest-link); border-left-color: var(--forest-primary); }

@media (max-width: 1280px) {
  .article-toc { position: static; width: auto; margin: 0 auto; max-width: var(--content-width); padding: 0 0 16px; }
  .toc-toggle { display: inline-flex; }
  .toc-content.hidden { display: none; }
}

@media (max-width: 639px) {
  .article-page { padding: 28px 20px 0; }
  .article-nav { grid-template-columns: 1fr; }
  .nav-next { text-align: left; }
}
```

- [ ] **Step 3: 同步 + 截图验收**

```bash
./theme-select paper && sleep 2
C="/Applications/Google Chrome.app/Contents/MacOS/Google Chrome"
POST_URL=$(curl -s http://127.0.0.1:1398/ | grep -oE 'href="/post/[^"]+"' | head -1 | sed 's/href="//;s/"//')
"$C" --headless --disable-gpu --screenshot=/tmp/paper-t7-post.png --window-size=1440,1200 --hide-scrollbars --virtual-time-budget=8000 "http://127.0.0.1:1398$POST_URL" 2>/dev/null
"$C" --headless --disable-gpu --screenshot=/tmp/paper-t7-post-mobile.png --window-size=390,900 --hide-scrollbars --virtual-time-budget=8000 "http://127.0.0.1:1398$POST_URL" 2>/dev/null
```

Read 截图。验收点：①居中眉题+标题+meta ②正文窄栏衬线 ③标签 chip + 赞赏按钮 + 上下篇 ④手机端 TOC 折叠按钮出现、上下篇单列。

- [ ] **Step 4: Commit**

```bash
git add assets/css/paper/ theme-profiles/paper/ layouts/ && git commit -m "feat(paper): 文章页版式（窄栏正文/TOC 折叠/打赏/上下篇）"
```

---

### Task 8: 渲染测试文章（12 项）与 article.css 元素补全

**Files:**
- Create: `content-org/all-posts-render-test.org`
- Modify: `assets/css/paper/article.css`（追加渲染元素节）

**Interfaces:**
- Consumes: content/ 由用户在 Emacs 导出（`M-x ox-hugo-export-this-to-md`；若 Emacs 不可用，提示 F1 执行导出，或由执行者用 hugo new 临时 markdown 放 content/post/ 渲染测试并在结束后删除——优先走 org 流程）
- Produces: 一篇覆盖 12 项渲染元素的测试文章页 URL

- [ ] **Step 1: 写测试 org 文件（骨架，12 节全覆盖）**

`content-org/all-posts-render-test.org`（DRAFT 状态 `#+hugo: draft: true` 以免进生产 RSS；验收时本地渲染）：

```org
#+hugo_base_dir: ../
#+hugo_section: /post/
#+options: author:nil
#+options: ^:nil
#+options: tex:t
#+startup: inlineimages
#+hugo: draft: true

* TODO 渲染测试：全元素验收                                             :@测试:
CLOSED: [2026-12-16 Tue 22:00]
:PROPERTIES:
:EXPORT_FILE_NAME: render-test-full
:END:
** 中文长标题与多级标题
这是一段包含*粗体*、/斜体/、~代码~与=删除线字面=的中文正文，混排 English words 与数字 42。
** 行内与独立公式
行内质能关系 $E = mc^2$，以及独立公式：
\[
\int_{-\infty}^{\infty} e^{-x^2} \, dx = \sqrt{\pi}
\]
** 多行公式与矩阵
$$
\begin{pmatrix} a & b \\ c & d \end{pmatrix}
\begin{pmatrix} x \\ y \end{pmatrix}
=
\begin{pmatrix} ax+by \\ cx+dy \end{pmatrix}
$$
** 代码块与行号
#+begin_src python :lineNumbers yes
def harbour(name: str) -> str:
    """返回问候语。"""
    return f"欢迎来到 {name}"
#+end_src
** 图片与说明
（用 static/img 已有图片，如 /img/fox.png）
#+caption: 一只狐狸
[[/img/fox.png]]
** 表格与嵌套列表
| 概念 | 含义 | 示例 |
|---+---+---|
| 眉题 | 小字大写字距 | RECENT POSTS |
- 一层
  - 二层嵌套
    - 三层嵌套
** 引用与分隔线
#+begin_quote
克制的视觉比丰富的装饰更重要。
#+end_quote
----
** 脚注与上下标
水的密度是 1.0 g/cm[fn:1]，H\subscript{2}O 与 10\superscript{3}。
[fn:1] 标准大气压下 4°C。
** 外部链接与原始 HTML
[[https://gohugo.io][Hugo 官网]]

#+begin_details
#+begin_summary
点开看隐藏内容
#+end_summary
details 内容
#+end_details
```

- [ ] **Step 2: 导出并确认 Hugo 渲染**

请 F1 在 Emacs 执行 `M-x ox-hugo-export-this-to-md`（或执行者以 hugo 临时 md 替代）。确认 `content/post/render-test-full.md` 存在后截图：

```bash
C="/Applications/Google Chrome.app/Contents/MacOS/Google Chrome"
"$C" --headless --disable-gpu --screenshot=/tmp/paper-t8-render.png --window-size=1440,4000 --hide-scrollbars --virtual-time-budget=12000 "http://127.0.0.1:1398/post/render-test-full/" 2>/dev/null
```

- [ ] **Step 3: article.css 追加渲染元素节（12 项覆盖）**

在 article.css 末尾追加：

```css
/* ---- 正文渲染元素（ox-hugo 输出全覆盖） ---- */
.article-body h2 { font-size: 22px; margin: 36px 0 16px; padding-bottom: 8px; border-bottom: 1px solid var(--border-soft); }
.article-body h3 { font-size: 18.5px; margin: 28px 0 12px; }
.article-body h4 { font-size: 16.5px; margin: 24px 0 10px; }
.article-body p { margin: 0 0 1em; }
.article-body strong { font-weight: 600; }
.article-body img { max-width: 100%; height: auto; display: block; margin: 20px auto; border: 1px solid var(--border-soft); }
.article-body figcaption { font-size: 13.5px; color: var(--ink-secondary); text-align: center; margin: -8px 0 20px; }
.article-body blockquote {
  margin: 20px 0; padding: 8px 20px;
  border-left: 3px solid var(--forest-primary);
  color: var(--ink-secondary);
  background: var(--paper-card);
}
.article-body hr { border: none; border-top: 1px solid var(--border-default); margin: 36px auto; width: 60%; }
.article-body ul, .article-body ol { padding-left: 1.6em; margin: 0 0 1em; }
.article-body li { margin: 4px 0; }
.article-body table { width: 100%; border-collapse: collapse; margin: 20px 0; font-size: 15px; display: block; overflow-x: auto; }
.article-body th { font-family: var(--font-ui); font-size: 13.5px; letter-spacing: .04em; text-align: left; }
.article-body th, .article-body td { padding: 8px 12px; border-bottom: 1px solid var(--border-default); }
.article-body thead { border-bottom: 2px solid var(--border-default); }
.article-body dl { margin: 16px 0; }
.article-body dt { font-weight: 600; margin-top: 12px; }
.article-body dd { margin: 4px 0 0 1.5em; color: var(--ink-secondary); }
.article-body sup, .article-body sub { font-size: 75%; line-height: 0; }
.article-body .footnotes { font-size: 14px; color: var(--ink-secondary); border-top: 1px solid var(--border-soft); margin-top: 32px; padding-top: 16px; }
.article-body :not(.katex-display) > .katex { font-size: 1.05em; }
.article-body .katex-display { margin: 24px 0; overflow-x: auto; overflow-y: hidden; padding: 4px 0; }
/* Chroma 代码块（table 行号结构与普通结构都覆盖） */
.article-body .highlight { margin: 20px 0; border: 1px solid var(--border-soft); border-radius: var(--radius-small); overflow: hidden; }
.article-body .highlight pre { margin: 0; padding: 14px 16px; overflow-x: auto; font-size: 14px; line-height: 1.6; background: #f6f3ec; }
.article-body .highlight table { display: table; width: 100%; border: none; margin: 0; font-size: 14px; }
.article-body .highlight td { border: none; padding: 0; }
.article-body .highlight .lnt, .article-body .highlight .ln { padding: 0 8px 0 12px; color: #a09a8c; white-space: pre; user-select: none; }
.article-body code { background: var(--ivory); border: 1px solid var(--border-soft); border-radius: 2px; padding: 1px 5px; font-size: .88em; }
.article-body .highlight code { background: none; border: none; padding: 0; }
```

- [ ] **Step 4: 对照 12 项清单逐项截图核验**

Read `/tmp/paper-t8-render.png`（全页长图），按 spec §7 清单 12 项逐一核对：标题层级/混排/行内公式/矩阵/代码行号/图片说明/宽表格横向滚动/引用/脚注上下标/TOC 链接/外链与 details/无横向溢出。发现问题就地修 article.css 后重截。

- [ ] **Step 5: Commit**

```bash
git add content-org/all-posts-render-test.org assets/css/paper/article.css && git commit -m "feat(paper): 渲染测试文章与正文全元素样式（12 项）"
```

---

### Task 9: archive.css + 归档/分类/标签/公众号/404/搜索页

**Files:**
- Create: `assets/css/paper/archive.css`
- Create: `theme-profiles/paper/layouts/archives.html` `gzh.html` `list.html` `404.html`
- Copy: `theme-profiles/study/layouts/page/search.html` → `theme-profiles/paper/layouts/page/search.html`（原样搬运，功能页不动视觉逻辑）
- Copy: `theme-profiles/study/layouts/partials/helper/paginator.html` → `theme-profiles/paper/layouts/partials/helper/paginator.html`
- Modify: `assets/css/paper/main.css`（追加 `@import "./archive.css";`）

**Interfaces:**
- Consumes: 模板逻辑全部自 study 搬运（年份分组、taxonomy 计数过滤、gzh 收集、search 页契约：`OutputFormats.Get "json"` + data-json）
- Produces: 其余全部页面

- [ ] **Step 1: 写 archives.html / gzh.html**

两文件逻辑自 study 原样搬运（GroupByDate + hasPrefix 过滤），仅去掉模板内 `<style>` 块（样式移入 archive.css），类名保留 study 原名以减少差异：`archive-page/archive-header/archive-year/year-title/year-count/year-posts/archive-post/archive-link/archive-date/archive-title`。gzh 标题改「公众号文章」保留。

- [ ] **Step 2: 写 list.html / 404.html**

list.html 逻辑自 study 原样搬运（IsHome 分支可删——home.html 已接管首页，仅保留 taxonomy 与 term 分支及过滤），类名沿用 `list-page/section-title/posts-list/post-preview/post-title/post-date/taxonomy-list/taxonomy-item/taxonomy-count`。404.html 结构自 study 搬运（404/error-page/error-title/error-message/error-link），去掉内联样式移入 archive.css。

- [ ] **Step 3: 写 archive.css（全文覆盖上述类名 + 分页）**

```css
/* Paper 归档/分类/标签/404/分页 */
.archive-page, .list-page {
  max-width: var(--content-width);
  margin: 0 auto;
  padding: 40px 24px 0;
}

.archive-header { margin-bottom: 28px; padding-bottom: 16px; border-bottom: 1px solid var(--border-default); }
.archive-header h1, .section-title { font-size: 24px; font-weight: 600; margin: 0; }

.archive-year { margin-bottom: 28px; }
.year-title {
  font-size: 19px; font-weight: 600; color: var(--forest-primary);
  display: flex; align-items: baseline; gap: 14px; margin: 0 0 12px;
}
.year-count { font-family: var(--font-ui); font-size: 13px; font-weight: 400; color: var(--ink-secondary); }
.year-posts { display: flex; flex-direction: column; }
.archive-post { padding: 10px 0; border-bottom: 1px solid var(--border-soft); }
.archive-link { display: flex; align-items: baseline; gap: 16px; text-decoration: none; }
.archive-date { font-family: var(--font-ui); font-size: 13.5px; color: var(--ink-secondary); min-width: 64px; }
.archive-title { font-family: var(--font-body); font-size: 16.5px; color: var(--ink-primary); }
.archive-link:hover .archive-title { color: var(--forest-link); }

.list-header { margin-bottom: 24px; }
.section-description { color: var(--ink-secondary); font-size: 15.5px; }
.taxonomy-list { display: grid; grid-template-columns: 1fr 1fr; gap: 12px; }
.taxonomy-item { border: 1px solid var(--border-soft); border-radius: var(--radius-small); }
.taxonomy-link { display: flex; justify-content: space-between; align-items: baseline; padding: 14px 16px; text-decoration: none; }
.taxonomy-title { font-size: 16px; font-weight: 600; color: var(--ink-primary); margin: 0; }
.taxonomy-count { font-family: var(--font-ui); font-size: 13px; color: var(--ink-secondary); }
.taxonomy-link:hover { border-color: var(--forest-primary); }
.post-preview { border-bottom: 1px solid var(--border-soft); }
.post-link { display: block; padding: 16px 0; text-decoration: none; color: inherit; }
.post-title { font-size: 18px; font-weight: 600; margin: 0 0 4px; }
.post-link:hover .post-title { color: var(--forest-link); }
.post-date { font-family: var(--font-ui); font-size: 13px; color: var(--ink-secondary); }

.pagination {
  display: flex; justify-content: center; gap: 8px;
  margin-top: 32px; font-family: var(--font-ui); font-size: 14px;
}
.pagination a, .pagination span { padding: 6px 12px; border: 1px solid var(--border-soft); border-radius: var(--radius-small); color: var(--ink-secondary); text-decoration: none; }
.pagination .current { background: var(--forest-primary); color: #fff; border-color: var(--forest-primary); }
.pagination a:hover { border-color: var(--forest-primary); color: var(--forest-link); }

.error-page { text-align: center; padding: 72px 20px; }
.error-title { font-size: 72px; color: var(--forest-primary); line-height: 1; margin-bottom: 12px; }
.error-message { color: var(--ink-secondary); font-size: 17px; margin-bottom: 24px; }
.error-link { color: var(--forest-link); }

@media (max-width: 639px) {
  .archive-page, .list-page { padding: 28px 20px 0; }
  .taxonomy-list { grid-template-columns: 1fr; }
}
```

- [ ] **Step 4: 搬运 search.html 与 paginator.html**

```bash
mkdir -p theme-profiles/paper/layouts/page theme-profiles/paper/layouts/partials/helper
cp theme-profiles/study/layouts/page/search.html theme-profiles/paper/layouts/page/search.html
cp theme-profiles/study/layouts/partials/helper/paginator.html theme-profiles/paper/layouts/partials/helper/paginator.html
```

search.html 的视觉类名（search-form/search-result 等）在 archive.css 尾部追加基础样式：

```css
/* 搜索页（Stack search.json + 自建前端，样式归 paper） */
.search-form { max-width: var(--content-width); margin: 0 auto; padding: 40px 24px 0; }
.search-form input { font-family: var(--font-ui); font-size: 16px; width: 100%; padding: 12px 16px; border: 1px solid var(--border-default); border-radius: var(--radius-small); background: var(--paper-card); color: var(--ink-primary); }
.search-form input:focus { outline: none; border-color: var(--forest-primary); }
.search-result { max-width: var(--content-width); margin: 0 auto; padding: 24px; }
```

- [ ] **Step 5: 同步 + 全页面截图验收**

```bash
./theme-select paper && sleep 2
C="/Applications/Google Chrome.app/Contents/MacOS/Google Chrome"
for path_name in "/archive/:archive" "/tags/:tags" "/gzh/:gzh" "/no-such-page:404" "/search-page/:search"; do
  p="${path_name%:*}"; n="${path_name#*:}"
  "$C" --headless --disable-gpu --screenshot=/tmp/paper-t9-$n.png --window-size=1440,1000 --hide-scrollbars --virtual-time-budget=8000 "http://127.0.0.1:1398$p" 2>/dev/null
done
```

Read 5 张截图 + 功能验证：

```bash
curl -s http://127.0.0.1:1398/archive/ | grep -c "公众号："   # Expected: 0
curl -s http://127.0.0.1:1398/gzh/ | grep -c "archive-post"   # Expected: >0（有收录）
curl -s http://127.0.0.1:1398/index.xml | grep -c "公众号："  # Expected: >0（RSS 不过滤）
```

- [ ] **Step 6: Commit**

```bash
git add assets/css/paper/ theme-profiles/paper/ layouts/ && git commit -m "feat(paper): 归档/分类/标签/公众号/404/搜索页"
```

---

### Task 10: responsive.css 三端总验收

**Files:**
- Create: `assets/css/paper/responsive.css`（断点规则已在各文件内联，此文件只放跨页通用微调）
- Modify: `assets/css/paper/main.css`（追加 `@import "./responsive.css";`）

- [ ] **Step 1: 写 responsive.css**

```css
/* Paper 响应式通用微调（页面级断点在各页面文件内） */
@media (max-width: 639px) {
  body { font-size: 16px; line-height: 1.8; }
  ::selection { background: var(--forest-pale); }
}
```

- [ ] **Step 2: 三端全页型截图矩阵**

```bash
./theme-select paper && sleep 2
C="/Applications/Google Chrome.app/Contents/MacOS/Google Chrome"
for size in 1440 820 390; do
  "$C" --headless --disable-gpu --screenshot=/tmp/paper-final-home-$size.png --window-size=$size,1100 --hide-scrollbars --virtual-time-budget=8000 "http://127.0.0.1:1398/" 2>/dev/null
  "$C" --headless --disable-gpu --screenshot=/tmp/paper-final-post-$size.png --window-size=$size,1400 --hide-scrollbars --virtual-time-budget=8000 "http://127.0.0.1:1398/post/render-test-full/" 2>/dev/null
done
```

Read 6 张截图。验收点（spec §4）：桌面 38-42 汉字行长；平板单列；手机摘要隐藏/列表纯文字流/公式代码表格无横向溢出。

- [ ] **Step 3: Commit**

```bash
git add assets/css/paper/ && git commit -m "feat(paper): 响应式收尾与三端验收"
```

---

### Task 11: 功能回归清单（对照 spec §5.3 依赖逐项）

**Files:** 无新文件（发现问题则就地修对应文件）

- [ ] **Step 1: 执行回归检查表（逐条 curl + 截图）**

```bash
# 1. RSS 全文且含公众号
curl -s http://127.0.0.1:1398/index.xml | grep -c "<description>" 
# 2. search.json 可访问且 search 页挂 data-json
curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1:1398/search-page/index.json
curl -s http://127.0.0.1:1398/search-page/ | grep -c "data-json"
# 3. KaTeX 资源加载（公式文章页含 katex 链接）
curl -s http://127.0.0.1:1398/post/render-test-full/ | grep -c "katex"
# 4. TOC 输出（长文含 toc id）
curl -s http://127.0.0.1:1398/post/render-test-full/ | grep -c "article-toc"
# 5. 打赏元素
curl -s http://127.0.0.1:1398/post/render-test-full/ | grep -c "tip-toggle"
# 6. 分类页计数过滤（taxonomy 页不含公众号计数）
curl -s http://127.0.0.1:1398/categories/ | grep -c "公众号："
# 7. 分页工作（/page/2/ 200）
curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1:1398/page/2/
# 8. about 页
curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1:1398/about/
```

逐条对照 Expected（注释），失败项修复后重跑该条。浏览器级验证（搜索输入出结果、汉堡展开、TOC 点击滚动、赞赏展开）用 bsk 或人工确认——截图矩阵 Task 10 已覆盖静态，此处确认 JS 行为。

- [ ] **Step 2: 修复项 commit**

```bash
git add -A && git commit -m "fix(paper): 功能回归修复（按检查表）"
```

（若无修复项则跳过 commit。）

---

### Task 12: 性能收尾 + 死文件清理 + 构建部署

**Files:**
- Delete: `assets/scss/custom.scss`、`assets/scss/custom.scss.light-backup-20260502`（dark-blue 时代死文件，study head 未引用）
- Delete: `assets/css/main.css`、`assets/css/fonts.css`（study 专属；确认 study head.html 引用它们——**注意：study 仍在用，不能删！**仅当确认 study 与 paper 共用 assets 时保留。执行时用 grep 验证：`grep -r "css/main.css" theme-profiles/ layouts/`，凡被任何 profile 引用即保留）
- Create: `static/licenses/noto-serif-sc-OFL.txt`（从 node_modules/@fontsource-variable/noto-serif-sc/LICENSE 拷贝）

- [ ] **Step 1: 死文件甄别与清理**

```bash
grep -rl "css/main.css\|css/fonts.css\|scss/custom" theme-profiles/ layouts/ 2>/dev/null
```

仅删除 grep 结果中未出现的文件。`assets/scss/custom.scss*` 若无人引用则删。

- [ ] **Step 2: OFL 许可证与 lock 固定**

```bash
mkdir -p static/licenses
cp node_modules/@fontsource-variable/noto-serif-sc/LICENSE static/licenses/noto-serif-sc-OFL.txt
git add package-lock.json static/licenses/ && git commit -m "chore(paper): 字体 OFL 许可证与依赖锁定"
```

- [ ] **Step 3: 生产构建与资源核验**

```bash
hugo --minify -d /tmp/paper-final-public 2>&1 | tail -3
find /tmp/paper-final-public -name "*.woff2" | wc -l
grep -c "integrity=" /tmp/paper-final-public/index.html
ls /tmp/paper-final-public/css/paper/
```

Expected: 构建零 ERROR；woff2 在 public；index.html 引用带 integrity 的指纹 CSS。冷缓存首页字体下载量抽查：`curl -s http://127.0.0.1:1398/ >/dev/null` 后在 Chrome DevTools Network（人工步骤，执行时提示 F1 或用 bsk）确认 woff2 请求数 ≤8、传输 <300KB。

- [ ] **Step 4: 最终验收与部署**

对照 Task 1 基准：六类页面 URL 全部 200、截图无回退。然后按项目部署命令发布（查 docs/DEPLOY_STACK.md，GitHub Pages 走 ddsteed.github.io 流程），部署后线上抽查首页+文章页。回滚预案：`./theme-select study` 一键切回。

```bash
git add -A && git commit -m "feat(paper): 改版完成——性能收尾与清理"
```

---

## Self-Review 记录

- **Spec 覆盖**：spec §2 token→Task 4；§3 字体→Task 2/4/12；§4 页面→Task 5-9；§5.1 profile→Task 3；§5.2 CSS→Task 4-10；§5.3 依赖→Task 9 搬运 + Task 11 回归；§6 阶段0→Task 1、0.5→Task 2、1→Task 4、2→Task 5-9、3→Task 8、4→Task 12；§7 测试文章→Task 8；§8 风险→Global Constraints + Task 11/12；§9 不做→未引入。
- **占位符扫描**：无 TBD/「适当处理」；所有代码步骤含全文或精确 diff。
- **命名一致性**：token 名 `--paper-bg/--forest-primary/...` 全计划统一；类名 `site-nav/nav-menu/hamburger/site-main/site-footer`、`home-hero/home-intro/home-posts/post-entry`、`article-page/article-head/article-body/article-foot/article-toc` 各任务间一致；footer JS 依赖的 id（`hamburger-btn/nav-menu/tip-toggle/tip-qr-codes/toc-toggle/toc-content`）在 baseof/single 中同名。
- **已知执行期开放项**：Hero 副标题文案与作者定位文案为初稿（F1 可在验收时改字）；Emacs 导出步骤需 F1 配合（Task 8 Step 2）；若 css.Build 解析 node_modules 失败走 Task 2 回退方案。

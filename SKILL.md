---
name: dress-your-webapp
description: 为你的 web app（个人网站，本仓库是 Astro 站点）「换衣服」——保留全部内容与组件结构，按用户提供的参考风格（优先网址 URL，也支持截图/HTML/CSS）新增一套主题，并在网站上提供运行时风格切换器（右下角 👕，点选即换肤、不刷新、记忆选择）。当用户说「给网站/web app 换衣服/换风格/换皮肤」「按这个网站/这张图重新设计我的网站」「加个换肤/主题切换」时使用。
---

# 为你的 web app 换衣服 (dress-your-webapp)

**身体 = 你真正的个人网站**：`src/` 下的 Astro 站点（`src/pages/index.astro` + `src/components/*.astro` + `src/styles/global.css` + `src/config.ts`）。注意：**不是** `public/persona.html`（那是另一个独立页面，不在本 skill 范围内）。

**衣服 = 一套主题**（配色/字体/形态/布局），由用户给的参考风格生成。

目标：在不改动任何文字内容与组件结构的前提下，新增一套可在网页上**实时切换**的风格。

## 现有站点的样式机制（动手前必读）

- Astro + Tailwind v4 工具类，字体 `IBM Plex Mono`，`global.css` 很薄（白底 `#fff`、深字 `#111827`）。
- 关键坑：`siteConfig.accentColor` 是**构建时内联**进各组件的 `style={...}`（`background-color`/`color`/Hero 的 radial-gradient，连 Hero 的 SVG `fill={accentColor}` 都写死）。所以运行时换肤**不能**只靠覆盖一个变量——必须先把这些写死的地方接到 CSS 变量上，主题才能真正生效。

## 核心契约（必须遵守）

**身体不能动**——所有组件里的文字、`siteConfig` 里的内容、section 顺序、组件结构、链接地址，逐字保留。

**衣服可以换，而且要换彻底**——配色、字体、字距/行高/字重、圆角、阴影、边框、间距留白、背景装饰、动效，全部随参考重塑。
目标是**完全统一**：换完要像「用那个风格重新设计的同一个站」，而不是「原版改了个颜色」。只改色 = 没做到位。

**布局**——用户已确认可改，但运行时换肤下的布局调整是 **CSS 层面**的（用 `[data-theme="x"]` 作用域规则改 grid 列数、flex 方向、间距、排序、卡片↔列表等），**不做 DOM 结构重排**（那无法在运行时切换）。需要 DOM 级重排时另行说明并征求同意。

一句话：**换的是「怎么看」，不是「看什么」。**

## 换装地基（首次运行做一次，幂等）

第一次给这个站换衣服时，先铺好运行时换肤的地基；之后每套风格都复用它，不必重做。判断是否已铺好：看 `src/styles/themes.css` 是否存在、`<html>` 是否已接 `data-theme`、`ThemeSwitcher` 是否已引入。

1. **建主题令牌（token）层** —— 新建 `src/styles/themes.css`，在 `:root` 定义一套默认令牌（颜色 + 排版 + 形态都要有，不能只有颜色），数值对应站点现在的样子：
   ```css
   :root {
     /* 颜色 */
     --accent: #111111;           /* = 现 config.accentColor */
     --accent-contrast: #ffffff;
     --accent-hover: #374151;
     --bg: #ffffff;  --surface: #ffffff;  --surface-2: #f9fafb;
     --panel: #030712;  --panel-text: #f9fafb;   /* 深色特性面板 */
     --text: #111827;  --muted: #6b7280;  --border: rgba(0,0,0,.1);
     /* 排版 */
     --font-sans: 'IBM Plex Mono', monospace;
     --tracking-heading: -0.01em;  --tracking-body: normal;  --leading: 1.5;
     /* 形态 */
     --radius: 0.5rem;  --radius-lg: 0.75rem;  --btn-radius: 0.5rem;
     --shadow: 0 1px 3px rgba(0,0,0,.1);
   }
   ```
   在 `global.css` 里 `@import "./themes.css";`，并把 `body` 的 `background`/`color`/`font-family` 改读这些变量。
   然后加一段**「任何非默认主题都生效」的统一规则**（这是「完全统一」而非「只改色」的关键，且不破坏响应式——只调字距/字重/行高/圆角/阴影，不写死 font-size）：
   ```css
   [data-theme] body { letter-spacing: var(--tracking-body); line-height: var(--leading);
     -webkit-font-smoothing: antialiased; }
   [data-theme] h1, [data-theme] h2, [data-theme] h3, [data-theme] h4 {
     letter-spacing: var(--tracking-heading); }
   [data-theme] .rounded, [data-theme] .rounded-md, [data-theme] .rounded-lg { border-radius: var(--radius); }
   [data-theme] .rounded-xl, [data-theme] .rounded-2xl, [data-theme] .rounded-3xl { border-radius: var(--radius-lg); }
   [data-theme] .shadow, [data-theme] .shadow-sm, [data-theme] .shadow-md,
   [data-theme] .shadow-lg, [data-theme] .shadow-xl { box-shadow: var(--shadow); }
   /* 主按钮（深色块的 <a>）→ 强调色 + 主题按钮圆角；a.xxx 比 .rounded-lg 优先级高 */
   [data-theme] a.bg-gray-900, [data-theme] a.bg-gray-950 {
     background-color: var(--accent); color: var(--accent-contrast); border-radius: var(--btn-radius); }
   [data-theme] a.bg-gray-900:hover, [data-theme] .hover\:bg-gray-700:hover { background-color: var(--accent-hover); }
   /* 深色「特性面板」（非按钮的 bg-gray-950）→ 主题面板色，别误染成强调色 */
   [data-theme] div.bg-gray-950, [data-theme] section.bg-gray-950 {
     background-color: var(--panel); color: var(--panel-text); }
   ```
   ⚠️ 关键经验：`bg-gray-900/950` 既用在**按钮**（`<a>`）又用在**深色面板**（`<div>`）。务必按元素区分（`a.` vs `div.`），否则会把整块面板染成强调色。
2. **把写死的强调色接到变量上** —— 把组件里所有 `style={\`...${siteConfig.accentColor}...\`}` 改成用 `var(--accent)`（Hero 的 SVG `fill={siteConfig.accentColor}` 改为 `fill="var(--accent)"` 或 `fill="currentColor"`，渐变里的 `${accentColor}` 同理换成 `var(--accent)`）。保留 `config.accentColor` 作为默认令牌的取值来源，不要删配置。这一步是换肤能生效的前提。
3. **接切换器** ——
   - 把 `assets/ThemeSwitcher.astro` 复制到 `src/components/ThemeSwitcher.astro`，在 `index.astro` 的 `<body>` 末尾引入 `<ThemeSwitcher />`。
   - 把 `assets/theme-init.html` 里的 pre-paint 脚本粘到 `index.astro` 的 `<head>`（样式表之前），防止刷新时闪一下原版。

## 输入：尽可能学全参考网页的「全部风格」

核心要求：**给一个参考网址，就要把它的整套设计系统尽量学全**——不是凭印象抓三个颜色，而是基于**真实渲染**把配色、排版、形态、布局、装饰全部量化出来。学得越全，换装越统一。

### 怎么学（按可用工具，优先级从高到低）
1. **真实渲染 + 量化（最佳）**：打开参考页面，从**真实计算样式**里读出确切数值，别靠猜。
   - 用浏览器工具（`mcp__Claude_in_Chrome__navigate` 打开 URL，再用 `mcp__Claude_in_Chrome__javascript_tool` 跑 `getComputedStyle`）或等价手段，把下面这些**实测出来**：
     - `getComputedStyle(body)`：`backgroundColor` / `color` / `fontFamily` / `lineHeight` / `letterSpacing`
     - 大标题（h1/最大标题）与正文：`fontFamily` / `fontWeight` / `fontSize` / `letterSpacing` / `lineHeight`
     - 主按钮：`backgroundColor` / `color` / `borderRadius` / `padding`
     - 卡片/容器：`backgroundColor` / `borderRadius` / `border` / `boxShadow`
     - 链接/强调色：拿几个高亮元素的 `color`
   - 多截几张图：首屏、一个内容区/卡片区、移动端宽度，覆盖不同组件。
2. **抓源码**：`WebFetch` 取页面，扫 `:root` CSS 变量、`<link>` 字体、关键 class 的样式；很多站的设计 token 直接写在 `:root` 里，能照搬。
3. **读图**：用户给截图就 `Read` 做视觉分析；信息不足就请用户补一张更完整的截图或多给一张内容页。
4. 三者能叠加就叠加（实测数值 + 源码 token + 截图气质），互相印证。

### 完整设计系统提取清单（尽量逐项填满，给确切值）
提炼成一份「设计 spec」，**先用 2-3 句话向用户复述风格关键词**确认一致再动手。逐项对应 themes.css 里的令牌：
1. **配色（多级，不只一个强调色）**：页面底色 `--bg`、区块/卡片底 `--surface`/`--surface-2`、深色面板 `--panel`、正文 `--text`、次要文字 `--muted`、主强调 `--accent`、强调 hover、边框 `--border`——都给确切 hex/rgba。
2. **排版（风格的灵魂）**：主字体族（含中文回退 `Noto Sans SC`，避免掉字）；大标题字重与字距（`--tracking-heading`，很多现代站是负字距）；正文字距/行高（`--tracking-body`/`--leading`）；是否有衬线大标题 / 等宽点缀。需要的字体在 `index.astro` head 加 `<link>`。
3. **形态**：卡片圆角 `--radius`/`--radius-lg`、按钮圆角 `--btn-radius`（胶囊？直角？）、边框风格、阴影 `--shadow`（扁平 / 柔和 / 厚投影 / 发光）。
4. **布局节奏**：紧凑 vs 大留白、内容最大宽度、网格 / 居中、卡片 vs 列表 vs 时间线、分区之间的间距。
5. **装饰质感**：背景渐变/光晕/噪点/网格线、hero 背景 `--hero-bg`、分隔线、hover 与过渡动效。
6. **整体氛围**：用一两个关键词钉死（极简 / 赛博 / 杂志 / 复古 / 企业 / 手账 …），作为取舍时的准绳。

> 量化到位 = 后面只需把这些值填进令牌 + 颜色映射，风格自然全套迁移过来。漏掉某一类（比如只填了颜色没填排版/形态），就会退回「只改色」的半成品。

## 每套风格的工作流程

1. **读身体**：确认地基已铺（没铺先做上面「换装地基」）；浏览组件了解可被令牌驱动的地方。
2. **读衣服**：按上面处理参考 → 产出设计 spec → 向用户复述确认。
3. **起 slug**：根据风格起简短英文 slug（如 `magazine`/`retro`/`brutalist`/`pastel`）。
4. **写主题块（要完全统一，不是只改色）**：在 `src/styles/themes.css` 末尾追加。**每套主题都要把整组令牌写全**——颜色 + 排版（字体/字距/行高/字重感）+ 形态（圆角/按钮圆角/阴影），让它整体就是那个风格，而不是原版换了个颜色：
   ```css
   [data-theme="<slug>"] {
     /* 颜色 */
     --accent: ...; --accent-contrast: ...; --accent-hover: ...;
     --bg: ...; --surface: ...; --surface-2: ...; --panel: ...; --panel-text: ...;
     --text: ...; --muted: ...; --border: ...;
     /* 排版 —— 风格的灵魂，务必跟着参考改 */
     --font-sans: ...;            /* 需要的字体在 index head 里加 <link> */
     --tracking-heading: ...; --tracking-body: ...; --leading: ...;
     /* 形态 */
     --radius: ...; --radius-lg: ...; --btn-radius: ...; --shadow: ...;
     --hero-bg: ...;              /* 整块 hero 背景，深色主题别忘了改掉淡出到白色那段 */
   }
   /* 大标题字重等只能靠规则的（令牌覆盖不了的），补少量作用域规则 */
   [data-theme="<slug>"] h1, [data-theme="<slug>"] h2 { font-weight: 700; }
   /* 该风格的颜色映射：把写死的 Tailwind 灰阶/白底接到令牌（见 linear/apple 实例） */
   [data-theme="<slug>"] .text-gray-700, ... { color: var(--text); }
   /* 该风格专属的布局/装饰（CSS 作用域，不改 DOM）：grid 列数、间距、分隔线等 */
   [data-theme="<slug>"] .some-grid { grid-template-columns: 1fr; }
   ```
   参考已有的 `linear`（深色）和 `apple`（亮白）两套实例，照搬其「令牌 + 颜色映射 + 排版/形态」的完整结构。布局/装饰差异一律用 `[data-theme="<slug>"] 选择器` 作用域化，别影响其它风格。
5. **注册进切换器**：在 `src/components/ThemeSwitcher.astro` 的 `OUTFITS` 数组追加一项 `{ slug, label, accent }`（label 用中文友好名，accent 用色块色）。已存在同 slug 则更新。
6. **验证**（必做）：`npm run dev` 起服务（或用已在跑的预览），用 `preview_*`：
   - `preview_screenshot` 出原版与新风格各一张给用户看；
   - 点右下角 👕 切到新风格，再切回原版，确认**实时生效、不跳页**；
   - 刷新页面确认记住了选择且**无闪烁**（pre-paint 生效）；
   - `preview_console_logs` 无报错；`preview_resize` 看移动端不破版。
7. **交付**：截图给用户，说明新增了哪套风格、抓取的关键词、做了哪些布局/装饰调整，并告知右下角 👕 可实时换装。

## 注意事项
- 一次只新增一套风格，方便对比；要多套就多跑几次、用不同 slug。
- 不要因换风格而精简内容——内容缺一块就是 bug。换完对照组件核一遍各 section 与项目条数。
- 参考站只借鉴**设计语言**，不照搬其文字内容或商标/专有字体。
- 默认风格（`default`）永远保留为站点原样，切换器第一项就是它，保证能切回去。
- 所有改动集中在 `src/styles/themes.css` + 切换器组件 + 首次地基的少量组件变量化；不碰 `siteConfig` 的内容字段。

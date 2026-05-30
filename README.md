# dress-your-webapp · 为你的 web app 换衣服

一个 [Claude Code](https://claude.com/claude-code) **skill**：给你的网站「换衣服」——保留全部内容和组件结构，按你给的参考风格（网址 / 截图 / HTML）重新设计视觉，并在网页右下角加一个 👕 **实时换肤切换器**（点选即换、不刷新、记住选择）。

> 本仓库是一个 Astro 个人网站，这个 skill 就是为它（以及类似的 web 项目）做的。

---

## 这个 skill 能做什么

- **换风格**：读一个参考网址/截图，提取它的配色、字体、形态、布局，把你的网站重新「穿」成那个风格。
- **运行时切换**：生成的每套风格都注册进右下角的 👕 切换器，访客可以实时切换、刷新后记住选择、首屏不闪烁。
- **内容零改动**：只换「怎么看」，不换「看什么」——文字、组件结构、链接一律保留。

## 怎么安装

Claude Code 只从 `.claude/skills/` 读取项目级 skill。把这个文件夹复制进去即可：

```bash
# 在你的项目根目录执行
mkdir -p .claude/skills
cp -R dress-your-webapp .claude/skills/dress-your-webapp
```

之后在 Claude Code 里就能用 `/dress-your-webapp` 触发，或直接说「给我的网站按 <某网址> 换个风格」。

## 怎么用

在 Claude Code 里给一个参考来源即可，例如：

```
/dress-your-webapp 按 https://example.com 的风格给我的网站换衣服
```

skill 会：读你的站 → 抓参考风格并向你复述确认 → 铺好 CSS 变量地基 → 生成一套 `[data-theme]` 主题 → 装上 👕 切换器 → 用预览实测「切过去 / 切回来 / 刷新不闪」。

## 文件说明

| 文件 | 作用 |
|---|---|
| `SKILL.md` | skill 主说明（Claude 读取它来执行换装流程） |
| `assets/ThemeSwitcher.astro` | 右下角 👕 运行时换肤切换器组件 |
| `assets/theme-init.html` | `<head>` 防刷新闪烁的 pre-paint 脚本 |

## 适配说明

skill 默认针对 **Astro + Tailwind** 的站点（强调色在构建时内联进组件）。换装地基会把这些写死的颜色接到 CSS 变量上，主题才能运行时生效。其它框架（Next / Vite / 纯 HTML）原理相同，按各自的样式组织方式套用即可。

## License

MIT — 随意取用、修改、分发。

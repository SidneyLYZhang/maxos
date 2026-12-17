# 内容与功能配置

本指南覆盖多语言、中文字体、数学公式、媒体嵌入、AI 摘要、阅读时间、项目、
阅读分享和照片画廊。Certs 与 About 有单独的指南：

- [Certs 配置](certs.md)
- [About 配置](about.md)

示例站所有配置的可运行版本在 `exampleSite/` 中；需要对照时优先看那里。

## 多语言

示例站采用“中文默认、英文在 `/en/`”的结构：

```toml
defaultContentLanguage = "zh"
defaultContentLanguageInSubdir = false

[languages]
  [languages.zh]
    label = "简体中文"
    locale = "zh-CN"
    weight = 1
    [languages.zh.params]
      DateFormat = "2006年1月2日"
    [[languages.zh.menus.main]]
      identifier = "posts"
      name = "写作"
      pageRef = "/posts"
      weight = 10

  [languages.en]
    label = "English"
    locale = "en-GB"
    weight = 2
    [languages.en.params]
      DateFormat = "2 January 2006"
    [[languages.en.menus.main]]
      identifier = "posts"
      name = "Writing"
      pageRef = "/posts"
      weight = 10
```

要点：

- 使用 `label` 和 `locale`；旧版的 `languageName` / `languageCode` 在新 Hugo 中会
  产生弃用警告。
- 每页写成一对文件：`foo.zh.md` / `foo.en.md`，section 首页为
  `_index.zh.md` / `_index.en.md`。英文文件名和 URL slug 保持不变，英文 URL 自动带
  `/en/` 前缀。
- 每个语言一套菜单；示例菜单顺序是“写作 → 项目 → 阅读分享 → 照片 → 证书 →
  简历 → 关于”。
- 界面文案在 `i18n/en.toml` 与 `i18n/zh.toml`，两者键集合必须一致。需要给 JavaScript
  的字符串由 `layouts/partials/scripts.html` 传给 `window.MAXOS.i18n`。
- Resume 与首页 quotes 支持按语言读取：`data/<lang>/resume.yaml`、
  `data/<lang>/quotes.yaml`，找不到时回退 `data/resume.yaml` / `data/quotes.yaml`。
- 分类、标签、系列名也是 taxonomy 的 URL 键。示例站保留英文 taxonomy 名，以便两种
  语言共享 taxonomy URL；如果把它们翻译成中文，中文 taxonomy 页面会使用中文 URL，
  且不再与英文 taxonomy 互相链接。
- 站内链接建议使用 `{{< relref "/archives" >}}` 或相对路径，不要写死带 baseURL
  子路径的绝对路径。
- 语言切换只显示当前页实际存在的翻译。

## 中文字体

- 中文使用自托管的 **Noto Sans SC Variable**，按 `unicode-range` 分成 101 个子集，
  浏览器只下载当前页面用到的字符；拉丁字母继续使用 Nunito。
- 字体 CSS 文件是 `assets/css/noto-sans-sc.css`，字体文件在
  `static/fonts/noto-sans-sc/`。主题在中文语言、站点配置了中文语言，或页面正文含
  汉字时加载它，不会从 Google Fonts 等第三方拉取字体。
- 字体回退栈为 `Nunito → Noto Sans SC Variable → system-ui`。没有加载字体 CSS 时，
  中文会回退到系统字体。
- 许可：Noto Sans SC 为 SIL OFL 1.1，见 `static/fonts/noto-sans-sc/OFL.txt`。

## 数学公式

公式由自托管的 KaTeX 在浏览器中渲染，主题只负责保留 TeX 原文并在需要的页面加载
KaTeX。

1. 在站点配置中开启 Goldmark passthrough（如果站点定义了自己的 `[markup]` 表，
   把这段合并进去；主题根目录的 `hugo.toml` 也有同样的默认配置）：

   ```toml
   [markup.goldmark.extensions.passthrough]
     enable = true
     [markup.goldmark.extensions.passthrough.delimiters]
       block = [['\[', '\]'], ['$$', '$$']]
       inline = [['\(', '\)'], ['$', '$']]
   ```

2. 在正文中写公式，支持四种定界符：

   ```markdown
   行内：$E = mc^2$ 或 \(e^{i\pi} + 1 = 0\)

   块级：

   $$
   \int_{-\infty}^{\infty} e^{-x^2}\,\mathrm{d}x = \sqrt{\pi}
   $$

   \[
   \mathbb{R}^n \text{ is a vector space for } n \ge 1.
   \]
   ```

3. 含 `$` / `$$` / `\(` / `\[` 的页面会自动加载 KaTeX；也可以在 front matter 中显式
   写 `math: true` 或 `math: false`。KaTeX 的 CSS、JS 和字体都由主题自托管，不产生
   第三方请求。
- 需要自定义宏时，在 `data/katex.yaml` 中写：

  ```yaml
  macros:
    '\RR': '\mathbb{R}'
    '\dd': '\mathrm{d}'
  ```

  宏名区分大小写，所以推荐使用 data 文件；`params.katex.macros` 也会被读取，但 Hugo
  会把站点参数 map 的键转成小写。
- 不默认加载 mhchem 等扩展；需要时可在自己的模板中追加。
- `$` 也可能被 Markdown 里的货币符号触发；不确定时用 `\(...\)`，或对货币写成
  `\$`。代码块和行内代码不会被 KaTeX 处理。

## 媒体嵌入

主题提供四个 shortcode：`youtube`、`bilibili`、`qqmusic` 和通用 `iframe`。默认是
**点击加载**：先渲染占位卡片，读者点击后才插入第三方 iframe，所以打开普通页面本身
不会访问视频/音乐平台。

```markdown
{{< youtube id="M7lc1UVf-VE" title="Inside the YouTube IFrame Player API" >}}
{{< youtube "https://www.youtube.com/watch?v=M7lc1UVf-VE" >}}

{{< bilibili id="BV1GJ411x7h7" page="1" title="A Bilibili video" >}}
{{< bilibili "https://www.bilibili.com/video/BV1GJ411x7h7" >}}

{{< qqmusic id="127570280" title="A QQ Music track" >}}

{{< iframe src="https://example.com/embed" title="Embedded page" ratio="16 / 9" >}}
```

参数与行为：

- `youtube`：`id`（视频 ID 或完整 URL）、`title`、`start`（秒）、`poster`（`assets/`
  下的本地封面）、`direct`。使用 `youtube-nocookie.com`。
- `bilibili`：`id` / `bvid` / `aid`（支持 BV 或 av 号、完整 URL）、`page`、
  `danmaku`（默认 `0`）、`title`、`poster`、`direct`。
- `qqmusic`：`id` / `songid` / URL 中的纯数字歌曲 ID、`title`、`poster`、`direct`、
  `height`（默认 `86px`）。QQ 音乐官方外链播放器目前是单曲条；歌单请使用你有办法
  嵌入的 `iframe` 地址或直接外链。
- `iframe`：`src`（只接受 `https://`）、`title`、`ratio`（CSS `aspect-ratio` 值）、
  `height`、`label`、`poster`、`direct`。用于其他允许 iframe 的平台。
- 全局直接加载：`[params] mediaDirect = true`；单个嵌入设置 `direct="true"` 覆盖。
- `poster` 是本地图片路径；主题不会为了占位图去请求第三方缩略图。
- 占位按钮标题与 `iframe` 的 `title` 属性用于无障碍；请尽量填写 `title`。
- 在文章页里，嵌入块和代码块、callout 一样归 `.prose` 排版；无需额外容器。
- 没有实现站内自托管视频/音频播放器。

## AI 摘要与阅读时间

摘要由独立工具在构建前生成，不参与 Hugo 构建。工具位于 `tools/`，支持
OpenAI 兼容接口和离线 mock：

```sh
cd tools
pnpm install

# 离线生成（不联网、不需要 API key）
node ai-summary.mjs --content-dir ../exampleSite/content --mock --dry-run
node ai-summary.mjs --content-dir ../exampleSite/content --mock

# 真实接口：默认 DeepSeek，可切换 OpenAI 或其他兼容服务
export AI_API_KEY=sk-...
export AI_BASE_URL=https://api.openai.com/v1
export AI_MODEL=gpt-4o-mini
node ai-summary.mjs --content-dir ../exampleSite/content
```

PowerShell 用 `$env:AI_API_KEY = 'sk-...'`。完整参数见 `tools/README.md`
（工具说明目前为英文）。

写入 front matter 的字段：

```yaml
summary: "两到三句、跟随页面语言的摘要。"
ai:
  hash: "正文内容哈希"
  model: "deepseek-chat"
  generatedAt: "2026-12-17T08:00:00.000Z"
readingMinutes: 8   # 可选的手动阅读时间覆盖，不由 AI 写入
```

行为：

- 默认只扫描 `posts` section；可用 `--section` 扩展到其他 section。
- 页面有 `summary` 但没有 `ai.hash` 时视为作者人工摘要，默认跳过；`--force` 才会
  重写。
- 正文内容变化导致 `ai.hash` 不一致时才重新生成；未变化则跳过。
- `--mock` 用确定性摘要，不联网；`--dry-run` 只打印；`--check` 在需要更新时以非零
  退出，适合放在 CI 中。
- 摘要跟随页面语言；中文约 80–120 字、英文约 40–60 词，要求中性、不编造、无 Markdown。
- 主题不会在 Hugo 构建期请求模型，也不会把 API key 放进站点。

展示规则：

- 页面 `description`（作者副标题）仍然优先用于卡片、列表和 SEO 描述；没有
  `description` 时才使用 `summary`。文章顶部会单独显示 `summary`（带“概要”标签）。
- `summary` 是 Hugo 0.169+ 的原生摘要字段，主题通过 `.RawSummary` 读取。
- `readingMinutes` 可覆盖阅读时间；不写时由主题按中文约 300 字/分钟、英文约 220
  词/分钟计算，排除代码块，向上取整，最少 1 分钟。两个速率由
  `params.readingCjkPerMinute` 和 `params.readingWordsPerMinute` 调整。
- 站内搜索仍只索引 `mainSections`（默认 `posts`）；摘要会作为 excerpt 的回退进入
  索引，但项目、画廊等新栏目不会自动变成搜索条目。

## 项目展示

项目是 `content/projects/` section，每个项目写一对 `.zh.md` / `.en.md`：

```yaml
---
title: "maxos 主题"
description: "一句话介绍。"
date: 2026-05-04
projectMeta:
  status: "Active"              # Active / WIP / Archived；其他值原样显示
  stack: ["Hugo", "JavaScript", "CSS"]
  coverImage: "images/projects/maxos-theme.jpg"
  links:
    - label: "GitHub"
      url: "https://github.com/SidneyLYZhang/maxos"
    - label: "演示站点"
      url: "https://sidneylzhang.github.io/maxos/"
---

可选的详情正文。
```

- 有正文时，列表卡片进入站内详情页；没有正文时卡片直接打开第一个
  `links[0].url`。两者都用同一套两列封面卡片布局（手机单列）。
- 没有 `coverImage` 时卡片显示带箭头的占位块。
- 详情页聚合 `links`：第一个为强调按钮，其余为描边按钮。
- 把 section 改名为其他名字时，在其 `_index.zh.md` / `_index.en.md` 中写
  `type: projects`，列表和详情仍会使用项目布局。
- 菜单项用 `pageRef = "/projects"` 指过来即可。

## 阅读分享

`content/books/` section 的正文是阅读分享（第一人称笔记、推荐或书摘）。元数据在
`bookMeta`：

```yaml
---
title: "务实的书架"
description: "一句话推荐。"
date: 2026-03-14
bookMeta:
  author: "A. Placeholder"
  coverImage: "images/covers/the-pragmatic-shelf.png"
  rating: 5
  status: "Read"                 # Want to Read / Reading / Read / Abandoned
  started: "2026-01-18"
  finished: "2026-03-11"
  publisher: "Example Press"
  published: "2024"
  isbn: "9780000000001"
  pages: 312
  genre: ["Craft"]
  goodreadsUrl: "https://www.goodreads.com/"
  links:
    - label: "豆瓣"
      url: "https://book.douban.com/subject/90000002/"
---

## 笔记

这里写个人阅读分享。
```

- `status` 使用英文规范值，界面按语言显示；非 `Read` 状态的书在卡片上带状态角标，
  `Reading` 的书还会排到书架前面并带强调色边框。
- `links` 是通用外部链接数组，可放豆瓣、Goodreads、博客或自己的书评；旧的
  `goodreadsUrl` 继续渲染为额外按钮。
- `rating` 是个人评分（1–5），不写则不渲染星级。
- `started` / `finished` 是可选阅读日期（`YYYY-MM-DD`），分别显示为“开始阅读”
  和“读完日期”。
- section 标题、菜单可用“阅读分享 / Reading”；路径保持 `/books/` 即可。改 section
  名时在 `_index` 写 `type: books`。
- 示例站每本书都有中英两份，front matter 带注释；新书 `a-theory-of-small-tools`
  演示 `Want to Read` 状态。

## 照片画廊

照片是 `content/gallery/` 下的相册 page bundle。一个相册一个目录：

```
content/gallery/city-lights/
├── index.zh.md
├── index.en.md
├── city-01.jpg
├── city-02.jpg
└── ...
```

`index.zh.md` / `index.en.md` 分别提供本语言的标题、说明和照片文案：

```yaml
---
title: "城市光影"
description: "一句简短说明。"
date: 2026-02-14
coverImage: "city-01.jpg"      # 可选；不写时用第一张照片
photos:
  - src: "city-01.jpg"
    caption: "午夜之后，楼还醒着。"
    alt: "夜色中亮着窗户的城市楼群"
  - src: "city-02.jpg"
    caption: "竖着的街道，把夜色切成长条。"
    alt: "竖幅城市夜景"
---
```

- 图片必须是同一 page bundle 里的资源；主题会生成 900px 宽缩略图和最高 1600px
  的灯箱图（WebP），相册封面使用 900×675 裁切。
- 不写 `photos` 时会按资源顺序使用 bundle 中所有图片，但就没有每条照片的 caption/alt；
  正式相册建议逐张列出。`photos` 的顺序就是显示顺序。
- 图片说明在相册页以瀑布流展示，`alt` 用于无障碍；建议每张都写。
- 点击照片打开原生 `<dialog>` 灯箱，支持键盘 ←/→、Esc、关闭按钮和焦点返回；
  无 JavaScript 时链接直接打开原图。灯箱脚本只在相册页加载。
- 相册列表显示封面、标题、说明、照片数量和日期。
- section 改名时在 `_index` 写 `type: gallery`。菜单用 `pageRef = "/gallery"`。

## 主题改名与迁移

这个 fork 已改名为 maxos，内部标识也全部改为 maxos：

- `theme.toml` 名称、Hugo module 路径、CSS 文件（`assets/css/maxos.css`）、
  `maxos-*` class、`data-maxos-*` 属性、localStorage 键（`maxos-theme`、
  `maxos-ground`）和 JS 全局（`window.MAXOS`、`window.maxosSearch`）。
- 站点配置与内容 front matter 保持兼容；从 nuno 迁移时通常只需把
  `theme = "maxos"` 写对。
- 如果你自定义过 `.nuno-*` 样式、脚本或读取过 `nuno-*` localStorage 键，需要同步改名；
  浏览器中的旧主题偏好不会自动迁移。
- 历史文件（`OLD_INFO.md`、`NOTICE`、`old.github/`）中的 nuno 引用是上游来源说明；
  maxos 的 `CHANGELOG.md` 从 v0.1.0 重新开始，nuno 的旧变更日志保留在 git 历史中。

最低支持的 Hugo 为 **0.169.0**（主题使用了 `.RawSummary` 等较新的 Hugo 接口）。

## 构建与验证

在 `exampleSite/` 中：

```sh
hugo --themesDir ../.. --printPathWarnings --printI18nWarnings
hugo server --themesDir ../..   # 本地预览
```

- 上面的构建命令会同时生成中文（根路径）和英文（`/en/`）站点。
- 主题要求目录名为 `maxos`；如果用 git submodule，放在 `themes/maxos`，示例配置中
  `theme = "maxos"`。
- 示例站 `baseURL` 带 `/maxos/` 子路径；文章内链建议用 `relref`，不要写死
  `/posts/...` 这种遗漏 baseURL 的根路径。
- 改动模板后至少检查中文、英文各一遍，并检查浅色/深色、棕色/绿色四种组合和移动端。

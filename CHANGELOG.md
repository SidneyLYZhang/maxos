# Changelog

Notable changes to maxos. / maxos 的重要变更。

Versions are git tags (`v0.1.0`). While the theme is `0.x`, a minor bump may carry a
breaking change; patch releases do not. / 版本号是 git tag（`v0.1.0`）。主题处于
`0.x` 阶段时，次版本号可能包含不兼容变更；补丁版本不会。

This changelog starts with maxos v0.1.0. The original nuno changelog is preserved in
the repository's earlier git history. / 本变更日志从 maxos v0.1.0 开始；原始 nuno
变更日志保留在仓库更早的 git 历史中。

## Unreleased

### English

Nothing yet.

### 中文

暂无。

## 0.1.0 — 2026-12-17

### English

#### Added

- A complete Simplified Chinese / English example site: `.zh.md` / `.en.md` content
  pairs, per-language menus, dates, search indexes, UI strings, resume data and home
  quotes.
- Self-hosted Noto Sans SC subsets (101 `unicode-range` files) alongside Nunito, with
  Chinese display typography rules and no Google Fonts request.
- Self-hosted KaTeX for inline and display math (`$...$`, `$$...$$`, `\(...\)`,
  `\[...\]`), per-page loading, Goldmark passthrough and case-sensitive macro
  configuration in `data/katex.yaml`.
- An optional AI summary CLI under `tools/` (OpenAI-compatible, mock, dry-run, check,
  front-matter hash cache) that writes `summary` and `ai` metadata before a Hugo
  build, plus CJK-aware reading-time estimates with `readingMinutes` overrides.
- Click-to-load media shortcodes for YouTube (privacy-enhanced domain), Bilibili,
  QQ Music and generic iframes, with optional posters, direct-load overrides and no
  third-party iframe until activation.
- New content types: a project showcase (`projects` section, two-column cards,
  optional detail pages), personal reading shares on the books page (Douban/
  Goodreads links, reading statuses and dates) and a photo gallery (album page
  bundles, masonry, native dialog lightbox).
- Bilingual configuration guides for Certs and About, front-matter comments in the
  example content, and a CI/CD setup: GitHub Actions builds on Hugo 0.169.0 and
  latest plus tools tests, Pages deployment with three home-style variants,
  CHANGELOG-driven releases and Dependabot for Actions and the tools package.
- Self-hosted fonts, KaTeX and lightbox code; ordinary pages make no third-party
  requests until the reader activates an embed.

#### Changed

- The fork is now **maxos**: theme metadata, module path, CSS filename and classes,
  `data-*` attributes, storage keys, JavaScript globals and documentation were
  renamed.
- The example site defaults to Simplified Chinese at the root, with English under
  `/en/`; URLs use English slugs.
- Books are now framed as reading shares; the section title and menu use
  "阅读分享 / Reading", while the `/books/` path is unchanged.
- Certs status labels (`Active` / `Expired`) and book reading statuses are localised;
  the bookshelf shows a status badge for non-read books.
- The changelog is reset for maxos and is maintained in English and Chinese from
  v0.1.0. The original nuno changelog remains in the earlier git history.

#### Breaking changes

- Theme name: use `maxos` (and `theme = "maxos"` in site config). The module path is
  `github.com/SidneyLYZhang/maxos`.
- Internal identifiers changed from `nuno-*` to `maxos-*`, `window.NUNO` to
  `window.MAXOS`, and the `nuno-t` / `nuno-theme` / `nuno-ground` localStorage keys to
  their `maxos-*` equivalents. Sites with custom CSS, JavaScript or theme overrides
  targeting the old names must update those references.
- Minimum Hugo version is **0.169.0** (standard build); the theme no longer requires
  the extended edition. Earlier Hugo releases are not supported.
- Site-facing configuration and content front matter remain compatible; the changes
  above affect theme identifiers, not existing book/cert/about page keys.

#### Upgrading from nuno

1. Move the theme to a directory named `maxos`, or import it via `theme = "maxos"` /
   the Hugo module path.
2. Update any custom CSS/JS that selects `.nuno-*`, `data-nuno-*`, `window.NUNO`, or
   the old localStorage keys.
3. Install Hugo 0.169.0 or newer. The standard build is enough.
4. Optional: adopt the new bilingual content layout and the new project/gallery
   sections.

### 中文

#### 新增

- 完整的中英双语示例站：`.zh.md` / `.en.md` 成对内容，按语言切换的菜单、日期、搜索
  索引、界面文案、简历数据与首页 quotes。
- 自托管 Noto Sans SC 字体分片（101 个 `unicode-range` 文件），与 Nunito 并存，并
  增加中文大标题排版规则；不请求 Google Fonts。
- 自托管 KaTeX，支持行内与块级公式（`$...$`、`$$...$$`、`\(...\)`、`\[...\]`），
  按页加载、Goldmark passthrough，以及 `data/katex.yaml` 中的大小写敏感宏配置。
- `tools/` 下可选 AI 摘要 CLI（OpenAI 兼容接口、mock、dry-run、check、front matter
  哈希缓存），在 Hugo 构建前写入 `summary` 与 `ai` 元数据；同时加入 CJK 感知的阅读
  时间估计和 `readingMinutes` 手动覆盖。
- 点击加载的媒体短代码：YouTube（隐私增强域名）、Bilibili、QQ 音乐与通用 iframe；
  支持本地封面、单独设置直接加载，激活前不插入第三方 iframe。
- 新内容类型：项目展示（`projects` section、两列卡片、可选详情页）、书籍页的个人
  阅读分享（豆瓣/Goodreads 链接、阅读状态与日期）和照片画廊（相册 page bundle、
  瀑布流、原生 `<dialog>` 灯箱）。
- Certs 与 About 的中英双语配置指南、示例 front matter 注释，以及 CI/CD：
  GitHub Actions 在 Hugo 0.169.0 与 latest 上构建并运行 tools 单测，Pages 部署主站
  与三个主页样式变体，CHANGELOG 驱动发布，Dependabot 跟踪 Actions 与 tools 依赖。
- 自托管字体、KaTeX 与灯箱代码；普通页面在读者点击嵌入内容前不会产生第三方请求。

#### 变更

- 本 fork 更名为 **maxos**：主题元数据、模块路径、CSS 文件名与类名、`data-*`
  属性、localStorage 键、JavaScript 全局变量和文档均已改名。
- 示例站默认简体中文在根路径，英文在 `/en/`；URL 使用英文 slug。
- 书籍页改为“个人阅读分享”，section 标题与菜单使用“阅读分享 / Reading”，路径
  `/books/` 保持不变。
- Certs 状态 `Active` / `Expired` 与书籍阅读状态已本地化；书架为非 `Read` 状态显示
  状态角标。
- 变更日志为 maxos 重新开始，并从 v0.1.0 起中英双语维护；原始 nuno 变更日志保留在
  更早的 git 历史中。

#### 不兼容变更

- 主题名：使用 `maxos`（站点配置写 `theme = "maxos"`）。模块路径为
  `github.com/SidneyLYZhang/maxos`。
- 内部标识从 `nuno-*` 改为 `maxos-*`，`window.NUNO` 改为 `window.MAXOS`，
  `nuno-t` / `nuno-theme` / `nuno-ground` 等 localStorage 键改为对应的 `maxos-*`。
  使用这些旧名称的自定义 CSS、JavaScript 或主题覆盖需要更新。
- 最低 Hugo 版本为 **0.169.0**（标准版）；不再要求 extended 版本。更早的 Hugo
  不再支持。
- 站点配置与内容 front matter 保持兼容；上述变更针对主题标识符，不改变现有书籍/
  证书/About 页面的字段。

#### 从 nuno 升级

1. 把主题目录命名为 `maxos`，或用 `theme = "maxos"` / Hugo module 路径导入。
2. 更新任何选择 `.nuno-*`、`data-nuno-*`、`window.NUNO` 或旧 localStorage 键的自定义
   CSS/JS。
3. 安装 Hugo 0.169.0 或更新版本；标准版即可。
4. 可选：采用新的双语内容布局，以及新的项目/画廊 section。

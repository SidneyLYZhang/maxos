# Content and features configuration

This guide covers multiple languages, Chinese fonts, math, media embeds, AI
summaries, reading time, projects, reading shares and the photo gallery. Certs and
About have their own guides:

- [Certs configuration](certs.md)
- [About configuration](about.md)

Every configuration shown here has a runnable version in `exampleSite/`; look there
first when you need to compare.

## Multiple languages

The example site uses Chinese as the default language and puts English under `/en/`:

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

Key points:

- Use `label` and `locale`; the older `languageName` / `languageCode` keys produce
  deprecation warnings in new Hugo versions.
- Write every page as a pair of files, `foo.zh.md` and `foo.en.md`, with
  `_index.zh.md` / `_index.en.md` for a section's home page. English file names and
  URL slugs stay the same; English URLs automatically get the `/en/` prefix.
- Each language has its own menu; the example menu order is Writing, Projects,
  Reading, Photos, Certs, Resume, About.
- Interface strings live in `i18n/en.toml` and `i18n/zh.toml`, and the two files must
  have the same set of keys. Strings needed by JavaScript are passed to
  `window.MAXOS.i18n` by `layouts/partials/scripts.html`.
- The resume and home page quotes can be loaded per language from
  `data/<lang>/resume.yaml` and `data/<lang>/quotes.yaml`, falling back to
  `data/resume.yaml` / `data/quotes.yaml` when not found.
- Category, tag and series names are also taxonomy URL keys. The example site keeps
  English taxonomy names so that both languages share taxonomy URLs; if you translate
  them into Chinese, the Chinese taxonomy pages use Chinese URLs and no longer link
  to the English taxonomies.
- For internal links, prefer `{{< relref "/archives" >}}` or relative paths rather
  than hard-coding absolute paths that include the baseURL subpath.
- The language switcher shows only the translations that actually exist for the
  current page.

## Chinese fonts

- Chinese text uses a self-hosted **Noto Sans SC Variable**, split into 101 subsets
  by `unicode-range`, so the browser downloads only the characters used on the
  current page; Latin letters continue to use Nunito.
- The font CSS file is `assets/css/noto-sans-sc.css`, and the font files are in
  `static/fonts/noto-sans-sc/`. The theme loads it when the current language is
  Chinese, when the site has Chinese configured as a language, or when the page body
  contains Han characters; it does not fetch fonts from third parties such as Google
  Fonts.
- The font fallback stack is `Nunito → Noto Sans SC Variable → system-ui`. When the
  font CSS is not loaded, Chinese falls back to the system font.
- Licence: Noto Sans SC is licensed under SIL OFL 1.1; see
  `static/fonts/noto-sans-sc/OFL.txt`.

## Math

Formulas are rendered in the browser by a self-hosted KaTeX; the theme only preserves
the raw TeX and loads KaTeX on the pages that need it.

1. Enable Goldmark passthrough in the site configuration (if the site defines its own
   `[markup]` table, merge this into it; the theme's root `hugo.toml` has the same
   default configuration):

   ```toml
   [markup.goldmark.extensions.passthrough]
     enable = true
     [markup.goldmark.extensions.passthrough.delimiters]
       block = [['\[', '\]'], ['$$', '$$']]
       inline = [['\(', '\)'], ['$', '$']]
   ```

2. Write formulas in the body, with four supported delimiters:

   ```markdown
   Inline: $E = mc^2$ or \(e^{i\pi} + 1 = 0\)

   Block:

   $$
   \int_{-\infty}^{\infty} e^{-x^2}\,\mathrm{d}x = \sqrt{\pi}
   $$

   \[
   \mathbb{R}^n \text{ is a vector space for } n \ge 1.
   \]
   ```

3. Pages containing `$` / `$$` / `\(` / `\[` load KaTeX automatically; you can also
   set `math: true` or `math: false` explicitly in front matter. KaTeX's CSS, JS and
   fonts are self-hosted by the theme, so there are no third-party requests.
- To define custom macros, add them in `data/katex.yaml`:

  ```yaml
  macros:
    '\RR': '\mathbb{R}'
    '\dd': '\mathrm{d}'
  ```

  Macro names are case-sensitive, so the data file is recommended;
  `params.katex.macros` is also read, but Hugo lower-cases the keys of site parameter
  maps.
- Extensions such as mhchem are not loaded by default; add them in your own templates
  if you need them.
- A `$` can also be triggered by a currency symbol in Markdown; when in doubt, use
  `\(...\)`, or write currency as `\$`. Code blocks and inline code are not processed
  by KaTeX.

## Media embeds

The theme provides four shortcodes: `youtube`, `bilibili`, `qqmusic` and the generic
`iframe`. By default they are **click-to-load**: a placeholder card is rendered first,
and the third-party iframe is inserted only after the reader clicks, so opening an
ordinary page by itself does not contact any video or music platform.

```markdown
{{< youtube id="M7lc1UVf-VE" title="Inside the YouTube IFrame Player API" >}}
{{< youtube "https://www.youtube.com/watch?v=M7lc1UVf-VE" >}}

{{< bilibili id="BV1GJ411x7h7" page="1" title="A Bilibili video" >}}
{{< bilibili "https://www.bilibili.com/video/BV1GJ411x7h7" >}}

{{< qqmusic id="127570280" title="A QQ Music track" >}}

{{< iframe src="https://example.com/embed" title="Embedded page" ratio="16 / 9" >}}
```

Arguments and behaviour:

- `youtube`: `id` (video ID or full URL), `title`, `start` (seconds), `poster` (a
  local cover under `assets/`), `direct`. It uses `youtube-nocookie.com`.
- `bilibili`: `id` / `bvid` / `aid` (BV or av ID, or full URL), `page`, `danmaku`
  (default `0`), `title`, `poster`, `direct`.
- `qqmusic`: `id` / `songid` / the numeric song ID in a URL, `title`, `poster`,
  `direct`, `height` (default `86px`). The official QQ Music out-chain player is
  currently a single-song bar; for playlists, use an `iframe` URL you can embed, or
  link out directly.
- `iframe`: `src` (only `https://` is accepted), `title`, `ratio` (a CSS
  `aspect-ratio` value), `height`, `label`, `poster`, `direct`. For other platforms
  that allow iframes.
- Global direct loading: `[params] mediaDirect = true`; a single embed can override it
  with `direct="true"`.
- `poster` is a local image path; the theme does not request third-party thumbnails
  for placeholders.
- The placeholder button title and the `iframe` `title` attribute are used for
  accessibility; fill in `title` whenever you can.
- On post pages, embed blocks are styled by `.prose` alongside code blocks and
  callouts; no extra container is needed.
- There is no self-hosted video or audio player.

## AI summaries and reading time

Summaries are generated before the build by a standalone tool and are not part of the
Hugo build. The tool lives in `tools/` and supports OpenAI-compatible endpoints and an
offline mock:

```sh
cd tools
pnpm install

# Offline generation (no network, no API key)
node ai-summary.mjs --content-dir ../exampleSite/content --mock --dry-run
node ai-summary.mjs --content-dir ../exampleSite/content --mock

# Real endpoint: DeepSeek by default; switch to OpenAI or another compatible service
export AI_API_KEY=sk-...
export AI_BASE_URL=https://api.openai.com/v1
export AI_MODEL=gpt-4o-mini
node ai-summary.mjs --content-dir ../exampleSite/content
```

In PowerShell, use `$env:AI_API_KEY = 'sk-...'`. For all options, see
[`tools/README.md`](../../../tools/README.md) (the tool documentation is currently in
English).

Fields written to the front matter:

```yaml
summary: "A two- or three-sentence summary in the page's language."
ai:
  hash: "body content hash"
  model: "deepseek-chat"
  generatedAt: "2026-12-17T08:00:00.000Z"
readingMinutes: 8   # Optional manual reading-time override; not written by the AI
```

Behaviour:

- By default it scans only the `posts` section; use `--section` to extend it to other
  sections.
- A page with a `summary` but no `ai.hash` is treated as an author-written summary and
  skipped by default; only `--force` rewrites it.
- It regenerates only when changed body content makes `ai.hash` disagree; unchanged
  pages are skipped.
- `--mock` uses deterministic summaries and makes no network requests; `--dry-run`
  only prints; `--check` exits non-zero when an update is needed, which makes it
  suitable for CI.
- Summaries follow the page language: roughly 80–120 characters for Chinese and 40–60
  words for English, and they are required to be neutral, with no fabricated claims
  and no Markdown.
- The theme never calls a model during the Hugo build and never puts an API key on the
  site.

Display rules:

- A page's `description` (the author's subtitle) still takes precedence for cards,
  lists and SEO descriptions; `summary` is used only when there is no `description`.
  At the top of a post, `summary` is shown separately (with the "Summary" label).
- `summary` is a native Hugo 0.169+ summary field, which the theme reads through
  `.RawSummary`.
- `readingMinutes` overrides the reading time; otherwise the theme calculates it at
  roughly 300 Chinese characters per minute and 220 English words per minute,
  excluding code blocks, rounding up, with a minimum of 1 minute. Adjust the two rates
  with `params.readingCjkPerMinute` and `params.readingWordsPerMinute`.
- Site search still indexes only `mainSections` (default `posts`); the summary enters
  the index as a fallback for the excerpt, but new sections such as projects and
  gallery do not automatically become search entries.

## Project showcase

Projects live in the `content/projects/` section; write each project as a pair of
`.zh.md` / `.en.md` files:

```yaml
---
title: "maxos theme"
description: "A one-line introduction."
date: 2026-05-04
projectMeta:
  status: "Active"              # Active / WIP / Archived; other values are shown as-is
  stack: ["Hugo", "JavaScript", "CSS"]
  coverImage: "images/projects/maxos-theme.jpg"
  links:
    - label: "GitHub"
      url: "https://github.com/SidneyLYZhang/maxos"
    - label: "Live demo"
      url: "https://sidneylzhang.github.io/maxos/"
---

Optional detail body.
```

- When there is a body, the list card opens an on-site detail page; without a body,
  the card opens the first entry in `links` (`links[0].url`) directly. Both use the
  same two-column cover-card layout (single column on phones).
- Without a `coverImage`, the card shows a placeholder block with an arrow.
- The detail page aggregates `links`: the first is the accent button and the rest are
  outline buttons.
- If you rename the section, add `type: projects` to its `_index.zh.md` /
  `_index.en.md` files and the list and detail pages still use the project layouts.
- Point the menu entry at it with `pageRef = "/projects"`.

## Reading shares

In the `content/books/` section, the body of each entry is a reading share
(first-person notes, recommendations or book excerpts). Metadata lives in `bookMeta`:

```yaml
---
title: "The Pragmatic Shelf"
description: "A one-line recommendation."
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
    - label: "Douban"
      url: "https://book.douban.com/subject/90000002/"
---

## Notes

Write your personal reading share here.
```

- `status` uses canonical English values, and the interface displays them in the
  current language; non-`Read` books carry a status badge on the card, and books
  marked `Reading` are also placed first in the shelf and given the accent ring.
- `links` is a general-purpose array of external links for Douban, Goodreads, a blog
  post or your own review; the older `goodreadsUrl` still renders as an extra button.
- `rating` is a personal score (1–5); when omitted, no star rating is rendered.
- `started` / `finished` are optional reading dates (`YYYY-MM-DD`), shown as "Started"
  and "Finished" respectively.
- The section title and menu label can be "Reading share" or "Reading"; keep the path
  as `/books/`. If you rename the section, add `type: books` to `_index`.
- Every book in the example site has Chinese and English versions, with comments in
  the front matter; the new book `a-theory-of-small-tools` demonstrates the
  `Want to Read` status.

## Photo gallery

Photos are album page bundles under `content/gallery/`. One directory per album:

```text
content/gallery/city-lights/
├── index.zh.md
├── index.en.md
├── city-01.jpg
├── city-02.jpg
└── ...
```

`index.zh.md` / `index.en.md` provide the title, description and photo captions for
their respective languages:

```yaml
---
title: "City Lights"
description: "A short one-line description."
date: 2026-02-14
coverImage: "city-01.jpg"      # Optional; when omitted, the first photo is used
photos:
  - src: "city-01.jpg"
    caption: "After midnight, the buildings are still awake."
    alt: "A city skyline with lit windows at night"
  - src: "city-02.jpg"
    caption: "Vertical streets slice the night into strips."
    alt: "A portrait city night scene"
---
```

- Images must be resources in the same page bundle; the theme generates 900px-wide
  thumbnails and lightbox images up to 1600px wide (WebP), and crops album covers to
  900×675.
- If `photos` is omitted, every image in the bundle is used in resource order, but
  there are no per-photo caption/alt values; for a finished album, list each photo
  individually. The order of `photos` is the display order.
- Captions are displayed in a masonry layout on the album page, and `alt` is used for
  accessibility; it is worth writing an `alt` for every photo.
- Clicking a photo opens a native `<dialog>` lightbox with keyboard ←/→, Esc, a close
  button and focus restoration; without JavaScript, the link opens the original image
  directly. The lightbox script is loaded only on album pages.
- The album list shows the cover, title, description, photo count and date.
- If you rename the section, add `type: gallery` to `_index`. Use
  `pageRef = "/gallery"` for the menu.

## Theme rename and migration

This fork has been renamed maxos, and all internal identifiers have been changed to
maxos as well:

- The `theme.toml` name, the Hugo module path, the CSS file (`assets/css/maxos.css`),
  `maxos-*` classes, `data-maxos-*` attributes, localStorage keys (`maxos-theme`,
  `maxos-ground`) and JS globals (`window.MAXOS`, `window.maxosSearch`).
- Site configuration and content front matter stay compatible; when migrating from
  nuno, you usually only need to set `theme = "maxos"` correctly.
- If you have customised `.nuno-*` styles or scripts, or code that reads `nuno-*`
  localStorage keys, rename them too; old theme preferences in the browser do not
  migrate automatically.
- References to nuno in historical files (`OLD_INFO.md`, `NOTICE`, `old.github/`)
  document the upstream origin; maxos's `CHANGELOG.md` starts at v0.1.0, and the
  old nuno changelog remains in git history.

The minimum supported Hugo version is **0.169.0** (the theme uses newer Hugo
interfaces such as `.RawSummary`).

## Build and verification

In `exampleSite/`:

```sh
hugo --themesDir ../.. --printPathWarnings --printI18nWarnings
hugo server --themesDir ../..   # Local preview
```

- The build command above generates both the Chinese site (at the root) and the
  English site (under `/en/`).
- The theme requires its directory to be named `maxos`; if you use a git submodule,
  put it at `themes/maxos`, with `theme = "maxos"` in the example configuration.
- The example site's `baseURL` includes the `/maxos/` subpath; for links inside posts,
  prefer `relref` rather than hard-coded root paths such as `/posts/...` that omit the
  baseURL.
- After changing templates, check at least once in Chinese and once in English, and
  check all four combinations of light/dark and brown/green as well as mobile.

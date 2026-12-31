# About configuration

The About page is selected by `layout: about`: the left column holds the prose and
automatic summary rows, and the right column holds the portrait and social icons. It
shares front matter with ordinary content pages and needs no separate data file.

## Minimal example

```yaml
---
title: "About"
layout: about
heading: '<span class="about__title-part">Minimal.</span> <span class="about__title-part">Fast.</span> <span class="about__title-part accent">Yours.</span>'
---

Write your introduction here. Ordinary Markdown is supported, including links, lists
and images.
```

The corresponding English file is `content/about.en.md`; the Chinese page is usually
`content/about.zh.md`. Home page files such as `content/_index.zh.md` do not need to
repeat the About content.

## Field reference

| Field | Required | Description |
| --- | --- | --- |
| `title` | Yes | Page title; also used as the heading fallback when `heading` is not set. |
| `layout` | No | Setting it to `about` is recommended for the About layout. Without a layout, a page at `/about/` is still recognised as an About page; an explicit `layout: single` forces it to be treated as an ordinary page. |
| `heading` | No | Heading HTML. The theme renders it as HTML, so you can use several `about__title-part` spans for the parts and the `accent` class to highlight one of them. When omitted, it falls back to `params.aboutHeading`, then to the page title plus a full stop in the accent colour. |
| `portrait` | No | Portrait for this page, overriding the site's `params.portrait`. The value is resolved in the order "page resource, then `assets/`". When omitted and not set on the site either, an empty frame is shown. |

Build each part of `heading` as a separate span rather than with `<br>`: the parts
stack on separate lines on desktop and reflow into one sentence on phones. `<br>` can
only force a line break and cannot do this width-dependent layout.

## Portrait

- Site-wide setting: `portrait = "images/portrait.jpg"` under `[params]`.
- Per-page override: write `portrait: "images/about.jpg"` in the About page's front
  matter.
- Lookup order: page bundle resources, then `assets/`. If it is not set or the file
  does not exist, an empty frame is shown.
- The theme scales the image to 800px wide, converts it to WebP, and outputs its
  width and height to avoid layout shift while loading.

If you keep the image in `static/` rather than `assets/`, the theme's portrait partial
does not look there; put it in `assets/` or use it as a resource in the page bundle.

## Automatic summary rows

Several rows appear automatically below the About page body, so you do not need to
write the links by hand:

- **Certs row**: appears when the Certs page pointed to by `params.certsSection`
  exists. It shows the number of certifications and the keywords in
  `params.certHighlights`.
- **Resume row**: appears when the page pointed to by `params.resumePath` exists. The
  text uses `params.resumeLabel` when set, otherwise the `downloadPdf` string.
- **Elsewhere row**: hidden by default. When `params.aboutElsewhereRow = true`, it
  shows the text links from `params.socialIcons` plus an automatically appended RSS
  link.

Related site parameters:

```toml
[params]
  aboutHeading = ""                    # Heading fallback when the page has no heading
  portrait = "images/portrait.jpg"     # Site-wide portrait; the About page can override it
  certsSection = "certs"
  certHighlights = ["Professional", "Associate", "Foundations"]
  resumePath = "/resume"
  resumeLabel = "View resume"
  aboutElsewhereRow = false
```

## Social icons

The icons below the portrait in the right column come from `params.socialIcons`; RSS is
appended automatically, so do not list RSS again. The row wraps and has no overall
limit: the 400px desktop column holds at most eight 40px icons per row, with a ninth
moving to the next row. Narrower layouts fit fewer per row.

```toml
[[params.socialIcons]]
  name = "github"
  url = "https://github.com/your-name"

[[params.socialIcons]]
  name = "bilibili"
  url = "https://space.bilibili.com/your-id"
  showInFooter = false

[[params.socialIcons]]
  name = "email"
  url = "mailto:you@example.com"
```

`name` chooses one of 20 built-in icons: `email`, `github`, `linkedin`, `rss`, `x` (alias
`twitter`), `mastodon`, `bluesky`, `bilibili`, `youtube`, `instagram`, `telegram`,
`wechat`, `weibo`, `zhihu`, `douyin` (alias `tiktok`), `xiaohongshu`, `discord`,
`threads`, `facebook` and `reddit`. They keep the 24×24 line style; Zhihu and
Xiaohongshu use their glyphs inside the same outlined container. Any other name falls
back to a text label; `rss` is appended automatically, so do not list it again.

The same list also feeds the profile home header and the footer. To keep a platform out
of the desktop footer, set `showInFooter = false` on that entry; omitting the field or
setting it to `true` shows it there. About and the profile header always show the full
list, and the theme always appends RSS. The example site configures 18 platforms for
About (19 icons with the appended RSS) while the footer keeps only GitHub, Bilibili,
Bluesky and RSS.

## Examples and annotated templates

- English: `exampleSite/content/about.en.md`

Both the English example and its Chinese counterpart have field-by-field comments in
their front matter, so you can copy either and replace the content.

## Common issues

- **An empty frame appears**: `portrait` is not set, or the path is neither a file
  under `assets/` nor a page resource.
- **The About layout is not recognised**: check that the front matter has
  `layout: about`, or that the path really is `/about/`.
- **No language switch link appears after changing languages**: check that both
  `about.zh.md` and `about.en.md` exist; the language switcher lists only translations
  that actually exist.

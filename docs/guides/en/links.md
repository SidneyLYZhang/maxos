# Links page configuration

The Links page is selected by `layout: links`: the page header shows the title, lead
and number of valid links, and the groups below follow the order of `groups`. Both
groups and entries live in the page's front matter. Each language keeps its own list;
there is no data file, admin interface or JavaScript.

## Minimal example

```yaml
---
title: "Links"
layout: links
groups:
  - title: "Friends"
    description: "Optional group note."
    links:
      - name: "Example"
        url: "https://example.com/"
        description: "Optional note for this entry."
---

The body appears as the lead below the page title.
```

The English file is `content/links.en.md`; the Chinese counterpart is usually
`content/links.zh.md`. Without `layout: links`, the page falls back to the ordinary
single layout and no groups are rendered.

## Field reference

| Field | Required | Description |
| --- | --- | --- |
| `title` | Yes | Page title. |
| `layout` | Yes | Set to `links` to use the link-list layout. |
| `groups` | No | Array of groups, rendered in order; the number of groups is unlimited. |
| `groups[].title` | Yes | Group heading; groups without a title are skipped. |
| `groups[].description` | No | Group note shown below the heading. |
| `groups[].links` | Yes | Array of entries in the group, rendered in order; the number of entries is unlimited. |
| `groups[].links[].name` | Yes | Link name; an entry without both `name` and `url` is skipped. |
| `groups[].links[].url` | Yes | Destination: an on-site relative path, `http(s)://`, `//` or `mailto:`. |
| `groups[].links[].description` | No | Note shown between the name and host. |

Markdown between the front matter and the end of the file becomes the lead below the
title; without body text only the title and groups appear. If no group has a valid
entry, the page shows `0 links` and a localised empty-state message.

## Behaviour and layout

- External links (`http://`, `https://`, `//`) open in a new tab with
  `rel="noopener noreferrer"`. Their row shows the host without `www.` and a `↗`, and
  the new-tab note is available to screen readers.
- On-site links and `mailto:` stay in the current tab and use `→`; no extra "this
  site" label is shown.
- Each group has a heading and optional note followed by one-column rows separated by
  fine rules: name on the left, note in the middle, host and arrow on the right. There
  are no avatars or icon columns, and the note moves below the name on narrow screens.
- Styling follows the theme's prose width, rules, weights and accent colour. Override
  `.link-group`, `.link-row` and related classes in your own CSS if needed.
- Links are managed by editing the page file and rebuilding; there is no browser-side
  admin interface.

## Add a navigation entry

Point the language's `menus.main` at `/links`. The example site puts it between Resume
and About:

```toml
[[languages.en.menus.main]]
  identifier = "links"
  name = "Links"
  pageRef = "/links"
  weight = 65
```

The desktop navigation shows every main-menu entry. The mobile top bar keeps only
About; the remaining entries stay in the mobile footer menu.

## Bilingual examples

- English: `exampleSite/content/links.en.md`
- Chinese: `exampleSite/content/links.zh.md`
- Menu configuration: `exampleSite/hugo.toml`

Both example files have field-by-field comments and use two groups ("Themes and tools"
and "Docs and learning") to demonstrate custom groups.

## Common issues

- **The page shows ordinary prose**: check that the front matter says `layout: links`.
- **A group is missing**: check that the group has a `title` and at least one entry with
  both `name` and `url`. The array key is `links`, not `items`.
- **The count looks wrong**: the header counts only entries that render; entries missing
  `name` or `url` are skipped.
- **An external link stays in the same tab**: only URLs beginning with `http://`,
  `https://` or `//` open in a new tab.

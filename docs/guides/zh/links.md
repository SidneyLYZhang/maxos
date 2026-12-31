# Links（友情链接）配置

Links 页由 `layout: links` 选中：页面顶部显示标题、导读和有效链接数量，下面按
`groups` 的顺序显示分组。分组与链接都写在页面 front matter 里，中英文各维护一份，
不需要数据文件、后台或 JavaScript。

## 最小示例

```yaml
---
title: "友情链接"
layout: links
groups:
  - title: "朋友"
    description: "可选的组说明。"
    links:
      - name: "Example"
        url: "https://example.com/"
        description: "可选的单条说明。"
---

正文会显示为页面标题下方的导读。
```

对应的英文文件是 `content/links.en.md`，中文通常是 `content/links.zh.md`。不写
`layout` 时，页面会回退到普通的单页布局，不会显示分组列表。

## 字段说明

| 字段 | 必填 | 说明 |
| --- | --- | --- |
| `title` | 是 | 页面标题。 |
| `layout` | 是 | 写 `links` 才会使用链接列表布局。 |
| `groups` | 否 | 分组数组，按书写顺序显示；分组数量不限。 |
| `groups[].title` | 是 | 分组标题；缺少标题的组会被跳过。 |
| `groups[].description` | 否 | 分组说明，显示在标题下方。 |
| `groups[].links` | 是 | 组内链接数组，按书写顺序显示，数量不限。 |
| `groups[].links[].name` | 是 | 链接名称；缺少 `name` 或 `url` 的条目会被跳过。 |
| `groups[].links[].url` | 是 | 目标地址，支持站内相对路径、`http(s)://`、`//` 和 `mailto:`。 |
| `groups[].links[].description` | 否 | 链接说明，显示在名称与域名之间。 |

页面正文（front matter 之后的 Markdown）会显示为标题下的导读；没有正文时
只显示标题与分组列表。所有分组都没有有效链接时，页面显示 `0 个链接` 和本地化的
空状态提示。

## 链接行为与布局

- 外部链接（`http://`、`https://`、`//`）在新标签页打开，带
  `rel="noopener noreferrer"`，右侧显示去掉 `www.` 的主机名和 `↗`，并为读屏器补上
  “在新标签页打开”。
- 站内链接与 `mailto:` 在当前页打开，右侧显示 `→`；不额外显示“本站”域名。
- 每个分组先显示标题与可选说明，再显示一组细线分隔的单列链接行：左侧名称，中间
  说明，右侧域名与箭头。没有头像或图标列，窄屏时说明换到名称下方。
- 样式沿用主题的正文宽度、细线、字重和强调色；需要微调时可在站点自定义 CSS 中覆盖
  `.link-group`、`.link-row` 等类名。
- 不能用页面后台增删链接；站主修改页面文件后重新构建即可。

## 增加导航入口

在语言的 `menus.main` 中指向 `/links`。示例站把它放在“简历”和“关于”之间：

```toml
[[languages.zh.menus.main]]
  identifier = "links"
  name = "友链"
  pageRef = "/links"
  weight = 65
```

桌面导航显示所有主菜单项；手机顶部导航只保留“关于”，其余入口仍在移动端页脚菜单里。

## 中英文示例

- 中文：`exampleSite/content/links.zh.md`
- 英文：`exampleSite/content/links.en.md`
- 示例站导航配置：`exampleSite/hugo.toml`

两个示例文件都带逐字段注释，并用“主题与工具”“文档与学习”两个分组演示多个自定义分组。

## 常见问题

- **页面显示了普通正文**：确认 front matter 里写的是 `layout: links`。
- **某个分组没有出现**：检查分组是否有 `title`，以及组内至少有一条同时包含 `name` 和
  `url` 的链接；字段名是 `links`，不是 `items`。
- **链接数量不对**：顶部计数只包含会渲染的有效条目；缺 `name` 或 `url` 的条目会被跳过。
- **外部链接没有开新标签页**：只有以 `http://`、`https://` 或 `//` 开头的地址会开新标签页。

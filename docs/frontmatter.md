# Frontmatter reference

Underrock reads a few standard properties from a note's frontmatter, and an `underrock` property that overrides any plugin setting for that note only.

## Standard properties

| Property | Used for |
|---|---|
| `title` | Cover page, `{title}` in header and footer, PDF title. Defaults to the file name. |
| `author` | Cover page and PDF author. |
| `date` | Cover page and `{date}`. Defaults to today, written in the document language. |
| `lang` | Document language, such as `es` or `en-GB`. Overrides the `language` setting. |

## Per-note settings

The `underrock` property uses the same structure as the plugin settings. Only the keys you write change; everything else keeps the value from **Settings → Underrock**. Unknown keys, values of the wrong type and values outside the allowed list are ignored, so a typo never breaks the export.

```yaml
---
title: Transport Networks
author: Jane Doe
lang: es
underrock:
  template: report
  page:
    size: Letter
    landscape: true
  typography:
    bodyFont: Literata
    bodySize: 12
    lineHeight: 1.4
    textAlign: justify
  headerFooter:
    header: |
      Transport Networks
      {section}
    pageNumberFormat: "{page} / {pages}"
  cover: true
  toc:
    enabled: true
    depth: 2
---
```

### Template

| Key | Values |
|---|---|
| `template` | `article`, `report`, `minimal`, or the name of a CSS file in the templates folder (without `.css`). |
| `templatesFolder` | A vault folder, such as `Templates/Underrock`. |

### Page (`page`)

| Key | Values | Default |
|---|---|---|
| `size` | `A4`, `A5`, `Letter`, `Legal` | `A4` |
| `landscape` | `true`, `false` | `false` |
| `marginTopMm` | Millimetres | `25` |
| `marginRightMm` | Millimetres | `22` |
| `marginBottomMm` | Millimetres | `25` |
| `marginLeftMm` | Millimetres | `22` |

### Typography (`typography`)

| Key | Values | Default |
|---|---|---|
| `bodyFont` | A font name, or several separated by commas | the template's (Charter, Georgia, serif) |
| `headingFont` | Same as `bodyFont` | the body font |
| `codeFont` | Same as `bodyFont` | JetBrains Mono, monospace |
| `fontsFolder` | A vault folder with TTF, OTF, WOFF or WOFF2 files named `Family-Style`, like `Inter-Bold.ttf` | none |
| `bodySize` | Points | `11` |
| `h1Size` to `h6Size` | Points | `22`, `17`, `14`, `12`, `11`, `11` |
| `lineHeight` | Multiple of the font size | `1.5` |
| `textAlign` | `left`, `center`, `right`, `justify` | `left` |
| `textColor` | `#rrggbb` | `#1a1a1a` |
| `headingColor` | `#rrggbb` | the text colour |

Typography values you leave at their default follow the template, so a template can set its own fonts and sizes.

### Page numbers, header and footer (`headerFooter`)

| Key | Values | Default |
|---|---|---|
| `pageNumbers` | `true`, `false` | `true` |
| `pageNumberPosition` | `top-left`, `top-center`, `top-right`, `bottom-left`, `bottom-center`, `bottom-right` | `bottom-center` |
| `pageNumberFormat` | Text with `{page}` and `{pages}` | `{page}` |
| `header` | Text, on as many lines as you like | empty |
| `headerPosition` | `left`, `center`, `right` | `right` |
| `headerRule` | `true`, `false`: a thin line under the header | `false` |
| `footer` | Text, on as many lines as you like | empty |
| `footerPosition` | `left`, `center`, `right` | `left` |
| `onFirstPage` | `true`, `false`: whether the first page gets the page number, header and footer | `true` |

Header, footer and page number accept `{page}`, `{pages}`, `{title}`, `{date}` and `{section}` (the current level 1 or 2 heading). Write several lines as a YAML block:

```yaml
underrock:
  headerFooter:
    header: |
      Transport Networks
      {section}
```

Quote values that start with `{`, like `pageNumberFormat: "{page} / {pages}"`, or YAML reads them as an object.

### Cover, contents and bookmarks

| Key | Values | Default |
|---|---|---|
| `cover` | `true`, `false` | `false` |
| `toc.enabled` | `true`, `false` | `false` |
| `toc.depth` | `1` to `6` | `3` |
| `toc.title` | Text | `Contents` |
| `bookmarks` | `true`, `false` | `true` |

### Figures and tables

| Key | Values | Default |
|---|---|---|
| `figureList.enabled` | `true`, `false` | `false` |
| `figureList.title` | Text | `List of figures` |
| `tables` | `center`, `left`, `full` | `center` |
| `tableList.enabled` | `true`, `false` | `false` |
| `tableList.title` | Text | `List of tables` |

### Content

| Key | Values | Default |
|---|---|---|
| `language` | A language code, such as `en` or `es` (the `lang` property wins over it) | `en` |
| `links` | `text` (plain text), `obsidian-uri` (open the note in Obsidian) | `text` |
| `footnotes` | `page` (bottom of the page), `end` (end of the document) | `page` |

## Cover page fields

The cover page shows `title` (or the file name), `author` if set, and `date` (or today). Turn it on per note with:

```yaml
---
title: Final report
author: Jane Doe
date: June 2026
underrock:
  cover: true
---
```

`date` is shown as written, so any format works. The cover uses the template's fonts and colours; a [template](templates.md) can restyle it through the `.underrock-cover`, `.underrock-cover-title`, `.underrock-cover-author` and `.underrock-cover-date` classes.

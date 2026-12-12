# Templates

A template sets the base look of a document, like a LaTeX document class. Underrock applies the template first and your typography settings on top: settings left at their default follow the template, and the ones you change win.

## Built-in templates

| Name | Look |
|---|---|
| `article` (default) | The base style: Charter serif text, left-aligned. |
| `report` | Each level 1 heading starts a new page and gets a rule below it. Justified text, larger headings, more space between paragraphs. |
| `minimal` | System sans-serif, slightly smaller text, semibold headings, plain callouts, links in the text colour. |

Pick one in **Settings → Underrock → Template**, or per note:

```yaml
underrock:
  template: report
```

## Your own templates

1. Create a folder in your vault, such as `Underrock templates`.
2. Choose it as **Templates folder** in the settings.
3. Put CSS files in it. Each file becomes a template named after the file: `Thesis.css` is used with `template: Thesis` and appears in the template dropdown.

A file with the same name as a built-in template, like `report.css`, replaces it. Relative URLs in the CSS, such as fonts or images, resolve from the file's folder, so a template can ship its own font files next to it.

Page size and margins always come from the page settings, not from the template.

## CSS variables

The simplest template only sets variables on `:root`:

| Variable | Default | Use |
|---|---|---|
| `--ur-font-body` | Charter, Georgia, serif | Body text |
| `--ur-font-heading` | the body font | Headings |
| `--ur-font-code` | JetBrains Mono, monospace | Code |
| `--ur-size-body` | `11pt` | Body text size |
| `--ur-size-h1` to `--ur-size-h6` | `22pt`, `17pt`, `14pt`, `12pt`, `11pt`, `11pt` | Heading sizes |
| `--ur-size-code` | `0.88em` | Code size, relative to the text around it |
| `--ur-line-height` | `1.5` | Line height |
| `--ur-text-align` | `left` | Alignment of paragraphs and list items |
| `--ur-paragraph-spacing` | `0.6em` | Space after paragraphs, lists, tables and blocks |
| `--ur-color-text` | `#1a1a1a` | Text |
| `--ur-color-heading` | the text colour | Headings |
| `--ur-color-muted` | `#5c5c5c` | Quotes, finished tasks, footnotes, header and footer |
| `--ur-color-accent` | `#2b5797` | Links |
| `--ur-color-border` | `#d0d0d0` | Rules, quote and embed bars, table borders |
| `--ur-color-code-bg` | `#f5f5f5` | Code and table header background |

```css
/* Sepia.css */
:root {
	--ur-font-body: "Literata", Georgia, serif;
	--ur-font-heading: "Inter", sans-serif;
	--ur-color-text: #3b2f2f;
	--ur-color-accent: #8b4513;
	--ur-line-height: 1.6;
}
```

## Styling the document

A template can override any CSS rule of the document. The content is the HTML Obsidian renders (`h1`, `p`, `blockquote`, `table`, `.callout`, `pre`…), plus these classes Underrock adds:

| Selector | Element |
|---|---|
| `.underrock-cover`, `.underrock-cover-title`, `.underrock-cover-author`, `.underrock-cover-date` | The cover page and its fields |
| `.underrock-toc`, `.underrock-toc-title`, `.underrock-toc-entry` | The table of contents |
| `.underrock-figure-list`, `.underrock-figure-list-title`, `.underrock-figure-list-entry` | The lists of figures and tables |
| `.underrock-figure`, `.underrock-figure figcaption`, `.underrock-figure-label` | A figure, its caption and its "Figure 1:" label |
| `.underrock-figure-row`, `.underrock-subfigure` | A row of subfigures, and each subfigure |
| `table > caption`, `.underrock-table-label` | A table caption and its "Table 1:" label |
| `.underrock-equation`, `.underrock-equation-number` | A numbered equation and its number |
| `.underrock-footnote`, `.underrock-footnote-ref` | A footnote at the bottom of the page, and its call in the text |

Paged.js lays out the pages, so CSS paged media rules such as `break-before: page` and `break-inside: avoid` work in templates.

```css
/* Thesis.css */
:root {
	--ur-size-h1: 28pt;
	--ur-text-align: justify;
}

h1 {
	break-before: page;
	text-transform: uppercase;
	letter-spacing: 0.05em;
}

body > h1:first-child {
	break-before: auto;
}

.underrock-cover-title {
	font-size: 32pt;
}

.underrock-figure figcaption {
	font-style: italic;
}
```

After editing a template file, select **Refresh** in the preview's toolbar to see the change.

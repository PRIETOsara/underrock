# Usage guide

This guide covers what Underrock does with each part of a note. For the settings themselves see the [frontmatter reference](frontmatter.md), and for the look of the document the [templates guide](templates.md). [sample-note.md](sample-note.md) is a note that uses most of what is described here.

## The preview

**Underrock: Open PDF preview** (command palette or the page icon in the ribbon) opens the preview in a split next to the note. It shows the same pages the export produces and follows whichever note you are editing.

- The preview redraws shortly after you stop typing, and whenever you change a setting or an embedded note.
- The toolbar shows the page count and has zoom out, zoom in, fit to width, refresh and export buttons.
- Double-click a word in the preview to jump to it in the editor.
- Links within the document, such as a table of contents entry or a figure reference, scroll the preview to their target.
- If the preview is already open, the command brings it to the front instead of opening a second one.

## Exporting

**Underrock: Export current note to PDF**, or the download button in the preview, asks where to save the file (next to the note by default) and writes the PDF there. The PDF's title, author and language come from the note's `title`, `author` and `lang` properties, and it gets a bookmark for every heading unless *PDF bookmarks* is off.

Export needs the desktop app. On mobile the command shows a notice.

## Note properties

Underrock reads these frontmatter properties:

| Property | Used for |
|---|---|
| `title` | Cover page, `{title}` in header and footer, PDF metadata. Defaults to the file name. |
| `author` | Cover page and PDF metadata. |
| `date` | Cover page and `{date}`. Defaults to today, written in the document language. |
| `lang` | Document language for this note, such as `es` or `en-GB`. Overrides the *Language* setting. |
| `underrock` | Per-note settings. See the [frontmatter reference](frontmatter.md). |

## Language

The document language (the *Language* setting, or the note's `lang`) is used for:

- hyphenation of justified text,
- the format of the default `{date}`,
- the words before numbers: "Figure", "Table" and "Equation" in English, "Figura", "Tabla" and "Ecuación" in Spanish, and their equivalents in Catalan, Galician, Portuguese, Italian, French, German and Dutch. Other languages use the English words.

## Figures

Images become numbered figures.

- A single image is captioned with its alt text: `![[map.png|Bus routes in 2026]]` becomes "Figure 1: Bus routes in 2026". An image whose alt text only sets its size, like `![[map.png|300]]`, is still numbered, without a caption.
- A line of text **right below** the images, in the same paragraph, becomes the caption instead.
- Images on **consecutive lines** form one figure with subfigures labelled (a), (b)… Images on the same line sit side by side; each line is a new row. Rows that don't fit the page width wrap.

```markdown
![[before.png|Before]] ![[after.png|After]]
The square before and after the works.
```

This gives one figure, "Figure 2: The square before and after the works. (a) Before (b) After", with both images side by side. Text right **above** the images stays a normal paragraph.

### Linking to a figure

Give the figure a block id and link to it:

```markdown
![[chart.png|Monthly riders]]
^riders

As [[#^riders]] shows, ridership doubled.
```

The link shows "Figure 3" and jumps to the figure. A link with an alias, like `[[#^riders|the chart]]`, keeps its own text.

Turn on *List of figures* to add a page before the note listing every figure with its caption and page number.

## Tables

A paragraph starting with `Table:` (or the word in the document language, like `Tabla:`) right above a table becomes its numbered caption, shown above the table:

```markdown
Table: Average delay per line ^delays

| Line | Delay |
| ---- | ----- |
| 1    | 2 min |
| 2    | 5 min |
```

The block id at the end of the caption line lets you link to it with `[[#^delays]]`, which shows "Table 1". Tables without a caption are left unnumbered.

*Table layout* places tables centred at their own width (the default), on the left, or across the full text width. Turn on *List of tables* to add a page listing captioned tables.

Tables made with the Sheets Extended plugin keep their merged cells.

## Equations

Display math with a block id is numbered (1), (2)… on its right, like a labelled LaTeX equation:

```markdown
$$
E = mc^2
$$
^einstein

From [[#^einstein]] we get…
```

The link shows "Equation (1)". Display math without a block id is not numbered. Inline math is never numbered.

## Footnotes

Footnotes (`[^1]`) go at the bottom of the page that first cites them, numbered in order. Later citations of the same footnote show its number without repeating the text. Set *Footnotes* to *At the end of the document* to keep Obsidian's list at the end instead.

## Links

Links within the note (to headings, figures, tables, equations) stay clickable in the PDF. Links to other notes become plain text by default; set *Links to other notes* to *Open the note in Obsidian* to turn them into `obsidian://` links that open the note in your vault. External links always stay clickable.

## Multi-note documents

A note embedded **alone on its own line** is included in place, like LaTeX's `\include`. This lets a main note gather chapters kept in separate notes:

```markdown
---
title: My thesis
author: Jane Doe
underrock:
  template: report
  cover: true
  toc:
    enabled: true
---

![[1. Introduction]]
![[2. Method]]
![[3. Results]]
![[4. Conclusions#Summary]]
```

- Each included note starts on a new page, unless nothing comes before it.
- `![[Note#Heading]]` includes only that section.
- Figures, tables, equations and footnotes are numbered across the whole document, and links between the included notes point within the PDF.
- A note that would include itself is skipped.
- The preview redraws when any included note changes, and stays on the main note when you open one of its chapters.

Embeds inside a paragraph, or several on one line, are rendered the way Obsidian shows them.

## Page breaks

Underrock avoids bad breaks on its own: headings and callout titles stay with the content that follows them, and short code blocks, images, display math and table rows are not split across pages.

To force a page break, put this on its own line:

```html
<div class="page-break"></div>
```

`<div style="page-break-after: always;"></div>` works too, so notes written for other PDF exporters keep their breaks.

## Header, footer and page numbers

The header and footer can hold several lines and these placeholders:

| Placeholder | Becomes |
|---|---|
| `{page}` | The page number. |
| `{pages}` | The total number of pages. |
| `{title}` | The note's `title`, or its file name. |
| `{date}` | The note's `date`, or today. |
| `{section}` | The current level 1 or level 2 heading. |

The page number has its own format (such as `{page} / {pages}`) and position in any corner or the middle of the top or bottom margin. *Number the first page* off leaves the first page clean, which suits a title page written by hand.

## Cover page and table of contents

*Cover page* opens the document with a title page showing the note's title, author and date, in the template's fonts and colours. It has no page number, header or footer, but still counts as page 1.

*Table of contents* adds a page listing the note's headings down to *Contents depth*, each with its page number and a link to it. Its title is set with *Contents title*.

Callouts keep their colour and title, and folded callouts are printed expanded.

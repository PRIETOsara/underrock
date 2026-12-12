<p align="center">
  <img src="assets/icon.svg" alt="Underrock logo" width="112" height="112">
</p>

<h1 align="center">Underrock</h1>

<p align="center">
  Export notes to well-typeset PDFs, with a live paginated preview next to the note.
</p>

<p align="center">
  <a href="https://github.com/christt105/underrock/actions/workflows/ci.yml"><img src="https://github.com/christt105/underrock/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <a href="https://github.com/christt105/underrock/releases"><img src="https://img.shields.io/github/v/release/christt105/underrock?include_prereleases&label=release" alt="Latest release"></a>
  <a href="LICENSE"><img src="https://img.shields.io/github/license/christt105/underrock" alt="MIT license"></a>
</p>

Underrock turns an Obsidian note into a PDF that looks like it was typeset, in the spirit of Overleaf: you write Markdown on one side and see the real pages, with their breaks, numbers and headers, on the other. The PDF is built with Obsidian's own renderer, so math, callouts, Mermaid diagrams and other plugins' output come out the way you see them in the app.

It is for anyone who hands in or shares documents written in Obsidian: students writing reports and theses, teachers preparing handouts, researchers drafting papers and people who simply want a printable note that doesn't look like a web page.

> [!NOTE]
> Underrock is in active development. The export works on the desktop app (Windows, macOS and Linux); see [Platforms and limits](#platforms-and-limits) for mobile.

## Features

- **Live paginated preview.** The PDF pages, refreshed as you type, in a pane next to the note. Zoom, fit to width, and double-click a word to jump to it in the editor.
- **One-click export.** Save the PDF anywhere on your computer, with the note's title, author and language in its metadata.
- **Templates.** *Article*, *Report* and *Minimal* built in, or your own CSS files, like a LaTeX document class.
- **Typography.** Body, heading and code fonts (including font files from your vault), sizes per heading level, line height, justified and hyphenated text, colours.
- **Page setup.** A4, A5, Letter or Legal, portrait or landscape, margins in millimetres.
- **Page numbers, header and footer**, with `{page}`, `{pages}`, `{title}`, `{date}` and the current `{section}`.
- **Cover page, table of contents and PDF bookmarks**, from the note's frontmatter and headings.
- **Numbered figures, tables and equations**, with captions, side-by-side subfigures, lists of figures and tables, and links that show "Figure 3" or "Equation (2)".
- **Footnotes** at the bottom of the page that cites them, or at the end.
- **Multi-note documents.** A main note that embeds other notes becomes one document with a chapter per note.
- **Careful page breaks.** Headings stay with their text, and short code blocks, images, math and table rows are never split.
- **Per-note settings.** Any setting can be changed for one note in its frontmatter.

## Installation

### From Community plugins

Underrock is not in the Community plugins directory yet. Once it is:

1. Open **Settings → Community plugins** and turn on community plugins if Obsidian asks.
2. Select **Browse**, search for **Underrock** and select **Install**.
3. Select **Enable**.

### With BRAT (beta versions)

1. Install and enable the [BRAT](https://github.com/TfTHacker/obsidian42-brat) community plugin.
2. In BRAT's settings, select **Add beta plugin** and enter `christt105/underrock`.
3. Enable Underrock under **Settings → Community plugins**.

BRAT keeps Underrock up to date with each release. The **Underrock: Show installed version** command tells you which build you have.

### Manually

Download `main.js`, `manifest.json` and `styles.css` from the [latest release](https://github.com/christt105/underrock/releases), put them in `<your vault>/.obsidian/plugins/underrock/` and enable Underrock under **Settings → Community plugins**.

## Usage

1. Open a note and run **Underrock: Open PDF preview** from the command palette, or select the page icon in the ribbon. The preview opens in a split and follows the note you are editing.
2. Adjust the look in **Settings → Underrock**. The preview updates as you change settings.
3. Export with **Underrock: Export current note to PDF** or the download button in the preview's toolbar, and choose where to save the file.

A minimal note for a cover page and a table of contents:

```yaml
---
title: Transport Networks
author: Jane Doe
date: 12 December 2026
lang: en
underrock:
  cover: true
  toc:
    enabled: true
---
```

The [usage guide](docs/usage.md) covers figures, tables, equations, footnotes, page breaks and multi-note documents. [docs/sample-note.md](docs/sample-note.md) is a note that exercises most of them.

## Settings

Settings live in **Settings → Underrock**, grouped like this:

| Group | What you set |
|---|---|
| Template | The base template and a folder of your own CSS templates. |
| Page | Size, orientation and margins. |
| Typography | Fonts, a folder of font files, sizes, line height, alignment and colours. |
| Page numbers, header and footer | Whether and where page numbers appear, their format, header and footer text and position, a rule under the header, and whether the first page gets them. |
| Cover, contents and bookmarks | Cover page, table of contents (depth and title) and PDF bookmarks. |
| Figures | List of figures and its title. |
| Tables | Table layout (centred, left or full width), list of tables and its title. |
| Content | Document language (for hyphenation and the words "Figure", "Table"…), how links to other notes appear, and where footnotes go. |

Every setting can be overridden for one note with an `underrock` property in its frontmatter. The [frontmatter reference](docs/frontmatter.md) lists every key and value.

## Templates

A template sets the base look of the document. Underrock comes with three:

- **Article** (the default): the base style, with serif text.
- **Report**: each level 1 heading starts a new page, justified text and larger headings.
- **Minimal**: sans-serif, compact, plain callouts.

To make your own, choose a **Templates folder** in the settings and put CSS files in it: `Thesis.css` becomes the template *Thesis*. The [templates guide](docs/templates.md) lists the CSS variables and classes you can style, with examples.

## Platforms and limits

- **Export needs the desktop app.** It prints through Electron, which Obsidian only has on Windows, macOS and Linux. On Android and iOS the export command shows a notice instead.
- **Mobile preview is untested.** The preview itself uses no desktop-only APIs and is meant to work on phones and tablets, but it hasn't been checked on a real device yet.
- **The PDF is printed by Chromium**, so text is selectable and vector, but some PDF features such as PDF/A, forms and attachments are not available.
- **Plugins that draw asynchronously** are given time to finish, but a plugin that keeps changing its output may be captured mid-update. Refresh the preview if something looks off.
- **The preview redraws when you pause typing**, not on every keystroke, and long documents take a moment to paginate.

## Privacy

Underrock works offline. It makes no network requests and collects no telemetry. It reads the notes you preview or export, the notes they embed, and the template and font folders you choose in your vault. The only file it writes outside your vault is the PDF you export, at the location you pick in the save dialog.

## Contributing

Bug reports and ideas are welcome in the [issues](https://github.com/christt105/underrock/issues). To build Underrock, run the tests or try a pull request with BRAT, see the [development guide](docs/development.md).

## Credits

Underrock is built on [Paged.js](https://pagedjs.org) (MIT) for pagination and [pdf-lib](https://pdf-lib.js.org) (MIT) for PDF metadata and bookmarks.

## License

[MIT](LICENSE)

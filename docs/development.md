# Development

Requires Node.js 22 or later.

```sh
npm install
npm run dev          # rebuild main.js on every change
npm run lint
npm run typecheck
npm test             # unit tests
npm run test:layout  # pagination tests in headless Chromium
npm run build        # typecheck and production bundle
```

To try it in a vault, clone the repository into `<vault>/.obsidian/plugins/underrock/`, run `npm run dev` there and enable the plugin. The [Hot Reload](https://github.com/pjeby/hot-reload) plugin reloads it on every rebuild.

## Tests

Unit tests use [Vitest](https://vitest.dev) and live next to the code as `*.test.ts`. The `obsidian` package only ships type definitions, so tested modules must not import it at runtime.

Layout tests (`*.layout.test.ts`) paginate documents with Paged.js in Chromium through Playwright and check page breaks and the printed PDF. Run `npx playwright install chromium` once before the first run.

## Code layout

- `src/main.ts`: plugin entry point, commands and ribbon icon.
- `src/render/`: the render pipeline, from a note to standalone HTML with its own stylesheet (figures, tables, equations, footnotes, included notes, links).
- `src/pagination/`: page setup, page-break rules and the Paged.js document.
- `src/engines/`: PDF engines behind the `PdfEngine` interface. `html/` prints the paged document with Electron; a Typst engine could come later for mobile.
- `src/export/`: the export command, and the `DocumentBuilder` shared with the preview.
- `src/pdf/`: PDF post-processing with pdf-lib (metadata and bookmarks).
- `src/settings/`: plugin settings, on Obsidian's declarative settings API, and the per-note overrides.
- `src/typography/`: typography settings turned into CSS variables and `@font-face` rules.
- `src/running/`: page numbers, header and footer as `@page` margin boxes.
- `src/cover/`, `src/toc/`, `src/figures/`: cover page, table of contents and lists of figures and tables.
- `src/templates/`: built-in templates and user templates from a vault folder.
- `src/preview/`: the paginated preview view, which loads the same document as the export into an iframe.

## Testing a pull request with BRAT

Every push to a pull request publishes a numbered preview pre-release tagged `<latest stable>-pr<number>.<k>` (for example `0.1.0-pr28.0`, then `.1`, `.2`), and a bot comment on the pull request lists all its builds, newest first. In BRAT, choose **Add beta plugin with frozen version**, enter `PRIETOsara/underrock` and the tag you want. Previews rank below the stable release, so BRAT's *latest version* mode never picks them. Earlier builds are kept until the pull request is closed, which deletes them all.

## Releasing

`npm version <x.y.z>` bumps `manifest.json` and `versions.json`, commits and creates the tag. Pushing the tag runs the release workflow, which builds the plugin and attaches `main.js`, `manifest.json` and `styles.css` to a GitHub Release, with build provenance attestations. Tags with `-alpha` or `-beta` are published as pre-releases.

The Community plugins directory installs from the release whose tag equals the `version` in `manifest.json` on the default branch, so that version must be a plain `x.y.z` without a prerelease suffix.

## Logo

`assets/logo.svg` is the mark on a transparent background, and `assets/icon.svg` the same mark on a rounded tile, used in the README. `assets/icon.png` is a 512 × 512 export of the tile for the directory listing.

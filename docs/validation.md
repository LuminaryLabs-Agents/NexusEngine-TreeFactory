# Validation

This guide describes the repository checks and a focused manual browser pass. It does not record a pass result.

## Prerequisites

Use Node.js 20 or later. The Pages workflow uses Node.js 22.

## Automated checks

Run these commands from the repository root:

```bash
npm test
npm run build
```

- `npm test` runs the five test modules listed in `tests/run-all.mjs`. They cover species presets and deterministic draft conversion, TreeFactory state and ledgers, capture-plan construction and selection, tree object-contract decoration, and CDN fallback behavior.
- `npm run build` creates the static `dist/` output by copying the app entry files and `src/` tree.

For the complete repository check, run:

```bash
npm run check
```

`npm run check` syntax-checks JavaScript files in `src/`, `scripts/`, and `tests/`; runs the test suite; builds the static site; and verifies required generated files, including `dist/index.html`, `dist/styles.css`, `dist/src/app.js`, and the two TreeFactory domain-kit modules.

## Manual browser validation

After a successful build, start the local server:

```bash
npm run serve
```

Verify the following in the browser:

1. The lab starts without its fatal-error panel and generates the default tree.
2. Selecting a species, changing a control, resetting the species, and randomizing the seed produce a generated tree and updated build statistics.
3. Each LOD option, including Impostor and Automatic, updates the viewport status; the active capture-grid cell follows the rendered view.
4. The capture atlas has the displayed frame count and the object-contract preview is populated.
5. Preset import accepts an exported preset and rebuilds the tree.
6. Each export control produces its labeled format: preset JSON, object JSON, LOD0 GLB, and impostor atlas PNG.

## Scope and limits

The automated checks validate domain behavior, import fallback behavior, JavaScript syntax, and static build output. The browser, WebGL rendering, GPU atlas capture, downloads, and imported runtime modules require the manual pass above.

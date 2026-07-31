# Operations

## Scope

TreeFactory is a static browser lab. Its application code runs from `index.html`; build output is written to `dist/`.

## Local operation

Use Node.js 20 or later.

```bash
npm test
npm run build
npm run serve
```

`npm run serve` serves the repository root on port `4173` by default. Set `PORT` to use a different port.

At startup, the browser loads Three.js and pinned NexusEngine modules. A startup failure is shown in the page's fatal-error overlay. The CDN loader stops fallback attempts when it finds a deterministic module-graph 404.

## Lab workflow

1. Choose a species preset and edit the available shape, growth, material, and capture controls.
2. With **Live rebuild** enabled, edits schedule a rebuild after 180 ms. Otherwise, select **Generate**.
3. Inspect the viewport, selected LOD mode, bounds option, turntable option, build statistics, object-contract preview, and capture atlas.
4. Export one of the available artifacts:
   - TreeFactory preset JSON
   - Nexus object JSON
   - LOD0 GLB
   - Impostor atlas PNG
5. Import a preset JSON to replace the active draft and rebuild.

The active application state includes bounded generation and export ledgers, but the inspected application source does not persist state between browser sessions. Use preset export when a draft must be retained.

## Validation and build

```bash
npm test
npm run check
npm run build
```

- `npm test` runs the five repository test modules.
- `npm run check` syntax-checks JavaScript, runs the tests, builds `dist/`, and verifies required build outputs.
- `npm run build` removes and recreates `dist/`, then copies `index.html`, `styles.css`, `.nojekyll`, and `src/`.

Do not treat `dist/` as source: it is generated and ignored by Git.

## Deployment

`.github/workflows/pages.yml` deploys GitHub Pages on pushes to `main` and can also be run manually. It uses Node.js 22, runs `npm run check`, uploads `dist/`, then deploys the Pages artifact.

## Capture boundary

The capture plan is renderer-neutral and records the object pivot, ground anchor, framing settings, atlas layout, and view frames. The current Three.js tree adapter performs GPU atlas capture. A generic capture adapter is documented as a future plan; it is not implemented in this repository.

## Operational limits

- TreeFactory preserves the universal `nexus-object-descriptor/1` contract through the installed compatibility adapter and Core Object validation.
- TreeFactory preset and object exports are browser downloads; the repository does not implement an upload or server-side storage path.
- The TreeFactory domain remains renderer-agnostic; DOM, canvas, Three.js, WebGL, and download behavior stay in application or adapter code.

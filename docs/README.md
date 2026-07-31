# Documentation

This directory explains the current TreeFactory implementation. The repository is a browser-based laboratory for creating, inspecting, and exporting deterministic procedural-tree assets.

## Start here

- [Architecture](ARCHITECTURE.md) explains domain boundaries, the data flow, and the capture-plan boundary.
- [Adding a species](ADDING_SPECIES.md) describes the preset-registry workflow.
- [Exports](EXPORTS.md) describes the files produced by the lab.
- [Operations](operations.md) covers local use, deployment, and operational limits.
- [Validation](validation.md) defines automated and browser checks.
- [Visual identity](visual-identity.md) documents the repository image pack and current interface palette.

## Current implementation

The application entry point is `index.html`, which loads `src/app.js`. It creates a Three.js scene, installs NexusEngine and procedural-tree kits, then installs the TreeFactory domain kit.

The TreeFactory domain owns species presets, editable drafts, deterministic build requests, and generation/export ledgers. Its renderer-neutral modules are in `src/domain/`:

- `species-presets.js` defines the current ten presets and converts drafts to tree presets.
- `tree-factory-state.js` creates, updates, validates, and snapshots serializable lab state.
- `tree-factory-domain-kit.js` exposes that state through the `treeFactory` domain service.
- `capture-plan.js` creates and validates renderer-neutral capture views and atlas-cell assignments.
- `tree-object-contract-adapter.js` preserves valid tree object descriptors or repairs missing/invalid ones with the installed procedural-tree converter and NexusEngine validation.

The browser adapter remains outside those domain modules:

- `src/app.js` builds tree descriptors, procedural-object material/LOD/capture descriptors, and render assets; it also drives the viewport and export actions.
- `src/export/game-ready-exporter.js` downloads JSON, GLB, and PNG files.
- `src/ui/control-schema.js` defines editable shape, growth, material, and capture controls.
- `src/vendor/` loads pinned NexusEngine modules and implements the CDN import fallback behavior.

The UI supports species selection, draft editing, seed randomization, LOD viewing, bounds and turntable display, capture-atlas inspection, preset import, and export of a TreeFactory preset, Nexus object JSON, LOD0 GLB, and impostor PNG.

## Local commands

The package requires Node.js 20 or later.

```bash
npm test
npm run check
npm run serve
```

`npm run serve` defaults to port `4173`. The build script creates `dist/` by copying the static entry files and `src/`.

## Repository map

```txt
index.html                 browser shell and import map
src/
  app.js                  application composition and Three.js integration
  domain/                 renderer-neutral TreeFactory behavior
  export/                 browser download helpers
  ui/                     editable-control schema
  vendor/                 pinned-module loading and compatibility wiring
scripts/                  test, build, check, and local-server commands
tests/                    domain, adapter, and CDN-loader checks
docs/                     focused implementation documentation
```

## Compatibility and planned work

Historical compatibility note: the installed procedural-tree API may provide a missing or invalid `objectDescriptor`. The local compatibility adapter addresses this at the TreeFactory boundary; it does not recreate tree morphology or the universal object contract.

Planned, not implemented here: `ARCHITECTURE.md` identifies a generic `three-object-capture-adapter-kit` that could replace the current tree-specific GPU atlas capture without changing TreeFactory presets or object descriptors.

## Deployment

The included Pages workflow validates and deploys `dist/` after pushes to `main`. The current public lab is available at [luminarylabs-agents.github.io/NexusEngine-TreeFactory](https://luminarylabs-agents.github.io/NexusEngine-TreeFactory/).

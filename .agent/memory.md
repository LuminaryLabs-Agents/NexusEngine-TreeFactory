# Repository Memory

## Purpose

Implemented: this repository is a static browser laboratory for editing deterministic procedural-tree drafts, inspecting generated tree assets, and exporting game-ready representations. It composes NexusEngine core-object, procedural-object, and procedural-tree services rather than implementing those services locally.

## Architecture and ownership

- `src/domain/species-presets.js` owns immutable species presets and conversion between editable drafts and `nexus-tree-preset/1` data.
- `src/domain/tree-factory-state.js` owns serializable TreeFactory state, build-request creation, and bounded generation/export ledgers.
- `src/domain/tree-factory-domain-kit.js` exposes that state as the renderer-agnostic `treeFactory` domain service.
- `src/domain/capture-plan.js` owns renderer-neutral capture-plan data: pivot, ground anchor, views, framing, atlas cells, and selection.
- `src/domain/tree-object-contract-adapter.js` is a compatibility adapter. It preserves valid `nexus-object-descriptor/1` data or regenerates invalid/missing descriptors through the installed official converter, validates them through NexusEngine, and keeps a bounded cache outside the frame loop.
- `src/app.js` is the browser composition root. It creates the Three.js scene and NexusEngine runtime, builds tree and procedural-object descriptors, renders assets, handles UI, and coordinates exports.
- `src/export/game-ready-exporter.js` contains browser download and GLB-export behavior. Browser, Three.js, canvas, GPU, and download behavior must remain outside renderer-neutral domain modules.
- `src/vendor/` loads pinned NexusEngine modules through the CDN import gateway. Keep immutable pins and the deterministic-404 behavior intact.

Tree meaning remains separate from live Three.js objects. Application-domain state is cloneable/serializable; renderer assets are not stored in that state.

## Implemented behavior

- The preset registry currently contains ten species and produces editable drafts with morphology, material, and capture fields.
- A build request derives a deterministic tree ID from species and seed, plus LOD and capture settings.
- The app builds a procedural tree, registers its universal object descriptor, creates PBR/material/LOD/capture descriptors, creates a capture plan, and renders the resulting asset.
- The UI supports species selection, draft editing, optional live rebuild, seed randomization, reset, LOD selection, bounds, turntable rotation, preset import, and JSON/GLB/PNG exports.
- The exported object JSON includes the core object, procedural-object metadata, capture plan, and tree asset snapshot. GLB export uses LOD0; impostor PNG export uses the active tree renderer atlas.

## Conventions

- Reuse NexusEngine contracts and installed procedural-tree behavior instead of recreating universal object, morphology, or renderer adapter logic locally.
- Preserve `nexus-object-descriptor/1` output and validate repaired descriptors through NexusEngine Core Object.
- Add species through `TREE_SPECIES` in `src/domain/species-presets.js`.
- Keep dependency commit pins immutable in the browser loading path.
- Domain kits declare a domain path, API name, services, and renderer-agnostic ownership metadata.
- Generation and export ledgers are bounded to 50 and 100 entries respectively.

## Build, validation, and delivery

- `npm test` runs the domain, adapter, and CDN-import tests listed in `tests/run-all.mjs`.
- `npm run build` creates a static `dist/` directory by copying the HTML, styles, marker file, and `src/`.
- `npm run check` syntax-checks source/scripts/tests, runs the test suite, builds, and verifies required build outputs.
- `.github/workflows/pages.yml` runs `npm run check` and deploys `dist/` for pushes to `main`.

## Historical and planned boundary

Historical compatibility context: the pinned procedural-tree package may return a legacy tree descriptor without the newer object-descriptor decoration; the local adapter deliberately bridges that gap through the package's official converter.

Planned: GPU atlas baking is still tree-adapter-specific. A future generic capture adapter may consume the existing renderer-neutral capture plan without changing TreeFactory presets or object descriptors.

# Repository profile

## Purpose

NexusEngine TreeFactory is a self-contained browser laboratory for editing, generating, inspecting, and exporting deterministic procedural trees. It combines TreeFactory-owned species presets and editable state with NexusEngine object, procedural-object, and procedural-tree services.

## Implemented behavior

- The static browser app presents 10 built-in tree species and controls for morphology, materials, capture settings, LOD display, bounds, turntable rotation, seed randomization, and live rebuilds.
- A build creates a procedural tree, registers a `nexus-object-descriptor/1`, produces PBR, LOD, and capture-profile data, renders a Three.js asset, and records generation metadata.
- Supported exports are editable TreeFactory preset JSON, Nexus object JSON, LOD0 GLB, and impostor-atlas PNG. Preset JSON can be imported.
- TreeFactory state is serializable and maintains bounded generation and export ledgers.
- The renderer-neutral capture plan records pivot, ground anchor, capture views, framing, and atlas cells.

## Architecture and ownership

```txt
src/app.js
  browser UI, Three.js scene, runtime wiring, build/render/export orchestration

src/domain/
  species presets, serializable draft state, TreeFactory domain kit,
  capture-plan diagnostics, object-contract compatibility adapter

src/ui/control-schema.js
  editable-control definitions

src/export/game-ready-exporter.js
  browser download helpers and GLB export

src/vendor/
  immutable-pinned NexusEngine module loading and kit re-exports
```

TreeFactory owns species presets, drafts, build/export ledgers, and capture diagnostics. NexusEngine owns universal object identity and lifecycle; the installed procedural kits own tree generation plus material, LOD, and capture-profile descriptors. Three.js-specific geometry, GPU capture, textures, and GLB export remain adapter or application concerns.

The compatibility adapter decorates procedural-tree descriptors with a valid universal object descriptor when the installed tree API omits or supplies an invalid one. It uses the installed converter and NexusEngine validation rather than reimplementing the object contract.

## Conventions

- Add species through `src/domain/species-presets.js`.
- Preserve `nexus-object-descriptor/1` output and immutable dependency pins in `src/vendor/nexusengine.js` and `src/vendor/nexus-kits.js`.
- Keep tree meaning and application state renderer-neutral and serializable; do not move DOM, Canvas, WebGL, download, or browser-input behavior into renderer-neutral modules.
- Use the existing domain-service-kit pattern and clone returned state to avoid exposing mutable internal state.
- Source is ES modules; `package.json` requires Node.js 20 or later.

## Validation and delivery

- `npm test` runs five focused Node test files for presets, state, capture plans, object-contract adaptation, and module-load fallback behavior.
- `npm run build` creates `dist/` by copying the static entry files and `src/`.
- `npm run check` syntax-checks source, scripts, and tests, then runs the tests and build.
- The included GitHub Pages workflow runs `npm run check` and deploys `dist/` for pushes to `main`.

## Planned and historical notes

- Historical compatibility: the local adapter exists because the pinned procedural-tree API may not decorate generated descriptors with the newer object descriptor even though it exports the official converter.
- Planned capture evolution: the current tree-specific Three.js adapter bakes the GPU atlas. Documentation describes a future generic capture adapter that would consume the same capture plan without changing TreeFactory presets or object descriptors.

# Start Here

## Purpose

TreeFactory is a public browser laboratory for editing deterministic procedural-tree drafts, inspecting generated assets and capture data, and exporting tree assets.

## Start points

- `src/app.js` composes the browser UI, Three.js scene, NexusEngine kits, generation flow, previews, and exports.
- `src/domain/species-presets.js` owns the species registry and conversion between editable drafts and procedural-tree presets.
- `src/domain/tree-factory-state.js` owns serializable TreeFactory state, build requests, and bounded generation/export ledgers.
- `src/domain/tree-factory-domain-kit.js` exposes that state through the TreeFactory domain service.
- `src/domain/capture-plan.js` owns the renderer-neutral capture-plan representation.
- `src/domain/tree-object-contract-adapter.js` repairs missing or invalid tree object descriptors with the installed official converter and validates them through NexusEngine.

## Boundaries

- Keep TreeFactory species, drafts, build/export ledgers, and capture diagnostics in the TreeFactory domain.
- Reuse NexusEngine for universal object identity and lifecycle; preserve `nexus-object-descriptor/1` output.
- Reuse the procedural-object kits for material, LOD, and capture-profile descriptors.
- Keep Three.js rendering, GPU atlas capture, GLB export, Canvas, DOM, downloads, and browser input in adapters or application code.
- Keep application state serializable. The renderer-neutral capture plan records pivot, ground anchor, view directions, atlas cells, and framing intent.

## Current behavior

- The preset registry supplies ten species. A selected species and seed produce an editable draft and deterministic build request.
- The app generates a tree descriptor, registers its object descriptor, generates PBR fields and LOD descriptors, builds a capture profile and plan, then creates a Three.js render asset.
- The UI supports manual or live rebuilds, species selection, draft editing, LOD selection, bounds, turntable rotation, preset import, and JSON, GLB, and atlas-PNG export.
- The browser gateway pins NexusEngine, NexusEngine-Kits, and NexusEngine-ProtoKits to commit hashes. Its fallback loader stops on a detected module-graph 404.

## Validation

```bash
npm test
npm run build
npm run check
npm run serve
```

`npm test` runs the repository’s five test modules. `npm run check` performs JavaScript syntax checks, runs those tests, creates `dist/`, and verifies required build output.

## Change guidance

- Add a species only through `TREE_SPECIES` in `src/domain/species-presets.js`.
- Do not recreate tree-generation or universal object-contract behavior supplied by the NexusEngine dependencies.
- Keep the object-contract compatibility adapter renderer-agnostic and off the frame loop.
- Update documentation and existing validation coverage when behavior changes.
- The Pages workflow validates with `npm run check` and deploys pushes to `main`.

## Planned boundary

The current GPU impostor atlas is produced by the tree-specific Three.js adapter. Documentation describes a future generic capture adapter that would consume the same capture plan; it is not implemented in this repository.

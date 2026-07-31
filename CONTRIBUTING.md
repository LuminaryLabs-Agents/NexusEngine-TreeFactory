# Contributing

Contributions should preserve TreeFactory's deterministic, renderer-neutral tree domain while keeping browser and GPU work in adapters.

## Prerequisites

- Node.js 20 or later.
- A modern browser with WebGL support for interactive local use.

The repository currently has no package dependencies to install. Run the lab locally with:

```bash
npm run serve
```

Then open `http://localhost:4173`.

## Start here

Before changing behavior, read:

- `AGENTS.md`
- `.agent/start-here.md`
- `docs/ARCHITECTURE.md`

Use a focused branch and pull request. Keep `main` protected as the reviewed, deployable branch.

## Make focused changes

Keep the smallest coherent scope and follow the ownership boundaries:

- `src/domain/` owns species presets, editable drafts, build and export ledgers, and renderer-neutral capture-plan diagnostics.
- NexusEngine and its procedural-object and procedural-tree kits own universal object identity, lifecycle, materials, LOD descriptors, tree morphology, PBR fields, and tree snapshots.
- `src/app.js`, `src/export/`, and the tree render adapter boundary own DOM, Three.js, WebGL, browser input, downloads, rendering, and GPU capture.

Do not move DOM, canvas, Three.js, WebGL, download, or browser-input behavior into renderer-neutral domain modules. Keep application state serializable, and do not duplicate tree generation or universal object-contract logic supplied by NexusEngine.

## Common change locations

| Change | Primary location |
| --- | --- |
| Add or revise a species preset | `src/domain/species-presets.js` |
| Edit state, build requests, or ledgers | `src/domain/tree-factory-state.js` |
| Change TreeFactory's domain API | `src/domain/tree-factory-domain-kit.js` |
| Change capture-plan diagnostics | `src/domain/capture-plan.js` |
| Maintain object-contract compatibility | `src/domain/tree-object-contract-adapter.js` |
| Change controls or browser behavior | `src/ui/control-schema.js` and `src/app.js` |
| Change export behavior | `src/export/game-ready-exporter.js` |

For species work, follow `docs/ADDING_SPECIES.md`: add the registry entry and preserve deterministic output for a fixed species, draft, and seed.

## Dependency and adapter conventions

NexusEngine runtime modules are loaded through `src/vendor/`. Preserve the immutable commit pins in `src/vendor/nexusengine.js` and `src/vendor/nexus-kits.js`. The CDN gateway deliberately stops equivalent-CDN retries when it detects a deterministic module-graph 404; retain that behavior when changing the gateway.

The object-contract adapter may repair a missing or invalid tree `objectDescriptor` using the official procedural-tree converter and NexusEngine validation. It must not recreate tree morphology, the universal object contract, renderer objects, or GPU work.

## Validate changes

Run the relevant existing checks before claiming a change is complete:

```bash
npm test
npm run build
```

For the full repository check, including JavaScript syntax checks, tests, and the static build, run:

```bash
npm run check
```

The existing tests cover species presets, TreeFactory state, capture plans, the object-contract adapter, and CDN fallback behavior. Update the relevant existing test when behavior changes; do not add a new test file unless the change requires one.

## Documentation and style

- Keep native ES modules and the established JavaScript style: double quotes and semicolons.
- Preserve schema names and serializable descriptor shapes unless the behavior change explicitly requires otherwise.
- Update the relevant files under `docs/` and `README.md` when user-visible behavior, architecture, exports, or species authoring changes.
- Describe implemented behavior as current behavior. Label future work as planned rather than present.

The GitHub Pages workflow validates with `npm run check` and publishes the generated `dist/` directory after pushes to `main`.

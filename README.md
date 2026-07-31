# NexusEngine TreeFactory

A browser-based laboratory for editing, generating, inspecting, and exporting deterministic procedural trees. TreeFactory owns species presets, editable serializable drafts, build/export ledgers, and capture-plan diagnostics; NexusEngine kits provide the shared object, procedural-object, and tree-generation contracts.

![NexusEngine TreeFactory cover](docs/assets/brand/social-card.png)

## Live lab

[Open NexusEngine TreeFactory](https://luminarylabs-agents.github.io/NexusEngine-TreeFactory/)

## Capabilities

- Choose from ten built-in species presets: Oak, Pine, Birch, Willow, Baobab, Redwood, Acacia, Cypress, Maple, and Deadwood.
- Edit tree shape, growth, material, and impostor-capture settings.
- Generate a tree from the selected preset and seed, with optional live rebuilds.
- Inspect LOD0, LOD1, LOD2, impostor, or automatic LOD selection; optionally show bounds or rotate the tree.
- Preview the generated capture atlas, capture angles, build statistics, and object-contract data.
- Import editable presets and export:
  - TreeFactory preset JSON (`*.tree-factory-preset.json`)
  - Nexus object package JSON (`*.nexus-object.json`)
  - LOD0 GLB (`*-lod0.glb`)
  - Impostor atlas PNG (`*-impostor.png`)

## Local use

Requires Node.js 20 or later.

```bash
npm test
npm run check
npm run serve
```

`npm run serve` serves the repository root on port `4173` by default. The build copies the static application into `dist/`; `npm run check` performs syntax checks, runs the tests, and verifies that build output is present.

## Architecture

```txt
TreeFactory domain
├── species presets
├── editable draft state
├── deterministic build requests
├── generation and export ledgers
└── renderer-neutral capture plans

NexusEngine and imported kits
├── core object registry and lifecycle
├── procedural-object material, LOD, and capture-profile descriptors
└── procedural tree generation, PBR fields, LOD, snapshots, and Three.js rendering

Browser adapter
├── Three.js viewport and GPU assets
└── JSON, GLB, and PNG downloads
```

The application keeps tree meaning and serializable application state outside the Three.js adapter. A compatibility adapter preserves a valid `nexus-object-descriptor/1` on generated tree descriptors or recreates and validates a missing or invalid descriptor through the imported tree converter and NexusEngine validation.

## Runtime pins

The browser loads immutable NexusEngine revisions:

```txt
NexusEngine             c5548de504072bf09eb68986b98aca0292903803
NexusEngine-Kits        9673594de5669b4691737b91a9d56fa282e74370
NexusEngine-ProtoKits   956fe5431d573079a5f3a46597f89055676f3eab
```

## Capture boundary

TreeFactory creates a renderer-neutral capture plan with a canonical pivot, ground anchor, capture views, atlas cells, and framing intent. The current imported tree-specific Three.js adapter bakes the GPU atlas. Repository documentation identifies a generic capture adapter as planned; it is not implemented here.

## Repository guide

- `src/domain/species-presets.js` - built-in species and draft-to-tree-preset conversion
- `src/domain/tree-factory-state.js` - serializable state, build requests, and ledgers
- `src/domain/tree-factory-domain-kit.js` - TreeFactory domain-service kit
- `src/domain/capture-plan.js` - capture-plan creation and validation
- `src/domain/tree-object-contract-adapter.js` - object-descriptor compatibility adapter
- `src/app.js` - browser composition, viewport, controls, and exports
- `docs/ADDING_SPECIES.md` - species extension guidance
- `docs/ARCHITECTURE.md` - domain and data-flow detail
- `docs/EXPORTS.md` - exported-package contents
- `docs/operations.md` - local operation and deployment behavior
- `docs/validation.md` - automated and browser validation

## Delivery

The included GitHub Pages workflow validates the project, builds `dist/`, and deploys on pushes to `main` or through manual dispatch. Runtime imports use commit-pinned NexusEngine sources; the import helper stops retries when it detects a deterministic module-graph 404.

## License

[MIT](LICENSE)

# AGENTS.md

## Purpose

NexusEngine TreeFactory is a public browser laboratory for editing, generating, inspecting, capturing, and exporting deterministic procedural trees. It integrates NexusEngine object services and procedural-tree kits without reimplementing their contracts.

## Start here

Read [`.agent/start-here.md`](.agent/start-here.md) before changing behavior. Current source-of-truth modules are:

```txt
src/domain/species-presets.js
src/domain/tree-factory-state.js
src/domain/tree-factory-domain-kit.js
src/domain/capture-plan.js
src/app.js
```

## Required workflow

- Use a focused review branch and pull request; do not commit directly to `main`.
- Find the owning domain before adding behavior.
- Reuse NexusEngine and procedural-tree contracts before creating local equivalents.
- Keep application-domain state serializable and return cloned snapshots across its API boundary.
- Preserve immutable runtime dependency pins in `src/vendor/nexusengine.js` and `src/vendor/nexus-kits.js`.
- Update relevant documentation and existing tests when behavior changes.
- Validate before claiming completion:

```bash
npm test
npm run build
```

Use `npm run check` for the full syntax, test, and static-build check. The build regenerates `dist/`.

## Ownership and boundaries

```txt
TreeFactory domain
  species presets
  editable drafts and snapshots
  deterministic build requests
  generation and export ledgers
  renderer-neutral capture plans

Tree object-contract compatibility adapter
  repairs missing or invalid object descriptors
  uses the official tree converter and Core Object validation
  maintains bounded compatibility diagnostics/cache

NexusEngine and procedural-tree kits
  object identity and lifecycle
  tree generation
  PBR, LOD, and capture-profile descriptors
  tree asset snapshots

Browser application and export adapter
  DOM input and UI
  Three.js/WebGL rendering and GPU capture
  browser downloads and GLB export
```

Do not move DOM, Canvas, Three.js, WebGL, download, or browser-input behavior into renderer-neutral domain modules. Do not duplicate procedural tree generation or the universal object contract locally.

## Data and contract conventions

- Add species through `TREE_SPECIES` in `src/domain/species-presets.js`.
- Keep tree meaning separate from live Three.js objects.
- Preserve `nexus-object-descriptor/1` output and register the descriptor through NexusEngine Core Object.
- Keep the TreeFactory domain at `n:object:procedural:tree:factory`.
- Treat the compatibility adapter as a boundary repair only: it may decorate a tree descriptor through the official converter, but must not generate morphology, own GPU work, or redefine the object schema.
- Keep capture plans renderer-neutral. They record pivot, ground anchor, views, framing, and atlas cells.

## Current capture boundary

The current tree-specific Three.js adapter performs GPU atlas capture. A generic capture adapter is documented as future work only; do not describe it as implemented or make TreeFactory presets and object descriptors depend on it.

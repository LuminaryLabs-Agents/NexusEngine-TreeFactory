# Change log

## 2026-07-31 - Documentation and visual package

- Added maintainer, operations, validation, security, contribution, and visual-identity guidance.
- Added an operational `.agent/` workspace and repository profile.
- Added a validated repository image pack under `docs/assets/brand/`.
- Reconciled the contributor workflow around review branches while preserving the existing application behavior.

## 0.1.0 - 2026-07-12 baseline

### Implemented

- Browser lab supports deterministic procedural-tree generation from editable species drafts and seeds.
- The species registry contains ten presets: Oak, Pine, Birch, Willow, Baobab, Redwood, Acacia, Cypress, Maple, and Deadwood.
- Editable controls cover morphology, material fields, and capture settings. TreeFactory state is serializable and records bounded generation and export ledgers.
- TreeFactory creates renderer-neutral build requests and capture plans, including pivot, ground anchor, view directions, atlas cells, and framing settings.
- Generated trees are registered as `nexus-object-descriptor/1` objects. The compatibility adapter preserves valid descriptors or recreates invalid or missing ones through the installed procedural-tree converter and validates them through NexusEngine.
- The browser adapter renders tree LODs and impostors, displays the capture atlas and plan, and exports a TreeFactory preset JSON, Nexus object JSON, LOD0 GLB, and impostor PNG.
- Runtime imports use the repository's pinned NexusEngine module revisions. The CDN loader stops equivalent retries when it identifies a deterministic module-graph 404.
- Automated checks cover species drafts, TreeFactory state, capture plans, object-contract adaptation, and CDN fallback behavior. The check script also performs JavaScript syntax checks and creates the static `dist/` output.

### Planned

- Replace tree-specific GPU atlas baking with a generic capture adapter that consumes the existing capture plan and returns per-view projected-framing metadata. TreeFactory preset and object-descriptor formats are intended to remain unchanged.

### Validation status

- The repository provides syntax, domain, adapter, CDN-loader, static-build, and GitHub Pages checks. See `docs/validation.md`.

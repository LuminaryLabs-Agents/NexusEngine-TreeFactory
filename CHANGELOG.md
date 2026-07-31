# Changelog

All notable repository changes are documented here.

## [Unreleased]

### Planned

- Replace the tree-specific GPU atlas capture path with a generic capture adapter while retaining the existing capture-plan and object-descriptor boundaries.

## [0.1.0] - 2026-07-12

### Added

- Browser laboratory for generating deterministic procedural trees from editable species presets and seeds.
- Ten included presets: Oak, Pine, Birch, Willow, Baobab, Redwood, Acacia, Cypress, Maple, and Deadwood.
- Editable morphology, material, capture, and impostor-atlas controls, plus LOD0, LOD1, LOD2, impostor, and automatic LOD display modes.
- Serializable TreeFactory state, deterministic build requests, generation records, export records, snapshots, and preset import/export.
- Nexus object-contract compatibility adapter that preserves valid descriptors and repairs missing or invalid descriptors through the installed converter and Core Object validation.
- Renderer-neutral capture plans with pivot, ground anchor, capture views, framing intent, and atlas-cell assignments.
- Exports for TreeFactory preset JSON, Nexus object JSON, LOD0 GLB, and impostor-atlas PNG.
- Validation scripts and coverage for species presets, TreeFactory state, capture plans, object-contract adaptation, and CDN import fallback behavior.

### Changed

- Hardened runtime imports with immutable pins and deterministic module-graph fallback behavior.
- Added object-contract repair through the installed converter and NexusEngine Core Object validation.

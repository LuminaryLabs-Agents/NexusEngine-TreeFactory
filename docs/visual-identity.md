# Visual identity

## Repository image pack

The reusable repository assets live in `docs/assets/brand/`:

- `logo-transparent.png` is the full-resolution transparent mark.
- `logo-1024.png`, `logo-512.png`, and `logo-256.png` are padded size variants.
- `logo-mask.svg` is the editable single-color variant.
- `cover-1280x640.png` is the normalized cover.
- `social-card.png` combines the cover with the mark.
- `manifest.json` records source hashes, dimensions, processing settings, and validation.

The mark combines a branching tree, layered procedural canopy, roots, and growth rings. The cover shows the implemented workflow as parameters to branching structure to species variation to export artifacts. Use the pack for repository presentation; do not infer new runtime capabilities from it.

## Brand palette

| Role | Color |
| --- | --- |
| Deep forest | `#102B22` |
| Primary green | `#175C3A` |
| Leaf green | `#8BD27D` |
| Muted amber | `#D9A62E` |
| Warm ivory | `#F4EEDB` |

## Implemented composition

- A dark, compact workbench frames a central rendered-tree viewport.
- The top bar contains the product name and primary build actions.
- The left panel is for species selection and editable tree controls; the right panel is for build facts, capture diagnostics, object data, and exports.
- At widths below 1100px the right panel is hidden. At widths below 760px both side panels, the subtitle, and compact toggles are hidden.

## Implemented UI language

- The interface uses `Inter` when available, then system sans-serif fallbacks. Controls and diagnostics use intentionally small type; headings are uppercase with added letter spacing.
- Base surfaces are blue-black and dark blue-green: page `#0a1013`, top bar `#0d1519`, and panels `#111a1f`.
- The active/primary accent is leaf green `#8bd27d`. It identifies the Generate button, selected species card, range-input accent, and active capture cell.
- Ordinary controls use translucent light borders and fills with rounded corners. Viewport controls and status use dark translucent, blurred overlays.
- The capture-atlas preview uses a dark checkerboard to make transparency legible. Object-contract data is shown in compact monospace text.

## Implemented tree presentation

- The viewport uses a pale blue-gray background and matching fog (`#dbe9ee`), with a matte green circular ground plane (`#6d8f59`).
- Trees are framed from an elevated diagonal camera view, orbitable with damping, and remain grounded using the object descriptor's ground anchor.
- Lighting combines a bright hemisphere light, warm shadow-casting directional light, and cool fill light. The renderer uses sRGB output, ACES filmic tone mapping, and a 1.15 exposure.
- Species presets own bark, leaf, and leaf-tip colors. Those colors are editable through the Materials controls; they are tree data, not global interface accents.

## Usage and accessibility

- Preserve the central viewport as the dominant visual element and keep creation controls, diagnostics, and export actions in their existing functional regions.
- Reuse the existing dark surfaces, translucent control treatment, compact typography, and green active-state hierarchy when extending the interface.
- Keep DOM, Canvas, Three.js, and WebGL presentation behavior in application or adapter layers rather than renderer-neutral domain modules, as required by `AGENTS.md`.
- Use the transparent logo only over backgrounds that preserve clear edge contrast.
- Use meaningful alt text describing the deterministic tree-generation workflow when publishing the cover or social card.
- Do not crop, stretch, rotate, recolor the multicolor PNG, or add effects to the mark.

## Regeneration

Regenerate assets through the Repo Image Studio workflow documented in `docs/assets/brand/README.md`. Validate the manifest, dimensions, alpha corners, mask coverage, and full-frame composition, then visually inspect the transparent logo, cover, and social card before replacement.

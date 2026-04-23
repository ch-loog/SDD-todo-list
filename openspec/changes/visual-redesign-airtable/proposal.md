## Why

The current Todo List works functionally, but its UI is still generic and does not reflect the Airtable-inspired design language described in `airtable.md`. This change aligns the product’s visual presentation with that language so the app feels cleaner, more credible, and more brand-consistent.

## What Changes

- Restyle the overall container and background (`body` + `#app`) to a white, low-noise Airtable-like canvas.
- Redesign the `h1` into the new product name, `TaskGrid`, instead of the generic “待辦事項清單”.
- Update the input, primary add button, list items, checkbox, destructive delete button, completion summary, and empty state to match the documented visual tone.
- Apply the design language through HTML class/structure adjustments and CSS only.
- Keep all JavaScript behavior unchanged.
- Do not add new behavioral requirements or system capabilities.

## Capabilities

### New Capabilities
- `airtable-inspired-visual-redesign`: Apply the Airtable-inspired presentation system to the existing Todo List UI, including layout, typography, colors, controls, states, and empty-state treatment.

### Modified Capabilities
- None. Existing behavior remains the same; only presentation is changing.

## Impact

- `index.html`: update markup/classes and the visible `h1` label.
- CSS styles: restyle the nine UI elements to match the Airtable-inspired language.
- No JavaScript logic changes.
- No new delta specs.

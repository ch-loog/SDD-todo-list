## Context

The Todo List feature already works functionally. The change is strictly visual: align the existing `index.html` surface with the Airtable-inspired language described in `airtable.md` / `DESIGN.md`, while leaving JavaScript behavior untouched.

The implementation surface is a single HTML entry point plus CSS. The main constraint is to preserve current behavior and interaction flow while improving the visual system around it.

## Goals / Non-Goals

**Goals:**
- Apply the Airtable-inspired visual language to the nine identified UI elements.
- Keep the change limited to markup hooks, classes, and CSS.
- Preserve all existing JavaScript logic and state behavior.
- Make the product name in the `h1` read as `TaskGrid`.
- Keep checkbox and empty-state treatment consistent with the overall brand language, even though they are not explicitly defined in `DESIGN.md`.

**Non-Goals:**
- No data-model or interaction changes.
- No JS refactor.
- No backend, API, or storage changes.
- No new functional requirements.
- No accessibility redesign beyond preserving/maintaining the existing baseline.

## Decisions

1. **Use class-based styling hooks on the existing `index.html` structure**
   - Rationale: The change is visual-only, so the safest path is to add or adjust CSS hooks instead of reworking the interaction logic.
   - Alternatives considered: Rebuilding the DOM into a new component structure. Rejected because it increases regression risk without adding user value.

2. **Implement a shared visual token set for color, radius, spacing, and shadow**
   - Rationale: `airtable.md` describes a coherent system (deep navy text, Airtable Blue, 12px buttons, card radii, blue-tinted shadow). Tokens keep those decisions consistent across all nine elements.
   - Alternatives considered: One-off styles per element. Rejected because they would drift away from the documented system and be harder to maintain.

3. **Treat `TaskGrid` as the branded title, not just a label swap**
   - Rationale: The user’s Explore answer identified the product name as part of the company-like language. The `h1` should therefore feel like a side product identity, not a generic page heading.
   - Alternatives considered: Keeping the generic heading and only restyling it. Rejected because it weakens the brand alignment.

4. **Keep controls native where possible and style them to fit the system**
   - Rationale: Checkbox and delete actions should stay recognisable and accessible. The visual language should adapt the native controls rather than inventing a flashy custom treatment.
   - Alternatives considered: Fully custom controls. Rejected because the docs emphasize clarity and restraint, not novelty.

5. **Model empty state and summary as low-emphasis supporting text**
   - Rationale: The design language prioritizes hierarchy and low noise. The completion count and empty state should support the task list, not compete with it.
   - Alternatives considered: Decorative empty state artwork or large status banners. Rejected because they would add noise.

## Risks / Trade-offs

- [Style drift from the reference] → Mitigation: Stay within the documented palette, spacing, radii, and shadow language.
- [Markup coupling] → Mitigation: Prefer stable class names over brittle structural selectors.
- [Checkbox styling inconsistency across browsers] → Mitigation: Keep the control native and rely on conservative styling.
- [Empty state feels too sparse] → Mitigation: Use clear typographic hierarchy and calm supporting copy rather than extra decoration.
- [Visual depth becomes too heavy] → Mitigation: Use the subtle blue-tinted shadow system sparingly and avoid stacking multiple strong shadows.

## Migration Plan

1. Update the proposal to include the visual redesign capability so the spec and tasks remain traceable.
2. Add the design/token layer and the `TaskGrid` heading treatment.
3. Restyle the input, buttons, list rows, checkbox, summary, and empty state.
4. Review the result at common desktop widths and confirm no JavaScript behavior changed.
5. If the visual language feels too strong, reduce shadow/contrast first before changing structure.

## Open Questions

- Should the checkbox remain purely native, or should a light wrapper be added for more consistent spacing and alignment?
- Should the summary be visually aligned with the list header area or sit as a separate footer line?
- If the empty state later gains illustration, should it remain monochrome or use Airtable Blue accents only?

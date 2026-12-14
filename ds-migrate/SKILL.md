---
name: ds-migrate
description: Restyle a base kit copy (e.g. Untitled UI) so it looks exactly like the legacy design system, keeping the kit's names and structure. Foundations first, then components.
---

# /ds-migrate

Run in the base kit copy. Use the /ds-audit output as the source of truth.

## Rules
- No visible change from the legacy UI.
- Keep the kit's component, property and variant names. Change only visuals.
- Edit base components (names starting with "_") first so every variant inherits.
- Bind every fill, stroke, padding, gap, radius and font size to a variable. No typed-in values.
- Ask the designer to save a named version before and after each part.

## Part 1 — Foundations
1. Add primitives under `Colors/<Product> legacy/` for every legacy style and every hardcoded value from the audit.
2. Point the kit's primitive scales (Neutral, Brand, Error, Success, Warning) at the nearest legacy values.
3. Point semantic tokens (text, border, background, foreground, brand) at the legacy usage.
4. Set font family, size scale and line heights to the legacy ones.
5. Set radius and shadows to the legacy values. Turn off kit shadows the legacy UI did not have.
6. Add the legacy logo and icons as components. Keep kit icons for gaps.

## Part 2 — Components
Work in this order and compare each against the legacy component before moving on:
Button → Input → Select / Multi-select / Dropdown → Checkbox / Radio / Toggle → Tabs → Breadcrumbs → Badge → Tooltip → Table (header cell, cell) → Date picker → Modal → Alert → Page header → Header navigation → Sidebar navigation → Charts and metric cards.

For each:
1. Place the legacy component and the kit component side by side.
2. Restyle the kit component until colour, size, spacing, weight, radius and icon position match.
3. If the legacy element has no kit equivalent, create `<Product> / <Name>` as a new component.

## Known Figma limits
- Font weight bound to a string variable does not change with the mode. Set weights directly.
- Resizing a nested frame inside an instance's auto layout is ignored. Use Value variants instead.
- Component sets clip variants placed outside their bounds. Resize the set after adding variants.
- Components starting with "_" are not published.
- Fixed-height cells break density changes. Use hug height plus a min-height variable.

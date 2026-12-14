---
name: ds-theme-mode
description: Add a second product look to a migrated design system as a variable mode, so one library serves both products without changing the default look.
---

# /ds-theme-mode

Run in the migrated library when a second product uses the same components with different colours, sizes or nav.

## Steps
1. Ask for one screen from the second product to use as the reference.
2. Add a mode to the semantic colour collection, named after the product (e.g. "Product B").
3. For every semantic token, set the new mode's value from the reference screen. Add legacy primitives for any new value under `Colors/<Product> legacy/<Theme>/`.
4. Where the second product differs in metrics, add number variables under `Theme/` (padding, font size, line height, row min-height, radius, label gap). Give the default mode the current value so the default look does not move.
5. Bind those `Theme/` variables in the affected components.
6. Where structure differs (header, sidebar), add a `Type=<Theme>` variant and set the new mode on that variant.
7. Apply the theme to a screen only by setting the variable mode on the frame. Never by overriding colours.

## Check
- Take a screenshot of one default-mode screen before and after. It must not change.
- Font weight does not switch with the mode. Set weights directly in the theme variants and list any per-instance weight overrides for designers.

## Output
A short table on the library's cover or docs page: variable, default value, new theme value.

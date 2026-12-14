---
name: ds-audit
description: Audit a legacy design system file before migrating it to a base kit. Lists styles, variables, components, icons and hardcoded values, and flags risks.
---

# /ds-audit

Run in the legacy design system file. Do not change anything in this step.

## Steps
1. List pages and what each contains.
2. List colour, text and effect styles with their values.
3. List variable collections, modes and variables with resolved values per mode.
4. List components and component sets: name, variant properties and values, size, and which styles or variables each uses.
5. List the icon set and logos.
6. Scan the screen or "Visuals" pages for hardcoded values: fills, strokes, font sizes and paddings that are not bound to a style or variable. Group repeats and count how often each appears.
7. Note elements on screens that have no component (custom headers, nav items, chart parts, chips, badges).

## Output
Create a page "📋 Audit — <month year>" with frames for:
- Inventory (styles, variables, components, icons)
- Hardcoded values (value, count, where used)
- Inconsistencies (near-duplicate colours, mismatched names, detached instances)
- Risks for migration (elements with no component, values with no token)
- Open questions for the designer (primary brand, naming, icon strategy, pages to drop)

Keep text short. One line per finding.

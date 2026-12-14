---
name: ds-validate-screen
description: Prove a migrated design system causes no visual change by rebuilding one real screen from library components next to its source and comparing them.
---

# /ds-validate-screen

Ask for: the source screen (selected or linked) and the theme to use.

## 1. Inventory
List every element on the source screen with its fill, stroke, font size and weight, padding, radius and size. Map each to a library component and variant. Mark anything with no match as a gap before building.

## 2. Build
- Create a page "🧪 <Theme> test — <Screen>".
- Place a copy of the source on the left and the rebuild on the right, same width, 200px apart, each with a label.
- Rebuild using library instances only. No detaching. No typed-in colours or sizes. Text and data may be overridden.
- Set the theme by setting the variable mode on the rebuild frame.
- If a value can only be matched with an override, it is a gap, not a pass.

## 3. Compare
1. Visual: screenshot both frames at the same scale, then each section (header, nav, filters, content, footer). List every visible difference.
2. Measured: for each matching pair of layers, compare fill, stroke, font family, size, weight, line height, padding, gap, radius, width, height and icon position. Put differences in a table.

Pass rule: colours exact; sizes and spacing within 1px; same font weight; same icon in the same position.

## 4. Fix
Classify each gap as one of:
- Library token
- New theme variable
- New variant
- New component
- Screen override (only for data-driven or one-off values)

Fix in the library first, then rebuild and compare again. Repeat until only accepted overrides remain. Check the default theme did not change after each fix.

## Output
On the test page, add a frame "Results" with: the difference table, what was fixed, and what remains with the reason.

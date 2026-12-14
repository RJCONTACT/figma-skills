---
name: ds-coverage-test
description: Find the remaining gaps in a migrated design system by validating several more real screens chosen for components not yet tested.
---

# /ds-coverage-test

Run after /ds-validate-screen has passed on at least one screen.

## Steps
1. List the component types already tested. List the types not yet tested.
2. Ask for (or pick from the source files) 4–6 screens that together cover the untested types: dashboards and charts, dense tables, forms, enclosed tabs, notifications, questionnaires, modals, date pickers. Prefer screens with unique components over similar ones.
3. Create a page "🧪 Coverage tests". Label screens A, B, C…
4. Run the full /ds-validate-screen procedure on each screen.
5. Keep a coverage table on the page: rows = component types, columns = screens, cells = pass / fixed / override.

## Stop when
- Every component type has been tested at least once.
- Remaining differences are only data-driven (chart proportions, labels, values) or approved one-offs, each listed per screen with the reason.

## Output
A "Coverage summary" frame: screens tested, gaps found and fixed (new components, new tokens, new variants, small fixes), remaining differences with reasons. Remind the designer to publish the library and save a named version.

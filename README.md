# Figma skills — design system migration

Five slash commands for Figma's design agent that move a legacy design system onto a base kit such as Untitled UI **without changing what users see**, and prove it on real screens.

**Free to use.** Each command is a folder here with its `SKILL.md`. More on my [Tools page](https://rishik-jha.rishikrkjha.workers.dev/tools). How it was built: [case study](https://rishik-jha.rishikrkjha.workers.dev/case-study/design-system-migration).

| Command | When to run |
|---|---|
| [`/ds-audit`](ds-audit/SKILL.md) | In the legacy design system file, before migrating. |
| [`/ds-migrate`](ds-migrate/SKILL.md) | In the base kit copy: foundations, then components. |
| [`/ds-theme-mode`](ds-theme-mode/SKILL.md) | When a second product needs its own look from the same library. |
| [`/ds-validate-screen`](ds-validate-screen/SKILL.md) | Rebuild one real screen beside its source and compare. |
| [`/ds-coverage-test`](ds-coverage-test/SKILL.md) | Validate 4–6 more screens to find the remaining gaps. |

## Install

For each command folder:
1. In Figma, create a new skill for the design agent.
2. Paste the contents of its `SKILL.md`.
3. Run it with `/` and the skill name.

Run them in this order: `/ds-audit` → `/ds-migrate` → `/ds-theme-mode` (if you have a second product) → `/ds-validate-screen` → `/ds-coverage-test`. Save a named Figma version before each one.

Each command runs in the file it describes. Publishing the library and saving named versions stay manual.

## Also available

The full workflow as one skill for Claude and Claude Code: [claude-skills](https://github.com/RJCONTACT/claude-skills).

MIT licensed, © 2026 Rishik Jha. If it helps you, a star or a note about your migration is welcome.

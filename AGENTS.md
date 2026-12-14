# Agent Instructions

## Codebase Memory (blublu)

This project uses **blublu v2.0.0** to maintain a verified architectural blueprint.

- Read `.agents/codebase-map.md` before analyzing, modifying, debugging, refactoring, or documenting code.
- The installed skill lives at `.agents/skills/blublu/SKILL.md`; load its references only as needed.
- After an architectural change (files, contracts, dependencies, routes, or schema), run the blublu `update` protocol before finishing.
- Run `validate` when auditing blueprint accuracy, and `rebuild` only after drastic drift.
- Keep all architectural state in `.agents/codebase-map.md`. Never write secrets into it.

## UI Work (antislop v4.1.0)

This project uses **antislop** v4.1.0 for all UI, copy, and design work.

- Skills live at `.agents/skills/antislop/`, `.agents/skills/antislop-ui/`, and `.agents/skills/antislop-layoutmobile/`.
- Read the core first, then the UI and mobile skills when the task touches interface, layout, or copy.
- Follow the core's "Two Usage Modes": resolve `during` or `after` (from `%APPDATA%\antislop\settings.json` or the user) before any UI review or edit.
- Design direction for YotaLeague: **neo-brutalist arcade**. Dials: ENERGY 3 / RHYTHM 3 / MOTION 2. Do not silently change the direction; ask first.
- Run the core's Delivery Gate before finishing any UI change and report it as PASS/FAIL with evidence.
- Audit reports are written to `anti-slop/audit-NNN-YYYY-MM-DD.md` with numbered findings that cite rule IDs.

## Project Notes

- YotaLeague is a no-build static SPA: `index.html`, `app.js`, `style.css`, `sw.js`.
- Persistence and auth go through Supabase; credentials come from `config.local.js` and are never committed.
- When changing cached assets, bump the `?v=N` query strings and `CACHE_NAME` in `sw.js`.

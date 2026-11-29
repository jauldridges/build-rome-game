# Condenda Rōma
Read condenda-roma-design.md before doing anything. It is the plan.
Rules: keep it simple (plain browser game, no heavy tools without asking). All Latin lives in missions/<name>/content/latin.yaml, never in code (the Rome mission is missions/rome/). Build one step at a time and stop after each. Explain how to run and test in plain language.

## Strands Board

Jack tracks this project on his Strands Board, an artifact page with a database (slug `def5d87c-6e40-4d53-b323-8095b232cca1`). This project is item `items/i14` (Condenda Roma).

At the end of any session that finishes a task or moves this project forward, update the board right away, without asking:
- Read the item with `db_get` and write with its current version (`db_write`, op `update`, `ifVersion`).
- In `tasks` (ordered list of `{id, text, done}`), set finished tasks to `done: true` and add any new next steps at the end of the open tasks, each with a new unique `id`.
- Add one short dated line to the start of `notes`, e.g. `2026-12-01: merged scraper fix`. Keep the existing notes.
- Change nothing else. Then tell Jack in one line what changed.

If the artifact database tools are not available in the session, say so in one line at the end instead.

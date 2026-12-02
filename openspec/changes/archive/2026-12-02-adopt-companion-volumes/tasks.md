# Tasks

## 1. Charter amendments (Vol 0)

- [x] 1.1 Add Volumes 13–16 to the volume map (§2.1), each marked companion with a one-line topic summary matching its file slug — verify the map lists 0–16 in order and no existing entry changed
- [x] 1.2 Rewrite §2.5 in place as "Companion Volumes", defining Vols 13–16 as advisory series members — verify the four rules survive (no identifiers, no SHALL claims, verbatim preservation, statement-volume guardrails govern on conflict) and the "non-`vol-`" phrasing is gone
- [x] 1.3 Add the companion routing bullet to the loading map (§7.1) — verify it routes requirements, epic, story-mapping, human-centered-design, and solution-architecture method work to Vols 13–16 as advisory context and states adherence is never reported against them

## 2. Citation touch-ups (Vols 11–12)

- [x] 2.1 Vol 11 UI-G31: "the companion HCD report's Sections 17-19" → "the companion HCD volume's Sections 17-19 (Vol 15)" — verify the sentence reads cleanly and no other Vol 11 text changed
- [x] 2.2 Vol 12: DF-P5 "companion reports'" → "companion volumes'"; DF-G6 parenthetical gains verified attributions (story mapping - Vol 14; example mapping and three amigos - Vol 13); §10 cross-reference line gains "(Vols 13-16)" — verify no identifier text changed and statement numbering is untouched

## 3. Validation and conformance

- [x] 3.1 Run `openspec validate --all` — verify it passes with the delta recognized (3 modified + 1 added requirements)
- [x] 3.2 Byte-fidelity check: `cmp` all four companion files against `/tmp/opencode/agile-planning-reports/` originals — verify all four identical
- [x] 3.3 Additive-only sweep: `git diff` on touched files shows no deleted statements, no renumbering, no precedence edits; the four companion files are absent from the diff — verify via `git status src/` (among series files only vol-0, vol-11, vol-12 modified) and a "non-`vol-`" absence check in the charter

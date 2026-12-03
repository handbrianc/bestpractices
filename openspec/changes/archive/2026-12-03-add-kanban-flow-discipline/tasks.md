# Tasks

## 1. Vol 12: flow-discipline statements

- [x] 1.1 Re-verify next-unused DF numbers immediately before writing: `grep -rhoE 'DF-[PGALC][0-9]+' src/ openspec/specs/ | sort -u` shows P1–P10, G1–G31, A1–A6, C1–C10 used and none of DF-P11, DF-G32–G38, DF-A7–A9, DF-C11–C12 present. Verify: the command output matches that set exactly.
- [x] 1.2 In `src/vol-12-dark-factory.md`, insert `## 2.3 Flow Discipline: The Line's Kanban Operating Model` after §2.2's last statement (DF-A1) and before `# 3. Intake Quality Control`: an intro paragraph stating the kanban inspiration and the pointer discipline, then statement bullets DF-P11, DF-G32–DF-G38, DF-A7–DF-A9 in the volume's house style (bold `DF-Xn -` header, factory nouns, kanban terms only in parentheses), citing DF-G2, DF-G3, DF-G5, DF-G13, DF-G14, DF-G20, DF-G29 as canonical wherever their subject is touched. Verify: `grep -n '^## 2.3' src/vol-12-dark-factory.md` shows one hit between the §2.2 and §3 headings, and every new identifier appears as a bold statement header.
- [x] 1.3 Additive Vol 12 touches: §1 scope bullet list gains a flow-discipline line and the "Load this volume for" bullet gains factory flow/scheduling keywords; §9 checklist gains DF-C11 and DF-C12 continuing the list; §10's constants sentence gains flow-managed admission. Verify: `git diff src/vol-12-dark-factory.md` shows only the additive changes named above (new scope bullet, extended load-for bullet, new §2.3, two new checklist items, extended constants list) — no statement reworded, no section renumbered.
- [x] 1.4 Identifier integrity sweep: each new ID appears exactly once as a statement header repo-wide (guardrails/principles/anti-patterns use bold `**DF-Xn**` headers, checklist items the `- [ ] DF-Xn` form). Verify: `grep -rhoE '\*\*DF-(P11|G3[2-8]|A[7-9])' src/ | sort | uniq -c` lists the 11 IDs with count exactly 1, and `grep -rnE '^\- \[ \] DF-C1[12] ' src/` shows exactly the two new checklist lines in vol-12.

## 2. Charter: map-only additive routing

- [x] 2.1 In `src/vol-0-charter.md` §2.1, extend the Volume 12 entry's description with the kanban flow discipline ("kanban flow discipline as the line's operating model" among the listed subjects). Verify: the Volume 12 line names flow discipline; no other volume-map entry changed (`git diff src/vol-0-charter.md`).
- [x] 2.2 In `src/vol-0-charter.md` §7.1, extend the Vol 12 clause of the loading map to route factory flow, scheduling, or WIP-limit work. Verify: the clause still lists the existing keywords plus the new ones; companion routing sentence untouched.

## 3. Final validation

- [x] 3.1 Run `openspec validate --all` and fix any reported issues. Verify: validation passes.
- [x] 3.2 Resolve every cross-reference cited by the new §2.3 and the new checklist items: DF-G2, DF-G3, DF-G4, DF-G5, DF-G13, DF-G14, DF-G20, DF-G25, DF-G29, DF-G31, DF-G9, CH-P8, CH-P10, CH-G7, CH-A4 exist and mean what §2.3 claims. Verify: each cited ID found in its owning volume with matching meaning.
- [x] 3.3 Confirm scope discipline: `git status --porcelain` shows changes only under `src/vol-12-dark-factory.md`, `src/vol-0-charter.md`, and `openspec/changes/add-kanban-flow-discipline/`; companions 13–16 untouched (byte fidelity). Verify: no `src/vol-13*`–`vol-16*` entries in the diff.

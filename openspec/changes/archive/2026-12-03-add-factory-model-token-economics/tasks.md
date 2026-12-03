# Tasks

## 1. Vol 12: stage model economics statements

- [x] 1.1 Re-verify next-unused DF numbers immediately before writing: `grep -rhoE 'DF-[PGALC][0-9]+' src/ openspec/specs/ | sort -u` shows maxima DF-P12, DF-G42, DF-A11, DF-C15 and none of DF-P13, DF-G43-G47, DF-A12, DF-C16 present. Verify: the command output matches that set exactly.
- [x] 1.2 In `src/vol-12-dark-factory.md`, insert `## 2.5 Model Economics of the Line` after §2.4's last statement (DF-A11) and before `# 3. Intake Quality Control`: an intro paragraph naming the Jevons economics and the Kev-class judgment layer with the pointer discipline, then statement bullets DF-P13, DF-G43-DF-G47, DF-A12 in the volume's house style (bold `DF-Xn -` header, factory nouns, method terms only in parentheses), citing Vol 7 §7.2.1 (AI-P18, AI-G49-G53) and §7.4 (AI-P19, AI-G58-G61) as canonical and DF-G14, DF-G22, DF-G35, DF-G37, DF-G38 for composed factory mechanisms. Verify: `grep -n '^## 2.5' src/vol-12-dark-factory.md` shows one hit between the §2.4 and §3 headings, and every new identifier appears as a bold statement header.
- [x] 1.3 Additive Vol 12 touches: §1 scope's ownership bullet names the §2.5 application beside the Vol 7 pointer, and the "Load this volume for" bullet gains stage model-routing/token-economics keywords; §9 checklist gains DF-C16 continuing the list; §10's constants sentence and cross-references line gain the model-economics mention. Verify: `git diff src/vol-12-dark-factory.md` shows only the additive changes named above (reworded pointer bullet, extended load-for bullet, new §2.5, one new checklist item, extended constants and cross-reference lines) - no statement reworded, no section renumbered.
- [x] 1.4 Identifier integrity sweep: each new ID appears exactly once as a statement header repo-wide (DF-P13/G43-G47/A12 as bold statement headers, DF-C16 as the checklist `- [ ]` line). Verify: `grep -rhoE '\*\*DF-(P13|G4[3-7]|A12)' src/ | sort | uniq -c` lists the 6 IDs each with count exactly 1, and `grep -nE '^\- \[ \] DF-C16 ' src/vol-12-dark-factory.md` shows exactly the one new checklist line.

## 2. Charter: map-only additive routing

- [x] 2.1 In `src/vol-0-charter.md` §2.1, extend the Volume 12 entry's subject list with stage model economics ("stage model economics (per-stage model routing, tier assignment, and judgment-gate triage)"). Verify: the Volume 12 line names stage model economics; no other volume-map entry changed (`git diff src/vol-0-charter.md`).
- [x] 2.2 In `src/vol-0-charter.md` §7.1, extend the Vol 12 clause of the loading map to route stage model-routing or token-economics work. Verify: the clause still lists the existing keywords plus the new ones; companion routing sentence untouched.

## 3. Vol 7: additive cross-reference

- [x] 3.1 In `src/vol-7-ai-native-engineering.md` §10 cross-references, add the pointer to Vol 12 §2.5 (the factory's stage-level application of this volume's model economics and judgment models). Verify: the Vol 7 cross-reference line names Vol 12, Section 2.5; no Vol 7 statement reworded (`git diff src/vol-7-ai-native-engineering.md` shows one line extended).

## 4. Final validation

- [x] 4.1 Run `openspec validate --all` and fix any reported issues. Verify: validation passes.
- [x] 4.2 Resolve every cross-reference cited by the new §2.5 and checklist item: DF-P2, DF-G14, DF-G22, DF-G35, DF-G37, DF-G38, AI-P15, AI-P16, AI-P18, AI-P19, AI-G4, AI-G30, AI-G49-G53, AI-G57-G61, AI-A10, AI-A16, DS-G9, Vol 10 Section 9 exist and mean what §2.5 claims. Verify: each cited ID found in its owning volume with matching meaning.
- [x] 4.3 Confirm scope discipline: `git status --porcelain` shows changes only under `src/vol-12-dark-factory.md`, `src/vol-0-charter.md`, `src/vol-7-ai-native-engineering.md`, and `openspec/changes/add-factory-model-token-economics/` (the library-spec delta applies at archive time); companions 13-16 untouched (byte fidelity). Verify: no `src/vol-13*`-`vol-16*` entries in the diff.

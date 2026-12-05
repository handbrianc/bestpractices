# Tasks

## 1. Vol 22 miscited statements

- [x] 1.1 In `src/vol-22-role-foundations.md` §6.1 responsibilities row, remove the `OP-G5 (Vol 9)` citation from "restrict, log, and reconcile break-glass (OP-G5 (Vol 9), OP-G10 (Vol 9))" so the clause cites `OP-G10 (Vol 9)` alone; verify `OP-G10`'s text (Vol 9 line 68) covers restrict/log/codify and `OP-G5`'s (Vol 9 line 60) claims none of it
- [x] 1.2 In `RL-G21` (§6.1), remove the `OP-G5 (Vol 9)` citation so the citation set reads `(OP-G10 (Vol 9), CH-G2 (Vol 0))`; verify by re-reading RL-G21 and confirming no remaining `OP-G5` reference anywhere in Vol 22 (grep)

## 2. Vol 22 contract-shape alignment

- [x] 2.1 Rewrite §2's role-contract prose to enumerate the eight fields exactly as `RL-P1` names them (mission, responsibilities, competencies, artifacts owned, interfaces, decision rights and escalation, success measures, agent-foundation notes) and cite `(RL-P1)` as the canonical shape; verify the enumeration in the edited sentence matches RL-P1's word-for-word
- [x] 2.2 Complete the worked example's foundation block: add condensed Responsibilities and Competencies rows (from §7.1's table), rename "Mandate" to "Mission", and change the decision-rights row's citation from `(RL-G23)` to `(RL-G3)`; verify the block renders eight parts and every citation in it resolves (`RL-G3`, `RL-L18`, `SC-G47`, `AI-G16`, `AI-G17`, `AI-G11`, `AI-P9`, `AI-G32`, `AI-G72`, `CH-G9`)
- [x] 2.3 Audit correction: Vol 22 §1 carries no field-enumeration list - the drifted enumeration lives only in Vol 0's volume-map bullet and glossary (handled in 2.4); verified by grep that Vol 22's remaining "mandate" (line 263) and "judgment gates" (lines 5, 477) occurrences are legitimate non-enumeration uses
- [x] 2.4 In `src/vol-00-charter.md`, align the Volume 22 bullet (§2.1) and the glossary "Role foundation" entry (§8): "mandate" → "mission", "decision rights and judgment gates" → "decision rights and escalation"; verify with grep that both locations read the canonical terms and no charter rule text changed (diff touches only those two lines)

## 3. Vol 22 additive anti-patterns

- [x] 3.1 Add `RL-A11 - The loudest-opinion decision.` to §3.2 (after `RL-L4`): decisions shaped by the most insistent voice with the user present only as assumption; Remedy: `RL-G7`'s provenance rule and findings that name where evidence is absent; verify numbering (next unused `RL-A` number) and form match `RL-A3`'s pattern
- [x] 3.2 Add `RL-A12 - The once-trusted dataset.` to §5.3 (after `RL-L10`); Remedy: `RL-G13`'s governance payload (versioned rehearsed migrations, dataset contracts, quality assertions, lineage)
- [x] 3.3 Add `RL-A13 - The demo that became a dependency.` to §5.4 (after `RL-L11`); Remedy: `RL-G14`'s declared contract and pinned snapshots, `RL-L11`'s evaluation-gated change, `DS-G26 (Vol 2)` adoption records; verify `DS-G26` resolves in Vol 2 with that meaning
- [x] 3.4 Add `RL-A14 - The platform project.` to §5.5 (after `RL-L12`); Remedy: `RL-G15`'s product-with-teeth discipline and `RL-L12`'s guardrails-as-defaults; adoption earned by measured value (`OP-G15 (Vol 9)`)
- [x] 3.5 Add `RL-A15 - Support as apologetics.` to §7.1 (after `RL-L18`); Remedy: `RL-G23`'s evidence channel and `RL-L18`'s decision-ready reports; verify each new statement follows the "- **RL-A<n> - <name>.** <trajectory> Remedy: <statements>" form with no restated guidance owned by another volume

## 4. Vol 22 citation qualification

- [x] 4.1 Volume-qualify the bare `DF` citations in §8's mapping table and prose (each identifier's first mention per cell/paragraph gains `(Vol 12)`); verify by script that no `DF-*` token in Vol 22 lacks a `(Vol 12)` qualifier at first mention
- [x] 4.2 Volume-qualify `RL-C9`'s `(DF-G27, DF-G28, DF-G29)` and §10's cross-reference line `(DF-G27, DF-G28, DF-G29, DF-G30)`; verify by grep

## 5. Integration verification

- [x] 5.1 Re-run the citation sweep on Vol 22: extract every `(Vol N)`-qualified identifier, confirm each resolves to a numbered statement in the named volume with the claimed meaning, and confirm `RL-P`/`RL-G`/`RL-L`/`RL-A`/`RL-C` classes are contiguous with no duplicates (script from the audit)
- [x] 5.2 Confirm the cleared near-misses were not touched: `OP-P3 (Vol 9)` still cited twice in §6.2 and `SE-G15 (Vol 1)` twice in §5.8 (grep); run `openspec validate --all` and confirm it passes

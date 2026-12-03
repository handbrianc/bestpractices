# Tasks

## 1. Vol 4: zero-downtime release statements

- [x] 1.1 Re-verify next-unused IR numbers immediately before writing: `grep -rhoE 'IR-[PGALC][0-9]+' src/ openspec/specs/ | sort -u` shows P1-P9, G1-G39, A1-A14, C1-C14 used and none of IR-G40-G44, IR-A15-A16, IR-C15-C16 present. Verify: the command output matches that set exactly.
- [x] 1.2 In `src/vol-4-infrastructure-runtime.md` §5.1, after the IR-G18 bullet and before the unnumbered secrets bullet, insert IR-G40-IR-G44 in the volume's house style (bold `IR-Gn -` header sentence, cross-references in parentheses): deploy/release decoupling with flag ownership (SE-P8), declared strategy per Tier 0-1 service with mechanism and reversal named (IR-G16, IR-G17 canonical for mechanics; decision record per IR-G19 pattern), health-gated cutover with pre-declared success criteria and post-shift verification, version-skew engineering (SE-G16 contracts, IR-G18 draining, DA-G19 canonical for schema), rehearsed reversal (OP-G8 canonical for revert-and-reconcile). Verify: `grep -n 'IR-G4[0-4]' src/vol-4-infrastructure-runtime.md` shows the five statements in §5.1 between the IR-G18 bullet and the secrets bullet.
- [x] 1.3 Append IR-A15 (deploy-night heroics) and IR-A16 (schema-coupled release) as anti-pattern bullets at the end of §5.1, house style: bold name, description, `Remedy:` citing the new guardrails plus IR-G24 and DA-G19. Verify: `grep -n 'IR-A1[56]' src/vol-4-infrastructure-runtime.md` shows both in §5.1.
- [x] 1.4 Additive touches: §1 scope sentence names zero-downtime release strategies; §10 checklist gains IR-C15 and IR-C16 continuing the list; §11 constants sentence gains health-gated cutover. Verify: `git diff src/vol-4-infrastructure-runtime.md` shows only the additions named in 1.2-1.4 - no statement reworded, no section renumbered.
- [x] 1.5 Identifier integrity sweep: each new ID appears exactly once as a statement header repo-wide (guardrails/anti-patterns as bold `**IR-Xn**` headers, checklist items as `- [ ] IR-Xn` lines). Verify: `grep -rhoE '\*\*IR-(G4[0-4]|A1[56])' src/ | sort | uniq -c` lists the 7 IDs with count exactly 1, and `grep -rnE '^\- \[ \] IR-C1[56] ' src/` shows exactly the two new checklist lines in vol-4.

## 2. Charter: map-only additive routing

- [x] 2.1 In `src/vol-0-charter.md` §2.1, extend the Volume 4 entry's subject list with "zero-downtime release strategies" (after Kubernetes) and "observability and telemetry" (after reliability operations, naming the existing §9). Verify: the Volume 4 line names both; no other volume-map entry changed (`git diff src/vol-0-charter.md`).

## 3. Final validation

- [x] 3.1 Run `openspec validate --all` and fix any reported issues. Verify: validation passes.
- [x] 3.2 Resolve every cross-reference cited by the new statements: IR-G16, IR-G17, IR-G18, IR-G19, IR-G24, SE-G16, SE-P8, DA-G19, OP-G8 exist and mean what §5.1 now claims. Verify: each cited ID found in its owning volume with matching meaning.
- [x] 3.3 Confirm scope discipline: `git status --porcelain` shows changes only under `src/vol-4-infrastructure-runtime.md`, `src/vol-0-charter.md`, and `openspec/changes/add-zero-downtime-release-strategies/`. Verify: companions 13-16 untouched (byte fidelity).

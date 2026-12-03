# Tasks

## 1. Narrative clarification pass (volumes 1-15) - already applied, tracked as evidence

- [x] 1.1 Expand volumes 1-2 with framing, connective, and grounding narrative (evidence: additions-only diff, 66+38 lines, statement counts unchanged) - verified by `git diff --numstat src/vol-01-software-engineering-foundations.md src/vol-02-dependency-supply-chain.md`
- [x] 1.2 Expand volumes 3-4 (47+48 lines, counts unchanged) - verified by the same additions-only diff check
- [x] 1.3 Expand volumes 5-6 (83+76 lines, counts unchanged) - verified by the same additions-only diff check
- [x] 1.4 Expand volume 7 (66 lines, counts unchanged, §3.3 pointer to Vol 13 respected) - verified by the same additions-only diff check
- [x] 1.5 Expand volumes 8-9 (63+53 lines, counts unchanged) - verified by the same additions-only diff check
- [x] 1.6 Expand volumes 10-11 (64+70 lines, counts unchanged) - verified by the same additions-only diff check
- [x] 1.7 Expand volume 12 (80 lines, counts unchanged) - verified by the same additions-only diff check
- [x] 1.8 Expand volumes 14-15 (50+60 lines, counts unchanged) - verified by the same additions-only diff check
- [x] 1.9 Expand volume 13 (41 lines, counts unchanged) - verified by the same additions-only diff check

## 2. Cross-reference defect fixes

- [x] 2.1 Define the cited-but-missing AR-G6 in Vol 8 §4.2 with the trade-off-recording statement text pinned in design.md D2 - verified by `grep -c 'AR-G6' src/vol-08-software-architecture.md` showing the defining statement line, and the delta spec's "A cited referent is a numbered statement" scenario
- [x] 2.2 Add `## 5.1 Migration as Engineered Change` and `## 5.2 Backward Compatibility` headings in Vol 5 §5 per design.md D3, relocating the DA-G19 line byte-identically under 5.2 - verified by `grep '^## 5' src/vol-05-data-systems.md` showing both subsections and `git diff` showing DA-G19's line moved with identical content (prose paragraph accepted as staying in §5.1 per design D3's apply note)

## 3. Gap-closing statements - volumes 1-3 and 5

- [x] 3.1 Add SE-G45 (cancellation semantics, §2.4) and SE-G46 (characterization testing, §4) to vol-01 with the text pinned in design.md D4 - verified by `grep -E '\*\*SE-G4[56]\b' src/vol-01-software-engineering-foundations.md`
- [x] 3.2 Add DS-G29 (build/runtime dependency separation, §7) and DS-G30 (first-party shared libraries, §2) to vol-02 with the D4 text - verified by `grep -E '\*\*DS-G(29|30)\b' src/vol-02-dependency-supply-chain.md` (DS-G29 citation corrected at apply per lane flag: CH-G5 → CH-P5, design D4 updated)
- [x] 3.3 Add SC-G44 (incident communications, §6) and SC-G45 (secrets-system selection, §3.5) to vol-03 with the D4 text - verified by `grep -E '\*\*SC-G4[45]\b' src/vol-03-security-practices.md`
- [x] 3.4 Add DA-A12 (cache-as-source-of-truth anti-pattern, §6) and DA-G37 (dataset contracts, §7) to vol-05 with the D4 text - verified by `grep -E '\*\*DA-(A12|G37)\b' src/vol-05-data-systems.md`

## 4. Gap-closing statements - volumes 4, 6, 8-9

- [x] 4.1 Add IR-G45 (platform-scope DR rebuild drills, §8) to vol-04 with the D4 text - verified by `grep '\*\*IR-G45' src/vol-04-infrastructure-runtime.md`
- [x] 4.2 Add EV-G29 (request-reply over messaging, §2), EV-G30 (producer-side backpressure, §5), and EV-G31 (log retention tiers and replication, §3) to vol-06 with the D4 text - verified by `grep -E '\*\*EV-G(29|30|31)\b' src/vol-06-eventing-workflow.md`
- [x] 4.3 Add AR-G18 (model-component degradation path and snapshot pinning, §10) to vol-08 with the D4 text - verified by `grep '\*\*AR-G18' src/vol-08-software-architecture.md`
- [x] 4.4 Add OP-G30 (error-budget-driven reliability backlog, §5) to vol-09 with the D4 text - verified by `grep '\*\*OP-G30' src/vol-09-delivery-operations.md`

## 5. Gap-closing statements - volumes 10-12

- [x] 5.1 Add QA-G41 (suite decommissioning cadence), QA-G42 (portfolio-wide flake root-cause classification), and QA-G43 (contract-test generation from API specs), all §5, to vol-10 with the D4 text - verified by `grep -E '\*\*QA-G4[123]\b' src/vol-10-quality-assurance.md` (QA-G41/G43 citations corrected at apply per lane flag, design D4 updated)
- [x] 5.2 Add UI-G33 (client-side error observability, §5), UI-G34 (design-system consumer migration, §4), and UI-G35 (zoom/reflow accessibility, §6) to vol-11 with the D4 text - verified by `grep -E '\*\*UI-G3[345]\b' src/vol-11-frontend-web-ui.md`
- [x] 5.3 Add DF-G48 (blocked-forever aging, §2.3), DF-G49 (factory corpus DR, §6), DF-G50 (energy in model economics, §2.5), and DF-G51 (intake burst policy, §3) to vol-12 with the D4 text - verified by `grep -E '\*\*DF-G(48|49|50|51)\b' src/vol-12-dark-factory.md`

## 6. Gap-closing statements - volumes 14-15

- [x] 6.1 Add AI-G95 (operational token accounting, §2), AI-G96 (note schema versioning, §4.2), and AI-G97 (tenant isolation for shared cached prefixes, §5.2) to vol-14 with the D4 text - verified by `grep -E '\*\*AI-G9[567]\b' src/vol-14-context-engineering-practice.md`
- [x] 6.2 Add AI-G98 (delegation failure semantics, §3), AI-G99 (mid-run re-authentication, §4), AI-G100 (per-sub-agent model tiering, §3), and AI-G101 (live-progress vs final-return reporting, §3) to vol-15 with the D4 text - verified by `grep -E '\*\*AI-G(98|99|100|101)\b' src/vol-15-agentic-engineering-practice.md`

## 7. Integration validation

- [x] 7.1 Statement-identifier sweep: each of the 31 new identifiers (plus AR-G6) appears exactly once as a defining statement, domain numbering is next-unused (SE 45-46, DS 29-30, SC 44-45, IR 45, DA 37/A12, EV 29-31, AR 18, OP 30, QA 41-43, UI 33-35, DF 48-51, AI 95-101), and no other identifier changed - verified by the domain-max grep loop in design.md D4 against the updated tree
- [x] 7.2 Cross-reference spot check: every identifier cited inside the 31 new statements resolves to a defining statement with matching meaning (checklist in design.md Risks) - verified by resolving each citation with grep; three misattributions found and corrected at apply (QA-G41: QA-A4 → QA-G10; QA-G43: Vol 6 §4 → EV-P2/EV-G12; DS-G29: CH-G5 → CH-P5), design D4 updated with the corrections
- [x] 7.3 Run `openspec validate --all` and confirm the change passes with the delta spec - verified by the command exiting with all items passed

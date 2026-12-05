# Tasks

## 1. Workflow config fix (`openspec/config.yaml`)

- [x] 1.1 Quote the two `rules.proposal` entries so they parse as strings, clearing the CLI warning "Rules for 'proposal' must be an array of strings"; verify `openspec status --change add-vol-22-role-foundations` runs with no rules warning

## 2. Volume content (`src/vol-22-role-foundations.md`)

- [x] 2.1 Write front matter and Section 1 "Scope": what the volume governs (role foundations from idea to maintained production, each role as an agent foundation), the role-level posture (org-shape agnostic, practices owned by their volumes), and the pairs-with list (Vols 0, 7, 9, 12, 15); verify the scope names the five lifecycle families
- [x] 2.2 Write Section 2 "The Role-Foundation Method": mandate/artifacts/interfaces/decision-rights/escalation/success-measures as the transformation from job description to agent foundation, the declared agent deltas (tools, context sources, guardrails, evaluation, human handoff points) citing Vol 15 and Vol 7 bounded agency by identifier, and the RL-P/RL-G statements that own the cross-role rules — verify no Vol 15/Vol 7 mechanics are restated
- [x] 2.3 Write Section 3 "Define" with three role sections (product manager; UX researcher; product designer), each under the fixed eight-part contract with framing narrative and 2-4 RL statements owning decision boundaries, handoff contracts, and role anti-patterns; verify each section carries all eight contract parts
- [x] 2.4 Write Section 4 "Architect & Plan" with two role sections (software architect; delivery manager, folding in scrum master as a named variant) under the same contract; verify the variant is named in its owning section
- [x] 2.5 Write Section 5 "Build & Verify" with eight role sections (software engineer, folding in tech lead; frontend engineer; data engineer, folding in database administrator; AI/ML engineer; platform engineer; security engineer; QA engineer; technical writer) under the same contract; verify each folds its named variants and cites owning volumes for practices (Vols 1, 3, 10, 11)
- [x] 2.6 Write Section 6 "Release & Operate" with two role sections (DevOps/release engineer; site reliability engineer) under the same contract, citing Vol 9/Vol 4 statements for practice ownership; verify no ops guidance is restated
- [x] 2.7 Write Section 7 "Sustain & Lead" with four role sections (support engineer; privacy & compliance engineer, citing Vol 3 §2.3 and Vol 20 as advisory; engineering manager; head of engineering / CTO, citing Vol 8 §6 for estate-level decisions) under the same contract
- [x] 2.8 Write Section 8 "Role-to-Factory Mapping": each DF-G28 declared role (exception approvers, quarantine investigators, control-room operators, factory engineers, corpus editors) instantiated from its nearest catalog section, citing DF-G27/DF-G28 and never restating authority limits; verify each mapping resolves to a real Vol 22 section
- [x] 2.9 Write Section 9 "Agent Adherence Checklist" (RL-C* mirroring the guardrails and the instantiation contract) and Section 10 "Extensibility and Cross-References" (new roles extend additively with next unused RL numbers; cross-references to Vols 0-15, 21)
- [x] 2.10 Identifier sweep: assign all RL numbers in section order, verify no RL identifier exists outside Vol 22, no existing identifier changed meaning, and statements use Must/Should/May per class per charter §2.4

## 3. Charter wiring (`src/vol-00-charter.md`, additive only)

- [x] 3.1 §2.1: extend the class-block sentence with the role-foundations volume appended 2026-12 and add the Volume 22 bullet after Volume 21; verify series order and companion marking of 16-20 unchanged
- [x] 3.2 §2.3: add `RL` roles and responsibilities to the domain-code list; verify no existing code or number changes
- [x] 3.3 §7.1: add the loading-map row (role definitions / job descriptions / agent-foundation instantiation work → Vol 22); verify the map renders
- [x] 3.4 §8: append glossary entries for the terms Vol 22 relies on (role foundation, decision rights, handoff contract, judgment gate as already glossed cross-check, agent instantiation); verify each term is used by Vol 22

## 4. Repository instructions update

- [x] 4.1 `AGENTS.md`: series description twenty-two → twenty-three volumes with Volume 22 named, layout/conventions ranges 00-21 → 00-22 and identifier list gains RL, and the agent loading list gains the Vol 22 row; verify the described layout matches `src/` and the charter
- [x] 4.2 `README.md`: volume table gains the Vol 22 row with topic and one-line description; verify the table renders and numbering matches the charter's volume map

## 5. Final verification

- [x] 5.1 Diff discipline: every edit to existing files is additive (charter, AGENTS.md, README.md) except the config.yaml quoting fix; `git diff main` shows zero modified or deleted lines in volumes 0-21
- [x] 5.2 Citation and link sweep: every `{Domain}-{Class}{Number}` identifier cited in Vol 22 resolves to its owning volume with matching meaning; every internal section reference resolves; markdown links between documents resolve to real files
- [x] 5.3 Run `openspec validate --all`; archive the change (spec delta syncs); run `openspec validate --archived`

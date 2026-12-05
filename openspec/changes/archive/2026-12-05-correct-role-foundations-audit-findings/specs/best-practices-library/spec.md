# Spec Delta

## ADDED Requirements

### Requirement: Role-foundations conformance audit corrections are registered and applied

The series SHALL carry the corrections registered by the 2026-12-05 role-foundations conformance audit (Volume 22 verified against the charter, the capability spec, and every cross-volume citation it makes), grouped by defect class: miscited statements first, then contract-shape alignment, then additive anti-patterns, then citation qualification. The register: **Vol 22 §6.1 responsibilities row and RL-G21** - the `OP-G5 (Vol 9)` citation removed from the break-glass clause ("restrict, log, and reconcile"), whose owning statement is `OP-G10` (Vol 9) alone; **Vol 22 §2 worked example** - the "customer commitments and billing exceptions escalate" decision-rights row cites `(RL-G3)` (declared human handoff points) instead of `(RL-G23)` (the evidence-channel statement); **Vol 22 §2 role-contract prose** - the eight fields enumerated as mission, responsibilities, competencies, artifacts owned, interfaces, decision rights and escalation, success measures, and agent-foundation notes, citing `RL-P1` as the canonical shape (previously six items labeled "the eight fields"); **Vol 22 §2 worked example** - the condensed foundation carries all eight parts (Responsibilities and Competencies rows added; "Mandate" renamed "Mission"); **Vol 0 §2.1 Volume 22 bullet and §8 glossary "Role foundation" entry** - "mandate" reads "mission" and "decision rights and judgment gates" reads "decision rights and escalation" (terminology alignment only; no precedence, class, or protocol change); **Vol 22 §3.2, §5.3, §5.4, §5.5, §7.1** - one new anti-pattern per role whose failure trajectory lived only in unnumbered narrative: `RL-A11` the loudest-opinion decision, `RL-A12` the once-trusted dataset, `RL-A13` the demo that became a dependency, `RL-A14` the platform project, `RL-A15` support as apologetics, each numbered in document order from the next unused number in the class and citing its section's owning guardrails as remedy; **Vol 22 §8, RL-C9, and §10** - `DF` citations carry the `(Vol 12)` volume qualifier per charter §2.4.

#### Scenario: Every registered defect resolves to its named fix

- **WHEN** the register above is enumerated location by location
- **THEN** each named location carries the registered correction at apply time - the miscited citations removed or re-pointed, the eight-field enumeration aligned with `RL-P1` everywhere it appears (Vol 22 §2 prose and worked example; Vol 0 volume map and glossary), the five new anti-patterns present in their sections, and the `DF` citations volume-qualified - and no location named in the register is left unchanged

#### Scenario: Statement edits are additive and clarification-class

- **WHEN** a fix edits the text of a numbered statement (`RL-G21`) or adds statements (`RL-A11`-`RL-A15`)
- **THEN** the edited statement's intent and force are preserved, the new statements take the next unused numbers in the `RL` anti-pattern class as verified against the corpus at apply time, no existing identifier changes meaning in the charter's sense, no identifier is deprecated or renumbered, and the class counts remain contiguous with no duplicates

#### Scenario: The corrections close the spec scenarios they failed

- **WHEN** the corrected volume is re-checked against the capability spec's scenarios
- **THEN** every `(Vol N)` citation in Vol 22 resolves to a numbered statement in the named volume with the meaning the citation claims (including the break-glass clause resolving to `OP-G10` alone), each of the nineteen roles has its role-level failure mode named as an anti-pattern (its own or by citation), the worked example renders all eight contract parts, and all `DF` citations in §8, `RL-C9`, and §10 are volume-qualified

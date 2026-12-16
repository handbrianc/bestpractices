# Spec Delta

## ADDED Requirements

### Requirement: Lean proof-carrying quality gate is present in Volume 10

`src/vol-10-quality-assurance.md` SHALL carry a new Section 9.3, "Proof-Carrying Gates with Lean", placed after Section 9.2 and before Section 10, presenting Lean 4 as the representative proof assistant for a three-link machine-checked verification chain: (1) intent to proposal, where the idea's acceptance criteria and domain model are formalized in Lean and the OpenSpec proposal is shown to refine or entail that model, with an accountable owner's attestation that the formalization captures the intent and a non-vacuity witness; (2) proposal to code, where the logic-dense core's Lean model is proved to satisfy the proposal and the production code is either compiled/extracted from the proved Lean source or tied to it by a machine-checked refinement relation, with any unverified shell explicitly declared; and (3) code to tests, where acceptance criteria and tests map to Lean theorems/examples, the test oracle is proved to agree with the Lean specification, and fault injection or mutation evidence shows the tests detect violations. The section SHALL state the trust boundary honestly - Lean kernel-checks the stated formal claims under a pinned toolchain with no `sorry`/`admit` and an audited axiom set, not natural-language intent equivalence or arbitrary unmodeled code - and SHALL make the per-link machine-readable outcomes part of the quality gate that blocks or advances the ticket to its next step, bound to the commit, proposal version, formal model, theorem identifiers, toolchain pin, and axiom audit.

The volume SHALL add new statements `QA-G45` (proof-carrying verification chain), `QA-G46` (proof outcomes gate ticket advancement), `QA-A13` (proof theater), `QA-C18`, and `QA-C19` taking the next unused identifiers in their QA classes, with all existing Volume 10 lines remaining byte-identical (purely additive).

#### Scenario: Reader finds the proof-carrying gate narrative and statements

- **WHEN** a reader opens `src/vol-10-quality-assurance.md`
- **THEN** Section 9.3 exists between Section 9.2 and Section 10, carries framing narrative, the three-link obligation table, gate outcome discipline, and a worked example, and states QA-G45, QA-G46, QA-A13, QA-C18, and QA-C19 with the next unused QA numbers

#### Scenario: Proof outcomes gate the ticket transition

- **WHEN** the quality gate evaluates a proof-required change
- **THEN** each link emits `proved`, `failed`, `incomplete`, or `out-of-scope` bound to the commit, proposal version, formal model, theorem identifiers, toolchain pin, and axiom audit, and QA-G46 advances the ticket to its next step only when every in-scope link is `proved` in the evidence bundle; failed or incomplete outcomes block advancement; exceptions follow Vol 0 Section 3.3 with compensating controls and expiry

#### Scenario: Proof limits and trust boundary are explicit

- **WHEN** a reader checks what the Lean gate claims to prove
- **THEN** Section 9.3 states that the kernel checks formal claims relative to an explicit formal model under a pinned toolchain free of `sorryAx` and undeclared axioms, that the prose-to-formal intent link requires an owner attestation, and that unmodeled code or test surface must be declared rather than implied proved; proof theater (QA-A13) names the failure mode of overclaiming

#### Scenario: New statements evolve additively and existing lines stay intact

- **WHEN** the applied Volume 10 diff is checked
- **THEN** QA-G45, QA-G46, QA-A13, QA-C18, and QA-C19 take the next unused numbers in their classes, no existing identifier changes meaning, is deprecated, or is renumbered, and the diff contains only added lines with zero existing statements, headings, or narrative lines modified or deleted

#### Scenario: Cross-references resolve and the volume stays structurally valid

- **WHEN** the new section and checklist items are reviewed
- **THEN** every cited identifier resolves to an existing statement with the claimed meaning, all internal section references exist, headings render as valid GitHub-flavored Markdown, Section 10 and Section 11 remain the closing checklist and extensibility/cross-references sections, and `openspec validate --all` passes

# Proposal

## Why

Quality gates currently verify change intent, code, and tests by sampled behavioral evidence - tests, coverage, mutation checks, and review - which cannot prove that a proposal, its implementation, and its tests agree for every input in a logic-dense change. Volume 10 already names formal verification as an evolving gate type (Section 11) but carries no narrative or statements for proof-carrying gates, so teams have no shared discipline for using a proof assistant such as Lean 4 to turn the intent-to-proposal, proposal-to-code, and code-to-tests claims into deterministic, machine-checked outcomes that advance or block a ticket at the gate.

## What Changes

- **Vol 10 - new Section 9.3, "Proof-Carrying Gates with Lean."** Add a narrative (framing, proof-chain explanation, three-link obligation table, gate outcome discipline, and worked example) for verifying with Lean 4 that the OpenSpec proposal matches the intent of the idea, then that the code matches the proposal, and then that the tests match the code; make the proof outcomes part of the quality gate that moves the ticket to its next step.
- **Vol 10 - new guardrails QA-G45 and QA-G46** (next unused QA-G numbers): QA-G45 defines the proof-carrying chain (formal intent model + owner attestation, kernel-checked Lean proof under a pinned toolchain with no `sorry` or undeclared axioms, declared unverified surface); QA-G46 makes the three machine-readable proof outcomes binding gate evidence that blocks or advances the ticket state, with recorded exceptions only per Vol 0 Section 3.3.
- **Vol 10 - new anti-pattern QA-A13, "Proof theater"** covering convenient formalizations, hidden `sorry`/axioms/compiler-trust shortcuts, conflating a verified model with unverified production code, and unrecorded proof waivers.
- **Vol 10 - new checklist items QA-C18 and QA-C19** for the proof artifacts and gate outcomes, appended after QA-C17.
- **Spec - register the new Volume 10 requirement and scenarios** in `best-practices-library`; all existing Volume 10 lines remain byte-identical (purely additive edit).

## Capabilities

### New Capabilities

(none)

### Modified Capabilities

- `best-practices-library`: adds a requirement and scenarios for the Lean proof-carrying quality gate in Volume 10 (Section 9.3, QA-G45/QA-G46/QA-A13/QA-C18/QA-C19) while preserving all existing statements, identifiers, and narrative lines unchanged.

## Impact

- Files: `src/vol-10-quality-assurance.md` (append-only new Section 9.3 before Section 10, plus new checklist items QA-C18 and QA-C19 after QA-C17); `openspec/specs/best-practices-library/spec.md` (new requirement added by sync/archive).
- Identifier scheme: new `QA-G45`, `QA-G46`, `QA-A13`, `QA-C18`, and `QA-C19` take the next unused numbers in their classes (verified: QA-P1-P5, QA-G1-G44, QA-A1-A12, QA-C1-C17); no existing identifier changes meaning, is deprecated, or is renumbered (charter Section 3.4 additive evolution, MINOR).
- Downstream: existing citations to QA statements remain valid; no existing line in Vol 10 is modified. The new section cites existing owners (QA-G3, QA-G16, QA-G17, QA-G20, QA-G39, QA-P3, CH-G8, CH-P12, Vol 0 Section 3.2/3.3) rather than restating their guidance.
- Branch: `add-lean-proof-qa-gate` (created from `main`); no content edits on `main`.
- Verification: `openspec validate --all` after updating `openspec/`; QA identifier contiguity and uniqueness scan; diff check that existing Vol 10 lines are byte-identical and only new lines were inserted; Markdown heading and cross-reference check.

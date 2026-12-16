# Design

## Context

See `proposal.md - Why`. Volume 10 already defines the QA system, test methods (Sections 2-8), and the quality-gate architecture and evidence discipline (Section 9: QA-G16 gate sequence, QA-G17 policy/bypass, QA-G20 evidence bundles). Section 11 names formal verification as an evolving gate type but has no owning statement or narrative. The volume is technology-agnostic: named technologies are representative instances of durable patterns. The edit must be additive under the charter's evolution rules (`src/vol-00-charter.md` Section 3.4) and the capability spec's narrative-additivity scenario.

## Goals / Non-Goals

**Goals:**
- Give Volume 10 a complete Section 9.3 narrative and owning statements for a Lean-based proof-carrying quality gate.
- Make each of the three verification links (intent→proposal, proposal→code, code→tests) a machine-checked obligation with explicit trust boundary and machine-readable outcome.
- Bind the outcomes to ticket advancement through the gate without altering existing gate architecture or existing statement lines.
- Use only the next unused QA identifiers and cite existing owners by identifier rather than restating them.

**Non-Goals:**
- No renumbering, deprecation, or edits to existing Volume 10 lines.
- No new QA domain or change to the charter's volume map/loading map/identifier scheme (Volume 10 already owns QA).
- No endorsement of Lean as mandatory for every change; depth stays risk-based (QA-P3, Vol 0 Section 3.2).
- No claim that Lean decides natural-language intent equivalence or proves arbitrary unmodeled production code; the narrative states the formalization and trusted-base limits explicitly.

## Decisions

- **D1 - Place the narrative as Section 9.3 under Quality Gates.** The requested mechanism is a gate outcome that moves a ticket to its next step, so it belongs beside gate architecture (9.1) and pipeline quality/evidence (9.2), not in Section 3 testing methods. The narrative explains the proof chain; QA-G46 connects it to the gate sequence and QA-G20 evidence bundle. Alternative rejected: a Section 3.3 method subsection would bury the gate consequence away from Section 9.
- **D2 - Lean 4 is the representative proof assistant, concepts stated first.** The section states the durable pattern (formal model, kernel-checked proof, axiom/trust audit, pinned toolchain, reproducible check) before naming Lean 4 and its concrete mechanics (`#print axioms`, `sorryAx`, `lean-toolchain` pinning, kernel checking, compile/extract or refinement to code). Alternative rejected: keeping the section abstract without Lean mechanics would fail the user's request for a Lean-based verification path.
- **D3 - Three links, three distinct claims, one shared formal model.** Intent→proposal formalizes acceptance criteria/domain model and proves the proposal refines/entails it, with an accountable owner attestation because prose equivalence is not decidable and a non-vacuity witness. Proposal→code proves the Lean core and either compiles/extracts that proved source or proves a refinement relation to hand-written code, declaring any residual shell. Code→tests binds each criterion/test to theorems, proves oracle agreement with the Lean spec, and uses fault injection/mutation to show detection power. Alternative rejected: claiming Lean proves prose directly or treating a verified model as proof of arbitrary unmodeled code; that is named proof theater (QA-A13).
- **D4 - Add numbered statements, not only narrative.** A gate that blocks ticket advancement needs citable normative force. New statements take next unused numbers: QA-G45 (proof-carrying chain), QA-G46 (outcomes gate ticket advancement), QA-A13 (proof theater), QA-C18 and QA-C19 (checklist evidence). Alternatives rejected: extending existing statements would modify existing lines and muddy ownership; only narrative would leave the gate rule uncitable.
- **D5 - Outcome vocabulary and binding evidence.** Each link emits `proved`, `failed`, `incomplete`, or `out-of-scope`, bound to commit SHA, proposal version/hash, formal model hash, theorem identifiers, pinned toolchain, dependency pins, and axiom audit. QA-G46 advances only when every in-scope link is `proved`; exceptions follow Vol 0 Section 3.3 with owner/compensating controls/expiry. Alternative rejected: a binary pass/fail bit hides the distinction between a disproved obligation and an incomplete formalization.
- **D6 - Purely additive file edit.** Insert the entire Section 9.3 block immediately before `# 10. Agent Adherence Checklist` and append QA-C18/QA-C19 after QA-C17. No existing line changes. The spec delta adds one requirement with scenarios; archive/sync updates the main capability spec.

## Risks / Trade-offs

- **Formalization gap overclaimed as intent proof** → QA-G45 requires an owner attestation and non-vacuity witness; QA-A13 names proof theater; narrative states Lean checks the formal claims, not the prose.
- **Trust holes (`sorry`, custom axioms, compiler-evaluation shortcuts)** → gate audits with `#print axioms`, rejects `sorryAx` and undeclared axioms, and requires pinned toolchain/proof source; any trusted-base exception is recorded.
- **Model-to-code drift or unmodeled shell** → prefer compile/extract or machine-checked refinement for the proved core; require unverified surface to be declared rather than implied; contract tests remain on the shell.
- **Proof cost and maintenance** → risk-based depth (QA-P3, Vol 0 Section 3.2) targets logic-dense cores; proofs are production code under QA-G10 and bind to proposal/commit hashes so stale proofs fail rather than linger.
- **Narrative length / duplication** → cite QA-G3, QA-G16, QA-G17, QA-G20, QA-G39, CH-G8, CH-P12, and Vol 0 Sections 3.2/3.3 instead of restating them; keep the worked example compact.

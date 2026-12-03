# Design: PR process, judgment-model triage, and atomic-change discipline

## Context

Four asks, one coherent gap: the library governs review requirements (SE-G27) and gate internals (Vol 10) but not the PR process as a managed flow; risk determination and per-change walkthroughs have no home; the Jev/Kev judgment-model class - now standard machinery for deciding when human review is necessary - is unnamed; and the factory's batch-size-one principle lacks an atomicity and apply-order discipline behind it.

## Decisions

### 1. Placement

- **PR process → Vol 9 §3.3, under GitOps.** The PR is the change interface of the repository-as-source-of-truth model (OP-P4); putting the process in §3.3 avoids renumbering any top-level section (cross-references such as "Vol 10, Section 9.1" and "Vol 12 §2.3" stay valid). Vol 9 owns the *flow mechanics*; SE-G27 stays canonical for the review *requirement*; Vol 10 stays canonical for gate *interns*; the new statements cite both and state only the delta.
- **Judgment models → Vol 7 §7.4.** The section title "Jevons-Type Decision Models" already covers only the paradox economics; the models are literally named for that economics (Jev, Kev). A new subsection under the same section disambiguates the two senses explicitly instead of leaving the collision to readers. Vol 7's scope line is extended additively.
- **Atomicity/apply order → Vol 12 §2.4.** The unit of flow is the factory's load-bearing property (DF-P1); worktrees are build-stage machinery; the apply order spans specification → release. A sibling subsection to §2.3 (flow discipline) keeps the two flow concerns adjacent. The PR walkthrough contract is Vol 9's; §2.4 cites it.

### 2. Jev/Kev treatment

Charter rule: named technologies are representative instances of durable patterns. So the statements define the *class* (System One judgment models: typed judgments with probabilities in one pass, no text generation) with Jev (TypeSafe) and Kev (open-source) named as instances. Content distilled from documented practice: narrow versioned question packs over code-assembled evidence packets; batching; declared confidence bands with the uncertainty band routing to a human; high-stakes threshold stricter than the default; fail-closed (timeout/unavailability → human path); the judge never approves/merges/deploys/executes and never overrides red checks; the authoring agent's model does not judge its own proposal; shadow-mode-first with gating authority earned on labeled evidence; a change cannot relax its own gate (pack read from the base revision).

### 3. Human-review invariants (non-negotiable)

The triage gate *routes* attention; it never waives SE-G27 (independent review, recorded approval; human approval of Tier 0-1 agent-authored work) nor CH-G2 (no production without review and audit trail). For Tiers 2-3, gate-plus-policy can constitute the independent review where the delegated-authority matrix allows (SE-G27's qualified-agent clause; Vol 0 §3.2 sampling for Tier 2) - stated explicitly so the ladder is resolvable, with Tier 0-1 human approval always retained.

### 4. Atomicity is critical in both directions

"Hypercritical" decomposition (break down until done) is stated as the default, with the tests that make it checkable: independently specifiable, verifiable, revertible, reviewable in one sitting. The mirror rule is included deliberately: a fragment that cannot carry its own spec, verification, and rollback is rejoined - a unit that cannot stand alone is not atomic either. Without it, "keep splitting" degenerates into order-dependent confetti; with it, the stopping rule is evidence-based.

### 5. Apply order as data

The ledger is versioned, queryable configuration (CH-P8) owned by the controller: recorded dependencies and position, exact execution, hold-on-missing-dependency, re-triage on violations. This mirrors DF-G35 (machine-readable policies) rather than inventing a new mechanism class.

## Numbering (next unused, verified against all volumes)

- OP: P9; G25-G28; A9; C13-C15 (was at P8/G24/A8/C12)
- AI: P19; G58-G61; A20; C15 (was at P18/G57/A19/C14)
- DF: P12; G39-G42; A10-A11; C13-C15 (was at P11/G38/A9/C12)

## Risks

- **Name collision** (Jevons paradox vs judgment models): handled by the §7.4 disambiguation note and the glossary entry pointing at Vol 7 §7.4.
- **Restatement drift** with SE-G27/Vol 10: mitigated by explicit ownership mapping in §3.3's intro and pointer-only statements.
- **Spec scope**: only the dark-factory requirement gains subjects (Vol 9 has no per-volume requirement in the library spec); no new capability invented.

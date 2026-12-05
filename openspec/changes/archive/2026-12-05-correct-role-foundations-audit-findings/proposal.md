# Proposal

## Why

A hypercritical conformance audit of Volume 22 (role foundations — the agent job descriptions) against the charter, the capability spec, and every cross-volume citation found four defect classes: two statements miscited (a guardrail and a worked-example reference point at the wrong owning statement), the volume's own "eight fields" contract enumerated as six items in the two places a cold reader meets first, five of nineteen roles failing the spec's "role-level failure modes are named as anti-patterns" scenario, and Volume 12 citations left unqualified in the one section whose thesis is "cited, never restated." The citation web is otherwise clean (267 distinct identifiers verified against their owning volumes), so these are precise, low-risk corrections — but each one fails an explicit spec scenario or the volume's own declared discipline, and the volume is the foundation layer agents instantiate from, where a mis-cited statement propagates at machine speed.

## What Changes

- **Vol 22 — remove two miscitations of `OP-G5` (Vol 9)** in §6.1's responsibilities row and in `RL-G21`: break-glass restriction, logging, and reconciliation is owned by `OP-G10` (Vol 9) alone; `OP-G5` is the pull-based GitOps loop and claims none of it (Vol 9's own narrative, line 56, routes break-glass to OP-G10).
- **Vol 22 — correct the worked example's internal citation**: "customer commitments and billing exceptions escalate" cites `(RL-G23)` (the evidence-channel statement); the declared handoff boundary is `RL-G3`.
- **Vol 22 — align the eight-field contract enumeration** with `RL-P1` (mission, responsibilities, competencies, artifacts owned, interfaces, decision rights and escalation, success measures, agent-foundation notes) in: §2's role-contract prose (currently six items called "the eight fields") and the worked example (currently six rows labeled "eight parts" — gain Responsibilities and Competencies rows; "Mandate" → "Mission"; `(RL-G23)` → `(RL-G3)` per above).
- **Vol 0 — align the charter's two Vol 22 mentions** with the canonical field names: the volume-map bullet and the glossary's "Role foundation" entry ("mandate" → "mission"; "decision rights and judgment gates" → "decision rights and escalation"). Terminology clarification only; no precedence, class, or protocol change.
- **Vol 22 — add five role-level anti-patterns** (next unused `RL-A` numbers 11–15 in document order), one per role whose failure trajectory currently lives only in unnumbered narrative: `RL-A11` the loudest-opinion decision (§3.2), `RL-A12` the once-trusted dataset (§5.3), `RL-A13` the demo that became a dependency (§5.4), `RL-A14` the platform project (§5.5), `RL-A15` support as apologetics (§7.1). Each cites its section's existing guardrails as remedy; purely additive, no renumbering.
- **Vol 22 — volume-qualify the `DF` citations** left bare in §8's mapping table and prose, `RL-C9`, and §10's cross-reference line, per charter §2.4 and the volume's own `RL-C7`.

## Capabilities

### New Capabilities

(none)

### Modified Capabilities

- `best-practices-library`: adds a registered-corrections requirement for the 2026-12-05 role-foundations conformance audit (correction register + application scenarios), following the precedent of the fact-check-audit requirement. No existing requirement is weakened; the corrections bring Vol 22 (and two charter mentions) into compliance with requirements already on the books (cross-references resolve with the claimed meaning; role-level failure modes named as anti-patterns).

## Impact

- Files: `src/vol-22-role-foundations.md` (citation fixes, enumeration alignment, five added `RL-A` statements, `DF` qualifiers), `src/vol-00-charter.md` (two terminology alignments in the volume map and glossary).
- Identifier scheme: five new `RL-A11`–`RL-A15` statements take the next unused numbers in the `RL` anti-pattern class; no existing identifier changes meaning, is deprecated, or is renumbered (charter §3.4 additive evolution, MINOR).
- Downstream: no other volume cites `RL-A11`–`RL-A15` or the corrected passages; Vol 12 statements are cited, never edited. Agents instantiating role foundations from Vol 22 load corrected references at next load (Vol 12 §8 / `DF-G26` load-current-revision discipline).
- Verification: `openspec validate --all` after touching `openspec/`; link and citation re-scan of Vol 22 (all `(Vol N)` citations resolve; `RL` classes remain contiguous with no duplicates).

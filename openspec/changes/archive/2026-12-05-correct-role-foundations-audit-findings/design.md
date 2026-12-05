# Design

## Context

See proposal.md - Why. The audit evidence lives in this change's origin conversation: every `(Vol N)` citation in Vol 22 was extracted and checked against the owning volume's statement text; the four defect classes below are the complete set found. Two near-misses were cleared and must not be "fixed" by an applier: `OP-P3 (Vol 9)` is one statement ("blameless learning plus automation over heroics") that legitimately covers both of its uses in §6.2, and `SE-G15 (Vol 1)` legitimately covers both uses in §5.8 (schema, docs, executable examples, version are one contract statement).

## Goals / Non-Goals

- Goals: exact compliance with requirements already on the books - citations resolve with the claimed meaning (spec: "A cross-reference resolves"), role-level failure modes named as anti-patterns (spec: "A role's normative core resolves to statements"), the eight-field contract stated one way everywhere, charter §2.4 volume-qualified cross-references.
- Non-Goals: no rewording of Vol 12 or any other owning volume; no new roles, families, or folds; no restatement of owned guidance inside Vol 22's new anti-patterns (each names its section's own guardrails as remedy); no charter rule changes - the two Vol 0 edits are terminology alignments inside the volume map bullet and one glossary entry.

## Decisions

1. **Align on "mission" and "decision rights and escalation", not on "mandate" / "judgment gates".** The normative sources already agree on the former: `RL-P1`, all nineteen tables, `RL-C1`, and the capability spec's per-role contract list. Only Vol 22's §2 prose and worked example, and the charter's two descriptive mentions, use the drifted terms. Fewer edits, and the statement stays the canonical owner. Alternative rejected: rewriting `RL-P1` and the tables to "mandate" - a larger diff against the majority usage for zero gain.
2. **Align the worked example with RL-P1's eight fields.** "Foundation (eight parts, condensed)" stays true by adding Responsibilities and Competencies rows, combining decision rights and escalation into one field, and adding the agent-foundation notes row from §7.1. The agent-deltas block below remains the separate RL-P2 instantiation contract, not an RL-P1 foundation field. Alternative rejected: treating agent deltas as the eighth field - it would contradict `RL-P1` and teach the wrong shape in the volume's showpiece.
3. **New anti-patterns take RL-A11-A15 in document order** (§3.2, §5.3, §5.4, §5.5, §7.1), per charter §3.4 (next unused number in the domain, no renumbering) and §10's own extension rule. Each follows the established RL-A form: named failure, one-sentence trajectory, "Remedy:" citing the section's own statements (plus at most one cross-volume citation where the owning statement exists, e.g. `DS-G26 (Vol 2)` for model adoption records).
4. **`OP-G5` is removed, not re-pointed.** The break-glass clause's content - restricted, logged, reconciled back into declared state - is `OP-G10`'s text verbatim; `OP-G11` (manual-change alarms) is adjacent but not claimed by the clause, so the citation set shrinks to `OP-G10 (Vol 9)` (+ `CH-G2 (Vol 0)` where RL-G21 already cites it). Adding citations the clause doesn't claim would repeat the defect in the other direction.
5. **Vol 0 edits confined to two descriptive mentions** (volume map bullet, glossary "Role foundation" entry). These are MINOR clarifications under charter §3.4 - they touch no precedence, class, identifier, or protocol rule - and are listed in the register so the charter diff is auditable.

## Risks / Trade-offs

- [Five new `RL-A` statements grow the volume] → Each is 1-2 lines in an established form; the alternative (leaving five roles failing a spec scenario) is worse. Volume stays well under the size of Vols 16-19.
- [Charter edit sets a precedent for touching Vol 0 in correction changes] → The fact-check-audit change already edited Vol 0 (glossary DORA entry) under the same clarification-class rule; the register names the exact locations.
- [An applier "helpfully" fixes the cleared near-misses (OP-P3, SE-G15)] → Listed explicitly in Context as must-not-touch; tasks.md repeats it.

## Migration Plan

Single-commit apply on this branch: edit `src/vol-22-role-foundations.md` and `src/vol-00-charter.md` per the register, then `openspec validate --all`, then re-run the citation sweep (extract `(Vol N)` citations, verify each resolves; verify `RL` classes contiguous, no duplicates). Rollback: revert the commit; no data, API, or downstream migration exists.

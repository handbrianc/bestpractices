# Spec Delta

## ADDED Requirements

### Requirement: Dark-factory conformance audit corrections are registered and applied

The series SHALL carry the corrections registered by the 2026-12-05 dark-factory conformance audit (Volume 12 verified for internal consistency, every cross-volume citation resolved against its owning volume, and every checkable factual claim verified against current internet sources), grouped by defect class: accuracy corrections first (citation mismatches, walkthrough arithmetic), then completeness corrections (worktree reaping, tour completion, checklist coverage). The register: **Vol 12 Section 2.3 worked example** - the DF-G33 derivation walkthrough reads as one checkable arithmetic thread (20 x 1.5 = 30; 25 x 1.5 = 37.5, rounded up to 38; 25 x 1.0 = 25), replacing "a target tightened to 1.0 day drops it to 20"; **Vol 12 Section 2.5** - the Jevons-economics citation reads "Vol 7, Sections 7.1-7.2: AI-P15, AI-P16, AI-P18, AI-G49-G53" (AI-P15/P16 are Section 7.1 statements); **Vol 12 Section 5 DF-G16** - kill-switch drills rehearse "with the same discipline as failure-injection game days (IR-G26) and rollback rehearsal (OP-G8)", each statement labeling its own discipline; **Vol 12 Section 2.4 DF-G40** - worktree reaping is policy: a unit's worktree is reclaimed when its run ends (completed, failed, or timed out), uncommitted state recorded or discarded by declared rule, stranded changes named as shadow work (DF-A7) and unreaped checkouts as unbounded inventory (CH-G7); **Vol 12 Sections 3, 6, 7 opening tours** - each names every statement its section carries (Section 3 adds DF-G51, Section 6 adds DF-G49, Section 7 adds DF-G52); **Vol 12 Section 9** - `DF-C18` (next unused DF-C number) covers the filing side of DF-G8: filed requests carry labeled provenance and claim no intake privilege.

#### Scenario: Every registered defect resolves to its named fix

- **WHEN** the register above is enumerated location by location
- **THEN** each named location carries the registered correction at apply time - the walkthrough arithmetic exact and its rounding stated, both citations resolving with the meaning they claim, the reaping rule present in DF-G40, the three tours naming their sections' statements in document order, and DF-C18 present after DF-C17 - and no location named in the register is left unchanged

#### Scenario: Statement edits are additive and clarification-class

- **WHEN** a fix edits the text of a numbered statement (DF-G16, DF-G40) or adds a statement (DF-C18)
- **THEN** the edited statements' intent and force are preserved, DF-C18 takes the next unused number in the DF checklist class as verified against the corpus at apply time, no existing identifier changes meaning in the charter's sense, no identifier is deprecated or renumbered, and the class counts remain contiguous with no duplicates

#### Scenario: The corrections close the audit's standards

- **WHEN** the corrected volume is re-checked against the audit's three checks
- **THEN** every citation in Vol 12 resolves to a numbered statement in the named volume with the meaning the citation claims (including AI-P15/P16 under Vol 7 Section 7.1 and IR-G26/OP-G8 each labeling its own discipline), the WIP-limit walkthrough's arithmetic is exact under its own reading, each section's opening tour names every statement the section carries, and the DF scheme (DF-P1-P13, DF-G1-G52, DF-A1-A12, DF-C1-C18) is contiguous with no gaps, duplicates, or dangling references

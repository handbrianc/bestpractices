# Design

## Context

Vol 12 (`src/vol-12-dark-factory.md`) already carries flow-adjacent statements — `DF-G2` bounded buffers, `DF-G3` WIP limits with "kanban pull discipline", `DF-G5`/`DF-G7` intake and ready thresholds, `DF-G13` stalled-item SLAs, `DF-G14` fleet telemetry, `DF-G20` factory SLOs, `DF-G29` the control tower — but no section states the line's operating model as a whole. The charter (Vol 0 §3.4) mandates additive evolution: new statements take the next unused number in their domain. Repo-wide grep confirms DF usage: P1–P10, G1–G31, A1–A6, C1–C10; so this change takes DF-P11, DF-G32–G38, DF-A7–A9, DF-C11–C12.

## Goals / Non-Goals

**Goals:**

- State the factory's agile operating model as normative DF statements, kanban-inspired (visualize, limit WIP, manage flow, make policies explicit, classes of service, feedback cadences, evolve with data).
- Keep every existing statement canonical: new text points to `DF-G2/G3/G5/G13/G14/G20/G29` and adds only the delta.
- Preserve all existing cross-references: no renumbering of Vol 12 sections or identifiers.

**Non-Goals:**

- No new volume or companion volume; no changes to volumes 1–11 or companions 13–16.
- No redefinition of the charter's classes, precedence, or adherence protocol (MAJOR territory).
- No tooling or control-tower implementation — this is the practice corpus, not a build ticket.

## Decisions

1. **Home: new statements in Vol 12, not a new file or volume.** Alternatives considered: a new top-level volume (spec pins the series at "exactly one file for each volume number 0 through 16"; a new statement volume is a MAJOR structural change); a new companion volume (companions are verbatim-preserved maintainer-supplied research reports, charter §2.5 — authored normative text would violate that class); a standalone topic doc in `src/` (would fragment the DF domain across files, breaking the identifier-resolution conventions — DF statements live in Vol 12). The charter's additive rule makes Vol 12 the designated home.

2. **Shape: new subsection §2.3 inside §2 "The Factory Line", not a new top-level section.** Inserting a top-level section would silently break Vol 12's internal "Section N" cross-references (§1 cites "Sections 4 and 6"; `DF-P4` cites Section 3; `DF-G11` cites Section 5; `DF-A4` cites Section 8) and the library spec's fixed "Vol 12 §3" and "§10" references. In a reference corpus the references are the product; subsection placement churns none of them. Thematically §2 defines the line; the line's operating model belongs beside it.

3. **Numbering: DF-P11, DF-G32–G38, DF-A7–A9, DF-C11–C12.** Next unused per class, verified repo-wide; statements are appended in-document at their section positions (identifier order within a class stays readable but the contract is uniqueness, not in-file ordering).

4. **No-duplication strategy.** Mapping of kanban practice → owning statement: visualization → `DF-G29` (delta: single true board, no shadow queues — DF-G32); WIP enforcement → `DF-G3` (delta: limits sourced from measured capacity via Little's Law, owned and reviewed — DF-G33); telemetry collection → `DF-G14` (delta: flow metrics as decision inputs, distribution-based forecasting — DF-G34); admission/ready → `DF-G5`/`DF-G7` (delta: bounded classes of service with cost-of-delay profiles — DF-G36). New canonical ground: machine-readable policies (DF-G35), mechanized cadences (DF-G37), experiment path for limit/policy changes (DF-G38).

5. **Terminology.** Per charter §1.1, "kanban" is the representative instance of a durable pattern; statements are written in factory terms (stage, work item, buffer, controller, control tower) with kanban concepts named where they aid recognition (pull, Little's Law, cost of delay, classes of service). No Kanban-brand compliance framing.

6. **Charter touch is map-only (MINOR evolution).** §2.1 volume map's Vol 12 entry names the flow discipline; §7.1 loading map routes factory flow/scheduling work to Vol 12. No class, precedence, or protocol change. No series version bump: precedent from the 2026-12-03 change is additive statements without a marker change (the §3.4 marker versions the rule set, not the content).

## Risks / Trade-offs

- [New section reads as duplicating DF-G3/G14] → Every restated clause is a pointer naming the canonical statement plus an explicit delta; the spec scenario pins this, and a validation task greps that no WIP-limit or telemetry rule is restated with different values.
- [Kanban vocabulary (board, card, lane) drifts from the factory framing] → Statements use factory nouns; kanban terms appear only in parentheses. Reviewer check: no statement depends on knowing Kanban-brand terminology.
- [Numbering collision if DF statements land concurrently from another change] → Tasks re-run the next-unused grep immediately before writing; edits are strictly additive.
- [Subject list in the spec requirement grows long] → Accepted; the list is the coverage contract, and one line per subject keeps it checkable.

## Migration Plan

Not applicable — documentation-only, additive. Rollback is `git revert` of the change's edits; identifiers introduced by a reverted change are not reused until the next change re-verifies next-unused numbers.

## Open Questions

None. Placement is dictated by the charter's domain scheme; numbering is mechanical; the spec delta pins the section's shape.

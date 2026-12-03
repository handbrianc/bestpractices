# Design

## Context

Vol 12 (`src/vol-12-dark-factory.md`) already owns the line's machinery — `DF-P2` artifact contracts, `DF-G35` machine-readable stage policies, `DF-G14` fleet telemetry with cost per shipped change, `DF-G38` the experiment path, `DF-G22` provider-outage posture — and its scope line routes "model economics" to Vol 7, which owns the method: `AI-P18` + `AI-G49`–`AI-G53` (§7.2.1, two-axis selection, difficulty routing, escalation ladders, index pre-filtering, fleet catalog) and `AI-P19` + `AI-G58`–`AI-G61` (§7.4, the Jev/Kev-class System One judgment models). Nothing states the factory application: routing is per-session habit, and DF-G14's cost totals have no declared routing to be judged against. The charter (Vol 0 §3.4) mandates additive evolution; repo-wide sweep confirms DF usage maxima P12, G42, A11, C15 — this change takes DF-P13, DF-G43–G47, DF-A12, DF-C16.

## Goals / Non-Goals

**Goals:**

- State the factory's capability-purchase discipline as normative DF statements: per-stage, per-task-class model routing as declared policy; token cost attributable to stage/tier; tier changes as evidence-gated experiments; judgment-gate triage for typed decisions.
- Weave in both senses the "Jev/Kev" shorthand points at: the Jevons economics (cheaper tokens invite more tokens; capability is bought per task at the lowest cost that clears the stage's gate) and the Kev-class judgment layer (typed questions answered an order of magnitude below a generative pass).
- Keep every existing statement canonical: new text points to Vol 7 §§7.2/7.4 for the method and `DF-G14`/`DF-G22`/`DF-G35`/`DF-G37`/`DF-G38` for composed factory mechanisms, adding only the factory delta.

**Non-Goals:**

- No restatement or renumbering of Vol 7's method; no new volume or companion; no changes to volumes 1–6, 8–11, or companions 13–16.
- No price tables, model recommendations, or leaderboard snapshots — the series is model-agnostic; instruments are named as representative instances (Vol 7 §7.2.1 precedent).
- No control-tower or telemetry implementation — this is the practice corpus, not a build ticket.

## Decisions

1. **Home: new §2.5 in Vol 12, not a Vol 7 extension.** Vol 12's scope rule — "component controls live in their owning volumes and are cross-referenced here, never duplicated" — and the library spec's "Factory controls resolve to owning volumes" scenario both forbid pulling the method into the factory volume; but the factory application (stage-granularity provisioning, cost decomposition, gates on the line) is composition, which is Vol 12's job. Alternatives rejected: extending Vol 7 §7.2.1 with factory paragraphs duplicates factory nouns in the method volume and blurs ownership; a standalone topic doc in `src/` fragments the DF domain (DF statements live in Vol 12).

2. **Shape: subsection §2.5 inside §2 "The Factory Line", after §2.4.** Same reasoning as the flow-discipline change: a new top-level section would break Vol 12's internal "Section N" cross-references (§1 cites "Sections 4 and 6"; `DF-P4` cites Section 3; `DF-G11` cites Section 5; `DF-A4` cites Section 8) and the library spec's fixed "Vol 12 §3"/"§10" references. Thematically §2 defines the line; how the line buys capability belongs beside the stage contracts (§2.2), flow (§2.3), and atomicity (§2.4) it extends.

3. **Numbering: DF-P13, DF-G43–G47, DF-A12, DF-C16.** Next unused per class, verified repo-wide immediately before writing; strictly additive.

4. **Jev/Kev framing mirrors Vol 7 §7.4's dual-sense intro.** The section's opening names both senses: the economics (Jevons — per-task capability purchase under AI-P16/AI-P18) and the judgment layer (Kev-class System One models under AI-P19). DF-G46 owns only the factory gate rules (which factory decisions qualify, what they may never replace, the expansion gate); Vol 7 §7.4 stays canonical for judgment-model discipline. This honors the request's "Maybe Jev/Kev?" without inventing a third concept.

5. **No-duplication mapping.** Selection method → `AI-P18`, `AI-G49`–`AI-G53` (delta: routing is stage policy, not fleet habit — DF-G43); telemetry collection → `DF-G14` (delta: attribution by stage/agent class/model tier — DF-G44); tier-change governance → `DF-G38` (delta: shadow-run evidence for tier experiments — DF-G45); judgment gates → `AI-P19`, `AI-G58`–`AI-G61` (delta: the factory's typed decision list — DF-G46); supply/outage → `DF-G22`, `AI-G4`/`AI-G57` (delta: routing policies reference the catalog — DF-G47); anti-patterns → `AI-A16`/`AI-A10` reused, new factory-specific instance only (`DF-A12` flagship line: aggregate invoice hiding).

6. **Charter and Vol 7 touches are map-only.** Vol 0 §2.1 names stage model economics in the Vol 12 entry; §7.1 routes stage model-routing/token-economics work to Vol 12. Vol 7 §10 cross-references gain one pointer to Vol 12 §2.5 — no Vol 7 statement reworded (MINOR evolution, no marker change, same precedent as the 2026-12-03 changes).

## Risks / Trade-offs

- [Pointer-heavy section reads thin] → Each statement carries an explicit factory delta (what the controller declares, what telemetry decomposes, what gates the experiment), not just "see Vol 7"; the spec scenario pins the shape.
- [Judgment-gate scope creep — cheap judgment invites judging everything] → `DF-G46` routes new gates through AI-G30's expansion gate, preserves AI-G60 fail-closed, and excludes mechanical verify gates and human approvals from substitution; the Jevons warning is stated in-section.
- [Tier experiments imply shadow-run infrastructure some factories lack] → The statement sets the practice (shadow beside current routing, decided on evidence); the implementation surface is the factory's own, per DF-G38's existing experiment path. Corpus precedes tooling, as everywhere in the series.
- [Numbering collision if DF statements land concurrently from another change] → Tasks re-run the next-unused sweep immediately before writing; edits are strictly additive.

## Migration Plan

Not applicable — documentation-only, additive. Rollback is `git revert` of the change's edits; identifiers introduced by a reverted change are not reused until the next change re-verifies next-unused numbers.

## Open Questions

None. Placement is dictated by the composition rule; numbering is mechanical; the spec delta pins the section's shape.

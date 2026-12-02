# Design

## Context

The gap analysis of 1 December 2026 examined all 16 source documents (volumes 0–11 + four companion reports) against the library's target: feeding best practices to a dark-factory AI agentic software factory and pipeline, idea → production, as agentically as possible. Findings: component disciplines are strong; the factory-composition and lights-out layers are missing. See proposal.md — Why. The library has one capability (`best-practices-library`) whose spec governs the series' structure, so all content changes ride that capability's delta.

## Goals / Non-Goals

**Goals:**

- Give the factory a first-class home: one volume that states the factory as a system (architecture, protocol, control room, economics, organization).
- Close every finding exactly once: each subject's normative statement lives in the volume that owns its domain; Vol 12 cross-references, never duplicates.
- Preserve additive evolution: new domain code, next-unused numbers, zero renumbering.

**Non-Goals:**

- No rewrite of existing volumes' content — only additive statements and map entries.
- No conversion of companion reports into normative volumes; they stay verbatim and gain only a charter classification.
- No tooling/procedural prescriptions (CI system names, agent frameworks) — representative-instance discipline per charter §1.1.

## Decisions

1. **One new volume for factory-system subjects; component subjects amend their owning volumes.** The factory-as-a-system material (reference architecture, lights-out protocol, control room, DR, intake QC, operating org, control-tower UX, unit economics, learning loop) has no existing home; spreading it would bury the factory view. Component-level controls (identity lifecycle → Vol 3; memory/fleet capacity → Vol 7; test-strength verification → Vol 10; agentic UI → Vol 11) already have owning domains — duplicating them in Vol 12 would create drift. Alternative considered: everything in Vol 12 — rejected (conflicts with charter's single-source-of-truth cross-reference discipline, Vol 0 §2.4).

2. **New domain code `DF`, file `src/vol-12-dark-factory.md`, charter map name "Dark Factory & Agentic Pipeline".** `DF` is unused (codes are CH SE DS SC IR DA EV AI AR OP QA UI) and reads directly. Alternative `FCT`/`FA` — rejected for readability and collision-caution.

3. **Series version step: MINOR.** Charter §3.4 requires MAJOR only when precedence, statement classes, or the adherence protocol's mechanics change. This change adds a domain code, volume-map and loading-map entries, and a companion-classification subsection — additive, not mechanical change. **Resolved at review (1 December 2026): MINOR confirmed.** The §2.3 and §7.1 edits extend the identifier scheme's domain list and the loading map; they alter no precedence rule, statement class, or adherence-protocol mechanic.

4. **Companion-authority fix lands in the charter, not the reports.** A new charter subsection (§2.5 "Companion documents") classifies them as advisory — the reports stay verbatim (their archived change guarantees byte fidelity); only the charter gains the classification.

5. **Mechanized intake QC references, not repeats, the human-facilitated methods.** The four companion reports define the human workshops (story mapping, example mapping, three amigos); Vol 12 states their mechanized counterparts (agent-run elicitation, async requester input, investability auto-scoring) and cites the reports as the human-method source. This also resolves the reports' "no factory pipeline" gap without touching their bytes.

6. **The learning loop is stated twice by design, once normatively.** Charter §3.4 gains a cross-reference note (factory-speed evidence may initiate the challenge path); Vol 12 §learning-loop states the DF-side normative loop (agent failures → evidence bundles → challenge proposals). Charter keeps the process; Vol 12 keeps the factory telemetry that feeds it.

## Risks / Trade-offs

- [One change carrying a full new volume + five volume amendments is large] → Task groups are phased and independently verifiable; each group lands complete statements with cross-references, so partial progress is still coherent.
- [New DF statements could contradict existing guardrails] → Cross-reference audit task: every DF statement cites the identifiers it builds on; conflicts resolve via the precedence ladder and are recorded.
- [MINOR vs MAJOR version-step judgment] → Flagged in Decision 3; resolved at review before archive, recorded in the decision record.
- [Vol 12 could creep into tool-specific procedures] → Charter §1.1 representative-instance discipline; each section states the durable pattern first.

## Open Questions

- None blocking. The version-step question (Decision 3) is a review-time confirmation, not a design unknown.

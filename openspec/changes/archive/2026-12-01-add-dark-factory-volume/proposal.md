# Proposal: add-dark-factory-volume

## Why

The library's purpose is to feed best practices to a dark-factory AI agentic software factory and pipeline — taking an idea from inception to production as agentically as possible. A corpus-wide gap analysis (1 December 2026) found the component disciplines strong (agents, gates, security, supply chain, delivery) but the composition layer missing: no factory-level reference architecture, no lights-out exception protocol, no kill switch, no factory DR, no red-teaming of the pipeline itself, no AI-regime coverage, no cross-run agent memory governance, and no declared authority for companion reports. This change closes those findings.

## What Changes

- **Add Volume 12 — Dark Factory & Agentic Pipeline** (`src/vol-12-dark-factory.md`, new domain code **DF**): the factory as a first-class system — reference architecture (stages, stage artifacts, buffers, WIP, batch-size-one), lights-out exception protocol (async approvals, timeout policies, delegated authority, attention budget), control room (fleet health telemetry, watchdogs, kill switch, quarantine-and-hold), mechanized intake quality control, factory disaster recovery and lights-on fallback, factory-speed learning loop back into the corpus, operating organization, control-tower UX, and factory unit economics.
- **Amend the charter (Vol 0)**, additively: Volume 12 enters the volume map (§2.1); domain code `DF` enters the identifier scheme (§2.3); the agent loading map (§7.1) gains the factory routing rule; §3.4 gains the factory-speed evidence-loop cross-reference; a new subsection classifies companion documents as advisory (non-normative, no identifiers, yield to volume guardrails).
- **Amend component volumes** where a finding's single source of truth belongs, with Vol 12 cross-referencing rather than duplicating:
  - Vol 3 — agent identity & credential lifecycle at fleet scale; AI-regulation duties (AI Act-class, machine-authored content disclosure); pipeline red-team / penetration-test cadence.
  - Vol 7 — cross-run agent memory and learning governance; fleet-level capacity planning and provider-outage posture.
  - Vol 10 — mutation testing / test-strength verification for machine-authored tests.
  - Vol 11 — agentic UI generation practice (light extension).
- All changes follow the charter's additive-evolution rules: new statements take the next unused number in their domain; nothing is renumbered, deleted, or precedence-altered.

## Capabilities

### Modified

- `best-practices-library`: the volume series extends from twelve to thirteen volumes (0–12) with Vol 12 as the factory-system volume; companion documents gain a charter-defined advisory classification.

## Impact

- `src/`: +1 new volume; additive amendments to vol-0, vol-3, vol-7, vol-10, vol-11. No existing statement is renumbered or deleted.
- `openspec/specs/best-practices-library/spec.md`: at archive — 1 requirement modified (series range 0–12), 2 requirements added (factory volume; companion advisory status).
- No code, build, or tooling impact — documentation-only change.
- Series version step: MINOR per charter §3.4 (see design.md, Decision 3).

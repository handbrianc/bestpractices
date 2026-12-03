# Proposal: Add stage model economics to the dark factory

## Why

Vol 12 defers model economics wholesale to Vol 7 ("model economics - Vol 7") and never states how the line buys capability: which model tier runs which stage's task classes, how a tier assignment is decided and revised, or where cheap judgment (the Jev/Kev pair - Jevons economics and Vol 7 §7.4's System One judgment models) replaces premium generative passes. Without a factory-level statement, routing is whatever the agent session started with - the flagship-everywhere fleet (AI-A16) at line scale - and DF-G14's cost telemetry cannot answer "which stage, which tier, what quality" because nothing declares the routing the cost should be judged against.

## What Changes

- Add a new Vol 12 section **§2.5 Model Economics of the Line** with new statements under the charter's additive rules (next unused DF numbers, verified by sweep: P13, G43-G47, A12, C16):
  - **DF-P13** - capability is provisioned per stage-task class: each stage's model tiering is part of its artifact contract (DF-P2) and machine-readable policy (DF-G35), applying Vol 7 §7.2.1's method at stage granularity.
  - **DF-G43** - stage model routing is declared, versioned configuration: default tier per task class, escalation ladder with automatic triggers, fallback chain - executed by the controller; routing by habit is a defect (AI-G50/AI-G51 canonical for routing and ladder discipline).
  - **DF-G44** - token cost is attributable per stage, agent class, and model tier, so cost per shipped change (DF-G14, AI-P16) exposes tier misassignment as evidence; misassignment triggers a routing experiment (DF-G38), not a complaint.
  - **DF-G45** - tier assignment changes are evidence-gated experiments: shadow-run the cheaper tier beside current routing, decide on quality at the stage's exit gate plus cost per accepted unit (AI-G52/AI-G53/DS-G9 canonical).
  - **DF-G46** - typed factory decisions (proposal triage, review-risk classification, evidence-bundle checks) run through System One judgment gates (Vol 7 §7.4: AI-P19, AI-G58-G61 canonical) inside deterministic envelopes; gates never replace the verify stage's mechanical gates or a human's consequential approval (AI-G60 unchanged), and new gates pass AI-G30's expansion gate.
  - **DF-G47** - stage routing references the fleet model catalog (AI-G53) and degrades along declared chains on provider outage (DF-G22; AI-G4/AI-G57 canonical).
  - **DF-A12 The flagship line** - premium models on every stage because "the factory ships quality": the Jevons treadmill (AI-A10) at factory scale, cost hidden in one aggregate invoice line.
  - **DF-C16** added to the §9 agent adherence checklist.
- Pointers, not restatements: the new section cites Vol 7 §7.2.1 (AI-P18, AI-G49-G53) and §7.4 (AI-P19, AI-G58-G61) as canonical for the selection method and judgment gates, and DF-G14, DF-G22, DF-G35, DF-G37, DF-G38 for the factory mechanisms it composes (charter "exactly one statement owns the guidance" rule).
- Vol 12 §1 scope and §10 extensibility/composition updated additively; no existing statement or section renumbered or reworded.
- Charter (Vol 0) additive: §2.1 volume map's Vol 12 entry names stage model economics; §7.1 loading map routes stage model-routing/token-economics work to Vol 12.
- Vol 7 §10 cross-references gain a pointer to Vol 12 §2.5 (additive only; no Vol 7 statement touched).
- Library spec: the dark-factory requirement's subject list gains stage model economics, the lights-out-subjects scenario enumerates it, and one new scenario pins the section's shape (factory rules citing Vol 7 as canonical, no method restatement).

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `best-practices-library`: *Dark-factory operations volume is chartered and present* - the volume's subject coverage adds "stage model economics (per-stage model routing and tiering as declared policy, cost-per-shipped-change decomposition by stage and model tier, evidence-gated tier assignment, judgment-gate triage for typed decisions)", the lights-out-subjects scenario enumerates it, and a new scenario pins that the section states factory-level rules while citing Vol 7 as canonical without restating the selection method.

## Impact

- **Files edited:** `src/vol-12-dark-factory.md` (new §2.5; additive touches to §1, §9, §10), `src/vol-0-charter.md` (§2.1 volume map, §7.1 loading map), `src/vol-7-ai-native-engineering.md` (§10 cross-reference pointer only), `openspec/specs/best-practices-library/spec.md` (delta applied at archive).
- **Not edited:** companion volumes `src/vol-13`...`vol-16` (byte-fidelity constraint); no other statement volume; no `AGENTS.md` change (its loading map already routes dark-factory work to Vol 12).
- **Compatibility:** additive per charter §3.4 - new identifiers only (DF-P13, DF-G43-G47, DF-A12, DF-C16), no identifier's meaning changed, no **BREAKING** changes.
- **Consumers:** agents loading Vol 12 at task intake (charter §7.1); factory operators and the control tower's cost dashboards (DF-G29); future factory changes citing stage-economics statements.

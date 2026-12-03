# Proposal: Add zero-downtime release strategies to Vol 4

## Why

Vol 4 owns deployment and release mechanics but treats zero-downtime as three one-line guardrails inside the Kubernetes section: `IR-G16` (rolling updates with probes), `IR-G17` (progressive delivery for Tier 0-1), and `IR-G18` (graceful shutdown, PDBs). Nothing states the strategy layer: deploy versus release decoupling, rolling vs blue-green vs canary selection, health-gated cutover, version-skew handling, schema-release coordination, or reversal rehearsal. `DA-G19` owns the schema half and `OP-G8` owns the GitOps revert path, but the runtime strategy between them is improvised - teams copy rolling-update configs without deciding cutover, drain, skew, or reversal. (Surveyed gap: zero-downtime appears in the statement volumes only as the IR-G16/17/18 fragments and in advisory Vol 16; observability is covered - Vol 4 §8.3 + §9, Vol 1 §5.2, Vol 9 §5.2 - so this change adds no observability statements.)

## What Changes

- Extend Vol 4 §5.1 (Deployment and Release) with strategy-level statements under the charter's additive rules (next unused IR numbers, verified): 
  - **IR-G40** Deploy and release are distinct events: dark launches and feature flags decouple shipping code from exposing it; flag lifecycle follows SE-P8 ownership discipline.
  - **IR-G41** Every Tier 0-1 service declares its zero-downtime strategy (rolling, blue-green, canary) with the platform mechanism named; the strategy states how traffic shifts, how versions coexist, and how cutover reverses, and is recorded in the service's decision record (IR-G19 pattern). `IR-G16`/`IR-G17` stay canonical for the Kubernetes mechanics.
  - **IR-G42** Cutover gates on health, not elapsed time: readiness gating at every traffic shift (IR-G16), pre-declared success criteria, and post-shift verification of the declared critical journeys before old capacity is destroyed.
  - **IR-G43** Version skew is engineered: old and new serve concurrently within a declared skew window - backward-compatible contracts (SE-G16), drained connections and sessions (IR-G18), and shared state readable by both versions; schema steps deploy independently of code steps (DA-G19 canonical).
  - **IR-G44** Reversal is rehearsed, not theoretical: each release names its reversal operation in platform terms and exercises it in staging at release-rehearsal cadence; a reversal that requires state incompatible with the old version is not a reversal, it is a second migration (DA-G19 discipline). `OP-G8` stays canonical for the GitOps revert-and-reconcile mechanism.
  - **IR-A15 - Deploy-night heroics**, **IR-A16 - The schema-coupled release**.
  - **IR-C15, IR-C16** added to the §10 agent adherence checklist.
- Additive touches: §1 scope sentence names zero-downtime release strategies; §11 constants sentence gains health-gated cutover; no existing statement or section is renumbered or reworded.
- Charter (Vol 0) map-only additive: §2.1's Volume 4 entry names zero-downtime release strategies and - for map accuracy, since §9 already exists - observability and telemetry. §7.1 loading map unchanged ("deployment, infrastructure, or environment changes load Vol 4" already routes).
- Library spec: no delta. No library-spec requirement enumerates Vol 4's subject coverage (unlike Vol 12's bespoke requirement); the change lives within the existing "Series evolves additively" and "Volumes are self-contained and cross-referenced" requirements.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

None (rationale above).

## Impact

- **Files edited:** `src/vol-4-infrastructure-runtime.md` (new §5.1 statements, §1 scope, §10 checklist, §11 constants), `src/vol-0-charter.md` (§2.1 Volume 4 entry only).
- **Not edited:** companion volumes `src/vol-13`–`vol-16` (byte-fidelity constraint); Vol 5 (`DA-G19` already canonical; cited, not restated); Vol 9 (`OP-G8` already canonical; cited, not restated).
- **Compatibility:** additive per charter §3.4 - new identifiers only (`IR-G40`–`IR-G44`, `IR-A15`–`IR-A16`, `IR-C15`–`IR-C16`), no identifier changes meaning, no **BREAKING** changes.
- **Consumers:** agents loading Vol 4 for deployment, infrastructure, or environment work (charter §7.1); services declaring release strategies; future changes citing the new statements.

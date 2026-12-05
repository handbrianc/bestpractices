# Design: Add embedded and edge hardware practice volume

## Context

The request covers four platform families: ESP32, Raspberry Pi Pico series, all Raspberry Pi SBCs, and Arduino boards. The charter (Vol 0) constrains how named hardware enters the series: technology-agnostic statements (§1.1), named technology as representative instances in clearly marked extension sections (§1.1, §3.4), stable identifiers and numbers (§2.3, §2.1), and additive evolution through OpenSpec proposals (§3.4).

## Decisions

### D1 — One volume, not two or four (ratified by user 2026-12-05)

Four platform volumes would violate charter §1.1 (vendor-endorsement posture, fragmented identifier scheme). Two volumes (MCU firmware vs SBC edge Linux) split the shared device disciplines — selection, security, provisioning, OTA, fleet ops, HIL testing — across files that must cross-reference each other. One volume keeps the shared disciplines stated once and matches the series' breadth-per-volume norm (Vol 4 covers IaC through telemetry in 237 lines). Volume 21 therefore carries two device-class sections (MCU-class, SBC-class) plus shared sections, and the four platform families live in extension notes.

### D2 — New `HW` domain code

No existing domain owns devices: `IR` owns hosted runtime/cloud infrastructure, `SE` owns software foundations, `OP` owns delivery/operations of services. Device hardware is a distinct discipline with its own failure classes (flash wear, brownout, bricking, RF). A new domain code `HW` (hardware practice) follows §2.3's format and takes unused numbers from 1. Cross-domain guidance is cited, not restated: secrets → CH-G3/SC; dependency governance → DS; fleet rollout staging → IR-G17 spirit; backup/restore → IR-G38; bounded autonomy → CH-G7; supply chain → Vol 2.

### D3 — Statement allocation (draft; final numbers verified against the corpus at apply time)

- Principles (~4): platform selection from workload requirements (P1), measured resource/power budgets (P2), devices are a fleet from day one (P3), firmware is a versioned reproducible artifact (P4).
- Guardrails (~25): errata/revision awareness; hardware supply-chain and EOL discipline; pinned toolchain/SDK; stack/heap sizing from measurement; ISR discipline; bus/peripheral ownership; watchdog on every deployed image; brown-out detection; fault handling that records and resets; flash-wear discipline; image-based provisioning; configuration as data; boot-media wear management; power/thermal discipline; least-privilege device services; per-device identity/keys; maintenance-interface control; secure boot proportional to threat tier; A/B rollback-capable OTA; fleet telemetry; staged rollout bounds; HIL testing; board-revision matrix coverage.
- Anti-patterns (~4): demo-board architecture in production; flash-at-100% budgets; shared fleet-wide credentials; update without recovery path.
- Checklist (~10) mirroring the guardrails.

### D4 — Extension notes carry no identifiers

Per charter §3.4's extension-note rule: the four platform notes (ESP32, Pico, Arduino, Raspberry Pi SBC) record durable platform facts (partition schemes, secure-boot models, provisioning tooling, boot chains) as of 2026-12 with first-party sources, illustrate which statements they instantiate, and introduce no `{HW}-*` identifiers. Platform specifics that expire (exact toolchain versions) are dated, not pinned as normative.

### D5 — Where platform guidance that is really software guidance lives

Device software topics the existing volumes already own are pointed to, not restated: firmware as dependency-governed artifact → Vol 2; secrets and key management → Vol 3; telemetry schema discipline → Vol 4 §9; test strategy → Vol 10; agent adherence protocol → Vol 0. Only the device-specific delta is stated in Vol 21.

## Risks / Trade-offs

- **Statement volumes after companion volumes** (Vol 21 follows 16-20): accepted — numbers are stable from the 2026-12 reorganization and new volumes append; the number-line scenario stays truthful (no companion sits between statement blocks; the new statement block follows the companion block by maintainer decision).
- **Platform notes age**: accepted — notes are dated extension notes per §3.4, refreshable without touching core statements.
- **Breadth vs depth**: one volume cannot be an ESP-IDF or device-tree manual; it states the durable disciplines and defers procedure to platform docs by design (§1.1 "not a tutorial").

## Migration Plan

Purely additive: create `src/vol-21-embedded-edge-hardware.md`; append charter map/scheme/loading/glossary entries; update `AGENTS.md`; validate; archive the change (spec delta syncs at archive); final `openspec validate --archived`.

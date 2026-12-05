# Proposal: Deepen the embedded and edge hardware treatment

## Why

Vol 21 (added 2026-12-05) carries the durable statements for device work, but at statement-volume compactness: the MCU and SBC sections state the rules with thin grounding, several deep-practice subjects have no owning statement (concurrency-model selection, priority and buffer discipline, safe-state design, persistent-data versioning, provisioning auditability, device attestation, update-package verification, fleet segmentation and incident response, HIL infrastructure, soak testing), the section narrative is leaner than the series' full treatment (the section-narrative requirement covers statement volumes 1-15 and does not yet name Volume 21), and the platform extension notes carry only part of the verified 2026-12 platform facts gathered in the adopting change's research lanes. The maintainer has asked for deep and full treatment of the subject.

## What Changes

- **Deepen `src/vol-21-embedded-edge-hardware.md` additively** (purely added lines and statements):
  - New statements in the `HW` domain taking the next unused numbers (HW-G29-G48, HW-A5): the lab-to-field transition gate and a designed decommissioning path (Section 2); declared firmware release channels and a versioned flash layout (3.1); a declared concurrency model with priority, ISR/DMA-buffer, and error-surfacing discipline (3.3); safe-state design for actuating devices (3.5); schema-versioned persistent data (3.6); repeatable, auditable provisioning with a new anti-pattern (4.1); estate packaging discipline for device software (4.4); fleet-scale credential lifecycle and device attestation (5); end-to-end-signed updates with downgrade protection, fleet segmentation, and a rehearsed fleet incident path (6); owned HIL infrastructure, soak/endurance testing, and field telemetry feeding the test suite (7).
  - Full section-narrative treatment: framing and connective prose per section, grounding passages and worked cases per failure trajectory, a device-class selection table, a power-state budget table, a simulator/HIL division table, an Arduino per-family recovery table, and a watchdog-feeding code sketch.
  - Platform extension notes expanded with the remaining verified 2026-12 facts: ESP-IDF's 30-month support mechanics and the 6.0 breaking-change shape, secure-boot key/revocation mechanics and the flash-encryption lifecycle warnings, the Pico longevity ladder and RP2350 boot/OTP detail, Arduino platform coexistence and per-family recovery, Raspberry Pi EEPROM-update scope (CM4 exclusion), secure-boot provisioning tooling, and power/thermal telemetry specifics.
  - Agent adherence checklist extended (HW-C13-C20) mirroring the new statements.
- **Library spec:** the section-narrative requirement extended from statement volumes 1-15 to include Volume 21; the hardware-volume requirement's minimum scope extended to the deepened subject list.
- **No charter change:** volume number, name, and the `HW` domain code are unchanged; no existing identifier changes meaning; no file outside Vol 21 and the library spec is touched.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `best-practices-library`: *Statement volumes carry section narrative* — the narrative duty extends from statement volumes 1-15 to include Volume 21 (the exemption list becomes volumes 0 and 16-20).
- `best-practices-library`: *Embedded and edge hardware volume is chartered and present* — the minimum-scope list gains the deep-practice subjects the new statements own.

## Impact

- **Files added:** none.
- **Files edited:** `src/vol-21-embedded-edge-hardware.md` (additive only: new statements, new narrative, expanded extension notes, extended checklist), `openspec/specs/best-practices-library/spec.md` (delta applied at archive).
- **Not edited:** charter (Vol 0), `AGENTS.md`, `README.md`, volumes 0-20, companion volumes — no identifier is added to, changed in, or deprecated in any existing domain.
- **Compatibility:** additive per charter §3.4 — new statements take the next unused `HW` numbers (G29-G48, A5) as verified against the corpus at apply time; no existing line of Vol 21 is modified; MINOR evolution; no **BREAKING** changes.
- **Evidence base:** the two research digests of the adopting change (ESP32 + Pico; Arduino + Raspberry Pi SBC, first-party verified 2026-12-05) supply the extension-note facts; the new statements are technology-agnostic durable engineering knowledge needing no new web research.
- **Explicit limit:** the volume stays technology-agnostic — platform depth lives in the dated extension notes; no per-vendor normative statements; the narrative follows the section-narrative requirement's rules (no new identifiers from narrative, guidance owned elsewhere is cited not restated).

# Design: Deepen the embedded and edge hardware treatment

## Context

Vol 21 is one month old, structurally ratified (one volume, `HW` domain), and carries 36 statements with lean narrative. The maintainer asked for deep and full treatment. The series has two mechanisms for depth: the section-narrative treatment (the library spec's narrative requirement, exercised across volumes 0-15 in the 2026-12 punch-up changes) and gap-closing owning statements (the additive-evolution rules). The adopting change's two research digests hold more verified platform facts than the extension notes used.

## Decisions

### D1 — Deepen in place; no deep-dive volumes

The AI deep-dives (13-15) exist because Vol 7 could not carry five disciplines in one volume. Vol 21 deepened to full narrative treatment (~620 lines) can carry its two device classes and shared disciplines; splitting into deep-dive volumes would re-create the shared-context split the one-volume decision (adopting change, D1) avoided. Structure stands.

### D2 — Statement allocation (all additive, next unused numbers verified at apply)

- **Section 2:** HW-G29 (lab-to-field gate), HW-G30 (decommissioning path); grounding via a device-class selection table.
- **Section 3.1:** HW-G31 (declared release channels), HW-G32 (versioned flash layout); connective prose on the SDK upgrade calendar.
- **Section 3.2:** grounding passage (headroom arithmetic; fragmentation-over-days case) — no new statement.
- **Section 3.3:** HW-G33 (declared concurrency model), HW-G34 (priorities from deadline analysis), HW-G35 (ISR/DMA buffer ownership), HW-G36 (error surfacing); grounding via the stuck-I2C-bus case.
- **Section 3.4:** power-state budget table; wake-transition grounding — no new statement.
- **Section 3.5:** HW-G37 (safe state for actuating devices); watchdog-feeding code sketch contrasting wrong and right.
- **Section 3.6:** HW-G38 (schema-versioned persistent data, DA-G19 (Vol 5) applied).
- **Section 4.1:** HW-G39 (repeatable, auditable, registered provisioning), HW-A5 (hand-flashed snowflake).
- **Section 4.4:** HW-G40 (estate packaging discipline for device software).
- **Section 5:** provisioning-ceremony narrative; HW-G41 (fleet-scale credential lifecycle, SC-G16 (Vol 3) applied), HW-G42 (device attestation, CH-G4/SC-G22 closed at the edge).
- **Section 6:** HW-G43 (end-to-end-signed updates with downgrade protection), HW-G44 (fleet segmentation), HW-G45 (rehearsed fleet incident path, IR-G45 (Vol 4) spirit); bricking worked case showing the statements cooperating.
- **Section 7:** simulator/HIL division table; HW-G46 (owned HIL infrastructure), HW-G47 (soak/endurance testing), HW-G48 (field telemetry feeds the test suite).
- **Checklist:** HW-C13-C20 mirroring the new statements.

### D3 — Extension notes absorb the remaining verified facts

Each §8.x note is enriched in place (bullets rewritten, no structure change): ESP32 gains the support-policy mechanics, secure-boot key/revocation detail, flash-encryption lifecycle warnings (power-cut-during-first-boot brick; NVS not covered), watchdog layering, and SPIFFS limitations; Pico gains the full longevity ladder and RP2350 boot/OTP detail; Arduino gains platform coexistence, library-governance specifics, and a per-family recovery table; Raspberry Pi SBC gains EEPROM-update scope (CM4 exclusion), secure-boot provisioning tooling, and power/thermal telemetry specifics. No new identifiers; facts stay dated 2026-12.

### D4 — Spec delta shape

Two MODIFIED requirements: *Statement volumes carry section narrative* (range extended to Vol 21; exemption list becomes 0 and 16-20) and *Embedded and edge hardware volume is chartered and present* (minimum scope extended to the deepened subject list, plus a scenario pinning that each deepened subject carries an owning statement).

## Risks / Trade-offs

- **Volume size** (~620 lines, largest statement volume): accepted — the subject spans two device classes plus fleet operations; the alternative (deep-dive volumes) was rejected in D1.
- **Narrative length vs density**: the narrative requirement's rules apply (framing before statements, no restatement of other volumes' guidance, purely additive) — grounding passages cite owning identifiers (DA-G19, SC-G16, SC-G22, IR-G45) rather than restating.

## Migration Plan

Purely additive: apply the Vol 21 edits (statements, narrative, notes, checklist), update the two spec requirements via the change delta, validate, archive (delta syncs at archive), final `openspec validate --archived`.

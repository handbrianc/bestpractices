# Tasks

## 1. Volume deepening (`src/vol-21-embedded-edge-hardware.md`, additive only)

- [x] 1.1 Section 2: add the device-class selection table, the transitions narrative, HW-G29 (lab-to-field gate), HW-G30 (decommissioning path), and grounding prose; verify purely added lines
- [x] 1.2 Section 3.1: add HW-G31 (declared release channels) and HW-G32 (versioned flash layout) with connective prose on the SDK upgrade calendar
- [x] 1.3 Section 3.2: add the headroom-arithmetic and fragmentation grounding passage
- [x] 1.4 Section 3.3: add HW-G33 (declared concurrency model), HW-G34 (priorities from deadline analysis), HW-G35 (ISR/DMA buffer ownership), HW-G36 (error surfacing), and the stuck-I2C-bus grounding case
- [x] 1.5 Section 3.4: add the power-state budget table and the wake-transition grounding passage
- [x] 1.6 Section 3.5: add HW-G37 (safe state) and the watchdog-feeding code sketch (wrong vs right)
- [x] 1.7 Section 3.6: add HW-G38 (schema-versioned persistent data) citing DA-G19 (Vol 5), with connective prose
- [x] 1.8 Section 4.1: add HW-G39 (repeatable, auditable, registered provisioning) and HW-A5 (hand-flashed snowflake)
- [x] 1.9 Section 4.4: add HW-G40 (estate packaging discipline for device software)
- [x] 1.10 Section 5: add the provisioning-ceremony narrative, HW-G41 (fleet-scale credential lifecycle, SC-G16 (Vol 3) applied), and HW-G42 (device attestation)
- [x] 1.11 Section 6: add HW-G43 (signed updates with downgrade protection), HW-G44 (fleet segmentation), HW-G45 (rehearsed fleet incident path, IR-G45 (Vol 4) spirit), and the bricking worked case
- [x] 1.12 Section 7: add the simulator/HIL division table, HW-G46 (owned HIL infrastructure), HW-G47 (soak/endurance testing), and HW-G48 (field telemetry feeds the test suite)
- [x] 1.13 Section 8: enrich the four platform extension notes in place with the remaining verified facts (ESP-IDF support policy mechanics, secure-boot/flash-encryption lifecycle detail, Pico longevity ladder and RP2350 boot/OTP, Arduino platform coexistence and per-family recovery table, Raspberry Pi EEPROM-update scope and secure-boot tooling, power/thermal telemetry specifics); no new identifiers, facts stay dated 2026-12
- [x] 1.14 Section 9: extend the checklist with HW-C13-C20 mirroring the new statements; verify identifier references resolve

## 2. Library spec delta (`specs/best-practices-library/spec.md` in the change)

- [x] 2.1 MODIFIED *Statement volumes carry section narrative*: narrative duty extended to Volume 21; exemption list becomes volumes 0 and 16-20; scenarios updated to match
- [x] 2.2 MODIFIED *Embedded and edge hardware volume is chartered and present*: minimum scope extended to the deepened subject list; new scenario pinning that each deepened subject carries an owning numbered statement

## 3. Final verification

- [x] 3.1 Additive-only check: `git diff` of Vol 21 shows zero deleted or modified lines relative to the prior revision; no new identifiers outside `HW` G29-G48/A5/C13-C20
- [x] 3.2 Citation sweep: every `{Domain}-{Class}{Number}` identifier cited in Vol 21 resolves to its owning volume with matching meaning (including DA-G19, SC-G16, SC-G22, IR-G45); internal section references resolve
- [x] 3.3 Run `openspec validate --all`; archive the change (delta syncs); run `openspec validate --archived`; mark tasks complete
- [x] 3.4 Commit with the archive

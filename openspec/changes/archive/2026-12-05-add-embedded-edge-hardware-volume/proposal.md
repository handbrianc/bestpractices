# Proposal: Add embedded and edge hardware practice volume

## Why

The series governs hosted estates end to end — Vol 4 (infrastructure and runtime), Vol 9 (delivery and operations), Vol 3 (security) — but it has no volume for devices at the physical edge: microcontroller-class devices (ESP32, Raspberry Pi Pico, Arduino boards) and single-board Linux computers (the Raspberry Pi SBC family). Every cross-cutting charter principle applies to devices (least privilege, bounded autonomy, reversibility, secrets, observability), and several volume guardrails plainly extend to them (CH-G3 secrets, CH-G7 bounded loops, IR-G38-class backup discipline, Vol 2 dependency governance), yet the device-specific disciplines — flash and RAM budgets, watchdog and brown-out recovery, flash-wear management, secure boot, A/B over-the-air updates, headless provisioning, hardware-in-the-loop testing — are owned by no statement anywhere. An agent mapping a firmware task at charter §7.1 finds no row to load, and a review of device work has no statement to check against.

## What Changes

- Add **`src/vol-21-embedded-edge-hardware.md`** as a new **normative statement volume** (appended to the series as Volume 21 per charter §3.4) governing embedded and edge hardware practice:
  - Device selection and lifecycle discipline: platform chosen from workload requirements, errata and revision awareness, hardware supply-chain and end-of-life discipline.
  - Microcontroller-class firmware engineering: pinned reproducible toolchains and vendor SDK governance, measured resource budgets (flash/RAM/stack/heap), interrupt and driver discipline, power budgets, watchdog/brown-out/fault recovery, persistent-storage wear discipline.
  - Single-board-computer edge-Linux engineering: image-based provisioning, configuration as data (boot config and device-tree overlays versioned), boot-media wear management, power and thermal discipline, least-privilege device services.
  - Device security and provisioning: per-device identity and keys, maintenance-interface control (debug ports, serial consoles), secure boot and signed firmware proportional to the device's threat tier.
  - Over-the-air update and fleet operations: A/B rollback-capable updates, fleet telemetry with store-and-forward for intermittent links, staged rollout with declared bounds.
  - Hardware-in-the-loop testing and device observability.
  - **Platform extension notes** (per charter §3.4's extension-note rule, no new identifiers) naming **ESP32** (family, ESP-IDF, secure boot v2/flash encryption, OTA partition scheme, NVS), **Raspberry Pi Pico** (RP2040/RP2350, PIO, BOOTSEL/picotool, SDK), **Arduino** (cores and board packages, library governance, bootloader recovery), and the **Raspberry Pi SBC family** (Imager provisioning, config.txt/device-tree overlays, EEPROM boot order, secure boot, HAT auto-config, power/thermal telemetry) as representative instances.
- **Charter (Vol 0) additive (MINOR evolution per §3.4):** §2.1 volume map names Volume 21 and the class-block sentence gains the appended hardware-practice block; §2.3 adds the **`HW`** domain code (hardware practice — embedded devices, microcontrollers, single-board computers); §7.1 loading map adds rows for microcontroller/firmware/embedded-device work and single-board/edge-Linux/device-fleet work; §8 glossary gains the device terms the volume relies on (MCU, SBC, GPIO, HAT, device-tree overlay, OTA, A/B update, secure boot, brownout).
- **`AGENTS.md`:** series description extended to twenty-two volumes and the agent loading list gains the matching Vol 21 row.
- **Library spec:** series requirement extended twenty-one volumes (0-20) → twenty-two (0-21); one new requirement charters the hardware volume, its scope, the HW domain, and the extension-note boundary.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `best-practices-library`: *Volume series present under src* — the series extends from twenty-one volumes (0-20) to twenty-two (0-21): volumes 0-15 remain normative statement volumes, 16-20 remain companion volumes, and volume 21 is a normative statement volume appended after the companion block (2026-12) per the charter's stable-numbering rule; the complete-series scenario enumerates the new volume.
- `best-practices-library`: new requirement *Embedded and edge hardware volume is chartered and present* — pins the file, its minimum scope, the `HW` domain code, the charter-map references, and that platform-specific guidance lives in extension notes without new statement identifiers.

## Impact

- **Files added:** `src/vol-21-embedded-edge-hardware.md`.
- **Files edited:** `src/vol-00-charter.md` (§2.1 volume map, §2.3 domain codes, §7.1 loading map, §8 glossary — additive only), `AGENTS.md` (series description, loading list), `openspec/specs/best-practices-library/spec.md` (delta applied at archive).
- **Not edited:** statement volumes 1-15 (no pointers required — Vol 21 cites them; they do not cite Vol 21), companion volumes 16-20 (byte-fidelity constraint), no identifier is added, changed, or deprecated in any existing domain.
- **Compatibility:** additive per charter §3.4 — new statements take unused numbers in the new `HW` domain starting at 1; no existing identifier changes meaning; no **BREAKING** changes.
- **Consumers:** agents mapping tasks at charter §7.1 load Vol 21 for microcontroller/firmware/embedded-device and single-board/edge-Linux/device-fleet work; reviewers of device changes check the volume's guardrails and checklist; the platform extension notes ground the durable statements in the four named platform families the request covers.
- **Evidence base:** two web-verified research lanes (2026-12): ESP32 family + Raspberry Pi Pico/RP2040/RP2350; Arduino ecosystem + Raspberry Pi SBC family. Each platform fact in the extension notes carries its first-party source and date in the volume's provenance notes.
- **Explicit limit:** the volume stays conceptual per charter §1.1 — named platforms are representative instances; substitution of equivalent hardware never violates the principles; no board-specific procedures that expire with the next silicon revision.

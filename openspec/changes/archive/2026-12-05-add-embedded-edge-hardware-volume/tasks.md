# Tasks

## 1. Volume content (`src/vol-21-embedded-edge-hardware.md`)

- [x] 1.1 Write front matter and Section 1 "Scope": what the volume governs (microcontroller-class and single-board-computer-class devices at the physical edge), the technology-agnostic posture with the four named families as representative instances, and the pairs-with list (Vols 1, 2, 3, 4, 9, 10); verify the scope names both device classes
- [x] 1.2 Write Section 2 "Device Selection and Lifecycle" (principle: platform from workload requirements; guardrails: errata/revision awareness, hardware supply-chain and EOL discipline; anti-pattern: demo-board architecture in production), with framing narrative
- [x] 1.3 Write Section 3 "Microcontroller-Class Devices" with subsections: firmware build and toolchain governance (pinned reproducible toolchain, SDK/HAL as governed dependencies), resource budgets (flash/RAM/stack/heap measured in operation), concurrency and drivers (ISR discipline, bus ownership, timing sources), power management (measured budgets, sleep/wake), reliability and recovery (watchdog, brown-out, fault handling, recovery path), persistent storage and flash wear — each subsection with framing narrative before statements
- [x] 1.4 Write Section 4 "Single-Board-Computer Class (Edge Linux)" with subsections: image-based provisioning and configuration as data, boot-media wear management, power and thermal discipline, device services under least privilege — each with framing narrative
- [x] 1.5 Write Section 5 "Device Security and Provisioning" (per-device identity and keys, maintenance-interface control, secure boot and signed firmware proportional to threat tier, secrets per CH-G3 cited not restated)
- [x] 1.6 Write Section 6 "Over-the-Air Updates and Fleet Operations" (A/B rollback-capable updates with watchdog-guarded activation, fleet telemetry with store-and-forward, staged rollout with declared bounds per CH-G7)
- [x] 1.7 Write Section 7 "Testing and Observability" (hardware-in-the-loop testing on real boards in CI, board-revision variation matrix, on-device logging/telemetry pointing at Vol 4 §9 for signal discipline)
- [x] 1.8 Write Section 8 "Platform Extension Notes" from the two research lanes: ESP32 family (ESP-IDF, secure boot v2/flash encryption/eFuse lifecycle, OTA partition scheme, NVS), Raspberry Pi Pico (RP2040/RP2350, PIO, BOOTSEL/UF2/picotool, SDK and MicroPython/Arduino cores), Arduino (cores and board packages as governed dependencies, Library Manager versioning, bootloader recovery families), Raspberry Pi SBC family (Imager headless provisioning, config.txt/device-tree overlays, EEPROM boot order, secure boot and encrypted root status, HAT/HAT+ EEPROM auto-config, power/thermal telemetry) — every platform fact carries its first-party source and 2026-12 date, no new `{HW}-*` identifiers
- [x] 1.9 Write Section 9 "Agent Adherence Checklist" (HW-C1..C10 mirroring the guardrails) and Section 10 "Extensibility and Cross-References" (new platforms/cores extend additively; cross-references to Vols 0-4, 9, 10)
- [x] 1.10 Citation sweep: every `{Domain}-{Class}{Number}` identifier cited in Vol 21 resolves to its owning volume with matching meaning (grep-verify each); every internal section reference resolves; statements use Must/Should/May per class per charter §2.4

## 2. Charter wiring (`src/vol-00-charter.md`, additive only)

- [x] 2.1 §2.1: extend the class-block sentence with the hardware-practice volume appended 2026-12 and add the Volume 21 bullet to the volume map after Volume 20; verify series order and companion marking of 16-20 unchanged
- [x] 2.2 §2.3: add `HW` hardware practice to the domain-code list; verify no existing code or number changes
- [x] 2.3 §7.1: add two loading-map rows (microcontroller/firmware/embedded-device work → Vol 21; single-board/edge-Linux/device-fleet work → Vol 21); verify the table renders
- [x] 2.4 §8: append glossary entries (MCU, SBC, GPIO, HAT, device-tree overlay, OTA, A/B update, secure boot, brownout); verify each term is used by Vol 21

## 3. Repository instructions update

- [x] 3.1 `AGENTS.md`: series description twenty-one → twenty-two volumes with Volume 21 named, and the agent loading list gains the Vol 21 row; verify the described layout matches `src/` and the charter

## 4. Final verification

- [x] 4.1 Diff discipline: every edit to existing files is additive (charter, AGENTS.md); `git diff` shows zero modified or deleted lines in volumes 0-20
- [x] 4.2 Run `openspec validate --all`; archive the change (spec delta syncs); run `openspec validate --archived`
- [x] 4.3 Markdown and link check: Vol 21 renders correctly, all cross-volume references resolve to real files and identifiers

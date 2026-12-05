# 1. Scope

This volume governs devices at the physical edge: hardware you can hold, where the software ships as an image, power comes from a battery or a wall adapter you specified, and the failure surface includes solder, RF, and flash wear. It covers two device classes with distinct disciplines: **microcontroller-class (MCU) devices** - single-chip computers running firmware bare-metal or under an RTOS (ESP32, Raspberry Pi Pico, and Arduino boards as representative instances) - and **single-board-computer (SBC) class devices** - complete Linux-class computers on one board (the Raspberry Pi family as the representative instance). It is platform-agnostic: silicon families, boards, SDKs, and operating systems are representative instances of durable patterns, and substitution of equivalent hardware never violates these principles (Vol 0, Section 1.1).

- Pairs with **Vol 1** (firmware is code and inherits the foundations), **Vol 2** (SDKs, board packages, and libraries are dependencies), **Vol 3** (device security controls and key management), **Vol 4** (fleet telemetry signal discipline and the hosted estate devices talk to), **Vol 9** (delivery discipline applied to fleets), **Vol 10** (test strategy).

# 2. Device Selection and Lifecycle

Hardware decisions are the least reversible in the estate. A board designed into a product outlives its silicon's availability, its errata sheet, and sometimes its vendor; a mechanical connector chosen for a prototype ships in ten thousand enclosures. Software mistakes are patches away; hardware mistakes are recalls. The statements here fix the two duties that make hardware decisions survivable - selecting from stated requirements rather than familiarity, and managing the hardware as a supply chain with a lifecycle - and name the anti-pattern that produces most field failures: prototype wiring shipped as product.

- **HW-P1 - Device class and platform are chosen from the workload's stated requirements, not from familiarity.** Compute class (MCU versus SBC), connectivity, power envelope, environmental limits, and certification needs are written down first; the board follows from them (CH-P7 budgeting applied to hardware).
- **HW-G1** Silicon errata and board revision history are read before commitment: stepping-level differences that change behavior (peripheral bugs, timing, memory maps) are recorded where they matter, and the field population's board revisions are known.
- **HW-G2** Every board and module has an owner, a lifecycle status, and a supply plan: a second source or stocked spares sized to the fleet's service life, and end-of-life announcements tracked like vulnerability announcements (CH-G5; DS-G11 (Vol 2) applied to hardware).
- **HW-A1 - Demo-board architecture.** Breadboard wiring, jumper wires, dev-board USB power, and prototype-grade connectors shipped inside production units. Remedy: production hardware is designed and reviewed as an engineering artifact - schematic, BOM, power design, connector retention, enclosure - with the same review rigor as the firmware.

The grounding for **HW-G2** is arithmetic, not caution: a fleet designed around a module the vendor discontinues faces a redesign on the vendor's schedule, not the fleet's. Errata reading (**HW-G1**) has the same shape - a known silicon bug documented in stepping B is discoverable for the cost of an afternoon, and rediscoverable in the field for the cost of an incident.

# 3. Microcontroller-Class Devices

An MCU device is firmware all the way down. There is no general-purpose OS patching independently of the application (an RTOS, where present, ships in the same image), so the image is the device: its bugs, its resource leaks, its recovery behavior. The sections walk the firmware lifecycle in order - build (3.1), budgets (3.2), concurrency (3.3), power (3.4), recovery (3.5), storage (3.6) - because each stage's failure mode is constrained by the previous one: a firmware built unreproducibly cannot be budgeted, and a device without a recovery path cannot accept updates.

## 3.1 Firmware Build and Toolchain

Firmware is cross-compiled against a vendor SDK, which makes the toolchain the firmware's largest dependency and its reproducibility its first property.

- **HW-P2 - Firmware is a versioned, reproducible artifact.** Built from source in CI with a pinned toolchain, SDK, and board definitions; the artifact is built once and promoted, never rebuilt ad hoc on a workstation (DS-G21 (Vol 2); IR-P5 (Vol 4) applied at device scale).
- **HW-G3** The vendor SDK, HAL, and board-support package are governed dependencies: version pinned, adoption tier assigned, review date set (Vol 2). The SDK is the largest dependency a device has; "whatever came with the board's example project" is not a version.

## 3.2 Resource Budgets

The device's resources are physical and final. There is no "add RAM" - there is only the flash and SRAM the silicon shipped with, and the next security fix will need some of it.

- **HW-P3 - Resource and power budgets are measured in operation, not estimated.** Flash and RAM use, stack high-water marks, heap fragmentation, and current draw per operating state are measured on real hardware under worst-case load (CH-P7).
- **HW-G4** Firmware ships with declared headroom: flash and RAM usage at release stay under a declared ceiling (80 percent as the default line); headroom is the budget for the next fix, not waste.
- **HW-G5** Task stack sizes and heap policy are declared and verified with high-water marks under worst-case load; an overflow corrupts adjacent memory silently, which is the expensive kind of failure.
- **HW-A2 - Flash-at-100.** Shipping firmware at or near the flash/RAM ceiling "because it fits today". Remedy: HW-G4's headroom ceiling, enforced in CI from the linker map.

## 3.3 Concurrency and Drivers

Interrupts and shared buses are where firmware correctness dies silently - the failure appears as a rare corruption or a stuck bus, hours or weeks after the code changed.

- **HW-G6** Interrupt service routines are short, bounded, and defer work to task context; state shared with ISR context is declared and protected accordingly; blocking calls, long loops, and logging inside an ISR are defects.
- **HW-G7** Every peripheral, bus, and pin has exactly one owner in code: shared buses (I2C, SPI) are arbitrated through a single driver, and pin assignments live in a pin map reviewed like an API contract (CH-P2 applied to pins - the boundary between firmware and the physical world).
- **HW-G8** One time base, with declared drift tolerance; busy-wait loops are not schedulers, and any delay-based pacing is bounded like any other loop (CH-G7).

## 3.4 Power Management

Power is a designed property, not a battery spec. The budget that matters is measured: what the device draws in each state, what wakes it, and what the radio costs.

- **HW-G9** Battery- and budget-powered devices state a power budget per operating state (active, idle, sleep, wake) measured on hardware; sleep modes are chosen against wake-latency requirements, and wake sources are declared. Radio transmission bursts are budgeted as events - their current draw is spiky, and an undersized supply turns every transmission into a brownout candidate.

## 3.5 Reliability and Recovery

No one is standing next to a deployed device to pull the plug. The device must detect its own failure modes and recover from them, and the recovery must not depend on the thing that failed.

- **HW-G10** Every deployed MCU image runs under the hardware watchdog, fed only after a health check passes - never unconditionally from a timer ISR, which would keep a hung system "alive"; reset reasons are recorded and reported.
- **HW-G11** Brown-out detection is enabled and startup behavior on unstable rails is verified; a device that boots onto a sagging rail corrupts persistent state before it fails visibly.
- **HW-G12** Fault handlers record context - fault type, faulting task, reset reason - to persistent storage and reset deliberately; silent hangs and silent restart loops are defects (CH-A3 at device scale).
- **HW-G13** Every device has a recovery path that does not depend on the failing firmware: hardware bootloader, USB/DFU mode, debug header, or dual-image fallback. Field units are never one bad flash away from trash; this is also the floor OTA updates stand on.

## 3.6 Persistent Storage and Flash Wear

Flash memory wears: every erase cycle consumes a finite budget, and firmware that writes carelessly kills its own storage on a schedule nobody sees until data vanishes.

- **HW-G14** Flash writes carry an erase-cycle budget: writes go through the platform's wear-leveled store (key-value stores and wear-leveled filesystems are the representative mechanisms), high-frequency logging never lands on the primary flash, and measured write rates are checked against the flash's endurance specification.

The recurring failure here is the telemetry loop: a sensor reading or a counter written to flash every second is an erase cycle every few minutes for a small partition, which is the flash's rated life in weeks. The fix is structural - keep volatile state in RAM, persist on change or on cadence, and let the wear-leveled layer spread the wear - which is why the budget is measured (**HW-P3**) rather than assumed.

# 4. Single-Board-Computer Class (Edge Linux)

An SBC is a small server with three differences that change the discipline: you own the power and thermal design, the storage is wear-limited media you chose, and the unit may ship to a site nobody visits twice. Vol 4's disciplines therefore apply - the device is a managed, monitored, patched system - and this section states only the device-specific deltas: provisioning at image level (4.1), wear-limited storage (4.2), power and thermal as first-class design (4.3), and services under least privilege (4.4).

## 4.1 Provisioning and Configuration as Data

- **HW-G15** Devices are provisioned from a versioned OS image plus a declared configuration layer - boot configuration, device-tree overlays, network definition, services - written at flash time; per-device hand configuration is drift (CH-A1, CH-P8 at device scale; the environment-as-parameter-file pattern of IR-G23 (Vol 4) applied to devices).
- **HW-G16** Device identity is bound at provisioning: hostname, device identifier, and credentials or keys are unique per unit and recorded in the device registry; a fleet flashed from the same image with the same defaults is a fleet sharing one credential set (Section 5).

## 4.2 Boot Media and Storage

- **HW-G17** Boot media is treated as wear-limited: write-heavy loads (databases, logs, metrics) land on endurance-rated media or external storage, the root filesystem runs read-only or overlay-backed where the workload allows, and media health is monitored.
- **HW-G18** Device state that matters is backed up on cadence and restore-tested (IR-G38 (Vol 4) applied at device scale); "re-flash and re-provision" is a declared, drilled path, not an archaeology project.

## 4.3 Power and Thermal

- **HW-G19** Power supplies meet the board's specification with margin, under-voltage is monitored and alerted rather than discovered as mystery instability, and thermal design matches the sustained workload; throttling is treated as a signal that the design is exceeded, not a feature to budget around.

## 4.4 Device Services

- **HW-G20** Device services run under least privilege: no default passwords, key-based remote access only, default-deny firewall, services as dedicated users (CH-G5, CH-G10; Vol 3's hardening statements applied at device scale). The device is part of the network's trust model, not a trusted island inside it.

The SBC's temptation is the opposite of the MCU's: because it runs a full OS, everything feels patchable and recoverable - so identity, update, and monitoring get deferred to "after the prototype works". **HW-P4** exists to stop that deferral.

# 5. Device Security and Provisioning

Devices are stolen, lost, and opened with a screwdriver; the threat model includes physical possession of the hardware. The statements divide the duty three ways: identity that is unique per unit (**HW-G21**), maintenance interfaces that do not hand the attacker the keys (**HW-G22**), and boot verification proportional to what the device can do to its operator (**HW-G23**). Key material follows the same rules as every other secret in the estate (CH-G3; SC-G14 (Vol 3)).

- **HW-P4 - Devices are a fleet from day one.** Provisioning, identity, update channel, and telemetry are designed when the first unit ships, not when the fiftieth is in the field; retrofitting identity onto a deployed fleet is the costliest security work there is.
- **HW-G21** Every device carries a unique identity and unique credentials, provisioned at manufacture or onboarding; shared fleet-wide keys turn one device compromise into fleet compromise (SC-G22 (Vol 3) applied to hardware).
- **HW-G22** Production devices lock or control their maintenance interfaces: debug ports (JTAG/SWD), serial consoles, and boot-mode entry are disabled, gated, or physically inaccessible using the platform's mechanism, and the lock-out is tested with the actual field-service procedure - a device that cannot be serviced is its own incident class.
- **HW-G23** Firmware and OS images are signed and boot-verified where the platform supports it, proportional to the device's threat tier (Vol 0, Section 3.2): secure boot anchored in hardware-held keys, with key material in eFuse, secure-element, or TPM-class storage - never in the repository or the shipped image (CH-G3, SC-G14 (Vol 3)).
- **HW-A3 - The fleet-wide credential.** One key or password burned into every unit "for now". Remedy: HW-G21 per-unit provisioning at manufacture; a shared credential is not a provisioning shortcut, it is a fleet-wide single point of failure.

# 6. Over-the-Air Updates and Fleet Operations

OTA is the discipline that turns devices from pets into a managed fleet - and it is the most dangerous operation a device performs: an interrupted update is a bricked unit. Everything in this section is built on HW-G13's recovery path; without it, do not ship OTA.

- **HW-G24** Updates are A/B or rollback-capable: the new image activates only after declaring itself healthy within a watchdog-guarded activation window, a failed or interrupted update reverts to the last good image, and no update path relies solely on in-place mutation of the only bootable image.
- **HW-G25** Fleet rollouts are staged with declared bounds: rings or percentages with soak times, health-based automatic halt, and abort criteria named before the rollout starts (CH-G7; the progressive-delivery discipline of IR-G17 (Vol 4) applied at fleet scale).
- **HW-G26** Devices report fleet health - identity, image version, connectivity, reset and fault counters, power and thermal state - with store-and-forward buffering for intermittent links (CH-P4 at device scale); a device that cannot report is treated as unhealthy, not as quiet. Signal schemas follow Vol 4, Section 9's discipline within the device's bandwidth constraints.
- **HW-A4 - Update without recovery.** Single-slot OTA shipped against a device with no bootloader fallback, first exercised in the field. Remedy: HW-G13's recovery path plus HW-G24's A/B activation, rehearsed on hardware before the first fleet rollout.

# 7. Testing and Observability

Simulation lies about hardware in specific, repeatable ways: power states, bus timing, radio behavior, flash wear, and boot paths behave differently on real silicon. Test strategy is Vol 10's (QA-G2 (Vol 10): the portfolio follows where the system's logic and risk live - for devices, that is the hardware), and this section states only the device deltas.

- **HW-G27** Firmware and device images are tested on real hardware: automated hardware-in-the-loop runs cover the journeys simulation cannot see - peripheral interaction, power states, boot and recovery, and OTA itself - in CI; surfaces verified only in simulation are reported as unverified for those behaviors (CH-G8).
- **HW-G28** The test matrix names the board revisions and peripheral variants in the field and runs against them, or against a declared representative subset with the deltas recorded; a fix verified only on the engineer's desk board is unverified for the fleet.

On-device logging follows Vol 4, Section 9's schema discipline within the device's constraints: bounded buffers, severity levels sampled at source, and persistence that respects the flash-wear budget (HW-G14) - the log firehose (IR-A13 (Vol 4)) is not merely expensive on a device, it is physically destructive to the storage.

# 8. Platform Extension Notes

Per charter Section 3.4, these notes record platform facts as of 2026-12, carry no statement identifiers, and exist to ground the durable statements above in the four platform families the series' readers named. Facts are dated; exact toolchain versions are anchors, not norms, and refresh through the extension-note mechanism without touching core statements.

## 8.1 ESP32 family (Espressif)

The ESP32 family spans the MCU pattern space from cost-optimized Wi-Fi node to Thread border router: the original ESP32 (dual-core Xtensa LX6, Wi-Fi 4 + Bluetooth 4.2/BLE), ESP32-S2 (single-core Xtensa LX7, Wi-Fi only, USB OTG), ESP32-S3 (dual-core Xtensa LX7, Wi-Fi 4 + BLE 5, USB OTG, vector instructions), ESP32-C3 (single-core RISC-V, Wi-Fi 4 + BLE 5 - the classic part's cost-reduced successor), ESP32-C5 (RISC-V, dual-band 2.4/5 GHz Wi-Fi 6 + BLE), ESP32-C6 (RISC-V, Wi-Fi 6 + BLE 5 + IEEE 802.15.4 for Thread/Zigbee), ESP32-C61 (RISC-V, 2.4 GHz Wi-Fi 6 + BLE), ESP32-H2 (RISC-V, BLE + 802.15.4, no Wi-Fi), and ESP32-P4 (high-performance dual-core RISC-V, MIPI camera/display, no on-chip radio - wireless comes from a paired C5/C6 companion over SDIO/SPI). Selection across this range is **HW-P1** in action: the radio standard and compute class decide the variant, not brand familiarity.

- ESP-IDF is the vendor SDK and build system, released under semver with every release supported for 30 months (12 months of service, 18 of maintenance) - upgrade planning is a calendar fact, and the pinned release (**HW-G3**) is chosen against that clock. The Arduino core for ESP32 builds on ESP-IDF (its 4.0 line tracks IDF 6.1.x, a maintenance 3.3 line tracks IDF 5.5.x, as of 2026-12), so an Arduino-idiom ESP32 project inherits the same SDK governance.
- Security model: secure boot v2 verifies the bootloader and application signatures at every boot **and every OTA**, anchoring the SHA-256 digest of the public key in eFuse so no secret key lives on the device; newer targets offer RSA-3072 or ECDSA-P-256 signatures with multi-key revocation. Flash encryption (XTS-AES on current chips) protects flash contents at rest, with the key generated on-device at first boot and held in write-protected eFuse; the development-to-release lifecycle transition burns fuses and disables debug paths - key provisioning is planned at manufacture, not improvised (**HW-G21**, **HW-G23** instantiated). The fine print matters: NVS contents are not covered by flash encryption - secret data in NVS needs the separate NVS-encryption feature.
- OTA: the partition table defines two application slots plus update metadata; the new image boots in a pending-verify state and marks itself valid only after self-checks (`esp_ota_mark_app_valid_cancel_rollback()`), otherwise the bootloader reverts - **HW-G24** instantiated natively, with anti-rollback versions available through eFuse.
- Reliability: layered watchdogs (interrupt, task, and the bootloader's RTC watchdog), reset-reason reporting (`esp_reset_reason()`, with brownout among the causes as a diagnostic hook), and a brown-out detector that resets on supply sag by default instantiate **HW-G10** through **HW-G12**.
- Storage: NVS, the wear-leveled key-value store, is the budgeted write path for configuration and state (**HW-G14**); legacy flash filesystems (SPIFFS-class) carry documented limitations - flat namespace, reduced partition utilization, multi-second collection stalls - and new designs prefer the maintained wear-leveled store.
- Radio transmission draws high transient current; the supply and brown-out design budgets for it (**HW-G9**, **HW-G11**).

Sources: Espressif product pages, chip datasheets, and ESP-IDF documentation including its version-support policy (verified 2026-12).

## 8.2 Raspberry Pi Pico (RP2040 / RP2350)

The Pico family demonstrates that a durable platform can be deliberately small: RP2040 (2021) is a dual Cortex-M0+ with 264 KB SRAM and no internal flash - it executes in place from external QSPI flash; RP2350 (2024) doubles the SRAM to 520 KB and offers dual Cortex-M33 or dual Hazard3 RISC-V cores (selectable) with TrustZone support, shipping in the Pico 2 and wireless Pico 2 W boards. The distinctive hardware idea is **PIO - Programmable I/O**: user-programmed state machines that implement custom and high-speed I/O in hardware (RP2040: 2 blocks, 8 state machines; RP2350: 3 blocks, 12); a PIO program is the hardware embodiment of **HW-G7**'s single-owner rule, documented as the peripheral contract it is.

- Longevity is a published commitment, not a hope: the RP2350 chip is committed to at least January 2045, RP2040 to January 2041, the Pico 2 boards to January 2040, and the Pico W-class boards to January 2036 - the vendor supplies exactly the lifecycle data **HW-G2** asks fleets to manage.
- Boot and recovery: BOOTSEL mode presents the board as a USB mass-storage device accepting a UF2 image, and `picotool` inspects and recovers devices - the recovery path (**HW-G13**) is hardware-backed and hard to brick, which is why Pico fleets tolerate aggressive update experiments.
- SDKs: the C/C++ Pico SDK (2.x line as of 2026-12), mainline MicroPython's rp2 port, the community Arduino-Pico core, and Zephyr board support for both generations; the SDK version is pinned per **HW-G3** whichever idiom the firmware uses.
- Wireless boards (Pico W / Pico 2 W) use a single-band 2.4 GHz Wi-Fi 4 + Bluetooth radio (CYW43439 over SPI); the radio's power behavior belongs in the **HW-G9** budget.
- Security: RP2350 enforces signed boot from mask ROM with the key fingerprint held in OTP, plus hardware TRNG and glitch detectors - **HW-G23**'s boot verification is silicon-supported, and the debug path (SWD, with the official Debug Probe) is the field-service decision **HW-G22** must make.

Sources: Raspberry Pi Ltd datasheets, product briefs, and SDK release notes (verified 2026-12).

## 8.3 Arduino (ecosystem)

Arduino is best treated as a dependency-governance pattern wearing a board family: one IDE and CLI (IDE 2.x and `arduino-cli` are the single toolchain across silicon vendors), a **core per silicon vendor** (avr, samd, mbed, renesas, esp32, rp2040, among others) installed as versioned board packages through Boards Manager, and libraries managed through the Library Manager with semver versions declared in `library.properties` metadata plus per-library dependencies declared with version constraints (`depends=`). Board-package versions coexist side by side on disk, so pinning is structural: a project pins its core version and library set, and "the sketch compiles after an update" is not a pin (**HW-G3**, Vol 2 instantiated at ecosystem scale).

- Board families as of 2026-12: the classic UNO R3 (AVR) remains sold and supported alongside the Renesas-based UNO R4 line, the Nano family (AVR, nRF52840, ESP32, RP2040, and Matter variants), MKR, the Portenta/Giga class, and the Linux-class UNO Q (a Debian-running Qualcomm SoC plus an MCU, managed through Arduino's App Lab rather than the classic flash path) - selection among them is **HW-P1**: form factor, voltage family, connectivity, and device class decide, not habit.
- Voltage families matter: 5 V legacy AVR versus 3.3 V modern boards - mixing them is a level-shifting decision recorded in the pin map (**HW-G7**).
- Bootloader and recovery are per-family facts, each with a first-party recovery story: serial bootloader (optiboot) with ICSP re-flash on AVR-class boards, bootloader re-flash on SAMD, Renesas Flash Programmer recovery on RA4M1 boards (Nano R4), and double-tap reset to recover a hijacked USB port on UNO R4 - the recovery path (**HW-G13**) is identified per family, never assumed.
- The UNO form factor is a de facto hardware interface standard: the UNO R4 deliberately keeps the R3's form factor, pinout, and 5 V operating voltage, so shields survive a silicon-generation change - designing to a form-factor standard is a reversibility decision (CH-P6) worth recording when it constrains the BOM (**HW-G2**).

Sources: Arduino documentation, arduino-cli platform and library specifications, support articles (verified 2026-12).

## 8.4 Raspberry Pi SBC family

The Raspberry Pi family is the representative SBC: Raspberry Pi 5 (BCM2712 with the RP1 I/O controller - a south-bridge pattern that decouples I/O from the SoC and exposes a PCIe connector for NVMe and accelerator attach), Pi 4 (production committed to at least January 2034), Pi 3, Zero 2 W, the Pi 400/500/500+ keyboard computers, and Compute Modules 4/5 for carrier-board designs. The compute-module pattern concentrates **HW-A1**'s lesson: the carrier board is your production hardware design, and the module is a component with a lifecycle (**HW-G2**).

- Provisioning: the Raspberry Pi Imager writes the OS image with declared customization at flash time - hostname, admin user, wireless credentials with regulatory domain, SSH enablement, even secure-boot signing - **HW-G15**'s image-plus-configuration-layer pattern, productized; Network Install lets recent boards fetch the Imager themselves, provisioning without a second computer.
- OS releases re-flash rather than upgrade in place: the current Raspberry Pi OS is Trixie (Debian 13, released 2025-10), and the official migration guidance is to flash a clean image rather than major-upgrade a running system - **HW-G15**'s posture applied to OS versions.
- Configuration as data: `config.txt` and device-tree overlays declare hardware behavior, and HAT/HAT+ boards declare themselves through an ID EEPROM the bootloader reads at boot, applying the GPIO map and merging the device-tree overlay - hardware-described hardware, exactly CH-P8's posture.
- Boot chain: ROM hands off to an EEPROM bootloader whose boot order (SD, network, USB, NVMe) is configurable; `rpi-eeprom` firmware updates are a fleet-patching channel distinct from OS updates, and capability varies per module - automatic EEPROM updates cover the flagship line and CM5, while CM4 requires a manual `rpiboot` path (**HW-G24**'s rollout discipline applies per channel, and **HW-G2**'s lifecycle awareness includes the update path itself).
- Power and thermal: Pi 5 negotiates USB-PD (the official 5 V/5 A supply also unlocks higher downstream USB current), Pi 5 Ethernet is PoE+ (a HAT is required to draw it), and under-voltage/throttling state is queryable telemetry (`vcgencmd get_throttled`) with soft throttle at 80 °C and hard limit at 85 °C - the monitoring hook **HW-G19** requires.
- Storage: the vendor names SD-card quality as critical to the experience; the read-only root pattern is first-party (an Overlay FS mode in raspi-config mounts the real root read-only behind a tmpfs upper layer), endurance-class media selection is community-validated practice rather than vendor guidance, and OTP memory rows provide industrial identity programming - the hooks for **HW-G17** and **HW-G21**.
- Secure boot and encrypted root filesystems are supported on the EEPROM-bootloader generation (Pi 4/5, CM4/5, keyboard computers) with first-party provisioning tooling (the Secure Boot Provisioner and Imager's signing integration) - **HW-G23**'s proportional secure boot, available without exotic tooling on this family.

Sources: Raspberry Pi Ltd product pages, documentation, and release announcements (verified 2026-12).

# 9. Agent Adherence Checklist

- [ ] HW-C1 Device class and platform chosen from stated workload requirements; selection rationale recorded (HW-P1, HW-G1).
- [ ] HW-C2 Boards and modules carry an owner, lifecycle status, and supply/spares plan; EOL announcements tracked (HW-G2).
- [ ] HW-C3 Toolchain, SDK, and board packages pinned; firmware built in CI and promoted as an artifact (HW-P2, HW-G3).
- [ ] HW-C4 Flash/RAM/stack/heap budgets measured with declared headroom; high-water verified under worst-case load (HW-P3, HW-G4, HW-G5).
- [ ] HW-C5 ISRs short and bounded; buses, pins, and peripherals have single owners recorded in a pin map (HW-G6, HW-G7).
- [ ] HW-C6 Power budget per state measured; watchdog, brown-out detection, fault recording, and reset-reason reporting enabled (HW-G9-G12).
- [ ] HW-C7 A recovery path exists that does not depend on the failing firmware; flash writes go through wear-leveled storage with a measured erase budget (HW-G13, HW-G14).
- [ ] HW-C8 Devices provisioned from versioned image plus declared configuration layer; identity bound at provisioning (HW-G15, HW-G16).
- [ ] HW-C9 Boot media wear managed; power/thermal monitored; device services least-privilege (HW-G17-G20).
- [ ] HW-C10 Unique per-device credentials; maintenance interfaces controlled; boot verification proportional to tier (HW-G21-G23).
- [ ] HW-C11 Updates A/B with watchdog-guarded activation; fleet rollout staged with declared bounds; fleet health telemetry with store-and-forward (HW-G24-G26).
- [ ] HW-C12 Hardware-in-the-loop tests run in CI against the declared board-revision matrix (HW-G27, HW-G28).

# 10. Extensibility and Cross-References

- New silicon families, radio standards, and device classes extend Sections 3-6 additively: the constants are budgets measured in operation, bounded concurrency, self-recovery with a recovery path, wear discipline, per-unit identity, A/B updates, and hardware-verified testing.
- Platform extension notes (Section 8) extend per the charter's extension-note rule (Vol 0, Section 3.4): emergent platform capabilities are recorded there without altering core statements; a platform behavior that graduates to durable guidance enters as a statement with the next unused `HW` number.
- **Cross-references:** firmware as software craft - Vol 1; SDK, board-package, and library governance - Vol 2; device security controls and key management - Vol 3; fleet telemetry schema, alerting, and the hosted estate - Vol 4; staged rollout and delivery discipline - Vol 9; test strategy and quality gates - Vol 10; precedence, tiers, and exceptions - Vol 0.

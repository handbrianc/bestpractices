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

The selection decision itself is a table, not a vibes call - the factors that actually move a device between the classes:

| Factor | Points toward MCU-class | Points toward SBC-class |
| --- | --- | --- |
| Runtime | One job, bare firmware or RTOS, no general-purpose userspace | Linux userspace, containers, a full software stack |
| Connectivity | Fixed radio set chosen at design time | Full network stack; protocols that change in service |
| Power | Battery or harvested energy; sleeps between duties | Mains or PoE; watts, not microamps |
| Certification | Carried by the radio module | Computer-class certification; enclosure-level work |
| Lifecycle | Silicon longevity commitments; firmware is the product | OS image pipeline; the board is replaceable compute |

A second lifecycle discipline closes the section: the transitions. Moving from bench to field is where prototype assumptions ship silently - USB power instead of the production supply, a debugger always attached, the RF conditions of a lab bench. Retiring devices is where data and credentials outlive the hardware that held them. Both transitions get owning statements:

- **HW-G29** The lab-to-field transition is a gate, not a copy step: the first field unit ships only after production firmware, production provisioning, production power and enclosure, and the recovery path (HW-G13) have each been exercised the way the field will exercise them - not on the bench configuration that developed them.
- **HW-G30** Decommissioning is a designed path: retiring a device wipes its persistent storage (flash, NVS-class stores, eMMC), revokes its credentials in the estate, and disposes of the hardware per its data class (CH-G9, CH-P6); a fleet's retirement plan exists before the first unit is deployed, not when the lease ends.

The gate exists because bench assumptions are invisible from the inside: a device that has always had a debugger attached has never once run its locked-maintenance boot path (HW-G22), so the first execution of that path happens in front of a customer. The decommissioning statement exists because devices are the estate's most forgettable data holders - a retired unit in a drawer or on a secondary market carries its credentials and its data until someone else finds them.

# 3. Microcontroller-Class Devices

An MCU device is firmware all the way down. There is no general-purpose OS patching independently of the application (an RTOS, where present, ships in the same image), so the image is the device: its bugs, its resource leaks, its recovery behavior. The sections walk the firmware lifecycle in order - build (3.1), budgets (3.2), concurrency (3.3), power (3.4), recovery (3.5), storage (3.6) - because each stage's failure mode is constrained by the previous one: a firmware built unreproducibly cannot be budgeted, and a device without a recovery path cannot accept updates.

## 3.1 Firmware Build and Toolchain

Firmware is cross-compiled against a vendor SDK, which makes the toolchain the firmware's largest dependency and its reproducibility its first property.

- **HW-P2 - Firmware is a versioned, reproducible artifact.** Built from source in CI with a pinned toolchain, SDK, and board definitions; the artifact is built once and promoted, never rebuilt ad hoc on a workstation (DS-G21 (Vol 2); IR-P5 (Vol 4) applied at device scale).
- **HW-G3** The vendor SDK, HAL, and board-support package are governed dependencies: version pinned, adoption tier assigned, review date set (Vol 2). The SDK is the largest dependency a device has; "whatever came with the board's example project" is not a version.

The build discipline extends past the toolchain to what firmware ships with and how it reaches devices. Two artifacts are versioned beside the image: the flash layout and the channel.

- **HW-G31** Firmware moves through declared release channels (development, beta, and stable as the representative shape): each channel is a named artifact lineage with promotion criteria, and a device's channel is recorded and queryable - "which firmware runs where" is a registry query, not an archaeology project.
- **HW-G32** The flash layout is a versioned artifact: partition tables, bootloader configuration, and reserved regions are reviewed and changed in the repository like code (CH-P8) - an image that does not fit its partition is a build failure, and a layout change without migration planning is a bricking event.

The SDK upgrade is a scheduled event, not a side effect of a feature branch: the vendor's support clock (Section 8.1 records ESP-IDF's 30-month-per-release policy as the representative case) decides when the pinned SDK must move, the move gets its own reviewed change, and the board-revision matrix (HW-G28) is re-run against it. The linker map enforces the budgets at this stage: CI reads flash and RAM usage from the map and fails the build at the declared ceiling (HW-G4), which turns "does it still fit" from a release-day surprise into a red build.

## 3.2 Resource Budgets

The device's resources are physical and final. There is no "add RAM" - there is only the flash and SRAM the silicon shipped with, and the next security fix will need some of it.

- **HW-P3 - Resource and power budgets are measured in operation, not estimated.** Flash and RAM use, stack high-water marks, heap fragmentation, and current draw per operating state are measured on real hardware under worst-case load (CH-P7).
- **HW-G4** Firmware ships with declared headroom: flash and RAM usage at release stay under a declared ceiling (80 percent as the default line); headroom is the budget for the next fix, not waste.
- **HW-G5** Task stack sizes and heap policy are declared and verified with high-water marks under worst-case load; an overflow corrupts adjacent memory silently, which is the expensive kind of failure.
- **HW-A2 - Flash-at-100.** Shipping firmware at or near the flash/RAM ceiling "because it fits today". Remedy: HW-G4's headroom ceiling, enforced in CI from the linker map.

The arithmetic behind the headroom ceiling is worth spelling out. Flash consumed to 95 percent at release leaves 5 percent for the security fix that arrives carrying no features; when that fix costs 8 percent, the choice collapses into shipping without the fix or redesigning the partition table under incident pressure - and HW-G32 exists precisely so that redesign has a versioned starting point. RAM is less forgiving: heap fragmentation grows over days, not minutes, so a device that passes a one-hour bench test can still fail on day thirty in the field. That is why the budget is measured under worst-case, long-duration load (HW-P3) and why Section 7's soak discipline exists.

## 3.3 Concurrency and Drivers

Interrupts and shared buses are where firmware correctness dies silently - the failure appears as a rare corruption or a stuck bus, hours or weeks after the code changed.

- **HW-G6** Interrupt service routines are short, bounded, and defer work to task context; state shared with ISR context is declared and protected accordingly; blocking calls, long loops, and logging inside an ISR are defects.
- **HW-G7** Every peripheral, bus, and pin has exactly one owner in code: shared buses (I2C, SPI) are arbitrated through a single driver, and pin assignments live in a pin map reviewed like an API contract (CH-P2 applied to pins - the boundary between firmware and the physical world).
- **HW-G8** One time base, with declared drift tolerance; busy-wait loops are not schedulers, and any delay-based pacing is bounded like any other loop (CH-G7).

Beneath these statements sits a decision they all presume: which concurrency model the firmware runs at all.

- **HW-G33** The concurrency model is chosen and declared: bare-metal superloop, event-driven, or RTOS tasks (a kernel such as FreeRTOS as the representative instance) - each carries its own scheduling, priority, and blocking rules, and they are written down; mixing models ad hoc, or an RTOS adopted silently inside a superloop codebase, is the defect.
- **HW-G34** Task priorities are assigned from deadline analysis, not convenience: periods and deadlines order the priorities (rate-monotonic reasoning as the default), shared locks use priority inheritance where the kernel offers it, and no high-priority task busy-waits on a lower one (CH-G7 applied to CPU time).
- **HW-G35** Buffers shared with ISR or DMA context have a single owner, a size derived from worst-case input, and declared handoff semantics - double buffering where a peripheral streams; a buffer sized for the happy path is an overflow on the first chatty sensor.
- **HW-G36** Errors are surfaced and acted on: driver and peripheral calls are checked, failures increment fault counters the recovery machinery consumes (HW-G10, HW-G12), and a device that keeps operating from a corrupted state is a worse outcome than a deliberate reset (CH-A3).

The stuck-bus case shows why the ownership discipline pays. An I2C bus shared by three drivers, each issuing transactions when it pleases, fails as a bus lockup that looks like a peripheral fault: one device holds the data line low, every transaction times out, and the recovery - a clock-out sequence or a bus reset - is a driver-level policy nobody wrote. Under HW-G7's single owner, the arbitration, the timeout policy, and the recovery live in one place and are tested once.

## 3.4 Power Management

Power is a designed property, not a battery spec. The budget that matters is measured: what the device draws in each state, what wakes it, and what the radio costs.

- **HW-G9** Battery- and budget-powered devices state a power budget per operating state (active, idle, sleep, wake) measured on hardware; sleep modes are chosen against wake-latency requirements, and wake sources are declared. Radio transmission bursts are budgeted as events - their current draw is spiky, and an undersized supply turns every transmission into a brownout candidate.

The budget lives in a table per device - the states, the current draw measured in each, and the design question each state answers:

| State | What it costs | The design question |
| --- | --- | --- |
| Active | CPU at clock, radio transmitting | What bursts, and what does the supply see during the burst? |
| Idle / listen | Radio RX or duty-cycled listening | Can the radio sleep between windows? |
| Deep sleep | RTC and wake sources only | What wakes us, and how fast must we be back? |
| Wake transition | Reconnection, re-association, sensor warm-up | Is the wake cost budgeted - or does it erase the sleep saving? |

The last row is where power designs fail: wake transitions (network handshakes, sensor warm-up, the flash writes that persist state) can cost more than the sleep that preceded them, so the budget that matters is the average over a whole duty cycle, measured (HW-P3), not the datasheet's best-case sleep number.

## 3.5 Reliability and Recovery

No one is standing next to a deployed device to pull the plug. The device must detect its own failure modes and recover from them, and the recovery must not depend on the thing that failed.

- **HW-G10** Every deployed MCU image runs under the hardware watchdog, fed only after a health check passes - never unconditionally from a timer ISR, which would keep a hung system "alive"; reset reasons are recorded and reported.
- **HW-G11** Brown-out detection is enabled and startup behavior on unstable rails is verified; a device that boots onto a sagging rail corrupts persistent state before it fails visibly.
- **HW-G12** Fault handlers record context - fault type, faulting task, reset reason - to persistent storage and reset deliberately; silent hangs and silent restart loops are defects (CH-A3 at device scale).
- **HW-G13** Every device has a recovery path that does not depend on the failing firmware: hardware bootloader, USB/DFU mode, debug header, or dual-image fallback. Field units are never one bad flash away from trash; this is also the floor OTA updates stand on.

One recovery property deserves its own statement, because it protects the physical world and not just the device:

- **HW-G37** Every actuating device declares its safe state and the path to it: on fault or reset, outputs move to known-safe levels before or during recovery, and degraded operation is chosen only where the safe state permits it (Vol 0, Section 3.1 ladder); a device that cannot state what "safe" means for its outputs must not actuate.

The watchdog discipline reduces to the difference between two feeders:

```c
/* Wrong: fed from a timer, hung or not. */
void timer_isr(void) { watchdog_feed(); }

/* Right: fed only after the health check passes. */
void main_loop(void) {
    if (health_check_ok()) {
        watchdog_feed();
    } else {
        record_fault_context();   /* HW-G12: context before the reset */
        enter_safe_state();       /* HW-G37: outputs to known-safe levels */
        /* let the watchdog expire and reset us */
    }
}
```

The timer-fed watchdog keeps a hung system alive forever; the health-gated one turns a hang into a recorded, safe reset. The same shape appears at fleet scale: HW-G24's activation window is this pattern applied to updates.

## 3.6 Persistent Storage and Flash Wear

Flash memory wears: every erase cycle consumes a finite budget, and firmware that writes carelessly kills its own storage on a schedule nobody sees until data vanishes.

- **HW-G14** Flash writes carry an erase-cycle budget: writes go through the platform's wear-leveled store (key-value stores and wear-leveled filesystems are the representative mechanisms), high-frequency logging never lands on the primary flash, and measured write rates are checked against the flash's endurance specification.

The recurring failure here is the telemetry loop: a sensor reading or a counter written to flash every second is an erase cycle every few minutes for a small partition, which is the flash's rated life in weeks. The fix is structural - keep volatile state in RAM, persist on change or on cadence, and let the wear-leveled layer spread the wear - which is why the budget is measured (**HW-P3**) rather than assumed.

One more property of device data deserves a statement, because flash outlives firmware versions:

- **HW-G38** Persistent data carries a schema version: configuration and state records declare their format version, migrations are declared alongside it, and firmware reading older state handles it explicitly (DA-G19 (Vol 5) applied at device scale) - a flash layout outlives many firmware versions, and the data inside it outlives the code that wrote it.

This is the discipline most often skipped in firmware because "it's just a struct" - until a device upgraded from the previous firmware reads the new bytes into the old layout and acts on garbage. The version field costs two bytes; the misread costs a recall.

# 4. Single-Board-Computer Class (Edge Linux)

An SBC is a small server with three differences that change the discipline: you own the power and thermal design, the storage is wear-limited media you chose, and the unit may ship to a site nobody visits twice. Vol 4's disciplines therefore apply - the device is a managed, monitored, patched system - and this section states only the device-specific deltas: provisioning at image level (4.1), wear-limited storage (4.2), power and thermal as first-class design (4.3), and services under least privilege (4.4).

## 4.1 Provisioning and Configuration as Data

- **HW-G15** Devices are provisioned from a versioned OS image plus a declared configuration layer - boot configuration, device-tree overlays, network definition, services - written at flash time; per-device hand configuration is drift (CH-A1, CH-P8 at device scale; the environment-as-parameter-file pattern of IR-G23 (Vol 4) applied to devices).
- **HW-G16** Device identity is bound at provisioning: hostname, device identifier, and credentials or keys are unique per unit and recorded in the device registry; a fleet flashed from the same image with the same defaults is a fleet sharing one credential set (Section 5).

Provisioning carries an audit duty on top of the image duty:

- **HW-G39** Provisioning is repeatable and auditable: the image-plus-configuration set (HW-G15) is versioned together, flash-time customization is scripted, and each provisioned unit is registered - identity, image version, provisioning date - at first boot; a unit that cannot be traced to its provisioning artifact is a unit nobody can patch with confidence.
- **HW-A5 - The hand-flashed snowflake.** The unit someone configured by hand during bring-up, then shipped. Remedy: HW-G15 and HW-G39 - it is re-provisioned from the declared pipeline, or it does not ship.

## 4.2 Boot Media and Storage

- **HW-G17** Boot media is treated as wear-limited: write-heavy loads (databases, logs, metrics) land on endurance-rated media or external storage, the root filesystem runs read-only or overlay-backed where the workload allows, and media health is monitored.
- **HW-G18** Device state that matters is backed up on cadence and restore-tested (IR-G38 (Vol 4) applied at device scale); "re-flash and re-provision" is a declared, drilled path, not an archaeology project.

## 4.3 Power and Thermal

- **HW-G19** Power supplies meet the board's specification with margin, under-voltage is monitored and alerted rather than discovered as mystery instability, and thermal design matches the sustained workload; throttling is treated as a signal that the design is exceeded, not a feature to budget around.

## 4.4 Device Services

- **HW-G20** Device services run under least privilege: no default passwords, key-based remote access only, default-deny firewall, services as dedicated users (CH-G5, CH-G10; Vol 3's hardening statements applied at device scale). The device is part of the network's trust model, not a trusted island inside it.
- **HW-G40** Device software follows the estate's packaging discipline: services ship as versioned images or declared packages built from the versioned OS image (HW-G15), configuration stays data (CH-P8), and a package hand-installed on one device is drift to be reconciled (CH-A5) - the SBC's gift is full general-purpose computing, and the discipline is refusing to treat it as one.

The SBC's temptation is the opposite of the MCU's: because it runs a full OS, everything feels patchable and recoverable - so identity, update, and monitoring get deferred to "after the prototype works". **HW-P4** exists to stop that deferral.

# 5. Device Security and Provisioning

Devices are stolen, lost, and opened with a screwdriver; the threat model includes physical possession of the hardware. The statements divide the duty three ways: identity that is unique per unit (**HW-G21**), maintenance interfaces that do not hand the attacker the keys (**HW-G22**), and boot verification proportional to what the device can do to its operator (**HW-G23**). Key material follows the same rules as every other secret in the estate (CH-G3; SC-G14 (Vol 3)).

- **HW-P4 - Devices are a fleet from day one.** Provisioning, identity, update channel, and telemetry are designed when the first unit ships, not when the fiftieth is in the field; retrofitting identity onto a deployed fleet is the costliest security work there is.
- **HW-G21** Every device carries a unique identity and unique credentials, provisioned at manufacture or onboarding; shared fleet-wide keys turn one device compromise into fleet compromise (SC-G22 (Vol 3) applied to hardware).
- **HW-G22** Production devices lock or control their maintenance interfaces: debug ports (JTAG/SWD), serial consoles, and boot-mode entry are disabled, gated, or physically inaccessible using the platform's mechanism, and the lock-out is tested with the actual field-service procedure - a device that cannot be serviced is its own incident class.
- **HW-G23** Firmware and OS images are signed and boot-verified where the platform supports it, proportional to the device's threat tier (Vol 0, Section 3.2): secure boot anchored in hardware-held keys, with key material in eFuse, secure-element, or TPM-class storage - never in the repository or the shipped image (CH-G3, SC-G14 (Vol 3)).
- **HW-A3 - The fleet-wide credential.** One key or password burned into every unit "for now". Remedy: HW-G21 per-unit provisioning at manufacture; a shared credential is not a provisioning shortcut, it is a fleet-wide single point of failure.

The provisioning ceremony is where identity becomes real: keys are generated on the device where the platform supports it (Sections 8.1 and 8.2 record the ESP32's on-device key generation and the RP2350's OTP-anchored boot fingerprint as representative mechanisms), the estate records the unit's identity at first contact, and the maintenance interfaces are locked per HW-G22 before the unit leaves provisioning. Two duties keep the fleet's security honest after day one:

- **HW-G41** Device credentials have a lifecycle that works at fleet scale: rotation and revocation are estate-side operations that deployed devices honor, certificate expiry is designed for (a fleet whose certificates expire together has scheduled its own outage), and a revocation plan that requires touching every unit is not a revocation plan (SC-G16 (Vol 3) applied at device scale).
- **HW-G42** Devices attest: they prove identity and report health - image version, configuration state, fault counters - with signed evidence where the platform supports it, and the estate treats a device that cannot attest as untrusted (CH-G4; SC-G22 (Vol 3)'s identity-first perimeter, closed at the device edge).

# 6. Over-the-Air Updates and Fleet Operations

OTA is the discipline that turns devices from pets into a managed fleet - and it is the most dangerous operation a device performs: an interrupted update is a bricked unit. Everything in this section is built on HW-G13's recovery path; without it, do not ship OTA.

- **HW-G24** Updates are A/B or rollback-capable: the new image activates only after declaring itself healthy within a watchdog-guarded activation window, a failed or interrupted update reverts to the last good image, and no update path relies solely on in-place mutation of the only bootable image.
- **HW-G25** Fleet rollouts are staged with declared bounds: rings or percentages with soak times, health-based automatic halt, and abort criteria named before the rollout starts (CH-G7; the progressive-delivery discipline of IR-G17 (Vol 4) applied at fleet scale).
- **HW-G26** Devices report fleet health - identity, image version, connectivity, reset and fault counters, power and thermal state - with store-and-forward buffering for intermittent links (CH-P4 at device scale); a device that cannot report is treated as unhealthy, not as quiet. Signal schemas follow Vol 4, Section 9's discipline within the device's bandwidth constraints.
- **HW-A4 - Update without recovery.** Single-slot OTA shipped against a device with no bootloader fallback, first exercised in the field. Remedy: HW-G13's recovery path plus HW-G24's A/B activation, rehearsed on hardware before the first fleet rollout.

Three statements complete the fleet picture - what the update consists of, where it may land, and what happens when it goes wrong:

- **HW-G43** Update packages are verified end to end: signed by the build pipeline, verified by the device before and during activation, with downgrade protection where the platform supports it (Section 8.1 records eFuse anti-rollback as the representative mechanism) - an update channel is a remote-code-execution channel and is treated as one.
- **HW-G44** Fleets are segmented: devices are grouped by role, region, hardware revision, and tier, and rollout and abort policies apply per segment (CH-G7) - the blast radius of a bad update is a segment, never the fleet.
- **HW-G45** Device fleets have a rehearsed incident path: how a rollout is halted, how devices are recalled to a known-good channel, which telemetry drives the decision, and who holds the authority to halt - exercised like the disaster-recovery drills of IR-G45 (Vol 4), because mid-incident is the wrong time to discover the halt switch has no owner.

The bricking incident that shaped these statements ran like this: an update passes its soak on three desk boards, ships to the whole fleet in one wave, and a power-supply interaction the desk boards never saw (HW-G28's variation matrix is the counterfactual) corrupts activation. With segmentation (HW-G44), a tenth of the fleet is affected and the halt is one decision; without it, the halt is a conference call. With A/B activation (HW-G24), affected units revert on next boot; without it, every affected unit is a site visit. The statements are not independent - they are the same incident prevented three times.

# 7. Testing and Observability

Simulation lies about hardware in specific, repeatable ways: power states, bus timing, radio behavior, flash wear, and boot paths behave differently on real silicon. Test strategy is Vol 10's (QA-G2 (Vol 10): the portfolio follows where the system's logic and risk live - for devices, that is the hardware), and this section states only the device deltas.

- **HW-G27** Firmware and device images are tested on real hardware: automated hardware-in-the-loop runs cover the journeys simulation cannot see - peripheral interaction, power states, boot and recovery, and OTA itself - in CI; surfaces verified only in simulation are reported as unverified for those behaviors (CH-G8).
- **HW-G28** The test matrix names the board revisions and peripheral variants in the field and runs against them, or against a declared representative subset with the deltas recorded; a fix verified only on the engineer's desk board is unverified for the fleet.

On-device logging follows Vol 4, Section 9's schema discipline within the device's constraints: bounded buffers, severity levels sampled at source, and persistence that respects the flash-wear budget (HW-G14) - the log firehose (IR-A13 (Vol 4)) is not merely expensive on a device, it is physically destructive to the storage.

The division of labor between simulation and hardware is a table, because it decides what a green build actually certifies:

| Question | The simulator answers | Hardware-in-the-loop answers |
| --- | --- | --- |
| Logic, protocols, state machines | Yes - fast, debuggable, parallel | Wastefully |
| Bus timing, peripheral quirks | Approximates | Yes - the actual silicon |
| Power states, brownout, wake | No | Yes - with power instrumentation |
| Boot, recovery, OTA | Partially | Yes - including the failure paths |
| Flash wear, endurance | No | Yes - accelerated, plus soak (HW-G47) |

Three statements own the hardware-side verification machinery:

- **HW-G46** The hardware-in-the-loop rig is owned infrastructure: fixtures, power control, and radio isolation are versioned and documented, the rig runs unattended in CI, and its own health is monitored (CH-P3) - a HIL rig nobody trusts decays into a shelf ornament, and the journeys it covered silently lose their verification.
- **HW-G47** Endurance failures are caught by soak, not by hope: pre-release and periodic soak runs exercise the device at representative duty for days, with thresholds on memory high-water drift, reset counters, thermal ceilings, and storage growth (HW-P3's budgets verified over time, not at an instant).
- **HW-G48** Field telemetry feeds the test suite: field distributions of reset reasons, fault counters, and thermal or power excursions become regression tests, alerts, and next-release acceptance criteria (CH-P4's loop, closed) - the fleet is the largest test environment the program owns.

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

- Upgrade mechanics: the support clock has teeth - the 6.0 release removed the legacy peripheral drivers, migrated TLS to MbedTLS 4.x with PSA Crypto, and made Picolibc the default libc. That breaking-change shape is what **HW-G3**'s review clock exists to catch: the breaking list is read before the pin moves, and the upgrade gets its own reviewed change (Section 3.1).
- Security lifecycle fine print: signing keys are held in a remote signing server or HSM, up to three public keys can be anchored with individual eFuse revocation, secure boot and flash encryption are deployed together (the documentation pairs them against flash-swap attacks), keys are never reused across devices, and power is never cut during the first-boot encryption pass - the on-device pass that encrypts flash corrupts its contents if interrupted.

Sources: Espressif product pages, chip datasheets, and ESP-IDF documentation including its version-support policy (verified 2026-12).

## 8.2 Raspberry Pi Pico (RP2040 / RP2350)

The Pico family demonstrates that a durable platform can be deliberately small: RP2040 (2021) is a dual Cortex-M0+ with 264 KB SRAM and no internal flash - it executes in place from external QSPI flash; RP2350 (2024) doubles the SRAM to 520 KB and offers dual Cortex-M33 or dual Hazard3 RISC-V cores (selectable) with TrustZone support, shipping in the Pico 2 and wireless Pico 2 W boards. The distinctive hardware idea is **PIO - Programmable I/O**: user-programmed state machines that implement custom and high-speed I/O in hardware (RP2040: 2 blocks, 8 state machines; RP2350: 3 blocks, 12); a PIO program is the hardware embodiment of **HW-G7**'s single-owner rule, documented as the peripheral contract it is.

- Longevity is a published commitment, not a hope: the RP2350 chip is committed to at least January 2045, RP2040 to January 2041, the Pico 2 boards to January 2040, and the Pico W-class boards to January 2036 - the vendor supplies exactly the lifecycle data **HW-G2** asks fleets to manage.
- Boot and recovery: BOOTSEL mode presents the board as a USB mass-storage device accepting a UF2 image, and `picotool` inspects and recovers devices - the recovery path (**HW-G13**) is hardware-backed and hard to brick, which is why Pico fleets tolerate aggressive update experiments.
- SDKs: the C/C++ Pico SDK (2.x line as of 2026-12), mainline MicroPython's rp2 port, the community Arduino-Pico core, and Zephyr board support for both generations; the SDK version is pinned per **HW-G3** whichever idiom the firmware uses.
- Wireless boards (Pico W / Pico 2 W) use a single-band 2.4 GHz Wi-Fi 4 + Bluetooth radio (CYW43439 over SPI); the radio's power behavior belongs in the **HW-G9** budget.
- Security: RP2350 enforces signed boot from mask ROM with the key fingerprint held in OTP, plus hardware TRNG and glitch detectors - **HW-G23**'s boot verification is silicon-supported, and the debug path (SWD, with the official Debug Probe) is the field-service decision **HW-G22** must make.

- Boot security detail: the RP2350's mask ROM verifies the signed image against a key fingerprint recorded in 8 KB of antifuse OTP, with a SHA-256 accelerator and hardware TRNG on die - the fingerprint is burned at provisioning, so the signing key is chosen before the first unit ships (**HW-G21**'s identity planning starts at the silicon).

Sources: Raspberry Pi Ltd datasheets, product briefs, and SDK release notes (verified 2026-12).

## 8.3 Arduino (ecosystem)

Arduino is best treated as a dependency-governance pattern wearing a board family: one IDE and CLI (IDE 2.x and `arduino-cli` are the single toolchain across silicon vendors), a **core per silicon vendor** (avr, samd, mbed, renesas, esp32, rp2040, among others) installed as versioned board packages through Boards Manager, and libraries managed through the Library Manager with semver versions declared in `library.properties` metadata plus per-library dependencies declared with version constraints (`depends=`). Board-package versions coexist side by side on disk, so pinning is structural: a project pins its core version and library set, and "the sketch compiles after an update" is not a pin (**HW-G3**, Vol 2 instantiated at ecosystem scale).

- Board families as of 2026-12: the classic UNO R3 (AVR) remains sold and supported alongside the Renesas-based UNO R4 line, the Nano family (AVR, nRF52840, ESP32, RP2040, and Matter variants), MKR, the Portenta/Giga class, and the Linux-class UNO Q (a Debian-running Qualcomm SoC plus an MCU, managed through Arduino's App Lab rather than the classic flash path) - selection among them is **HW-P1**: form factor, voltage family, connectivity, and device class decide, not habit.
- Voltage families matter: 5 V legacy AVR versus 3.3 V modern boards - mixing them is a level-shifting decision recorded in the pin map (**HW-G7**).
- Bootloader and recovery are per-family facts, each with a first-party recovery story: serial bootloader (optiboot) with ICSP re-flash on AVR-class boards, bootloader re-flash on SAMD, Renesas Flash Programmer recovery on RA4M1 boards (Nano R4), and double-tap reset to recover a hijacked USB port on UNO R4 - the recovery path (**HW-G13**) is identified per family, never assumed.

The recovery stories in one view:

| Board family | Field recovery path |
| --- | --- |
| AVR (UNO R3, classic Nanos) | optiboot serial bootloader re-flashed over the ICSP header |
| SAMD (MKR, Nano 33 class) | bootloader re-flash |
| RA4M1 (UNO R4 / Nano R4) | Renesas Flash Programmer |
| UNO R4 (unresponsive USB) | double-tap reset recovers the USB port |

- The UNO form factor is a de facto hardware interface standard: the UNO R4 deliberately keeps the R3's form factor, pinout, and 5 V operating voltage, so shields survive a silicon-generation change - designing to a form-factor standard is a reversibility decision (CH-P6) worth recording when it constrains the BOM (**HW-G2**).

Sources: Arduino documentation, arduino-cli platform and library specifications, support articles (verified 2026-12).

## 8.4 Raspberry Pi SBC family

The Raspberry Pi family is the representative SBC: Raspberry Pi 5 (BCM2712 with the RP1 I/O controller - a south-bridge pattern that decouples I/O from the SoC and exposes a PCIe connector for NVMe and accelerator attach), Pi 4 (production committed to at least January 2034), Pi 3, Zero 2 W, the Pi 400/500/500+ keyboard computers, and Compute Modules 4/5 for carrier-board designs. The compute-module pattern concentrates **HW-A1**'s lesson: the carrier board is your production hardware design, and the module is a component with a lifecycle (**HW-G2**).

- Provisioning: the Raspberry Pi Imager writes the OS image with declared customization at flash time - hostname, admin user, wireless credentials with regulatory domain, SSH enablement, even secure-boot signing - **HW-G15**'s image-plus-configuration-layer pattern, productized; Network Install lets recent boards fetch the Imager themselves, provisioning without a second computer.
- OS releases re-flash rather than upgrade in place: the current Raspberry Pi OS is Trixie (Debian 13, released 2025-10), and the official migration guidance is to flash a clean image rather than major-upgrade a running system - **HW-G15**'s posture applied to OS versions.
- Configuration as data: `config.txt` and device-tree overlays declare hardware behavior, and HAT/HAT+ boards declare themselves through an ID EEPROM the bootloader reads at boot, applying the GPIO map and merging the device-tree overlay - hardware-described hardware, exactly CH-P8's posture.
- Boot chain: ROM hands off to an EEPROM bootloader whose boot order (SD, network, USB, NVMe) is configurable; `rpi-eeprom` firmware updates are a fleet-patching channel distinct from OS updates, and capability varies per module - automatic EEPROM updates cover the flagship line and CM5, while CM4 requires a manual `rpiboot` path (**HW-G24**'s rollout discipline applies per channel, and **HW-G2**'s lifecycle awareness includes the update path itself).
- Power and thermal: Pi 5 negotiates USB-PD (the official 5 V/5 A supply also unlocks higher downstream USB current), Pi 5 Ethernet is PoE+ (a HAT is required to draw it), and under-voltage/throttling state is queryable telemetry (`vcgencmd get_throttled`) with soft throttle at 80 °C and hard limit at 85 °C - the monitoring hook **HW-G19** requires.
- Telemetry specifics: the state behind `vcgencmd get_throttled` distinguishes current from past under-voltage, frequency-capping, and throttling events; under-voltage trips near 4.6 V on the 5 V rail (a supply that sags only under burst load still shows up there); and `vcgencmd otp_dump` reads the OTP rows provisioned for industrial identity - the concrete hooks **HW-G19** monitors through and **HW-G26** forwards.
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
- [ ] HW-C13 The lab-to-field gate is passed before the first field unit ships - production firmware, provisioning, power, enclosure, and recovery each exercised as the field will - and a decommissioning path wipes, revokes, and disposes (HW-G29, HW-G30).
- [ ] HW-C14 Release channels declared with promotion criteria; the flash layout is a versioned artifact; SDK upgrades tracked against the vendor's support clock (HW-G31, HW-G32, HW-G3).
- [ ] HW-C15 Concurrency model declared; priorities from deadline analysis; ISR/DMA buffers single-owned and worst-case sized; errors surface into fault counters (HW-G33-G36).
- [ ] HW-C16 Actuating devices declare a safe state and reach it on fault; the watchdog is health-gated, not timer-fed (HW-G37, HW-G10).
- [ ] HW-C17 Persistent data schema-versioned with declared migrations; provisioning repeatable, auditable, and registered; device software under the estate's packaging discipline (HW-G38, HW-G39, HW-G40).
- [ ] HW-C18 Credentials rotate and revoke estate-side; devices attest with signed evidence where supported; no hand-flashed snowflakes shipped (HW-G41, HW-G42, HW-A5).
- [ ] HW-C19 Updates end-to-end signed with downgrade protection; rollouts segmented; the fleet incident path rehearsed (HW-G43, HW-G44, HW-G45).
- [ ] HW-C20 The HIL rig is owned and runs unattended in CI; soak thresholds enforced; field telemetry flows back as regression tests (HW-G46-G48).

# 10. Extensibility and Cross-References

- New silicon families, radio standards, and device classes extend Sections 3-6 additively: the constants are budgets measured in operation, bounded concurrency, self-recovery with a recovery path, wear discipline, per-unit identity, A/B updates, and hardware-verified testing.
- Platform extension notes (Section 8) extend per the charter's extension-note rule (Vol 0, Section 3.4): emergent platform capabilities are recorded there without altering core statements; a platform behavior that graduates to durable guidance enters as a statement with the next unused `HW` number.
- **Cross-references:** firmware as software craft - Vol 1; SDK, board-package, and library governance - Vol 2; device security controls and key management - Vol 3; fleet telemetry schema, alerting, and the hosted estate - Vol 4; staged rollout and delivery discipline - Vol 9; test strategy and quality gates - Vol 10; precedence, tiers, and exceptions - Vol 0.

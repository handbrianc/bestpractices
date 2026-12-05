# best-practices-library Specification

## MODIFIED Requirements

### Requirement: Statement volumes carry section narrative

Each statement volume 1-15 and 21 SHALL carry section-level narrative added around its statements so a cold reader receives a full treatment of each section's subject: a framing paragraph under content headings that governs what the section covers and the failure trajectory it prevents; connective prose between statement groups that carries the reasoning arc and resolves trade-offs toward the charter's precedence ladder without re-deciding it; and grounding passages (technology-agnostic scenarios, consequences-in-operation, small trade-off tables, representative-technology notes) where the statements alone leave the subject incomplete. The narrative SHALL be purely additive: existing lines - statements, bullets, headings, checklists - remain byte-identical, no new `{Domain}-{Class}{Number}` identifiers are introduced by narrative, guidance owned by another volume is pointed to by identifier rather than restated, and sections the charter closes (scope, agent adherence checklist, extensibility and cross-references) gain no narrative duty. Volumes 0 and 16-20 are exempt: the charter is the binding constitution and the companion volumes are preserved as supplied subject to registered factual corrections.

#### Scenario: A statement section opens with framing

- **WHEN** a reader opens a content section of a statement volume 1-15 or 21 that carries numbered statements
- **THEN** the section opens with narrative naming what it governs and the failure it prevents before the statements begin, and the statements themselves are unchanged

#### Scenario: Narrative additions are purely additive

- **WHEN** the narrative clarification is diffed against the prior revision of a statement volume
- **THEN** the diff contains only added lines - zero modified statements, zero deleted lines, zero identifier changes - and markdown remains valid

#### Scenario: Narrative points rather than restates

- **WHEN** narrative prose approaches guidance canonically owned by another volume's statement
- **THEN** the prose cites the owning identifier (for example "QA-G2 (Vol 10)") and states only its own volume-specific delta, and no guidance is restated with divergent meaning

### Requirement: Embedded and edge hardware volume is chartered and present

The library SHALL contain `src/vol-21-embedded-edge-hardware.md` as a normative statement volume governing embedded and edge hardware practice — the engineering disciplines for devices at the physical edge — covering at minimum: device selection and lifecycle discipline (platform chosen from workload requirements, errata and revision awareness, hardware supply-chain and end-of-life discipline, the lab-to-field transition gate, and a designed decommissioning path); microcontroller-class firmware engineering (pinned reproducible toolchains and vendor SDK governance, declared release channels and versioned flash layout, resource budgets measured in operation, a declared concurrency model with priority, ISR/DMA-buffer, and error-surfacing discipline, power budgets, watchdog/brown-out/fault recovery with a recovery path per device and safe-state design for actuating devices, schema-versioned persistent storage, and persistent-storage wear discipline); single-board-computer edge-Linux engineering (image-based provisioning that is repeatable, auditable, and registered, configuration as data including boot configuration and device-tree overlays, boot-media wear management, power and thermal discipline, least-privilege device services under the estate's packaging discipline); device security and provisioning (per-device identity and keys, maintenance-interface control, secure boot and signed firmware proportional to the device's threat tier, fleet-scale credential lifecycle, and device attestation); over-the-air update and fleet operations (end-to-end-signed A/B rollback-capable updates with downgrade protection, fleet segmentation with per-segment rollout bounds, a rehearsed fleet incident path, fleet telemetry with store-and-forward for intermittent links); and hardware-in-the-loop testing on owned infrastructure with soak/endurance testing and field telemetry feeding the test suite. The volume SHALL use only `{HW}-{Class}{Number}` identifiers under the charter's `HW` domain code (hardware practice), taking numbers from 1 in that new domain; the charter's volume map (§2.1), identifier scheme (§2.3), and agent loading map (§7.1) SHALL each reference Volume 21. Platform-specific guidance SHALL live in clearly marked extension notes naming ESP32, Raspberry Pi Pico (RP2040/RP2350), Arduino, and the Raspberry Pi SBC family as representative instances; extension notes SHALL carry no new `{Domain}-{Class}{Number}` identifiers per the charter's extension-note rule (§3.4), and guidance canonically owned by other volumes (secrets, dependency governance, telemetry schema, test strategy) SHALL be cited by identifier and not restated.

#### Scenario: The hardware volume is located and chartered

- **WHEN** a reader or agent opens `src/vol-21-embedded-edge-hardware.md`
- **THEN** the file exists, is valid GitHub-flavored markdown starting with a top-level scope heading, carries statements only in the `HW` domain, and the charter's volume map, identifier scheme, and agent loading map each name Volume 21

#### Scenario: A device task maps to the volume

- **WHEN** an agent maps a task involving microcontroller, firmware, embedded-device, single-board-computer, edge-Linux, or device-fleet work at charter §7.1
- **THEN** the loading map routes it to Volume 21, and the volume carries owning numbered statements for the device disciplines the task touches

#### Scenario: Every deepened subject resolves to an owning statement

- **WHEN** the deep-treatment subjects are enumerated - lab-to-field transition gate, decommissioning path, declared release channels, versioned flash layout, declared concurrency model, priority discipline, ISR/DMA buffer ownership, error surfacing, safe-state design, schema-versioned persistent data, auditable registered provisioning, estate packaging discipline for device software, fleet-scale credential lifecycle, device attestation, signed updates with downgrade protection, fleet segmentation, rehearsed fleet incident path, owned HIL infrastructure, soak/endurance testing, field telemetry feeding the test suite
- **THEN** each subject carries at least one numbered `HW` statement in Vol 21 taking the next unused numbers in the domain, and no subject is left owned only by unnumbered prose or an incidental mention

#### Scenario: Platform extension notes carry the named families

- **WHEN** a reader consults Vol 21 for ESP32, Raspberry Pi Pico, Arduino, or Raspberry Pi SBC practice
- **THEN** a platform extension note covers that family's durable deltas (dated 2026-12 with first-party sources), introduces no statement identifiers, and the durable-pattern statements it illustrates remain the normative owners

#### Scenario: Device guidance cites canonical statements

- **WHEN** Vol 21 addresses guidance another volume canonically owns, such as secrets (CH-G3, Vol 3), dependency governance (Vol 2), telemetry schema discipline (Vol 4, Section 9), or test strategy (Vol 10)
- **THEN** the volume cites the owning identifier and states only its device-specific delta, and no guidance is restated with divergent meaning

# best-practices-library Specification

## MODIFIED Requirements

### Requirement: Volume series present under src

The library SHALL contain the twenty-two-volume best-practices series as markdown files in `src/`, named `vol-NN-<topic>.md` where NN is the zero-padded two-digit volume number 00-21 and `<topic>` is a kebab-case topic slug (for example `vol-03-security-practices.md`); volumes 0-15 are normative statement volumes, volumes 16-20 are companion volumes governed by the charter's companion-volume classification, and volume 21 is a normative statement volume appended after the companion block per the charter's stable-numbering rule. The series numbers its classes contiguously: the charter (0), the core statement volumes (1-11), the dark factory and agentic pipeline (12), the AI practice deep-dives of Volume 7 (13-15), the companion advisory reports (16-20), and the embedded and edge hardware practice volume (21, appended 2026-12).

#### Scenario: Reader locates a volume by name

- **WHEN** a reader or agent requests a volume by its number and topic (for example volume 4, infrastructure and runtime)
- **THEN** the file `src/vol-04-infrastructure-runtime.md` exists and contains that volume's content

#### Scenario: The complete series is present

- **WHEN** `src/` is listed
- **THEN** exactly one file exists for each volume number 00 through 21 in zero-padded form, covering the charter, software engineering foundations, dependency and supply chain, security, infrastructure and runtime, data systems, eventing and workflow, AI-native engineering, software architecture, delivery and operations, quality assurance, frontend and web UI, dark factory and agentic pipeline, prompt engineering practice, context engineering practice, agentic engineering practice, requirements to epics, story mapping, human-centered design, epic to solution architecture, the legal and regulatory compliance research report, and the embedded and edge hardware practice volume

#### Scenario: Documents render as markdown

- **WHEN** any volume file is opened
- **THEN** it is valid GitHub-flavored markdown; statement volumes 0-15 and 21 start with a top-level scope heading, and companion volumes 16-20 start with their report headings (16-19 preserved verbatim from supply, 20 as authored by its adopting change)

#### Scenario: The number line groups volumes by class

- **WHEN** the series is enumerated in number order
- **THEN** no advisory companion volume appears between the charter, the core statement volumes, the dark factory, or the practice deep-dives, the practice deep-dives are numbered to ascend with the Vol 7 section each deepens (prompt engineering practice 13 for §3, context engineering practice 14 for §4, agentic engineering practice 15 for §5), and the hardware-practice statement volume (21) follows the companion block, appended 2026-12 by maintainer decision

## ADDED Requirements

### Requirement: Embedded and edge hardware volume is chartered and present

The library SHALL contain `src/vol-21-embedded-edge-hardware.md` as a normative statement volume governing embedded and edge hardware practice — the engineering disciplines for devices at the physical edge — covering at minimum: device selection and lifecycle discipline (platform chosen from workload requirements, errata and revision awareness, hardware supply-chain and end-of-life discipline); microcontroller-class firmware engineering (pinned reproducible toolchains and vendor SDK governance, resource budgets measured in operation, interrupt and driver discipline, power budgets, watchdog/brown-out/fault recovery with a recovery path per device, persistent-storage wear discipline); single-board-computer edge-Linux engineering (image-based provisioning, configuration as data including boot configuration and device-tree overlays, boot-media wear management, power and thermal discipline, least-privilege device services); device security and provisioning (per-device identity and keys, maintenance-interface control, secure boot and signed firmware proportional to the device's threat tier); over-the-air update and fleet operations (A/B rollback-capable updates, fleet telemetry with store-and-forward for intermittent links, staged rollout under declared bounds); and hardware-in-the-loop testing with board-revision variation coverage. The volume SHALL use only `{HW}-{Class}{Number}` identifiers under the charter's `HW` domain code (hardware practice), taking numbers from 1 in that new domain; the charter's volume map (§2.1), identifier scheme (§2.3), and agent loading map (§7.1) SHALL each reference Volume 21. Platform-specific guidance SHALL live in clearly marked extension notes naming ESP32, Raspberry Pi Pico (RP2040/RP2350), Arduino, and the Raspberry Pi SBC family as representative instances; extension notes SHALL carry no new `{Domain}-{Class}{Number}` identifiers per the charter's extension-note rule (§3.4), and guidance canonically owned by other volumes (secrets, dependency governance, telemetry schema, test strategy) SHALL be cited by identifier and not restated.

#### Scenario: The hardware volume is located and chartered

- **WHEN** a reader or agent opens `src/vol-21-embedded-edge-hardware.md`
- **THEN** the file exists, is valid GitHub-flavored markdown starting with a top-level scope heading, carries statements only in the `HW` domain, and the charter's volume map, identifier scheme, and agent loading map each name Volume 21

#### Scenario: A device task maps to the volume

- **WHEN** an agent maps a task involving microcontroller, firmware, embedded-device, single-board-computer, edge-Linux, or device-fleet work at charter §7.1
- **THEN** the loading map routes it to Volume 21, and the volume carries owning numbered statements for the device disciplines the task touches

#### Scenario: Platform extension notes carry the named families

- **WHEN** a reader consults Vol 21 for ESP32, Raspberry Pi Pico, Arduino, or Raspberry Pi SBC practice
- **THEN** a platform extension note covers that family's durable deltas (dated 2026-12 with first-party sources), introduces no statement identifiers, and the durable-pattern statements it illustrates remain the normative owners

#### Scenario: Device guidance cites canonical statements

- **WHEN** Vol 21 addresses guidance another volume canonically owns, such as secrets (CH-G3, Vol 3), dependency governance (Vol 2), telemetry schema discipline (Vol 4, Section 9), or test strategy (Vol 10)
- **THEN** the volume cites the owning identifier and states only its device-specific delta, and no guidance is restated with divergent meaning

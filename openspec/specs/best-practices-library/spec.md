# best-practices-library Specification

## Purpose
Defines the repository's core content capability: a twelve-volume compilation of IT best practices living as markdown in `src/`, with the volume-0 charter governing its conventions, identifiers, precedence, and evolution.

## Requirements

### Requirement: Volume series present under src

The library SHALL contain the twelve-volume best-practices series as markdown files in `src/`, named `vol-N-<topic>.md` where N is the volume number 0-11 and `<topic>` is a kebab-case topic slug (for example `vol-3-security-practices.md`).

#### Scenario: Reader locates a volume by name

- **WHEN** a reader or agent requests a volume by its number and topic (for example volume 4, infrastructure and runtime)
- **THEN** the file `src/vol-4-infrastructure-runtime.md` exists and contains that volume's content

#### Scenario: The complete series is present

- **WHEN** `src/` is listed
- **THEN** exactly one file exists for each volume number 0 through 11, covering the charter, software engineering foundations, dependency and supply chain, security, infrastructure and runtime, data systems, eventing and workflow, AI-native engineering, software architecture, delivery and operations, quality assurance, and frontend and web UI

#### Scenario: Documents render as markdown

- **WHEN** any volume file is opened
- **THEN** it is valid GitHub-flavored markdown starting with a top-level scope heading

### Requirement: Charter governs the series

The volume-0 charter SHALL define the statement classes (Principle, Guardrail, Guideline, Anti-pattern, Checklist), the `{Domain}-{Class}{Number}` identifier scheme with fixed domain codes, the precedence ladder (safety, correctness, operability, cost, velocity), risk-based tailoring, the exception process, and the agent adherence protocol; all other volumes SHALL use those conventions without redefining them.

#### Scenario: Conflict between volumes is resolved by the ladder

- **WHEN** statements from two volumes conflict on a trade-off
- **THEN** the conflict resolves toward the higher-priority concern of the charter's precedence ladder and the resolution and rationale are recorded

#### Scenario: Identifiers are unambiguous across volumes

- **WHEN** a statement identifier such as `SC-G4` appears in any volume
- **THEN** it maps to exactly one statement whose domain code is declared in the charter, and cross-volume references cite the owning volume

### Requirement: Volumes are self-contained and cross-referenced

Each volume SHALL open with a scope statement, and SHALL close with an extensibility and cross-references section pointing at related volumes; each volume SHALL carry its own agent adherence checklist where the charter's protocol requires one.

#### Scenario: A cross-reference resolves

- **WHEN** a reader follows a cross-reference such as "DS-G3 (Vol 2)" from another volume
- **THEN** the cited statement exists in `src/vol-2-dependency-supply-chain.md` with the meaning the citing volume claims

### Requirement: Series evolves additively

The series SHALL evolve additively per the charter: new statements take the next unused number in their domain, retired statements are marked deprecated with a replacement pointer and never deleted or renumbered, and structural changes to precedence, classes, or the adherence protocol require a MAJOR version step of the series.

#### Scenario: A new statement is added to a domain

- **WHEN** a new guardrail is added to an existing domain
- **THEN** it receives the next unused number in that domain and no existing identifier changes meaning

#### Scenario: A statement is superseded

- **WHEN** a statement is replaced by a better one
- **THEN** the old identifier remains resolvable, marked deprecated with a pointer to its replacement, for at least one MAJOR cycle

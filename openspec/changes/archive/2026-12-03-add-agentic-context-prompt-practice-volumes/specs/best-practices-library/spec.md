# best-practices-library Specification

## MODIFIED Requirements

### Requirement: Volume series present under src

The library SHALL contain the twenty-volume best-practices series as markdown files in `src/`, named `vol-N-<topic>.md` where N is the volume number 0-19 and `<topic>` is a kebab-case topic slug (for example `vol-3-security-practices.md`); volumes 0-12 and 17-19 are normative statement volumes and volumes 13-16 are companion volumes governed by the charter's companion-volume classification.

#### Scenario: Reader locates a volume by name

- **WHEN** a reader or agent requests a volume by its number and topic (for example volume 4, infrastructure and runtime)
- **THEN** the file `src/vol-4-infrastructure-runtime.md` exists and contains that volume's content

#### Scenario: The complete series is present

- **WHEN** `src/` is listed
- **THEN** exactly one file exists for each volume number 0 through 19, covering the charter, software engineering foundations, dependency and supply chain, security, infrastructure and runtime, data systems, eventing and workflow, AI-native engineering, software architecture, delivery and operations, quality assurance, frontend and web UI, dark factory and agentic pipeline, requirements to epics, story mapping, human-centered design, epic to solution architecture, agentic engineering practice, context engineering practice, and prompt engineering practice

#### Scenario: Documents render as markdown

- **WHEN** any volume file is opened
- **THEN** it is valid GitHub-flavored markdown; statement volumes 0-12 and 17-19 start with a top-level scope heading, and companion volumes 13-16 start with their original report headings preserved verbatim from supply

## ADDED Requirements

### Requirement: AI practice deep-dive volumes are chartered and present

The library SHALL contain `src/vol-17-agentic-engineering-practice.md`, `src/vol-18-context-engineering-practice.md`, and `src/vol-19-prompt-engineering-practice.md` as normative statement volumes under the charter's `AI` domain code, deepening Vol 7's Sections 5, 4, and 3 respectively: Volume 17 owns agentic practice statements (architecture complexity ladder and when not to agentify; orchestration patterns as representative instances; shared-context and single-writer discipline; delegation contracts; harness engineering for long-running agents including incremental progress, clean-state session exits, checkpoint/resume, context resets with structured handoffs, evidence-gated completion contracts, and fresh-context evaluation; agent-computer-interface tool engineering; agent evaluation practice), Volume 18 owns context engineering practice statements (attention budget and degradation management; context assembly and anatomy; just-in-time retrieval versus pre-loading; compaction governance; structured note-taking and external state; sub-agent context isolation; history management; context hygiene; cache-aware assembly), and Volume 19 owns prompt engineering practice statements (the newcomer-executable specification standard; the proportionate technique canon; prompt structure discipline as numbered statements; few-shot curation; prompt templates with policy variables; model-snapshot pinning). Each practice volume SHALL cite Vol 7's canonical statements rather than restate them, SHALL use only identifiers continuing Vol 7's `AI` number ranges without collision, and SHALL close with an agent adherence checklist, extensibility notes, and cross-references; the charter's volume map (§2.1), loading map (§7.1), and glossary (§8) SHALL each reference the practice volumes.

#### Scenario: A practice volume is located and chartered

- **WHEN** a reader or agent opens any of `src/vol-17-agentic-engineering-practice.md`, `src/vol-18-context-engineering-practice.md`, or `src/vol-19-prompt-engineering-practice.md`
- **THEN** the file exists, is valid GitHub-flavored markdown starting with a scope heading, carries statements only in the `AI` domain continuing Vol 7's number ranges without collision, and the charter's volume map, loading map, and glossary each name the practice volumes

#### Scenario: Practice guidance cites canonical principles without restating them

- **WHEN** a practice-volume statement overlaps guidance Vol 7 owns (prompts as versioned evaluated artifacts, context as a budgeted resource, bounded agency, untrusted model output, judgment-model independence, cross-run memory governance)
- **THEN** the practice statement cites the canonical Vol 7 identifier and states only its own practice delta, and no guidance is stated twice with conflicting meaning across Volumes 7 and 17-19

#### Scenario: A factory stage agent loads its executor discipline

- **WHEN** an agent operating a dark-factory stage (Vol 12) loads practice guidance for harness engineering, context assembly and compaction, or prompt artifacts
- **THEN** the guidance resolves to Volumes 17, 18, or 19 respectively, Vol 12's composition map names those volumes, and the factory's own deltas (worktrees, apply order, stage routing, flow discipline) remain owned by Vol 12 statements

#### Scenario: Vol 7 unnumbered discipline is promoted, not duplicated

- **WHEN** a reader consults prompt structure discipline (Vol 7 §3.3)
- **THEN** the numbered practice statements for structure live in Vol 19, Vol 7 §3.3 points to them, and no unnumbered prose is cited by statement identifier anywhere in the series

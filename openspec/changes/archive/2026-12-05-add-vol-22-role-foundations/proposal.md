# Proposal: Add role foundations volume (Vol 22)

## Why

The series governs disciplines and systems, and Vol 12 designs the dark factory's operating organization (DF-G27–G30: named ownership, declared remaining roles, control tower) — but no volume owns the roles themselves: the full set of jobs that take software from idea to maintained production. As dark-factory agents multiply, every supporting agent needs a foundation — what the role exists to prevent, what it owns, what it may decide alone, where it hands off, and how an agent is instantiated from it. Today that knowledge is folklore: an agent designer building a QA-engineer or SRE agent has no canonical role description to instantiate, so factory-adjacent agents are designed ad hoc — duplicating some roles, omitting others, with undeclared decision rights and unspecified handoffs. The user request (2026-12-05): a new volume carrying the full job descriptions of all roles from idea to maintained production, each as a foundation for agents that support dark factory agents, one section per role.

## What Changes

- Add **`src/vol-22-role-foundations.md`** as a new **normative statement volume** (appended to the series as Volume 22 per charter §3.4, following the Vol 21 precedent) governing the role foundations of software delivery:
  - **The role-foundation method**: how a human job description becomes an agent foundation — mandate, artifacts owned, interfaces and handoff contracts, decision rights and judgment gates, escalation paths, success measures, and the agent deltas (tools, context sources, guardrails, evaluation, human handoff points) an instantiation must declare — citing Vol 15 (agent engineering), Vol 7 (bounded agency), and Vol 12 (factory organization) as canonical rather than restating them.
  - **Nineteen role sections in five lifecycle families** (idea → definition → build → release → operate → maintain), each section a full job description in a fixed per-role shape (mission; responsibilities; competencies; artifacts owned; interfaces upstream/downstream; decision rights and escalation; success measures; agent-foundation notes):
    - *Define*: product manager; UX researcher; product designer.
    - *Architect & plan*: software architect; delivery manager (project/program/scrum).
    - *Build & verify*: software engineer (backend/full-stack); frontend engineer; data engineer; AI/ML engineer; platform engineer; security engineer; QA engineer; technical writer.
    - *Release & operate*: DevOps/release engineer; site reliability engineer.
    - *Sustain & lead*: support engineer; privacy & compliance engineer; engineering manager; head of engineering / CTO.
  - Numbered **`RL`** statements own each role's normative core (decision boundaries as guardrails, handoff contracts, role-level anti-patterns such as the orphan role and the agent in name only, and an agent-instantiation checklist); the narrative carries the descriptions. Roles the catalog omits (DBA, tech lead, scrum master, product operations) are folded as named variants into their nearest owning section with a delta note, and the extensibility section invites additive role sections.
  - **A role-to-factory mapping section** connecting the catalog to Vol 12 §8: factory-side roles (DF-G28's exception approvers, quarantine investigators, control-room operators, factory engineers, corpus editors) instantiate from their nearest catalog role, citing DF-G27/DF-G28 rather than restating authority limits.
- **Charter (Vol 0) additive (MINOR evolution per §3.4):** §2.1 volume map names Volume 22 and the class-block sentence gains the roles block; §2.3 adds the **`RL`** domain code (roles and responsibilities); §7.1 loading map routes role-definition and agent-foundation instantiation work to Vol 22; §8 glossary gains the role-foundation terms the volume relies on.
- **`AGENTS.md`:** series description extended to twenty-three volumes and the agent loading list gains the matching Vol 22 row; **`README.md`:** volume table gains the Vol 22 row.
- **Library spec:** series requirement extended twenty-two volumes (0-21) → twenty-three (0-22); the section-narrative requirement's statement-volume range extended to include 22; one new requirement charters the roles volume, its scope, the RL domain, the per-role section contract, and the agent-foundation boundary.
- **`openspec/config.yaml` hygiene (same lane):** the workflow rules added 2026-12-05 fail to load — `rules.proposal` entries contain `: ` and parse as YAML mappings, not strings (CLI warning: "Rules for 'proposal' must be an array of strings"). Fix by quoting the entries so the branch/worktree + proposal rule actually loads for every future change.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `best-practices-library`: *Volume series present under src* — the series extends from twenty-two volumes (0-21) to twenty-three (0-22): volumes 0-15 remain normative statement volumes, 16-20 remain companion volumes, 21 remains the hardware-practice statement volume, and volume 22 is a normative statement volume appended after it (2026-12) per the charter's stable-numbering rule; the complete-series scenario enumerates the new volume.
- `best-practices-library`: *Statement volumes carry section narrative* — the requirement's range of statement volumes carrying section narrative extends from "1-15 and 21" to "1-15, 21, and 22"; Vol 22 is written to comply from birth (framing, connective prose, grounding passages, no narrative-duty on charter-closed sections).
- `best-practices-library`: new requirement *Role foundations volume is chartered and present* — pins the file, its minimum scope (the role-foundation method, the nineteen-role catalog in five lifecycle families, the per-role section contract, the role-to-factory mapping), the `RL` domain code taking numbers from 1, the charter-map references, and that agent-engineering mechanics (Vol 15), bounded agency (Vol 7), and factory authority limits (Vol 12) are cited, not restated.

## Impact

- **Files added:** `src/vol-22-role-foundations.md`.
- **Files edited:** `src/vol-00-charter.md` (§2.1 volume map, §2.3 domain codes, §7.1 loading map, §8 glossary — additive only), `AGENTS.md`, `README.md`, `openspec/config.yaml` (rules quoting fix), `openspec/specs/best-practices-library/spec.md` (delta applied at archive).
- **Not edited:** statement volumes 1-15 and 21 (no pointers required — Vol 22 cites them; they do not cite Vol 22), companion volumes 16-20 (byte-fidelity constraint), no identifier is added, changed, or deprecated in any existing domain.
- **Compatibility:** additive per charter §3.4 — new statements take unused numbers in the new `RL` domain starting at 1; no existing identifier changes meaning; no **BREAKING** changes.
- **Consumers:** agent designers instantiating supporting agents load Vol 22 for the role they are building; factory operators map DF-G28's declared roles to their catalog foundations; charter §7.1 task mapping routes role-definition work to Vol 22; reviewers of agent designs check the role's decision rights, handoff contracts, and instantiation checklist.
- **Evidence base:** role descriptions grounded in the series' own canon (Vols 1-15, 21 own the practices each role executes) plus established role models (SDLC role definitions, DORA/DevOps research, SRE practice, platform engineering, accessibility and privacy mandates); apply includes a currency pass on role titles and boundaries rather than new first-party platform research — no hardware/tooling facts that expire.
- **Explicit limit:** the volume stays role-level per charter §1.1 — it defines who owns what and how an agent inherits it; the practices a role executes stay owned by their existing volumes (cited by identifier), and the factory's system-level organization stays owned by Vol 12 §8.

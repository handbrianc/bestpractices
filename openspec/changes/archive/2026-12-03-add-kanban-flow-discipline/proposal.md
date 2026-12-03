# Proposal: Add kanban flow discipline to the dark factory

## Why

Vol 12 governs the factory line but never states its agile operating model: how work is admitted, sequenced, scheduled, and improved as flow. `DF-G3` names "kanban pull discipline" in passing and `DF-G14` collects flow telemetry, yet the practice around them is implicit — so operators improvise scheduling, invisible queues form in agent session memory, WIP limits are copied rather than derived from measured capacity, and expedite requests arrive with no declared policy. Kanban is the right inspiration because the factory's shape is Kanban's shape: machine-paced stages, batch size one, knowledge-work inventory that only flow limits can govern.

## What Changes

- Add a new Vol 12 section **§2.3 Flow Discipline: the line's Kanban operating model** with new statements under the charter's additive rules (next unused DF numbers, verified):
  - **DF-P11** — the line is managed as a flow system: WIP, not agent utilization, is the managed quantity; flow discipline instruments the existing pipeline (start from what you do now, evolve incrementally).
  - **DF-G32** — one true board: the control tower renders the real pipeline state; work that exists only in a session, chat, or untracked branch is invisible work and a defect.
  - **DF-G33** — WIP limits are derived from measured capacity (Little's Law arithmetic), owned, and reviewed on cadence; `DF-G3` stays canonical for enforcement.
  - **DF-G34** — flow metrics drive decisions: cycle-time distributions (not just means), flow efficiency, arrival/departure balance; forecasts come from measured distributions, never intuition (`DF-G14` stays canonical for collection).
  - **DF-G35** — policies are explicit and machine-readable: entry/exit conditions, scheduling rules, escalation triggers, and limit responses are versioned configuration the controller executes (CH-P8).
  - **DF-G36** — classes of service are declared and bounded: expedite with capped slots, fixed-date, standard FIFO, investigative; each class carries a cost-of-delay profile and is assigned at intake (`DF-G5`).
  - **DF-G37** — the cadences are mechanized: replenishment, delivery/service review, and operations review run as scheduled, asynchronous, evidence-carrying events (`DF-G9` discipline) — the factory's agile ceremonies are machine events, not meetings.
  - **DF-G38** — limit and policy changes ship as bounded experiments with before/after flow evidence and a pre-declared success measure; adopted changes update the policy artifacts and generalize via the learning loop (`DF-G25`).
  - **DF-A7 The invisible queue**, **DF-A8 Push overload and expedite flooding**, **DF-A9 The utilization trap**.
  - **DF-C11, DF-C12** added to the §9 agent adherence checklist.
- Pointers, not restatements: the new section cites `DF-G2`, `DF-G3`, `DF-G5`, `DF-G13`, `DF-G14`, `DF-G20`, `DF-G29` as canonical for their subjects and states only the flow-discipline delta (charter "exactly one statement owns the guidance" rule).
- Vol 12 §1 scope and §10 extensibility mention flow discipline additively; no existing statement or section is renumbered or reworded.
- Charter (Vol 0) additive: §2.1 volume map's Vol 12 entry names the kanban flow discipline; §7.1 loading map routes factory flow/scheduling work to Vol 12.
- Library spec: the dark-factory requirement's subject list gains the flow-discipline subject, plus one scenario pinning the section's shape.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `best-practices-library`: *Dark-factory operations volume is chartered and present* — the volume's subject coverage adds "kanban flow discipline as the line's operating model", the lights-out-subjects scenario enumerates it, and a new scenario pins that the section states kanban-derived rules with pointers to canonical statements and no conflicting restatement.

## Impact

- **Files edited:** `src/vol-12-dark-factory.md` (new §2.3; additive touches to §1, §9, §10), `src/vol-0-charter.md` (§2.1 volume map, §7.1 loading map), `openspec/specs/best-practices-library/spec.md` (delta applied).
- **Not edited:** companion volumes `src/vol-13`…`vol-16` (byte-fidelity constraint); no other statement volume; no `AGENTS.md` change (its loading map already routes all dark-factory work to Vol 12).
- **Compatibility:** additive per charter §3.4 — new identifiers only (`DF-P11`, `DF-G32`–`DF-G38`, `DF-A7`–`DF-A9`, `DF-C11`–`DF-C12`), no identifier changes meaning, no **BREAKING** changes.
- **Consumers:** agents loading Vol 12 at task intake (charter §7.1); factory operators using the control tower; future factory changes citing flow statements.

# Tasks

## 1. Practice volumes

- [x] 1.1 Write `src/vol-17-agentic-engineering-practice.md` (AI-P20-P23, AI-G62-G75, AI-A21-A24, AI-C16-C24): architecture ladder, orchestration patterns, single-writer/shared-context rules, delegation contracts, harness engineering for long-running agents, tool/ACI engineering, agent evaluation practice; scope, checklist, extensibility, cross-references.
- [x] 1.2 Write `src/vol-18-context-engineering-practice.md` (AI-P24-P29, AI-G76-G85, AI-A26-A28, AI-C25-C31): attention budget and context rot, assembly discipline, just-in-time retrieval, compaction, structured note-taking, sub-agent isolation, context resets and handoffs, history management, hygiene, cache economics; scope, checklist, extensibility, cross-references.
- [x] 1.3 Write `src/vol-19-prompt-engineering-practice.md` (AI-P30-P32, AI-G86-G94, AI-A29-A31, AI-C32-C39): colleague test, technique canon, numbered structure statements, few-shot curation, templates with policy variables, snapshot pinning, orchestration prompting pointer; scope, checklist, extensibility, cross-references.

## 2. Charter and wiring

- [x] 2.1 Vol 0 §2.1: add Volumes 17-19 to the volume map; §7.1: extend the loading map; §8: add glossary entries (agent-computer interface, agent harness, attention budget, compaction, context rot, just-in-time retrieval).
- [x] 2.2 Vol 7: §1 scope line naming the practice volumes; §10 cross-reference pointers (additive only).
- [x] 2.3 Vol 12: §1 executor-discipline line; §10 composition map pointers (additive only).
- [x] 2.4 `AGENTS.md`: series description (twenty volumes), loading map line for the practice volumes.

## 3. Spec delta

- [x] 3.1 Write `specs/best-practices-library/spec.md` delta: MODIFIED *Volume series present under src* (0-19), ADDED *AI practice deep-dive volumes are chartered and present*.

## 4. Verification

- [x] 4.1 `openspec validate --all` passes; all cross-references in the new volumes resolve to existing identifiers/volumes.
- [x] 4.2 Identifier sweep: no new identifier collides with Vol 7's existing ranges; statement classes and `Must/Should/Prefer` conventions match the charter.
- [x] 4.3 Link check: relative links between documents resolve to real files.
- [x] 4.4 Archive the change (`openspec archive`) and run `openspec validate --archived`; confirm main spec updated and companions untouched (byte-fidelity).

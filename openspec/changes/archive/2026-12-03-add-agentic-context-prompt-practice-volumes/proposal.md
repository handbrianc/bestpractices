# Proposal: Add agentic, context, and prompt engineering practice volumes

## Why

Vol 7 owns prompt engineering (§3), context engineering (§4), and agentic engineering (§5) at principle level - the right altitude for its role as the AI-native volume - but the statements are gates, not operating manuals. A dark factory (Vol 12) executes every stage through agents assembling context from versioned prompts; implementing it needs practice-level guidance the current corpus only gestures at: how to choose and grow agent architectures, how to keep one thread of decisions across sub-agents, how to engineer the harness for long-running work, how to manage the attention budget (compaction, notes, just-in-time retrieval, cache economics), and how the current technique canon (clarity, examples, prefill, structured reasoning, uncertainty permission, template variables) is applied and versioned. External guidance has also matured materially since Vol 7 was drafted: Anthropic's context-engineering and long-running-harness work (2025-2026), Cognition's context-engineering principles and their 2026 multi-agent revision, and OpenAI's agent-building and prompt-engineering guidance all converge on durable practices the series should carry.

## What Changes

- Add three new statement volumes under the charter's additive rules, extending the `AI` domain with the next unused numbers (verified by sweep: Vol 7 uses AI-P1-19, AI-G1-61, AI-A1-20, AI-C1-15):
  - **`src/vol-17-agentic-engineering-practice.md`** - practice deep-dive for Vol 7 §5: architecture complexity ladder and when NOT to agentify; orchestration patterns (chaining, routing, parallelization, orchestrator-workers, evaluator-optimizer) as representative instances; the single-writer/shared-context rules; delegation contracts and effort scaling; harness engineering for long-running agents (initializer/worker sessions, incremental progress, clean-state exits, checkpoints, context resets with structured handoffs, default-FAIL completion contracts, fresh-context evaluators); tool engineering as agent-computer-interface design (minimal non-overlapping task-shaped tool sets, poka-yoke parameters, token-engineered high-signal results, self-correcting errors); agent evaluation practice. New statements: AI-P20-P23, AI-G62-G75, AI-A21-A24, AI-C16-C24.
  - **`src/vol-18-context-engineering-practice.md`** - practice deep-dive for Vol 7 §4: the attention budget and context rot; context anatomy and assembly discipline; just-in-time retrieval vs pre-loading (and hybrids); long-horizon management (compaction, structured note-taking/agentic memory, sub-agent context isolation, context resets with handoff artifacts); history management and middle-loss; context hygiene; cache-aware assembly. New statements: AI-P24-P29, AI-G76-G85, AI-A26-A28, AI-C25-C31.
  - **`src/vol-19-prompt-engineering-practice.md`** - practice deep-dive for Vol 7 §3: the colleague test; technique canon applied proportionately (clarity, specificity, motivation, positive instructions, examples, prefill/structured output, reasoning control, uncertainty permission, chaining); numbered prompt-structure statements (promoting Vol 7 §3.3's unnumbered discipline to practice statements); few-shot curation; prompt templates with policy variables; model-snapshot pinning; orchestration/delegation prompting cited from Vol 17; anti-patterns (incantation piles, everything-prompts, micromanager prompts). New statements: AI-P30-P32, AI-G86-G94, AI-A29-A31, AI-C32-C39.
- Pointers, not restatements: the new volumes cite Vol 7's canonical statements (AI-P4-P12, AI-G6-G21, AI-G32, AI-G54-55, AI-G60) and compose Vol 12's factory mechanisms (DF-G32, DF-G39-G42) where the factory applies them; each states only its own practice delta per the charter's "exactly one statement owns the guidance" rule.
- Charter (Vol 0) additive: §2.1 volume map names Volumes 17-19; §7.1 loading map routes deep-practice work to them; glossary gains the new representative terms.
- Vol 7 additive: §1 scope and §10 cross-references gain pointers to the practice volumes; no existing statement touched.
- Vol 12 additive: §1 scope and §10 composition map reference the practice volumes for executor discipline; no existing statement touched.
- Library spec: series requirement extended 0-16 -> 0-19 (statement volumes 0-12 plus 17-19); one new requirement charters the practice volumes and their canonical-ownership boundary with Vol 7.
- `AGENTS.md`: series count and loading map updated to match.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `best-practices-library`: *Volume series present under src* - the series extends from seventeen volumes (0-16) to twenty (0-19): volumes 0-12 and 17-19 are normative statement volumes, 13-16 remain companion volumes; the complete-series scenario enumerates the three new practice volumes.
- `best-practices-library`: new requirement *AI practice deep-dive volumes are chartered and present* - pins the three files, their AI-domain statement ranges, the canonical-ownership boundary (Vol 7 owns the core principles; the practice volumes own numbered practice statements and cite rather than restate), and that factory (Vol 12) and Vol 7 cross-references resolve to them.

## Impact

- **Files added:** `src/vol-17-agentic-engineering-practice.md`, `src/vol-18-context-engineering-practice.md`, `src/vol-19-prompt-engineering-practice.md`.
- **Files edited:** `src/vol-0-charter.md` (§2.1, §7.1, §8 glossary), `src/vol-7-ai-native-engineering.md` (§1, §10 pointers only), `src/vol-12-dark-factory.md` (§1, §10 pointers only), `AGENTS.md` (series description, loading map), `openspec/specs/best-practices-library/spec.md` (delta applied at archive).
- **Not edited:** companion volumes `src/vol-13`...`vol-16` (byte-fidelity constraint); no other statement volume.
- **Compatibility:** additive per charter §3.4 - new identifiers only, no identifier's meaning changes, no **BREAKING** changes.
- **Consumers:** agents loading volumes at task intake (charter §7.1) - agentic/context/prompt work now routes to Vol 7 plus the relevant practice volume; dark-factory stage agents load the practice volume for their stage's executor discipline.
- **Evidence base:** Anthropic (Building effective agents 2024; multi-agent research system 2025; effective context engineering 2025; writing tools for agents 2025; long-running-agent harnesses 2025-2026; Claude Code best practices 2025-2026), Cognition (Don't build multi-agents 2025; Multi-agents: what's actually working 2026), OpenAI (practical guide to building agents 2026; prompt-engineering guides), Microsoft Azure architecture guidance (agent design patterns) - external guidance surveyed 2026-12; durable patterns stated, named products as representative instances per charter §1.1.

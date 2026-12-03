# Design: Add agentic, context, and prompt engineering practice volumes

## Context

Vol 7 states the AI-native principles (prompts as artifacts, context as a budgeted resource, bounded agency) but stops at the gate: it says *that* prompts are versioned and evaluated, not *how* to write, structure, and grow them; *that* context budgets are declared, not *how* to assemble, compact, and cache; *that* agent loops are bounded, not *how* to build harnesses that survive long-running work. Vol 12 composes those disciplines at factory granularity and needs executor-level practice to implement against. External guidance (Anthropic, Cognition, OpenAI, Microsoft - 2024-2026) has converged on durable practices this change codifies.

## Goals / Non-Goals

- Goals: three practice volumes at the same altitude and style as the existing statement volumes; clean canonical-ownership boundary with Vol 7; charter/spec/AGENTS.md consistency; factory implementability (each practice volume is loadable by a stage agent without the whole series).
- Non-Goals: rewriting Vol 7 (its statements remain canonical); touching companion volumes (byte fidelity); technology-specific guidance (provider products are representative instances only); renumbering or rewording any existing statement.

## Decisions

### D1 - New volumes, not Vol 7 expansion

Three topics, one document each (repo convention: one topic per file; the user requested documents). Vol 7 stays the canonical principle volume; deep practice would bloat it and force every AI-touching task intake to load all three topics. Separate volumes let the loading map (charter §7.1) route precisely: agentic work -> Vol 7 + 17; context work -> Vol 7 + 18; prompt work -> Vol 7 + 19.

### D2 - Same domain code, continued numbers

All three volumes use the existing `AI` domain code with the next unused numbers (P20+, G62+, A21+, C16+), allocated sequentially in volume order 17 -> 18 -> 19. No new domain codes: these topics are AI-native engineering practice, and a new code would fragment citation and the identifier sweep. Cross-references carry the volume qualifier ("AI-G63 (Vol 17)") per charter §2.4. Ranges:

- Vol 17: AI-P20-P23, AI-G62-G75, AI-A21-A25, AI-C16-C24
- Vol 18: AI-P24-P29, AI-G76-G85, AI-A26-A28, AI-C25-C31
- Vol 19: AI-P30-P32, AI-G86-G94, AI-A29-A31, AI-C32-C39

### D3 - Canonical ownership boundary

Vol 7 keeps: prompts as interface specs/artifacts (AI-P4-P6, AI-G6-G10), context principles (AI-P7-P9, AI-G11-G15), cross-run memory (AI-G54-55), agency principles (AI-P10-P12, AI-G16-G22), evals (AI-G32-33), MCP (§6), judgment models (§7.4). The practice volumes own numbered practice statements and MUST cite Vol 7 rather than restate; where Vol 7 carries relevant guidance only as unnumbered prose (e.g., §3.3 prompt structure discipline), the practice volume promotes it to numbered statements and Vol 7 §3.3 gains a pointer line - satisfying the spec's promotion rule without deleting the prose.

### D4 - Research-to-statement discipline

Statement content derives from the surveyed 2024-2026 guidance (sources listed in the proposal's Impact section). Durable patterns are stated in technology-agnostic form per charter §1.1; named techniques (compaction, just-in-time retrieval, orchestrator-workers, prefill, poka-yoke parameters) appear as representative instances with the concept stated first. Quantified findings from single systems (e.g., 15x token multipliers, 90.2% improvements) are cited as evidence for *shape of trade-off* claims, never as targets.

### D5 - Factory wiring

Vol 12's build/specification/verify stages are agent harnesses: §1 gains one line naming the practice volumes as executor discipline; §10's composition map routes harness engineering (Vol 17), context assembly and compaction (Vol 18), and prompt artifacts (Vol 19). No DF statement changes meaning; factory deltas (worktrees, apply order, stage routing) stay in Vol 12.

## Risks / Trade-offs

- **Identifier sweep risk** - three volumes of new AI- numbers could collide with future Vol 7 additions. Mitigation: block allocation documented here and in each volume's scope; Vol 7 additions take the next unused number per class (P33+, G95+, A31+, C40+) and must check the practice volumes' ranges (charter §3.4 sweep discipline).
- **Duplication drift** - practice statements restating Vol 7 principles. Mitigation: each volume's scope declares the boundary; statements cite canonical identifiers inline; review gate checks restatement.
- **Guidance currency** - the field moves fast. Mitigation: statements bind to durable patterns (attention budgets, single-writer discipline, evidence-gated completion) and route technique evolution through charter §3.4 extensibility; each volume's §10 names the standing assumptions whose change would force deliberate relaxation.

## Migration Plan

1. Write the three volumes (tasks 1-3).
2. Apply charter, Vol 7, Vol 12, AGENTS.md additive edits (task 4-5).
3. `openspec validate --all`; link-check all cross-references resolve (task 6).
4. Archive the change (delta spec applies to the library spec at archive); `openspec validate --archived`.

## Open Questions

None - scope and structure confirmed by the request ("add AI agentic, context, and prompt engineering documents ... research off internet for the latest guidance").

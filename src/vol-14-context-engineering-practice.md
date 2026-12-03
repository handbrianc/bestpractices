# 1. Scope

This volume is the practice deep-dive for context engineering - the operating manual for the discipline Vol 7, Section 4 states at principle level (context as a scarce budgeted resource AI-P7, relevance over volume AI-P8, untrusted-until-classified AI-P9, declared assembly AI-G11, governed history AI-G12, engineered retrieval AI-G13, classified inflow AI-G14, monitored windows AI-G15, governed cross-run memory AI-G54-55). It governs how the model's working memory is assembled, curated, compacted, isolated, and cached in production: the attention budget, just-in-time retrieval, the long-horizon mechanisms (compaction, structured note-taking, sub-agent isolation, context resets), history management, hygiene, and cache economics.

- Canonical boundary: Vol 7 Section 4 owns the core principles and the cross-run memory governance; this volume owns the numbered practice statements and cites Vol 7 rather than restating it. The agency-side consumer of these practices (who assembles context and how sub-agents partition it) is Vol 15; the prompt-side (how instructions are written and structured) is Vol 13.
- The durable stance: models lose accuracy as context grows (degradation is architectural, not a bug), so the unit of design is the smallest set of high-signal tokens that produces the desired behavior; larger windows raise the ceiling but never repeal the budget. Smarter models need less curation at the margins; they still need the budget managed (Section 8).
- Evidence base: external guidance surveyed 2026-12 (Anthropic's context-engineering and context-management work 2025-2026 including measured compaction and tool-clearing results, Cognition's context-engineering principles, provider platform guidance). Named techniques are representative instances of durable patterns (Vol 0, Section 1.1); single-system measurements are cited as trade-off shape, never as targets.
- Load this volume for: context assembly or budget work, retrieval or RAG strategy work, compaction/summarization design, agent memory or note-taking design, multi-window or long-horizon task design, cache/cost engineering for model calls - alongside Vol 7 (always) and Vol 15 when the context consumer is an agent.

# 2. The Attention Budget

## 2.1 Principles

- **AI-P24 - The attention budget is the unit of design.** A model's ability to use its context degrades as context grows (the degradation curve is measured across models, not a bug of one); every token competes for a share of finite attention, so context is engineered to the smallest set of high-signal tokens that achieves the behavior - and "smallest" means minimal information, not minimal length: sufficient context is loaded, nothing else (AI-P8's relevance rule applied as a design method).
- **AI-P25 - Context is assembled each turn, not accumulated.** What the model sees is a fresh curation decision at every inference - retrieved content, tool results, and history re-earn their place each turn; a context that only grows is a defect in progress (AI-G11's declared assembly applied continuously).

## 2.2 Guardrails

- **AI-G76** The assembly recipe is declared per flow: which components (system instructions, tool definitions, examples, retrieved content, tool results, history) enter the window, each with its token budget, freshness requirement, and trust level - versioned with the flow (AI-G11 canonical); the recipe names its degradation behavior (compact, trim, reject) so overflow is designed, not emergent (AI-G15).
- **AI-G77** System instructions sit at the right altitude: specific enough to guide behavior, general enough to survive variation - brittle step-by-step logic hardcoded into instructions breaks on the first unanticipated case, and vague guidance assumes shared context the model does not have; instructions are sectioned (consistent delimiters - tagged sections or headers), start minimal and grow only on observed failure modes, and carry no rule that belongs in deterministic code (AI-A2; Vol 13 AI-G90's enforcement split).

# 3. Just-in-Time Context

## 3.1 Principles

- **AI-P26 - Just-in-time beats just-in-case.** Hold lightweight identifiers (paths, queries, links, record keys) in context and load detail on demand through tools, rather than pre-loading material because it might matter; pre-retrieval is reserved for stable, always-needed content, and hybrids declare the split explicitly.

## 3.2 Guardrails

- **AI-G78** Runtime exploration is guided, not feral: agents navigating an information landscape just-in-time carry the tools and heuristics to do it well (search before load, broad before narrow, metadata as signal - naming conventions, hierarchy, timestamps - and stop conditions that bound exploration cost, CH-G7); retrieval infrastructure for pre-computed paths keeps AI-G13's engineering discipline (freshness, ranking, evaluation, attribution); and where retrieval quality is the bottleneck, measured agentic search (query iteration, source triangulation) is added to the pipeline rather than more chunks.
- **AI-A26 - The stale pre-fetch.** Pre-computed retrieval trusted as fresh and complete while the underlying corpus, schema, or task drifts - the agent reasons confidently over yesterday's snapshot. Remedy: AI-P26 just-in-time for volatile material; freshness requirements and refresh cadence in the assembly recipe (AI-G76); hybrid declarations for stable material.

# 4. Long-Horizon Mechanisms

Work whose token count exceeds the window needs one or more of four mechanisms, chosen per task shape - not stacked by default: compaction (continuity within one evolving thread), structured note-taking (durable state outside the window), sub-agent isolation (compression through parallel fresh windows), and context resets (clean slates with structured handoffs). Cross-run persistence of learned knowledge is governed separately (AI-G54-55 canonical).

## 4.1 Principles

- **AI-P27 - Long-horizon coherence is engineered state.** The window is working memory; durable state - plans, progress, decisions, open issues - lives outside it in artifacts the agent writes and reads back, so coherence survives compaction, resets, and session boundaries by design (AI-P22's harness principle applied to state; Vol 15 AI-G68-G70).
- **AI-P28 - Compaction is lossy and therefore governed.** Summarizing a window destroys information whose value may only appear later; compaction is tuned like a retrieval system - maximize recall of decision-relevant content first, then iterate for precision - and its fidelity is evaluated on real traces, not assumed.

## 4.2 Guardrails

- **AI-G79** Compaction follows declared preservation and discard rules: decisions, unresolved issues, task state, and implementation intent are preserved; redundant tool outputs and superseded exploration are cleared first (tool-result clearing is the default low-risk lever, applied with placeholders noting what was removed); compaction prompts are tuned on real traces starting from maximum recall; and post-compaction behavior is verified (the agent can still cite the pinned facts and resume the plan) before compaction becomes routine on a flow.
- **AI-G80** Durable notes are structured, written by the agent, and read back on start: plans, progress records, and acceptance-criteria lists live outside the window in formats that resist accidental overwrite (structured over free prose where fidelity matters), are updated as work progresses, and are the first thing read at every session start (Vol 15 AI-G68); notes are working state, not a learning record - what persists across tasks is governed memory (AI-G54-55).
- **AI-G81** Sub-agent isolation is the declared compression mechanism: parallel sub-agents explore with full local context and return bounded, condensed distillations (their detailed trajectories stay isolated); the orchestrator's window holds plans, decisions, and distillations - not exploration bulk (Vol 15 AI-G65-G67 govern the delegation contracts and write discipline; AI-G20 governs topology).
- **AI-G82** Context resets carry handoff artifacts: a deliberate reset to a fresh window writes a structured handoff - state, decisions, open issues, next steps - before the old window is discarded, and the new window starts by reading it; resets are chosen when compaction's continuity costs (degradation, drift anxiety near window limits) outweigh the reset's overhead, and the choice is recorded in the assembly recipe (AI-G76).

## 4.3 Anti-patterns

- **AI-A27 - The leaky handoff.** A compaction or reset that drops decisions and state silently, forcing the next window to reconstruct context from artifacts that were never written - the failure announces itself as duplicated work or a contradiction the agent cannot explain. Remedy: AI-G79 preservation rules; AI-G82 handoff artifacts; AI-P28 recall-first tuning.

# 5. History, Hygiene, and Cache Economics

## 5.1 Principles

- **AI-P29 - Cache economics are context design.** Stable content (system instructions, tool definitions, reference material) ordered before volatile content, and append-only histories where the platform supports them, convert repeated tokens into cached tokens - an order-of-magnitude cost lever; cache hit rate is tracked and budgeted like any other economic metric (AI-G27), and an avoidable cache invalidation is a cost incident, not a rounding error.

## 5.2 Guardrails

- **AI-G83** History is structured, not silently truncated: recency is explicit (recent, decision-relevant turns retained; stale bulk summarized), key facts and commitments are pinned where the platform allows, and truncation - when unavoidable - follows a declared rule that never amputates the middle silently (AI-G12 canonical; the amnesia archive AI-A6 is the failure mode); history growth is monitored alongside utilization (AI-G15).
- **AI-G84** Context is actively hygiened: failed tool outputs, dead-end explorations, and superseded drafts are pruned or explicitly marked as dead rather than left to pollute attention; retrieved content carries trust classification into the window (AI-P9, SC-G30) and poisoned or suspect context is quarantined - quarantined material is replaced from trusted sources and the incident is recorded, not left in place to keep degrading every downstream turn (SC-G43 containment discipline applied to context).
- **AI-G85** Assembly is cache-aware: stable content is ordered first and kept byte-stable across calls (instructions, tool definitions, few-shot examples), volatile content (retrieved data, tool results, user input) enters last, histories append where supported rather than rewrite, and cache hit rate is monitored per flow (AI-P29); anything that injects a volatile value into the stable prefix - timestamps, per-request counters, re-ordered tools - is a defect against this statement.
- **AI-A28 - The cache buster.** Per-call volatility injected into the prompt prefix (rotating timestamps, reshuffled tool lists, regenerated instructions) silently converting every call into a full-price call. Remedy: AI-G85 ordering discipline; AI-P29 monitoring.

# 6. Agent Adherence Checklist

- [ ] AI-C25 My flow's assembly recipe is declared: components, budgets, freshness, trust, and designed overflow behavior (AI-G76, AI-G11).
- [ ] AI-C26 System instructions sit at the right altitude, are sectioned, and grew from observed failure modes, not speculation (AI-G77).
- [ ] AI-C27 Volatile material is fetched just-in-time through guided exploration; stable material's pre-fetch is declared and fresh (AI-P26, AI-G78).
- [ ] AI-C28 Compaction on my flow preserves decisions and state, clears tool results first, and its post-compaction behavior is verified (AI-G79, AI-P28).
- [ ] AI-C29 Durable notes are structured, updated as I work, and read back at session start; I wrote no learning into memory outside the governed path (AI-G80, AI-G55).
- [ ] AI-C30 Sub-agents return bounded distillations; exploration bulk stayed isolated (AI-G81).
- [ ] AI-C31 Any reset I executed wrote and consumed a structured handoff artifact; my history rules are explicit, my context is hygiened, and my assembly is cache-aware with hit rate tracked (AI-G82, AI-G83, AI-G84, AI-G85).

# 7. Extensibility and Cross-References

- Context mechanics evolve with architectures: the constants are the attention budget as the unit of design (AI-P24), assembly as a per-turn decision (AI-P25), just-in-time over just-in-case (AI-P26), state outside the window (AI-P27), governed lossiness (AI-P28), and cache-aware ordering (AI-P29). New mechanisms (native long-term memory layers, learned context policies, cross-session state protocols) extend Section 4 additively with evaluation evidence (Vol 0, Section 3.4).
- Standing assumptions this volume records: window growth does not repeal degradation; platform caching rules are provider-versioned and re-verified on provider change (AI-G3 adapter discipline); if models become provably immune to long-context degradation, AI-P24's budget discipline is relaxed deliberately through an addendum - never silently.
- **Cross-references:** context principles, declared assembly, governed history, retrieval engineering, monitored windows, and cross-run memory governance - Vol 7, Section 4; the agent that consumes context: harness, bootstrap, resets, delegation - Vol 15, Sections 4 and 3; prompt-side instruction engineering - Vol 13; sensitive-data classification into context and prompt-log retention - Vol 3 (SC-G30-31) and Vol 7 (AI-G14); vector stores and retrieval data - Vol 5, Section 4.3; factory data stores and evidence - Vol 12, Section 2; evaluation of retrieval and context quality - Vol 7, Section 8; precedence, tiers, exceptions - Vol 0.

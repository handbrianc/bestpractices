# 1. Scope

This volume is the practice deep-dive for context engineering - the operating manual for the discipline Vol 7, Section 4 states at principle level (context as a scarce budgeted resource AI-P7, relevance over volume AI-P8, untrusted-until-classified AI-P9, declared assembly AI-G11, governed history AI-G12, engineered retrieval AI-G13, classified inflow AI-G14, monitored windows AI-G15, governed cross-run memory AI-G54-55). It governs how the model's working memory is assembled, curated, compacted, isolated, and cached in production: the attention budget, just-in-time retrieval, the long-horizon mechanisms (compaction, structured note-taking, sub-agent isolation, context resets), history management, hygiene, and cache economics.

- Canonical boundary: Vol 7 Section 4 owns the core principles and the cross-run memory governance; this volume owns the numbered practice statements and cites Vol 7 rather than restating it. The agency-side consumer of these practices (who assembles context and how sub-agents partition it) is Vol 15; the prompt-side (how instructions are written and structured) is Vol 13.
- The durable stance: models lose accuracy as context grows (degradation is architectural, not a bug), so the unit of design is the smallest set of high-signal tokens that produces the desired behavior; larger windows raise the ceiling but never repeal the budget. Smarter models need less curation at the margins; they still need the budget managed (Section 8).
- Evidence base: external guidance surveyed 2026-12 (Anthropic's context-engineering and context-management work 2025-2026 including measured compaction and tool-clearing results, Cognition's context-engineering principles, provider platform guidance). Named techniques are representative instances of durable patterns (Vol 0, Section 1.1); single-system measurements are cited as trade-off shape, never as targets.
- Load this volume for: context assembly or budget work, retrieval or RAG strategy work, compaction/summarization design, agent memory or note-taking design, multi-window or long-horizon task design, cache/cost engineering for model calls - alongside Vol 7 (always) and Vol 15 when the context consumer is an agent.

# 2. The Attention Budget

Every decision in this volume prices one resource: the model's attention. Degradation as context grows is architectural rather than incidental, so the window behaves like working memory no matter how large it is, and every token inside it competes for a finite share of that attention. The section fixes the two things every later section spends: the unit of design (the budget itself, AI-P24) and the cadence of design (assembly as a per-turn decision, AI-P25).

The failure trajectory is quiet and cumulative. A flow that started as five lines of instruction accretes retrieved passages, tool schemas, and policy excerpts, each addition locally justified, until the aggregate drags recall of the instructions that were there all along - the model begins missing rules it could quote verbatim. Nothing errors and nothing logs, and the loss gets attributed to the model; that is why the budget is engineered here as a declared artifact with named components and budgets, not left as the side effect of whatever the pipeline appended.

## 2.1 Principles

The two principles split the discipline: AI-P24 sets the quantity - the smallest high-signal set that achieves the behavior - and AI-P25 sets the cadence, because a seat earned last turn is not a seat earned this one. Together they convert context from an accretion problem, where content is appended because it might matter and outlives its usefulness silently, into a curation problem with an explicit decision at every inference. The reframing has an operational corollary: assembly lives in the flow's runtime as reviewed, versioned code (AI-G76), not inside a prompt that grew.

- **AI-P24 - The attention budget is the unit of design.** A model's ability to use its context degrades as context grows (the degradation curve is measured across models, not a bug of one); every token competes for a share of finite attention, so context is engineered to the smallest set of high-signal tokens that achieves the behavior - and "smallest" means minimal information, not minimal length: sufficient context is loaded, nothing else (AI-P8's relevance rule applied as a design method).
- **AI-P25 - Context is assembled each turn, not accumulated.** What the model sees is a fresh curation decision at every inference - retrieved content, tool results, and history re-earn their place each turn; a context that only grows is a defect in progress (AI-G11's declared assembly applied continuously).

## 2.2 Guardrails

The guardrails turn the budget into two production artifacts. AI-G76 requires the assembly recipe - the flow-level contract naming every component that enters the window with its token budget, freshness requirement, and trust level, plus the degradation behavior when it overflows - so drift and overflow are designed rather than discovered. AI-G77 narrows to the recipe's most stable component, the system instructions, whose altitude determines whether behavior survives the variation the rest of the window keeps supplying.

- **AI-G76** The assembly recipe is declared per flow: which components (system instructions, tool definitions, examples, retrieved content, tool results, history) enter the window, each with its token budget, freshness requirement, and trust level - versioned with the flow (AI-G11 canonical); the recipe names its degradation behavior (compact, trim, reject) so overflow is designed, not emergent (AI-G15).
- **AI-G95** The assembly recipe's budgets are measured in operation, not assumed: per-component token accounting (system, history, retrieved material, tool output) runs on representative real runs, and the measurements feed the recipe's revision as evidence (AI-G15's budget discipline made operational for assembled contexts) - a recipe whose budgets are never observed is a guess with version numbers.

The recipe as a filled-in instance (representative, not policy - AI-G95 is what replaces the illustrative shares with measured ones):

| Component | Budget share | Freshness rule | Trust level | Overflow behavior |
| --- | --- | --- | --- | --- |
| System instructions | 5% | Pinned; changes only with the flow's version | Trusted - authored | Never overflowed; it defines what overflow means |
| Tool definitions | 10% | Pinned with the toolset version | Trusted - authored | A tool leaves only by declared removal, never silently |
| Few-shot examples | 10% | Stable; swapped on evaluation evidence | Trusted - curated (Vol 7 AI-G9) | Trimmed whole, oldest first |
| Retrieved material | 35% | Re-fetched at the declared cadence (Section 3) | Untrusted until classified (AI-P9) | Rank-ordered cut, lowest trust first |
| Tool results | 25% | Per-turn; cleared when superseded (AI-G79) | Untrusted until classified | Cleared first, placeholders left in place |
| History | 15% | Recency rule: decision-relevant turns retained (AI-G83) | Mixed; user content is untrusted | Summarized per the declared preservation rule |

Every later section acts on this artifact: Section 3 decides which rows hold identifiers and which hold detail, Section 4 rewrites the tool-result and history rows under pressure, Section 5 fixes the row order so the stable rows cache. A component absent from the table is a token with no policy - which is how the failure trajectory at the top of this section starts.

The recipe governs what enters the window each turn; the instructions govern behavior across all of them. The two meet on the same artifact: instructions are the recipe's most stable entry, which is why AI-G77's altitude discipline and Section 5's byte-stability rule (AI-G85) land on the same text - instructions must be specific enough to steer and stable enough to cache.

- **AI-G77** System instructions sit at the right altitude: specific enough to guide behavior, general enough to survive variation - brittle step-by-step logic hardcoded into instructions breaks on the first unanticipated case, and vague guidance assumes shared context the model does not have; instructions are sectioned (consistent delimiters - tagged sections or headers), start minimal and grow only on observed failure modes, and carry no rule that belongs in deterministic code (AI-A2; Vol 13 AI-G90's enforcement split).

# 3. Just-in-Time Context

This section governs the fetch decision: what the window holds outright versus what it reaches for on demand. Pre-loading everything that might matter is the intuitive default and the budget's largest leak - most pre-loaded material goes unused on any given turn, yet all of it is paid for in attention, staleness risk, and cache cost on every turn it sits there. The principle states the default (lightweight identifiers held, detail loaded through tools), the guardrail disciplines the exploration that replaces pre-loading, and the anti-pattern names the force that pulls designs back toward just-in-case.

## 3.1 Principles

AI-P26 states a default, not a ban. Some content is genuinely stable and always needed - system instructions, tool definitions, core reference - and pre-loading it is correct; the hybrid case, a stable core held in the window with volatile detail fetched on demand, is legitimate provided the split is declared in the assembly recipe (AI-G76) rather than emerging from habit. The rule bites when "might matter" becomes the retrieval policy, because the window's size is then set by the union of every turn's hypothetical needs rather than by any actual one.

- **AI-P26 - Just-in-time beats just-in-case.** Hold lightweight identifiers (paths, queries, links, record keys) in context and load detail on demand through tools, rather than pre-loading material because it might matter; pre-retrieval is reserved for stable, always-needed content, and hybrids declare the split explicitly.

The split in miniature: a code-review flow holds its rubric and the language's style rules in the window - stable, needed every turn - while the file under review, its imports, and the module's prior review decisions load through tools on demand. The declaration lands in Section 2's recipe as a per-row freshness rule: the rubric row reads "pinned with the flow's version," the file row reads "re-read at task start." Declared, the hybrid is AI-P26 working as designed; held by habit, it is just-in-case retrieval with extra steps.

One advantage of retrieval over window-stuffing survives every capability generation: entitlement enforcement. Retrieved content can be permission-filtered per principal before it enters the window - a retrieval index scoped by access control serves each user only what they may see - while a shared long-context dump cannot filter what it holds; where corpora are access-controlled, AI-P26's economics compound with SC-G17 and SC-G31's classification duties.

## 3.2 Guardrails

Two failure shapes live here. AI-G78 handles the first: just-in-time shifts work from the prompt author to the runtime, and runtime exploration must be tooled, heuristics-guided, and cost-bounded like any other autonomous activity (CH-G7) - the freedom to fetch is not the freedom to wander. AI-A26 names the second: retrieval trusted past its freshness, where the agent reasons confidently over a snapshot the world has already moved past.

- **AI-G78** Runtime exploration is guided, not feral: agents navigating an information landscape just-in-time carry the tools and heuristics to do it well (search before load, broad before narrow, metadata as signal - naming conventions, hierarchy, timestamps - and stop conditions that bound exploration cost, CH-G7); retrieval infrastructure for pre-computed paths keeps AI-G13's engineering discipline (freshness, ranking, evaluation, attribution); and where retrieval quality is the bottleneck, measured agentic search (query iteration, source triangulation) is added to the pipeline rather than more chunks.
- **AI-A26 - The stale pre-fetch.** Pre-computed retrieval trusted as fresh and complete while the underlying corpus, schema, or task drifts - the agent reasons confidently over yesterday's snapshot. Remedy: AI-P26 just-in-time for volatile material; freshness requirements and refresh cadence in the assembly recipe (AI-G76); hybrid declarations for stable material.

Freshness requirements are set per component in the recipe (AI-G76) and verified empirically rather than assumed: sampled retrieval results are compared against the live source at the declared cadence, and drift found there is treated as an incident in the retrieval path, not as noise the prompt should learn to route around.

# 4. Long-Horizon Mechanisms

Work whose token count exceeds the window needs one or more of four mechanisms, chosen per task shape - not stacked by default: compaction (continuity within one evolving thread), structured note-taking (durable state outside the window), sub-agent isolation (compression through parallel fresh windows), and context resets (clean slates with structured handoffs). Cross-run persistence of learned knowledge is governed separately (AI-G54-55 canonical).

The four mechanisms trade differently, and the choice is a genuine selection rather than an ordering of preference:

| Mechanism | Coherence comes from | Standing cost | Chosen when |
| --- | --- | --- | --- |
| Compaction | A distilled continuation of the same thread | Lossy by nature; fidelity must be verified on real traces | The thread can continue on a summarized history |
| Structured note-taking | State written and read back outside the window | Write and read-back discipline on every session | State must outlive the window - across compaction, resets, and sessions |
| Sub-agent isolation | Fresh windows per exploration, condensed returns | Orchestration overhead and token multipliers | Exploration is parallelizable and read-heavy |
| Context reset | A clean window plus a structured handoff artifact | Handoff authoring and re-orientation | Compaction's continuity costs outweigh the reset's overhead |

## 4.1 Principles

The two principles state the governing idea from opposite ends. AI-P27 locates durable state outside the window - coherence is an artifact problem, not a memory problem - and AI-P28 accepts the lossiness of what stays inside: compaction is tuned and verified like a retrieval system because it destroys information whose value may only appear later. Between them they close off the two lazy defaults: hoping the window holds everything, and hoping the summary lost nothing that mattered.

- **AI-P27 - Long-horizon coherence is engineered state.** The window is working memory; durable state - plans, progress, decisions, open issues - lives outside it in artifacts the agent writes and reads back, so coherence survives compaction, resets, and session boundaries by design (AI-P22's harness principle applied to state; Vol 15 AI-G68-G70).
- **AI-P28 - Compaction is lossy and therefore governed.** Summarizing a window destroys information whose value may only appear later; compaction is tuned like a retrieval system - maximize recall of decision-relevant content first, then iterate for precision - and its fidelity is evaluated on real traces, not assumed.

## 4.2 Guardrails

The guardrails are ordered by increasing structural intervention. AI-G79 trims the window's contents and AI-G80 externalizes the state that must not be trimmed; AI-G81 changes the window's shape by partitioning exploration; AI-G82 renews the window outright. A flow reaches for the least intervention that keeps it coherent - trimming before externalizing, externalizing before partitioning, partitioning before renewing - and each step up is declared in the assembly recipe (AI-G76) rather than invoked ad hoc when a run feels stuck.

- **AI-G79** Compaction follows declared preservation and discard rules: decisions, unresolved issues, task state, and implementation intent are preserved; redundant tool outputs and superseded exploration are cleared first (tool-result clearing is the default low-risk lever, applied with placeholders noting what was removed); compaction prompts are tuned on real traces starting from maximum recall; and post-compaction behavior is verified (the agent can still cite the pinned facts and resume the plan) before compaction becomes routine on a flow.
- **AI-G80** Durable notes are structured, written by the agent, and read back on start: plans, progress records, and acceptance-criteria lists live outside the window in formats that resist accidental overwrite (structured over free prose where fidelity matters), are updated as work progresses, and are the first thing read at every session start (Vol 15 AI-G68); notes are working state, not a learning record - what persists across tasks is governed memory (AI-G54-55).
- **AI-G96** Durable notes carry a schema version: notes written under one harness or model generation must remain readable after an upgrade, so format evolution is a migration with a compatibility path, not a silent rewrite (AI-G80 governs note structure; this governs its stability across the upgrades that would otherwise orphan the note store).

The shape in miniature - six labeled fields a reader parses without the conversation that wrote them (representative, not a format mandate):

```text
plan:           migrate billing schema v2 to v3; sub-agents own table exploration
progress:       [done] table inventory  [active] enum-column mapping
decisions:      enums map to lookup tables, not CHECK constraints (2026-12-02)
open issues:    enum ordering for shipping tiers ambiguous - owner needed
next steps:     extract enum definitions; freeze mapping before any write
schema-version: notes/v1
```

Each field updates in place without rewriting the rest (AI-G80's overwrite resistance), each is parseable at session start (Vol 15 AI-G68's bootstrap), and the last line is AI-G96's: a note store that cannot state its own version cannot be migrated. Free prose carries the same content and buries it.

AI-G79 and AI-G80 manage content within one thread; AI-G81 and AI-G82 change the thread's structure. Isolation buys parallel fresh windows at the price of orchestration and distillation quality, and a reset buys clean attention at the price of a handoff - structural moves whose overhead must be justified by the task's shape, which is why Vol 15's delegation contracts (AI-G65-G67) and this volume's recipe (AI-G76) govern them instead of improvisation.

- **AI-G81** Sub-agent isolation is the declared compression mechanism: parallel sub-agents explore with full local context and return bounded, condensed distillations (their detailed trajectories stay isolated); the orchestrator's window holds plans, decisions, and distillations - not exploration bulk (Vol 15 AI-G65-G67 govern the delegation contracts and write discipline; AI-G20 governs topology).
- **AI-G82** Context resets carry handoff artifacts: a deliberate reset to a fresh window writes a structured handoff - state, decisions, open issues, next steps - before the old window is discarded, and the new window starts by reading it; resets are chosen when compaction's continuity costs (degradation, drift anxiety near window limits) outweigh the reset's overhead, and the choice is recorded in the assembly recipe (AI-G76).

A representative arc ties the four together: a migration run opens by writing its plan to a durable notes file (AI-G80), spends its early windows on sub-agents that explore the schema and return distillations (AI-G81), compacts cleared tool outputs as the thread grows (AI-G79), and at a day boundary resets with a structured handoff rather than resuming a degraded window (AI-G82) - the notes file being what makes each transition survivable.

## 4.3 Anti-patterns

The anti-pattern is the joint failure of all four mechanisms: information whose value was recognized only after it was dropped - in a compaction, a never-written note, an unmerged sub-agent return, or a discarded window. Its signature is retrospective rather than immediate: the loss surfaces as duplicated work or a contradiction the agent cannot explain, at which point the content is gone and only the mechanism that should have kept it can be repaired.

- **AI-A27 - The leaky handoff.** A compaction or reset that drops decisions and state silently, forcing the next window to reconstruct context from artifacts that were never written - the failure announces itself as duplicated work or a contradiction the agent cannot explain. Remedy: AI-G79 preservation rules; AI-G82 handoff artifacts; AI-P28 recall-first tuning.

# 5. History, Hygiene, and Cache Economics

Sections 2 through 4 decide what enters the window; this section governs what happens to it afterward. Three forces act on a window's contents over its life: history accumulates and must be trimmed by declared rule rather than by silent truncation, contamination enters and must be removed rather than tolerated, and ordering either earns cache discounts or forfeits them token by token. The forces share a theme - context quality is maintained in operation, not merely assembled at design time - and a common failure mode: each form of neglect is invisible in any single turn and expensive in aggregate.

## 5.1 Principles

AI-P29 is stated first because it inverts the usual instinct: the cheapest token is not the one omitted but the one already cached. Stability therefore carries financial value and volatile convenience carries a price, which reframes hygiene and history management from tidiness into cost engineering - with cache hit rate as the observable that tells the truth about both.

- **AI-P29 - Cache economics are context design.** Stable content (system instructions, tool definitions, reference material) ordered before volatile content, and append-only histories where the platform supports them, convert repeated tokens into cached tokens - an order-of-magnitude cost lever; cache hit rate is tracked and budgeted like any other economic metric (AI-G27), and an avoidable cache invalidation is a cost incident, not a rounding error.

## 5.2 Guardrails

The guardrails run from content quality to cost. AI-G83 rules the history's shape, AI-G84 rules its cleanliness, and AI-G85 converts what survives into cache savings - each an ongoing discipline attached to the flow's monitoring (AI-G15) rather than a one-time setup, because windows are regenerated continuously and so are their failure modes.

- **AI-G83** History is structured, not silently truncated: recency is explicit (recent, decision-relevant turns retained; stale bulk summarized), key facts and commitments are pinned where the platform allows, and truncation - when unavoidable - follows a declared rule that never amputates the middle silently (AI-G12 canonical; the amnesia archive AI-A6 is the failure mode); history growth is monitored alongside utilization (AI-G15).
- **AI-G84** Context is actively hygiened: failed tool outputs, dead-end explorations, and superseded drafts are pruned or explicitly marked as dead rather than left to pollute attention; retrieved content carries trust classification into the window (AI-P9, SC-G30) and poisoned or suspect context is quarantined - quarantined material is replaced from trusted sources and the incident is recorded, not left in place to keep degrading every downstream turn (SC-G43 containment discipline applied to context).

Hygiene and caching are the same discipline seen from two sides: pruning dead material improves attention, and keeping the surviving stable prefix byte-stable improves cost. Both depend on volatile content being identifiable and kept out of stable positions - a per-request timestamp that drifts into the prefix pays twice, once in cache misses and again in the churn the next turn must re-read.

- **AI-G85** Assembly is cache-aware: stable content is ordered first and kept byte-stable across calls (instructions, tool definitions, few-shot examples), volatile content (retrieved data, tool results, user input) enters last, histories append where supported rather than rewrite, and cache hit rate is monitored per flow (AI-P29); anything that injects a volatile value into the stable prefix - timestamps, per-request counters, re-ordered tools - is a defect against this statement; and so is hygiene that rewrites the prefix from its first changed byte - AI-G79's tool-result clearing is sequenced at cache breakpoints, with cleared entries replaced in place (placeholders, not removals) so a hygiene win does not convert the whole prefix into a cache miss.
- **AI-G97** Sharing cached prefixes across tenants is an isolation decision, not a caching detail: tenant material must not be recoverable from shared prefix state, the sharing boundary is reviewed under Vol 3's data-isolation rules before adoption, and the review is repeated when the cache topology or tenant mix changes (CH-G9's minimization applied to infrastructure-level reuse).
- **AI-A28 - The cache buster.** Per-call volatility injected into the prompt prefix (rotating timestamps, reshuffled tool lists, regenerated instructions) silently converting every call into a full-price call. Remedy: AI-G85 ordering discipline; AI-P29 monitoring.

One drifted timestamp, both costs. A per-request stamp - `report_as_of: 2026-12-03T09:14:22Z` - placed at the top of a 20k-token assembly: call one's prefix matches nothing cached, so every token bills full price, the visible cost. Call two regenerates the stamp, the prefix now differs at its first byte of variance, and the turn also pays churn: instructions, tool definitions, and reference material that should have been hits re-read at miss rates - the invisible cost, paid on every turn the stamp keeps moving. The repair is ordering, not omission (AI-A28's remedy): the stamp moves behind the stable prefix as the volatile entry it is, the prefix goes byte-stable (AI-G85), and hit rate per flow (AI-P29) shows the repair within one turn of the move.

Hit rate is the honest observable: a flow running at full price on every call is reporting that something volatile entered its stable prefix (AI-A28), and the repair is usually one moved value rather than a redesign - which is why hit rate is monitored per flow (AI-P29) rather than inferred from the bill after the fact.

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

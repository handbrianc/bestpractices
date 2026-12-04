# 1. Scope

This volume is the practice deep-dive for agentic engineering - the operating manual for the discipline Vol 7, Section 5 states at principle level (autonomy proportional to verified capability AI-P10, bounded loops AI-P11, delegated authority AI-P12, declared capability AI-G16, verified outputs AI-G22). It governs how agentic systems are architected, orchestrated, harnessed, tooled, and evaluated in production: which agent architectures earn their complexity, how multi-agent work shares context and confines writes, how long-running sessions make coherent progress, how the agent-computer interface is engineered, and how agent behavior is evaluated.

- Canonical boundary: Vol 7 Sections 5-6 own the core agency principles, capability declarations, MCP, and the judgment-model method; this volume owns the numbered practice statements and cites Vol 7 rather than restating it. Factory-level composition (worktrees, apply order, stage routing, flow discipline) stays in Vol 12 (DF-G39-G47); this volume owns the executor discipline the factory's stages run on.
- The durable stance: an agent is an LLM autonomously using tools in a loop; reliability at run length comes from engineered context, engineered tools, and engineered state - not from model quality alone. Smarter models reduce the prescriptiveness each practice needs; they do not remove the practices (Section 8).
- Evidence base: external guidance surveyed 2026-12 (Anthropic's building-effective-agents and long-running-harness work 2024-2026, Cognition's context-engineering principles and their 2026 multi-agent revision, OpenAI's agent-building guide, cloud-provider architecture guidance). Named patterns and products are representative instances of durable patterns (Vol 0, Section 1.1).
- Load this volume for: agent architecture or orchestration design, sub-agent or multi-agent topology work, agent-harness or session/workflow engineering, tool design for agents, agent evaluation work - alongside Vol 7 (always) and Vol 12 when the agent runs on a factory stage.

# 2. Architecture Selection: The Complexity Ladder

Agentic systems exist on a spectrum from a single model call with a well-crafted prompt to autonomous multi-agent fleets. Complexity has a standing cost - latency, tokens, coordination failures, opaque debugging - and must be justified, not assumed.

Each rung buys a capability and rents its cost permanently: coordination overhead, context duplication, and opaque debugging do not switch off on the turns that do not need them. The ladder therefore reads as a price list, and the trigger column names the only currency that buys a climb - an observed failure at the current rung:

| Rung | What it adds | Standing cost | Trigger that justifies the climb |
| --- | --- | --- | --- |
| Single call | One prompt, one response | None beyond the call itself | (baseline) |
| Augmented LLM | Retrieval, tools, memory | Tool latency, failure handling, result budgets | The call lacks knowledge or cannot act |
| Chained workflow | Fixed steps with programmatic gates | Pipeline construction and maintenance | Per-step reliability below the task's bar |
| Router | Input classified to a specialized path | Misrouting risk; one classifier to maintain | Different inputs need materially different handling |
| Parallelized sections / votes | Concurrent independent work, or confidence by voting | Aggregation logic; cost multipliers | Latency or confidence shortfalls at the prior rung |
| Orchestrator-workers | Dynamic decomposition and delegation | Coordination, context partitioning, write discipline | Subtasks unpredictable at design time |
| Autonomous loop | Model-directed step ordering and tool choice | Hardest to bound, debug, and evaluate | Even the decomposition resists prescription |

## 2.1 Principles

The two principles divide the selection problem along its axes. AI-P20 governs the vertical - how much machinery the task justifies, with named observed failure as the entry price for each rung - and AI-P21 governs the horizontal: once multiple agents exist, how their intelligence combines without their implicit decisions colliding. The evidence bar exists because climbing is cheap to justify in a design conversation and expensive to live with in production.

- **AI-P20 - Complexity is earned by failure, never by ambition.** The architecture ladder is climbed one rung at a time - single call, augmented LLM (retrieval, tools, memory), chained workflow, router, parallelized sections/votes, orchestrator-workers, autonomous loop - and each rung up requires a named, observed failure at the current rung (instructions not followed, tool overload, subtasks unpredictable at design time) recorded in the decision record (Vol 8 AR-G13). The right system is the simplest one that meets the task's verified requirements (CH-A7 applied to agency).
- **AI-P21 - One thread of decisions; intelligence is parallel, writes are serial.** Every action an agent takes carries implicit decisions (style, edge-case handling, patterns); parallel writers on coupled work make conflicting implicit decisions that no aggregator can reconcile after the fact. Additional agents contribute intelligence to a single writer's thread - read-only exploration, review, evaluation, synthesis - unless their write scopes are disjoint by design (AI-G65, AI-G66).

## 2.2 Guardrails

The guardrails are the ladder's audit trail and its two most common routes back down. AI-G62 makes the rung choice a reviewable decision record; AI-G63 and AI-G64 push work down the ladder - predictable steps to gated workflows, unmet agent-fit to deterministic code - and AI-A21 names the force pushing the other way: scale reads as ambition, so architecture drifts upward before failure justifies it.

- **AI-G62** The rung selection is recorded and reviewed: for every agentic system, the decision record names the chosen rung, the failure evidence that ruled out lower rungs, and the simpler design that was tried first; "the problem seemed big" is not failure evidence. Frameworks and agent SDKs are adopted through Vol 2 dependency discipline, and a framework that obscures the prompts and responses passing through it is disqualified for production debugging (AI-A24) unless its transparency is restored by tracing.
- **AI-G63** Predictable tasks run as workflows, not agents: where the steps are knowable at design time, LLM steps are orchestrated through predefined code paths with programmatic gates between them (output validated, budget checked, condition tested before the next step); the model-directed agent loop is reserved for open-ended problems where the required steps cannot be predicted. A gate between steps is deterministic code, not a prompt hope (AI-P1).
- **AI-G64** Agent-fit is validated before an agent is built: the use case has verifiable success criteria, a feedback loop that supplies ground truth (test results, tool responses, user confirmation), and value that clears the latency/cost premium of autonomy; if a deterministic solution - rules, a single call with retrieval, classical code - meets the criteria, no agent is built. Agentic systems are justified per workload, never as an architecture default (AI-G30 expansion gate applies).

The two checks answer different questions. AI-G63 asks whether the steps were knowable at design time; AI-G64 asks whether an agent is the right executor even when they were not - verifiable criteria, a ground-truth feedback loop, and value that clears the autonomy premium. A yes to the first question ends at a workflow; a no to the second ends at code, and either answer is cheaper than the rung above it.

- **AI-A21 - The premature swarm.** Reaching for multi-agent orchestration at the start - "it's a big task, so many agents" - paying coordination complexity, context duplication, and token multipliers before single-threaded failure was observed. Remedy: AI-P20's ladder with failure evidence per rung; AI-G63 workflows first.

A representative climb shows the discipline working: a classification ask starts as a single call; retrieval is added when answers begin citing stale facts; the flow becomes three gated steps once format drift appears; routing enters only when a new input class starts arriving weekly. Each rung was bought with a named failure, and the result is still a system a new engineer can trace in an afternoon.

# 3. Orchestration Patterns and Multi-Agent Discipline

The named patterns - prompt chaining, routing, parallelization (sectioning and voting), orchestrator-workers, evaluator-optimizer - are representative instances of durable coordination shapes (Vol 0, Section 1.1). They combine and customize; none is a prescription. What does not vary is the context discipline below.

## 3.1 Guardrails

Three guardrails operationalize AI-P21's single thread of decisions. AI-G65 governs what flows between agents - the decisions and their reasoning, not just the messages - because a shared decision log is what makes implicit choices detectable before they harden into conflicting writes. AI-G66 confines the writes themselves, and AI-G67 makes each delegation an explicit contract with an effort budget, so the pattern's economics stay intentional rather than incidental.

- **AI-G65** Context is shared, and shared as full traces, not as messages: every agent's action is informed by the relevant decisions and reasoning of the other parts of the system - the original task, the plan, the decisions taken so far - not just a handoff sentence; where full traces cannot fit, the decisions they carried are written down and passed (the decision log is the shared artifact, Vol 14 AI-G80). Conflicting implicit decisions between agents are detected (review against the decision log) and reconciled before writes merge.
- **AI-G66** Writes stay single-threaded by default: sub-agents are read-only (search, investigation, review, summarization) unless each write scope is disjoint by design or execution is serialized through one writer; a sub-agent that edits shared state declares its ownership boundary in the topology (AI-G20) and its writes are reconciled through the owning thread. Read-only sub-agents are the safe parallelism: their work compresses into returns without fragmenting decisions.

Read-only parallelism is the stable point of this discipline: sub-agents that explore, review, and summarize contribute intelligence without fragmenting decisions, and their returns compress into the orchestrator's window (Vol 14 AI-G81) instead of expanding it. Write access is the exception, declared in the topology (AI-G20) and reconciled through the owning thread - never a convenience taken mid-run.

- **AI-G67** Delegation is contracted and effort-scaled: every sub-agent delegation carries an objective, an output format, tool guidance, explicit task boundaries, and an effort budget proportionate to task complexity (simple fact-finding: one agent, few calls; complex work: divided responsibilities with named scope) - vague briefs produce duplicated or misdirected work; and the orchestrator's prompt embeds effort-scaling rules with guardrails against spiraling (spawning fleets for trivial queries, endless searching for nonexistent results). Orchestration patterns are justified per workload: multi-agent economics (token multipliers an order of magnitude above chat) require value that pays for them - heavy parallelizable read work, information exceeding one window, or specialization that improves tool selection; coordination costs rule them out elsewhere.
- **AI-G98** Delegation contracts state failure semantics: retry and timeout policy, what a partial return means and who reconciles it, and who owns the orphaned work when a sub-agent fails mid-task (AI-G67 contracts the happy path; this contracts the unhappy one) - a delegation whose failure mode is undefined converts one agent's error into an unrecoverable middle state (CH-G7's bounds apply to the delegation loop).
- **AI-G101** Sub-agent reporting is contract-bound like return values: what streams live (progress signals, interim findings) versus what arrives only at completion (the final structured result) is declared in the delegation contract - consumers that assume live reporting build on signals that may never come, and consumers that assume silence miss early failure (CH-P2's explicit contracts applied to the agent boundary).
- **AI-G100** Model selection applies within an orchestration, not only across pipeline stages: each sub-agent's model tier is a routing decision on the same evidence discipline as the fleet's (AI-P18, AI-G49-53) - capability matched to the sub-task, cost attributed per agent, and "inherits the orchestrator's model" is a default to justify, not a law.
- **AI-G102** Interactive agents declare ask-versus-proceed per decision class: which classes the agent proceeds on within its delegated bounds - reversible, in scope, evidence-backed (AI-P10, AI-P11, AI-G71) - and which it surfaces to the principal, with questions batched and assumptions stated rather than silently made. An agent that proceeds on everything is CH-A6's unbounded autonomy wearing a friendly face; one that asks about everything converts delegation into dictation; the split is part of the agent's declared contract (CH-P2) and is reviewed like any other contract term.

One delegation in full, as a contract block rather than a brief (representative, not a template):

```text
objective:  inventory every enum-typed column in the billing schema; return its valid values
output:     one line per column - table.column: value, value, ... - plus a total count; no prose
tools:      schema-inspection tool; metadata before sampling; no table-content queries
boundaries: schema inventory only - no migration proposals, no writes
effort:     at most ten tool calls; stop at the boundary and report
failure:    after two bounded retries, return what was inventoried and mark the rest unverified;
            the orchestrator reconciles partials - no silent gaps (AI-G98)
reporting:  progress signals every third column; the structured result only at completion (AI-G101)
```

The block sits in a stack, and the stack is the design: the system prompt (Vol 13 AI-G94) owns the standing strategy and the loop's bounds - effort scaling, stop conditions, the never-list - for every delegation the agent takes; the delegation prompt (AI-G67) owns exactly the per-task contract above; the harness (Vol 13 AI-G90) owns what prose cannot guarantee - the budget counter that halts the run, the schema check on the return. Each layer guarantees what it alone can; the block reads as one artifact a newcomer can reconstruct the delegation from.

A representative topology shows the discipline assembled: an orchestrator holds the plan and the decision log; two read-only sub-agents investigate independent areas and return condensations; a single writer integrates their findings and owns every shared-file edit. The system looks like three agents and behaves like one thread of decisions with extra eyes - which is the test any topology must pass.

## 3.2 Anti-patterns

The anti-pattern is the delegation-side failure of the same discipline: without a contract, parallel agents do not divide the work, they replicate it - or half of it, each assuming the other covered the remainder.

- **AI-A22 - The vague delegation.** Sub-agents dispatched with "research X" - they duplicate each other's work, misread the task, or overflow the orchestrator with unfiltered returns. Remedy: AI-G67's contract and effort scaling; AI-G66's read-only default.

# 4. Harness Engineering: Long-Running Agents

A harness is the engineered environment an agent runs in: session structure, state, checks, and handoffs. Long-running work spans many context windows; each new window starts with no memory, so the harness - not the model - carries continuity. Design it the way one designs on-call shift handovers: the incoming shift reads state and verifies health before touching anything.

## 4.1 Principles

AI-P22 states the section's bet: reliability across long runs is bought in the harness, not wished into the model. The principle is deliberately unglamorous - bootstrap scripts, progress notes, checkpoints, and exit states are plumbing - but plumbing is exactly what fails when a run spans windows, because every new window starts knowing nothing, and whatever continuity exists is whatever the harness wrote down. The bet also sets the review standard: a harness is reviewed for its failure behavior - what happens on a kill, a crash, a reset - not for its happy path.

- **AI-P22 - The harness is the product.** Session bootstrap, incremental progress, exit state, checkpoints, and handoffs are designed and tested properties of the agent system - as much a part of the deliverable as the agent's prompts and tools; an agent that makes progress only while its context is fresh is unfinished work, and coherence across sessions is achieved by structure (durable state, verified handoffs), not by hoping the model reconstructs intent from a summary.

## 4.2 Guardrails

The guardrails walk a session's lifecycle. AI-G68 opens the session from durable state, AI-G69 advances it in safe increments, AI-G70 survives interruption and deliberate renewal, and AI-G71 closes it against evidence. The order is the point: a session that boots wrong cannot progress safely, a session that exits dirty poisons the next boot, and the completion gate keeps the lifecycle honest at its only externally visible moment - the claim that the work is done.

- **AI-G68** Sessions bootstrap from durable state, never from memory or a bare task line: every session begins by reading the agent-maintained state (progress notes, plan, feature/task list), the revision history, and then running the baseline health check (the documented run-and-verify script) to confirm the environment was left whole - before starting new work. An agent that cannot cheaply re-derive "where am I and is everything working" will burn its window reconstructing context or build on a broken state.
- **AI-G69** Progress is incremental, committed, and exits clean: work advances one bounded unit at a time (one feature, one step), lands as versioned commits with descriptive messages, and every session ends with the environment in a state a peer could merge or continue from - no undocumented half-implementations, no uncommitted work, progress notes updated. (CH-P10 small reversible steps applied to agent sessions; DF-G40 worktree isolation where the agent runs on a factory stage.)

Incremental progress is also the harness's insurance policy: a session that lands one verified unit exits usefully even when the next unit fails, while a session that accumulates a whole deliverable in memory has nothing to hand over but its transcript. Clean exit states convert crashes from data loss into mere delay.

- **AI-G70** Interruption resumes from checkpoints; context resets carry handoff artifacts: long runs checkpoint durable state so restarts resume rather than begin again (AI-G19); when a run is deliberately reset to a fresh window, the reset is executed with a structured handoff artifact - state of the work, decisions taken, open issues, next steps - written before the reset and read at the next start; a reset without a handoff artifact is prohibited (it is a crash wearing a process costume, Vol 14 AI-G82).
- **AI-G99** Long-running harness sessions plan credential expiry: mid-run re-authentication is a designed checkpoint - sessions resume from checkpoints with fresh credentials (Vol 3 owns identity, rotation, and the secret boundary) rather than dying at hour nine or, worse, continuing on a cached secret that should have rotated.

A representative arc: a session boots, reads the plan and progress notes, runs the baseline health check, lands one feature as a reviewed commit, and is killed partway into the next; its replacement re-reads the notes, resumes from the checkpoint, and the interrupted unit is simply un-attempted rather than half-applied. Nothing in that arc required the model to remember anything.

- **AI-G71** Completion is evidence-gated by contract: acceptance criteria are declared before work starts in a default-FAIL structure (every criterion starts unmet) and flip to met only on observable evidence the harness can verify - test runs, command output, screenshots - never on the agent's narration that work "looks done"; where prompt adherence repeatedly fails, the gate moves into deterministic enforcement (harness checks, CI) rather than stronger wording. (CH-G8 operationalized at the agent loop; G71 is the completion-side twin of AI-G22's output verification.)

The completion gate is where harness engineering meets evaluation: AI-G71 supplies the structure the agent cannot override, and Section 5's fresh-context evaluator supplies the independent check on whatever the gate's evidence leaves subjective. Harness and evaluator fail in complementary directions - a weak gate accepts narration, a weak evaluator grades it - so they are reviewed together.

## 4.3 Anti-patterns

The two anti-patterns are mirror failures of the same missing structure: AI-A23 completes without it, declaring victory on narration, and AI-A24 attempts without it, betting the whole deliverable on one window's memory. Both read as enthusiasm in the moment and bill the next session for the difference.

- **AI-A23 - The premature victory.** An agent surveys visible progress, declares the project complete, and marks unchecked criteria passing - because nothing structural forced evidence. Remedy: AI-G71 default-FAIL contracts; AI-G72 fresh-context evaluation.
- **AI-A24 - The one-shot attempt.** Attempting the whole deliverable in one session or one window, then leaving the next session a half-implemented, undocumented state. Remedy: AI-G69 incremental progress; Vol 14 AI-G79 compaction and AI-G82 resets for horizon management.

# 5. Evaluation of Agents

Agent behavior is non-deterministic and path-dependent: two runs of the same task take different valid routes, so evaluation judges outcomes and process quality, not adherence to a prescribed path. AI-G32's evaluation strategy is canonical; this section states the practice.

## 5.1 Guardrails

Two guardrails and one closing loop. AI-G72 supplies the evaluator - independent, fresh-context, rubric-bound - and AI-G73 supplies the suite's shape: small and early, judging outcome and process, with human testing and production tracing alongside the automated layer. Outcome alone misses the pathologies - the dead-end loop that still landed a right answer - and process alone rewards busywork; the rubric carries both.

- **AI-G72** Evaluation is independent of authorship: the agent that built the artifact does not grade it - evaluation runs in a fresh context window (a separate agent or reviewer) that never saw the build conversation, grades against declared rubrics and hard thresholds, and its findings become the next work iteration's input; fresh context is not just independence, it is capability - attention unspent on the build history sees what the builder stopped seeing.

Independence is the load-bearing property: a builder grading its own work grades against its own narration, and a fresh-context evaluator sees the artifact without the story around it. What independence does not supply is breadth, which AI-G73 adds - outcome and process, automated and human, pre-release and production.

- **AI-G73** Agent evaluation starts small and covers outcome plus process: evaluation begins with a small set of realistic tasks (tens, not hundreds) the moment behavior exists - not after a "real" suite is built; rubric-based judges score open-ended outputs on declared dimensions (accuracy against sources, completeness, tool efficiency, cost) alongside deterministic verifiers where outputs are checkable; trajectories are reviewed for process failures (dead-end loops, misused tools, premature exits); human testing runs in parallel because it catches edge cases automated suites miss; and production tracing observes decision patterns - not conversation content (SC-G31 privacy) - to diagnose systemic failure modes.

Starting small is a sequencing rule with a reason: tens of realistic tasks find the failure classes that matter - the wrong tool, the premature exit, the ignored criterion - at a cost that permits the fix-and-rerun loop, while a large suite built before behavior exists encodes expectations the first iterations falsify wholesale. The suite earns its cost only when findings change artifacts, which the closing loop below states as the rule rather than the hope.

A rubric in miniature - AI-G73's dimensions, each assigned to the cheapest judge that can be trusted with it:

| Dimension | Judged by | Passing shape |
| --- | --- | --- |
| Accuracy against sources | Deterministic where checkable (tests, verified citations); judge-rated where open | Hard threshold: a failed check fails the run |
| Completeness | Judge-rated against the declared rubric | Rating band; a below-band score names the missing element |
| Tool efficiency | Deterministic counters over the trajectory: call counts, dead-end loops, retries | Threshold: bounded retries respected, no dead-end loops |
| Cost | Deterministic: tokens and wall-clock against the declared budget | Inside the budget (AI-P11) |

The assignment is the design decision: counters grade what they measure, the rubric-bound judge grades what they cannot, and a judge's ratings are hypotheses about quality - tuned on labeled outcomes, not settled by first instinct.

- Improvement loops close on the artifacts: when agents misuse a tool or misread a description, the fix lands in the tool or prompt (Vol 7 AI-G23, AI-G44; Section 6) with evaluation evidence - agents may draft these improvements, and drafts ship through the same review and versioning as human-authored changes (AI-P5, AI-G55: no unreviewed self-modification).

The loop in one walk: trajectory review (AI-G73) surfaces a pattern - the agent passes free-text dates to the search tool, receives malformed results, and retries until the run's budget absorbs the loop. The diagnosis indicts the interface, not the wording, so the fix lands in the tool: a constrained date parameter and a structured unparseable-date error (Section 6, AI-G75), not louder exhortation in the prompt. The suite re-runs; the loop disappears from the trajectories and cost per task falls with it. The change ships on that before/after - the evidence is the adoption record, and the agent's draft of the fix passed through the same review and versioning as a human-authored change (AI-P5, AI-G55).

AI-G72 and AI-G73 are one evaluation with two properties, and each catches what the other misses. Independence (AI-G72) buys freedom from narration bias: a fresh-context evaluator inherits no story about why the artifact works, so it catches the confident gap - the criterion explained away, the edge case the build conversation talked past. Breadth (AI-G73) buys outcome plus process across suites, human testing, and production tracing: it catches the mirror failure - the artifact that passes its narrow check while the trajectory shows the dead-end loop or misused tool that fails on the next task. Independence without breadth grades narration cleanly and misses process rot; breadth without independence grades the builder's story fluently. Reviewed together they are one gate; either alone is half of one.

# 6. Tool Engineering: The Agent-Computer Interface

Tools are the contract between the deterministic system and the probabilistic agent - the agent's hands and eyes. They are prompts for behavior as much as APIs for execution: the agent routes on names, descriptions, and parameter shapes (Vol 7 AI-P13, AI-G23, AI-G42-G46 own the MCP governance; this section owns the interface-design practice).

## 6.1 Principles

AI-P23 extends CH-P2's explicit-contract discipline to the agent boundary, and the comparison to human interface work is literal rather than rhetorical: an agent reads names, descriptions, and parameter shapes the way a user reads a form, and routes on them. The stakes run higher than with a human user - the agent has no common sense to fall back on when a tool misleads it, so an interface defect becomes a behavior defect at full execution speed.

- **AI-P23 - The agent-computer interface is engineered with human-interface rigor.** Invest in tool design what is invested in human UX: tools that return high-signal results, parameters that make mistakes hard, and descriptions written for a capable newcomer; tool ergonomics routinely moves task performance more than prompt tuning, and a tool an engineer cannot unambiguously assign to a situation is a tool an agent will misuse.

## 6.2 Guardrails

The guardrails work at two scopes. AI-G74 curates the set - which tools exist, how they are named, what they cover - and AI-G75 engineers each member: parameter types, result shapes, and error messages. AI-A25 names the diagnostic that indicts the interface when misuse repeats anyway.

- **AI-G74** Tool sets are minimal, task-shaped, and non-overlapping: tools consolidate chained or related operations into task-shaped units (search over exhaustive listing; "schedule event" over "list users" plus "create event"), return the information an agent needs to act rather than raw internal representations, and are namespaced by capability so intent is legible; every tool earns exposure by task demand and governance review (AI-G16, AI-A9's tool dump is the anti-pattern); if a human engineer cannot say which tool applies in a situation, the set is redesigned before the agent is blamed.
Set-level and per-tool design fail differently, and the second failure is the more expensive: an overlapping set confuses tool choice once, while a careless parameter or an opaque error converts a single mistake into a retry loop that spends the run's bounded budget (AI-P11) on the wrong path.

- **AI-G75** Tool interfaces are poka-yoke and self-correcting: parameters use constrained types and unambiguous names (typed enums over free text, absolute over relative references, semantic identifiers over opaque ones), results are token-engineered and high-signal (pagination, filtering, verbosity controls; Vol 7 AI-G43 canonical for result budgeting), and errors return structured, actionable messages that state the specific fix so the agent's bounded retry (AI-P11, AI-G45) corrects course instead of thrashing - an opaque error converts one failure into a loop.
- **AI-A25 - The blame-the-model tool.** A tool whose descriptions, parameters, or result shapes drive repeated misuse, reported as "the model is unreliable" while the interface that induced the errors ships unchanged. Remedy: AI-P23 rigor; AI-G74/G75 redesign; AI-G73's evidence (tool-call metrics and failure transcripts) as the diagnosis source.

A representative redesign: a search tool that returns raw pages of internal records becomes one that takes a semantic identifier and returns a compact, decision-ready result, with errors that name the closest valid match instead of a stack trace. Three interface changes, no model or prompt change, and a whole class of misuse removed - which is why tool-call metrics and failure transcripts (AI-G73) are read as interface evidence before the model is blamed.

The description earns its keep before/after. Before: `search_records - Powerful, flexible search across all your records. Blazing fast.` After: `search_records - Finds billing records by customer ID or invoice number. Use for retrieving a specific record's values; do NOT use for aggregate counts (summarize_records) or schema discovery (describe_schema). NOT_FOUND is terminal - verify the identifier; RATE_LIMITED is retryable - back off per the retry guidance.` The first is a feature page; the second routes - it names the situations, the neighbors, and the failure shapes a model navigating by prose actually consumes.

# 7. Agent Adherence Checklist

- [ ] AI-C16 My architecture sits on the lowest rung that meets verified requirements, and the failure evidence for every rung above it is recorded (AI-P20, AI-G62).
- [ ] AI-C17 Predictable steps run as gated workflows; the autonomous loop is reserved for genuinely open-ended work (AI-G63), and agent-fit was validated: success criteria, ground-truth feedback, value over cost (AI-G64).
- [ ] AI-C18 Every sub-agent is read-only or owns a declared disjoint write scope; shared-artifact writes flow through one thread (AI-P21, AI-G66).
- [ ] AI-C19 My delegations carry objective, output format, tool guidance, boundaries, and effort budgets; effort-scaling rules are in the orchestrator's prompt (AI-G67).
- [ ] AI-C20 Context passed between agents includes the decisions, not just the messages; conflicting implicit decisions were reconciled before writes (AI-G65).
- [ ] AI-C21 My session bootstrapped from durable state and a passing baseline health check before new work (AI-G68).
- [ ] AI-C22 Progress landed incrementally, committed, with a clean-state exit and updated notes (AI-G69).
- [ ] AI-C23 Interruptions resumed from checkpoints; any context reset wrote and consumed a structured handoff artifact (AI-G70).
- [ ] AI-C24 My completion claims are evidence-gated: criteria started FAIL and flipped only on verifiable evidence, and an independent fresh-context evaluation ran (AI-G71, AI-G72).

# 8. Extensibility and Cross-References

- Agent capability expands faster than any document cycle: the constants are the complexity ladder with failure-earned rungs (Section 2), the single-thread-of-decisions discipline (Section 3), the engineered harness (Section 4), evidence-gated completion (Section 4.2), interface-grade tooling (Section 6), and independent evaluation (Section 5). New orchestration shapes (asynchronous fleets, agent negotiation, learned tool generation) extend Section 3 additively with evaluation evidence per the charter's extensibility rules (Vol 0, Section 3.4).
- Standing assumptions this volume records: model capability reduces needed prescriptiveness (harness scaffolding is re-simplified on model upgrades - deliberately, with evaluation, never silently); sub-agent context passing may one day be model-native - until then AI-G65/G66 govern.
- **Cross-references:** core agency principles (capability, bounds, delegated authority, progressive autonomy) - Vol 7, Section 5; MCP tool governance and token-engineered results - Vol 7, Section 6; agent identity, sandboxing, red-team - Vol 3; durable workflow orchestration and delivery semantics - Vol 6; machine-authored test verification and QA gates - Vol 10; context assembly, compaction, notes, resets, and cache economics - Vol 14; prompt and delegation-prompt engineering - Vol 13; factory stage execution, worktrees, apply order, and model routing - Vol 12, Sections 2.3-2.5; human-method sources - companion volumes (advisory, Vol 0, Section 2.5); precedence, tiers, exceptions - Vol 0.

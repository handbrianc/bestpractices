# 1. Scope

This volume governs engineering with large language models and AI agents: LLM-based system design, prompt engineering, context engineering, agentic engineering, the Model Context Protocol (MCP), and Jevons-type decision models - the economics of the paradox and the System One judgment models (Jev/Kev) used as decision gates. It is model-agnostic and provider-agnostic; specific models, providers, and agent frameworks are representative instances of durable patterns.

- The foundational stance: **AI components are untrusted, probabilistic, non-deterministic collaborators inside otherwise deterministic systems.** Every control in Volumes 1-6 applies to AI systems; this volume adds what AI changes.
- All model output is untrusted input (SC-G29): it may be wrong, poisoned, or manipulated, and it must never be the only gate before a consequential action.
- Pairs with **Vol 3, Section 7** (AI security), **Vol 2, Section 9** (models as dependencies), **Vol 6** (eventing for agent coordination), **Vol 5** (embedding/vector stores).
- Practice deep-dives: **Vol 13** (prompt engineering practice), **Vol 14** (context engineering practice), **Vol 15** (agentic engineering practice). Those volumes own the numbered practice statements for their topics and cite this volume as canonical; this volume's Sections 3-5 remain the canonical core, and its statements take precedence on conflict (Vol 0, Section 3.1).

# 2. LLM-Based System Design

An LLM-based system is an ordinary engineered system with one unusual component: a stochastic function behind an API, whose behavior shifts with every model version and whose failure modes are fluent rather than obvious. The statements in this section fix where that component sits. Three principles establish the stance - deterministic edges around a probabilistic core, the model held as a managed dependency, and variability treated as a design input; five guardrails then operationalize the stance at the boundaries where model meets system. The failure trajectory they prevent is consistent: a prototype in which the model quietly becomes the correctness path, until the first provider-side change, drift event, or adversarial input turns into an outage no on-call engineer can reason about.

## 2.1 Principles

- **AI-P1 - Determinism at the edges, probability in the middle.** Validate inputs deterministically, apply the model where its strengths (language understanding, synthesis, judgment over ambiguous input) genuinely pay, then enforce outputs with deterministic checks. Systems where the model sits on the critical path of correctness without verification are mis-designed.
- **AI-P2 - The model is a dependency, not an oracle.** It has a version, an owner, evaluation results, known failure modes, and a replacement plan (Vol 2 applied; DS-G26-28).
- **AI-P3 - Design for variability.** Two runs may differ; the system's guarantees come from what wraps the model (schemas, validators, retries, fallbacks), not from the model itself.

The three principles read as a placement decision in sequence. AI-P1 locates the model - valuable where language understanding is the hard part, dangerous where correctness cannot be verified after the fact. AI-P2 governs how it is held once placed: versioned, owned, evaluated, and replaceable, exactly like any third-party dependency (Vol 2). AI-P3 accepts the consequence of that placement: since the model cannot promise repeatability, every guarantee the system makes must be manufactured by what surrounds it. Read together they invert the prototype instinct - rather than asking what the model can do and building on hope, they ask what the system must guarantee and insert the model only where it pays for itself.

One placement decision is common enough and expensive enough to carry its own principle: once the model earns its place, how is it adapted to the task?

- **AI-P33 - Choose the least invasive adaptation that meets evaluated quality.** Prompt and context engineering first (Vols 13-14), retrieval-supplied knowledge second, fine-tuning or custom weights only when evaluated evidence shows the capability gap survives both - every adaptation layer is a versioned, evaluated artifact with an owner and an upgrade path (AI-P2, AI-P5; Vol 2, Section 9), and invasiveness compounds across model upgrades, because each layer re-enters AI-G93's re-verification.

## 2.2 Guardrails

The guardrails below are the boundary apparatus that makes AI-P1 operational. AI-G1 pins a contract at each model-facing edge, AI-G2 prices every call, AI-G3 keeps the provider swappable, AI-G4 plans the degradation path before it is needed, and AI-G5 tames sampling variance where stability matters. They bite hardest on the assumption most teams leave implicit: that the model will emit something parseable, on time, at the expected cost, on every call.

- **AI-G1** Every model-facing boundary has a contract: typed input structure, constrained output schema (structured outputs/JSON schema/validation), and declared failure behavior when the model violates the contract (retry, repair, escalate, fall back).
- **AI-G2** Model calls carry explicit budgets: token limits, cost ceilings, latency budgets, and timeouts - recorded like the SLOs of Vol 4, Section 8 (CH-P11 for tokens).
- **AI-G3** Provider abstraction is an architectural boundary: model-specific quirks are isolated behind a thin adapter layer; switching providers is a configuration decision, not a rewrite. (Do not abstract away capabilities that differentiate providers; abstract the interface, not the advantage.)
- **AI-G4** Fallback chains are designed, not improvised: primary model - alternate model - degraded mode (rule-based, cached, human). Every chain states its quality expectation at each rung.
- **AI-G5** Non-determinism is controlled where it matters: sampling parameters are configuration with stated rationale where the provider still exposes them (providers increasingly do not - Anthropic removed temperature and top-p/top-k from its API in October 2026), and stability comes from pinning the model snapshot (AI-G93), constraining outputs structurally (AI-G1), and verifying outputs regardless - never from assuming repetition implies determinism.
- **AI-A1 - Model-in-the-critical-path.** A feature that fails when the model fails because no deterministic fallback exists. Remedy: AI-P1 structure plus AI-G4 fallbacks.
- **AI-A2 - Prompt-embedded logic.** Business rules that exist only in prose inside a prompt. Remedy: move invariant rules into deterministic code; prompts express judgment, not law (Section 4.3).

A representative failure shows why the apparatus is not optional. A ticket-classification flow returns free text that a downstream service parses with a fixed pattern; it works for months because the model happens to be consistent, then a provider-side update shifts the phrasing, the pattern matches nothing, and tickets silently route to a default queue. Nothing in the repository changed - the dependency did. AI-G1's declared failure behavior is what converts that event from silent misrouting into a bounded repair loop, and AI-G2's budgets are what cap the repair loop's cost.

# 3. Prompt Engineering

Prompt engineering is the discipline of specifying behavior for a probabilistic executor: what counts as success, what the input looks like, what the output must satisfy, and what to do at the boundaries.

## 3.1 Principles

Three principles define what kind of artifact a prompt is. AI-P4 frames it as a specification: the model is the executor, the prompt is the contract, and imprecision in the contract is a defect in the interface. AI-P5 assigns the artifact a home - version control, review, ownership - with the same standing as code. AI-P6 supplies the acceptance test that makes change safe. The order is causal: a prompt treated as a wish cannot be reviewed (AI-P4 fails), cannot be owned (AI-P5 fails), and cannot be safely changed (AI-P6 fails) - which is exactly how prompts rot into the sacred-prompt anti-pattern of Section 3.2.

- **AI-P4 - A prompt is an interface specification, not a wish.** It states role, task, inputs, constraints, output contract, and failure handling with the same precision an API contract demands (CH-P2 applied to the model boundary).
- **AI-P5 - Prompts are code artifacts.** Versioned, reviewed, tested, owned, and changed through the same pipelines as software - never edited live in a console and left undocumented (IR-G1 spirit at the prompt level).
- **AI-P6 - Evaluate before you trust.** A prompt without an evaluation set and acceptance criteria is unreviewable and unreleasable (CH-G8: claims of success carry evidence).

## 3.2 Guardrails

Five guardrails turn the principles into release discipline: AI-G6 makes the prompt a governed artifact, AI-G7 enforces its output contract mechanically, AI-G8 assumes the input side may attack, AI-G9 curates the examples that teach the model, and AI-G10 demands evaluation evidence for every change. The unnumbered composition rule that follows is the structural counterweight to all five: when a prompt accretes jobs, no guardrail can localize a regression, because every change potentially touches every job. Splitting focused steps with checkpoints restores testability; accretion destroys it.

- **AI-G6** Production prompts live in version control with: purpose, owner, version history, linked evaluation results, and change rationale; "the prompt" is as real an artifact as "the schema."
- **AI-G7** Output contracts are enforced mechanically: structured output modes, schema validation, rejection and repair loops with bounded retries - the model's prose is never parsed by hope (SE-G6 at the model boundary).
- **AI-G8** Instructions and data are separated structurally (delimiters, message roles, quoted blocks); the prompt assumes untrusted text may contain adversarial instructions (SC-G30) and states how such attempts are neutralized or detected.
- **AI-G9** Few-shot examples are curated, versioned, and diverse: they teach format and judgment; they are kept free of real personal data (CH-G9) and reviewed like any other test fixture.
- **AI-G10** Prompt changes ship with evaluation evidence: before/after scores on the task's eval set, plus regression checks for adjacent tasks sharing the prompt.
- Decompose complex prompts: one prompt with ten jobs loses to a pipeline of focused steps with checkpoints; compose capabilities, do not accrete monoliths (SE-G1 at the prompt level).
- **AI-A3 - The sacred prompt.** A working prompt nobody dares change because nothing tests it. Remedy: AI-P6 evaluation set as the license to evolve.
- **AI-A4 - Format-by-example-only.** Consumers parse what the model happens to emit. Remedy: AI-G7 mechanical contracts.

## 3.3 Prompt Structure Discipline

This section is deliberately thin. Prompt-structure discipline - ordering, schema statements, ambiguity handling, verification closers - is practice material with a technique canon of its own, so its numbered statements are owned and evolved in **Vol 13**. The bullets below carry the durable summary and the extension rule; anything deeper - technique selection, template policy, prompt ops - belongs to Vol 13, and this section should not grow to restate it.

- State role and scope; define success and failure explicitly; specify output schema and a canonical failure output; place stable instructions before volatile content; keep the instruction block invariant as data changes (Section 4.2); instruct on ambiguity ("if information is missing, do X") rather than leaving it undefined; and close with a verification instruction only where observation shows the model missing the contract ("check your output against the schema; if unresolvable, emit the defined failure") - an unconditional closer can induce over-verification on strong reasoning models, so the closer is a rung applied on evidence (Vol 13, AI-G87) and enforcement stays in the harness (AI-G90).
- Prompt patterns are additive to this series: new techniques (reasoning scaffolds, self-critique loops, tool-format hints) enter through Section 12 extensibility with evaluation evidence, not folklore.
- Numbered practice statements for prompt structure and the technique canon: **Vol 13** (AI-G86-G94; AI-G87 is this section's discipline in numbered form - the practice volume owns the statements, this section stays the summary).

# 4. Context Engineering

Context engineering is the management of everything in the model's working memory: instructions, retrieved knowledge, tool results, conversation history, and state - what enters, what stays, what leaves, in what form, at what cost.

## 4.1 Principles

The three principles define context as a managed resource rather than a feed. AI-P7 gives it an owner, a budget, and a garbage-collection strategy - the real-time-memory analogy is exact, because unbounded context growth degrades the way unbounded heap growth does, just more gradually and more expensively. AI-P8 sets the quality bar: curation over accumulation, with retrieval quality measured rather than assumed. AI-P9 sets the security posture: context is an ingress point, and every assembly step is a trust decision (SC-G30, CH-G4). Vol 14 owns the practice techniques - assembly, just-in-time retrieval, compaction, cache-aware design - while these statements hold the invariant that survives tooling churn.

- **AI-P7 - The context window is a scarce, expensive resource managed like memory in a real-time system.** Every token competes for attention and cost; context has an owner, a budget, and a garbage-collection strategy (CH-P11, CH-P7 applied to attention).
- **AI-P8 - Relevance beats volume.** The right 2,000 tokens outperform the available 200,000; retrieval quality is engineered, not hoped for (measure it - Section 8).
- **AI-P9 - Context is untrusted until classified.** Retrieved documents, tool outputs, and user content are inputs with provenance and trust levels (SC-G30, CH-G4).

## 4.2 Guardrails

The guardrails operationalize the principles as declarations a reviewer can check. AI-G11 makes the assembly recipe itself a versioned artifact, AI-G12 and AI-G13 govern the two flows that fail most often in practice - history management and retrieval - and AI-G14 and AI-G15 make the security and capacity consequences observable instead of emergent. The anti-patterns name the two directions this fails in: the kitchen-sink dump pays cost and confusion for redundancy, and the amnesia archive pays speed for silently discarded decisions.

- **AI-G11** Every AI flow declares its context assembly: which components (system instructions, retrieved chunks, tool results, history), their budgets, their trust levels, and their freshness requirements - the assembly recipe is versioned with the flow.
- **AI-G12** Conversation history is managed deliberately: summarization/compaction strategies with stated information-loss tolerance, pinned key facts, and explicit truncation rules; silent middle-of-context truncation is a designed-against failure.
- **AI-G13** Retrieval pipelines are engineered systems: chunking strategy fit to content, indexing/refresh cadence, query rewriting where it measurably helps, ranking with evaluation, and citation/attribution of sources into the output (DA-G22 quality assertions applied to retrieval).
- **AI-G14** Sensitive data obeys classification on the way into context: minimization, pseudonymization, and provider-retention review (SC-G31, CH-G9); prompts and their logs are data stores with retention policy.
- **AI-G15** Context windows are monitored: utilization, overflow events, and degradation signals (ignored instructions, lost references) are tracked; overflow behavior (compaction, rejection, fallback) is defined, not emergent.
- **AI-A5 - Kitchen-sink context.** Dumping everything possibly relevant "so the model has it all" - paying cost and confusion for redundancy. Remedy: AI-P8 relevance engineering with measured recall.
- **AI-A6 - The amnesia archive.** Long histories compacted so aggressively that decisions made earlier are silently forgotten mid-task. Remedy: AI-G12 stated loss tolerance plus pinned state.

The overflow case deserves its concrete shape: an agent run accumulates tool output until the window fills, the harness truncates the middle, and a key constraint or a mid-task decision silently disappears. The run continues - fluently, confidently, wrongly - which is what makes context overflow dangerous: it produces plausible output rather than an error. AI-G15's requirement that overflow behavior be defined is therefore a correctness control, not a capacity nicety.

## 4.3 Cross-Run Memory

Cross-run memory is where context engineering stops being a per-request concern and becomes data governance. AI-G54 treats persistent memory as a governed data system - owner, schema, retention, provenance, periodic re-evaluation of whether remembered material still helps. AI-G55 bounds what an agent may teach itself: the write path is reviewed, corrections supersede rather than silently delete, and unreviewed self-modification of prompts or skills is prohibited outright. AI-A18 names the failure when review-before-influence is skipped: yesterday's bad run quietly becomes today's standing assumption.

- **AI-G54** Persistent agent memory (knowledge bases, learned preferences, run histories) is a governed data system, not an emergent cache: it has an owner, a schema, retention and classification rules (DA-G1, CH-G9), provenance for what was learned from which run (AI-G21), and periodic evaluation of whether remembered material still improves task outcomes - memory entries are hypotheses with expiry, not truths (DA-G22 quality discipline; Vol 5 applies).
- **AI-G55** Learning across runs is explicit and bounded: what an agent may write back (verified outcomes and evidence bundles only - Vol 12 DF-G24), who reviews learned content before it influences future runs, and how a bad lesson is recalled (correction entries supersede; silent deletion is prohibited - DA-G26 spirit). Unreviewed self-modification of agent instructions or skills is prohibited: prompts and skills are versioned artifacts changed through their own pipelines (AI-P5).
- **AI-A18 - The haunted memory.** Yesterday's failed run poisons today's decisions through unreviewed learned content. Remedy: AI-G54 provenance and expiry; AI-G55 review-before-influence.

# 5. Agentic Engineering

An agent is a system that pursues goals through an observe-think-act loop, using tools, with some degree of autonomy. Agentic engineering is the discipline of granting that autonomy deliberately: capabilities, bounds, verification, and accountability.

## 5.1 Principles

Three principles convert autonomy from an impression into a grant. AI-P10 makes it earned and proportionate: verified capability on a reversible action class, and nothing beyond that class. AI-P11 bounds every loop before the first iteration - steps, cost, wall-clock, termination conditions - because a run that discovers its own limits at runtime has already exceeded them. AI-P12 makes the actor attributable: an agent runs as an identity with scoped permissions, never as an anonymous capability. The sequencing is the point; identity and bounds are prerequisites for granting capability, not retrofits after a misbehavior.

- **AI-P10 - Autonomy is granted in proportion to verified capability and reversibility.** An agent earns autonomy for an action class by demonstrating reliable performance on it; irreversible or high-consequence actions stay human-gated regardless of demonstrated skill (CH-P6, CH-P12, Vol 0 tiers).
- **AI-P11 - The loop is bounded; the exit is defined.** Every agent run has maximum steps, maximum cost, maximum wall-clock, and explicit termination conditions (success, failure, escalation) - before the first iteration (CH-G7).
- **AI-P12 - Agents act under delegated authority.** They run as identities with scoped permissions; every action is attributable (which agent, which run, which tool, on whose authority); there is no anonymous agency (SC-G32, SC-G22).

## 5.2 Guardrails

The guardrails form four layers of control around a run. AI-G16 and AI-G17 define what the agent may do and how narrowly its tools allow it; AI-G18 and AI-G22 gate what happens when it acts on consequential systems; AI-G19 and AI-G21 make the run durable, inspectable, and auditable; AI-G20 governs what happens when agents invoke agents. The sandbox rule covers the flow where untrusted content reaches tools, and the anti-patterns name the outcome of skipping layers: capability without bounds, and capability without ownership.

- **AI-G16** Agent capability is declared per agent: the tool list, the data it may read/write, the actions it may take autonomously, and the actions requiring confirmation - reviewed and versioned like IAM policy.
- **AI-G17** Tools are least-privilege by construction: narrow scope, parameter validation, rate limits, and dry-run modes for consequential operations; an agent's tools never exceed what its task class justifies (SC-P4 applied to agency).
- **AI-G18** Consequential actions (spend, deletion, external communication, code deployment, permission changes) require confirmation gates, dual control in Tier 0, or progressive autonomy (observe-mode before act-mode).
- **AI-G19** Agent state and progress are durable and inspectable: plan, completed steps, pending decisions, and cost-so-far are persisted so runs survive restarts and can be audited or resumed (EV-P7 applied to agency).
- **AI-G20** Multi-agent systems declare their topology: who may invoke whom, loop-prevention rules, result-aggregation ownership, and a single accountability point per run. Emergent agent-to-agent recursion without bounds is prohibited.
- **AI-G21** Every agent run emits an audit trail: goal, plan, tool calls with parameters and results, model calls with versions, decisions, and outcome evidence (CH-G8, SC-G25 at the agent level).
- **AI-G22** Agent outputs are verified before they become inputs to consequential systems: tests for code, validation for data, review queues for communications - trust is earned by evidence per action class, never granted wholesale.
- Sandbox tool execution for untrusted content flows (SC-G29): model-directed file/network operations run in bounded environments; prompt-injection via tool results is assumed attempted (SC-G30).
- **AI-A7 - The infinite intern.** An agent with broad tools, no bounds, "figuring it out" - admired until the bill or the incident. Remedy: AI-P11 bounds, AI-G16 capability declaration.
- **AI-A8 - Agent sprawl.** Dozens of agents with overlapping capabilities and no ownership. Remedy: registry, owners, and retirement reviews (DA-G1 spirit at the agent level).

AI-G22's per-action-class rule exists because agent reliability is not uniform. The same agent may be near-perfect at drafting documentation and unreliable at database migrations; granting trust wholesale forces a bad trade between gating everything (the agent becomes unusable) and gating nothing (the migration risk goes unmanaged). Class-level evidence lets the trade be made per risk, and progressive autonomy (AI-G18) is the mechanism that accumulates the evidence.

## 5.3 Skill Engineering and Naming Conventions

A **skill** is a packaged, versioned, reusable unit of agent capability: instructions, domain rules, scripts/tools, and reference material composed to perform a class of tasks reliably. Skills are to agents what libraries are to applications (Vol 2 applies in full - DS-G1 adoption records, DS-G6 tiering, DS-G8 pinning, DS-G26 model/dataset cousins).

- **AI-P17 - Skills are products with engineering discipline.** A skill has an owner, a version, a contract (what it does, what it requires, what it produces), an evaluation suite, and a lifecycle - publish, evaluate, deprecate (AI-P5 artifact discipline applied to capability itself).
- **AI-G38** Skill packaging is explicit and versioned: manifest with name, semantic version, description, dependencies (tools, models, other skills), input/output contracts, and bounded resource policy (CH-G7); installed skills are pinned by version/digest; "latest" is not a version (DS-G27).
- **AI-G39** Skill content is layered: **progressive disclosure** - compact entry instructions (always loaded), reference material loaded on demand, scripts/tools invoked when needed; token budgets declared per layer (AI-G11) so a skill's footprint is engineered, not accidental.
- **AI-G40** Skill behavior is evaluated before release and on every change: task suites with acceptance thresholds, adversarial inputs, and regression evidence (AI-G32 applied at skill granularity; CH-G8).
- **AI-G41** Skill portability: content avoids provider-specific idioms where feasible; provider-specific variants are separate, clearly named variants, not silent overrides (AI-G3 adapter principle applied to skills).

The guardrails above govern a skill's substance - packaging, layered disclosure, evaluation, portability. The naming conventions below govern its surface: the registry grammar that lets humans and agents find, cite, and pin the right capability without ambiguity. Both halves are load-bearing - a well-engineered skill with a colliding name is as unusable as a well-named skill with no evaluation evidence.

- Skill **naming conventions** (the registry grammar): skills are named `<domain>-<taskclass>-<variant>` in lowercase kebab-case (representative: `code-review-security`, `data-model-review`, `incident-triage-v2`); the name is stable, the version is metadata, never part of the name; variants are explicit (`-v2`, `-pro`, `-lite`); aliases prohibited (one skill, one canonical name; renamed skills deprecate the old name with a pointer per SE-G16/DA-G26 discipline); a skill registry entry binds name, owner, version, contract summary, and evaluation status (AR-G8 front-door document at skill granularity).
- **AI-A13 - The kitchen-sink skill.** One skill covering "everything about code" that dilutes instructions and confuses activation. Remedy: task-class decomposition per the grammar above; compose skills in agents, do not accrete them (AI-P10 capability-proportional autonomy).
- **AI-A14 - The undocumented skill.** Installed from a marketplace and trusted because it is listed. Remedy: Vol 2 evaluation before adoption (DS-G18); registry binding (AI-G38); evaluation evidence (AI-G40).

## 5.4 Agent Lifecycle

Section 5.2 governs a single run; this section governs the agent as a managed artifact across its whole life. The phases compress to one line, and the paragraphs after it complete the reasoning each phase carries.

- Define: goal class, capability declaration (AI-G16), bounds (AI-P11), evaluation tasks. - Build: tools with contracts, prompts as artifacts, durable state. - Evaluate: task suites including adversarial cases (Section 8). - Release: progressive autonomy (observe - suggest - act with confirmation - act within bounds). - Operate: run telemetry, cost dashboards, incident drills for runaway loops. - Retire: capability reviews on cadence; agents that no longer earn their operational cost are decommissioned (CH-A7 remedy).
  - *Unpacked, one phase per line:*
    - **Define:** goal class, capability declaration (AI-G16), bounds (AI-P11), evaluation tasks.
    - **Build:** tools with contracts, prompts as artifacts, durable state.
    - **Evaluate:** task suites including adversarial cases (Section 8).
    - **Release:** progressive autonomy (observe - suggest - act with confirmation - act within bounds).
    - **Operate:** run telemetry, cost dashboards, incident drills for runaway loops.
    - **Retire:** capability reviews on cadence; agents that no longer earn their operational cost are decommissioned (CH-A7 remedy).

One interlock holds the six together: each phase applies Section 5's controls to the artifact at a new point in its life, so authority at any moment traces through the chain - nothing granted at Release that Evaluate did not evidence, nothing left running past Retire's review.

**Define** and **Build** instantiate the controls of Section 5 rather than inventing new ones: the goal class fixes what AI-G16's capability declaration must cover, AI-P11's bounds are set before tooling exists to violate them, and prompts, tools, and durable state are built as versioned artifacts under the discipline of Sections 3 and 5.3. Definition is the cheapest phase to get right and the most expensive to skip - an agent defined by a demo's goal class inherits the demo's accountability.

**Evaluate** and **Release** are one gate in two movements: task suites with adversarial cases (Section 8; agent-evaluation practice in Vol 15) produce the evidence, and progressive autonomy converts that evidence into authority one rung at a time - observe, suggest, act with confirmation, act within bounds. Each promotion is a recorded decision (Vol 0, Section 3.5), not a milestone mood; autonomy granted by calendar time rather than verified capability is how the infinite intern gets hired.

**Operate** is where AI systems meet Vol 4's operational discipline: run telemetry, cost dashboards (AI-G2, AI-G27), and incident drills for runaway loops. The characteristic incident differs from classical operations - instead of a crashed process, expect a bounded-but-wrong loop that burns budget while producing plausible output - which is why cost circuit breakers (AI-G31) are operational controls wired for paging, not finance reporting.

**Retire** is the phase most organizations never define, and the anti-patterns of this section imply it: capability reviews on cadence (DS-G9 rhythm applied to agents), with decommissioning as the default outcome when an agent no longer earns its operational cost (CH-A7 remedy). Retirement is a designed path - capability revoked, tools deprovisioned, learned memory handled per AI-G54 - not an agent abandoned in a scheduler.

# 6. Model Context Protocol (MCP)

MCP is an open standard for connecting models and agents to external context and capabilities - tools, resources, and prompts - through a uniform client-server protocol. Treat it as the representative instance of a durable pattern: **standardized, contract-governed tool/context integration for AI systems**.

## 6.1 Principles

Two principles set the frame, and both translate a familiar discipline to a new consumer. AI-P13 holds that the protocol changes who calls the API, not what governing it means: an MCP-exposed tool is consumed by a model routing on prose, which makes the tool description part of the contract and the governance stakes higher, not lower. AI-P14 holds that uniformity of interface is precisely what makes third-party servers easy to adopt - and easy to over-trust - so Vol 2's dependency evaluation applies unchanged. The guardrails that follow assume both: the governance rigor of an API, the trust posture of a dependency.

- **AI-P13 - MCP servers are APIs with AI-native consumers: the full API governance stack applies** (SE-P4, SE-G15-16, SC-G11-13). A tool exposed over MCP is a public contract of that system, regardless of the convenience of the protocol.
- **AI-P14 - Standardization buys interchange, not trust.** Any MCP server - like any dependency - is untrusted until evaluated (Vol 2, Section 2.2 applies with SC-G29).

## 6.2 Guardrails (Core Set)

The core set covers four surfaces: the server as a governed object (AI-G23), its authorization model (AI-G24), the trust level of what flows back (AI-G25, plus the transport and adoption rules below), and what an agent may reach through it (AI-G26). The anti-pattern closes the set by naming the economic temptation behind most MCP failures: exposure is cheap, so exposure expands until curation is impossible - and the permission surface expands with it.

- **AI-G23** Every MCP server has an owner, a versioned contract (tool descriptions, input schemas, output shapes, error semantics), and a documented change process; tool descriptions are maintained with API-doc rigor - they are prompts for models and contracts for agents (AI-G6 applied to tool metadata).
- **AI-G24** MCP tool auth is per-principal and least-privilege: the server enforces authorization on every call server-side (SC-G11); agent identity propagates; shared god-credentials for tool servers are prohibited (SC-G22).
- **AI-G25** Tool results are untrusted data: validate and sanitize before they reach model context or trigger actions; server-side rate limiting and input validation apply as to any API (SC-G5, SC-G6).
- **AI-G26** Resource access through MCP follows data classification (CH-G9): what an agent may read is a governed question, not a protocol default; sensitive resources are scoped per agent principal (AI-G16, SC-G17).
- Third-party MCP servers are adopted through Vol 2 evaluation (origin, maintenance, permission demands, data flows); first-party servers follow the full API lifecycle including review and deprecation windows (SE-G16).
- MCP transport is treated as infrastructure: authenticated, encrypted, network-segmented per environment; remote servers receive the same scrutiny as any external dependency endpoint (SC-G21, IR-G7).
- **AI-A9 - The tool dump.** Exposing every internal API as an MCP tool "so agents can do everything" - unmanageable permission surface and prompt bloat at once. Remedy: capability-based curation per agent (AI-G16, AI-G17); a tool must earn exposure by task demand and governance review.

## 6.3 MCP Best Practices

Where Section 6.2 governs servers as managed dependencies, this section governs the tool surface as an interface for a non-human consumer. The guardrails share one premise: the model routes on what the tool layer says and returns. AI-G42 shapes tools around tasks, AI-G43 shapes results around token budgets, AI-G44 and AI-G45 make descriptions and errors truthful and structured, AI-G46 keeps annotations honest, AI-G47 versions the surface, and AI-G48 extends the same rules to server-initiated flows. A stale description or an unbounded result is not a cosmetic defect - it is a routing error injected into every agent that consumes the tool, at scale and without a human in the loop.

- **AI-G42** Servers are designed around **task capability, not internal APIs**: expose coarse-grained, task-shaped tools that return complete answers; a thin wrapper around raw internal endpoints produces chatty, injection-prone agent flows (SE-A12 chatty-interface anti-pattern at the MCP layer). Design check: "can an agent complete the task in few tool calls without needing our internal data model?"
- **AI-G43** Tool results are **token-engineered**: return summaries-first with pagination/detail-on-demand, strip secrets and unbounded blobs, and carry self-describing structure (field names are documentation for the model - SE-G34 applied to tool output); large results overflow context and degrade behavior (AI-G15).
- **AI-G44** Descriptions are behavior specifications: describe what the tool does, when to use it, when NOT to use it, failure modes and their error shapes - models route on descriptions; stale or marketing-flavored descriptions cause misrouting (AI-A9 tool-dump companion).
- **AI-G45** Every tool defines an explicit error contract: structured errors distinguishing "retryable" from "terminal", with defined retryability semantics (EV-G13 semantics applied to tool space) so agents' bounded retry loops behave deliberately (AI-P11).
- **AI-G46** Tool annotations/state-hints (idempotency, read-only/consequential classification) are declared honestly and enforced: a tool marked read-only must be read-only (SC-G32 truth-in-labeling; CH-G8).
- **AI-G47** Versioning and compatibility: tool schemas follow additive compatibility (SE-G16); tool removal is a deprecation with sunset windows, consumer tracking, and agent-capability re-evaluation (AI-G16 capability declarations reference tool versions explicitly).
- Consumer-side description pinning (extension note, 2026): the rug-pull attack - a server changing its tool descriptions or schemas after approval - is a documented incident class (Cursor MCP CVE-2025-54136 is the representative case; the OWASP Top 10 for Agentic Applications names pin-by-content-hash among ASI04's mitigations). Consumers pin what they evaluated: hash the tool description and schema at adoption, and re-run adoption review (or re-consent) when either changes (DS-G20's discover-then-block applied to tool-metadata change feeds).
- **AI-G48** Sampling and notification surfaces (server-initiated flows) follow the same untrusted-input and least-privilege rules as tools; server-initiated requests carry identity and are logged like tool calls (SC-G25).
- **AI-A15 - The MCP god server.** One server exposing dozens of loosely related tools with broad permissions, becoming both an attack surface and a routing hazard. Remedy: capability-curation per server (AI-G17); split by capability domain and owner (AR-G5 bounded-context discipline at MCP level).

The description, before and after (AI-G44 in miniature). Before: `deploy_service - Deploy your services with ease! Supports all environments with maximum flexibility and speed.` After: `deploy_service - Deploys a built image to a named environment. Use when a reviewed build exists and the task declares the target environment; do NOT use for rollbacks (rollback_service) or environments outside the task's declaration. IMAGE_NOT_BUILT is terminal - run the build step; ENV_LOCKED is retryable - retry after the environment's lock clears; DENIED is terminal - the principal lacks the deploy role. Failure leaves the previous release running.` The second reads worse as prose and routes better as interface: it names the situations, the neighbors, and the failure shapes the model consumes it by. A stale or marketing-flavored version misroutes every agent that reads it - the description is part of the contract (AI-G23), not its decoration.

# 7. Jevons-Type Decision Models

The Jevons paradox: when efficiency increases, consumption often rises rather than falls, because effective cost drops and new uses appear. In AI engineering this is the central economic trap - cheaper tokens invite exponentially more tokens. These are decision models for staying intentional as capability gets cheaper and more abundant.

## 7.1 Principles

- **AI-P15 - Efficiency gains are budget decisions, not windfalls.** When a model/technique makes a workload 10x cheaper, the question is explicit: consume 10x more, bank the savings, or unlock new workloads - decided, recorded, and reviewed (CH-P11, CH-P7).
- **AI-P16 - Cost per outcome outranks cost per token.** The unit of economics is the completed task at acceptable quality (cost per resolved ticket, per generated release note, per verified contract), including retries, eval runs, and human review time - not the invoice line (CH-G8 applied to economics).

The two principles split the discipline. AI-P15 governs the rebound: an efficiency gain is a decision about future consumption, and the default is a recorded choice, not an emergent drift. AI-P16 fixes the unit of account - cost per completed outcome, retries and human review included - because the Jevons effect hides precisely in the gap between what is cheap (a token) and what is valuable (a finished task). Every statement in this section measures against the second while guarding against the first.

## 7.2 Decision Models

The decision models turn the two principles into operating machinery. AI-G27 prices the unit of value, AI-G28 places workloads on a deliberate tiering, AI-G29 makes caching an economic control, AI-G30 gates every expansion of usage, and AI-G31 arms the budget with circuit breakers. The unnumbered selection rule and the two anti-patterns trace the failure arc in between: without a unit price, expansion is invisible (AI-A11); with a unit price but no gate, efficiency silently funds unauthorized growth (AI-A10).

- **AI-G27** Every AI-powered workload declares its unit of value, its current cost per unit, and its ceiling; dashboards track cost-per-outcome over time - invoice totals alone hide the Jevons effect (Section 8 telemetry).
- **AI-G28** Workload placement is a deliberate tiering: cheap-fast models for high-volume/low-stakes steps, capable models for judgment-dense steps, humans for consequence-dense steps - reviewed on cadence as models and prices evolve (CH-P7 budgeting; AI-G4 chains).
- **AI-G29** Caching is a first-class economic control: response/prefix caching, deterministic-path short-circuits, and result reuse are engineered where volume makes them material - a cached correct answer is the cheapest token ever spent.
- **AI-G30** Expansion of AI usage (new agents, new tools, new automations) passes a lightweight gate: value hypothesis, cost projection including rebound effect, bounds (CH-G7), and an owner - the same discipline as adopting a dependency (Vol 2, DS-G1 spirit).
- **AI-G31** Runaway loops have cost circuit breakers: per-run and per-period spend limits with automatic halt and escalation (CH-G7 operationalized for money); a Jevons spike should trigger a page, not a surprise invoice.
- Model selection economics: evaluate total cost of capability - price per unit work at acceptable quality, plus switching costs, plus evaluation/maintenance burden (Vol 2 tiers) - not list price per token; renegotiate tiering when prices or capabilities shift materially (DS-G9 cadence applied to models).
- **AI-A10 - The efficiency treadmill.** Each optimization silently funds an order-of-magnitude usage feature expansion nobody consciously approved. Remedy: AI-P15 explicit budget decisions; AI-G30 expansion gates.
- **AI-A11 - Demo-to-drift.** A demo-quality AI feature launched with no unit economics, quietly becoming a top-N cost line. Remedy: AI-G27 unit economics from day one; AI-G2 budgets.

### 7.2.1 Model Selection by Intelligence Index and Cost

Model selection is the highest-leverage economic decision in AI engineering: capability and price vary by an order of magnitude across models, and the optimal choice is **task-relative** - judged per prompt/task class against its requirements, not globally.

- **AI-P18 - Capability is bought per task, not owned globally.** A fleet-default model is a starting point, not a strategy; the decision unit is the prompt/task class, evaluated against its difficulty distribution.
- **AI-G49** Selection uses a two-axis decision matrix: **capability axis** - public intelligence/capability indices (benchmark composites such as LMArena-style Elo, reasoning index sets, coding-agency indices as representative instruments) as the *starting* estimate, always re-verified on **our own eval suite** for the task class (AI-G32; public indices mispredict niche tasks); **cost axis** - price per unit task at required quality (AI-P16 cost-per-outcome), including the full cost model: input/output token prices, cached-token discounts, batch/latency-tier pricing, and the retry/repair overhead the model's reliability implies (a cheaper model with 3x repair loops is often the expensive one - AI-G7).
- **AI-G50** Route by difficulty, not by habit: classify the task class's difficulty distribution (percentile of prompt difficulty, stakes tier - Vol 0, Section 3.2); simple/high-volume tasks route to economical models; judgment-dense/low-volume tasks route to high-capability models; **the map task-class -> model is recorded and reviewed on cadence** (AI-G28 workload tiering applied at model granularity).
- **AI-G51** Escalation ladders are engineered, not emergent: a rung sequence (economical -> standard -> premium -> human) with automatic escalation triggers (validation failure, low confidence, stakes flag) and per-rung budgets (CH-G7); ladders prevent both over-provisioning (premium model on trivial tasks) and under-provisioning (economical model on consequential tasks), and are re-validated when models/prices shift (DS-G9 cadence).
- **AI-G52** Index-based pre-filtering: use public indices to *narrow* the candidate set (top-K by task-relevant index), then decide by own-eval + cost-per-outcome; indices rank general capability, they do not certify our task fit (AI-G49's re-verification rule).
- **AI-G53** Fleet hygiene: the active model catalog is inventoried (model, provider, price, index position, tier assignment, review date) and reviewed quarterly or on price/capability shifts; retired models are deprecated with sunset windows (DS-G11/12 discipline applied to models).
- **AI-A16 - The flagship-everywhere fleet.** Premium model on every call because "it is the best" - paying premium for trivial tasks; the mirror-image anti-pattern of over-optimizing on price alone. Remedy: AI-G50 difficulty routing + AI-G51 ladders.
- **AI-A17 - Index chasing.** Selecting by leaderboard position without task-fit evidence. Remedy: AI-G52 pre-filter-then-verify discipline.

A matrix illustrates AI-G50 and AI-G51 mechanics with representative task classes - an illustration of routing shape, not policy; each fleet's recorded map is its own reviewed artifact (AI-G50):

| Task class | Difficulty and stakes profile | Representative route |
| --- | --- | --- |
| High-volume summarization of structured inputs | Simple, high volume, low stakes | Economical model; caching short-circuits repeats (AI-G29) |
| Pull-request review triage | Judgment-dense, moderate stakes | Standard model with a premium escalation rung (AI-G51) |
| Production-incident synthesis for on-call | Judgment-dense, high stakes | Premium model or human review - consequential stakes route up (AI-G51) |

Two properties make such a map governance rather than folklore: every route is re-validated when prices or capability indices shift (AI-G53 cadence), and every row states what happens at the boundary - the escalation trigger, not only the default.

## 7.3 Fleet Capacity and Provider Resilience

Sections 7.1-7.2 govern cost per unit; this section governs capacity as a shared, finite resource. AI-G56 applies the concurrency discipline of any shared compute pool - budgets, queueing, priority classes - to model providers, and AI-G57 maps which stages and agent classes depend on which providers so that degradation is a rehearsed path rather than a discovery. The anti-pattern describes the usual discovery mechanism: a silent concurrency race to a provider rate limit that stalls every stage at once.

The pools are three - provider concurrency slots, per-minute token quotas, the spend ceiling - and no stage sees more than its own slice of them. That is what makes capacity a shared resource in the strict sense: one stage's burst is another stage's queue wait, and contention is invisible at its cause, visible only as latency somewhere else.

- **AI-G56** Fleet-level capacity is planned like any shared compute: concurrent agent-run budgets per provider and per environment, queueing with priority classes instead of unbounded concurrency, and utilization reviewed on cadence (CH-P7, OP-G22 applied to model fleets); rate-limit and quota exhaustion is a designed state - stages degrade along their fallback chains (AI-G4) rather than failing independently.
- **AI-G57** Provider outage posture is mapped and rehearsed: dependency maps state which stages and agent classes depend on which providers; quota headroom is monitored; degradation to alternate providers or lights-on modes (Vol 12 DF-G21/22) is tested at stage level - a single-provider outage degrades delivery, it does not halt it, unless Tier 0 bounds say otherwise.
- **AI-A19 - The quota cliff.** Fleet concurrency grows silently until a provider rate limit stalls every stage at once. Remedy: AI-G56 concurrency budgets; AI-G57 dependency mapping.

The standing tension is fairness against latency: interactive work has a human waiting at the queue's end, batch work has throughput as its point, and an undeclared queue arbitrates by arrival time - fairness to neither. Declared priority classes arbitrate instead: interactive classes run ahead, batch absorbs surplus capacity, and the assignment is reviewed like any routing decision (AI-G50's recorded map as precedent). At exhaustion the enforcement pair acts - stages degrade along AI-G4's designed fallback chains, and AI-G31's cost breakers halt the escalation a queue wait invites.

## 7.4 System One Judgment Models (Jev/Kev)

A second sense shares this section's title: **System One judgment models** - small decision models that answer fixed questions with typed judgments and confidence probabilities in a single pass (a yes/no "noul", a choice among declared options, a score on a declared rubric) without generating text, holding a conversation, or writing code. **Jev** (TypeSafe) and **Kev** (its open-source sibling class) are the representative instances. They are named for the same economics as the paradox above, but they are decision machinery, not economics: judgment bought per question at an order of magnitude below a generative review's cost - which is what makes gate triage at machine volume possible (review triage - Vol 9, Sections 3.2-3.3; factory step and release triage - Vol 12, Sections 2.4-2.5). The paradox warning applies to them too: cheap judgment invites judging everything, and the placement rules below keep it intentional.

- **AI-P19 - Code enumerates, the judge answers, policy decides.** A judgment model is a probabilistic component inside a deterministic envelope (AI-P1 applied to judgment): deterministic code assembles the evidence packet and the question pack, the judge returns probabilities, and a deterministic policy - versioned, reviewed code - converts answers into actions. A raw probability is never an action; averaging conflicting answers into a mystery score is prohibited - each answer is a brake or a lever, and the policy reads them as declared.
- **AI-G58** Question packs are narrow, typed, versioned, and batched: each question is answerable by a careful reviewer in seconds from the supplied evidence packet - diff statistics, changed paths, check results, the governing proposal or brief - assembled by code (files filtered, oversized diffs sliced and combined conservatively, flaky-check failures listed separately from real ones); questions for one decision run in one call; and the pack, its thresholds, and its routing policy live in one versioned artifact read from the base revision, so a change cannot relax its own gate - changing what counts as "risky" is a code review of its own (AI-P5, CH-P8).
- **AI-G59** Confidence bands are declared per question, and the uncertainty band routes to a human: below the "no" threshold treat as no, above the "yes" threshold treat as yes, and between them the answer is "a person should look" - not a coin flip dressed as a verdict; high-stakes questions act only above a stricter threshold (representative practice: 0.85), and thresholds are tuned on labeled outcomes (AI-G32 discipline at the gate level), not folklore.
- **AI-G60** Judgment gates fail closed and stay in their lane: judge unavailable, timed out, or unconfident routes to the human path; one attempt with a bounded timeout, no gate-extending retries; the judge never approves, merges, deploys, or executes anything itself and never overrides a red check (CH-G2, AI-G18 unchanged) - it clears work for the next gate or escalates it; and the model and context that produced a proposal do not judge it (SE-G27's independence rule at judgment level).
- **AI-G61** Judgment models are dependencies with evaluations (AI-P2 applied): the model is pinned and versioned (DS-G26-28), the question pack has an owner, and the gate runs in shadow mode first - answers logged beside the human verdict, gating nothing - and earns gating authority only on labeled evidence from realistic cases, with drift monitored and thresholds re-tuned on cadence (DS-G9 rhythm).
- **AI-A20 - The confident shrug.** Sending a whole repository, or a raw unbounded diff, to a judgment model and asking "ship it?" - confident, unaccountable, and wrong in both directions. Remedy: AI-G58 narrow questions over curated evidence; AI-P19 policy decides.

The four guardrails divide the gate's trust problem cleanly. AI-G58 bounds what is asked and on what evidence; AI-G59 bounds what counts as an answer; AI-G60 bounds what a verdict may cause; AI-G61 bounds how the judge itself earns authority. Skip any one and the gate fails in a characteristic way - vague questions produce confident noise, missing bands produce coin flips, missing lanes produce autonomous action, and unevaluated judges produce drift nobody measured.

# 8. Evaluation and Observability for AI Systems

Evaluation is the control that makes every other section in this volume releasable: prompts, models, agent capabilities, and judgment gates all change underneath a running system - some on the provider's schedule, not ours - and evaluation is the discipline that notices. The section forms a two-sided loop. AI-G32 owns the offline side: an evaluation strategy proportionate to risk tier, run on every change. AI-G33 owns the production side: the telemetry that detects what offline suites cannot, because a system can pass its suite in staging and degrade in traffic. The two unnumbered rules connect the halves: model version changes are dependency changes with mandatory re-evaluation, and user feedback is instrumentation that converts production corrections into regression cases rather than anecdotes. The anti-pattern names the failure when either side is skipped: iteration on vibes, where improvements are felt, asserted, and never proven. AI evaluation gates wired into CI are specified in Vol 10 (QA-G14), and agent-evaluation practice in Vol 15 - this section owns the system-level strategy that ties both to the flows of Sections 2-7.

- **AI-G32** Every AI-bearing system has an evaluation strategy proportionate to its risk tier: golden datasets for bounded tasks, rubric-based judges for open tasks, adversarial sets for injection resistance, and regression suites run on every prompt/model/flow change (SC-G4 discipline at the AI layer; Vol 0 tiering).
- **AI-G33** Production telemetry for AI flows covers: request/response volumes, latency, token usage and cost by unit of value (AI-G27), validation-failure and repair-loop rates, fallback activations, user corrections/acceptance rates, and injection-attempt signals.
- Model version changes are tracked as dependency changes: re-run evaluations on upgrade (DS-G9, DS-G10 applied); silent provider-side behavior shifts are a known hazard - monitor quality drift with canary evals in production for Tier 0-1 flows.
- User feedback is instrumentation: corrections, accept/reject rates, and escalation triggers feed the eval sets (a closed learning loop, not anecdote collection).
- **AI-A12 - Vibes-based iteration.** Prompt/model changes shipped on anecdote. Remedy: AI-G32/33 evidence loops.

# 9. Agent Adherence Checklist

- [ ] AI-C1 Model calls have typed contracts, validation, and defined failure behavior (AI-G1).
- [ ] AI-C2 Budgets set: tokens, cost, latency per call and per run (AI-G2, AI-P11).
- [ ] AI-C3 Provider interactions behind an adapter; no provider lock-in leaking through domain code (AI-G3).
- [ ] AI-C4 Prompts versioned, owned, with evaluation evidence attached to changes (AI-G6, AI-G10).
- [ ] AI-C5 Output schemas mechanically validated; repair/fallback loops bounded (AI-G7).
- [ ] AI-C6 Instructions and untrusted data separated; injection scenarios considered (AI-G8, SC-G30).
- [ ] AI-C7 Context assembly declared with budgets, trust levels, and compaction rules (AI-G11, AI-G12).
- [ ] AI-C8 Retrieval pipeline has freshness, relevance evaluation, and source attribution (AI-G13).
- [ ] AI-C9 Agent capability declaration exists; tools least-privilege; consequential actions gated (AI-G16, AI-G17, AI-G18).
- [ ] AI-C10 Run bounds enforced (steps, cost, time) with durable, inspectable state (AI-P11, AI-G19).
- [ ] AI-C11 MCP servers owned, versioned, server-side authorized; tool results validated (AI-G23, AI-G24, AI-G25).
- [ ] AI-C12 Unit economics defined (cost per outcome), spend circuit breakers wired, expansion gated (AI-G27, AI-G29, AI-G30, AI-G31).
- [ ] AI-C13 Eval suite exists and ran on every prompt/model change; telemetry covers quality and drift (AI-G32, AI-G33).
- [ ] AI-C14 No secrets/sensitive data beyond classification into prompts or logs (SC-G31, CH-G9).
- [ ] AI-C15 Judgment-model gates I built or extended: narrow versioned question packs, declared confidence bands, fail-closed routing, shadow-mode evidence before gating (AI-G58, AI-G59, AI-G60, AI-G61).

# 10. Extensibility and Cross-References

- Model capabilities evolve faster than any document cycle: this volume's *concepts* (probabilistic component inside deterministic envelope; autonomy proportional to verified capability and reversibility; context as budgeted resource; standardized tool contracts; explicit economic decisions) are the stable core - new modalities (speech, video, embodied), new coordination forms, and new protocol generations extend these sections additively without renumbering.
- When a capability changes a standing assumption (for example, if outputs become provably schema-safe), record the shift in an addendum and relax the corresponding guardrail deliberately - never silently (Vol 0, Section 3.4).
- **Cross-references:** security framing of untrusted model output and injection - Vol 3, Section 7; models/datasets as dependencies - Vol 2, Section 9; vector stores and retrieval data - Vol 5, Section 4.3; evented agent coordination and durable workflow - Vol 6; model-backed components as bounded contexts and agent topologies as architecture - Vol 8, Section 10; autonomous operations bounds - Vol 9, OP-G23; PR review triage and the change walkthrough - Vol 9, Section 3.3; release-gate determination - Vol 9, Section 3.2; atomic-change units and the apply-order ledger - Vol 12, Section 2.4; factory model economics at stage granularity - Vol 12, Section 2.5; AI evaluation gates - Vol 10, QA-G14; AI-mediated interfaces - Vol 11, Section 10; fleet control room, lights-out protocol, memory governance, and factory resilience - Vol 12; practice deep-dives: prompt authoring, structure, templates, and prompt ops - Vol 13; context assembly, just-in-time retrieval, compaction, memory notes, resets, and cache economics - Vol 14; agent architecture, orchestration, harnesses, tools, and agent evaluation - Vol 15; precedence, tiers, and exception process - Vol 0.

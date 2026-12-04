# 1. Scope

This volume is the practice deep-dive for prompt engineering - the operating manual for the discipline Vol 7, Section 3 states at principle level (prompts as interface specifications AI-P4, prompts as code artifacts AI-P5, evaluation before trust AI-P6, versioned production prompts AI-G6, mechanical output contracts AI-G7, instruction/data separation AI-G8, curated few-shots AI-G9, evaluation-evidenced changes AI-G10). It governs how prompts are written, structured, and operated in production: the specification standard, the technique canon and its proportionate application, numbered prompt-structure discipline, prompt ops (templates, snapshots), and the prompting of agents.

- Canonical boundary: Vol 7 Section 3 owns the core principles and artifact discipline; this volume owns the numbered practice statements and cites Vol 7 rather than restating it. Where prompts instruct agents, the delegation-contract content is Vol 15's (AI-G67); where prompts configure what context enters the window, that is Vol 14's assembly recipe (AI-G76). Vol 7 Section 3.3's structure discipline is promoted here to numbered statements (AI-G87) - Vol 7 carries a pointer, not a restatement.
- The durable stance: a prompt specifies behavior for a probabilistic executor; techniques are instruments applied to a specification problem, and the field's movement is toward less prescriptive prompting over more capable models - so technique choice is proportionate, intent-and-reason beats incantation, and anything that must happen on every turn belongs in deterministic enforcement, not prose emphasis (Section 8 re-simplifies on model upgrades).
- Evidence base: external guidance surveyed 2026-12 (Anthropic's prompting guidance and best-practices articles 2025-2026, OpenAI's prompt-engineering and prompting guides, Claude Code's deterministic/non-deterministic instruction split, systematic prompting-technique surveys). Named techniques are representative instances of durable patterns (Vol 0, Section 1.1).
- Load this volume for: prompt authoring or review, prompt template or variable design, prompt versioning/ops work, output-format contract work, agent system-prompt or delegation-prompt writing - alongside Vol 7 (always); with Vol 14 when prompt design interacts with the context assembly, and Vol 15 when the prompt drives an agent loop.

# 2. The Specification Standard

The specification standard is what separates a prompt from a wish: behavior stated so a probabilistic executor can act on it without private context. Three principles define it, and they form a gate sequence - **AI-P30** tests whether the prompt is specified at all, **AI-P31** makes each constraint survive variation by carrying its reason, and **AI-P32** replaces paragraphs of rules with curated examples where format or judgment is hard to state in words. The failure trajectory this section prevents is the one behind most prompt defects: a prompt written by and for the author who knows the context, deployed against an executor that does not, and "tuned" - by emphasis rather than specification - every time it misfires.

## 2.1 Principles

- **AI-P30 - The colleague test.** A prompt is specified when a competent newcomer with no private context could execute it without asking questions - the same test an API contract or a runbook must pass (CH-P2 applied to the model boundary); any confusion a fresh human reader would have, the model will have, and ambiguity in the prompt is a defect, not a stylistic choice.
- **AI-P31 - Instruct with intent and reason.** State what is wanted and why constraints exist: the model generalizes from the reason to unanticipated cases, where bare imperatives merely repeat; motivation turns a rule into a policy, and is the difference between guidance that survives variation and wording that breaks on the first edge case.
- **AI-P32 - Examples are specifications.** A curated canonical example communicates format and judgment more reliably than paragraphs of rules - examples are load-bearing parts of the interface, curated and reviewed like test fixtures (AI-G9), never accumulated as an edge-case laundry list that teaches accidental patterns.

The three principles interlock rather than compete. Intent-and-reason (AI-P31) is what lets the colleague test pass for unanticipated cases, because a newcomer who knows why a constraint exists can extrapolate to cases the prompt never named; curated examples (AI-P32) are the specification's concrete half, the format-and-judgment half that prose states only approximately. A prompt that fails the colleague test is not repaired by adding emphasis; it is repaired by supplying the missing context, the missing reason, or the missing example - in that order of preference, because reasons generalize and emphasis does not.

The test in miniature. "Summarize this ticket" fails it twice over: no output contract, and no statement of which details matter. The specified form names the executor's decision space: "Summarize the ticket for the on-call engineer triaging it: one paragraph, symptom first, then the suspected component, then what has already been ruled out. If the ticket contains no reproduction steps, say so explicitly rather than inferring them." Every question a competent newcomer would ask - how long, in what order, what if the data is missing - has an answer on the page, and the model inherits exactly that clarity.

# 3. The Technique Canon

The named techniques - clarity and directness, explicit constraints, context and motivation, positive instructions, few-shot examples, prefilling and structured-output modes, reasoning control, task chaining, uncertainty permission - are representative instances of one canon. No prompt needs all of them; the canon is applied proportionately and the choice is recorded where it matters (evaluated prompts carry their technique set in AI-G6's versioned artifact).

## 3.1 Guardrails

The canon below is ordered by cheapness, and the ordering is the discipline: a rung is climbed only when the rungs before it did not close an observed failure, because every technique spends attention and tokens on every turn it exists (AI-P24's budget applies to instructions as much as to context). The statements state the selection order (AI-G86), the structural shape (AI-G87), the example standard (AI-G88), the output-control rule (AI-G89), the judgment/enforcement split (AI-G90), and the authorization of uncertainty (AI-G91); the anti-patterns are the shapes that skipping the ordering produces.

- **AI-G86** Technique selection follows task need, in a fixed order of cheapness: clarity and specificity first; context and motivation where behavior must generalize; examples where format or judgment is hard to state; structural output control where consumers parse mechanically (AI-G7); reasoning control where the task is multi-step - on reasoning models this is set with the effort or reasoning-budget parameter rather than chain-of-thought prompting, which adds tokens without adding reasoning; chaining where a single prompt's jobs exceed its reliability; uncertainty permission wherever speculation would be trusted as fact. Adding techniques beyond the observed failure modes is over-engineering: every technique costs attention, tokens, and maintenance (AI-P24's budget applies to instructions), and an unneeded technique is removed on evidence, not hoarded.
- **AI-G87** Prompt structure is sectioned and ordered: role and scope, task, input data, constraints, output contract, and failure handling live in distinct, consistently delimited sections (tagged sections or headers); stable instructions precede volatile data; ambiguity handling is explicit ("if information is missing, do X" - never undefined); and the prompt closes with a verification instruction only where observation shows the model missing the contract (check the output against the contract; on unresolvable violation, emit the defined failure output, AI-G1) - on reasoning models an unconditional closer induces over-verification rather than reliability, and enforcement belongs in the harness (AI-G90). This statement is the numbered form of Vol 7 Section 3.3's discipline.
- **AI-G88** Few-shot sets are canonical and diverse: each example mirrors the real use case, the set spans the input variation space without teaching unintended patterns, one-shot precedes few-shot as the default increment, and the set is versioned with the prompt, free of real personal data (AI-G9) - an example that would mislead a human reader teaches the model to mislead. Few-shot value is task-type-dependent: format-bound and judgment-bound tasks gain most; a task a strong reasoning model already solves may need no examples at all - the set earns its place by measured lift (AI-P24's budget applied to examples), not by canon.
- **AI-G89** Output format is controlled structurally: prefilling or structured-output modes force machine-consumed formats (never hope-plus-regex, AI-G7); instructions state what to do rather than what to avoid ("write flowing prose" beats "no bullet points"); and the prompt's own formatting mirrors the requested output style, because formatting in the prompt is itself an example.
- **AI-G90** Prompts express judgment; enforcement is deterministic: anything that must happen on every turn without exception - never-touch rules, required gates, spend limits, forbidden paths - belongs in the harness (schema validators, permission rules, hooks, CI checks), not in prose emphasis; repeated emphasis on a rule the model still misses is the diagnostic signal that the rule has moved to the wrong layer (AI-A2 canonical for prompt-embedded logic; CH-P2 for explicit contracts; Vol 15 AI-G71 for evidence-gated completion).
- **AI-G91** Prompts authorize structured uncertainty: where input may be insufficient, the prompt explicitly directs the model to say so rather than speculate ("if the data does not support a conclusion, state that") - an undefined ambiguity path is a hallucination invitation (AI-P4's failure-handling requirement applied to epistemics).
- **AI-A29 - The incantation pile.** Escalating emphasis - repeated "IMPORTANT", "YOU MUST", threats and appeals - stacked on a rule the model keeps missing, as if volume were the missing ingredient. Remedy: AI-P30's colleague test on what the rule actually specifies; AI-G90's move to deterministic enforcement; AI-P31's reason-first instruction.
- **AI-A31 - The everything-prompt.** One prompt carrying ten jobs - format, judgment, retrieval rules, tone, edge cases - until each addition dilutes the others and no change can be evaluated in isolation. Remedy: AI-G86's proportionate canon and chaining for decomposable work (Vol 7, Section 3.2's decomposition discipline in numbered form); one prompt, one job per AI-G6 artifact.

The rungs and their economics, as a selection aid (AI-G86's order; each technique a representative instance of the durable pattern):

| Technique | Earns its place when | Standing cost |
| --- | --- | --- |
| Clarity and specificity | Always - the floor of the canon | Care in wording, nothing more |
| Context and motivation | Behavior must generalize past the stated cases | Longer prompt; more to maintain |
| Few-shot examples | Format or judgment is hard to state in words | Curation and versioning burden |
| Structural output control | A consumer parses the output mechanically | A schema to own and evolve |
| Reasoning control | The task is multi-step or error-prone | Tokens spent on every run |
| Task chaining | One prompt's jobs exceed its reliability | An orchestration to build and monitor |
| Uncertainty permission | Speculation would otherwise be trusted as fact | Declines must be handled by consumers |

The canon in motion. A prompt fails: "Fix the bug in the attached log." The repair climbs **AI-G86**'s rungs, each bought by a failure the rung before did not close - never by anticipation. The colleague test names the first defect: a newcomer would ask what "fixed" means, so the first rung is clarity - name the deliverable ("identify the root cause; return the corrected function"). The model still rewrites whole functions on inputs the prompt never described; that observed failure earns the reason (**AI-P31**): the function sits on a hot path, so minimal change beats rewrite, and the reason generalizes where the bare imperative did not. Output format still drifts; one canonical before/after pair (**AI-P32**, **AI-G88**) pins the judgment that words approximate. Only when a consumer began parsing the answer mechanically did structural output control (**AI-G89**, AI-G7) earn its schema. Four rungs, four observed failures - and the ladder is climbed again from the bottom on every new failure, not stepped over.

The repaired prompt's shape is **AI-G87**'s six sections (representative, not a product):

```text
role:        You are the log-triage assistant for {{service}}.
task:        Identify the root cause and the minimal fix for the attached failure.
input:       {{log_excerpt}}
constraints: Prefer the minimal change; state why each alternative was ruled out.
output:      JSON - {root_cause, fix_diff, confidence}; the consumer parses mechanically.
failure:     Check the output against this contract; if the log cannot support a cause, emit {"insufficient": true, "missing": [...]}.
```

Stable instructions precede volatile data; the last line is both the closing verification instruction and the explicit ambiguity path, emitting the defined failure output (AI-G1) instead of a confident guess.

# 4. Prompt Ops

Prompts in production are artifacts, not incantations kept in a document: they version (AI-G6), they evaluate (AI-G10), and they operate against a model that changes underneath them. This section owns the two ops disciplines that keep a prompt family maintainable - templating with typed policy variables (AI-G92) and snapshot-pinned re-verification (AI-G93) - and the anti-pattern (AI-A30) that templating done badly produces. The failure trajectories prevented: a variant family drifting into per-case prompt copies that no evaluation suite covers, and an upgrade shipping because the prompt "still worked" on someone's manual spot-check.

## 4.1 Guardrails

- **AI-G92** Prompt templates carry typed policy variables: one versioned base prompt with validated, typed variables serves the variant family (audience, product, jurisdiction, severity) instead of per-case prompt copies drifting apart; variables are declared inputs with validation and defaults (CH-P8 configuration-as-data; AI-G6 versioning applies to the template and its variable schema), and a new variant is a new variable value, not a forked prompt - unless evidence shows the variant needs different structure, at which point it is a new prompt with its own eval suite.

The shape, in miniature (representative syntax, not a product):

```text
base:   You are the support-triage assistant for {{product}}.
        Audience: {{audience}}. Jurisdiction: {{jurisdiction}}.
        {{severity_policy}}
variables:
  audience:         enum[consumer, enterprise, internal], default consumer
  jurisdiction:     enum[us, eu, ...], default us
  severity_policy:  template reference, validated against the policy library
```

A new market or audience is a new validated value, not a forked prompt (AI-G92); the evaluation suite runs the whole variant family, not one favored case (AI-G10).

- **AI-G93** Prompts pin model snapshots and re-verify on change: every production prompt records the model snapshot(s) it was evaluated against; provider or model upgrades re-run the prompt's evaluation suite before adoption (AI-G10, AI-G32, DS-G26-28 canonical) - a prompt is only "working" relative to the model it was verified on, and behavior shifts on upgrade are expected, measured, and accepted or rejected on evidence, not discovered in production.
- **AI-A30 - The micromanager prompt.** Step-by-step prescriptive logic hardcoded into a prompt - brittle against every model upgrade, silently wrong the day the model's native approach improves. Remedy: AI-P31 intent-and-reason instructions; AI-G86's proportionate canon; AI-G93's re-verification discipline that surfaces the brittleness on upgrade.

# 5. Prompting Agents

Agent prompts are heuristics frameworks, not rigid scripts: they encode expert strategy (decompose before acting, evaluate source quality, adapt on findings, choose depth versus breadth), make planning visible, and carry the guardrails that bound the loop. The delegation contract - objective, output format, tool guidance, task boundaries, effort budgets - is Vol 15 AI-G67's; the orchestration anti-patterns (premature swarms, vague delegations) are AI-A21/AI-A22's.

Three layers share the work of directing an agent, and each guarantees what only it can. The system prompt (**AI-G94**) owns standing strategy - the heuristics that scale effort, expose planning, and bound the loop across every task the agent will meet. The delegation prompt (Vol 15, **AI-G67**) owns the per-task contract - objective, format, tool guidance, boundaries, effort budget - binding one task at a time, where standing strategy is too coarse and task-specific wording too perishable to keep. The harness (**AI-G90**) owns enforcement - the rules that must hold on every turn, held by permission rules and validators that cannot be argued with. Strategy that adapts, contracts that bind one task, enforcement that cannot be persuaded: a layer asked to do a neighbor's job fails in that neighbor's characteristic way - a system prompt carrying per-task detail goes stale by the second task, and a contract whose teeth are prose emphasis is a suggestion.

## 5.1 Guardrails

An agent system prompt does two jobs at once that a task prompt never faces: teach the strategy that chooses among actions the prompt cannot enumerate ahead of time, and bound the loop that strategy drives. **AI-G94** states both halves - effort-scaling heuristics with reasons, visible planning, spiral guards, and the never-list - and the enforcement split (AI-G90) decides where each half's guarantees actually live: the prompt persuades, the harness enforces.

- **AI-G94** Agent system prompts teach strategy and self-bound: effort-scaling rules are embedded in the prompt (match work to task complexity; stop when the goal's evidence is met, AI-G71); planning steps are explicit and inspectable (AI-G19's durable state); guardrails against known spirals are stated as heuristics with reasons (AI-P31) - "you have enough results" beats an unbounded instruction to be thorough; and the prompt names what the agent must never do (AI-G90's enforcement split: the never-list is backed by the harness, not by wording).

The texture of a working heuristic line - a register to match, not wording to copy: "Stop and report when the evidence answers the goal's question, even if the answer is inconclusive; inconclusive is a result." The reason attached is what lets the heuristic survive the case its author did not anticipate (AI-P31): an agent that knows why stopping early is correct can apply the rule to a situation the example never described.

The migration in motion, for a never-list item. A system prompt carries "never push to main" as emphasized prose. The agent obeys for days, then pushes once while resolving a rebase - the model read the instruction as intention, not as a wall. The diagnostic is the repetition: the rule is re-emphasized, the miss recurs, and repeated emphasis on a rule the model still misses is **AI-G90**'s signal that the rule lives in the wrong layer (AI-A29's incantation pile assembling one brick at a time). The move: the never-list item leaves the prompt's prose and enters the harness as a permission rule - the push to main is blocked mechanically, the agent sees the block and routes around it (open a branch, open the merge request), and the prompt's wording shrinks to the reason and the sanctioned alternative. What remains in prose is judgment ("prefer feature branches, because review happens there"); what moved to the harness is the bound ("main is not pushable"). The prompt persuades; the rule cannot be persuaded - which is the property the rule needed.

# 6. Agent Adherence Checklist

- [ ] AI-C32 My prompt passes the colleague test: a newcomer could execute it without clarification (AI-P30).
- [ ] AI-C33 Constraints carry their reasons; instructions state what to do, not only what to avoid (AI-P31, AI-G89).
- [ ] AI-C34 Structure is sectioned with stable-before-volatile ordering, explicit ambiguity handling, and a closing verification instruction (AI-G87).
- [ ] AI-C35 Examples are canonical, diverse, versioned, and free of personal data (AI-G88, AI-G9).
- [ ] AI-C36 Output formats are enforced structurally (prefill/structured modes/validators), never parsed by hope (AI-G89, AI-G7).
- [ ] AI-C37 Every must-happen rule is enforced deterministically in the harness; no rule is held up by emphasis alone (AI-G90).
- [ ] AI-C38 Template variables are typed and validated; the model snapshot is pinned and the eval suite re-ran on every prompt or model change (AI-G92, AI-G93, AI-G10).
- [ ] AI-C39 My agent prompts embed effort-scaling and stop conditions, expose planning, and state never-dos backed by enforcement (AI-G94, AI-G71, AI-G90).

# 7. Extensibility and Cross-References

- Prompting technique evolves with the models it addresses: the constants are the specification standard (AI-P30-P32), proportionate technique selection (AI-G86), sectioned structure (AI-G87), structural output control (AI-G89), the judgment/enforcement split (AI-G90), and snapshot-pinned evaluation (AI-G93). New technique families (native reasoning modes, multimodal prompting, learned prompt optimization) enter the canon through Section 3's proportionality rule and the charter's extensibility path (Vol 0, Section 3.4) with evaluation evidence, not folklore.
- Standing assumptions this volume records: prescriptiveness decreases as capability rises (the same prompt needs fewer crutches on each model generation - re-simplify deliberately on upgrade per AI-G93). The trend is a prior, not a law: capability gains are uneven across task types, and format-bound work still rewards explicit specification even on models that need no scaffolding for reasoning - re-test the canon's rungs on each upgrade rather than assuming they decay uniformly. If models become reliably intent-reading such that terse specifications suffice, the canon's lower rungs are relaxed deliberately through an addendum - never silently.
- **Cross-references:** prompts as interface specifications, artifacts, and evaluated changes - Vol 7, Section 3; output contracts and bounded repair loops - Vol 7 (AI-G1, AI-G7); instructions/data separation and injection resistance - Vol 7 (AI-G8) and Vol 3 (SC-G30); skill instructions and progressive disclosure - Vol 7, Section 5.3; tool descriptions as prompts for behavior - Vol 15, Section 6 and Vol 7, Section 6; context assembly, budgets, and cache-aware ordering - Vol 14; delegation contracts and harness enforcement - Vol 15, Sections 3-4; models as pinned dependencies - Vol 2, Section 9; precedence, tiers, exceptions - Vol 0.

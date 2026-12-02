R E S E A R C H R E P O R T · S O L U T I O N A R C H I T E C T U R E 

# **From Epic to Enterprise-Ready Solution** 

Best practices for taking epics and stories through technical design and solution architecture — and the non-functional requirements needed to operationalize the result at enterprise scale. 

##### **Compiled:** October 2026 

**Method:** Web research across SAFe, ISO/IEC 25010, Google SRE, AWS Prescriptive Guidance, SEI/CMU, DORA, Martin Fowler, Richards & Ford, Intercom (RICE), Agile Business Consortium (MoSCoW), OpenSpec, the Kanban Method (Anderson & Carmichael), and practitioner BA/architecture sources 

**Scope:** Epic governance · solution design workflow · architecture decision records · story decomposition · backlog prioritization · kanban flow & harness requirements · enterprise NFR catalog · NFR verification in CI/CD 

This report synthesizes publicly available best-practice sources, cited throughout as [S1]–[S18] and consolidated in Section 13. Statements not attributable to a source reflect widely accepted industry practice. 

From Epic to Enterprise-Ready Solution 

Research Report · October 2026 

## **1. Executive Summary** 

**The core finding:** successful epic delivery is not a documentation exercise — it is a sequence of enforceable contracts. The epic's **lean business case and MVP** contract the investment decision; the **non-functional requirements (NFRs)** contract the quality attributes that shape the architecture; **architecture decision records (ADRs)** contract the design decisions; and **automated NFR gates in CI/CD** contract the operational guarantees. Teams that skip any of these contracts discover the missing requirement in production, paid for by customers. 

Key findings from the research: 

1. **NFRs are the primary input to architecture.** A functional requirement ("display a product catalog") can be met with one database query; the NFR ("<200 ms for 10,000 concurrent users") is what drives CDN placement, caching layers, read replicas, and connection pooling. Skipping NFRs means designing for correctness alone, with performance left to chance [S3]. 

2. **Unspecified quality is expensive.** Carnegie Mellon's Software Engineering Institute estimates 60–80% of software development cost stems from rework, much of it traceable to poorly specified or missing quality attributes [S3]. 

3. **Every epic needs an MVP and a lean business case before design begins.** Epics are significant initiatives governed at portfolio level through a Kanban system, implemented via the Lean Startup cycle (build MVP → measure → pivot or persevere) [S1]. 

4. **Design decisions must be recorded as ADRs** — for structure, NFRs, dependencies, interfaces, and construction techniques. Accepted ADRs are immutable; change happens by superseding ADR [S6]. 

5. **NFRs must be written as testable, percentile-based SLIs/SLOs with explicit load conditions** — "API response < 500 ms" is meaningless without "at N concurrent users with X transaction mix" [S3][S4]. 

6. **NFR verification must be continuous** — smoke tests at commit, full load tests at staging, synthetic SLO monitoring with error budgets in production [S3]. 

7. **Availability targets are economic decisions.** Each additional "nine" multiplies infrastructure cost and operational complexity; four-nines typically forces multi-region active-active architecture [S3]. 

8. **Structure is a decision, not a default.** Monolith-first evidence, SOLID, bounded contexts, Conway's Law, and the twelve-factor operational contract (Section 5) are the raw material of structural design — and every structural choice is captured as an ADR [S9][S10]. 

9. **Prioritization runs on two engines, with a spec per increment.** Business demand is scored with WSJF (cost of delay ÷ job size) and RICE (reach × impact × confidence ÷ effort) under MoSCoW budget rules; technical work competes as quadrant-classified debt; and each ranked increment becomes an OpenSpec change folder — a reviewable plan before code, a verifiable delta after (Section 6) [S16][S17]. 

10. **Execution is a pull system.** The work flows as a kanban system: WIP limits turn the ranked queue into pull, classes of service encode cost-of-delay policy, flow metrics and probabilistic forecasting make delivery predictable, and seven cadences drive evolutionary improvement — with the in-house harness specified as a requirements set, not a tool purchase (Section 7) [S18]. 

### **<mark>Scope of this report</mark>** 

|**SECTION**|**WHAT IT ANSWERS**|
|---|---|
|**2.**Epic foundations|What an epic must have before design starts (SAFe practices)|
|**3.**The solution-architecture workflow|A 6-step epic → operationalized-solution process|
|**4.**Architecture design practices|Quality attributes, ADRs, intentional vs. emergent design|



Compiled from public best-practice sources 

Page 2 of 44 

From Epic to Enterprise-Ready Solution 

Research Report · October 2026 

|**5.**Architecture concepts & principles|Vocabulary and laws: trade-offs, the "–ilities", SOLID, bounded contexts,<br>Conway's Law, monolith-first, twelve-factor|
|---|---|
|**6.**Backlog prioritization|WSJF · RICE · MoSCoW · debt-quadrant budgeting · the decision sequence ·<br>OpenSpec change folders|
|**7.**Kanban flow system|Six practices · classes of service · service levels & probabilistic forecasting · flow<br>metrics · cadences · STATIK · harness requirements (HR-01–16)|
|**6.**Epic decomposition|Slicing epics into features and sprintable stories|
|**7.**Enterprise NFR catalog|Every common NFR category to operationalize at scale|
|**8.**Making NFRs enforceable|Template, worked example, verification strategy, CI/CD gates|
|**9.**Operationalizing at enterprise scale|Platform engineering, governance, DORA, error budgets|
|**10.**Pitfalls & adoption roadmap|Anti-patterns and a 30/60/90-day plan|
|**Appendices A–D**|Epic framing checklist · NFR intake questionnaire · prioritization scoring sheet ·<br>kanban harness checklist|



Compiled from public best-practice sources 

Page 3 of 44 

From Epic to Enterprise-Ready Solution 

Research Report · October 2026 

## **2. Epic Foundations — What an Epic Needs Before Design** 

The Scaled Agile Framework (SAFe) defines an **epic** as "a significant solution development initiative" — substantial enough that stakeholders must align on intent and expected benefits before investment, and significant enough to warrant portfolio-level oversight [S1]. Epics differ from projects: they are not financial allocations but are managed through a **portfolio Kanban system** that provides visibility from approval through implementation and validation [S1]. 

#### **2.1 Two epic types, two design conversations** 

|**EPIC TYPE**|**PURPOSE**|**DESIGN CONVERSATION CENTERS ON**|
|---|---|---|
|**Business epic**|Delivers value directly to the customer [S1]|User journeys, functional architecture,<br>market-facing NFRs (latency, availability,<br>accessibility, conversion)|
|**Enabler epic**|Enhances the architectural runway to support<br>future business or technical needs [S1]|Infrastructure, patterns, technical-debt<br>reduction, platform NFRs (scalability,<br>observability, security posture)|



#### **2.2 The mandatory pre-design artifacts [S1]** 

|**ARTIFACT**|**PURPOSE**|
|---|---|
|**Expected outcomes &**<br>**business benefits**|Clearly defined and agreed by stakeholders — the success measure the design must serve<br>[S1]|
|**Minimum Viable Product**<br>**(MVP)**|The smallest solution slice that tests the epic's benefit hypothesis; every epic requires one<br>[S1]|
|**Lean business case**|Used to evaluate cost, value, duration, and risk — and to estimate the cost of the epic [S1].<br>Standard contents below.|
|**Epic owner**|A single accountable individual who shepherds the epic through the portfolio Kanban<br>(standard SAFe role)<br>**practice**|
|**Portfolio Kanban approval**|Epics must be approved by Portfolio Leadership before implementation [S1]|
|**Lean Startup cycle plan**|How the epic will be implemented: build the MVP, measure with leading indicators, then pivot<br>or persevere [S1]|



###### **WHY THIS MATTERS FOR ARCHITECTS** 

The architecture must stay traceable to the epic's benefit hypothesis. If the MVP disproves the hypothesis, the architecture pivots too — which is why SAFe's guidance is to build **just enough** architecture to support the upcoming set of features rather than designing the whole epic up front [S1][S2]. 

#### **2.3 Lean business case — minimum viable contents** 

|**FIELD**|**DESCRIPTION**|
|---|---|
|Problem / opportunity statement|What is broken or missing, quantified (lost revenue, cost, risk, compliance exposure)|
|Proposed solution description|One-paragraph solution intent — the "what," not the "how"|
|Benefit hypothesis|The falsifiable statement the MVP will prove or disprove|
|Leading indicators|Early measures that validate the hypothesis before full investment|
||What is explicitly in and out of the MVP|



Compiled from public best-practice sources 

Page 4 of 44 

From Epic to Enterprise-Ready Solution 

Research Report · October 2026 

|MVP definition & scope<br>guardrails||
|---|---|
|Cost & duration forecast|Estimate of the epic's cost and duration [S1]|
|Risks & compliance constraints|Regulatory, security, data-residency, and dependency risks|
|Alternatives considered & do-|Cost of doing nothing; competitor or COTS alternatives|
|nothing case||



Compiled from public best-practice sources 

Page 5 of 44 

From Epic to Enterprise-Ready Solution 

Research Report · October 2026 

## **3. The Solution-Architecture Workflow — Epic to Operationalized Solution** 

Synthesis of the researched practices yields a seven-step workflow, executed as a flow system governed by Kanban (Section 7). Each step produces an artifact with an owner; each artifact is a contract enforced by the next step. 

- **1 Frame the epic.** Confirm outcomes, benefits, MVP, and lean business case exist and are approved (Section 2). _Owner: Epic Owner + Product Management._ Gate: no design work starts until this is signed — unframed epics produce architecture that answers the wrong question. 

- **2 Elicit and quantify NFRs.** Translate stakeholder wishes ("the site must handle Black Friday") into testable SLI/SLO statements with explicit load conditions, categorized by the ISO/IEC 25010 quality model, mapped to the driving architecture characteristics (Section 5.1) [S11], and tuned to the deployment type (cloud, SaaS, on-prem, hybrid, COTS). Apply the full catalog in Section 9. _Owner: Architect + BA + SRE/Perf Engineering._ This step precedes design on purpose — NFRs shape the architecture, not the reverse [S3]. 

- **3 Design the candidate architecture and record ADRs.** Produce just enough design: C4 context, container, and component views plus deployment/data-flow views for the target scale. Capture every architecturally significant decision — structure, NFR approach, dependencies, interfaces, construction techniques — as an ADR with context, decision, and consequences [S6]. Perform explicit trade-off analysis of the top options (e.g., monolith vs. services, build vs. buy, sync vs. async) with documented consequences — the first law of software architecture is that everything is a trade-off [S11] (Section 5.2). _Owner: Architect + tech leads._ 

- **4 Prototype, spike, and validate the MVP hypothesis.** De-risk the highest-uncertainty NFRs and assumptions with cheap, disposable probes: a load test on a representative stack slice, a latency test on the slowest integration, a security spike on the riskiest auth flow. Validate the MVP against the lean business case's leading indicators; pivot or persevere [S1]. _Owner: Epic Owner + delivery team._ 

- **5 Prioritize the backlog — business and technical engines.** Score business demand with WSJF (cost of delay ÷ job size) and RICE (reach × impact × confidence ÷ effort), tag and budget technical debt as a first-class backlog citizen using the debt quadrant, and enforce the capacity budget rules (Must-have ≤ 60%, protected enabler/debt slice). Map the ranked increments to OpenSpec change folders so every prioritized item becomes a reviewable, verifiable unit of work (Section 6); ranked items are pulled into delivery at a Replenishment Meeting (Section 7.5). _Owner: Product Management + Epic Owner + architects (debt scoring)._ 

- **6 Decompose into features, stories, and enablers.** Slice vertically by value, size stories to a sprint, cascade epic-level NFR acceptance criteria into every story, and carry platform work as enablers (exploration, architecture, infrastructure, compliance) [S2][S5]. Section 8 gives the full method. _Owner: Product Owner + team._ 

- **7 Operationalize and continuously verify.** Stand up the enterprise NFRs from Section 9 (observability, runbooks, on-call, backup/DR, audit), wire NFR gates into CI/CD (Section 10), and run production SLO monitoring with error budgets and chaos validation [S3]. The kanban system’s flow metrics and cadences (Section 7.5) provide the operating rhythm for this step. _Owner: Platform/SRE + delivery team._ 

#### **3.1 Workflow gates and artifacts** 

|**STEP**|**EXIT GATE**|**ARTIFACT**|**DEFINITION-OF-**<br>**DONE CHECK**|
|---|---|---|---|
|1. Frame||Epic lean business case||



Compiled from public best-practice sources 

Page 6 of 44 

From Epic to Enterprise-Ready Solution 

Research Report · October 2026 

||Lean business case + MVP approved by<br>portfolio [S1]||Benefit hypothesis is<br>falsifiable; MVP is the<br>smallest testable slice|
|---|---|---|---|
|2. NFRs|NFR register reviewed by tech lead [S4]|Testable NFR register<br>(Section 10 template)|Every NFR has metric<br>+ threshold +<br>conditions + test<br>strategy|
|3. Design|ADR review accepted; C4 views peer-<br>reviewed [S6]|Solution architecture doc +<br>ADR log|Every significant<br>decision has a<br>recorded "why"|
|4. Validate|MVP measured against leading indicators<br>[S1]|Pivot/persevere decision|Highest-risk NFRs<br>demonstrated, not<br>assumed|
|5. Prioritize|WSJF/RICE and debt scores signed; capacity<br>budget respected (Must-have ≤ 60%) [S13]<br>[S14][S15]|Ranked backlog + debt<br>register + OpenSpec change<br>folders|Top-ranked item has a<br>reviewed OpenSpec<br>proposal before code<br>exists|
|7. Decompose|Stories meet INVEST and Definition of Ready|Backlog: features, stories,<br>enablers [S2]|NFR criteria inherited<br>by every story|
|8. Operate|SLOs monitored; error budget policy active<br>[S3]|Runbooks, dashboards, DR<br>evidence|Every NFR has a<br>production verification<br>path; kanban system<br>live with WIP limits,<br>classes of service,<br>and cadences<br>(Section 7)|



Compiled from public best-practice sources 

Page 7 of 44 

From Epic to Enterprise-Ready Solution 

Research Report · October 2026 

## **4. Architecture Design Practices — Best of Breed** 

### **<mark>4.1 Quality attributes drive the architecture</mark>** 

NFRs "don't just describe quality — they shape the infrastructure." The SEI's Alejandro Gomez frames the distinction precisely: a statement like "the system shall handle 1,000 concurrent users with 99th-percentile response under 3 seconds" specifies capacity and performance — _how well_ the system handles an operational condition — not _what_ the system does [S3]. Design sessions should therefore open with the NFR register, not the functional backlog. 

### **<mark>4.2 Record decisions as Architecture Decision Records</mark>** 

AWS Prescriptive Guidance defines an ADR as "a document that describes a choice the team makes about a significant aspect of the software architecture," capturing the decision, its context, and its consequences [S6]. The ADR process outputs a **decision log** that gives project context plus implementation and design detail — members skim headlines for overview and read ADRs for depth [S6]. 

|**WRITE AN ADR FOR EVERY**||
|---|---|
|**ARCHITECTURALLY**<br>**SIGNIFICANT DECISION**|**EXAMPLES**|
|**AFFECTING…**||
|Structure|Patterns such as microservices vs. modular monolith|
|Non-functional requirements|Security, high availability, fault tolerance|
|Dependencies|Coupling of components|
|Interfaces|APIs and published contracts|
|Construction techniques|Libraries, frameworks, tools, and processes|



Trigger taxonomy from Richards & Ford (2020), as adopted by AWS Prescriptive Guidance [S6]. Functional and nonfunctional requirements are the most common ADR inputs [S6]. 

###### **ADR PROCESS RULES [S6]** 

- **Focus on the why.** The ADR's power is recording the _reason_ for the decision — this makes adoption easier and prevents architects who were not involved from casually overruling it later. 

- **Immutability.** Once accepted, an ADR is immutable. New insight ⇒ propose a _new_ ADR; when accepted, it **supersedes** the old one (which is marked Superseded, never edited). 

- **States & lifecycle.** Proposed → (review meeting: 10–15 min silent read, then discuss comments) → Accepted (timestamped, versioned, stakeholder list) or Rejected (with reason recorded to prevent relitigating) or stays Proposed with assigned action items. 

- **Use ADRs in code review.** Reviewers confronting a change that violates an ADR ask the author to update the code and share the ADR link; merge follows approval. 

### **<mark>4.3 Balance intentional architecture with emergent design</mark>** 

SAFe's guidance: architecture delivered as **"just enough runway"** — the technical foundation needed to support the upcoming set of features, built incrementally rather than through comprehensive up-front design [S2]. Runway work is implemented as **enablers** , which fall into four categories [S2]: 

**ENABLER CATEGORY TYPICAL CONTENT** 

Compiled from public best-practice sources 

Page 8 of 44 

From Epic to Enterprise-Ready Solution 

Research Report · October 2026 

|Exploration|Spikes, R&D, prototypes to test the riskiest unknowns (feeds step 4)|
|---|---|
|Architecture|Runway items: shared services, patterns, interface contracts|
|Infrastructure|Platforms, pipelines, environments, capacity|
|Compliance|Regulatory, security, audit, and assurance work|



Enablers follow the same definition and management rules as epics, features, capabilities, and stories — i.e., they are sized, prioritized, and delivered iteratively like any other work, keeping architectural investment continuous rather than episodic [S2]. 

### **<mark>4.4 Document intent with a lightweight Solution Architecture Document</mark>** 

Modern practice (reflected in current SAD best-practice guides and the C4 model) is to keep the SAD short and diagram-centric [S7]: 

- **C4 views:** System context → Containers → Components, plus deployment and data-flow views for the target scale 

- **Decision log:** the ADR collection, linked from the SAD [S6][S7] 

- 

- **NFR register:** the testable NFRs from Section 10, referenced by the views they constrain 

- 

- **Trade-off analysis:** for the 3–5 most consequential decisions, document the options considered, evaluation criteria, and why the winner won 

- **Docs-as-code:** the SAD and ADRs live in the repository, versioned and reviewed like software 

- 

### **<mark>4.5 Design anti-patterns to avoid</mark>** 

|**ANTI-PATTERN**|**SYMPTOM**|**CORRECTION**|
|---|---|---|
|Big design up front|100-page design before code; constant rework as<br>reality diverges|Just-enough runway + ADRs;<br>let the rest emerge [S2]|
|NFR theater|NFR register exists but nothing tests it|Every NFR gets an SLI, test<br>strategy, and CI gate (Section<br>9)|
|Copy-paste NFRs|Requirements lifted from a prior project; discovered<br>to be physically incompatible with the chosen vendor<br>architecture at detailed design — one real project<br>paid six weeks of delay and a steering-committee<br>renegotiation [S4]|Validate every NFR against<br>this deployment's architecture;<br>demand vendor evidence, not<br>assurances [S4]|
|Architecture by resume|Trendy tech chosen before requirements|ADRs force the "why" to be<br>written [S6]|
|Unaffordable nines|Availability SLA set without cost modeling;<br>architecture can't deliver it [S3]|Model downtime budget vs.<br>infrastructure cost per nine<br>(Section 8)|
|**Monolith-first / sacrificial**<br>**architecture**|Jumping to fine-grained microservices on day one<br>despite Fowler's evidence that successful<br>microservice systems almost always started as a<br>monolith that got too big; even advocates concede<br>the MicroservicePremium slows simpler applications,<br>and unstable early boundaries make later inter-<br>service refactoring expensive [S9]|Start modular-monolith, peel<br>services at the edges as<br>boundaries stabilize; adopt the<br>twelve-factor contract [S10] so<br>any extraction is low-friction<br>(Section 5.6–5.7)|



Compiled from public best-practice sources 

Page 9 of 44 

From Epic to Enterprise-Ready Solution 

Research Report · October 2026 

|Horizontal-silo slicing|"Build all the UI, then all the API, then the DB" — no|Vertical slices that deliver user|
|---|---|---|
||value ships for months|value each iteration [S5]|



Compiled from public best-practice sources 

Page 10 of 44 

From Epic to Enterprise-Ready Solution 

Research Report · October 2026 

## **5. Software Architecture Concepts & Principles** 

Structural design decisions are the ones hardest to reverse, so they need a shared vocabulary, a few reliable heuristics, and explicit trade-off analysis. This section assembles the canonical concepts the workflow in Section 3 draws on — as principles to reason with, not rules to obey blindly (architecture has no universal best practices; the analysis is always contextual [S11]). 

### **<mark>5.1 Architecture characteristics — the "–ilities" that define success</mark>** 

**Architecture characteristics** (informally, "the –ilities"; externally visible as the NFRs of Section 9) are the measurable criteria that define what "success" means for a system, and they are **orthogonal to domain functionality** [S11] — which is precisely why this report insists the NFR register precedes the structural design. Well-chosen characteristics are explicit, measurable, ideally quantifiable (a percentage, a time interval, a volume), and few in number: over-specification kills iteration speed, so focus on those the business genuinely needs [S11]. 

### **<mark>5.2 The laws of software architecture</mark>** 

|**LAW**|**STATEMENT**|**IMPLICATION FOR THE**<br>**EPIC WORKFLOW**|
|---|---|---|
|**First law [S11]**|_"Everything in software architecture is a trade-off."_|Every ADR must name what<br>was sacrificed (Section 3,<br>step 3); "it depends" is the<br>correct starting answer, made<br>precise by the NFR register|
|**Second law [S11]**|_"Why is more important than how."_|The ADR template records<br>context and consequences —<br>the_reasons_— not just the<br>chosen mechanism [S6]|



**Trade-off analysis in practice:** for the 3–5 most consequential decisions (e.g., monolith vs. services; sync vs. async; build vs. buy), document options, evaluation criteria weighted by the driving architecture characteristics, and the expected bad or good parts of each candidate — the "expected bad parts" note records what you knowingly sacrificed [S11]. 

### **<mark>5.3 Principles of good structure — SOLID and the modular pillars</mark>** 

**SOLID** (Robert C. Martin, early 2000s) — the five class-level design principles that keep code maintainable and scalable [S12], applied at component level when designing the solution: 

|**#**|**PRINCIPLE**|**ONE-LINE MEANING**|**ARCHITECTURAL**<br>**CONSEQUENCE**|
|---|---|---|---|
|S|**Single Responsibility**<br>**(SRP)**|Every class should have only one responsibility<br>or reason to change|One reason to change per service<br>or component; no "util" or<br>"common" dumping-ground<br>modules|
|O|**Open/Closed (OCP)**|Open for extension, closed for modification|Add capabilities via new plug-ins/<br>handlers, not by editing the core<br>— keeps the runway stable|
|L|**Liskov Substitution (LSP)**|||



Compiled from public best-practice sources 

Page 11 of 44 

From Epic to Enterprise-Ready Solution 

Research Report · October 2026 

||Subtypes must be substitutable for their base<br>types without surprises|Interface contracts behave<br>predictably across<br>implementations (drivers,<br>providers, test doubles)|
|---|---|---|
|I<br>**Interface Segregation**<br>**(ISP)**|Clients should not be forced to depend on<br>interfaces they do not use|Purpose-built, small interfaces;<br>consumers depend only on what<br>they call|
|D<br>**Dependency Inversion**<br>**(DIP)**|High-level modules should not depend on low-<br>level modules; both should depend on<br>abstractions|Domain logic behind abstractions;<br>swappable infrastructure (DB,<br>queue, vendor APIs) for portability|



At the architecture scale these extend into the modular pillars: **coupling** — keep it low, so modules can evolve independently (a prerequisite for later decomposition [S9]) — and **cohesion** — keep it high, so each module's elements belong together and change for the same reasons **practice** <mark>.</mark> 

### **<mark>5.4 Bounded contexts and DDD — where service boundaries come from</mark>** 

- **Bounded Context** (Eric Evans, Domain-Driven Design): an explicit boundary within which a domain model applies; used to define the _appropriate locations for domain-specific boundaries_ and to keep each model small, coherent, and independently evolvable **practice** <mark>.</mark> 

- **Ubiquitous language:** a common, agreed vocabulary within each boundary between developers and domain experts; the vocabulary used to describe the system should align with how the domain experts talk **practice** <mark>.</mark> 

- **Why it matters here:** stable service boundaries "are essentially the task of drawing up the right set of BoundedContexts" [S9]; DDD's bounded contexts provide the principled method for choosing them. 

### **<mark>5.5 Conway's Law — architecture mirrors organization</mark>** 

|**CONCEPT**|**CONTENT**|
|---|---|
|**Conway's Law**<br>**practice**|Organizations design systems that mirror their own communication structure — split<br>teams into frontend and backend and the system will split the same way|
|**Team Topologies**<br>**practice**|Organize into four team types — stream-aligned, enabling, complicated-subsystem,<br>platform — to manage cognitive load and own bounded contexts end-to-end; the platform<br>team is the natural owner of the "paved road" of Section 10.4|
|**Inverse Conway Maneuver**<br>**practice**|When the desired architecture and the current org structure conflict, change the teams<br>first: design the team structure around the architecture you want, rather than letting<br>communication paths dictate it|
|**Cognitive load**<br>**practice**|Each team's domain scope is sized to what it can understand and operate; this caps<br>service granularity as much as any technical criterion does|



### **<mark>5.6 Monolith-first — the evidence-based default [S9]</mark>** 

Studying how teams actually succeed with microservices, Martin Fowler observed: "Almost all the successful microservice stories have started with a monolith that got too big and was broken up. Almost all the cases where I've heard of a system that was built as a microservice system from scratch, it has ended up in serious 

Compiled from public best-practice sources 

Page 12 of 44 

From Epic to Enterprise-Ready Solution 

Research Report · October 2026 

trouble" [S9]. Hence the **monolith-first strategy** : build a new application as a monolith initially, even if it will likely benefit from microservices later [S9]. Three drivers [S9]: 

1. **YAGNI:** early on, how sure are you the idea will be useful? A simplistic first version that works beats a perfectly scalable unknown; the first phase prioritizes speed of feedback [S9]. 

2. **The MicroservicePremium:** the cost of managing a suite of services slows a team down, favoring a monolith for simpler applications [S9]. 

3. **Boundary stability:** microservices "only work well if you come up with good, stable boundaries between the services"; refactoring between services is far harder than in a monolith, and even experienced architects struggle to get boundaries right at the start. A monolith lets you discover the right boundaries before a microservices design "brushes a layer of treacle over them" [S9]. 

|**MONOLITH-FIRST ROUTE [S9]**|**NOTES**|
|---|---|
|Design a careful, modular monolith|The logical route — but decomposition attempts on arbitrarily coupled systems|
|(clean API boundaries, deliberate data<br>storage)|have often ended in a mess; success cases "required a relatively good modular<br>design to start with" [S9]|
|Gradually peel off microservices at the<br>edges|The most common route; leaves a quiescent monolith core while most new<br>development happens in services [S9]|
|Sacrificial architecture: replace the<br>monolith entirely|"Don't be afraid of building a monolith that you will discard, particularly if a<br>monolith can get you to market quickly" [S9]|
|Start coarse-grained, split as boundaries<br>stabilize|Two-ish coarse services reduce inter-service refactoring while teams learn; split<br>finer as knowledge grows [S9]|



###### **COUNTERARGUMENTS FOWLER RECORDS [S9]** 

Starting with microservices lets teams build the rhythm and discipline of service development from day one and scales the engineering organization more easily; discipline is required to keep a monolith modular enough to split later. And a caution in both directions: you cannot assume an arbitrary system can be taken apart into microservices, and Fowler explicitly flags that advice here "must be seen as tentative" — decide per epic, and record the decision as an ADR [S9]. 

### **<mark>5.7 Twelve-factor — the operational contract for cloud-native services [S10]</mark>** 

The **twelve-factor app** is a methodology for building software-as-a-service apps that use declarative setup automation, keep a clean contract with the underlying OS for maximum portability, suit modern cloud platforms, minimize divergence between development and production, and scale up _without significant changes to tooling, architecture, or development practices_ [S10]. It applies to any language and any backing services (database, queue, memory cache) [S10]. 

|**#**<br>**FACTOR**|**REQUIREMENT [S10]**|**WHY IT MATTERS AT**<br>**ENTERPRISE SCALE**|
|---|---|---|
|1<br>**Codebase**|One codebase tracked in revision control, many<br>deploys|Traceability from deploy to<br>commit; supports ADR/review<br>discipline|
|2<br>**Dependencies**|Explicitly declare and isolate dependencies|Reproducible builds; supply-<br>chain scanning|
|3<br>**Config**|Store config in the environment|One artifact across<br>environments; secrets kept out of<br>code|



Compiled from public best-practice sources 

Page 13 of 44 

From Epic to Enterprise-Ready Solution 

Research Report · October 2026 

|4|**Backing services**|Treat backing services as attached resources|Swap DB/queue/cache per<br>environment; vendor portability|
|---|---|---|---|
|5|**Build, release, run**|Strictly separate build and run stages|Immutable releases with unique<br>IDs and rollback capability|
|6|**Processes**|Execute the app as one or more stateless processes|Elastic horizontal scaling<br>(Section 9.3); nothing persists<br>locally|
|7|**Port binding**|Export services via port binding|Self-contained services;<br>container/sidecar friendliness|
|8|**Concurrency**|Scale out via the process model|Scales by adding processes, not<br>growing one instance|
|9|**Disposability**|Maximize robustness with fast startup and graceful<br>shutdown|Fast scale-down, safe deploys,<br>resilient to crashes|
|10|**Dev/prod parity**|Keep development, staging, and production as similar<br>as possible|Directly underwrites the<br>environment-parity rule of<br>Section 10.6 [S3]|
|11|**Logs**|Treat logs as event streams|Aggregated, shipped to<br>observability tooling (Section<br>9.10)|
|12|**Admin processes**|Run admin/management tasks as one-off processes|Migrations/backups run in the<br>same environment as the app<br>code|



###### **CONNECTING PRINCIPLES TO THE WORKFLOW** 

Step 3 (design + ADRs) applies 5.2 and 5.5–5.6: trade-off analysis over the driving –ilities (5.1), boundaries from bounded contexts (5.4), Conway-conscious team design (5.5), monolith-first as the default heuristic [S9]. Step 6 (decomposition) applies 7.3 at component level. Step 7 (operationalize) treats the twelve factors [S10] as the minimum conformance bar for any service that claims horizontal scalability, portability, or dev/prod parity — three of the NFR categories in Section 9. 

Compiled from public best-practice sources 

Page 14 of 44 

From Epic to Enterprise-Ready Solution 

Research Report · October 2026 

## **6. Prioritizing the Backlog — Business and Technical Perspectives** 

Decomposition (Section 8) produces candidate increments; prioritization decides the order. Both perspectives must be run — business value alone produces feature factories that rot the platform, while technical merit alone builds elegant platforms nobody funds. The workflow therefore inserts an explicit prioritization step between MVP validation and decomposition, governed by a fixed capacity budget: enabler and debt-retirement capacity is funded every iteration (Section 4.3), and demand-side work fills the remainder under the budget rules below. 

### **<mark>6.1 Business perspective — score the economics</mark>** 

|**FRAMEWORK**|**FORMULA / RULE**|**WHEN TO USE IT**|
|---|---|---|
|**WSJF**[S13]|WSJF = Cost of Delay ÷ Job Size, where Cost<br>of Delay = user–business value + time criticality<br>+ risk reduction / opportunity enablement;<br>scored relatively (Fibonacci-style), never<br>absolutely|Sequencing a portfolio of sizable items (features,<br>epics): the highest value-per-unit-of-size goes first,<br>maximizing total value delivered over time. Re-score as<br>values and sizes change — WSJF is re-computed each<br>planning event, not carved in stone.|
|**RICE**[S14]|RICE = Reach × Impact × Confidence ÷ Effort;<br>Reach = customers per period, Impact per<br>person (massive 3×, high 2×, medium 1×, low<br>.5×, minimal .25×), Confidence (100% / 80% /<br>50%), Effort in person-months|Comparing heterogeneous ideas with data discipline.<br>Intercom built it to defeat three temptations: pet ideas<br>we would use ourselves, clever ideas over important<br>ones, and the exciting over the already-committed.<br>Confidence is the honesty check — weak estimates<br>surface in the score instead of hiding inside it.|
|**MoSCoW**<br>[S15]|Must / Should / Could / Won't-have (this time);<br>budget rules: Must-haves ≤ 60% of effort, a<br>sensible Could-have pool (~20%); Should- and<br>Could-haves are the first removed when the<br>timescale is threatened|Scope-guarding a fixed-dated increment (the MVP<br>slice). It protects the deadline by pre-agreeing what<br>gets cut, and pairs naturally with the epic's MVP<br>guardrails (Section 2.3).|



**How they fit together:** WSJF to sequence the queue, RICE to sanity-check item-level economics with data, MoSCoW to guard each increment's scope. None is a substitute for judgment: RICE's authors are explicit that a lower-scoring item may still go first — a dependency, a table-stakes commitment to customers, or a hard date can legitimately override the score [S14] — and the reason should be recorded on the backlog item. WSJF embodies the same trade-off discipline as the first law of software architecture (Section 5.2): the queue is a portfolio of trade-offs, made explicit. 

### **<mark>6.2 Technical perspective — make debt a first-class backlog citizen</mark>** 

Technical work competes with features for the same capacity, so it needs its own value language. Fowler's debt quadrant supplies it [S16] — the useful distinction is not "debt vs. non-debt" but **prudent vs. reckless** , crossed with **deliberate vs. inadvertent** : 

|**DEBT CLASS [S16]**|**WHAT IT LOOKS LIKE**|**PRIORITIZATION TREATMENT**|
|---|---|---|
|**Deliberate + prudent**|A conscious shortcut taken to reach a<br>release, with the short-term benefit and long-|Schedule the pay-down like a loan: it earned<br>value by shipping; pay it when the interest|
||term cost known|starts to bite (typically when the touched area<br>sees change again)|
|**Deliberate + reckless**|"Quick and dirty" chosen because the team<br>believes it cannot afford clean code|Usually wrong: people underestimate the<br>DesignPayoffLine, and the whole point of<br>good design is to make you go faster [S16].|



Compiled from public best-practice sources 

Page 15 of 44 

From Epic to Enterprise-Ready Solution 

Research Report · October 2026 

|||Score as negative-value work; require a<br>written ADR with the pay-down trigger before<br>allowing it|
|---|---|---|
|**Inadvertent + prudent**|The design was right when written; a year of<br>learning revealed what it should have been —<br>"inevitable" even for excellent teams [S16]|Expected, budgetable maintenance: fold into<br>the steady enabler allocation rather than<br>escalating it|
|**Inadvertent + reckless**(a<br>mess)|Debt from ignorance of design practice;<br>cripples with interest payments|Stop generating it (training, review gates);<br>retire opportunistically as the code is touched,<br>and explicitly whenever it blocks a ranked<br>feature|



**Operationalizing the technical view:** keep a visible **debt register** (each entry tagged with its quadrant class, its "interest" — where it slows or breaks things — and a pay-down estimate) · dedicate a fixed slice of every iteration to debt retirement as part of the enabler capacity (Section 4.3) · let **SLOs and error budgets arbitrate** : reliability work jumps the queue when the budget is burning (Section 11.2) · retire debt opportunistically wherever a ranked feature already touches the code · never accept reckless-deliberate debt without an ADR that names the interest and the pay-down trigger [S16][S6]. Run the register through the kanban system as its own work stream: debt items carry their own classes of service — most pay-down work is standard or intangible — so the same pull, WIP-limit, and cost-of-delay machinery that sequences features sequences debt retirement (Section 7.3). 

### **<mark>6.3 The decision sequence — what gets worked on, in what order</mark>** 

Run the queue through these gates, in order: 

1. **Compliance and safety first.** Regulatory, security, and data-protection obligations are non-negotiable and date-bound; they bypass scoring and are simply scheduled **practice** <mark>.</mark> 

2. **Live SLO breaches next.** Reliability or performance work on an error budget in deficit outranks new features; "every outage is treated as equally urgent" is the symptom of skipping this gate (Section 11.2) [S3]. 

3. **Unblockers and dependencies.** An item that a top-ranked item depends on inherits its urgency regardless of its own score — dependencies are a legitimate override of the arithmetic [S14]. 

4. **Score the remainder on both engines.** Business demand: WSJF and RICE [S13][S14]. Technical demand: debt-register items scored by interest rate vs. pay-down cost, quadrant-tagged [S16]. Platform demand: enabler work funded continuously (Section 4.3) [S2]. 

5. **Enforce the budget rules.** Must-haves ≤ 60% of the increment's capacity [S15]; the debt/enabler slice is protected, not raided; MVP guardrails respected (Section 2.3). 

6. **Commit the top of the queue to OpenSpec change folders.** The ranked increments become reviewable, verifiable units of work (Section 6.5). 

### **<mark>6.4 Fast filtering — does this item deserve a spec at all?</mark>** 

Prioritization also decides _process weight_ . OpenSpec's own guidance is blunt: it is not needed for one-line fixes or throwaway prototypes; use it where agreement matters — most non-trivial, multi-file work [S17]. Promote a ranked item to a change folder when: 

|**✓**|**PROMOTE TO AN OPENSPEC CHANGE FOLDER WHEN…**|**KEEP IT LIGHTWEIGHT WHEN…**|
|---|---|---|
|☐|It spans several files, adds a schema change, or would benefit from|It is a typo fix, copy tweak, or a prototype you|
||a short design doc [S17]|will delete in a week [S17]|



Compiled from public best-practice sources 

Page 16 of 44 

From Epic to Enterprise-Ready Solution 

Research Report · October 2026 

|☐|Requirements living only in chat history would let the agent guess; a<br>spec locks intent before implementation [S17]|The change is exploratory — run /<br>opsx:explore first and promote only what<br>survives|
|---|---|---|
|☐|Behavior changes must be reviewable — a delta spec diffs cleanly<br>because it only describes what changed [S17]|"It looks right" is an acceptable acceptance<br>bar|
|☐|It must be verifiable — scenarios exist that /opsx:verify can check<br>the implementation against [S17]|It is a throwaway spike feeding an ADR|



Exploration itself costs nothing to prioritize: **/opsx:explore** is a no-stakes thinking mode — the agent investigates the codebase, sketches options, and challenges assumptions while writing nothing unless asked [S17] — making it an ideal pre-emption check for queue candidates before they consume a sprint slot. 

### **<mark>6.5 OpenSpec — the operational unit of prioritized work</mark>** 

OpenSpec is a lightweight, open-source spec-driven development CLI whose premise matches this report's thesis exactly: AI coding assistants are powerful but unpredictable when requirements live only in chat history, so it adds a lightweight spec layer to agree on what to build _before_ any code is written [S17]. Its philosophy: _fluid not rigid, iterative not waterfall, easy not complex, built for brownfield — not just greenfield_ [S17]. 

|**STAGE (/**<br>**OPSX:)**|**WHAT HAPPENS [S17]**|**ROLE IN PRIORITIZATION &**<br>**ARCHITECTURE**|
|---|---|---|
|**explore**|Thinking mode: investigates the codebase, asks the<br>questions that matter, sketches options, challenges<br>assumptions; never writes code; output is "a sharper<br>idea"|Free pre-emption check for queue candidates:<br>size the item, surface hidden dependencies and<br>NFR implications before it spends a sprint slot|
|**propose**|Drafts<br>`openspec/changes/<name>/` containing<br>proposal.md (why the change exists and what it<br>changes), delta specs (testable requirements and<br>scenarios), optional design.md (technical approach),<br>and tasks.md — stops at the plan, no code yet|The reviewed plan is the contract: epic-level<br>NFR criteria and ADR intent are encoded into<br>the spec before implementation starts|
|**apply**|Works through tasks.md in a fresh session, checking<br>off tasks as they land; resumes at the first unchecked<br>task after interruption; "progress lives in the tasks.md<br>checkboxes — there is no hidden state"|Execution honors the priority decision; state<br>survives context resets because it lives in files|
|**verify**|Checks the implementation against the spec — it<br>exists specifically to catch generated code that<br>contradicts its own spec; run it on anything non-trivial|Extends the verification discipline of the CI/CD<br>NFR gates (Section 10.6) to spec conformance|
|**archive**|Merges delta specs into<br>`openspec/specs/` — the<br>durable current-state description of the system — and<br>files the change under<br>`openspec/changes/`<br>`archive/` ;a drift check aborts the archive if two<br>changes touched the same requirement|The spec tree becomes the architectural runway<br>record: what the system does and why it<br>changed, versioned in Git alongside the ADR log<br>[S6][S17]|



**Deltas, not documents.** Changes are specified as **ADDED / MODIFIED / REMOVED** deltas against only the requirements a change touches — never a full-system rewrite. That is what keeps ceremony proportional to the increment, and it is why OpenSpec is brownfield-first: "you never document your whole application before getting value, you just document the slice each real change touches" [S17]. This is the same just-enoughrunway posture as Section 4.3 and the same immutable-record discipline as the ADR log (Section 4.2). 

Compiled from public best-practice sources 

Page 17 of 44 

From Epic to Enterprise-Ready Solution 

Research Report · October 2026 

###### **OPENSPEC CAVEATS TO PLAN FOR [S17]** 

- **Spec bloat is a real risk:** agents can turn a thirty-minute feature into an 800-line spec; OpenSpec caps the injected context at 50KB to force discipline, but trimming generated specs down to what is load-bearing remains a human habit. Budget review time in the item's estimate. 

- **Parallel changes to one requirement:** archiving applies a MODIFIED delta as a whole-block replace; the drift check now aborts and asks for a refresh, but sequence same-area changes deliberately anyway. 

- **Declined proposals leave no memory by default:** nothing stops an agent from re-proposing a rejected idea — adopt a decision-memory convention so rejections persist in the archive. 

- **Model choice matters:** high-reasoning models are recommended for planning and implementation, with a clean context window before apply. 

###### **CONNECTING PRIORITIZATION TO THE WORKFLOW** 

Step 5 of the workflow (Section 3) applies this section: WSJF/RICE/MoSCoW over the decomposed candidates (6.1), debt-register items scored per quadrant (6.2), the gate sequence of 6.3, spec-worthiness filtering (6.4), and OpenSpec change folders as the committed unit (6.5). The workflow gates table (Section 3.1) gains a "Prioritize" exit gate, and Appendix C provides the combined scoring sheet. 

Compiled from public best-practice sources 

Page 18 of 44 

From Epic to Enterprise-Ready Solution 

Research Report · October 2026 

## **7. Running the Work as a Kanban System — Flow, Service Levels, Harness** 

Kanban is "a method for defining, managing, and improving services that deliver knowledge work," and a "start with what you do now" method — a catalyst for rapid, focused evolutionary change that reduces resistance by respecting current practice [S18]. It is the operating system for everything this report has designed so far: the portfolio Kanban holds epics (Section 2), the prioritization gates feed a ranked queue (Section 6), and Kanban turns that queue into a pull system with enforceable flow policies. Its six foundational principles set the tone: start with what you do now and respect existing roles; agree to pursue improvement through evolutionary change; encourage acts of leadership at every level; understand and focus on customer needs and expectations; **manage the work and let people self-organize around it** ; and evolve policies to improve customer and business outcomes [S18]. Its three agendas — sustainability (sustainable pace, balanced demand and capability), service orientation (fit-for-purpose delivery), and survivability (staying adaptive) — are the value case for building the harness at all [S18]. 

### **<mark>7.1 What makes a flow system a kanban system [S18]</mark>** 

- **Visual signals limiting WIP:** cards on a board whose displayed WiP Limits prevent too much (or too little) work entering the system [S18]. 

- **Defined commitment and delivery points:** the commitment is an explicit or tacit agreement that the customer wants an item and will take delivery of it, and the service will produce and deliver it [S18]. 

- **Pull, not push (deferred commitment):** the request for work is separated from the commitment to do work; new items are pulled only when capacity becomes available [S18]. 

- **Upstream (Discovery) Kanban:** before the commitment point sit options — requests that may or may not be selected — with a process for selecting among them [S18]. 

|**KANBAN ELEMENT**|**WHERE IT LIVES IN THIS REPORT'S PROCESS**|
|---|---|
|Options pool (upstream)|The ranked backlog of Section 6 — candidates scored by WSJF/RICE, debt register,<br>enablers|
|Commitment point|A reviewed OpenSpec proposal accepted for a change folder (Section 6.5) —<br>agreement before any code exists|
|The system (WIP-limited pull)|Steps 6–7 of the workflow: decomposition into work items, implementation, verification<br>(Sections 8, 10)|
|Delivery point|The verified, archived increment — tasks complete, deltas merged (Section 6.5)|
|Portfolio tier|The SAFe portfolio Kanban gating epics (Section 2) — Kanban is scale-free: the same<br>practices apply at every level of the item hierarchy [S18]|



### **<mark>7.2 The six general practices, applied to the epic process [S18]</mark>** 

|**PRACTICE**|**CORE CONTENT [S18]**|**APPLICATION HERE**|
|---|---|---|
|**1. Visualize**|Board with columns per process step, WIP|One board per service; swimlanes per class of|
||limits displayed, policies visible (e.g.,|service; blocked items flagged with reason;|
||summaries between columns of what must be|column-exit policies mirror the OpenSpec task|
||true to move on), card design, blocked-item|gates|
||indicators||
|**2. Limit WIP**|Max limits prevent starting new work without<br>downstream capacity; min limits trigger|The enforcement mechanism for the capacity<br>budget of Section 6.3 — Must-have ceilings,|



Compiled from public best-practice sources 

Page 19 of 44 

From Epic to Enterprise-Ready Solution 

Research Report · October 2026 

||replenishment; a WIP-limited system is a pull<br>system; excess WIP lengthens lead times,<br>and limiting WIP provokes the improvement<br>conversation|protected debt/enabler lanes, and per-person<br>limits to curb multitasking are all WIP policies|
|---|---|---|
|**3. Manage flow**|Maximize delivery of value, minimize lead<br>time, be predictable; manage bottlenecks and<br>blockers; cost of delay is the key lens;**Little's**<br>**Law**(average WIP = average delivery rate ×<br>average lead time, for non-trending systems<br>where nothing is lost) shows that optimizing<br>lead time requires limiting WIP|Flow reviews over the metrics of Section 7.5;<br>blockers and dependencies surfaced as first-<br>class data; Little's Law validates the WIP limits<br>set in 7.2|
|**4. Make policies**<br>**explicit**|Policies are sparse, simple, well-defined,<br>visible,**always applied**, and readily<br>changeable by those providing the service;<br>examples: WIP limits, capacity allocation,<br>definitions of done/exiting criteria,<br>replenishment and queuing disciplines|The policy registry (harness requirement HR-07)<br>holds exactly these; policy changes are ADR-<br>adjacent decisions recorded with rationale<br>(Section 4.2)|
|**5. Implement feedback**<br>**loops**|Seven cadences — strategy review,<br>operations review, risk review, service<br>delivery review, replenishment meeting,<br>kanban meeting (daily), delivery planning —<br>drive evolutionary change; too-frequent<br>reviews change things before effects are<br>visible, too-infrequent lets poor performance<br>persist|Section 7.5 maps each cadence to the data it<br>needs; the Replenishment and Kanban<br>Meetings are the baseline pair [S18]|
|**6. Improve**<br>**collaboratively, evolve**<br>**experimentally**|Differentiation, selection, keeping/amplifying<br>useful change and dampening ineffective<br>change; models and the scientific method to<br>validate changes; no endpoint — perfection in<br>a changing fitness landscape is unattainable|The same experiment discipline as the NFR<br>gates (Section 10): change a policy, measure<br>the flow metrics, keep or reverse|



### **<mark>7.3 Classes of service and cost of delay [S18]</mark>** 

Kanban characterizes how an item's value decays with delay using four archetypes, and these "may define different classes of service, where different policies are applied to different types of work" [S18]: 

|**CLASS**|**COST-OF-DELAY SHAPE [S18]**|**POLICY TREATMENT IN THE HARNESS**|
|---|---|---|
|**Expedite**|Very high urgency|Dedicated swimlane, tightly capped (typically one at a<br>time), may jump queues; pulling one is a visible,<br>discussed event<br>**practice**|
|**Fixed date**|Cost of delay changes rapidly or steeply at a<br>known date (compliance deadlines, trade<br>shows, regulatory windows [S18])|Date-driven selection at Replenishment; starts sized<br>to be safely done before the date<br>**practice** ;matches<br>the compliance-first gate of Section 6.3|
|**Standard**|Increasing urgency — shallow at first,<br>accelerating before levelling out [S18]|The default class; ordered by the queuing discipline<br>(e.g., WSJF, Section 6.1)|
|**Intangible**|Low current urgency, likely to change<br>significantly at an indeterminate future point<br>[S18]|Where much debt pay-down and platform/enabler<br>work lives — protected capacity rather than date<br>commitment (Section 6.2)|



When estimating cost of delay is difficult — typical for intangible items such as risk reduction, exploration, and option creation — knowing the CoD archetype is often sufficient to guide selection and queuing decisions 

Compiled from public best-practice sources 

Page 20 of 44 

From Epic to Enterprise-Ready Solution 

Research Report · October 2026 

[S18]. Note also that **WSJF itself is a Kanban queuing discipline** : it orders work by maximum urgency (CoD per time) ÷ time to completion, proposed by Reinertsen [S18] — Section 6.1's business engine is literally a Kanban policy. 

### **<mark>7.4 Service levels and probabilistic commitments [S18]</mark>** 

Kanban distinguishes four service levels [S18]: 

|**LEVEL**|**MEANING [S18]**|
|---|---|
|Service Level Expectation (SLE)|What the customer expects|
|Service Level Capability|What the system can deliver (measured)|
|Service Level Agreement (SLA)|What is agreed with the customer|
|Service Fitness Threshold|The level below which service delivery is unacceptable|



**Commitments come from measured performance, not effort estimates.** Traditional effort-plus-risk forecasting (breaking work into small estimates, summing, then multiplying by a "risk factor" of 2–10) has "often proven spectacularly unsuccessful" [S18]. The Kanban alternative is **probabilistic forecasting** : run Monte Carlo simulations over the system's observed lead times and delivery rates (or considered range estimates until real data flows), and present completion dates with their likelihoods — e.g., 50%, 85%, and 95% confidence marks [S18]. Use **distributions, not averages** : lead-time histograms commonly show multiple peaks corresponding to different work types or classes of service, and single-value forecasts hide exactly this structure [S18]. Empirical analysis of many datasets shows knowledge-work lead times approximate Weibull distributions — agile projects around shape k ≈ 1.5 with fatter tails than the waterfall-like k = 2 [S18]. In practice an SLE is stated as a period plus a probability (e.g., "85% of standard items finish within 10 working days") **practice** <mark>.</mark> This is the flow-side sibling of the runtime SLO discipline in Section 10: SLOs govern the running service, SLEs govern the delivery pipeline, and both are percentile commitments with error/budget consequences. 

### **<mark>7.5 Flow metrics, charts, and the seven cadences [S18]</mark>** 

**Minimum dataset:** lead time, delivery rate, WIP, and cost (typically person-days) [S18]. The charts a kanban system needs [S18]: 

|**CHART**|**WHAT IT SHOWS / USE [S18]**|
|---|---|
|Lead-time scatterplot|Individual item lead times by delivery date; spots outliers|
|Cumulative Flow Diagram<br>(CFD)|Cumulative arrivals vs. departures; vertical gap ≈ average WIP, horizontal gap ≈ average<br>lead time, slope = delivery rate|
|Run charts (7-day rolling)|LT, delivery rate, WIP, and age of WIP over time — including the age of the oldest item in<br>progress|
|Control charts|Run/scatter with control ranges to trigger analysis of outliers; limited use in Kanban due to<br>knowledge-work variation|
|Distribution histograms|The distribution shapes that probabilistic forecasting requires|



**Blocker clustering** — grouping recorded blockers by common cause — is the risk-analysis input for the Risk Review cadence [S18]. The seven cadences and their purposes [S18]: 

|**CADENCE**<br>**SCOPE**<br>**PURPOSE [S18]**|
|---|



Compiled from public best-practice sources 

Page 21 of 44 

From Epic to Enterprise-Ready Solution 

Research Report · October 2026 

|Strategy Review|Multi-<br>service|Select services to provide; define "fit for purpose"; sense the external environment|
|---|---|---|
|Operations Review|Multi-<br>service|Balance resources across services to maximize value delivery against customer<br>expectations|
|Risk Review|Multi-<br>service|Understand risks to delivery, e.g., via blocker clustering|
|Service Delivery Review|One<br>service|Examine and improve the effectiveness of the service|
|Replenishment Meeting|One<br>service|Move items over the commitment point; oversee preparation of options for future<br>selection|
|Kanban Meeting|One<br>service|Daily coordination, self-organization, planning; focus on completing work and<br>unblocking, not on people's activity|
|Delivery Planning|One<br>service|Monitor and plan deliveries to customers|



Implementing seven cadences does not mean seven new meetings: fold cadence agendas into existing meetings, let one meeting cover several cadences, and treat the Replenishment and Kanban Meetings as the nearly-universal baseline [S18]. Add the operations, risk, and strategy reviews only once multiple services or teams run Kanban and cross-team coordination is genuinely needed **practice** <mark>.</mark> 

### **<mark>7.6 Introducing and scaling with STATIK [S18]</mark>** 

STATIK — the Systems Thinking Approach to Implementing Kanban — designs the system per service, iteratively rather than strictly sequentially [S18]: **Step 0** identify services; **1** understand what makes the service fit for purpose for the customer; **2** understand sources of dissatisfaction with the current system; **3** analyze demand; **4** analyze capability; **5** model the workflow; **6** discover classes of service; **7** design the kanban system; **8** socialize the design and negotiate implementation [S18]. Improving services in isolation risks suboptimization — the whole network's flow of value must be considered — and customer-facing services are often the right first targets [S18]. 

**Scaling** then proceeds along three dimensions [S18]: **width-wise** (extend the board across more of the item lifecycle, up- and downstream), **height-wise** (the same practices at personal, team, product/service, and portfolio levels — each with its own workflow and policies), and **depth-wise** (connecting multiple interdependent services through the cadence network, managing system leveling and system liquidity) [S18]. Progress is assessed with the **Kanban Litmus Test** — four prerequisite-ordered questions [S18]: (1) Has management behavior changed to enable Kanban? (2) Has the customer interface changed in line with Kanban? (3) Has the customer contract changed, informed by measured service levels? (4) Has the service delivery business model changed to exploit Kanban (classes of service, capacity allocation, demand shaping)? 

### **<mark>7.7 Kanban harness requirements — what the tooling must implement</mark>** 

Since the harness is being built in-house, the correct artifact is a **requirements set, not a tool choice** . Minimum credibility bar: the harness must implement a true kanban system — visual signals limiting WIP, with defined commitment and delivery points — not merely a task board (systems without WIP control between commitment and delivery are _protokanban_ , and "should not be viewed as endpoints" [S18]). The foundation is an **immutable event log of every state transition** : every flow metric and chart above is computed from state entry/exit timestamps, so the data model is the first design decision **practice** <mark>.</mark> Requirements: 

**ID REQUIREMENT** 

**DETAIL & RATIONALE** 

Compiled from public best-practice sources 

Page 22 of 44 

From Epic to Enterprise-Ready Solution 

Research Report · October 2026 

|HR-01|**Workflow modeling**|Columns = states with per-column entry/exit policies; swimlanes (per class of<br>service, customer, or item type); card content design per work-item type;<br>blocked-item indicators [S18]|
|---|---|---|
|HR-02|**WIP-limit engine**|Limits per column, per lane, and per person; max limits block new pulls, min<br>limits trigger replenishment; over-limit states visually explicit [S18]|
|HR-03|**Commitment & delivery points**|Configurable, timestamped points; upstream options pool (deferred<br>commitment) with selection state [S18]|
|HR-04|**Immutable event log**|Every state entry/exit, block/unblock, abort/discard, and expedite use<br>recorded append-only; metrics integrity depends on it (aborts and lost items<br>also break Little's Law's assumptions [S18])<br>**practice**|
|HR-05|**Classes of service**|Per-item CoS tagging; per-class selection and processing policies;<br>configurable queuing discipline (FIFO, WSJF order) [S18]|
|HR-06|**Blocker recording**|Reason, timestamp, affected items; clustering view by common cause for the<br>Risk Review [S18]|
|HR-07|**Policy registry**|Visible, versioned, sparse and simple policies; changeable by the service's<br>own people; "always applied" either enforced or visibly flagged when broken<br>[S18]|
|HR-08|**Flow-metrics engine**|Lead time, delivery rate/throughput, WIP, age of WIP (incl. oldest item), flow<br>efficiency (touch time ÷ time in process); sliceable by state, class, and service<br>[S18]|
|HR-09|**Chart set**|Lead-time scatterplot, CFD, 7-day rolling run charts (LT/DR/WIP/age),<br>distribution histograms [S18]|
|HR-10|**Probabilistic forecasting**|Monte Carlo over historical throughput/lead times; percentile outputs<br>(50/85/95%); range-estimate fallback before history exists [S18]|
|HR-11|**Service-level configuration**|SLE per class (period + probability), capability tracking, fitness thresholds,<br>and alerting on breach [S18]|
|HR-12|**Cadence support**|Data views and agendas per cadence: ordered options + CoD/CoS view for<br>Replenishment; flow view for the daily Kanban Meeting; blocker-clustering<br>view for Risk Review; cross-service balance for Operations Review [S18]|
|HR-13|**Item hierarchy**|Portfolio → product/service → team boards, each with its own workflow and<br>policies (scale-free practice) [S18]|
|HR-14|**Process integration**|OpenSpec change folders ↔ cards (status sync both ways; archive events<br>close cards) (Section 6.5); CI/CD and verification status on cards (Section<br>10.6); links to ADRs and the debt register (Section 6.2)|
|HR-15|**Multi-service views**|Cross-service dependency and blocker map; system-leveling and liquidity<br>indicators for the Operations Review [S18]|
|HR-16|**Harness NFRs**|The harness is itself a production service: apply the enterprise NFR catalog<br>(Section 9) — availability, security/auditability, observability, maintainability —<br>plus API-first access so automation and future tooling integrate without<br>screen scraping<br>**practice**|



Compiled from public best-practice sources 

Page 23 of 44 

From Epic to Enterprise-Ready Solution 

Research Report · October 2026 

###### **CONNECTING KANBAN TO THE WORKFLOW** 

Step 5 (prioritize) ends at the options pool; the **Replenishment Meeting** is where ranked items cross the commitment point [S18]. Step 6 (decompose) creates the work items, each carrying a class of service (7.3) and inheriting the epic's NFR criteria (Section 8.3). Step 7 (operate) runs on WIP limits (7.2), cadences (7.5), and flow metrics; OpenSpec apply/verify states (Section 6.5) are the kanban system's in-flight columns, and archiving is the delivery point. STATIK (7.6) is how each new service designs its own system; the Litmus Test (7.6) and Appendix D measure how far the harness has come. 

Compiled from public best-practice sources 

Page 24 of 44 

From Epic to Enterprise-Ready Solution 

Research Report · October 2026 

## **8. Decomposing the Epic into Features and Stories** 

Without decomposition, "Epics stay in the backlog for months, teams can't start work, progress is unknowable, and stakeholders ask when it will ship." With it, "stories fit in 1–2 sprints, the team can start immediately, progress is measurable, and stakeholders see incremental value" [S5]. 

### **<mark>8.1 The seven-step decomposition process [S5]</mark>** 

1. **Understand the epic (5 min).** What problem does it solve? Who benefits? What is the business outcome? What hard constraints (timeline, budget)? What is the minimum viable feature? [S5] 

2. **Identify the user value per slice.** If a candidate story has no user value (e.g., "implement database indexing for performance"), it is _not a story_ — make it a task under another story [S5]. 

3. **Find the slice lines.** Look for natural boundaries (strategies in 8.2). For an upload-and-extract epic: Slice 1 upload (UI + storage), Slice 2 extract (processing), Slice 3 review/correct (feedback UI), Slice 4 confirm/ trigger (email + workflow) — each slice is 1–2 stories of 5–13 points [S5]. 

4. **Write the first story on the happy path.** The simplest, core value first: "As a user, I can upload a PDF from my device," with explicit acceptance criteria and an explicit NOT-INCLUDED list deferring OCR, extraction, and notifications to later stories [S5]. 

5. **Write follow-on stories.** Each builds on the previous, adding one capability, with dependencies recorded ("depends on: Story 1 — upload works") [S5]. 

6. **Extract technical work as tasks/subtasks.** Credential setup, schema migrations, bucket config, unit tests — attached as subtasks of the story they support, not shipped as fake stories [S5]. 

7. **Validate & prioritize.** Checklist: every story has clear user value; stories are 5–13 points (2–3 points acceptable for the first story); no dependency blocks Story 1; team can estimate each; order respects dependencies; total points fit team velocity [S5]. 

### **<mark>8.2 Slicing strategies [S5]</mark>** 

|**STRATEGY**|**BEST FOR**|**EXAMPLE**|
|---|---|---|
|By feature / format (happy<br>path first)|Multi-format or multi-variant deliverables|Export epic: CSV first (simplest, most used),<br>then Excel, JSON, PDF last (most complex)<br>[S5]|
|By user role / persona|Same feature for different user types|Analytics dashboard: team lead view first,<br>then manager cross-team benchmarks, then<br>admin settings [S5]|
|By data scope|Features over growing datasets|Notifications: own events (polling) → team<br>events (filtered) → real-time push<br>(infrastructure upgrade, same UX) [S5]|
|By workflow stage|Multi-step processes|Upload → process → review → trigger [S5]|
|By business rule / variation<br>**practice**|Complex rule sets|Simplest pricing rule first; add discount tiers,<br>edge cases, retroactivity later|



### **<mark>8.3 Acceptance-criteria inheritance — NFRs cascade down [S5]</mark>** 

When breaking down an epic, acceptance criteria cascade. **Epic-level criteria apply to every story** so that no story re-litigates them: 

Compatibility: works in Chrome, Safari, Firefox; mobile responsive [S5] 

- 

Compiled from public best-practice sources 

Page 25 of 44 

From Epic to Enterprise-Ready Solution 

Research Report · October 2026 

Performance: e.g., <100 ms to render 1,000 tasks [S5] 

##### • 

- Accessibility: e.g., WCAG 2.1 AA [S5] 

Each story then adds its own specific criteria on top of the inherited epic-level set [S5]. This is the mechanism by which the enterprise NFR catalog (Section 9) reaches every increment of code. 

### **<mark>8.4 Common decomposition pitfalls and fixes [S5]</mark>** 

|**PITFALL**|**EXAMPLE**|**FIX**|
|---|---|---|
|Story too big|"Build entire checkout flow"|Split: payment-method selection → address entry<br>→ review → confirm|
|Story too small|"Update button color to blue"|Combine with related work, or make it a task|
|Story unclear|"Improve performance"|Rewrite: "As a user, checkout loads in under 2 s<br>(vs. 8 s)"|
|No acceptance criteria|"Add user profile page"|Add criteria: shows name, email, avatar, settings<br>link|
|Technical instead of user<br>value|"Refactor authentication module"|Reframe: "As a user, I can stay logged in for 30<br>days without re-authenticating"|
|Dependencies blocking Story<br>1|"Story 1 needs DBA schema<br>changes"|Start with a simpler story that doesn't need the<br>DBA; defer schema to Story 2|
|Forgot edge cases|"Export data" (no empty-data<br>handling)|Add: "If no data, show helpful message, offer<br>sample export"|



### **<mark>8.5 Worked example — from epic to sprint plan [S5]</mark>** 

|**ARTIFACT**|**CONTENT**|
|---|---|
|Epic<br>(undecomposed)|"Add notifications to the platform" — 3 months in the backlog; team reaction: "This is huge. Where do<br>we even start?"|
|Story 1 (3 pts)|Email notifications on task assignment|
|Story 2 (2 pts)|In-app notification bell icon|
|Story 3 (5 pts)|Notification preferences (settings page)|
|Story 4 (8 pts)|Realtime websocket updates|
|Story 5 (5 pts)|Mobile push notifications|
|Delivery plan|Sprint 31: Stories 1–2 (5 pts) · Sprint 32: Stories 3–4 (13 pts) · Sprint 33: Story 5 (5 pts) — epic<br>complete in 3 sprints with incremental value each sprint|



Compiled from public best-practice sources 

Page 26 of 44 

From Epic to Enterprise-Ready Solution 

Research Report · October 2026 

## **9. The Enterprise NFR Catalog — Operationalizing at Scale** 

ISO/IEC 25010:2023 formalizes the internationally recognized NFR taxonomy across nine quality characteristics — performance efficiency, reliability, compatibility, interaction capability, security, maintainability, portability, usability, and functional suitability [S3]. The standard explicitly links NFR definition to test planning: eliciting requirements and identifying testing objectives are two sides of the same engineering contract [S3]. Practitioner checklists extend this to ~14 operational categories with numeric thresholds [S8], and NFR sets differ by deployment type — cloud, SaaS, on-prem, hybrid, and COTS each need their own set, validated against the actual vendor architecture before sign-off [S4]. 

**How to use this catalog:** every category below is expressed as the **default enterprise posture** plus the **measurable thresholds** to negotiate per epic. Mark each requirement Mandatory / Desirable / Optional based on regulatory obligation, risk appetite, and business impact — not technical preference [S4]. Source tags: [S3] RadView NFR guide · [S4] BA Toolkit templates · [S8] Forasoft 2026 checklist · **practice** = widely accepted industry practice added by this report. 

### **<mark>9.1 Performance efficiency & latency</mark>** 

**Default posture:** p95/p99 thresholds for every critical endpoint and page, always bound to load conditions. Percentiles are mandatory — averages hide tail latency: an endpoint averaging 180 ms can have a p99 of 2,400 ms; at 100,000 requests per busiest hour, that is 1,000 users with unacceptable latency [S3]. 

**Reference benchmarks when no baseline exists** [S3] — starting points to validate under load, not universal standards: 

|**APPLICATION TYPE**|**METRIC**|**TARGET**|
|---|---|---|
|E-commerce page load|p95 TTFB + render|< 2 s (Google: 53% mobile abandonment at 3<br>s)|
|E-commerce add-to-cart API|p95 response|< 500 ms|
|Financial trade execution|p99 response|< 500 ms (MiFID II best-execution<br>obligations)|
|Financial risk calculation|p95 response|< 200 ms (real-time dashboards)|
|SaaS productivity dashboard|p95 full render|< 3 s|
|Mobile API|p95 server response|< 300 ms (network adds 100–400 ms)|
|Internal report generation|p95 execution|< 5 s|
|Real-time dashboard updates|Propagation|< 1 s at 500 active sessions [S8]|
|Batch processes|Completion window|Within defined business SLA (e.g., overnight<br>financial reports) [S4]|



### **<mark>9.2 Throughput & concurrency</mark>** 

- Throughput is an **independent NFR dimension** : a system can serve sub-200 ms individual requests while collapsing under concurrent load if the throughput ceiling is too low [S3]. 

- **Little's Law** (N = λ × R) is the joint-feasibility check: 500 concurrent users at 200 ms requires ≥ 2,500 req/s; infrastructure sustaining only 1,200 req/s will queue requests and degrade latency [S3]. 

Compiled from public best-practice sources 

Page 27 of 44 

From Epic to Enterprise-Ready Solution 

Research Report · October 2026 

- **Derive concurrency from business data:** peak_nfr_users = historical peak × growth factor × safety margin — e.g., 1,500 × 2.0 × 1.5 = 4,500 concurrent users [S3]. 

- **Business-derived throughput:** 10,000 orders/hour ≈ 2.8 orders/s average; apply a 3–4× burst multiplier for flash-sale spikes → NFR: sustain 10 order transactions/s without SLO degradation [S3]. 

- SaaS-style defaults: support 10,000 concurrent users without degradation; scale up 500% during peaks without manual intervention [S4]. 

### **<mark>9.3 Scalability</mark>** 

##### Specify **both axes** [S3][S4]: 

|**AXIS**|**EXAMPLE REQUIREMENT**|
|---|---|
|Horizontal|"Sustain 10,000 concurrent users across N nodes with p95 within SLO and no more than 5%<br>throughput degradation per added node" [S3]|
|Vertical|"Maintain SLOs with CPU utilization ≤ 70% at peak on a 16-core configuration" [S3]|
|Elasticity|Auto-scale on demand spikes [S4]; scale independently per tenant/customer configuration [S4]|
|Hybrid rebalancing|Dynamic resource allocation between on-prem and cloud; automatic workload rebalancing during<br>contention [S4]|
|Growth headroom|Support a 200% increase in active users over 3 years (COTS procurement default) [S4];<br>additional modules without full reinstallation [S4]|



### **<mark>9.4 Availability — choose the nines deliberately</mark>** 

Each additional nine multiplies infrastructure cost and operational complexity; setting an availability target without understanding its infrastructure implications "is how organizations end up with SLAs they can't afford to meet" [S3]. 

|**AVAILABILITY**|**ANNUAL**<br>**DOWNTIME**|**MONTHLY**<br>**DOWNTIME**|**TYPICAL SYSTEM CATEGORY**|
|---|---|---|---|
|99%|87.6 hours|7.3 hours|Internal tools, batch processing|
|99.9% ("three<br>nines")|8.76 hours|43.8 min|Standard SaaS, e-commerce|
|99.95%|4.38 hours|21.9 min|Business-critical SaaS|
|99.99% ("four<br>nines")|52.6 min|4.38 min|Financial services, healthcare|
|99.999% ("five<br>nines")|5.26 min|26.3 s|Telecom, critical infrastructure|



###### **COST OF THE FOURTH NINE [S3]** 

Moving 99.9% → 99.99% shrinks the monthly downtime budget from 43.8 minutes to 4.38 minutes — which changes the architecture from "a single redundant pair" to **multi-region active-active with automated failover, health-check intervals under 10 s, and zero-downtime deployment pipelines** . For most B2B SaaS, 99.9% offers the better cost-to-reliability ratio; reserve four nines for payment processing, healthcare, or systems where downtime has regulatory or safety consequences. Vendor SLA defaults: cloud infrastructure 99.99% with crossregion failover ≤ 30 s; SaaS 99.9% with regional redundancy and failover ≤ 5 min; hybrid combined 99.95% [S4]. 

Compiled from public best-practice sources 

Page 28 of 44 

From Epic to Enterprise-Ready Solution 

Research Report · October 2026 

### **<mark>9.5 Reliability & fault tolerance</mark>** 

- Fault-tolerance and recoverability are core reliability sub-characteristics [S3]; validated by soak tests (error rate < 0.1% with no resource-leak trend) and chaos engineering [S3]. 

- Failover mechanisms required for critical services (on-prem default) [S4]; redundant network paths for uninterrupted connectivity (cloud default) [S4]; no single points of failure across on-prem _and_ cloud in hybrid [S4]. 

- Realistic user-load realism matters for reliability evidence: user mix, transaction mix, think times, and parameterized data — otherwise the test validates the cache, not the system [S3]. 

### **<mark>9.6 Disaster recovery & continuity</mark>** 

- Document **RTO** (recovery time objective) and **RPO** (recovery point / data-loss objective) explicitly for every service tier [S3]. 

- Defaults by deployment type: cross-region failover ≤ 30 s (cloud) · failover to backup region ≤ 5 min (SaaS) · failover nodes within 60 s of detected downtime and ≤ 5 min data loss (hybrid) · DR systems scale to replicate the entire workload in under 10 minutes (cloud) [S4]. 

- Backups must be easily restorable for business continuity and must support hybrid scenarios [S4]. **practice** DR tests are scheduled and evidenced (restore drills), not assumed. 

### **<mark>9.7 Security</mark>** 

|**CONTROL AREA**|**ENTERPRISE DEFAULT REQUIREMENT [S3][S4]**|
|---|---|
|Encryption|TLS 1.3 in transit; AES-256 at rest; end-to-end encryption between environments in hybrid;<br>encrypted payload overhead < 10%|
|Access control|RBAC with granular, configurable roles and permissions; least privilege|
|Authentication|MFA for all administrative functions/accounts; authentication latency < 200 ms|
|Compliance|GDPR, CCPA, HIPAA, PCI DSS or industry-specific standards as applicable [S4]|
|Third-party assurance|Detailed vulnerability management policy for vendor/COTS components [S4]|
|Integration security<br>**practice**|Secrets in a vault, not config; dependency and container vulnerability scanning in CI; threat<br>model per epic|



### **<mark>9.8 Privacy & regulatory compliance practice</mark>** 

- Regional data-privacy compliance (GDPR, CCPA) [S4]; data residency/sovereignty per organization's ICT principles [S4]. 

- Records of processing, lawful-basis tracking, data-subject request workflows (export/erasure), and DPIA for high-risk processing **practice** <mark>.</mark> 

- Industry regulation mapping per epic (HIPAA, PCI DSS, SOX, MiFID II) — regulatory latency and audit obligations become NFRs with the same rigor as performance [S3]. 

### **<mark>9.9 Auditability & data governance</mark>** 

- Immutable, tamper-proof audit logs of all administrative activities, access changes, configuration updates, user-role/permission changes, and cross-environment data transfers [S4]. 

- Audit-log retention ≥ 12 months with export capability, or per regulation (HIPAA etc.) [S4]. 

Compiled from public best-practice sources 

Page 29 of 44 

From Epic to Enterprise-Ready Solution 

Research Report · October 2026 

- Logs stored securely and accessible for audit (on-prem default) [S4]; audit trails meeting compliance standards (GDPR/HIPAA) in hybrid [S4]. 

- **practice** Data lineage, data classification/labeling, and retention & lifecycle policies (archive → purge) for all 

- data stores. 

### **<mark>9.10 Observability, monitoring & alerting</mark>** 

- Real-time performance/health dashboards [S4]; unified dashboards spanning cloud and on-prem in hybrid [S4]; built-in vendor monitoring integrated with third-party monitoring systems [S4]. 

- Threshold alerting — e.g., resource utilization > 80% [S4]; alerts on environment synchronization discrepancies in hybrid [S4]. 

- Production: continuous synthetic monitoring against SLOs; alert when SLO burn rate exceeds budget; page on-call when error budget < 10% remaining [S3]. 

- **practice** The SLI → SLO → SLA hierarchy (measure → target → consequence) is the organizing framework 

- for all operational NFRs [S3]. 

### **<mark>9.11 Supportability & incident operations practice</mark>** 

- Runbooks per failure mode; defined on-call rotation and escalation matrix; incident-severity taxonomy with response targets. 

- Support SLAs for third parties: e.g., critical bugs resolved within 48 hours (COTS default) [S4]; dedicated vendor support channels (SaaS default) [S4]. 

- Blameless postmortems feeding the backlog; service ownership recorded in a service catalog/CMDB. 

### **<mark>9.12 Maintainability & operability</mark>** 

- Zero-downtime patching/updates (cloud) [S4]; automated patch management with zero downtime for critical patches (on-prem) [S4]; automated rollback for failed deployments (hybrid) [S4]. 

- Regular vendor updates and patches [S4]; complete vendor documentation of APIs, SDKs, and integration points [S4]. 

- **practice** CI/CD with automated tests as the default change path; documented, rehearsed deployment and 

- rollback procedures; dependency update cadence. 

### **<mark>9.13 Portability, compatibility & interoperability</mark>** 

- Containerization for deployment consistency [S4]; deployability across multiple providers to avoid vendor lock-in (cloud) [S4]; migration support to new hardware platforms and upgrade versions (COTS) [S4]; full workload migration between on-prem and cloud, with APIs for moving configurations (hybrid) [S4]. 

- Standard data-export formats (CSV, XML, JSON) [S4]; API-based integration with business systems such as CRM/ERP [S4]. 

- Compatibility under load: third-party integrations must add no more than a defined latency — e.g., ≤ 50 ms to transaction latency at peak (payment-gateway example) [S3]. 

- **practice** Browser/device matrix per epic-level criteria; API versioning and backward-compatibility policy; 

- data-import formats for migration in. 

Compiled from public best-practice sources 

Page 30 of 44 

From Epic to Enterprise-Ready Solution 

Research Report · October 2026 

### **<mark>9.14 Usability & accessibility</mark>** 

- WCAG 2.1 AA accessibility as a mandatory default across deployment types [S4]; screen-reader support (SaaS) [S4]; epic-level inheritance (Section 8.3) [S5]. 

- Error messages easily understandable by non-technical users; hybrid interfaces must clearly distinguish onprem vs. cloud data sources and identify the origin environment in errors [S4]. 

- Intuitive UI designed for non-technical users, with training (on-prem) [S4]; role-based access configuration customizable via the UI (cloud) [S4]. 

### **<mark>9.15 Cost & capacity governance practice</mark>** 

- Capacity planning tied to the concurrency formula (Section 9.2) with utilization headroom (≤ 70% CPU at peak) [S3]. 

- Cost budgets and per-unit economics (cost per transaction/user) monitored with the same dashboards as SLOs; alerts on cost-anomaly thresholds; chargeback/showback for shared platforms. 

- License and subscription headroom tracked against the growth factors used in the NFR derivation. 

### **<mark>9.16 Internationalization & localization practice</mark>** 

- UTC-normalized storage with timezone-aware display; locale-aware formatting of dates, numbers, and currency; i18n-ready UI strings; per-market legal/compliance variations where the epic operates. 

### **<mark>9.17 Deployment-type quick matrix [S4]</mark>** 

|**CATEGORY**|**CLOUD**|**SAAS**|**ON-PREM**|**HYBRID**|
|---|---|---|---|---|
|Availability|99.99%; cross-region<br>failover ≤ 30 s|99.9% per SLA;<br>regional redundancy;<br>failover ≤ 5 min|99.9% critical systems;<br>failover mechanisms|99.95% combined;<br>failover ≤ 60 s; ≤ 5 min<br>data loss|
|Performance|< 2 s normal load; 95%<br>of queries ≤ 3 s|< 2 s for 95% of<br>interactions; 10k<br>concurrent users|≥ 10,000 TPM real-<br>time; critical functions ≤<br>3 s peak|Cross-environment<br>latency ≤ 100 ms; sync<br>≤ 5 s for critical data;<br>10k users combined|
|Scalability|Auto-scale; DR<br>replicates workload <<br>10 min|500% peak scaling, no<br>manual intervention;<br>per-customer scaling|50k concurrent users;<br>vertical scaling without<br>major downtime|Dynamic allocation;<br>automatic workload<br>rebalancing|
|Security|TLS 1.3 / AES-256;<br>MFA for admin; regional<br>privacy laws|Encryption in transit &<br>at rest; MFA; granular<br>roles|AES-256 + TLS; strict<br>RBAC; MFA for admin<br>roles|Key sync between<br>environments; identity<br>policies across both;<br>end-to-end TLS 1.3|
|Auditability|Immutable logs of<br>admin activity|12-month retention with<br>export; all role changes<br>logged|Logs for all critical<br>admin actions; 12-<br>month retention|Cross-environment<br>transfers tracked;<br>GDPR/HIPAA trails|
|Maintainability|Zero-downtime<br>patching; full API/SDK<br>docs|Automated no-<br>downtime updates;<br>support channels|Automated zero-<br>downtime critical<br>patching|Automated rollback for<br>failed deployments|
|Portability|Multi-provider<br>deployability;<br>containerization|Restorable backups for<br>continuity|Standard export<br>formats; external API<br>integration|Migrate fully to on-prem<br>or cloud; APIs for config|



Compiled from public best-practice sources 

Page 31 of 44 

From Epic to Enterprise-Ready Solution 

Research Report · October 2026 

movement; hybridcapable backups 

Compiled from public best-practice sources 

Page 32 of 44 

From Epic to Enterprise-Ready Solution 

Research Report · October 2026 

## **10. Making NFRs Enforceable — Template, Verification, CI/ CD** 

### **<mark>10.1 The NFR specification template [S3]</mark>** 

Every NFR is "a single, testable statement with an explicit pass/fail threshold" written in this structure [S3]: 

```
NFR-ID:         [Unique identifier, e.g., NFR-PERF-001]
Category:       [ISO 25010 quality characteristic]
Requirement:    [Plain-language statement of the requirement]
SLI:            [What you measure — the metric and measurement method]
SLO:            [The target threshold — specific, numeric, percentile-based]
Conditions:     [Load level, user mix, data profile, environment]
Test Strategy:  [Load / stress / soak / spike test]
Pass Criteria:  [Explicit pass/fail rule]
Priority:       [Must-have / Should-have / Nice-to-have]
Owner:          [Team or individual responsible for validation]
Review Cadence: [How often this NFR is re-validated]
```

### **<mark>10.2 Worked example [S3]</mark>** 

|`NFR-ID:`|`NFR-PERF-003`|
|---|---|
|`Category:`|`Performance Efficiency — Time Behavior`|
|`Requirement:`|`Checkout API must respond within acceptable`|
||`latency under peak holiday load`|
|`SLI:`|`Server-side response time for /api/checkout`|
||`endpoint, measured at the load generator`|
|`SLO:`|`p95 < 800ms, p99 < 1,500ms`|
|`Conditions:`|`5,000 concurrent authenticated users,`|
||`70/30 browse-to-checkout transaction mix,`|
||`parameterized product and payment data`|
|`Test Strategy:`|`30-minute steady-state load test +`|
||`5-minute spike to 8,000 users`|
|`Pass Criteria:`<br>|`p95 < 800ms for 100% of 1-minute measurement`<br>`intervals during steady state; p95 recovers`|
||`to < 800ms within 90 seconds after spike`|
|`Priority:`|`Must-have (revenue-critical path)`|
|`Owner:`|`Performance Engineering team`|
|`Review Cadence:`|`Quarterly, plus ad-hoc before major releases`|



### **<mark>10.3 Rules for writing defensible NFRs</mark>** 

|**✓**|**RULE**|**RATIONALE / SOURCE**|
|---|---|---|
|☐|Always state metric + threshold +**conditions**|"API response < 500 ms" is meaningless without<br>"at N concurrent users with X transaction mix"<br>— a system meeting 500 ms at 100 users and<br>failing at 1,000 "hasn't violated a poorly written<br>NFR — it's exposed one" [S3]|
|☐|Never specify by "average" — use percentiles|p99/p99.9 show plausible worst case; median<br>shows the typical case; averages hide exactly<br>the users you most need to protect [S3]|



Compiled from public best-practice sources 

Page 33 of 44 

From Epic to Enterprise-Ready Solution 

Research Report · October 2026 

|☐|Derive thresholds from measured baselines + business risk<br>tolerance|Not copied from a blog post; combine load-test<br>baselines with stakeholder risk tolerance [S3]|
|---|---|---|
|☐|Prioritize Mandatory / Desirable / Optional by regulation, risk<br>appetite, business impact|Not by technical preference; validate with<br>business stakeholders and technical leads [S4]|
|☐|Never copy NFRs verbatim between projects or vendors|Real case: unreviewed copy-paste NFRs were<br>physically incompatible with the vendor's hosted<br>architecture → renegotiation, six-week delay<br>[S4]|
|☐|Validate vendor capabilities with evidence, not assurances|Before a requirement enters a contract, confirm<br>with evidence [S4]|
|☐|Align with the organization's ICT principles|Encryption, accessibility, data sovereignty,<br>interoperability standards — NFRs must<br>conform, not contradict [S4]|
|☐|Run the draft past a technical lead before sign-off|They spot gaps and contradictions invisible from<br>a pure BA perspective [S4]|
|☐|Model the cost of each availability "nine" before committing|Setting a target without infrastructure<br>implications produces SLAs you can't meet [S3]|
|☐|Every NFR gets an owner and review cadence|Re-validation is scheduled (e.g., quarterly + pre-<br>release), not ad hoc [S3]|



### **<mark>10.4 Translate stakeholder wishes into NFRs [S3]</mark>** 

|**BUSINESS PHRASE**|**QUALITY ATTRIBUTE (ISO**<br>**25010)**|**EXAMPLE METRIC / NFR**|
|---|---|---|
|"The site must handle Black Friday traffic"|Performance efficiency →<br>scalability|Sustain 50,000 concurrent users, p95 < 2 s|
|"Trades must execute quickly"|Performance efficiency → time<br>behavior|API p99 < 500 ms at 2,000 concurrent<br>users|
|"We can't afford downtime"|Reliability → availability|99.99% uptime (52.6 min downtime/year)|
|"Reports should load reasonably"|Performance efficiency → time<br>behavior|Dashboard render p95 < 3 s at 1,000<br>sessions|
|"The app must work on slow connections"|Performance efficiency →<br>resource utilization|Page payload < 1.5 MB; FCP < 2.5 s on<br>3G|
|"We need to pass the audit"|Security / compliance|Auth latency < 200 ms; encrypted payload<br>overhead < 10%|



Elicitation questions that surface NFRs early [S3]: "What's the highest concurrent user count you've observed in the past 12 months?" · "What response delay would cause a customer to call support or abandon?" · "Are there contractual uptime obligations or regulatory latency requirements?" (full questionnaire in Appendix B). 

### **<mark>10.5 Verification strategy — which test proves which NFR [S3]</mark>** 

|**NFR TYPE**|**TEST STRATEGY**|**MINIMUM DURATION**|**PASS/FAIL EVIDENCE**|
|---|---|---|---|
|Response time (SLA)|Load test|30 min at steady state|p95 < threshold for 95% of|
||||measurement intervals|



Compiled from public best-practice sources 

Page 34 of 44 

From Epic to Enterprise-Ready Solution 

Research Report · October 2026 

|Throughput target|Load test|30 min at target<br>concurrency|TPS ≥ threshold with error rate < 0.5%|
|---|---|---|---|
|Scalability ceiling|Stress test|Until SLO breach|System sustains N× baseline before p95<br>exceeds SLO|
|Availability / reliability|Soak / endurance|8 h minimum, 24+ h ideal|Error rate < 0.1% throughout; no<br>memory/connection-pool leak trend|
|Burst scalability|Spike test|15-min spike within 1-h<br>run|p95 returns within SLO ≤ 60 s after spike<br>end|
|Fault tolerance /<br>recovery|Chaos engineering|Scheduled game days|RTO/RPO met under injected failures<br>(partitions, instance termination, disk<br>pressure)|



**Soak-test warning:** memory leaks, connection-pool exhaustion, and thread drift are invisible in a 30-minute run; validating a 99.9% availability NFR with a half-hour test "is like checking tire wear after a trip around the parking lot" [S3]. 

**Scenario realism:** match the NFR's stated conditions across user mix (authenticated vs. anonymous, mobile vs. desktop, geography), transaction mix, think-time modeling, and data realism (parameterized, not static cached paths). The anti-pattern: 1,000 virtual users running one hardcoded transaction with zero think time validates "your cache layer, not your system" [S3]. 

### **<mark>10.6 Continuous NFR enforcement in CI/CD [S3]</mark>** 

DORA's research: "developers should get feedback from [acceptance and performance tests] daily" [S3]. Pipeline-stage model: 

|**PIPELINE STAGE**|**NFR TEST TYPE**|**DURATION**<br>**BUDGET**|**PASS/FAIL EXAMPLE**|
|---|---|---|---|
|Code commit (CI)|Single-endpoint smoke test, 50 VUs|≤ 10 min|Fail if p95 increases > 15% vs.<br>7-day rolling baseline|
|Integration|API contract + response-time<br>validation|≤ 15 min|Fail if any endpoint exceeds p95<br>SLA or returns > 0.5% errors|
|Staging|Full load test against all NFR<br>thresholds|30–60 min|Fail if any NFR gate breached<br>(latency, error rate, throughput)|
|Production|Synthetic monitoring vs. SLO —<br>continuous|Continuous|Alert if SLO burn rate exceeds<br>budget; page on-call if error<br>budget < 10% remaining|



- **Why commit-stage gating works:** SEI observes a quality attribute "may be present after one code change but absent in the next"; DORA confirms small batches get developers regular feedback from automated performance and security tests [S3]. Commit-stage NFR smoke tests target the endpoints modified in the commit (2–3 min at 50 VUs) and fit DORA's recommended 10-minute CI window [S3]. 

- **Environment parity:** if staging has half of production's compute, "your load test results are meaningless for SLA validation. Match CPU, memory, database tier, and network topology — or apply a documented scaling factor with appropriate risk acknowledgment" [S3]. 

- **Automate the gate:** the pipeline build fails automatically if any criterion is violated, "preventing unvalidated code from reaching production" [S3]. Full-scale NFR validation (peak load, soak, stress) runs on a scheduled cadence — weekly or per release train — not per sprint [S3]. 

Compiled from public best-practice sources 

Page 35 of 44 

From Epic to Enterprise-Ready Solution 

Research Report · October 2026 

## **11. Operationalizing at Enterprise Scale** 

Beyond per-epic NFRs, enterprise-scale operation requires organizational machinery. The following practices synthesize the researched sources with standard industry practice. 

### **<mark>11.1 Governance & funding machinery</mark>** 

|**PRACTICE**|**WHAT IT LOOKS LIKE**|
|---|---|
|Portfolio Kanban for epics [S1]|Epics flow through funnel → analyze → approve → implementation → validation with<br>WIP limits and explicit review states; Portfolio Leadership approves at the guardrail [S1]|
|Lean Startup loop for epics [S1]|MVP → measure leading indicators → pivot or persevere; prevents funding zombie<br>epics|
|Continuous runway funding [S2]|Enabler capacity (exploration, architecture, infrastructure, compliance) allocated every<br>iteration — architecture is funded as a flow, not a project [S2]|
|Epic owner accountability [S1]|One named owner shepherds the epic through analysis, implementation, and benefit<br>validation|
|WSJF prioritization<br>**practice**|Weighted Shortest Job First (user/business value + time criticality + risk reduction) ÷<br>job size to sequence epics on the Kanban|
|Architecture review, lightweight<br>**practice**|ADR-based reviews at design and code time [S6]; a standing architecture review board<br>only for genuinely cross-cutting decisions|



### **<mark>11.2 Reliability operations machinery practice, anchored in [S3]</mark>** 

- **Error budgets & SLO ownership:** without a defined SLO "there is no error budget, no way to prioritize reliability work against feature development, and no pass/fail criterion for deployment risk — every outage was treated as equally urgent" [S3]. Each service has a named SLO owner. 

- **SLA = consequence layer:** SLIs measure, SLOs target, SLAs define the operational or contractual consequence of breach [S3]. 

- **Progressive delivery:** canary/blue-green releases; automated rollback (a hybrid-deployment default in [S4]); zero-downtime deploys required by four-nines targets [S3]. 

- **Chaos engineering:** scheduled failure injection verifying fault-tolerance and recovery NFRs [S3]. 

- **DR drills:** scheduled, evidenced restore tests against RTO/RPO (Section 9.6). 

### **<mark>11.3 Measurement machinery</mark>** 

- **DORA metrics** (deployment frequency, lead time, change-failure rate, MTTR) for delivery health; DORA's continuous-integration capability research underpins the CI-stage NFR gating in Section 10.6 [S3]. 

- **Reliability math:** availability as downtime budgets (Section 9.4); Little's Law for concurrency/throughput feasibility; percentile-based SLIs [S3]. 

- **Benefit validation:** the epic's leading indicators from the lean business case tracked to confirm (or refute) the benefit hypothesis — feeding the pivot/persevere decision [S1]. 

### **<mark>11.4 Enablement machinery</mark>** 

- **Docs-as-code:** SAD, ADRs, NFR registers, and runbooks versioned in the repository and reviewed in pull requests [S6][S7]. 

Compiled from public best-practice sources 

Page 36 of 44 

From Epic to Enterprise-Ready Solution 

Research Report · October 2026 

- **Templates as guardrails:** the epic lean-business-case template (Section 2.3), NFR template (Section 10.1), and intake questionnaire (Appendix B) provided as reusable assets [S3][S4]. 

- **Paved-road platforms:** golden-path deployment templates that bake in observability, security, and SLO defaults so every epic inherits enterprise NFRs by construction rather than by negotiation. 

- **Spec-driven change flow:** OpenSpec as the operational form of a prioritized increment — /opsx:explore → propose → apply → verify → archive, with ADDED/MODIFIED/REMOVED delta specs instead of fullsystem rewrites; archiving keeps <mark>`openspec/specs/`</mark> as the current-state description of the system, versioned in Git next to the ADR log (Section 6.5) [S17]. 

- **Onboarding & training:** intuitive UIs plus user training as an on-prem NFR default [S4]; architect/BA enablement on the NFR translation method [S3]. 

Compiled from public best-practice sources 

Page 37 of 44 

From Epic to Enterprise-Ready Solution 

Research Report · October 2026 

## **12. Top Pitfalls and a 30/60/90-Day Adoption Plan** 

### **<mark>12.1 Top pitfalls</mark>** 

|**#**|**PITFALL**|**CONSEQUENCE & CORRECTION**|
|---|---|---|
|1|Averages hide tail latency [S3]|180 ms average vs. 2,400 ms p99 = 1,000 angry users per busiest hour.<br>Use percentiles with stated conditions.|
|2|Response-time NFRs without load<br>conditions [S3]|Meaningless thresholds; always state metric + threshold + conditions.|
|3|Missing soak tests [S3]|Leaks invisible in 30-min runs; 8–24 h soak with leak-trend criteria.|
|4|Technical work disguised as stories<br>[S5]|"Refactor the auth module" → reframe around user value or demote to task.|
|5|NFRs treated as a formality [S4]|Copy-pasted requirements detonate at detailed design (six-week delay<br>case). Interrogate: "can this be tested, measured, and enforced?"|
|6|Skipping the MVP contract [S1]|Architecture defends itself instead of pivoting; MVP + leading indicators<br>keep design honest.|
|7|Unaffordable availability targets [S3]|Model cost per nine before committing the SLA.|
|8|No defined SLO → no error budget<br>[S3]|"Every outage is treated as equally urgent" — define SLOs to enable risk-<br>based decisions.|
|9|Debt taxonomy blurred — every flaw<br>called "debt" (or dismissed as "just a<br>mess") [S16]|Debt budgeting fails without classification: distinguish prudent vs. reckless<br>and deliberate vs. inadvertent debt, register it, and pay down by interest<br>rate, not by guilt.|
|10|Protokanban endpoints — boards<br>without WIP limits, commitment<br>points, or pull [S18]|A board that only shows columns is not a kanban system; visualizing<br>without limiting WIP changes little. Enforce the kanban-system test (Section<br>7.1) and the Litmus Test (Section 7.6).|



### **<mark>12.2 30/60/90-day adoption roadmap</mark>** 

|**HORIZON**|**ACTIONS**|
|---|---|
|**Days 1–30**<br>Foundations|Adopt the epic lean-business-case template (2.3) and MVP gate for all new epics · adopt the NFR<br>template (10.1) and ISO-25010 category taxonomy · run the intake questionnaire (Appendix B) on the top<br>in-flight epic · start an ADR log for that epic's decisions · appoint epic owners · adopt OpenSpec for the<br>epic's change flow:<br>`openspec init` ,then one change folder per ranked increment (proposal → tasks<br>→ apply → verify → archive) · design the pilot kanban system with STATIK (Section 7.6) and stand up the<br>harness's state-transition event log (HR-04)|
|**Days 31–60**<br>Mechanize|Publish the enterprise NFR catalog (Section 9) as the default posture per deployment type · cascade<br>epic-level NFR criteria into story templates (8.3) · add commit-stage performance smoke tests (p95 ><br>15% regression⇒fail) and a staging NFR gate · put SAD + ADRs in docs-as-code · define SLOs and<br>error budgets for the epic's services · enforce WIP limits and classes of service in the harness (HR-02,<br>HR-05) · run the Replenishment and Kanban Meetings as the baseline cadences|
|**Days 61–90**<br>Operate|Stand up synthetic SLO monitoring with burn-rate paging · schedule soak, stress, spike, and DR-drill<br>cadences · run one chaos game day against RTO/RPO · retro the first fully-governed epic end-to-end ·<br>tune NFR thresholds against measured production baselines · quarterly NFR re-validation calendar · hold<br>a Service Delivery Review over flow metrics (Section 7.5) · enable probabilistic forecasting (HR-10) so<br>delivery commitments quote percentiles, not dates|



Compiled from public best-practice sources 

Page 38 of 44 

From Epic to Enterprise-Ready Solution 

Research Report · October 2026 

## **13. Sources and References** 

##### **Primary sources researched for this report:** 

1. **[S1]** Scaled Agile Framework — _"Epic."_ Definition, business vs. enabler epics, MVP, lean business case, portfolio Kanban, Lean Startup cycle. scaledagile.com/framework/epic (updated 11 Mar 2025). 

2. **[S2]** Scaled Agile Framework — _"Enablers"_ and _"Architectural Runway."_ Enabler categories (exploration, architecture, infrastructure, compliance); intentional vs. emergent design; just-enough runway. scaledagile.com (retrieved Oct 2026). 

3. **[S3]** RadView (WebLOAD) — _"Non-Functional Requirements (NFRs): Template + Examples."_ ISO/IEC 25010:2023 taxonomy; SLI/SLO/SLA framework; percentile discipline; availability math; Little's Law; load/stress/soak/spike/chaos validation; CI/CD NFR gates; DORA and SEI/CMU citations; NFR template and worked example. radview.com (4 Jul 2024). 

4. **[S4]** Cordes, S., Business Analyst's Toolkit — _"Non-Functional Requirements Examples and Templates."_ Deploymentspecific NFR tables (COTS, cloud, SaaS, on-prem, hybrid) with priority defaults; copy-paste NFR failure case; validation rules. businessanalyststoolkit.com (2024). 

5. **[S5]** AgileToolHub — _"How to Break Down Epics Into User Stories: Step-by-Step Guide."_ Seven-step decomposition; slicing strategies; acceptance-criteria inheritance; pitfalls; worked examples. agiletoolhub.com (22 Sep 2026). 

6. **[S6]** AWS Prescriptive Guidance — _"Architectural decision record process."_ ADR scope and triggers (Richards & Ford 2020); contents (context/decision/consequences); adoption, review, and supersession lifecycle; use in code review. docs.aws.amazon.com. 

7. **[S7]** liemqv — _"Solution Architecture Document (SAD) Best Practices."_ SAD template and best practices using modern standards and the C4 model. github.com/liemqv/sad-adr-best-practices (2026). 

8. **[S8]** ForaSoft — _"Non-Functional Requirements Examples: 14 Categories (2026)."_ 14 NFR categories with numeric thresholds and copy-paste template. forasoft.com (2026; content via search snippets — direct fetch blocked by site security). 

9. **[S9]** Fowler, M. — _"MonolithFirst."_ The monolith-first strategy: the MicroservicePremium, YAGNI, boundary stability, four execution routes, and recorded counterarguments. martinfowler.com (3 June 2015). 

10. **[S10]** Wiggins, A. — _"The Twelve-Factor App."_ Methodology for SaaS/cloud apps: declarative setup automation, portability, cloud suitability, dev/prod parity, and scaling without significant changes to tooling, architecture, or development practices; the twelve factors. 12factor.net (last updated 2017; © Salesforce, Inc., 2026). 

11. **[S11]** Richards, M. & Ford, N. — _Fundamentals of Software Architecture_ (2020): the first law ("everything in software architecture is a trade-off"), the second law ("why is more important than how"), and architecture characteristics ("the – ilities") as orthogonal to domain functionality — as discussed on the InfoQ Podcast "Software Architecture: the Hard Parts" (infoq.com). The ADR trigger taxonomy in [S6] also derives from Richards & Ford. 

12. **[S12]** Martin, R. C. — _SOLID principles_ (early 2000s), five class-level design principles introduced across his objectoriented design articles and books, as summarized by DigitalOcean's "S.O.L.I.D: The First Five Principles of Object Oriented Design" (digitalocean.com, 2024). 

13. **[S13]** WSJF (Weighted Shortest Job First), the SAFe economic prioritization model: WSJF = cost of delay ÷ job size, with cost of delay = user–business value + time criticality + risk reduction / opportunity enablement; relative (Fibonacci-style) scoring — as summarized by prioritization-tool vendors (savahapp.com; productlift.dev; ideaplan.io; retrieved Oct 2026). 

14. **[S14]** McBride, S. (Intercom) — _"RICE: Simple prioritization for product managers."_ RICE = Reach × Impact × Confidence ÷ Effort; Impact scale massive 3× to minimal .25×; confidence 100%/80%/50%; effort in person-months; scores are inputs to judgment, not a substitute — dependencies and table-stakes commitments legitimately override (intercom.com; retrieved Oct 2026). 

15. **[S15]** Agile Business Consortium — _"What is MoSCoW prioritization?"_ Must / Should / Could / Won't-have (this time); DSDM budget guidance: Must-haves ≤ 60% of project effort, a sensible Could-have pool (~20%); Should- and Couldhaves are the first removed when the delivery timescale looks threatened (agilebusiness.org; retrieved Oct 2026). 

16. **[S16]** Fowler, M. — _"TechnicalDebtQuadrant."_ Debt classified on two axes — deliberate vs. inadvertent, prudent vs. reckless; the useful distinction is prudent vs. reckless, not debt vs. non-debt; reckless-inadvertent debt ("a mess") cripples with interest; prudent-inadvertent debt is inevitable even for excellent teams; the metaphor's greatest value is communicating design trade-offs to non-technical stakeholders (martinfowler.com, 14 Oct 2009; reposted 19 Nov 2014). 

17. **[S17]** Fission AI — _OpenSpec._ Spec-driven development CLI (npm <mark>`@fission-ai/openspec` )</mark> : change-centric specs as deltas (ADDED/MODIFIED/REMOVED); artifacts proposal.md, delta specs/, optional design.md, tasks.md; loop / 

Compiled from public best-practice sources 

Page 39 of 44 

From Epic to Enterprise-Ready Solution 

Research Report · October 2026 

opsx:explore → propose → apply → verify → archive; archiving merges deltas into openspec/specs/ and files the change under openspec/changes/archive/; philosophy "fluid not rigid, iterative not waterfall, easy not complex, built for brownfield"; 50KB injected-context cap; archive drift check for concurrent same-requirement changes; /opsx:verify catches code that contradicts its spec (openspec.dev; openspec.dev/docs/quickstart; glukhov.org/ai-devtools/openspec; github.com/FissionAI/OpenSpec; retrieved Oct 2026). 

18. **[S18]** Anderson, D. J. & Carmichael, A. — _Essential Kanban Condensed_ v1.0.0, Lean Kanban University Press (2015– 2016; digital ed. 17 Apr 2016). Definition of the Kanban Method and kanban system; nine values; three agendas; six foundational principles (change management + service delivery); flow-system vocabulary (commitment/delivery points, deferred commitment, lead time, delivery rate, WIP); Little's Law; the six general practices; cost-of-delay archetypes and the four classes of service; service levels (SLE/SLC/SLA/fitness threshold); probabilistic forecasting and flow metrics/ charts; the seven cadences; STATIK; the Kanban Litmus Test; roles; scaling dimensions; glossary including WSJF (Reinertsen) and protokanban (thescrummaster.co.uk/wp-content/uploads/2019/09/Essential-Kanban-Condensedv1.0.0.pdf). 

**Works cited within [S3]:** ISO/IEC 25010:2023 (product quality model); Gomez, A., _Building Quality Software: 4 Engineering-Centric Techniques_ , CMU Software Engineering Institute (2024); DORA, _Continuous Integration_ capability research; Jones, C., Wilkes, J., Murphy, N., & Smith, C., _Site Reliability Engineering_ , Ch. 4 "Service Level Objectives," Google/O'Reilly (2017). Within [S6]: Richards, M. & Ford, N., _Fundamentals of Software Architecture_ (2020). 

Compiled from public best-practice sources 

Page 40 of 44 

From Epic to Enterprise-Ready Solution 

Research Report · October 2026 

## **Appendix A — Epic Framing Checklist (Gate for Step 1)** 

|**✓**|**ITEM**|
|---|---|
|☐|Epic classified as business epic or enabler epic [S1]|
|☐|Expected outcomes and business benefits defined and agreed by stakeholders [S1]|
|☐|Benefit hypothesis is falsifiable, with leading indicators defined|
|☐|MVP defined as the smallest slice that tests the hypothesis [S1]|
|☐|Lean business case complete: problem, solution, benefit hypothesis, leading indicators, MVP scope, cost/duration<br>forecast [S1], risks, alternatives, do-nothing case|
|☐|Epic owner appointed [S1]|
|☐|Portfolio Kanban state and approval recorded [S1]|
|☐|Deployment type identified (cloud / SaaS / on-prem / hybrid / COTS) to select the right NFR set [S4]|
|☐|Regulatory and data-residency constraints identified (Section 9.8)|
|☐|Initial NFR intake questionnaire completed (Appendix B) [S3]|



## **Appendix B — NFR Intake Questionnaire [S3]** 

Structured elicitation beats open-ended conversation. Ask stakeholders these questions, then map answers to ISO 25010 categories using the translation table in Section 10.4 [S3]. 

|**QUESTION**|**SURFACES**|
|---|---|
|What's the highest concurrent user count you've observed in the past<br>12 months?|Concurrency baseline → scalability NFR (× growth<br>× safety margin)|
|What response delay would cause a customer to call support or<br>abandon?|Latency tolerance → p95/p99 SLO|
|Are there contractual uptime obligations or regulatory latency<br>requirements?|Availability nines; compliance-driven latency NFRs|
|What are the busiest periods, and what do surges look like (promotions,<br>month-end, market events)?|Burst multipliers; spike-test design|
|What transaction mix and user mix characterize peak (mobile vs.<br>desktop, authenticated vs. anonymous)?|Realistic load-scenario design conditions|
|How much data loss is tolerable in a failure? How fast must the service<br>recover?|RPO / RTO targets|
|What data is sensitive, where must it reside, and what retention<br>applies?|Encryption, residency, retention, audit NFRs|
|What accessibility, localization, and usability standards apply?|WCAG level, i18n scope, error-message standards|
|Which third parties will we integrate with, and what latency/availability<br>do they guarantee?|Compatibility-under-load NFRs; fallback behavior|
|What does "pass the audit" mean concretely for this epic?|Auditability, evidence, and reporting requirements|



Compiled from public best-practice sources 

Page 41 of 44 

From Epic to Enterprise-Ready Solution 

Research Report · October 2026 

## **Appendix C — Prioritization Scoring Sheet (Decision Aid for Step 5)** 

Score each candidate increment on one line; sequence by the gate order of Section 6.3; commit the top of the queue to OpenSpec change folders (Section 6.5). Re-score whenever values or job sizes change [S13]. 

|**ITEM**|**COD**<br>**U/BV + TC**<br>**+ RROE**<br>**[S13]**|**JOB**<br>**SIZE**|**WSJF**|**RICE**<br>**R × I × C ÷**<br>**[S14]**|**E**<br>**DEBT**<br>**CLASS**<br>**[S16]**|**OPENSPEC**<br>**READINESS**<br>**(6.4 CHECKLIST)**|**MOSCOW**|**ORDER**|
|---|---|---|---|---|---|---|---|---|



**Reading the sheet:** WSJF ranks the portfolio queue [S13]; RICE cross-checks item economics [S14]; the debt column forces quadrant classification before any debt work is scheduled [S16]; OpenSpec readiness decides process weight per item [S17]; MoSCoW guards the increment's scope (Must-have ≤ 60%) [S15]. **Tiebreakers, in order:** compliance dates → live SLO/error-budget state → dependencies of higher-ranked items → table-stakes commitments [S14]. Any override of the arithmetic is recorded with its reason on the item itself [S14]. 

Compiled from public best-practice sources 

Page 42 of 44 

From Epic to Enterprise-Ready Solution 

Research Report · October 2026 

## **Appendix D — Kanban Harness Requirements Checklist (Build Aid)** 

Condensed from Section 7.7. A requirement is done when the harness enforces it by default, not when it is configurable-only. Acceptance at the bottom. 

|**✓**|**ID**|**HARNESS CAPABILITY**|
|---|---|---|
|☐|HR-01|Workflow modeling: columns with entry/exit policies, swimlanes per class of service, card design,<br>blocked indicators|
|☐|HR-02|WIP-limit engine: per column / lane / person; max blocks pulls, min triggers replenishment; over-<br>limit visible|
|☐|HR-03|Timestamped commitment & delivery points; upstream options pool with deferred commitment|
|☐|HR-04|Immutable, append-only event log of all state transitions, blocks, aborts, expedite use|
|☐|HR-05|Class-of-service tagging with per-class policies and configurable queuing discipline (FIFO / WSJF)|
|☐|HR-06|Blocker recording with reason and timestamps; clustering view by common cause|
|☐|HR-07|Visible, versioned policy registry; changeable by the service's own people; violations flagged|
|☐|HR-08|Flow metrics: lead time, delivery rate, WIP, age of WIP (incl. oldest), flow efficiency — sliceable by<br>state/class/service|
|☐|HR-09|Charts: lead-time scatterplot, CFD, 7-day rolling run charts, distribution histograms|
|☐|HR-10|Monte Carlo probabilistic forecasting with 50/85/95% percentile outputs; range fallback before<br>history exists|
|☐|HR-11|SLE configuration per class (period + probability), capability tracking, fitness thresholds with<br>alerting|
|☐|HR-12|Cadence views: replenishment options view, daily flow view, blocker-clustering view, cross-service<br>balance view|
|☐|HR-13|Item hierarchy: portfolio → product → team boards, each with its own workflow and policies|
|☐|HR-14|Integrations: OpenSpec change folders ↔ cards; CI/CD + verification status on cards; ADR/debt-<br>register links|
|☐|HR-15|Multi-service dependency/blocker map; system-leveling and liquidity indicators|
|☐|HR-16|The harness itself meets the enterprise NFR catalog (Section 9): availability, security/audit,<br>observability, maintainability; API-first|



###### **HARNESS ACCEPTANCE CRITERIA [S18]** 

- **Kanban-system test:** the harness models a true kanban system — visual signals limiting WIP, defined commitment and delivery points, pull behavior — not a protokanban board. 

- **Metrics integrity:** every chart and metric in HR-08/09 is reproducible from the HR-04 event log alone (no hidden state). 

- **Forecast honesty:** commitments quote percentiles from measured distributions (HR-10/11), never singlevalue dates. 

- **Method maturity:** walk the four Litmus Test questions [S18] — management behavior, customer interface, customer contract, business model — and evidence the highest one the harness can enable. 

Compiled from public best-practice sources 

Page 43 of 44 

From Epic to Enterprise-Ready Solution 

Research Report · October 2026 

End of report. Statements tagged **practice** reflect widely accepted industry practice synthesized by this report beyond the cited sources; all other findings trace to [S1]–[S18]; structure, principles, prioritization, and flow derive from [S9]–[S18]. 

Compiled from public best-practice sources 

Page 44 of 44 


**B E S T- P R A C T I C E S R E S E A R C H R E P O RT** 

# **From Vague Requirements to Well-Defined Epics** 

A collated synthesis of field-proven practices — story mapping, outcome framing, example mapping, and disciplined story slicing — for turning ambiguous application requests into buildable, testable work. 

|**Compiled:**|8 October 2026<br>**Sources:**<br>14 cited (Section 12)|
|---|---|
|**Primary authors**|Jeff Patton · Mike Cohn · Matt Wynne · Richard Lawrence · Bill Wake ·|
|**synthesised:**|Gojko Adzic · Roman Pichler · Karl Wiegers|



**Purpose.** This report collates current best practices for the front of the agile delivery pipeline: taking a vague application requirement ("we need better reporting", "make onboarding easier", "build something like X") and refining it into well-defined epics that are fit to be used as _input for story mapping_ . It presents a seven-step pipeline, the specific techniques at each step, the quality gates that detect remaining vagueness, and a worked example. Every recommendation is attributed to its source in Section 12. 

## **<mark>Executive Summary</mark>** 

Vague requirements are not an anomaly to be tolerated; they are the natural starting state of any idea. Industry figures repeatedly attributed to the Standish Group (through the CHAOS reports, and popularised by the impact-mapping community) indicate that a majority of built software features are rarely or never used — a symptom of teams building the wrong thing from imprecise inputs. The literature therefore converges on a consistent position: **vagueness is removed progressively, collaboratively, and just in time — not in one big up-front specification** . Wiegers summarises it plainly: people do not simply "gather" requirements; elicitation is _iterative and incremental, with cycles of refinement, clarification, and adjustment_ . 

The sources collated here agree on a pipeline that can be summarised in seven steps: 

|**#**|**Pipeline step**|**Core technique(s)**|**Vagueness it removes**|
|---|---|---|---|
|1|**Frame the outcome**|Product Vision Board, Moore's vision<br>template, impact mapping|"Why are we doing this?" —<br>undefined goals and success<br>measures|
|2|**Discover the epic set**|User journey / activity mapping,<br>persona identification, event storming|"Who wants what?" — unnamed<br>users and missing scope|
|3|**Write well-formed**<br>**epics**|Outcome-anchored epic statement;<br>epic definition of ready|"What is an epic?" — arbitrary<br>groupings, solution-first items|
|4|**Build the story map**|Patton story mapping; walking the<br>map; walking skeleton|"What's the whole system?" — flat<br>backlog, missing steps, lost context|
|5|**Slice epics into**<br>**stories**|Lawrence's 9 patterns, Cohn's SPIDR,<br>complexity meta-pattern|"Too big to build" — oversized,<br>layer-shaped, task-shaped items|
|6|**Attack residual**<br>**ambiguity**|Example mapping (4-colour cards),<br>three amigos, Gherkin|"What does 'done' mean?" —<br>unclear rules, hidden assumptions|
|7|**Apply quality gates**|INVEST for stories, SMART for tasks,<br>definition of ready|"Is it buildable?" — untestable,<br>dependent, estimable-only-by-faith<br>items|



**The single most transferable idea.** Every cited author insists that **stories must be vertical slices** — each one cutting through the whole stack (interface, logic, data) to deliver an increment of user-recognisable value. Bill Wake's cake metaphor makes the reason vivid: a story split by technical layer serves the customer only a layer of the cake; a vertical slice serves the essence of the whole cake. Vague epics become defined by slicing through their complexity, not by describing their layers in more detail. 

From Vague to Defined — Best-Practices Report 

Page 2 of 18 

## **1  Why Requirements Start Vague — and Why That Is Normal** 

### **1.1  The nature of the problem** 

Karl Wiegers, one of the most cited voices in requirements engineering, argues that the word "gather" itself is the mistake: stakeholders do not hold finished requirements in their heads waiting to be collected. Requirements are _elicited_ — drawn out through an iterative cycle of refinement, clarification, and adjustment. What arrives as a vague statement ("the app should support reporting") is a _problem statement_ , not a specification. Treating it as the latter is the root cause of most downstream waste. 

The elicitation literature identifies recurring causes of vagueness: 

- **Ambiguous vocabulary.** Words such as "fast", "user-friendly", "robust", and "flexible" are untestable as written; they mean different things to different stakeholders. 

- **Solution-first framing.** Stakeholders frequently present a solution ("add a dashboard") rather than the problem ("managers can't see pipeline health until month-end"). Cohn lists this as one of the most pervasive product-owner mistakes: the story specifies _how_ instead of _what_ . 

- **Missing actors.** "The user" as an undifferentiated mass. Without named roles, contexts, and goals, no one can say whose problem is being solved. 

- **False certainty from documents.** Cohn notes that traditional requirements documents "try to capture everything up front", creating a false sense of certainty — detail grows, but misunderstandings still surface once development starts. Agile practice deliberately defers detail until the team is closer to the work, leaving room to learn and ask better questions. 

- **Unknown unknowns.** Teams do not know what they do not know. Wynne's example-mapping practice treats surfacing these as the primary goal of refinement: a question captured on a red card converts an unknown unknown into a _known_ unknown — "that's great progress". 

### **1.2  The cost of leaving it vague** 

The sources converge on three costs: **rework** (vague epic descriptions "cause confusion and result in costly rework", per agile-epic guidance collected by monday.com), **build-of-the-wrong-thing** (impact-mapping research links outcome-free delivery to rarely/never-used features), and **unestimable work** (Wake: estimability is partly a function of understanding — "it would take me more than a month" often implicitly means "I don't understand what-all it would entail"). 

**Anti-pattern to name explicitly with stakeholders:** the "requirements phase" that attempts to convert one vague statement into one exhaustive document before any feedback. The collated best practice replaces it with a _pipeline of progressively smaller, progressively better-evidenced questions_ (Sections 3–9). 

From Vague to Defined — Best-Practices Report 

Page 3 of 18 

## **2  First Principles: What "Well-Defined" Actually Means** 

### **2.1  The INVEST standard for stories (Wake, 2003)** 

Bill Wake's INVEST mnemonic remains the industry's baseline definition of a well-formed story, and — crucially for this report — defines the _direction of travel_ for an epic: 

|**Criterion**|**Wake's definition**|**Practical test**|
|---|---|---|
|**I**ndependent|Stories do not overlap conceptually and can be<br>scheduled and implemented in any order (in<br>practice: minimise coupling, as in "3 points for<br>the first report, 1 for each other").|Could this be built before or after the<br>adjacent story without rework?|
|**N**egotiable|Not an explicit contract for features; details<br>are co-created by customer and programmer<br>during development; the card "captures the<br>essence, not the details".|Does it state intent, or does it dictate a<br>design?|
|**V**aluable|Valuable to the customer on its own. Slice<br>vertically: a full database layer has little value<br>to the customer if there is no presentation<br>layer.|Would a user notice and be better off<br>when only this ships?|
|**E**stimable|Just enough detail to rank and schedule the<br>story. Hard to estimate if it is not understood;<br>big things are harder to estimate.|Can the team that will build it say<br>roughly how big it is?|
|**S**mall|Typically at most a few person-weeks; many<br>teams restrict stories to person-days or to a<br>single iteration.|Does it comfortably fit one iteration with<br>the team's other commitments?|
|**T**estable|"I understand what I want well enough that I<br>could write a test for it." If the customer<br>cannot say how they would test it, the story is<br>not clear enough.|Can we state a concrete example with an<br>observable outcome?|



### **2.2  Card, Conversation, Confirmation (Jeffries, via Cohn)** 

Ron Jeffries' three Cs, restated by Cohn, define the anatomy of a story and expose where vagueness hides: 

- **Card** — the short written reminder (physical or in Jira/Azure DevOps/Trello). The sentence is _not_ the requirement. 

- **Conversation** — where understanding grows: user goals, tradeoffs, edge cases, business rules, design options. "The most useful part of a story is the shared understanding created" by the discussion. 

- **Confirmation** — how the team knows the story is complete: acceptance criteria, examples, tests, sketches. 

A vague epic is, in this framing, an item that has only a card and no agreed conversation or confirmation. "Defining" it means adding the other two — through the techniques in Sections 6–8 — _not_ through longer cards. 

From Vague to Defined — Best-Practices Report 

Page 4 of 18 

### **2.3  What a user story is (and is not)** 

Lawrence's working definition is the sharpest available for pipeline design: _"a user story is a description of a change in system behavior from the perspective of a user."_ Two consequences: 

- It sits in the **solution space** . A person's goal in their life or work (Jobs-to-be-Done) is **problem space** . JTBD is excellent for empathy and discovery; user stories translate that empathy into changes to your system. Vague requests usually live in problem space and must cross this boundary deliberately. 

- Anything that cannot be phrased as a behaviour change for a user — "as a developer I want a database diagram", "build the persistence layer" — is **not a story** . Lawrence: if you start with something that isn't an increment of value, "there's no way to slice it smaller and get an increment of value". The fix is to _combine_ such fragments with others until, together, they represent an increment of value. 

### **2.4  Vague sentences → precise sentences** 

Cohn's before/after pair is the canonical demonstration of what removing vagueness looks like at story level. The weak version is vague in all three slots (who, what, why): 

**Weak:** "As a _user_ , I want _reports_ so that _I can see information_ ." 

**Strong:** "As a **regional sales manager** , I need to **compare monthly revenue by territory** so that **I can identify where coaching or support is needed** ." 

Note the strong version does **not** specify fields, filters, graphs, permissions, or export options. It does something more useful at this stage: it names a user, a goal, and the decision the user is trying to make. Precision about _who/what/why_ first; precision about _how_ is negotiable by design (INVEST "N"). 

## **3  Step 1 — Frame the Outcome Before Touching the Backlog** 

Every cited framework places a light, shared articulation of _why_ ahead of backlog construction. This is the first vagueness filter: it converts "we should build something" into a named goal with named beneficiaries and testable measures. 

### **3.1  Product Vision Board (Pichler)** 

Pichler's five-section board is deliberately minimal — "the simplest thing that could possibly work" for capturing vision and strategy: 

From Vague to Defined — Best-Practices Report 

Page 5 of 18 

|**Section**|**What it holds**|**Vagueness it removes**|
|---|---|---|
|**Vision**|Overarching goal; the positive change to<br>bring about; a brief slogan. Must be shared<br>by stakeholders and team.|"Why does this exist?"|
|**Target group**|Who benefits — users and customers,<br>described separately if they differ; prioritise<br>users ("a product is unlikely to succeed if it<br>does not do a great job for the people who<br>work with it").|"Who is 'the user'?"|
|**Needs**|Value proposition: the main problem or<br>primary benefit; what success looks like for<br>users; prioritise multiple needs.|"Which problem, in priority order?"|
|**Product**|**Three to five**key features only — the<br>differentiators. Explicitly not: personas,<br>detailed features; "capture the product<br>details at a later stage in your product<br>backlog".|"What's in, what's out — at the top<br>level."|
|**Business goals**|Why the company invests: revenue, new<br>market, cost, brand, knowledge; prioritise<br>and state targets to enable KPIs.|"How will we know it worked?"|



Pichler's recommended flow is a direct template for the pipeline in this report: **(1)** create the board, **(2)** validate it by attacking its biggest risk (e.g. with problem interviews and direct observation), **(3)** derive a product roadmap, **(4)** derive the product backlog, **(5)** get the backlog ready for the first sprint. The board's "3–5 features" box is a natural, constraint-driven source of _candidate epics_ (Step 2). 

### **3.2  Impact Mapping (Adzic)** 

Impact mapping structures the same outcome-first thinking as a mind map across four questions, and is particularly effective when the vague requirement arrives as a fixed solution ("we need a mobile app"): 

|**Question**|**Meaning**|**Effect on vagueness**|
|---|---|---|
|**Why?**|The business goal the effort<br>serves.|Anchors everything; items that cannot be linked are<br>candidates for removal.|
|**Who?**|Actors whose behaviour can<br>influence the goal (users, plus<br>internal actors and systems).|Replaces "the user" with named actors.|
|**How?**|Behaviour changes ("impacts") in<br>each actor that would move the<br>goal.|Converts fuzzy ambitions into observable changes;<br>exposes hidden assumptions.|
|**What?**|Deliverables that could produce<br>those impacts.|Deliverables become_hypotheses_, not commitments;<br>prioritise from goals down to impacts.|



Adzic's site summarises the intent: impact maps "help delivery teams and stakeholders visualise roadmaps, explain how deliverables connect to user needs, and communicate how user outcomes relate to higher level organisational goals" — and, critically, "expose hidden assumptions". The 

From Vague to Defined — Best-Practices Report 

Page 6 of 18 

impact map's **What** level is the bridge into the epic layer: each defensible deliverable becomes one or more candidate epics (Section 4.2). Note Adzic's framing: an impact map is _the reasoning behind_ a roadmap, not the roadmap itself. 

### **3.3  A one-paragraph vision anchor** 

Where a full board is too heavy for a single feature request, the vision-template tradition (attributed to Geoffrey Moore's _Crossing the Chasm_ and embedded in most product-vision courses) gives a one-sentence frame that the epic set must answer to: 

**FOR** [target customer] **WHO** [statement of need], **THE** [product/feature name] **IS A** [category] **THAT** [key benefit]. **UNLIKE** [current alternative], **OUR PRODUCT** [primary differentiator]. 

## **<mark>4  Step 2 — Discover the Epic Set</mark>** 

### **4.1  Walk the user journey; the activities are the epics** 

Patton's field method for turning a vision into a first epic set is narrative: have the group _tell the story_ of the system at high level, left to right in time. "If a person using the system typically does one thing after another, then I'll put the early thing on the left, and the later thing on the right… the order you'd explain the behavior of the system in is the correct order." 

His vocabulary maps cleanly onto backlog structure: 

|**Term**|**Definition (Patton)**|**Backlog role**|
|---|---|---|
|**Activity**|"A big thing that people do — something that has<br>lots of steps, and doesn't always have a precise<br>workflow" (e.g. "managing email").|**Epic-level**item; too big for a<br>sprint.|
|**User task**|"What users do to reach their goals" (e.g. "send<br>message", "mark message as spam").|Story-level; arranged under<br>activities.|
|**Backbone**|The top row: the essential capabilities the system<br>needs (borrowed from Dan Rawsthorne).|Sequenced narrative; not<br>prioritised against itself.|
|**Walking**<br>**skeleton**|Cockburn's term, adopted by Patton: all cards<br>placed high describe the smallest possible end-to-<br>end system.|First build target.|



When the exercise reveals an activity, the group has found an **epic** . Because activities are named by user verbs ("promote a gig", "manage email", "submit an expense report"), they inherit the who/what/why precision of the narrative — which is what makes them "well-defined" rather than merely labelled. The Design Practice Repository (Zimmermann) notes the same mechanism from the analysis side: splitting by workflow step "sparks interesting conversations with domain experts", which is precisely where an epic's vagueness is discharged. 

### **4.2  Cross-check: what the industry says an epic must have** 

Collating the epic guidance across sources (Atlassian's agile guide, Aha!, monday.com, upGrad, Cohn) yields a consistent checklist for a _well-defined_ epic: 

From Vague to Defined — Best-Practices Report 

Page 7 of 18 

|**Attribute**|**Requirement**|
|---|---|
|**Outcome anchor**|Every epic begins with a clear goal aligned to business priorities (upGrad) and<br>states the intended_business outcome_and_user benefit_in specific language<br>(monday.com: vague descriptions "cause confusion and result in costly<br>rework").|
|**Coherence**|An epic brings together related features and user stories that contribute to the<br>_same goal_(Aha!) — not a bucket for "everything the client mentioned".|
|**Defined size**|Large enough to matter, small enough to be plannable — typically spanning<br>multiple sprints but bounded (a significant objective of roughly three months is<br>Cohn's recommended bound for a mapped objective).|
|**Testable success signal**|The epic's outcome should be observable (impact-map "How?" or a business-<br>goal target), so the team can tell whether the epic achieved its purpose.|
|**Consistent format**|Use one epic description format across the backlog so stakeholders can<br>compare epics (monday.com).|



### **4.3  Terminology discipline (Cohn)** 

Cohn's advice prevents a great deal of meta-vagueness — teams arguing about labels instead of requirements: 

- **Epic** (XP definition) = simply a _big user story_ ; there is no magic threshold. "Mostly epics" is a useful signal of _refinement state_ : written, but too big to bring into an iteration. 

- **Theme** = a group of stories ("a rubber band around related cards"). 

- 

- **Feature** =, most commonly, a story big enough to release or be noticed. Cohn recommends treating "feature" as a _tag_ , not a hierarchy level, and warns against teams "getting caught up in arguing whether a certain story is a feature or just a story". 

- Tools disagree (Jira uses "epic" to mean a group of stories); his rule: **don't fight your tool** — adopt whatever term your software uses for small story, group of stories, big story. 

## **5  Step 3 — Story Mapping: The Engine That Removes Vagueness** 

Story mapping is the practice the literature most consistently recommends as the _primary_ vehicle for converting a vague epic into a defined, sliced, prioritised backlog. Cohn calls it his "favorite tool to help product owners, stakeholders, and developers understand user needs and the interconnectedness of those needs" and "extremely efficient for brainstorming the product backlog items that will be needed to achieve a team's next significant objective". 

### **5.1  Why the flat backlog fails first (Patton)** 

Patton's original argument explains why mapping is more than a visual aid — it is the antidote to three specific failure modes: 

- **Poor explanation.** A prioritised list cannot answer a stakeholder's question "what does the system do?" His image: "we pull all the leaves off the tree and load them into a leaf bag — then cut down the tree… A flat backlog is a bag of context-free mulch." Keeping the epics/activities visible _is_ the context. 

From Vague to Defined — Best-Practices Report 

Page 8 of 18 

- **Missing-scope anxiety.** With a stack of cards "I always walk away with the nagging feeling that there's something I'm missing." The map's narrative structure exposes gaps ("users often say: you've missed a couple steps here"). 

- **Miserable prioritisation.** Stepping through 120+ stories one by one is "some of the most miserable hours of my life". Mapping re-frames prioritisation: the backbone is not prioritised ("what's more important, the engine or the transmission?"); the alternatives below it are — by position (high = necessary, low = less necessary). 

### **5.2  How to run the mapping session (Cohn's operational guide)** 

|**Element**|**Best practice**|
|---|---|
|**Scope**|Focus on a**single significant objective or MVP**chosen by the product owner<br>with stakeholders — something achievable in about three months. For a smaller<br>objective, one map at a time.|
|**Participants**|The**entire Scrum team**— product owner (sets the objective, answers questions),<br>Scrum Master (facilitates) — plus stakeholders, customers, and users "who can<br>speak with authority about user needs".|
|**First dimension**<br>**(across)**|Sequence of user steps, left to right in time. Read with "then" between cards.<br>Cards carry short 3–4-word phrases; formal story text is written into the backlog<br>tool_after_the session.|
|**Second dimension**<br>**(down)**|Alternatives for each step, added in**descending priority**. Read with "or" between<br>cards (e.g. "creates a blank expense report_or_duplicates an existing one").|
|**Header row**|For wide maps, add heading cards — these are the epics/themes. "Heading cards<br>are not themselves stories that will be implemented by the team directly."|
|**Submaps**|Keep maps concise by "double-clicking" a card into its own two-dimensional map.<br>Submaps are more readable, add dimensions, and can be referenced from more<br>than one place — like functions.|
|**Walk the map**|Test completeness from the user's seat with four questions per step:_What will a_<br>_user most likely want to do next? What mistakes could a user make here? What_<br>_could confuse a user at this point? What additional information could a user need?_<br>Ask for each user type.|
|**Release lines**|Draw horizontal lines and drag everything required for the next release above the<br>first line: a map converts directly into a roadmap. Cards above the line, top-down,<br>are the**walking skeleton**plus priorities.|
|**Keep it visible**|The map lives on the wall as an information radiator and planning board; build<br>across the backbone "left to right, and top to bottom… never release a car without<br>brakes."|



### **5.3  Why walking the map removes vagueness** 

Patton's field reports are explicit about the mechanism: walking the assembled map with a user surfaces "you've missed a couple of steps here"; annotating pain points and opportunities converts opinion into observed reality; and a compliance officer corrected his card granularity within an hour of learning the convention — she "could tell me that the thing she was doing in the system wasn't as big as I thought it was". The map turns vague intent into a _negotiable, reviewable artefact_ whose gaps are visible to everyone, including the business. 

From Vague to Defined — Best-Practices Report 

Page 9 of 18 

**Epic↔map linkage.** The backbone's header cards are the epics; the columns beneath them are the stories each epic will decompose into; the first release line defines each epic's first thin slice. A story map therefore does double duty: it is the _output check_ on epic definition (does each epic have a place in the user's narrative?) and the _input engine_ for story slicing (Section 6). Zimmermann's analysis agrees: splitting by workflow step populates the horizontal dimension, while the other splitting patterns fill the vertical detail dimension. 

## **6  Step 4 — Slicing Toolkit: From Big Epics to Small Stories** 

### **6.1  Lawrence's nine splitting patterns** 

Richard Lawrence (Agile For All / Humanizing Work) catalogued the patterns teams actually use, in a flowchart downloaded "hundreds of thousands of times". Collated with his worked examples: 

From Vague to Defined — Best-Practices Report 

Page 10 of 18 

|**#**|**Pattern**|**How it works**|**Example (from Lawrence)**|
|---|---|---|---|
|1|**Workflow steps**|Follow the process end to end. Value is<br>usually concentrated at the_beginning_<br>_and end_; build the simple end-to-end<br>case first, then add middle steps and<br>special cases. Splitting one-step-at-a-<br>time is "the wrong way to go".|"Publish a news story" → publish<br>directly; with editor review; with<br>legal review; view on staging;<br>publish staging→production.|
|2|**Operations (CRUD)**|The word "manage" signals multiple<br>operations — each is a candidate story.|"Manage my account" → sign up;<br>edit settings; cancel.|
|3|**Business rule**<br>**variations**|Several equally complex rule sets<br>hiding in one story.|"Search flights with flexible dates" →<br>"n days between x and y"; "a<br>weekend in December"; "±n days of<br>x and y".|
|4|**Variations in data**|Deliver the simplest data model first;<br>add richness just in time.|Geography: "…as counties" → "…as<br>counties, cities, towns, or<br>neighborhoods" → providers serving<br>different areas by origin/destination.<br>Localisation: create news stories in<br>English → Japanese → Arabic.|
|5|**Data entry**<br>**methods**|Complexity may be in the UI rather<br>than the functionality; build with the<br>simplest possible interface first, then<br>the fancier one.|"Search flights" → using simple date<br>input; with a fancy calendar UI.|
|6|**Major effort**|When one part carries most of the<br>effort, make the first story "one<br>instance" and the second "all instances<br>(given one done)" — keeping the<br>dependency visible without inflating<br>estimates.|"Pay by VISA/MC/DC/AMEX" → pay<br>with one card type; pay with all four<br>(given one type implemented).|
|7|**Simple/complex**|When discussion balloons ("what about<br>x?"), stop: capture the simplest version<br>as its own story, with on-the-spot<br>acceptance criteria; move every<br>variation into its own story.|"Search flights" core → split out max<br>stops; nearby airports; flexible<br>dates.|
|8|**Defer performance**|"Make it work, then make it fast" —<br>and, by extension, make it work, then<br>make it secure/scale. Warning: don't<br>habitually mark such stories "done"<br>and accumulate debt.|"Search flights" → (slow, show a<br>"searching" animation); (in under 5<br>seconds).|
|9|**Break out a spike**|Time-boxed investigation when the<br>_implementation_is unclear. Spike<br>acceptance criteria are_questions_. Use<br>as**last resort**— build something and<br>you'll know more.|"Pay by credit card" → investigate<br>credit card processing; implement<br>credit card processing.|



From Vague to Defined — Best-Practices Report 

Page 11 of 18 

**The meta-pattern.** Lawrence distils all nine into one move: **find the core complexity and reduce the variations to one** . Identify the part most likely to surprise you (often human preferences/behaviour, or a new integration); list the variations (rules, user types, interfaces, data); then carve a single complete slice through the complex part. "This approach works particularly well for the first slice of a new thing because it goes straight for the core complexity and avoids anything else that would make the work bigger." 

### **6.2  Cohn's SPIDR — the five-technique fallback** 

Mike Cohn printed out over a thousand stories collected over 15 years and grouped how each had been split, hunting for the smallest teachable set. The result is SPIDR (his preferred mnemonic for training teams; it overlaps the Lawrence patterns): 

|**Letter**|**Technique**|**Example (Cohn)**|
|---|---|---|
|**S**pike|Extract the research/prototyping into its own<br>time-boxed story to develop_knowledge_, not<br>functionality. "Normally it won't be the first<br>technique you'll reach for."|Build-vs-buy on automatic captioning: spike<br>testing commercial captioning products<br>before committing.|
|**P**ath|Split by alternate paths through the story<br>(happy path vs errors vs user routes).|"Share a video" had 16 paths (14 networks<br>+ copy link + custom link); first slice can<br>be URL-only.|
|**I**nterfaces|Split by browser/platform, or by<br>simple→detailed UI. Progressive interfaces<br>build to the target experience.|Chrome-only first; or: get-a-URL share →<br>dropdown of site names → scrolling logo<br>picker.|
|**D**ata|Restrict the data supported first; add complex<br>cases as later stories. "Often there are a few<br>types of data that add a lot of complexity."|Upload MP4 only (16 formats later); one<br>manager per employee before multi-<br>manager routing; no negative balances yet.|
|**R**ules|Temporarily relax business rules the story will<br>eventually enforce, then add them back in<br>later iterations.**Never release an**<br>**iteration's work while rules are relaxed.**|First upload iteration ignores the<br>copyrighted-music rule; comment entry<br>story ships before profanity/SQL-injection<br>filtering.|



Cohn's bottom line: "almost every story can be split with one of five techniques", and SPIDR is deliberately the _practical minimum_ — five patterns are easier to remember than twenty (a nod to Bill Wake's earlier "Twenty Ways to Split Stories"). 

### **6.3  Evaluating a split — two rules of thumb (Lawrence)** 

1. **Choose the split that lets you deprioritise or throw away a story.** The 80/20 principle: most of a story's value comes from a small share of its functionality. If one split reveals lowvalue functionality and another hides it inside every slice, choose the first — "go with the split that lets you throw away the low-value stuff." 

2. **Choose the split that produces more equally sized small stories.** Turning an 8 into four 2s beats producing a 5 and a 3: the product owner gains finer prioritisation freedom. Expect to experiment: "it may take a few tries to find the pattern that best fits the story." 

From Vague to Defined — Best-Practices Report 

Page 12 of 18 

## **7  Step 5 — Example Mapping: Killing the Residual Vagueness** 

Slicing produces small stories; example mapping (Matt Wynne, Cucumber, 2015) produces _understood_ stories. It is the collated best practice for the last mile of vagueness — the ambiguities that survive until a story is about to enter development. Wynne's framing: before pulling a story into development, have a conversation to clarify and confirm acceptance criteria; teams find these conversations "unstructured, too long and boring" without a technique, so they skip them. 

### **7.1  The four-colour method** 

|**Card**|**Captures**|**Diagnostic meaning when dominant**|
|---|---|---|
|**Yellow**|The story under discussion, placed at the top.|—|
|**Blue**|Rules: acceptance criteria or constraints<br>summarising a bunch of examples.|A table covered in blue = "this story is<br>big and complicated. Perhaps we can<br>slice it?"|
|**Green**|Concrete examples illustrating each rule.|A rule with many examples may be over-<br>complex — "are there multiple rules at<br>play that need to be teased apart?"|
|**Red**|Questions nobody in the room can answer;<br>assumptions made to progress.|A table covered in red = "we still have a<br>lot to learn about this story".|



### **7.2  Operating rules (Wynne)** 

- **25-minute timebox** for a well-understood, well-sized story with a small group of "amigos"; follow with a thumb-vote on readiness. If you can't finish in 25 minutes: you're still learning the technique (fine), _the story is too big_ (slice it), or _it still has too much uncertainty_ (send the product person to do homework, e.g. user research or a spike). 

- **Three amigos minimum** — a developer, a tester, and a product person; invite anyone else who can "turn questions into decisions" (operations, UX). Appoint a facilitator while learning: examples and questions fly quickly; it takes discipline to capture them. 

- **Stay low-tech.** The purpose is shared understanding, not drafting formal Gherkin in the session. Capture rough examples in plain language — the "Friends episode" naming convention works well: _"The one where the customer forgot his receipt"_ ; _"The one where the product was bought 15 days ago"_ . 

- **Questions, not opinions.** When the conversation goes in circles, "it's because you don't have enough information" — someone is missing, or research/a spike is needed. Capture the question on a red card and move on: "you've just turned an unknown unknown into a known unknown. That's great progress." 

- **Cadence.** Run frequently — every other day is a good rhythm — one story, 25 minutes, then back to work. "Trying to do more in a big batch will just drain your energy." Distributed teams can adapt with shared documents or spreadsheets of coloured cells. 

- **Rules are slicing fault lines.** "You'll find that rules make natural fault lines for slicing your story… try to feel comfortable deferring as much as possible" — focus on the core, add sophistication later. This directly links example mapping back to Step 4. 

From Vague to Defined — Best-Practices Report 

Page 13 of 18 

### **7.3  From examples to executable criteria (Gherkin)** 

Given/When/Then (Gherkin) remains the standard form for making acceptance criteria precise enough to drive both development and testing. The collated guidance (Cucumber/BDD tradition, ATDD practice, QA literature) converges on: 

- Write criteria as **concrete examples** : a given starting state, an action, an expected outcome. Cohn's conference-site story, for instance, yields: a logged-in attendee can add a session to a personal agenda; a saved session is marked as such; the attendee can remove it; conflicts are warned about. 

- Escape hatches for the rest of the criteria set: **Scenario Outline** (one parametrised scenario for many data cases), **Rule** (a named constraint grouping scenarios), and background/steps for shared setup. Use "Scenario:" for each concrete case. 

- If the _Then_ is unclear, **you don't have an example, you have a question** (Wynne) — route it back to red cards, not to prose hedging. 

- Timing: draft the Gherkin _after_ the example-mapping conversation (Wynne suggests the two technical amigos draft, then the product person reviews with "is that how I would have written it?" — a direct test of whether the conversation transferred the knowledge). 

## **8  Step 6 — Match the Decomposition Effort to the Complexity (Cynefin)** 

Lawrence maps Dave Snowden's Cynefin domains onto slicing strategy, warning against the most common scaled-agile pathology: pretending complex work is complicated so it can be fully enumerated up front. Collated guidance: 

|**Domain**|**Nature of the problem**|**Decomposition strategy**|
|---|---|---|
|**Obvious**|Known cause-and-effect, best practice exists.|Just build it; if too big, find all the stories<br>and do the most valuable ones first.|
|**Complicated**|Analysis by experts reveals the path (good<br>practice).|Find all the stories; do the most valuable<br>and/or most risky ones first.|
|**Complex**|Cause and effect only visible in retrospect;<br>emerging practice.|**Don't try to find all the stories.**Find<br>one or two that deliver value and teach<br>you something; build them; use what you<br>learn to find the rest. Enumerating<br>everything "only gives you the illusion of<br>predictability".|
|**Chaotic**|Emergency; no time for analysis.|Put out the fire; splitting is probably not<br>important right now.|
|**Disordered**|Unknown which domain applies.|Figure out the domain_first_, or you will<br>take the wrong approach.|



**Implication for epic definition:** an epic whose domain is genuinely complex should be defined by its _first slice_ and its learning questions, not by a full story list written on day one. This is consistent with Patton's walking-skeleton-first and with Wake's note that a team may need to split off a time-boxed spike simply to become estimable. 

From Vague to Defined — Best-Practices Report 

Page 14 of 18 

### **8.1  Learning the skill deliberately** 

Lawrence reports teams going from struggling to fluent slicing with "only about 2.5–3 hours of practice", structured as two or three one-hour sessions on _recently completed_ features (which are now ordered, so the right answers are knowable), walking the flowchart and hunting examples of every pattern in the team's own domain until everyone can describe one. Treat it as practice, not backlog processing — "that aspect of the practice is the part with the most dividends." 

## **<mark>9  The Five Mistakes to Avoid (Cohn)</mark>** 

Cohn's catalogue of the most common story-splitting mistakes doubles as a QA checklist for the pipeline above: 

|**Mistake**|**Why it happens / the fix**|
|---|---|
|**1. Treating splitting as the**<br>**product owner's job alone**|A non-technical PO splits five substories but leaves 99% of the work in<br>one, or creates dependencies that stop any substory finishing in the<br>iteration. Fix: whole-team splitting — the PO plus two team members this<br>story, others the next; surface the need in the daily scrum and book a<br>time on the spot.|
|**2. Splitting along technical**<br>**boundaries**|"As a user, I want a backend that does X" + "…a frontend that does X"<br>deliver no user value alone. A good story goes through the whole stack (or<br>as much as needed). Fix: split by_paths_through the code instead — e.g.<br>checkout assumes slow delivery only in v1 (no shipping selector, fewer<br>test cases), add faster options later.|
|**3. Specifying the solution**<br>**as part of the story**|Detail creeps in when stories get smaller than they should be (the ATM<br>example: "user authenticates" need not say PIN-vs-retina until the split<br>forces it). Fix: keep stories at the size where the_what_is fixed but the_how_<br>is negotiable.|
|**4. Using a spike on every**<br>**story**|Over-reliance turns refinement into a research programme. Spikes are for<br>stories with excessive uncertainty — and Lawrence would add: spike is the<br>_last_of the nine patterns.|
|**5. Enforcing all business**<br>**rules from the start**|Rules (e.g. the bank's $10M exposure cap requiring loan-portfolio lookups)<br>can dominate effort. Fix: relax the rule in the initial iteration and add it<br>back in a subsequent one — as long as you do not release that iteration's<br>work while rules are relaxed.|



Two more pitfalls from the broader literature: don't invent "data entry methods, data variations, [or] business rules nobody has asked for" (Zimmermann's pitfall note), and don't mistake AIgenerated polish for definition — Cohn: "AI can write backlog items. It can't create shared understanding." Use tools to critique draft items, never to replace the conversation. 

## **<mark>10  The End-to-End Pipeline at a Glance</mark>** 

Bringing the sources together as one operating rhythm (a reasonable default; adapt names to your tooling, per Cohn's "don't fight your tool"): 

From Vague to Defined — Best-Practices Report 

Page 15 of 18 

|**Stage**|**Activity**|**Output artefact**|**Exit condition**<br>**(vagueness gone**<br>**when…)**|
|---|---|---|---|
|**A. Frame**<br>days 1–2|Vision Board or impact-<br>mapping workshop with<br>sponsor and team|Goal, actors, target<br>behaviour changes, 3–5 key<br>features, business targets|Every participant can state<br>_why, who, what change_<br>without notes|
|**B. Epics**<br>week 1|Narrate the user journey;<br>name activities; map<br>deliverables from the impact<br>map onto activities|Candidate epic set with<br>outcome statements in a<br>consistent format|Each epic has: goal-<br>aligned outcome, named<br>beneficiary, testable<br>success signal, bounded<br>scope|
|**C. Map**<br>week 1–2|Story-mapping workshop<br>(whole team + users/<br>stakeholders) per significant<br>objective (~3 months)|Story map: backbone<br>(epics), columns of<br>prioritised alternatives, first<br>release line = walking<br>skeleton|Map walked with a real<br>user without "you've<br>missed steps"; gaps<br>annotated and resolved|
|**D. Slice**<br>continuous|Whole-team splitting with the<br>9 patterns / SPIDR;<br>complexity-first meta-pattern<br>for first slices|Small vertical stories,<br>ordered; low-value variants<br>visible and deferrable|Every story passes INVEST<br>(minus independence,<br>where unavoidable); two-<br>rules-of-thumb check done|
|**E. Specify**<br>~every other<br>day, 25 min|Example mapping per story<br>(three amigos); red questions<br>tracked to owners|Rules, examples, open<br>questions; then Gherkin<br>acceptance criteria drafted<br>post-session|Thumb-vote ready; no<br>unresolved red cards on<br>stories entering a sprint|
|**F. Build &**<br>**learn**|Build the walking skeleton<br>first; proceed left-to-right, top-<br>down; revisit map as an<br>information radiator|Releasable increments;<br>revised map and backlog|Each increment<br>demonstrates end-to-end<br>value; epics' success<br>signals measured|



**Definition of Ready (working version).** A story may enter a sprint when it: (1) names a user and a goal (the three slots of the template are precise); (2) is a vertical slice through the stack; (3) has acceptance criteria expressed as concrete examples; (4) carries no unresolved red-card questions; (5) the team can estimate it; (6) any relaxed business rules are explicit, with their re-introduction story already on the backlog. Epics are "defined" when they have an outcome anchor, coherent membership, a bounded scope, and a story map row that walked cleanly. 

## **11  Worked Micro-Example: "The App Needs Better Reporting"** 

A composite example tracing the pipeline on a single vague request, using only techniques and examples drawn from the cited sources. 

#### **Input (vague)** 

"Managers keep asking for better reporting in the app." 

From Vague to Defined — Best-Practices Report 

Page 16 of 18 

#### **A. Frame** 

Vision-board fragments: **Target group** = regional sales managers (users) and the VP Sales (customer); **Need** = managers can't see territory performance until month-end, so coaching arrives too late; **Business goal** = reduce churn in underperforming territories (target: −10% quarterly). Impact map: _Why_ = cut revenue variance; _Who_ = regional managers; _How_ = managers identify struggling territories weekly; _What_ = an in-app report (candidate epic). 

#### **B. Epic** 

**Epic:** _Weekly territory performance visibility for regional sales managers._ Outcome: managers identify coaching targets within a week, not at month-end. Success signal: weekly active use of the report by >70% of regional managers. (Consistent format, outcome-anchored, bounded — one objective's worth of work.) 

#### **C. Map** 

Backbone narrative (then-chain): _log in → open performance area → select a period → view territory comparison → drill into a territory → export/share._ The walkthrough question "what additional information could a user need?" immediately surfaces a missing step: _compare against target_ . Alternatives beneath "view comparison": table (top, priority), bar chart, map view (bottom). 

#### **D. Slice** 

Applying patterns to the epics/columns: **workflow steps** — first slice runs login→view (slow, hardcoded period); middle steps (drill, export) come later; **data** — revenue by territory first, pipeline metrics later; **data entry** — table first, chart second; **rules** — no permission scoping in slice one (never released), permission filtering is its own story; **simple/complex** — "compare monthly revenue by territory" is the core; nearby-office roll-ups, custom periods, and email digests are split out as later stories. 

#### **E. Specify (example mapping)** 

**Yellow:** Regional manager compares monthly revenue by territory. **Blue rules:** (1) manager sees only own region (deferred — see D); (2) months with no data still render; (3) values are company-currency normalised. **Green examples:** "The one where a territory had zero sales in March" → row shows 0, not blank; "The one where two territories tie" → stable alphabetical order; "The one where the manager opened the report on the 3rd for last month" → complete prior-month data. **Red questions:** "Do managers expect fiscal or calendar months?" → owner: VP Sales, answer by Thursday; "Can historic figures be restated?" → owner: finance. Session stops at 25 minutes; thumbvote defers the story until the red cards clear — exactly Wynne's intended use of the technique. 

#### **Result** 

The vague sentence became: one bounded epic with an outcome and success signal, a walked story map with a visible walking skeleton, a first slice expressible as a one-sentence story ( _"As a regional sales manager, I compare monthly revenue by territory so that I can identify where coaching is needed"_ ), concrete acceptance examples, and a short, owned list of questions that were previously invisible. 

## **<mark>12  Sources and Further Reading</mark>** 

Primary sources (read in depth for this report): 

From Vague to Defined — Best-Practices Report 

Page 17 of 18 

- **[1]** Patton, J. — _The New User Story Backlog is a Map_ (2008, updated 2023). jpattonassociates.com/the-new-backlog 

- **[2]** Cohn, M. — _User Stories: How to Create Story Maps_ (2024). mountaingoatsoftware.com/agile/user-storymapping-how-to-create-story-maps 

- **[3]** Cohn, M. — _SPIDR: Five Simple but Powerful Ways to Split User Stories_ . mountaingoatsoftware.com/agile/fivesimple-but-powerful-ways-to-split-user-stories 

- **[4]** Cohn, M. — _Epics, Features and User Stories_ (2025). mountaingoatsoftware.com/agile/stories-epics-and-themes 

- **[5]** Cohn, M. — _Five Story-Splitting Mistakes and How to Stop Making Them_ . mountaingoatsoftware.com/blog/fivestory-splitting-mistakes-and-how-to-stop-making-them 

- **[6]** Cohn, M. — _User Stories_ (guide; card–conversation–confirmation, examples). mountaingoatsoftware.com/agile/ user-stories 

- **[7]** Wynne, M. — _Introducing Example Mapping_ (2015). cucumber.io/blog/bdd/example-mapping-introduction 

- **[8]** Lawrence, R. & Reed, P. (Humanizing Work) — _The Humanizing Work Guide to Splitting User Stories_ (incl. the story-splitting flowchart, nine patterns, meta-pattern, Cynefin mapping, practice plan). agileforall.com/patternsfor-splitting-user-stories 

- **[9]** Wake, B. — _INVEST in Good Stories, and SMART Tasks_ (2003). xp123.com/articles/invest-in-good-stories-andsmart-tasks 

- **[10]** Adzic, G. — _Impact Mapping_ (overview). impactmapping.org 

- **[11]** Pichler, R. — _The Product Vision Board_ (2011, updated 2025). romanpichler.com/blog/the-product-vision-board 

- **[12]** Zimmermann, O. — _Story Splitting_ , Design Practice Repository (2025), collating Lawrence's patterns, Wake's INVEST, Cohn's SPIDR. github.com/socadk/design-practice-repository (DPR-StorySplitting.md) 

- **[13]** Wiegers, K. — _People don't simply "gather" requirements_ (Analysts Corner / Medium). 

- **[14]** Epic-guidance surveys: Atlassian, _Epics, stories, and initiatives_ ; Aha!, _Agile Epics Explained_ ; monday.com, _Agile Epics: Definitive Guide_ ; upGrad, _Agile Epic Best Practices_ (epic description formats, outcome anchoring). 

Supporting context: Geoffrey Moore's product-vision template (as popularised in product-management curricula), Cockburn's walking skeleton, Snowden's Cynefin, Wake's "Twenty Ways to Split Stories", Cohn's SPIDR poster and Story Critic (AI-assisted backlog critique), and the Standish CHAOS attribution as cited within the impact-mapping literature. Quotations in this report are drawn verbatim or closely paraphrased from sources [1]–[12]; attributions are given inline. This document is a research synthesis for internal use; original articles remain the property of their authors. 

From Vague to Defined — Best-Practices Report 

Page 18 of 18 


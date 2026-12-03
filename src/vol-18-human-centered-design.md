A G I L E P L A N N I N G P R A C T I C E S E R I E S · V O L U M E I I 

# **Human-Centered Design: Best Practices for Software Development** 

A research collation of leading guidance on human-centered design — definitions and origins, the ISO 9241-210 standard, the four-phase process, the IDEO Field Guide's mindsets and methods, Norman's design principles, Krippendorff's semantics of artifacts, co-creation, usability testing, governance diagnostics, where HCD pays off, and agentic authoring of HCD artifacts via the draw.io MCP server, OpenDesign for agentic UI prototyping and design-system creation, and MCP-capable OpenAPI tooling for API-contract documentation. 

|**Report type**|Best-practices research collation|
|---|---|
|**Compiled**|8 October 2026|
|**Prepared for**|Product, engineering & delivery teams|
|**Core sources**|Digital.gov HCD Guide Series · 18F Methods · IDEO.org Field Guide ·<br>Lee Sammartino (ISO 9241-210) · Norman · Krippendorff · Sanders &|
||Stappers · draw.io MCP (JGraph) · OpenCode MCP · OpenDesign<br>(Apache-2.0) · Redocly/Redoc · Prism · Scalar · openapi-mcp-server|



Companion volume to "Story Mapping for Epics: Best Practices" — see Section 20 for the discoveryto-delivery bridge 

Compiled from publicly available guidance retrieved on 8–9 October 2026. Nineteen sources registered; full register in Section 21. 

## **1. Executive Summary** 

Human-centered design (HCD) is a qualitative research method and management framework that solves problems by prioritizing customer needs over a system's needs, involving the human perspective in every step of the problem-solving process — observing the problem in context, brainstorming, conceptualizing, developing, and implementing the solution [1][3]. Its lineage runs from ergonomics research at Bell Labs through Donald Norman's _The Design of Everyday Things_ (1988) — which argued that bad designs blame the user while good designs assume the user is intelligent and the failure sits in the artifact — to IDEO's 2015 Field Guide, which codified the practice for non-designers [4]. 

Eleven facts anchor the best practices in this report: 

- **HCD is a process, not a posture.** ISO 9241-210 (2010, revised 2019) defines six principles a project must satisfy to claim HCD discipline — and each principle is auditable, a "procurement question" a board can ask of any vendor or internal team [4]. 

- **The process has four phases — discovery, design, delivery, and measurement — and it is cyclical.** Once a solution launches, its effectiveness is measured against intended aims and continually tweaked, because people and their needs are dynamic [1][3]. 

- **Methods map to phases.** The 18F methods library organizes practice into Discover, Decide, Make, and Validate, with Fundamentals (recruiting, privacy, compensation) laying the groundwork before any research begins [2]. 

- **Each phase has a known dominant failure mode** — survey-only research in discovery, briefs written from the firm's capacity rather than the user's need in definition, skipping lowfidelity work in build, testing for confirmation rather than disconfirmation in validate, and treating launch as the end of the design relationship in operate [4]. 

- **HCD pays off where the cost of the wrong solution is high and assumed user behavior diverges from actual behavior** — healthcare, public services, financial onboarding, B2B enterprise software. The right diagnostic is the cost of the wrong answer multiplied by the probability that internal opinion is wrong about user behavior [4]. 

- **The IDEO Field Guide supplies the cultural layer.** Three looping phases (Inspiration, Ideation, Implementation), seven mindsets, and a 57-method toolkit — with desirability, feasibility, and viability as the three lenses every solution must pass [6]. 

- **Norman explains why designs fail; Krippendorff explains what designs are for.** The seven stages of action and the two gulfs give a diagnostic vocabulary for unusable designs [7], while the semantic turn reframes design as the creation of meaning — humans act on what things mean to them, not what they are [8]. 

- **Co-creation completes the practice.** Design has moved from designing for users to designing with them; four levels of creativity (doing, adapting, making, creating) calibrate how deeply users participate [9]. 

- **HCD and agile story mapping are complementary halves of one pipeline** — discovery feeds the map; the map drives delivery. Section 20 provides the bridge and vocabulary alignment. 

- **HCD artifacts are now agent-authorable.** The official draw.io MCP server lets an AI agent author flows, journey maps, personas, and service-blueprint diagrams directly from research notes; Section 17 gives the tooling and workflow. 

Human-Centered Design — Best Practices Report 

Page 2 of 25 

- **UI prototyping and design systems move to agentic generation.** OpenDesign — open source (Apache-2.0), local-first, working with OpenCode and 20+ other coding agents — generates real web prototypes bound to a chosen design system, and its MCP server gives the agent grounded design tokens, a design-director protocol, and a critique rubric [13][14][15]. 

- **API contracts become agentic artifacts.** For projects exposing API endpoints, an OpenAPIfirst pipeline — Redocly CLI for governance, Redoc for reference docs, Prism for mock servers, Scalar for docs plus spec-generated MCP servers, and openapi-mcp-server for agent-side consumption — keeps the contract as agent-maintained source [16][17][18][19]. 

## **2. What Human-Centered Design Is** 

### **2.1 Definitions** 

HCD is "a design and management framework that develops solutions to problems by involving the human perspective in all steps of the problem-solving process," with human involvement typically taking place in observing the problem within context, brainstorming, conceptualizing, developing, and implementing the solution [1][3]. Digital.gov's guide series frames it as qualitative research that helps groups solve problems by prioritizing customer needs over a system's needs [1]. IDEO's Field Guide definition, quoted via [4]: "a creative approach to problemsolving that starts with the people you are designing for and ends with new solutions that are tailor-made to suit their needs." 

### **2.2 From design thinking to a discipline with a standard** 

HCD separated from its parent discipline during the 1960s and 1970s, accelerating through ergonomics research at firms like Bell Labs and the rise of consumer software in the 1980s [4]. Donald Norman's _The Design of Everyday Things_ (1988) made the case in plain language: bad designs blame the user; good designs assume the user is intelligent and the failure sits in the artifact [4]. The argument migrated from product design into service design, organizational design, and eventually into how teams structure their internal tools [4]. IDEO codified the practice for non-designers in its 2015 Field Guide, documenting three phases — inspiration, ideation, implementation — with explicit techniques for each; the phases are not a linear march but a loop, and the empathy work of inspiration recurs throughout the project [4][6]. 

### **2.3 Distinguishing the adjacent terms** 

- **HCD vs. design thinking.** HCD is design thinking with a sharper insistence: the user's needs and behaviors are the source of the brief, not a check at the end of one [4]. 

- **Customer experience (CX).** CX is an individual's perception of all their interactions with an organization — the sum of direct customer service plus all the ways customers interact with the organization, including websites, buildings, and physical or digital products. Effectiveness, Ease, and Emotion are three core qualities used to measure it [1][3]. 

- **Touchpoints, front stage, back stage.** A touchpoint is any point of contact between a customer and a service; front-stage parts of a service are visible to the user, back-stage parts are those the provider interacts with but the user never sees — critical distinctions when mapping services [1][3]. 

Human-Centered Design — Best Practices Report 

Page 3 of 25 

## **3. The ISO 9241-210 Standard: Six Principles** 

The International Organization for Standardization published ISO 9241-210 in 2010 (revised 2019), titled _Human-Centred Design for Interactive Systems_ . The standard defines six principles that a project must satisfy to claim HCD discipline [4]: 

1. The team must **understand users, tasks, and environments** . 

2. **Users must be involved throughout** the project — not just in an up-front research phase. 

3. Design must be **driven by user-centered evaluation** . 

4. The process must **iterate** . 

5. The team must **address the whole user experience** , not isolated features. 

6. The team must include **multidisciplinary skills** and perspectives. 

Each principle is a procurement question. A board reviewing a digital transformation contract can ask the vendor which of the six the project plan satisfies and how, by name, in deliverables. Most plans satisfy three; a serious one satisfies all six and shows the evidence in the work product [4]. Projects that sustain high user engagement across all four phases — not concentrating user contact in research and then skipping it through build and launch — are the ones that satisfy the standard in practice [4]. 

## **4. The Four Phases of HCD Work** 

Digital.gov's guide series structures HCD as four phases of sequential work that together form a cycle [1][3]: 

|**Phase**|**Purpose**|**What happens**|
|---|---|---|
|**Discovery**|Build understanding of the<br>problem and the people it<br>impacts|Qualitative research: observing users in context,<br>interviews, ethnographic methods; outputs include user<br>segments, jobs-to-be-done, pain points [2][3][4]|
|**Design**|Turn insight into testable<br>solutions|Synthesis, problem framing, ideation, low- to high-<br>fidelity prototypes [2][4]|
|**Delivery**|Ship the solution|Build and release, with user involvement continuing<br>through development [1][3]|
|**Measurement**|Verify outcomes and feed<br>the next cycle|Measure effectiveness against initial and intended aims;<br>continually tweak the solution, because people and their<br>needs are dynamic [1][3]|



The process is explicitly cyclical: once a design solution is launched, you measure its effectiveness and continually improve it over time [1][3]. The design-research principle behind the loop is that quickly making and testing small solutions to big problems in quick succession — drawing lessons from each test and revising the next solution accordingly — produces more effective end solutions than launching a single large solution once, without testing [1][3]. 

Human-Centered Design — Best Practices Report 

Page 4 of 25 

## **5. The Methods Library: Discover, Decide, Make, Validate** 

The 18F methods collection organizes human-centered design into five groups, with the Fundamentals group reviewed _before_ recruiting begins [2]: 

|**Group**|**Purpose**|**Representative methods**|
|---|---|---|
|**Discover**|Build context for the problem;<br>get to know potential users and<br>stakeholders' main concerns.<br>This work informs everything<br>that follows, "so take your time"<br>[2].|Cognitive walkthrough, contextual inquiry, design<br>studio, dot voting, five whys, heuristic evaluation,<br>hopes and fears, KJ method, lean coffee, stakeholder<br>and user interviews, stakeholder influence mapping,<br>system map [2]|
|**Decide**|Derive insights from Discovery<br>findings; validate initial<br>assumptions, deepen<br>understanding of workflows,<br>develop design hypotheses [2].|Affinity mapping, archetypes, coding qualitative<br>data, comparative analysis, content audit, design<br>hypothesis, design principles, interface audit,<br>journey mapping, mental modeling, personas,<br>service blueprint, site mapping, storyboarding, style<br>tiles, task flow analysis, user scenarios, user stories<br>[2]|
|**Make**|Create a testable solution once<br>users' expectations are<br>understood; sketching,<br>wireframing, and prototyping<br>ensure the product reflects user<br>needs [2].|Design pattern library, prototyping, wireframing [2]|
|**Validate**|Test design hypotheses —<br>testing and re-testing designs<br>with users builds the best<br>possible product [2].|Card sorting, content highlighter testing,<br>multivariate testing, success metrics, usability<br>testing, visual preference testing [2]|
|**Fundamentals**|Lay the groundwork for<br>successful research regardless<br>of what is being tested [2].|Compensation, privacy, recruiting [2]|



Note that **user stories appear in the Decide phase** of the 18F library [2] — the formal handoff point between design research and agile delivery planning explored in Section 20. 

## **6. Phase-by-Phase Working Table and Common Failures** 

The most operationally useful HCD reference is a phase table that pairs methods with outputs and — critically — the dominant failure mode observed at each phase [4]: 

Human-Centered Design — Best Practices Report 

Page 5 of 25 

|**Phase**|**Methods**|**Output**|**Common failure**|
|---|---|---|---|
|**Discovery**|Contextual interviews,<br>observation, experience<br>mapping [4]|User segments, jobs-to-<br>be-done, pain points [4]|Survey-only research that misses<br>the unspoken behavior [4]|
|**Definition**|Synthesis workshops,<br>problem statement framing<br>[4]|A brief written from the<br>user's position [4]|Brief written from the firm's<br>capacity, not the user's need [4]|
|**Build**|Low-fidelity prototypes, then<br>higher-fidelity iterations [4]|Testable artifacts at<br>each stage [4]|Skipping low-fidelity and<br>committing to a single high-cost<br>build [4]|
|**Validate**|Usability testing, A/B<br>exposure, longitudinal<br>review [4]|Evidence of fit, ranked<br>findings, redesign loops<br>[4]|Testing for confirmation rather<br>than disconfirmation [4]|
|**Operate**|Telemetry, support data<br>analysis, periodic re-<br>research [4]|Continuous learning loop<br>into the next cycle [4]|Treating launch as the end of the<br>design relationship [4]|



Supporting concepts for synthesis and framing: the **Five Whys** derives additional detail by repeatedly asking "why" — commonly five times in a line of questions — about qualified or abstract words an interviewee uses; a **"How Might We" (HMW) question** both frames the area of research and spurs the team, focusing inquiry while leaving room for exploration; and **affinity mapping** groups words or phrases with commonalities, often physically, into clusters [1][3]. 

## **7. The IDEO Field Guide: Mindsets, Phases, and Methods** 

IDEO.org's _Field Guide to Human-Centered Design_ (2015) — the codification of HCD for nondesigners and an evolution of IDEO's 2011 HCD Toolkit — supplies the cultural layer beneath the process standards. Its premise: "Embracing human-centered design means believing that all problems, even the seemingly intractable ones like poverty, gender equality, and clean water, are solvable," and that "the people who face those problems every day are the ones who hold the key to their answer" [6]. 

### **7.1 Three looping phases and how they map to the four-phase model** 

The Field Guide organizes work into three phases that are "not a linear march" but a loop [4][6]: **Inspiration** (learn directly from people — observe their lives, hear their hopes and desires, get smart on the challenge), **Ideation** (make sense of everything heard, generate lots of ideas, build rough prototypes, share them, and iterate on feedback), and **Implementation** (bring the solution to life and to market — build partnerships, refine the business model, pilot, and monitor impact) [6]. Mapped onto the four-phase model of Section 4 [1][3]: Inspiration ≈ Discovery; Ideation ≈ Design (synthesis, ideation, prototyping); Implementation ≈ Delivery plus Measurement (live prototypes, pilots, monitoring and evaluation) [6]. The Field Guide's engine is the diverge– 

Human-Centered Design — Best Practices Report 

Page 6 of 25 

converge cycle: "going really big and broad during the Ideation phase... but because the goal is to have a big impact in the world, we have to then identify what, among that constellation of ideas, has the best shot at really working" — and repeat [6]. 

### **7.2 The seven mindsets** 

- **Empathy** — the capacity to step into other people's shoes; the people you design for are "your roadmap to innovative solutions" [6]. 

- **Creative confidence** — the belief that everyone is creative and can approach the world like a designer [6]. 

- **Make it** — a bias toward action: making an idea real "reveals so much that mere theory cannot"; you can prototype anything at any stage, from a service model to a financial plan [6]. 

- **Learn from failure** — "Fail early to succeed sooner"; getting it right on the first try is not the point — learning is [6]. 

- **Embrace ambiguity** — start from not knowing the answer; the ambiguity of not knowing "actually sets up human-centered designers to innovate" [6]. 

- **Optimism** — design is inherently optimistic: "even if we don't know the answer...it's out there and we can find it" [6]. 

- **Iterate, iterate, iterate** — feedback from the people you design for is a critical part of how a solution evolves; you won't get it right the first time [6]. 

### **7.3 The desirability–feasibility–viability lens** 

HCD is "uniquely situated to arrive at solutions that are desirable, feasible, and viable": starting with humans, their hopes, fears, and needs uncovers what is most desirable; the team then homes in on what is technically feasible to implement and how to make the solution financially viable. "It's a balancing act, but one that's absolutely crucial to designing solutions that are successful and sustainable" [6]. The three lenses recur in the federal guidance as the desirability/ feasibility/viability frame [1]. 

### **7.4 Method highlights from the 57-method toolkit** 

|**Method**|**Best-practice detail from the Field Guide [6]**|
|---|---|
|**Frame Your Design**<br>**Challenge**|Take multiple passes: state the question, the ultimate impact, possible solutions,<br>and context/constraints, then reframe. A good challenge drives toward ultimate<br>impact, allows a variety of solutions, and takes context into account. Quick test:<br>can you imagine five possible solutions in a few minutes? Avoid scoping too narrow<br>or too broad.|
|**Interview**|No more than three researchers per interview (interviewer, note-taker,<br>photographer); conduct interviews in the person's home or workplace; ask broad<br>questions before specific ones; write down exactly what the person says, "not what<br>you think they might mean"; treat what you hear as one data point alongside body<br>language and context.|



Human-Centered Design — Best Practices Report 

Page 7 of 25 

|**Method**|**Best-practice detail from the Field Guide [6]**|
|---|---|
|**Extremes and**<br>**Mainstreams**|Recruit both extreme users and mainstream users: "An idea that suits an extreme<br>user will nearly certainly work for the majority of others," and extremes expose<br>hacks and design opportunities you would never have imagined.|
|**Immersion**|Ideally a full week in context — homestays, shadowing for a day, observing daily<br>routines; record concrete details and quotes alongside impressions before<br>interpreting.|
|**Analogous**<br>**inspiration**|Visit a new context to isolate the quality under investigation (an Apple Store for<br>service experience; Arsenal fans, Lyft drivers, and Ash Wednesday crowds for<br>"visible community").|
|**Brainstorm (7**<br>**rules)**|Defer judgment; encourage wild ideas; build on others' ideas ("yes, and…" instead<br>of "but"); stay focused on the topic; one conversation at a time; be visual; go for<br>quantity — up to 100 ideas in 60 minutes.|
|**How might we**|Reframe insight statements as "How might we…?" questions — broad enough for a<br>variety of solutions, narrow enough to know where to start; the launchpad for<br>brainstorms.|
|**Design principles**|Distill themes into short, memorable guardrails ("Talk like people talk"), not low-<br>level specifics ("The logo is blue"); expect them to evolve as prototypes are tested.|
|**Storyboard / role**<br>**play / rapid**<br>**prototyping**|Make rough, scrappy prototypes to think the idea through — stick figures are fine;<br>act out role plays; build only enough to test the idea, then get feedback and<br>iterate.|
|**Live prototype →**<br>**pilot**|Run the solution for days to weeks in real market conditions (a live prototype), then<br>a months-long pilot that tests the entire system with all staff, space, and resources;<br>iterate less during the pilot so results stay interpretable.|
|**Ways to Grow**<br>**framework**|Plot solutions on incremental → evolutionary → revolutionary × existing → new<br>users; check the portfolio for gaps; incremental change is often easier to<br>implement and can offer the biggest impact.|
|**Monitor and**<br>**evaluate**|Mix stories, indicators, and outcomes against a baseline; randomized controlled<br>trials are rigorous but expensive and freeze iteration — "take a prototyping attitude<br>to your measurement."|



### **7.5 Evidence in practice** 

The Field Guide's case studies demonstrate the full loop [6]: **Vroom** (with the Bezos Family Foundation) turned parent interviews and brain-science framing into design principles such as "speak in the voice of their peers" and "withhold judgment," launched as a national parenting campaign; **Asili** (Democratic Republic of the Congo) used a two-day co-creation workshop with seven community women to design a sustainable health, water, and agriculture business; **Clean Team** (Ghana) progressed through six weeks of Inspiration, seven weeks of Ideation, and a live prototype using off-the-shelf cabin toilets that approximated 80% of the final design before manufacturing. Note also the guide's origin: it is an evolution of the 2011 HCD Toolkit, licensed Creative Commons BY-NC-SA 3.0 [6]. 

Human-Centered Design — Best Practices Report 

Page 8 of 25 

## **8. Norman's Design Foundations: Affordances, Gulfs, and Four Principles** 

Donald Norman's _The Design of Everyday Things_ (1988; revised and expanded 2013) remains the diagnostic backbone of HCD practice. Its premise: design is communication between object and user, and although people are keen to blame themselves when objects malfunction, "it is not the fault of the user but rather the lack of intuitive guidance that should be present in the design" [7]. Norman popularized **user-centered design** — design based on the needs of the user — and introduced **affordances** to design, borrowing James J. Gibson's ecological-psychology concept, adding **signifiers** in the 2013 edition: a door affords pushing or pulling, while the flat plate or the handle signifies which [7]. 

### **8.1 The seven stages of action** 

Norman models every human action as four stages of execution and three of evaluation [7]: 

- **Execution:** forming the target (goal) → forming the intention → specifying an action (sequence) → executing the action. 

- **Evaluation:** perceiving the state of the world → interpreting the state of the world → evaluating the outcome. 

### **8.2 The two gulfs** 

- **Gulf of execution** — the gap between a user's goal and the means to execute it. Norman's example: recording a show on a VCR feels like "press Record," but in reality requires specifying times, selecting channels, and saving settings across several steps [7]. 

- **Gulf of evaluation** — the effort required to interpret the system's state against expectations: "The gulf is small when the system provides information about its state in a form that is easy to get, is easy to interpret, and matches the way the person thinks of the system." In the projector anecdote, even with the film loaded, "it was difficult to tell if it had been threaded correctly" [7]. 

Usability's primary goal is to reduce both gulfs by removing roadblocks and extra steps that distract attention from the task [7]. For software teams this is a ready-made diagnostic: a screen that hides available actions produces a gulf of execution; a form that leaves users unsure whether submission succeeded produces a gulf of evaluation. 

### **8.3 Four principles of good design** 

Norman distills the seven-stage structure into four design principles [7]: 

1. **Visibility** — by looking, the user can tell the state of the device and the alternatives for action. 

2. **A good conceptual model** — consistency in the presentation of operations and results, with a coherent, consistent system image. 

3. **Good mappings** — determinable relationships between actions and results, between controls and their effects, and between system state and what is visible. 

Human-Centered Design — Best Practices Report 

Page 9 of 25 

4. **Feedback** — full and continuous feedback about the results of actions. 

## **9. Krippendorff's Semantic Turn: Designing for Meaning** 

Klaus Krippendorff's _The Semantic Turn: A New Foundation for Design_ (2006) supplies HCD's theoretical depth: a paradigm shift in the design of artifacts "from an emphasis on how artifacts ought to function to what they mean to those affected by them" [8]. Krippendorff distinguishes **technology-centered design** — which addresses artifacts in terms ordinary users may not understand and applies criteria users do not care about — from **human-centered design** , which attends to the meanings users bring to artifacts; for ordinary users, "the makeup and technical functioning of artifacts is mere background of what really matters to them" [8]. 

- **The core axiom.** "Humans do not see and act on the physical qualities of things, but on what they mean to them." Meanings are always someone's construction, dependent on context and culture; the same artifact may invoke different meanings at different times, in different contexts of use, and for different people [8]. 

- **Interfaces as anticipated usabilities.** Users experience artifacts as affordances — the interactions they enable or prohibit; scissors and coffee cups are interfaces just as computers are [8]. 

- **Three stages of use.** Every artifact must be designed to afford initial recognition, intermediate exploration, and ideally unproblematic reliance — the state in which the artifact is taken for granted while the user looks through it to what is to be accomplished [8]. 

- **Meaning in language.** "The fate of all artifacts is decided in language": designers must attend to the names, narratives, and adjectives that categorize artifacts (is it a fast car? a clumsy phone?), design narratable interfaces, and can quantify meaning with semantic differential scales and free-association studies [8]. 

- **Ecology and life cycle.** Species of artifacts compete, cooperate, and parasitize (spam thrives in the email ecosystem); artifacts move through stakeholder networks across their life cycle, and "design never ends" — each generation learns from unintended uses and social consequences [8]. 

This is the theory behind [4]'s observation that ignoring user-assigned meanings produces unused features and abandoned flows. For software teams: naming, error messages, and the stories users tell about a product are design surfaces, not afterthoughts [8]. 

## **10. Co-Creation: From Designing for Users to Designing With Them** 

Sanders and Stappers (2008) charted the participatory shift that completes HCD practice: "Designers have been moving increasingly closer to the future users of what they design," and 

Human-Centered Design — Best Practices Report 

Page 10 of 25 

co-designing with users has become the next new thing in the changing landscape of design research [9]. 

- **Co-creation vs. co-design.** Co-creation is any act of collective creativity; co-design is collective creativity applied to the design process proper [9]. 

- **Two historical paths.** The evolution from user-centred design to co-design is "not new at all, having taken distinctly different paths in the US and in Europe" [9]. 

- **Four levels of creativity.** Doing, adapting, making, and creating — varying in the amount of expertise and interest needed. Everyone does and adapts; fewer make; fewer still create. This calibrates how deeply users can participate: making-level toolkits and collages include everyone, while creating-level co-design sessions suit experienced participants [9]. 

Practice tie-ins: the Field Guide's Co-Creation Session convenes community members to design alongside the team — "You're not just hearing their voices, you're empowering them to join the team... Make sure that you're treating your co-creators as designers, not as interview subjects" [6]. The 18F design studio serves the same function in the Discover phase [2]. And the storymapping workshop in the companion report is co-design in this sense: a story map built with users present is participatory design, not merely research on users [9]. 

## **11. Method Deep-Dives** 

### **11.1 Contextual inquiry and ethnographic methods** 

Ethnographic research tries to understand how people live their lives. Unlike traditional researchers asking specific, practical questions, ethnographers may visit homes or offices to observe and listen in a non-directed way. While this observational method may appear inefficient, it enlightens the team about the context in which customers see their own environment [1][3]. Related instruments include contextual inquiry (observing work as it happens), quick-draw studies where a participant shows researchers their physical space and collections to understand their reality from their point of view, and shadowing, where the researcher follows the participant through their activities to see physical context and interactions [1][3]. 

### **11.2 Personas and journey mapping** 

Personas and archetypes consolidate research into representative users; journey mapping then visualizes the end-to-end experience, exposing the pain points — real or perceived problems customers experience within a system — where design effort should concentrate [1][2][3]. Journey mapping commonly captures the persona's goals, the scenario the map addresses, the high-level journey phases (the backbone), the actions taken within each phase, the emotional ups and downs as the user moves toward their goal, and what the persona is thinking at specific steps — the latter two being what generates empathy and drives design insight [1][2][3]. These artifacts connect directly to story mapping (Section 18), and Section 17 shows how an AI agent can author them directly from research notes via the draw.io MCP server; Sections 18 and 19 extend the agentic loop to UI prototyping, design-system creation, and API-contract documentation. 

Human-Centered Design — Best Practices Report 

Page 11 of 25 

### **11.3 Ideation disciplines** 

Two behavioral rules keep ideation productive [1][3]: 

- **Defer judgment ("Yes, And…").** The logical opposition to "No, But…," this reply format sets up acceptance and integration, allowing expansive conversation instead of negating opinions and options. 

- **Accept all ideas.** To forward innovative thinking, the group must accept and consider all ideas as possible solutions. 

Bias is treated as inherent and universal: the inherency of internal bias is accepted, and teams correct for it through awareness and acknowledgment rather than pretending neutrality [1][3]. 

## **12. Running Usability Testing Well** 

Usability testing means observing users as they attempt to use a product or service while thinking out loud, to understand how intuitive the design is and how adaptable it is to meeting user needs [5]. The five-step procedure [5]: 

1. **Pick what you'll test.** A sketch, a prototype, or even a "competitor's product" that might help users accomplish their goals — fidelity is not the point, learnability is. 

2. **Plan the test.** Align the team on the scenarios the test will focus on, which users should participate and how you'll recruit them, and which team members will moderate and observe. Prepare a usability test script. 

3. **Recruit users and inform their consent.** Provide a sign-up path; pass along an agreement explaining what participation entails; clarify logistics such as screen sharing and how links or files will be shared. 

4. **Run the tests.** Moderators verbally confirm recording permission, ask participants to think out loud, and guide the session. Observers contribute to a rolling issues log and relay insession questions to the moderator, refraining from interrupting from the participant's point of view. Hold a post-interview debrief after each test. 

5. **Discuss the results.** Schedule a collaborative synthesis meeting to discuss observed issues and the questions the tests raise about user needs; conclude by determining how the team will use what it learned in service of future design decisions [5]. 

**Scale note.** In the U.S. federal context, a given usability test should involve nine or fewer users, and direct observation and non-standardized conversation are explicitly exempt from the Paperwork Reduction Act — usability testing is essentially a test of knowledge or aptitude, which the PRA excludes [5]. The practical takeaway for any team: small, repeated, well-scripted tests beat occasional large ones. 

## **13. Where HCD Pays Off — and Where It Doesn't** 

HCD pays off where the cost of the wrong solution is high and the user's actual behavior diverges from the firm's assumed behavior: healthcare, public services, financial onboarding, and B2B 

Human-Centered Design — Best Practices Report 

Page 12 of 25 

enterprise software all exhibit this gap [4]. The theoretical grounding is Krippendorff's _The Semantic Turn_ : products carry meanings the firm did not put there, and ignoring those meanings is what produces unused features and abandoned flows [4]. 

HCD pays off less where the user is sophisticated, the use case is narrow, and the cost of iterating on the wrong artifact is low — some commodity tooling falls in this category [4]. The right diagnostic is: 

```
cost of the wrong answer × probability that internal opinion is wrong about user behavior
```

When that product is high, the discipline earns its place on the project plan [4]. 

## **14. Research Fundamentals: Recruiting, Privacy, Compensation, Bias** 

The 18F Fundamentals group — compensation, privacy, and recruiting — should be reviewed before any recruiting starts, because these protocols combined with industry best practices lay the groundwork for successful research no matter what you are testing [2]. Practical guidance from the usability-testing workflow reinforces this: recruiting plans, participant agreements, and consent clarification are steps two and three of every test, not afterthoughts [5]. 

Two further disciplines matter: 

- **Accessibility.** Defined as the extent to which content is available, understandable, and usable by all audiences, regardless of sensory, physical, cognitive, intellectual, or situational disabilities or impairments — a design constraint, not a feature [1][3]. 

- **Bias acknowledgment.** Every human carries bias; the HCD posture is to accept its inherency and correct through awareness and acknowledgment — in recruiting (who is missing from the sample), in moderation (leading questions), and in synthesis (confirming what the firm already believes) [1][3]. 

## **15. Governance: Telling Real HCD from HCD Theater** 

Because "HCD" is easy to claim and hard to audit, the ISO principles convert naturally into five diagnostic questions that surface real discipline [4]: 

1. Which of the six ISO 9241-210 principles can our current digital projects satisfy **with named deliverables, not aspirations** ? 

2. How many hours of **direct user observation** precede our average product brief — and is that number trending up or down? 

3. Where in our process does a user actually **touch the work before launch** , and how many times? 

4. What proportion of post-launch findings come from **telemetry versus active re-research** , and is the balance right? 

Human-Centered Design — Best Practices Report 

Page 13 of 25 

5. When a vendor proposes HCD work, which of the six principles does the statement of work make **falsifiable rather than rhetorical** ? [4] 

Engagement depth is the leading indicator to watch: projects satisfying the standard sustain high user engagement across all phases, while projects that do not concentrate user contact in research and skip it through build and launch [4]. 

## **16. Quick-Reference Checklist** 

### **Before research (Fundamentals)** 

- Recruiting plan defined; participants match the actual user population, not whoever is convenient [2] 

- Privacy reviewed; participant agreement prepared; consent process clarified [2][5] 

- 

- Compensation policy settled [2] 

- 

- ISO 9241-210 six principles mapped to named deliverables for this project [4] 

- 

- Diagnostic run: cost of wrong answer × probability internal opinion is wrong — confirm HCD earns its place [4] 

### **Discovery** 

- Contextual interviews and observation scheduled — not survey-only research [4] 

- Ethnographic methods considered (site visits, shadowing) where behavior context matters [1] [3] 

- Interviews run in users' homes/workplaces with ≤3 researchers, exact quotes recorded [6] 

- Extremes and Mainstreams applied — extreme as well as mainstream users recruited [6] 

- Five Whys used to reach root causes; HMW questions frame inquiry with room to explore [1] [3] 

- Outputs: user segments, jobs-to-be-done, pain points [4] 

- 

### **Definition** 

- Synthesis workshops held (affinity mapping, coding qualitative data) [2] 

- 

- Problem brief written from the user's position — check it is not the firm's capacity in disguise [4] 

- Personas, journey maps, mental models, service blueprints produced as needed [2] 

- Design hypotheses stated; success metrics defined [2] 

- 

- Insight statements distilled to three to five, then reframed as How-Might-We questions [6] 

### **Build** 

- Low-fidelity prototypes first; no commitment to a single high-cost build [4] 

- 

- Testable artifacts at each stage [4] 

- 

- Design pattern library, wireframes, prototypes in place [2] 

Human-Centered Design — Best Practices Report 

Page 14 of 25 

- Brainstorm rules posted — defer judgment, wild ideas, build on others, go for quantity [6] 

- Scrappy prototypes (storyboards, role plays) used to think concepts through [6] 

### **Validate** 

- Usability tests scripted; moderators and observers assigned; rolling issues log kept [5] 

- Participants think aloud; observers do not interrupt; debrief after each test [5] 

- Collaborative synthesis meeting converts findings into future design decisions [5] 

- 

- Tests designed to disconfirm, not to confirm [4] 

- 

- Nine or fewer users per test; repeat tests across iterations [5] 

### **Operate** 

- Telemetry and support data monitored against success metrics [4] 

- 

- Periodic re-research scheduled — launch is not the end of the design relationship [4] 

- 

- Effectiveness measured against initial and intended aims; solutions tweaked as needs change [1][3] 

- Live prototype and pilot run in real conditions before scaling; iterate less during the pilot [6] 

- Findings feed the next discovery cycle [1][3][4] 

### **Agentic authoring (draw.io MCP)** 

- One artifact per agent call; name the tool explicitly — open_drawio_mermaid for flows, open_drawio_xml for journey maps and personas, open_drawio_csv for stakeholder and IA maps [10] 

- Keep a multi-page .drawio workbook as the source of truth; edit surgically with list_pages / get_page / set_page [10] 

- Delegate layout to the server — postLayout elk for placement and edge routing, routing libavoid for connector fixes on hand-placed layouts [10] 

- Scope the drawio MCP to a design-synthesis agent via per-agent enabling to protect the context budget [12] 

- Export PNG/SVG/PDF with diagram data embedded so exports remain editable in draw.io [10] 

### **Agentic prototyping & design systems (OpenDesign)** 

- Prototype through the installed coding agent (OpenCode is a supported connector); local/ BYOK use requires no OpenDesign account [13] 

- Create the design system deliberately: built-in library, a live website, a GitHub repo, or a Figma import — then let tokens shape every generated artifact [13] 

- Wire the OpenDesign MCP server (remote https://opendesign.cc/mcp/http or local stdio) so agents pull grounded tokens instead of inventing them [15] 

- Use get_director_protocol, recommend_references, and get_critique_rubric as the designreview gate [15] 

Human-Centered Design — Best Practices Report 

Page 15 of 25 

### **API contracts (OpenAPI-first)** 

- openapi.yaml authored contract-first by the agent; versioned in Git [16] 

- 

- Redocly CLI lint + bundle in the agent inner loop and CI [16] 

- 

- Prism mocks serve usability tests and prototype wiring before the backend exists [17] 

- 

- Redoc static HTML for humans; Scalar-generated MCP server for agents, with per-endpoint execution policy [16][18] 

- openapi-mcp-server exposes the project's own API to OpenCode during integration [19] 

## **17. Agentic HCD Authoring: Producing Artifacts with draw.io via MCP** 

The practices in Sections 4–16 produce and consume visual artifacts at every phase — journey maps, personas, service blueprints, flows, affinity clusters — and producing them well is a standing tax on the team. The Model Context Protocol (MCP) changes the economics: an MCP server exposes a tool surface that an AI agent can call, and OpenCode supports both local and remote MCP servers, whose tools become available to the model alongside its built-in tools [12]. draw.io is the strongest agent-facing option in the open-source HCD toolchain for three reasons: its native format is plain mxGraph XML that a model can author directly; its server auto-repairs common agent mistakes (edges re-homed to the nearest common ancestor, missing edge geometry synthesized, containers grown to fit children); and its architecture keeps diagram data on-machine — content is compressed and carried in a URL fragment opened in the local browser editor, so the diagram itself never leaves the machine [10]. 

### **17.1 The four integration approaches** 

The official draw.io MCP server (JGraph) ships four integration approaches [10]: 

|**Approach**|**What it is**|**Fit for this workflow**|
|---|---|---|
|MCP App<br>Server|Hosted endpoint (mcp.draw.io/mcp) rendering<br>diagrams inline in chat via the MCP Apps protocol;<br>exposes the create_diagram tool with an<br>interactive viewer — "Open in draw.io", copy,<br>fullscreen [10][11]|Targets MCP Apps-capable hosts<br>(Claude.ai, VS Code, Cursor); not the<br>path for OpenCode, whose MCP<br>integration is tool-oriented [11][12]|
|MCP Tool<br>Server|stdio server (npx @drawio/mcp) that opens<br>generated diagrams in the full draw.io editor in a<br>browser tab [10]|The OpenCode integration path —<br>documented in the official README<br>with a ready opencode.json snippet<br>[10][12]|
|AI assistant<br>plugins|Plugins for Claude Code, Codex CLI, and Copilot<br>CLI generating native .drawio files with optional<br>PNG/SVG/PDF export [10]|Not required for OpenCode, which<br>loads the drawio skill natively — the<br>same .drawio file generation and<br>export capability [10]|
|Project<br>instructions|Zero-install: the model generates an embedded<br>diagram URL from project instructions [10]|Fallback where no MCP client is<br>available; weakest iteration loop|



Human-Centered Design — Best Practices Report 

Page 16 of 25 

Configuration in OpenCode is a local stdio server under the mcp key [10][12]: 

```
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "drawio": {
      "type": "local",
      "command": ["npx", "-y", "@drawio/mcp"],
      "enabled": true
    }
  }
}
```

Teams self-hosting draw.io (a natural companion container in a Docker stack) point the server at their instance with DRAWIO_BASE_URL instead of the default app.diagrams.net [10]. At retrieval time the npm package (@drawio/mcp 1.6.3) was actively maintained, having been published days before. 

### **17.2 Tool surface mapped to HCD artifacts** 

The tool server exposes five generation and inspection tools [10]: 

|**Tool**|**Mechanics**|**HCD artifacts**|
|---|---|---|
|open_drawio_mermaid|Mermaid.js converted to an editable draw.io<br>diagram; postLayout "elk" applies the<br>layered ELK layout to flowcharts [10]|User and task flows, decision<br>trees, service steps — the most<br>reliable format for model-<br>authored structure|
|open_drawio_xml|Native mxGraph XML; the server normalizes<br>edges, synthesizes missing geometry, and<br>grows containers to fit; postLayout "elk"<br>places vertices and routes edges, "libavoid"<br>reroutes connectors around shapes on a<br>hand-placed layout [10]|Journey maps (swimlanes),<br>persona cards, empathy maps,<br>story maps, HMW boards,<br>affinity clusters, wireframe<br>roughs from the mockup shape<br>libraries|
|open_drawio_csv|Tabular data converted to a diagram [10]|Stakeholder maps, information-<br>architecture trees, service-<br>blueprint rows generated<br>directly from research-summary<br>tables|
|search_shapes|Searches ~10,000 library shapes (BPMN,<br>AWS, Cisco, …) plus an icon service [10]|Reserved for branded or<br>pictorial needs; standard flows<br>and swimlanes do not require it|
|list_pages / get_page /<br>set_page|Page-level access to a local multi-<br>page .drawio file, addressed by zero-based<br>index, name, or id [10]|The HCD workbook: one file,<br>one page per artifact, edited<br>surgically without loading the<br>whole file|



Human-Centered Design — Best Practices Report 

Page 17 of 25 

### **17.3 The agentic workflow across the four phases** 

The pattern that works is one agent, one artifact, one tool call — the official examples name the tool explicitly in the prompt, and a standing AGENTS.md instruction ("Always use the draw.io MCP tools to create diagrams") keeps the agent from falling back to ASCII sketches [10]. Delegate layout to the server rather than asking the model to place boxes: ELK postLayout removes the classic agent-drawing failure of overlapping boxes and crossing connectors, and libavoid fixes routing on layouts a human placed [10]. Mapped to the phases of Sections 4–6: 

1. **Discover.** Interview synthesis lands as a table; open_drawio_csv turns it into affinity clusters and stakeholder maps the team can rearrange live in the editor. 

2. **Define.** Personas and empathy maps are authored as XML onto workbook pages; the journey map is built as a swimlane structure whose phases, actions, emotions, and thoughts follow the capture list in Section 11. 

3. **Ideate and build.** Flow alternatives regenerate cheaply as Mermaid variants for side-by-side comparison; wireframe roughs use the mockup shape libraries; the consolidated screen-flow diagram hands off to the prototype toolchain — Penpot exposes an official MCP server, while Quant-UX exposed none at retrieval time, so flow-level artifacts still reach it by human export. 

4. **Validate and operate.** The prototype-under-test flow is documented as its own workbook page; post-test findings (Section 12) are annotated back onto the journey map, keeping the workbook the living record the operate phase monitors against success metrics. 

Iteration is cheap because each generation returns a URL: generate → open in the editor → annotate or give verbal feedback → regenerate, or persist the change with set_page. Final exports (PNG/SVG/PDF via the natively loaded drawio skill, or draw.io Desktop, which also adds automatic layout) embed the diagram data, so they remain editable in draw.io [10]. 

### **17.4 Operational caveats** 

- **Context budget.** The open_drawio_xml tool description embeds the full XML generation reference — a large standing token cost per session [10]. OpenCode's answer is configuration, not tolerance: disable the server globally with a glob pattern (mcp_drawio*) and enable it per agent, so the design-synthesis agent carries it and the rest of the fleet does not [12]. 

- **XML well-formedness.** Agent-authored XML must avoid double hyphens in comments, escape &/</> in attribute values, and keep root cells 0 and 1; in practice the server's normalization absorbs most violations [10][11], and Mermaid sidesteps the format entirely. 

- **No inline rendering in OpenCode.** The MCP Apps inline viewer is an App-Server feature for specific hosts; with the tool server the diagram opens in a browser tab [10][11]. 

- **Data locality.** Diagram content travels in the URL fragment; with DRAWIO_BASE_URL pointed at a self-hosted instance, generation and viewing stay entirely on-network [10]. 

### **17.5 Position in the stack** 

draw.io MCP is the agent-authorable diagram layer of the HCD pipeline: it sits upstream of design and prototyping (Penpot) and unmoderated testing (Quant-UX), and it feeds the delivery bridge directly — a draw.io journey map's phases and actions are the raw material of the story-map backbone (Section 18). The combination gives a small team a full agentic loop: research notes in, governed by the fundamentals of Section 14; governed artifacts out; humans spend their hours 

Human-Centered Design — Best Practices Report 

Page 18 of 25 

judging the artifacts rather than drawing them. Sections 18 and 19 extend this agentic layer downstream — real prototypes and design systems (OpenDesign), and the API contract that binds the system together (OpenAPI-first tooling). 

## **18. OpenDesign: Agentic UI Prototyping and Design-System Creation** 

OpenDesign is an open-source (Apache-2.0) "design agent workspace" — a local-first desktop design studio that generates multi-page web prototypes (sites, app UI, dashboards, slides) through the coding agent you already run; it lists OpenCode among its supported agents [13][14]. It covers the two steps draw.io (Section 17) cannot reach: turning a governed flow into a real, clickable prototype, and creating a brand-grade design system that every generated artifact obeys [13]. 

### **18.1 What it is and how it runs** 

- **Open source and local-first.** Apache-2.0 licensed, 100.2K+ GitHub stars, 436 contributors, 458+ plugins; a downloadable desktop app that runs against your installed coding agent (Claude Code, Codex, OpenCode, Gemini CLI, Cursor, Copilot, and more — 21 agents listed), with optional hosted models (OpenDesign Cloud) or BYOK API keys; local-agent use requires no OpenDesign account [13][14]. 

- **What it generates.** Multi-page web prototypes, dashboards, slides, graphics, and HTML video from prompts; post-generation editing (move/resize elements, text, color, spacing, alignment) without regenerating [13]. 

- **Team layer.** Publish prototypes as share links, work in a shared team workspace, and let teammates comment directly on the design; comments are folded into one revision task for the agent; a Skills Community extends the tool for research, content, design, and delivery work [13]. 

- **Independent corroboration.** Better Stack's guide characterizes Open Design as "local, model-agnostic UI prototyping" built on a library of brand-grade design systems and a skillbased architecture, connecting to any installed agent — OpenCode included [14]. 

### **18.2 Design-system creation** 

- **Three paths to a system.** Choose from 150+ built-in open-source design systems; or create one from a live website; or import from a GitHub repo or a Figma file. Colors, type, spacing, and components then shape every prototype, page, and deck the agent makes [13]. 

- **Why this matters for HCD.** A named design system is the "named deliverable, not aspiration" that the governance diagnostics of Section 15 ask for: visual consistency stops being a matter of review opinion and becomes a checkable artifact; multi-brand work is handled by maintaining several systems side by side [13][15]. 

- **Grounding beyond memory.** The OpenDesign MCP server exposes 1,400+ curated, grounded design systems, so an agent pulls a reference's actual tokens (color, type scale, spacing, layout, motion) and builds from those — "not from memory" [15]. 

Human-Centered Design — Best Practices Report 

Page 19 of 25 

### **18.3 The OpenDesign MCP server and OpenCode wiring** 

The MCP documentation describes two deployments [15]: a remote Streamable HTTP endpoint ( <mark>`https://opendesign.cc/mcp/http`</mark> — no install, stateless, read-only, serving the same public catalog as the static site) and a local stdio server (a single zero-dependency <mark>`.mjs`</mark> file, Node ≥ 18). Seven tools are exposed: <mark>`search_designs`</mark> , <mark>`get_design_system` ,</mark> <mark>`fetch_design_spec_markdown` ,</mark> <mark>`list_designs` ,</mark> <mark>`get_director_protocol`</mark> , <mark>`recommend_references`</mark> , <mark>`get_critique_rubric`</mark> [15]. The documented rationale for MCP over "just paste a link": many agent runtimes block or sandbox raw web fetches (URL allowlists, browser CORS), while an MCP tool is connected by the user and runs its network calls from the local MCP process — no CORS, no URL policy [15]. OpenCode's remote-server support <mark>(</mark> <mark>`type: "remote"` ,</mark> URL, automatic OAuth handling when required) matches this endpoint pattern [12]: 

```
{
  "mcp": {
    "opendesign": {
      "type": "remote",
      "url": "https://opendesign.cc/mcp/http",
      "enabled": true
    }
  }
}
```

Three tools carry explicit design-governance weight [15]: **get_director_protocol** — the designdirector protocol (diagnose → recommend → decompose); **recommend_references** — one primary reference plus two alternates from different aesthetic families (safe/bold/unexpected, "enforced in code, not left to chance"); and **get_critique_rubric** — a five-dimension scorecard for reviewing a design. Together they give the agent a reviewable design opinion rather than a bare generation [15]. 

### **18.4 Fit in the pipeline** 

OpenDesign slots between the draw.io diagram layer (Section 17) and high-fidelity tooling: draw.io journeys and flows define structure; OpenDesign turns them into real, styled, clickable prototypes bound to a chosen design system; Penpot remains the pixel-precise design-andhandoff environment; Quant-UX still owns unmoderated testing of what OpenDesign produces. Because OpenDesign is desktop-local and Apache-2.0, it suits a privacy-conscious, self-hosted stack; the only outbound call in the MCP path is the read-only catalog lookup [13][14][15]. 

## **19. Agentic API-Contract Documentation (OpenAPIFirst Tooling)** 

For projects that expose API endpoints, prescribe the contract itself as an agentic artifact: the agent authors and maintains an OpenAPI specification as the source of truth, machines validate it continuously, and both humans and AI tools consume what is generated from it — rendered references, mock servers, and MCP servers. The recommended open-source pipeline, all selfhostable: 

Human-Centered Design — Best Practices Report 

Page 20 of 25 

|**Layer**|**Tool**|**Role in the pipeline**|**Agentic / MCP capability**|
|---|---|---|---|
|Spec authoring<br>& governance|**Redocly CLI**<br>(open<br>source) [16]|Lint — including OpenAPI, AsyncAPI,<br>Arazzo, and Overlay rule sets — plus<br>bundling of multi-file specs, stats,<br>and preview; the contract's CI gate|The agent edits the spec and<br>runs lint/bundle in its inner<br>loop; spec-first development<br>becomes an auditable, named<br>deliverable (Section 15)|
|Reference<br>documentation|**Redoc**(open<br>source) [16]|Three-panel, responsive reference<br>docs generated from OpenAPI<br>3.1/3.0/Swagger 2.0; static HTML via<br>the CLI, trivially self-hosted behind<br>Nginx|Docs regenerate<br>automatically from every<br>agent-committed spec change|
|Mock server|**Prism**(open<br>source,<br>Stoplight)<br>[17]|HTTP mock server generated from<br>the OpenAPI contract — realistic<br>responses before the backend exists|Prototype screens from<br>Sections 17–18 bind against<br>Prism mocks, so usability tests<br>(Section 12) run against the<br>real contract rather than<br>hand-stubbed data|
|Docs UI + MCP<br>generation|**Scalar**<br>(open-source<br>core) [18]|Modern API references; its MCP<br>Server Generator builds an MCP<br>server from the OpenAPI spec with a<br>small fixed tool set and just-in-time<br>fetching of operation details|Per-endpoint policy decides<br>whether an agent tool may<br>only search the API<br>description or execute real,<br>authenticated requests —<br>agent-facing API exposure<br>with control|
|Agent-side API<br>consumption|**openapi-**<br>**mcp-server**<br>(open<br>source) [19]|Dockerized MCP server that reads a<br>swagger.json/openapi.yaml and<br>dynamically generates MCP tools<br>from it; two operation modes (low-<br>level automatic, FastMCP predefined)<br>and flexible auth (bearer tokens, API<br>keys, custom headers)|Gives OpenCode the project's<br>own API endpoints as callable<br>tools during development and<br>testing — the contract<br>becomes the agent's interface|



### **19.1 Prescribed workflow** 

1. **Author the contract first.** The agent drafts openapi.yaml from the user stories and flows (Sections 17–18 artifacts) before implementation code exists. 

2. **Gate continuously.** Redocly CLI lint and bundle run in the agent's inner loop and in CI; the spec is versioned in Git like any other source file [16]. 

3. **Prototype against the contract.** Prism serves contract-accurate mocks; UI prototypes and usability-test scenarios (Sections 12, 17, 18) bind to mock data so research happens before backend build [17]. 

4. **Publish dual-audience documentation.** Redoc static HTML for humans (self-hosted) and a Scalar-generated MCP server for agents, with per-endpoint execution policy [16][18]. 

5. **Close the loop internally.** Point openapi-mcp-server at the bundled spec so OpenCode can exercise the API as tools during integration work [19]. 

Human-Centered Design — Best Practices Report 

Page 21 of 25 

### **19.2 Caveats** 

- **Context budget.** API-as-MCP tools multiply tool definitions quickly; scope them per agent (OpenCode per-agent enabling, glob-based disabling) exactly as prescribed for draw.io in Section 17 [12]. 

- **Licensing drift.** Scalar's docs UI is open source, while parts of its product surface — including the hosted MCP generator — sit behind commercial offerings; verify current licensing at adoption time, and check Prism's maintenance cadence before standardizing on it [18]. 

- **Linting is not truth.** Contract linting enforces hygiene, not semantic correctness; keep the Section 12 discipline — test what the contract claims users can do, against both mock and real backends. 

## **20. Bridging to Story Mapping (Companion Report)** 

HCD and agile delivery are complementary halves of one pipeline: journey mapping is the designthinking technique that builds understanding of real and ideal users, while user story mapping is the agile technique that drives the big-picture view for delivery teams and enables milestone planning. Used conjointly they bridge discovery to delivery, helping product teams realize user value through fast, responsive delivery (Industrial Logic, companion source [13] in the storymapping report). 

The vocabulary aligns almost one-to-one (companion source [13]): 

|**HCD / journey mapping**|**Story mapping (Volume I of this series)**|
|---|---|
|Persona / user picture; persona goals and scenario|Personas and significant-objective framing (Step 1)|
|Journey phases|Backbone activities (Step 2)|
|Narrative, actions|Activities and steps (Step 3)|
|Emotional experience and thoughts|Pain-point annotations when walking the map (Step 5)|
|Details / tasks|User stories under each step (Step 3)|
|Increment; prioritize|Release slicing; vertical prioritization (Steps 4 and 6)|



The operational model connecting the two is **dual-track development** : discovery runs ahead of delivery in a continuous loop, and validated insight flows into the delivery backlog (companion source [13]). Note also that user stories appear in the **Decide** phase of the 18F methods library — the formal handoff point where research artifacts become delivery artifacts [2]. For the full story-mapping practice — including its Section 14, which formalizes each atomic user story as an OpenSpec change proposal (proposal, delta specs, design, tasks) for spec-driven implementation with AI coding assistants — see the companion report, _Story Mapping for Epics: Best Practices_ . 

Human-Centered Design — Best Practices Report 

Page 22 of 25 

## **21. Source Register** 

|**ID**<br>1|**Source**<br>digital.gov — Human-centered<br>design guide series|**Contribution**<br>Series structure (concept + operations guides per phase),<br>additional resources, glossary of HCD terms|
|---|---|---|
|2|guides.18f.org — Methods<br>collection|Discover/Decide/Make/Validate/Fundamentals method groups and<br>full method lists|
|3|digital.gov — Introduction to<br>human-centered design|HCD definition, four phases (discovery, design, delivery,<br>measurement), cyclical nature, glossary (CX, touchpoints, front/<br>back stage, five whys, HMW, ethnographic methods, bias,<br>accessibility, iteration principle)|
|4|leesammartino.com — Human-<br>Centered Design and the ISO<br>9241-210 Standard|HCD history (Norman, IDEO), six ISO principles, phase working<br>table with common failures, where HCD pays off, five governance<br>diagnostics, engagement-depth indicator|
|5|guides.18f.org — Usability<br>testing method|Five-step usability testing procedure, moderation/observer roles,<br>synthesis meeting, scale and PRA notes|
|6|IDEO.org — The Field Guide to<br>Human-Centered Design, 1st<br>ed. 2015 (CC BY-NC-SA 3.0; full<br>text via public mirror)|Three looping phases, seven mindsets, desirability–feasibility–<br>viability lens, 57-method toolkit highlights (challenge framing,<br>interview protocol, extremes and mainstreams, immersion,<br>brainstorm rules, HMW, design principles, prototyping, live<br>prototype/pilot, Ways to Grow, M&E), case studies (Vroom, Asili,<br>Clean Team)|
|7|Wikipedia — The Design of<br>Everyday Things (D. Norman,<br>1988/2013)|Premise and reception, affordances and signifiers, user-centered<br>design, seven stages of action, gulfs of execution and evaluation,<br>four principles of good design|
|8|Wikipedia — The Semantic Turn<br>(K. Krippendorff, 2006)|Technology-centered vs. human-centered design, core axiom of<br>meaning, interfaces as affordances, three stages of use<br>(recognition, exploration, reliance), meaning in language, ecology<br>and life cycle of artifacts, science for design|
|9|Sanders & Stappers, "Co-<br>creation and the new<br>landscapes of design,"<br>CoDesign 4(1), 2008 (abstract<br>and excerpts via publisher<br>search results)|Co-creation vs. co-design definitions, distinct US/Europe historical<br>paths, four levels of creativity (doing, adapting, making, creating)|
|10|drawio.com — "draw.io MCP<br>server" documentation; jgraph/<br>drawio-mcp mcp-tool-server<br>README (GitHub); npm<br>package @drawio/mcp (version<br>1.6.3 observed at retrieval<br>time)|Four integration approaches (MCP App Server, MCP Tool Server,<br>assistant plugins, project instructions); OpenCode config snippet;<br>tools open_drawio_xml / open_drawio_csv /<br>open_drawio_mermaid / search_shapes / list_pages / get_page /<br>set_page; DRAWIO_BASE_URL for self-hosted instances; pako +<br>URL-fragment architecture; XML normalization; ELK postLayout<br>and libavoid routing; natively loaded drawio skill with PNG/SVG/<br>PDF export embedding diagram data|



Human-Centered Design — Best Practices Report 

Page 23 of 25 

|**ID**<br>11|**Source**<br>deepwiki.com — jgraph/drawio-<br>mcp, "The create_diagram Tool"<br>(indexed 7 April 2026; retrieved<br>9 October 2026)|**Contribution**<br>MCP Apps protocol details: create_diagram registration, client-side<br>rendering pipeline, sandbox constraints and workarounds; scope<br>limited to MCP Apps-capable hosts (Claude.ai, VS Code, Cursor)|
|---|---|---|
|12|opencode.ai — "MCP servers"<br>documentation|OpenCode local/remote MCP configuration (mcp key, type local/<br>remote, command/environment/headers), tool naming and glob-<br>based disabling, per-agent enabling, automatic OAuth for remote<br>servers, mcp auth/list/debug commands, context-budget guidance|
|13|open-design.ai — OpenDesign<br>product site (Powerformer, Inc.;<br>Apache-2.0)|Product scope: open-source design agent workspace, 100.2K+<br>GitHub stars, 436 contributors, 458+ plugins, 152+ design<br>systems, 21 supported coding agents (OpenCode included), local<br>CLI / BYOK / hosted connection modes, design-system creation<br>(built-in library, website, GitHub repo, Figma import), editing<br>without regeneration, skills community, team collaboration and<br>share links|
|14|betterstack.com — "Open<br>Design: Local, Model-Agnostic<br>UI Prototyping" (community<br>guide, 17 May 2026)|Independent characterization: open-source, local-first prototyping;<br>connects to any installed AI agent (Claude Code, Codex,<br>OpenCode, Gemini CLI); multi-page web prototypes from 72<br>brand-grade design systems; skill-based architecture|
|15|opendesign.cc/mcp —<br>OpenDesign MCP server<br>documentation; source at<br>github.com/qiuyiwu1989-star/<br>opendesign|MCP catalog of 1,400+ curated grounded design systems; remote<br>Streamable HTTP endpoint and local stdio server (Node ≥ 18, zero<br>dependencies); seven tools (search_designs, get_design_system,<br>fetch_design_spec_markdown, list_designs, get_director_protocol,<br>recommend_references, get_critique_rubric); stateless and read-<br>only; MCP-vs-fetch rationale (CORS, URL allowlists); token<br>grounding "not from memory"; director protocol, reference<br>recommendation, five-dimension critique rubric|
|16|github.com/Redocly/redoc —<br>Redoc README (incl. Redocly<br>CLI usage); redocly.com<br>documentation|OpenAPI/Swagger-generated reference documentation (three-<br>panel responsive layout; OpenAPI 3.1/3.0/Swagger 2.0); Redocly<br>CLI for linting (OpenAPI, AsyncAPI, Arazzo, Overlay), bundling,<br>stats, preview; static-HTML output for self-hosting; specification<br>extensions|
|17|github.com/stoplightio/prism —<br>Prism (Stoplight)|OpenAPI-to-mock-server generation for contract-accurate HTTP<br>mocking ahead of backend implementation|
|18|scalar.com — Scalar<br>documentation and MCP Server<br>Generator product page;<br>github.com/scalar/scalar<br>(documentation/guides/agent/<br>mcp.md)|Open-source API documentation; MCP server generated from an<br>OpenAPI spec with a small fixed tool set and just-in-time operation<br>fetching; per-endpoint policy distinguishing description-only<br>search from real authenticated request execution|
|19|github.com/robotanica/openapi-<br>mcp-server|Dockerized MCP server reading swagger.json/openapi.yaml and<br>dynamically generating MCP tools from the spec; low-level<br>automatic and FastMCP predefined operation modes; bearer/API-<br>key/custom-header authentication|



Human-Centered Design — Best Practices Report 

Page 24 of 25 

**Retrieval notes (supplementary round, 9 October 2026).** The five primary sources [1]–[5] were retrieved 8 October 2026. Of the supplementary works cited in [4], four yielded retrievable content: the IDEO Field Guide was pulled as full preview text from a public mirror after designkit.org (404/403) and its archive mirror returned nothing; Norman and Krippendorff were reconstructed from their full Wikipedia articles after commercial mirrors (WikiWand) blocked access; Sanders & Stappers yielded the abstract and key excerpts via publisher search results after the full-text page served a Cloudflare wall (source [9] is therefore cited only for its abstractlevel claims). Unretrievable at compile time: iso.org/standard/77520 (bot-verification wall) — ISO 9241-210's six principles are cited from [4]'s analysis of the standard, not the standard text itself; and a testing-lab vendor page on ISO 9241-210 returned no substantive content. The Digital.gov series covers the discovery and design phases in depth, with delivery and measurement "may be covered at a later date" [1] — this report supplements those gaps with [4]'s operate-phase guidance and the Field Guide's Implementation-phase methods [6]. Dual-track development and the journey-mapping-to-story-mapping vocabulary alignment referenced in Section 20 come from Industrial Logic, "Journey Mapping to User Story Mapping" (Chang, 2020) — companion source [13] in the story-mapping report's register. Sources [10]–[12] were retrieved on 9 October 2026 to support Section 17 (agentic authoring of HCD artifacts via the draw.io MCP server), added in this revision: the draw.io MCP server documentation and the official mcp-tool-server README [10], the DeepWiki analysis of the MCP App Server's create_diagram tool [11], and the the OpenCode MCPservers documentation [12] (a numbering external to this report's register — the collision with source [13] below is intentional and disambiguated by the "companion" qualifier). Sources [13]– [19] were retrieved on 9 October 2026 to support Sections 18 (OpenDesign for agentic UI prototyping and design-system creation) and 19 (agentic API-contract documentation): the OpenDesign product site [13], an independent Better Stack guide to local, model-agnostic prototyping with Open Design [14], the OpenDesign MCP server documentation [15], the Redocly/ Redoc project documentation [16], Stoplight Prism [17], Scalar's MCP server generator documentation [18], and the robotanica/openapi-mcp-server project [19]. 

Human-Centered Design — Best Practices Report 

Page 25 of 25 


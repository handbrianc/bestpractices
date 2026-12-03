A G I L E P L A N N I N G P R A C T I C E S E R I E S 

# **Story Mapping for Epics: Best Practices for Breaking Down Big Work in Software Development** 

A research collation of leading industry guidance on user story mapping — what it is, why flat backlogs fail, how to turn epics into sprintable, value-sliced stories, and the pitfalls to avoid. 

|**Report type**|Best-practices research collation|
|---|---|
|**Compiled**|8 October 2026|
|**Prepared for**|Product, engineering & delivery teams|
|**Core sources**|Jeff Patton & Associates · Mountain Goat Software · Aha! · Visual|
||Paradigm · Agile Tool Hub · Agile Seekers|



Based on Jeff Patton's user story mapping and Mike Cohn's story-mapping guidance, plus other leading industry sources 

Compiled from publicly available guidance retrieved on 8–9 October 2026. Fourteen sources consulted; full register in Section 15. 

## **1. Executive Summary** 

Story mapping is a collaborative visualization technique for organizing backlog work around the user journey rather than as a flat list. It is credited to Jeff Patton, who first described the practice in 2005 and named it "user story mapping"; it turns what he calls a "bag of context-free mulch" into a two-dimensional map of what users do, in sequence, with priority shown by vertical stacking [5][11]. 

For epics — large stories "too big to estimate and build" [11] — story mapping is the recognized best practice for decomposition. Industry guidance converges on a repeatable pattern: frame the problem and users, build a horizontal backbone of user activities, decompose into tasks and user stories beneath each activity, prioritize vertically within each column, then slice the map horizontally into releases, beginning with a walking skeleton — the thinnest end-to-end system [1][3][5][7]. 

This report collates best practices from leading sources into three key themes: 

- **Map before you split.** Decompose epics in the context of the user journey, not as isolated big items [1][7][9]. The map exposes sequence, alternatives, gaps, and dependencies that a flat list hides [3][5][7][11]. 

- **Slice by value, not by layer.** Release slices should cut horizontally across all backbone activities — thin, end-to-end increments — never vertically through technical layers (UI first, services later) [5][7][9]. The first slice is a walking skeleton; later slices deepen and broaden the system [5][7]. 

- **Keep the map alive.** Maps are living artifacts used actively in planning, refinement, and stakeholder communication — not one-time documentation [1][7]. Keep the epic as durable context even after decomposition; don't cut down the tree and keep only the leaves [11]. 

Story mapping's natural upstream partner is human-centered design: journey mapping supplies the researched user journey that the story map's backbone operationalizes, and the two techniques are used conjointly to bridge discovery to delivery [13]. Section 13 provides the bridge; the companion volume, _Human-Centered Design: Best Practices_ , covers the research side in depth. Downstream, Section 14 extends the pipeline one rung further: each atomic user story becomes an OpenSpec change proposal — proposal, delta specs, design, and tasks — ready for spec-driven implementation with AI coding assistants [14]. 

## **2. Story Mapping Fundamentals** 

### **2.1 What a story map is** 

A story map is a two-dimensional visual representation of the actions a user performs to achieve a goal. The first dimension runs horizontally across the map, showing the **sequence** of steps a user takes from left to right. The second runs vertically, showing **alternatives** — variations, exceptions, details, and additional stories under each step [12]. The result is a shared picture in which the team can see sequence, alternatives, gaps, priorities, and possible releases more easily than from a flat backlog [12]. 

Story Mapping for Epics — Best Practices Report 

Page 2 of 17 

### **2.2 Vocabulary: backbone, activities, steps, narrative** 

Leading guidance standardizes a small set of terms [11][12]: 

- **Backbone** — the top row of the map. Backbone cards are often not implemented directly; they tell the team when it is entering a new area of functionality, "much like signs along a highway tell you when you are entering a new city or state" [11][12]. 

- **Activity** — a collection of steps that achieves a goal (e.g., logging in). Activities are the big things people do: something with many steps and not always a precise workflow [11][12]. 

- **Step** — any card on the map; often small enough to complete in a sprint [12]. 

- 

- **Narrative** — a sequence of items read across the map (e.g., select recipients, then enter subject, then send) [12]. 

- **User stories** — stories can be made from steps and activities; steps are often sprint-sized, while activities are larger and need splitting [12]. 

### **2.3 How to read the map** 

Read horizontally by inserting the word _then_ between cards, and down a column by inserting the word _or_ between alternative cards: "a user does step one, then step two, then step three"; within a column, "create a blank expense report _or_ duplicate an existing one" [12]. During the mapping session itself, cards are rarely written as complete user stories — short three- or four-word phrases are better while mapping, so the map can be created and read quickly; the product owner or analyst later converts selected cards into fuller story format in the backlog tool [12]. 

### **2.4 The user story format** 

The standard format captures who, what, and why [1][4]: 

```
As a [type of user], I want [action] so that [benefit]
```

A strong story identifies the user, a goal, and the decision or outcome the user is trying to make — e.g., "As a regional sales manager, I need to compare monthly revenue by territory so that I can identify where coaching or support is needed" [4]. A written story is only a reminder to have a conversation; the real requirement emerges through conversation, examples, rules, sketches, and tests — Ron Jeffries' card–conversation–confirmation model [4]. 

## **3. Why Flat Backlogs Fail — and Maps Succeed** 

Jeff Patton's critique of the flat backlog remains the touchstone [11]: 

- **The flat backlog is a poor explanation of the system.** Arranging stories in build order doesn't help stakeholders answer "what does the system do?" Patton likens decomposing epics into a flat list to pulling all the leaves off a tree and stuffing them in a bag — "a bag of context-free mulch" [11]. 

- **It cannot confirm completeness.** Given a stack of cards, teams retain "the nagging feeling that there's something I'm missing," and are frequently blindsided by overlooked functionality when scoping new software [11]. 

Story Mapping for Epics — Best Practices Report 

Page 3 of 17 

- **Release planning from a flat list is miserable.** Backlogs of 120+ stories make item-byitem in/out release decisions tedious and low-quality — "some of the most miserable hours of my life have been spent sitting in meetings with groups prioritizing their backlog" [11]. 

Contemporary guidance echoes the critique in modern terms [7]: flat lists lack context and hierarchy; the big picture is hard to see; prioritization becomes arbitrary; and stakeholders struggle to understand value delivery over time. Story mapping solves these issues by visualizing the complete user journey, creating shared understanding, enabling strategic release planning, and keeping focus on user outcomes rather than features [7]. 

The benefits attributed to story mapping [1] include: focusing on user value (an outside-in approach to roadmapping); prioritizing the right work across the Complete Product Experience; driving clear, well-sized requirements; delivering value early and often; exposing risks and dependencies; and building team consensus. 

## **4. Epics, Features, and Stories: The Work Hierarchy** 

Under SAFe and general agile practice, work is organized into a value hierarchy [2][9]: 

|**Level**|**Definition**|**Typical size**|**Role in the story**<br>**map**|
|---|---|---|---|
|**Epic**|A large story or strategic business initiative<br>tied to business outcomes (e.g., "enable<br>digital wallet payments"); spans multiple<br>sprints or Program Increments|Months; too big to<br>build or test in one<br>go [9]|Often becomes a<br>backbone item or a<br>map in its own right<br>[11][12]|
|**Feature**|A piece of functionality delivering value to the<br>user or business; often a coherent group of<br>stories|Weeks;<br>completable in 1–2<br>sprints [6]|Second level of the<br>map: tasks or<br>groupings under<br>activities [7][9]|
|**User**<br>**story**|The smallest unit of testable, demonstrable<br>work delivering incremental value|Days; completable<br>within one sprint<br>[4][9]|Leaf level of the map,<br>stacked by priority in<br>columns [1][7]|



Key distinctions and best practices [4][11]: 

- **Keep the epic as context.** Patton warns against deleting the epic when decomposing it — the big story is the context for the whole activity and the quick way to explain the system to others. Keep it, and map stories beneath it [11]. 

- **Epics often become backbone items.** Heading cards on a map are "more like epics, themes, activities, or whatever term your team uses for a group of related stories" [12]. In many maps: epics/themes = backbone activities; features/tasks = second level; user stories at the leaf level [1][7][9]. 

- **Not everything is a story.** Technical work (infrastructure, security, debt) should not be forced into story form; use technical backlog items, spikes, chores, or tasks where story form does not fit [4][7]. 

Story Mapping for Epics — Best Practices Report 

Page 4 of 17 

- **Stories are not tasks.** Stories describe useful outcomes from the perspective of someone who benefits; tasks are the work the team performs to deliver the outcome [4]. If a candidate item has no user value, make it a task under a story [6]. 

- **Good stories are small, valuable, and testable.** A story that cannot be finished in a sprint is usually too large; large stories create the illusion of progress [4]. 

- **Down to spec-atomic units.** Each sprint-sized story can be formalized as a spec-driven change proposal — OpenSpec's change folder (proposal, delta specs, design, tasks) gives the atomic work unit a reviewable, executable definition before any code is written [14]. See Section 14. 

## **5. The Six-Step Process for Mapping an Epic** 

Best-practice guidance converges on a repeatable six-step process [1][7][9]: 

### **Step 1 — Frame the problem and users** 

Clarify who you are building for, the problem being solved, and the scope of the initiative before mapping [7]. Take a goal-first approach and map the customer's goal, using the story format to stay in the user's perspective; create user personas so everyone understands the target audience and avoids wasted effort on unfit edge cases [1]. A story map starts with a single **significant objective** chosen by the product owner in consultation with stakeholders — large enough to matter, focused enough to keep the map useful, and roughly three months of team work; Scrum teams can often use their product goal [12]. Example: for the epic "Improve the online checkout experience," the goal might be "reduce cart abandonment by 20%" [9]. 

### **Step 2 — Build the backbone (user activities)** 

Identify the major user activities — the high-level things users do. Arrange them left to right in chronological or logical order, one activity per sticky note, keeping activities at the same level of abstraction [7]. Use the order you would use to explain the system's behavior to another person — "that's the order" [11]. Let anyone write a card and announce it as they add it; a facilitator keeps the session moving and prevents the group from sinking into premature detail [12]. 

### **Step 3 — Decompose into tasks and user stories** 

Break each activity into the concrete steps (tasks) users perform, then decompose tasks into user stories [7][9]. Stories should satisfy the INVEST criteria — independent, negotiable, valuable, estimable, small, testable [7]. In SAFe terms, the activities often become Features, which are then split into testable stories [9]. Cards in a column are alternatives — read with "or" — and are placed in descending priority, most important at the top [12]. 

### **Step 4 — Flow and prioritize vertically** 

With themes and stories in place, rank stories vertically within each column — the most important at the top [1][12]. Map how users flow through the product left to right; with multiple 

Story Mapping for Epics — Best Practices Report 

Page 5 of 17 

personas, map different scenarios per persona. Stacking stories this way helps teams decide which stories are vital versus less important to delivering a delightful experience [1]. 

### **Step 5 — Identify gaps, dependencies, and risks** 

The map provides an upfront, global view. Walk the map with users and stakeholders to find missing steps, annotate pain points and opportunities, and let users correct the model collaboratively — Patton recounts a compliance officer re-classifying one of his cards as a smaller item within an hour of learning the notation [11]. At each step ask: what will the user most likely want to do next? What mistakes could they make? What could confuse them? What additional information would they need? — for each user type [12]. Identify bottlenecks, dependencies, technical requirements, and alternatives before design or development begins [1]. 

### **Step 6 — Slice releases and commit** 

Group stories into sprints and releases by drawing horizontal lines across the map; everything above a line ships in that release, everything below is deferred [1][12]. Create horizontal slices grouping top-priority stories within each critical user activity — the point is not the bare minimum for an MVP but identifying the most important work that creates a delightful customer experience earliest [1]. Afterwards: transfer artifacts into the backlog tool, review with teams and leadership that were not represented, and keep iterating with research findings, revised estimates, and user feedback; the map doubles as a visual roadmap [1]. 

## **6. Decomposition Strategies for Turning Epics into Stories** 

Practitioner guidance details three core decomposition strategies plus a seven-step working method [6]: 

Story Mapping for Epics — Best Practices Report 

Page 6 of 17 

### **6.1 Three core slicing strategies** 

|**Strategy**|**Best for**|**Idea**|**Worked example (from [6])**|
|---|---|---|---|
|**By**<br>**feature /**<br>**format**|Multi-format<br>exports, multi-<br>platform builds,|Deliver the core format<br>first, then variations.|Epic: export data in CSV, Excel, JSON, PDF<br>→ ship CSV first (simplest, most used),<br>then Excel (reuse CSV logic, add styling),|
|(happy<br>path first)|feature flags||then JSON (unlocks integrations), PDF last<br>(most complex, styling/pagination).|
|**By user**<br>**role /**<br>**persona**|Features used by<br>different user<br>types (admin,<br>manager, guest)|Deliver each role's<br>version separately,<br>reusing earlier work.|Epic: admin analytics dashboard → team<br>lead's own-team metrics first (~5 key<br>metrics), then manager's cross-team<br>benchmarks (reuse metrics, add<br>comparison), then admin's dashboard<br>customization.|
|**By data**<br>**scope**|Features working<br>across different<br>datasets (own<br>data → team →<br>realtime)|Start simple (one user's<br>data), expand scope,<br>upgrade infrastructure<br>later, same UX.|Epic: realtime notifications → own-task<br>notifications via 5-second polling first,<br>then team-activity notifications with<br>filtering, then websocket push within 1<br>second (infrastructure upgrade, same UX).|



### **6.2 The seven-step decomposition method** 

- **1. Understand the epic.** Ask: what problem does it solve? Who benefits? What is the business outcome? Any hard constraints (timeline, budget)? What is the minimum viable feature? [6] 

- **2. Identify the user value** of each candidate story; if an item has none, convert it to a task under another story [6]. 

- **3. Find the slice lines** — the natural boundaries where the epic can be cut (e.g., upload → extract → review & correct → confirmation & triggers) [6]. 

**4. Write the first story (happy path)** — the simplest core value, with acceptance criteria and a small estimate (2–3 points), and an explicit list of what is NOT included [6]. 

- 

- **5. Write follow-on stories** — each adds one capability and builds on the previous story, respecting dependencies [6]. 

**6. Extract tasks** — technical work (API credentials, bucket configuration, database migrations, unit tests) becomes subtasks under their stories, not stories of their own [6]. 

- 

- **7. Validate and prioritize.** Check: clear user value in every story; right-sized (5–13 points typical; 2–3 for a first story); no blockers in front of Story 1; team confident estimating each; dependency order respected; total points reasonable against team velocity [6]. 

### **6.3 Acceptance criteria inheritance** 

When decomposing, acceptance criteria cascade: epic-level criteria (e.g., browser support, mobile responsiveness, performance targets, WCAG 2.1 AA accessibility) apply to every story; story-level criteria add story-specific detail on top [6]. 

Story Mapping for Epics — Best Practices Report 

Page 7 of 17 

## **7. Prioritization and Release Slicing** 

### **7.1 Prioritize the ribs, not the backbone** 

Do not prioritize backbone items against each other — the backbone just "is." For a car, the backbone is engine, transmission, brakes, suspension: "it would be stupid to ask stakeholders to prioritize that… 'we don't have enough time in this release, could we release without brakes and add them later?'" Prioritization happens below the backbone — in the characteristics that build up each backbone item: 4-cylinder or 6-cylinder engine, anti-locking brakes or not, sport suspension or not [11]. 

### **7.2 The walking skeleton** 

When cards are prioritized vertically, the stories placed high across the whole map describe the smallest possible system that delivers end-to-end functionality — what Alistair Cockburn calls the **walking skeleton** . Build it first [11]. Identify the absolute minimum needed for each backbone activity to function end-to-end; that is Release 1, followed by releases adding enhancements, edge cases, and optimizations [7]. Build the system "not a feature at a time, but rather by building up all major features a little at a time. That way we never release a car without brakes" [11]. 

### **7.3 Release lines and roadmaps** 

Draw horizontal release lines across the map — Patton uses a strip of masking tape to create horizontal swim lanes per release, moving stories up and down into lanes and varying their height [11]. A product owner can convert the map into a roadmap: add a horizontal line and move above it everything that must be in the next release. In the expense-report example, login and creating a new report sit above the line while duplicating an existing report waits; receipt attachment may be in the MVP via drag-and-drop image files only, with camera scanning planned for a later version [12]. The roadmap is not fixed — it is "a visible way to discuss what should come first and what can wait" [12]. 

### **7.4 Timeboxes versus feature completeness** 

Organize releases around timeboxes (e.g., quarterly) rather than feature completeness. This creates predictable delivery rhythms and manages stakeholder expectations [7]. 

### **7.5 Prioritization criteria** 

Weigh user value and pain points, business objectives, technical dependencies, risk reduction, and learning opportunities when ranking stories [7]. When scheduling into sprints, consider criticality, urgency, and effort against team capacity and prior velocity; push stories that cannot fit to the next sprint [1]. 

Story Mapping for Epics — Best Practices Report 

Page 8 of 17 

### **7.6 MVP framing** 

Slicing is not about identifying the minimum required for an MVP — it is about identifying the most important work that creates a delightful customer experience earliest [1]. The top layer of the map may represent the MVP, with enhancements and extras below [9]. 

## **8. Facilitation and Collaboration Best Practices** 

### **8.1 Who to include** 

Story mapping is a team sport [7]. Include the Scrum team: the product owner (who defines the significant objective or MVP focus) and the Scrum Master or another facilitator (who keeps the session moving and away from premature detail) [12]. Involve anyone whose work contributes to customer value: engineering, UX/design, product management, sales, marketing, customer support, operations/IT, finance, and legal [1]. Include developers in story writing before work reaches the sprint [4]; add users, customers, or subject-matter experts who can speak with authority on user needs — enough perspectives to uncover important work, but not so many that the session becomes a presentation rather than a working session [12]. A workable baseline: 5–8 key stakeholders in a 2–3 hour workshop [7]. 

### **8.2 Session mechanics** 

- **Start big, then go small** — high-level activities before details; this prevents premature optimization and keeps focus on user goals [7]. 

- **Short phrases on cards** — three- or four-word phrases beat full story sentences while mapping; convert to full stories later [12]. 

- **Let anyone write cards** and announce them as they add them — more productive than single-scribe facilitation [12]. 

- **Walk the map** with users and stakeholders to test it — users frequently catch missed steps ("you've missed a couple of steps here"); annotate pain points and opportunities as you go [11]. 

- **Use header rows for wide maps** — heading cards group sections and can also be read with "then" between them; they are not usually implemented directly [12]. 

- **Use submaps for large areas** — metaphorically "double-click" a card to expand it into its own two-dimensional submap. Submaps are more readable than one huge map, allow extra levels of detail without overwhelming the main map, can be referenced from more than one place, and may contain cards with their own submaps [12]. 

- **Keep the map visible** as an information radiator and planning board — identify and mark next-iteration stories directly on the map, keep it on the planning wall for big-picture context while a task wall manages in-sprint development, and choose work left to right and top to bottom [11]. 

- **Use digital whiteboards for distributed teams** — physical maps rot (notes stop sticking, boards get cleaned) and co-located artifacts do not serve remote members [1][7]. 

- **Timebox the workshop** — for example, 90–120 minutes for a facilitated backbone-to-slices session [7]. 

Story Mapping for Epics — Best Practices Report 

Page 9 of 17 

## **9. Common Pitfalls and Anti-Patterns** 

|**Pitfall / anti-pattern**<br>**Deleting the epic**<br>**after decomposition**|**What goes wrong**<br>The context is lost — the tree is cut<br>down and only leaves remain ("a bag<br>of context-free mulch") [11].|**Best-practice response**<br>Keep the epic as durable context;<br>map stories beneath it [11].|
|---|---|---|
|**Slicing by technical**<br>**layer**|Building UI first and services later<br>means nothing valuable ships until<br>every layer is done — no end-to-end<br>value or feedback [5][7][9].|Slice horizontally across activities into<br>thin, end-to-end increments; walking<br>skeleton first [5][7].|
|**Over-detailing too**<br>**early**|Writing every possible story upfront is<br>waste beyond the planning horizon<br>[7].|Map enough for the next 2–3<br>releases; add detail just in time, as<br>stories near implementation [4][7].|
|**No clear customer or**<br>**problem**|Mapping toward the wrong customer<br>goal wastes the exercise and the<br>sprints and releases built on it [1].|Frame the problem and personas<br>before mapping (Step 1) [1][7].|
|**One-time exercise /**<br>**static wallpaper**|Maps that stop influencing decisions<br>become wallpaper; physical maps<br>decay and co-located boards exclude<br>remote staff [1][7].|Keep iterating — update with<br>research, estimates, and feedback;<br>use digital boards for distribution [1]<br>[7].|
|**Ignoring technical**<br>**stories**|Infrastructure, security, and technical<br>debt are forgotten until late [7]; or<br>forced into fake user stories [4].|Create parallel tracks or integrate<br>technical enablers [7]; use technical<br>backlog items or spikes where story<br>form does not fit [4].|
|**Stories written from**<br>**the product owner's**<br>**perspective**|The PO is important but often not the<br>user [4].|Write from the beneficiary's<br>perspective; the conversation matters<br>more than who typed the card [4].|
|**Splitting stories by**<br>**technical layer**|Backend/UI/test "stories" never finish<br>together; progress is illusory [4].|Avoid splitting only by technical layer;<br>split so each story is finishable and<br>demonstrable [4].|
|**Stories too big or too**<br>**small**|"Build entire checkout flow" is epic-<br>sized; "update button color" is a task<br>[6].|Right-size so stories fit 1–2 sprints;<br>combine trivial items or demote them<br>to tasks [6].|
|**No acceptance**<br>**criteria**|"Add user profile page" with no<br>criteria leaves completion undefined<br>[6].|Add concrete, testable criteria (e.g.,<br>"page shows name, email, avatar,<br>settings link") [6].|
|**Blockers in front of**<br>**Story 1**|Story 1 depends on DBA schema<br>changes, so nothing can start [6].|Start with a simpler story that has no<br>external dependency; defer the<br>schema change to Story 2 [6].|
|**Ignoring edge cases**|"Export data" with no handling for<br>empty datasets breaks in real use [6].|Walk the map for gaps — user<br>mistakes, confusion points, missing<br>information — per user type [6][12].|



Story Mapping for Epics — Best Practices Report 

Page 10 of 17 

|**Pitfall / anti-pattern**|**What goes wrong**|**Best-practice response**|
|---|---|---|
|**Map–backlog**|Stories recreated in a flat backlog tool|Use tools that link map cards to|
|**disconnect**|feel like duplicate work and drift out|backlog items; maintain traceability|
||of sync [1].|from map to delivery [1][7].|



## **10. Success Metrics and Indicators** 

How do you know story mapping is working? Track leading and lagging indicators [7]: 

|**Leading indicators**|**Lagging indicators**|
|---|---|
|Team alignment on priorities|On-time release delivery|
|Reduced rework and scope changes|User satisfaction scores|
|Faster decision-making in refinement|Feature adoption rates|
|Stakeholders can articulate the product vision|Reduced time-to-market|



## **11. Adapting Story Mapping to Your Context** 

|**Context**|**Adaptation**|
|---|---|
|Small teams|Keep it lightweight — a whiteboard session with sticky notes may be all you need;<br>focus on the next release, not the entire roadmap [7].|
|Large organizations|Multiple maps at different levels — portfolio (strategic initiatives and epics), product<br>(full user journey), team (detailed stories for upcoming sprints); connect maps<br>hierarchically so work aligns across levels [7].|
|Remote teams|Digital collaboration tools with sticky notes, voting, and real-time editing; record<br>sessions for asynchronous review [7].|
|Regulated<br>industries|Add compliance and audit trails to the map; tag stories with regulatory<br>requirements; ensure documentation flows through releases [7].|
|Enhancing an<br>existing product|The product already has a backbone — identify it for context, then build small per-<br>feature story maps (~10 cards), arranged left-to-right and top-to-bottom, to reach a<br>tiny walking skeleton of the feature as early as possible [11].|
|SAFe / large-scale<br>delivery|The map bridges vision and delivery; use it during PI Planning to visualize<br>dependencies, identify risks, and coordinate across Agile Release Trains; Product<br>Owners facilitate and keep every feature tied to measurable outcomes [9].|
|Small<br>enhancements|Do not map — a single user story or job story is enough when the bigger picture is<br>already clear [12].|
|When not to use a<br>map|Story mapping is a tool, not a mandate; use it when the team needs relationships<br>among stories, user journeys, gaps, alternatives, or release options [12].|



Story Mapping for Epics — Best Practices Report 

Page 11 of 17 

## **12. Quick-Reference Checklist** 

### **Before mapping** 

- Significant objective chosen — roughly three months of work; the product goal works for Scrum teams [12] 

- Problem and target users/personas framed [1][7] 

- 

- Right participants invited — Scrum team plus users/SMEs; a working session, not a presentation [12] 

- Medium chosen — physical wall or digital whiteboard for distributed teams [1] 

- 

- Timebox set — 2–3 hour workshop with 5–8 stakeholders [7] 

### **While mapping** 

- Backbone activities arranged left to right in explanation order [11] 

- 

- Tasks/stories under each activity; alternatives in descending priority within columns [7][12] 

- Short phrases on cards; convert to full stories later [12] 

- 

- Vertical priority stacking within columns [1][12] 

- Map walked with users; pain points annotated; gaps fixed [11][12] 

- 

- Dependencies, technical requirements, and alternatives identified [1] 

- 

- Technical work handled as tasks/enablers, not fake stories [4][7] 

### **For decomposition of the epic** 

- Epic kept as context, not deleted [11] 

- 

- Slice lines found — by feature/format, role/persona, data scope, or workflow stage [6] 

- 

- First story = happy path, smallest doable (2–3 points), explicit exclusions listed [6] 

- 

- Follow-on stories add one capability each; dependencies respected [6] 

- 

- Tasks extracted as subtasks; user value present in every story [6] 

- 

- INVEST check applied to every story [7] 

- 

- Acceptance criteria cascade — epic-level plus story-level [6] 

- 

- Blockers cleared from Story 1's path [6] 

- 

- Each sprint-sized story convertible into one OpenSpec change folder — proposal, spec deltas, design, tasks [14] 

### **For release slicing** 

- Walking skeleton identified across all backbone activities [7][11] 

- 

- Horizontal release lines drawn; top slice is Release 1 [1][12] 

- 

- Never slice by technical layer — cut across the journey [5][7][9] 

- 

- Timeboxed releases considered (e.g., quarterly) [7] 

- 

- Roadmap derived from the map — a discussion artifact, not a fixed plan [12] 

Story Mapping for Epics — Best Practices Report 

Page 12 of 17 

- Slices reviewed with stakeholders; MVP viability validated [7] 

- 

### **After mapping** 

- Map kept visible as an information radiator and planning board [11] 

- 

- Stories transferred to the backlog tool with traceability [1][7] 

- 

- Acceptance criteria and technical specifications added by engineering [1] 

- 

- Map updated with research findings, estimates, and user feedback [1][7] 

- 

- Progress tracked with leading and lagging indicators [7] 

- 

- Iterate after each release; adjust priorities [1][7] 

## **13. Bridging Discovery to Delivery: The HCD Connection** 

Story mapping belongs to the delivery half of the product lifecycle, and its natural upstream partner is human-centered design (HCD). Journey mapping is the Design Thinking/UX technique for understanding real and ideal users through personas, while user story mapping is the Agile delivery technique that drives the big-picture view for delivery teams while enabling milestone planning. Used conjointly, the two "help product teams realize user value through the enablement of fast, responsive delivery" and bridge discovery to delivery [13]. 

The vocabulary aligns almost one-to-one [13]: 

|**HCD / journey mapping**|**Story mapping (this report)**|
|---|---|
|Persona / user picture; persona goals and scenario|Personas and significant-objective framing (Step 1)|
|Journey phases|Backbone activities (Step 2)|
|Narrative, actions|Activities and steps (Step 3)|
|Emotional experience and thoughts|Pain-point annotations when walking the map (Step 5)|
|Details / tasks|User stories under each step (Step 3)|
|Increment; prioritize|Release slicing; vertical prioritization (Steps 4 and 6)|



The operational model connecting the two is **dual-track development** : discovery runs ahead of delivery in a continuous loop, with validated insight flowing into the delivery backlog as stories [13]. In the 18F methods library, user stories appear in the **Decide** phase — the formal handoff point where research artifacts become delivery artifacts (see the companion report, _HumanCentered Design: Best Practices_ , Sections 5 and 20). 

Story Mapping for Epics — Best Practices Report 

Page 13 of 17 

## **14. From Atomic User Stories to OpenSpec Proposals** 

The decomposition chain in this report ends at the sprint-sized user story — but for teams building with AI coding assistants there is a further, increasingly standard step: formalizing each atomic story as a **spec-driven change proposal** using OpenSpec [14]. This section sets out that final rung of the pipeline. 

### **14.1 What OpenSpec is** 

OpenSpec (Fission-AI, MIT-licensed) is a lightweight spec-driven development (SDD) layer for AI coding assistants. Its premise: AI assistants are powerful but unpredictable when requirements live only in chat history, so OpenSpec adds a spec layer so that human and AI "agree on what to build before any code is written" [14]. Its stated philosophy: "fluid not rigid, iterative not waterfall, easy not complex, built for brownfield not just greenfield, scalable from personal projects to enterprises" [14]. Teams drive it through slash commands in 30+ supported AI tools — with toolspecific spellings <mark>(</mark> <mark>`/opsx:propose` ,</mark> <mark>`/opsx-propose`</mark> in Cursor, <mark>`@opsx-propose`</mark> in Amazon Q, <mark>`$openspec-propose`</mark> in Codex) [14]. Positioning versus alternatives: Spec Kit (GitHub) is "thorough but heavyweight" with rigid phase gates; Kiro (AWS) locks teams into one IDE and limited models; coding without specs means "vague prompts and unpredictable results" [14]. 

### **14.2 The OpenSpec workflow and proposal anatomy** 

The canonical loop is **explore → propose → apply → archive** [14]: 

- **<mark>`/opsx:explore`</mark>** — a no-stakes thinking partner that reads the code, weighs options, and 

- shapes a plan before any code is written; this is the discovery stance of Section 5 and the HCD companion report, transplanted into the delivery tooling. 

- 

- **<mark>`/opsx:propose <name>`</mark>** — creates a change folder containing four artifacts [14]: 

   - <mark>`proposal.md`</mark> — why we're doing this, what's changing; 

- 

- <mark>`specs/`</mark> — requirements and scenarios as _delta specs_ in plain Markdown: "## ADDED 

- Requirements", "### Requirement: Theme selection", "#### Scenario: User toggles dark mode", with WHEN/THEN bullets; 

- 

   - <mark>`design.md`</mark> — the technical approach; 

- <mark>`tasks.md`</mark> — an implementation checklist of numbered tasks (1.1, 1.2, 2.1 …). 

The AI writes these; the human reviews the plan "before any code is written" [14]. 

- 

   - **<mark>`/opsx:apply`</mark>** — implements the tasks one by one, checking them off as complete. 

- **<mark>`/opsx:archive`</mark>** — moves the completed change to <mark>`openspec/changes/archive/`</mark> and promotes 

- its delta specs into the accumulated <mark>`openspec/specs/`</mark> base — the living source of truth for what the system does [14]. 

An expanded workflow ( <mark>`/opsx:new` ,</mark> <mark>`/opsx:continue`</mark> , <mark>`/opsx:ff` ,</mark> <mark>`/opsx:verify` ,</mark> <mark>`/opsx:bulkarchive` ,</mark> <mark>`/opsx:onboard` )</mark> is selectable via <mark>`openspec config profile` ;</mark> for teams, **Stores** (beta) host the same <mark>`openspec/`</mark> shape in a repository of its own, so a cross-repo feature has one plan that every coding agent and every team can read [14]. 

Story Mapping for Epics — Best Practices Report 

Page 14 of 17 

### **14.3 The atomicity match: story → proposal** 

The unit boundaries align naturally [4][6][14]: 

- **One sprint-sized user story = one change folder.** The story's "so that" benefit becomes the proposal's why; its scope statement becomes the what-changes. 

- **Acceptance criteria = spec deltas.** Each story criterion [6] is written as a Requirement with a SHALL statement and WHEN/THEN scenarios — turning acceptance criteria from prose into reviewable, testable specifications [14]. This is the "confirmation" of card–conversation– confirmation made executable [4]. 

- **Tasks stay inside the proposal.** The technical subtasks that [6] and [4] insist are not stories become <mark>`tasks.md`</mark> items under the story's own change folder — exactly where they belong. 

- **Release slicing is preserved.** A walking-skeleton slice is a thin set of changes spanning the backbone [7][11]; each archive event promotes one story's deltas, so <mark>`openspec/specs/`</mark> grows release by release [14]. 



<!-- Start of picture text -->
STORY MAP (Sections 5–7)                    SPEC LAYER (OpenSpec) [14]<br>────────────────────────────              ────────────────────────────<br>EPIC "Digital wallet payments"<br>   │  six-step process: backbone →<br>   │  stories → vertical priority →<br>   │  horizontal release slices<br>   ▼<br>USER STORY (atomic, INVEST):<br>"Add wallet as a payment option" ───────► /opsx:propose add-wallet-option<br>                                             │<br>                                             ▼<br>                  openspec/changes/add-wallet-option/<br>                    ├─ proposal.md   why + what changes<br>                    ├─ specs/        ADDED Requirements + WHEN/THEN scenarios<br>                    ├─ design.md     technical approach<br>                    └─ tasks.md      1.1 … 2.1 … implementation checklist<br>                                             │<br>                                             ▼<br>                           /opsx:apply  (implement tasks)<br>                                             │<br>                                             ▼<br>                           /opsx:archive ─► delta specs promoted into<br>                                            openspec/specs/  (living truth)<br><!-- End of picture text -->

_Figure 1. The extended pipeline: story mapping decomposes the epic into atomic, sprint-sized user stories; OpenSpec formalizes each story as a reviewable change proposal whose delta specs accumulate into the living specification base._ 

### **14.4 Working rules for the combined pipeline** 

- **The map decides what, why, and in what order; OpenSpec formalizes how.** Do not let proposal drafts redefine scope the map already settled — traceability from map card to change folder should stay one-to-one [1][7][14]. 

- **Review the proposal before code.** OpenSpec's core discipline — human review of the AIdrafted plan before implementation — is the same conversation discipline stories demand; skip it and the spec layer adds ceremony without safety [14]. 

- **One story, one proposal, one archive.** If a change folder grows beyond a sprint's work, the story was not atomic — return to the decomposition strategies of Section 6 and split [6] [14]. 

Story Mapping for Epics — Best Practices Report 

Page 15 of 17 

- **Keep the specs base curated.** The archived <mark>`openspec/specs/`</mark> tree is the accumulated truth of what the system does — the durable artifact that Patton's map-as-radiator and backlog hygiene point toward; review it during refinement [11][14]. 

## **15. Source Register** 

|**ID**|**Source**|**Contribution**|
|---|---|---|
|1|aha.io — What is user story<br>mapping?|Benefits, participants, six-step process, challenges, post-<br>mapping tips|
|2|cpoclub.com — What is an agile<br>epic?|Epic context (page served a bot-verification wall; not directly<br>retrievable)|
|3|mountaingoatsoftware.com — The<br>new user story backlog is a map<br>(blog)|Context for the flat-backlog critique (URL retired; content<br>superseded by [12])|
|4|mountaingoatsoftware.com — User<br>stories guide|Story template, card–conversation–confirmation, good-story<br>qualities, epics, splitting, refinement|
|5|jpattonassociates.com —<br>story_map.pdf|Original Patton story-map essay (returned 404 at compile<br>time; essay retrieved via [11])|
|6|agiletoolhub.com — How to break<br>down epics into user stories|Three slicing strategies, seven-step decomposition,<br>acceptance-criteria cascade, pitfalls|
|7|visual-paradigm.com — Complete<br>guide to user story mapping|Backbone/tasks/stories structure, slicing strategy, best<br>practices, pitfalls, metrics, context adaptation|
|8|web.archive.org — archive of<br>story_map.pdf|Attempted archive fallback for [5] (URL not archived)|
|9|agileseekers.com — How story<br>mapping breaks down epics|SAFe hierarchy epic→feature→story, six-step epic mapping,<br>benefits, Product Owner role, worked example|
|10|mountaingoatsoftware.com — How<br>to create story maps (blog)|Context for Mountain Goat story-mapping guidance (URL<br>retired; superseded by [12])|
|11|jpattonassociates.com — The new<br>user story backlog is a map|Original Patton essay: flat-backlog critique, backbone, walking<br>skeleton, prioritization, release lanes, map as radiator|
|12|mountaingoatsoftware.com —<br>Story mapping guide|Map definition, two dimensions (then/or), vocabulary,<br>submaps, gap-finding questions, roadmap lines|
|13|industriallogic.com — Journey<br>mapping to user story mapping<br>(Chang, 2020)|HCD-to-agile bridge: journey mapping ↔ story mapping<br>vocabulary alignment, discovery/delivery tension, dual-track<br>development|



Story Mapping for Epics — Best Practices Report 

Page 16 of 17 

|14|github.com/Fission-AI/OpenSpec —|Spec-driven development for AI assistants: explore → propose|
|---|---|---|
||README|→ apply → archive workflow, change-folder anatomy|
|||(proposal.md, specs/, design.md, tasks.md), delta-spec format|
|||(ADDED Requirements, WHEN/THEN scenarios), Stores (beta),<br>tool integrations and positioning|



**Retrieval notes.** All sources were retrieved on 8 October 2026 except [13], retrieved 9 October 2026. Source [2] (CPO Club) returned a Cloudflare bot-verification page and could not be read directly. Sources [3] and [10] are Mountain Goat Software blog URLs that now return 404/ redirects; their content is carried by the live guide at [12]. Source [5], Jeff Patton's story-map PDF, returned 404 at compile time; its essay content was retrieved from the live equivalent page [11], and [8] confirmed the archive does not hold that PDF. Where a claim in this report rests on the substance of [3], [5], or [10], it is cited through the equivalent live source ([11] or [12]). 

Story Mapping for Epics — Best Practices Report 

Page 17 of 17 


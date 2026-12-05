# 1. Scope

This volume governs frontend and web UI engineering: interface design practice, component and state architecture, web performance, accessibility, browser security and privacy, and UI verification. It is framework-agnostic; React, Vue, Svelte, Angular, Solid, and their ecosystems are representative instances of durable patterns.

- Interfaces are where the product meets its users; every quality attribute in Vol 8 terminates in something a person can see, touch, or wait on. UI work therefore follows the full series (code craft - Vol 1, boundaries - Vol 8, security - Vol 3, gates - Vol 10, delivery - Vol 9) with the additions here.
- Load this volume for: page/component work, design-system work, UI state or routing changes, performance-sensitive frontend work, accessibility work, and any user-facing surface change.

# 2. Principles

The five principles are the volume's spine: **UI-P1** and **UI-P2** are product stances (design from user tasks; treat speed as a felt feature), **UI-P3** sets the compliance baseline, **UI-P4** names the central technical problem of interfaces (state), and **UI-P5** is the resilience posture for an environment the engineer does not control. Sections 3 through 8 make each of them enforceable.

- **UI-P1 - The interface is the product; design from user tasks.** Screens are composed from user journeys and jobs-to-be-done, not from component plumbing; UX decisions are engineering decisions with explicit quality attributes (AR-P1 applied to experience).
- **UI-P2 - Performance is a felt feature.** Users experience every delay, jank, and layout shift directly; budgets are set at the experience layer and enforced like any other quality budget (SE-P7).
- **UI-P3 - Accessibility is a baseline requirement, not an enhancement.** Interfaces are built to standards (WCAG as the representative standard) from the first commit and verified continuously; retrofit is the failure mode (QA-P1 applied).
- **UI-P4 - State is the central engineering problem of UIs.** Every piece of state has a declared owner, tier, and mutation path; undefined state ownership is the root of most UI defects.
- **UI-P5 - Progressive enhancement and graceful degradation.** Core function survives constraint - slow networks, old browsers, failed third parties, missing JavaScript where feasible - by design, not accident (CH-P9 at the interface).

UI carries the series' sharpest tensions because its quality attributes collide in the same milliseconds and the same pixels, and the principles arbitrate rather than average them. When design richness meets the bundle budget, **UI-P2** decides: speed is a felt feature, so budgets are set at the experience layer and a design that cannot ship inside them is redesigned, not exempted (UI-G15 enforces the per-route number). When optimistic UX meets correctness, **UI-G4** decides: optimism is bought only with designed rollback and reconciliation (SE-G11), because a latency win that corrupts state is a correctness incident wearing a speed costume. When client rendering meets SEO and accessibility, **UI-P5** and **UI-G11** decide: core function survives the constraint by design, and rendering strategy is a measured per-page-class decision in which SEO and accessibility are recorded inputs, not casualties of the default.

# 3. UI Design Practice

Interface design practice is where engineering meets judgment that historically lived outside it - layout, interaction, content, motion. This volume's position is that those are engineering decisions with quality attributes: testable, reviewable, and owned like any other (UI-P1), because the expensive UI failures are precisely the ones users see - the undesigned error state, the form that loses input, the layout that collapses in another locale. The statements below carve the practice into journey completeness (UI-G1), the design system as shared infrastructure (UI-G2), a naming grammar that keeps artifacts findable (UI-G3), and the recurring constraint classes of forms, viewports, locales, and perceived speed (UI-G4 through UI-G7).

## 3.1 Design as Engineering

- **UI-G1** Every user journey defines its complete state set: loading, empty, partial, error, success, and recovery - each designed deliberately. A beautiful happy path with an undesigned error state is an unfinished feature (CH-P9 at the UI layer).

The six states, exercised on one journey - paying an invoice by card - designed against the undesigned twin that ships when only the happy path gets hours:

| State | Designed (what it shows) | Undesigned (what it does instead) |
| --- | --- | --- |
| Loading | Pay button enters a busy state, amount stays visible, double-submit blocked; a slow authorization shows named progress ("authorizing with your bank") | The whole form is replaced by a spinner; the button stays live, so the charge can fire twice |
| Empty | No saved method yet: the add-card path is designed, fees and currency stated up front | An empty method dropdown; the user supplies the design |
| Partial | Authorization returned, settlement pending: reference shown, status stated, the remaining step named | A half-drawn page - some fields real, some placeholders - and no way to tell what is confirmed |
| Error | Card declined inline, tied to the decline reason, input preserved, next action offered (another card, another method) | A generic "payment failed" banner, the form wiped, a blind retry |
| Success | A receipt: amount, reference, what happens next, a deep link to the record (UI-G10) | A silent redirect to a dashboard; the anxious user pays again to be sure |
| Recovery | Timeout mid-authorization: "we could not confirm your payment - check before retrying", an idempotent retry (SE-G11), the server reconciles | Browser-back into a form that no longer knows what happened; a double charge or an abandonment |

The undesigned column is the cost ledger: every cell is a support ticket, a double charge, or a churned user, and none of them appear in the happy path's demo.

- **UI-G2** The design system is a product: design tokens (color, type, spacing, motion) plus versioned components, each with a contract, documentation, tests, an owner, and a deprecation path (AR-G3 applied to UI; SE-G16 for component APIs). Tokens are the API of the visual language.

The design system (UI-G2) is what makes the rest of the section tractable at scale: tokens centralize visual decisions so a theme change is a data change, and versioned components with contracts turn review into checking against a system instead of relitigating taste. **UI-G3**'s naming grammar is the navigation layer of the same discipline - a codebase whose components and tokens cannot be guessed cannot be maintained by anyone but their authors (CH-A4).

- **UI-G3** Naming conventions for UI artifacts follow one documented grammar: components are PascalCase nouns describing the domain object (`InvoiceCard`, `PaymentForm`); design tokens are semantic, not value-based (`color-surface-raised`, `space-4`, never `blue-500`), so themes change without renames; CSS classes follow the chosen convention (BEM-like or CSS-modules as representative) consistently; test selectors are stable, purpose-built attributes (`data-test-id`) decoupled from styling and structure.
- **UI-G4** Forms follow an explicit validation model: when validation runs (on-blur/on-submit policies), inline errors tied to the field with recovery guidance, input preserved on failure, and progress feedback for long operations; optimistic updates occur only with designed rollback and reconciliation (SE-G11 at the UI).

Forms carry their own guardrail because they are where users experience data loss directly: an error that wipes input is a defect users remember, and an optimistic update without designed rollback converts a latency win into a correctness incident (SE-G11).

- **UI-G5** Responsive and adaptive behavior is designed mobile-first with fluid layout, adequate touch targets, and content parity across viewports; breakpoints are tokens, not ad-hoc pixel values.

Mobile-first (UI-G5) is a prioritization device, not a viewport preference: designing in the constrained viewport first forces the content hierarchy to be explicit, and a fluid layout scales up more cheaply than a desktop layout degrades down.

- **UI-G6** Internationalization readiness is structural: all user-visible strings externalized and keyed by meaning, layouts tolerant of text expansion and RTL direction, locale-aware dates/numbers/currency at the presentation edge (SE-G10), and no concatenated or re-ordered message fragments that break translation.

Localization (UI-G6) and perceived performance (UI-G7) are the two constraint classes most often discovered late: text expansion breaks a layout that fit English, and a spinner shown for a foreseeable delay is a design failure, not a network condition. Both are structural decisions - externalized strings, deliberate loading patterns - that cannot be retrofitted page by page.

- **UI-G7** Perceived performance is engineered: skeleton screens, optimistic patterns, prefetching, and progressive image loading are chosen deliberately per flow and measured (UI-P2); spinners are the last resort, not the default.
- **UI-A1 - The mega-component.** A 500-line component mixing layout, fetching, state, and presentation. Remedy: UI-G8 composition plus state-tier separation (UI-G9).
- **UI-A2 - Framework-of-the-week churn.** Rewrites for novelty, resetting the design system and team knowledge each cycle. Remedy: framework choices are AR-significant decisions (Vol 8, AR-G13) with migration evidence, not fashion.

## 3.2 Agentic UI Generation

Agentic UI generation changes the economics of interface production: screens can be produced faster than humans can review them one at a time. The guardrails below hold the line where it actually is - the generated artifact consumes the design system as a contract (UI-G31) and passes the same gates as human-built UI (UI-G32) - so generation multiplies throughput without multiplying drift (UI-A8).

- **UI-G31** Generated interfaces consume the design system as a contract: agent-generated UI binds to design tokens and versioned components (UI-G2) and never invents values outside them; a generated screen introducing a new color, spacing value, or component outside the system is a defect, and the fix is the system, not the screen (Vol 7 AI-G7 output contracts at the UI layer; the companion HCD volume's Sections 17-19 (Vol 18) are the advisory context on agentic authoring tooling).
- **UI-G32** Generated UI passes the same gates as human-built UI: journey state completeness (UI-G1), accessibility conformance (Section 6), experience budgets (UI-G14), and a critique gate before merge - automated design critique where available, human design review for Tier 0-1 surfaces; generation speed never lowers the acceptance bar (CH-G8 evidence; QA-G16 gates).
- **UI-A8 - The generated sprawl.** Screens generated faster than the design system evolves, drifting into one-off patterns nobody owns. Remedy: UI-G31 contract binding; recurring generated patterns drive design-system evolution through UI-G2's product discipline, not screen-local exceptions.

# 4. UI Architecture

Section 3 designed what interfaces look like; this section governs how they are built - composition, state, rendering, and dependencies. The through-line is ownership: components have contracts (UI-G8), every piece of state has one owner and one mutation path (UI-G9), the URL owns location (UI-G10), and rendering strategy is a measured decision per page class (UI-G11). The characteristic failures - the state monolith (UI-A3) and client-side authorization theater (UI-A4) - are both ownership failures.

- **UI-G8** Components are small, composable units with typed prop contracts (SE-P4), unidirectional data flow, and isolated side effects; rendering stays pure with respect to its inputs, and I/O lives at named edges (SE-G1, SE-G29 applied to UI).
- **UI-G9** State is tiered explicitly, per application: **server-state cache** (fetched data with freshness and invalidation rules), **application state** (cross-view business state in a store), **URL state** (location, filters, view modes - shareable and restorable), and **transient component state** (local interaction). Each tier has one owner and one mutation path; shadow copies of server state in local stores are prohibited (DA-G21 coherence rules applied to UI caches).

Classified on one real page - a product page with filters, a detail drawer, and a cart - each tier gets exactly one owner and one mutation path:

| Tier (UI-G9) | On this page | Owner | Mutation path |
| --- | --- | --- | --- |
| URL state | active filters, sort order, page number | the router | navigation - every filter change is a link, restorable from the URL |
| Server-state cache | product data, price, availability | the fetching layer's cache | fetch per cache key; invalidation per declared freshness rules |
| Transient component state | drawer open/closed, hover, in-progress input | the owning component | local events; the state dies with the component |
| Application state | cart contents | the store | named cart actions - the only writers |

The classification is the review: filters that migrate into the store become unshareable and unrestorable (UI-G10 loses its source of truth), and product data copied into application state is the first brick of the state monolith (UI-A3). One tier per concern, one owner per tier.

- **UI-G10** The URL is the source of truth for location: every meaningful view is deep-linkable, back/forward behaves correctly, and navigation guards exist for UX only - **authorization is enforced server-side** (SC-G11); client checks are interface, never the boundary.
- **UI-G11** Rendering strategy is a per-page-class decision, recorded: client-rendered, server-rendered, statically generated, or island/partial hydration - justified by measured TTFB/interactivity needs and SEO requirements, not default (CH-P7).
- **UI-G12** Code splitting and lazy loading follow usage: route-level splitting by default, heavy components on demand, and no speculative pre-loading of everything (CH-A7); hydration cost is measured and budgeted like any runtime (UI-P2).
- **UI-G13** Frontend dependencies follow the full supply-chain discipline of Vol 2 (pinned, scanned, tiered); the UI package ecosystem carries elevated risk from transitive npm-class trees and is reviewed accordingly (DS-G3, DS-G16).
- **UI-G34** Design-system breaking changes ship with a consumer-migration path: codemods or a documented step-by-step migration, a compatibility window with published sunset (SE-G16's contract discipline applied to the design system), and adoption tracked per consuming surface - the migration is part of the release, not an act of goodwill afterward (UI-G2's deprecation duty completed).
- **UI-G36** Offline and intermittent operation is a designed degradation path: which surfaces work offline is declared, not discovered; actions taken offline queue with idempotency keys and reconcile on reconnect (SE-G11); and client-side storage (local storage, IndexedDB-class stores) carries a declared owner, scope, retention, and expiry per tier - it never becomes an unauthorized shadow copy of server state (UI-G9's shadow-copy prohibition extended to the storage layer; DA-G21 coherence; CH-G9 bounds whatever personal data persists client-side).
- **UI-A3 - The state monolith.** One global store absorbing server cache, URL state, and transient UI state until mutations become unknowable. Remedy: UI-G9 tier separation.
- **UI-A4 - Client-side authorization theater.** Hidden routes/menu items as "security". Remedy: UI-G10 server enforcement; client hides are UX polish only.

# 5. Web Performance

Web performance is a product feature with measurable retention and revenue consequences: users abandon slow interfaces long before they articulate why, and the effect is strongest exactly where devices and networks are weakest. The engineering problem is that frontend performance is a moving target - bundles, fonts, images, third-party scripts, and hydration all compete for the same milliseconds - so the discipline below is budget-first (CH-P7): targets are set per page class from user-centric metrics (UI-G14), enforced in CI and in the field, and every statement after that is a lever for staying inside them.

- **UI-G14** Experience budgets are set per page class using user-centric metrics - Core Web Vitals as the representative standard (loading responsiveness, interactivity, visual stability) - and enforced in both CI (lab audits, Lighthouse-class) and production (field/RUM data); lab-only optimization is optimization of the wrong thing (CH-G8 evidence rules applied to UX).
- **UI-G33** Client-side errors and crashes are observable in production, with the same discipline performance is: unhandled errors and rejections, crash signals, and error-rate-per-release are captured with browser, release, and user-flow context, triaged through the defect flow (Vol 10, Section 4), and treated as a quality signal at review and release gates (CH-P4 applied to the client runtime - a surface whose errors nobody sees is unmonitored, whatever its dashboards claim).
- **UI-G15** Bundle discipline: per-route JavaScript budgets enforced in the pipeline (QA-G16 commit/merge gates); dependency additions weigh their bundle cost (Vol 2 evaluation includes size); dead code and unused polyfills pruned on cadence.

Bundle budgets (UI-G15) are the highest-leverage lever because shipped JavaScript is paid for on every load - parse, execute, memory - on devices that never chose the dependency. Asset and render-path work (UI-G16, UI-G17) then address the costs JavaScript cannot: layout stability, font loading, caching, and the long tasks that make a fast-rendering page feel slow.

- **UI-G16** Asset engineering: images served in modern formats with reserved dimensions (layout stability), fonts subset with deliberate loading strategy, static assets content-hashed and immutable-cached at CDN/edge (Vol 4 hosting and IR-G13), HTTP caching semantics correct per resource class.
- **UI-G17** The render path is engineered: render-blocking resources minimized, third-party scripts gated and lazy-loaded (Section 7), long tasks broken up, and interaction latency budgeted - a page that renders fast but locks up on tap fails its budget.

The reason field data outranks lab scores: lab audits typically run on developer hardware over fast networks - the best-case population - while the users who feel performance most are on mid-range devices and constrained networks. The lab is the fast feedback loop that keeps regressions out of the field data; the field is the verdict.

- **UI-A5 - Score theater.** Chasing lab scores while field experience degrades (device/network diversity ignored). Remedy: UI-G14 dual measurement with field data as the source of truth.

# 6. Accessibility

Accessibility is the section of this volume where the stakes include legal mandates, not only quality: conformance to WCAG-class standards is a statutory or procurement requirement in many jurisdictions - the ADA-class litigation environment, Section 508 for US federal procurement, the European Accessibility Act with EN 301 549 as its representative harmonized standard (the drivers UI-G18 names). Treating accessibility defects as cosmetic backlog therefore carries a liability trajectory, not just a quality debt: complaint, demand letter, or blocked procurement, followed by retrofit under deadline at a multiple of the design-time cost (UI-A6). The statements below organize the practice broadly as the standard itself does - perceivable, operable, understandable, robust - starting from the conformance baseline and the semantic-first rule that keeps the rest affordable.

- **UI-G18** The conformance baseline is WCAG (2.2 Level AA as the representative standard) for all user-facing UI; legal mandates derived from such standards (ADA-class litigation risk, Section 508, the European Accessibility Act / EN 301 549 - representative drivers) make accessibility a **compliance requirement, not a preference** (Vol 3, SC-G34 legal posture applied to interfaces). Accessibility obligations are tracked like security requirements: owned, tested, and evidenced.

A note on what the baseline concretely means: WCAG organizes requirements into levels, with A as the floor and AA the level most legal regimes and procurement standards cite; AAA exists but is not the usual conformance target. Conformance is a property of the built interface, not the framework, so it is lost as easily as it is won - a component upgrade, a refactor, or a new third-party embed can regress it, which is why **UI-P3** demands continuous verification rather than a launch-eve audit.

- **UI-G19** Semantic HTML first: native elements and landmark structure before any ARIA; ARIA only where semantics are genuinely insufficient, and never as repair for wrong markup (the first rule of ARIA is not to use it).

The semantic-first rule (**UI-G19**) is the load-bearing one: native elements carry keyboard behavior, focus order, and assistive-technology announcements by default, so markup chosen correctly at design time removes whole classes of remediation that ARIA would otherwise re-create per component (UI-A6).

- **UI-G20** Keyboard operability is complete: every interactive element reachable and operable, no focus traps without designed exits, visible focus indicators preserved (removing outlines without replacement is a defect), and logical tab order matching visual order.
- **UI-G21** Perceivability: contrast ratios per standard, information never conveyed by color alone, text alternatives for meaningful media, reduced-motion preferences honored, and dynamic updates announced via deliberate live-region usage.
- **UI-G35** Zoom and reflow are first-class accessibility checks, not edge cases: layouts survive 200%+ zoom and 320px-equivalent widths without loss of content or function (WCAG 1.4.10-class reflow), verified with the same discipline as the keyboard and screen-reader paths (UI-G20/UI-G21's verification set extended to the viewport axis).

Forms and dialogs earn a dedicated guardrail (UI-G22) because they concentrate interaction risk: errors must reach the user through a channel they can perceive, and focus must return predictably when a modal closes - the two places where an otherwise-conformant interface most often strands keyboard and screen-reader users.

- **UI-G22** Forms and dialogs: labels programmatically associated with inputs, errors announced and described for recovery, focus managed across modal transitions and route changes.
- **UI-G23** Verification is layered: automated accessibility scans in CI (axe-class tooling representative, catching the mechanical classes) plus scheduled manual audits (screen reader and keyboard-only passes) for Tier 0-1 surfaces; accessibility defects are triaged as functional defects (QA-G8), not cosmetic backlog; a current, accurate accessibility statement is published and maintained.

The split matters for audit planning, because the two layers catch different failure classes:

| Failure class | Automated scan | Manual pass |
| --- | --- | --- |
| Missing alternatives, mislabeled inputs, contrast failures | caught | confirms complex cases |
| Keyboard operability, focus order and visibility | partial, per page | required |
| Screen-reader announcements and comprehension | not caught | required |
| Plain language, meaningful link text | not caught | required |

The published accessibility statement (UI-G23) is part of the conformance evidence, not a formality: it records what conforms, what is known not to, and the feedback route for users who hit a barrier - the document procurement reviewers and complaint handlers ask for first.

- **UI-G24** Inclusive content design: plain language, consistent navigation and predictable patterns, meaningful link text ("read the migration guide", never "click here").
- **UI-A6 - Retrofit accessibility.** Attempting to add accessibility after launch; it is architecture (UI-P3) - semantic structure, focus management, and token-level contrast are design-time decisions.

The catalog of accessibility mandates by jurisdiction - the EAA and its member-state surveillance, the ADA environment, Section 508, and the per-regime standards behind **UI-G18**'s legal-mandate framing - is Volume 20 (companion research report, advisory, §8.3); it identifies which mandates bind a given market and yields to the statements of this volume on any conflict.

# 7. Browser Security and Privacy

The browser is the one runtime where the attacker controls the input, shares the execution context, and can read the source: client-side code ships to whoever asks, runs alongside untrusted third-party content, and stores state on a device the operator does not control. Server-side trust assumptions - private memory, a controlled environment, authenticated callers only - do not hold there, so Vol 3's rules apply with UI-specific mechanics. The statements below cover output encoding and browser defenses (UI-G25), credential storage (UI-G26), third-party script governance (UI-G27), and the privacy-law layer (UI-G28).

- **UI-G25** Browser output follows context-aware encoding (SC-G8 applied to HTML/attribute/URL/JS contexts) with a Content Security Policy as defense in depth; state-changing requests carry CSRF defenses; `target=_blank` links use rel noopener - the browser is an attack surface with Vol 3 rules.

Context-aware encoding (UI-G25) is not a formality: the same string is inert as HTML text, executable inside a script context, and an attribute-breakout inside a quoted attribute or URL - which is why per-context encoding is the rule and hand-concatenated markup the defect (SC-G8). CSP earns its place as defense in depth because at scale, encoding mistakes are a matter of when, not whether.

- **UI-G26** Token and credential storage follows the declared policy: sensitive tokens favor httpOnly cookies or memory-with-refresh patterns over web storage where exfiltration risk matters (SC-G14 spirit); nothing sensitive lands in URLs, logs, or analytics payloads (CH-G3, CH-G9).

Third-party scripts deserve the dependency framing **UI-G27** gives them: a tag with document-level access is code executing with the page's full privileges, updated by a vendor without review - a supply-chain channel aimed directly at the user's session (Vol 2's dependency posture applied at the tag level).

- **UI-G27** Third-party scripts are inventory-governed: each is a dependency (Vol 2 - owner, tier, justification), integrity-checked (SRI representative), loaded lazily, and reviewed for the data it exfiltrates; an unaccounted tracker is treated as a data-incident, not a marketing convenience (CH-G9).

Privacy (UI-G28) is the other half of the same surface: the browser is where data collection becomes visible to the person it describes, and where lawful-basis and minimization duties (SC-G34, SC-G17) meet consent UX. Consent flows are interfaces with legal consequences - a dark pattern is simultaneously a privacy violation, a trust defect, and an enforcement target.

- **UI-G28** Privacy UX is lawful by design: consent flows aligned to lawful-basis requirements (SC-G34), cookie/tracking hygiene with real opt-outs, no dark-pattern consent, and analytics configured for data residency and minimization (SC-G17).

The representative incident behind **UI-A7**: a marketing tag added without review doubles page weight, breaks the CSP that took weeks to tune, and ships page context to a third party - which is why the anti-pattern is a compounding of security, privacy, and performance debt, not a hygiene story.

- **UI-A7 - The tracker pile.** Marketing tags accumulating past governance until page weight, privacy posture, and CSP all suffer. Remedy: UI-G27 inventory plus periodic removal review (SE-G2 discipline at the tag level).

# 8. Testing the UI

UI tests inherit every difficulty of the layers beneath them - asynchrony, environment variance, data setup - and add two of their own: assertions about pixels and assertions about interaction, both unusually good at producing flakes. Layering (UI-G29) exists to keep the expensive, brittle tier small, with Vol 10's justification discipline (Section 6) applying unchanged, and the hygiene rules (UI-G30) target the two canonical flake sources: selectors coupled to styling, and waits guessed as durations.

- **UI-G29** UI testing is layered like all testing (QA-G2): component tests as the fast majority, visual regression on design-system components and key pages, E2E restricted to critical user journeys (Vol 10, Section 2.5), accessibility scans per UI-G23, and a browser/device matrix chosen from real user analytics - not every browser ever shipped.
- **UI-G30** UI test hygiene: stable purpose-built selectors (UI-G3), deterministic waits driven by state rather than sleep, per-run data isolation, and viewport-independent assertions where design allows (QA-G29 companion).

Visual regression is placed on design-system components and key pages deliberately: diffing every page produces noise from incidental pixel changes, while diffing the component library catches exactly the changes that propagate everywhere.

- Client performance tests (bundle budgets, render-path audits) run in CI as gates (QA-G16) so regressions block merge like functional failures (SE-G24 applied to experience).

# 9. Agent Adherence Checklist

- [ ] UI-C1 Changed journeys have designed loading/empty/error/success states (UI-G1).
- [ ] UI-C2 Design-system components used, or extensions contributed with contract, docs, and tests (UI-G2).
- [ ] UI-C3 Naming grammar followed: components, semantic tokens, CSS classes, test selectors (UI-G3).
- [ ] UI-C4 State tiers declared; no shadow server-state copies; URL state restorable (UI-G9, UI-G10).
- [ ] UI-C5 Authorization unchanged server-side; client checks treated as UX only (UI-G10).
- [ ] UI-C6 Experience budgets verified: user-centric metrics + bundle budgets in CI (UI-G14, UI-G15).
- [ ] UI-C7 Semantic HTML, keyboard operability, contrast, and focus behavior verified; scans pass (UI-G19, UI-G20, UI-G21).
- [ ] UI-C8 Strings externalized; RTL and locale formats intact (UI-G6).
- [ ] UI-C9 Output encoding, CSP, CSRF, and token-storage policy respected (UI-G25, UI-G26).
- [ ] UI-C10 Third-party scripts and trackers inventoried, gated, and lawful (UI-G27, UI-G28).
- [ ] UI-C11 Tests added at the right layer with stable selectors; no sleep-based waits (UI-G29, UI-G30).
- [ ] UI-C12 All deviations recorded with rationale and expiry (Vol 0, Section 3.3).

# 10. Extensibility and Cross-References

- New interface paradigms (voice, conversational UI, AR/VR, embedded webviews, agentic UI where AI acts as the interface layer) extend Sections 3-4 additively: journey-designed states, token-based design systems, tiered state, and standards-based accessibility are the constants. AI-mediated interfaces connect to Vol 7 (AI-G7 output contracts; SC-G30 injection resistance at the UI boundary).
- **Cross-references:** code craft, naming, and documentation - Vol 1; component boundaries and quality attributes - Vol 8; browser attack surface and data protection - Vol 3; UI test layers and gates - Vol 10; frontend delivery pipelines - Vol 9; hosting, CDN, and edge - Vol 4; UI dependency supply chain - Vol 2; precedence and exceptions - Vol 0.

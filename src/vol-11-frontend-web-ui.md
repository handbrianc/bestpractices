# 1. Scope

This volume governs frontend and web UI engineering: interface design practice, component and state architecture, web performance, accessibility, browser security and privacy, and UI verification. It is framework-agnostic; React, Vue, Svelte, Angular, Solid, and their ecosystems are representative instances of durable patterns.

- Interfaces are where the product meets its users; every quality attribute in Vol 8 terminates in something a person can see, touch, or wait on. UI work therefore follows the full series (code craft - Vol 1, boundaries - Vol 8, security - Vol 3, gates - Vol 10, delivery - Vol 9) with the additions here.
- Load this volume for: page/component work, design-system work, UI state or routing changes, performance-sensitive frontend work, accessibility work, and any user-facing surface change.

# 2. Principles

- **UI-P1 - The interface is the product; design from user tasks.** Screens are composed from user journeys and jobs-to-be-done, not from component plumbing; UX decisions are engineering decisions with explicit quality attributes (AR-P1 applied to experience).
- **UI-P2 - Performance is a felt feature.** Users experience every delay, jank, and layout shift directly; budgets are set at the experience layer and enforced like any other quality budget (SE-P7).
- **UI-P3 - Accessibility is a baseline requirement, not an enhancement.** Interfaces are built to standards (WCAG as the representative standard) from the first commit and verified continuously; retrofit is the failure mode (QA-P1 applied).
- **UI-P4 - State is the central engineering problem of UIs.** Every piece of state has a declared owner, tier, and mutation path; undefined state ownership is the root of most UI defects.
- **UI-P5 - Progressive enhancement and graceful degradation.** Core function survives constraint - slow networks, old browsers, failed third parties, missing JavaScript where feasible - by design, not accident (CH-P9 at the interface).

# 3. UI Design Practice

## 3.1 Design as Engineering

- **UI-G1** Every user journey defines its complete state set: loading, empty, partial, error, success, and recovery - each designed deliberately. A beautiful happy path with an undesigned error state is an unfinished feature (CH-P9 at the UI layer).
- **UI-G2** The design system is a product: design tokens (color, type, spacing, motion) plus versioned components, each with a contract, documentation, tests, an owner, and a deprecation path (AR-G3 applied to UI; SE-G16 for component APIs). Tokens are the API of the visual language.
- **UI-G3** Naming conventions for UI artifacts follow one documented grammar: components are PascalCase nouns describing the domain object (`InvoiceCard`, `PaymentForm`); design tokens are semantic, not value-based (`color-surface-raised`, `space-4`, never `blue-500`), so themes change without renames; CSS classes follow the chosen convention (BEM-like or CSS-modules as representative) consistently; test selectors are stable, purpose-built attributes (`data-test-id`) decoupled from styling and structure.
- **UI-G4** Forms follow an explicit validation model: when validation runs (on-blur/on-submit policies), inline errors tied to the field with recovery guidance, input preserved on failure, and progress feedback for long operations; optimistic updates occur only with designed rollback and reconciliation (SE-G11 at the UI).
- **UI-G5** Responsive and adaptive behavior is designed mobile-first with fluid layout, adequate touch targets, and content parity across viewports; breakpoints are tokens, not ad-hoc pixel values.
- **UI-G6** Internationalization readiness is structural: all user-visible strings externalized and keyed by meaning, layouts tolerant of text expansion and RTL direction, locale-aware dates/numbers/currency at the presentation edge (SE-G10), and no concatenated or re-ordered message fragments that break translation.
- **UI-G7** Perceived performance is engineered: skeleton screens, optimistic patterns, prefetching, and progressive image loading are chosen deliberately per flow and measured (UI-P2); spinners are the last resort, not the default.
- **UI-A1 - The mega-component.** A 500-line component mixing layout, fetching, state, and presentation. Remedy: UI-G8 composition plus state-tier separation (UI-G9).
- **UI-A2 - Framework-of-the-week churn.** Rewrites for novelty, resetting the design system and team knowledge each cycle. Remedy: framework choices are AR-significant decisions (Vol 8, AR-G13) with migration evidence, not fashion.

## 3.2 Agentic UI Generation

- **UI-G31** Generated interfaces consume the design system as a contract: agent-generated UI binds to design tokens and versioned components (UI-G2) and never invents values outside them; a generated screen introducing a new color, spacing value, or component outside the system is a defect, and the fix is the system, not the screen (Vol 7 AI-G7 output contracts at the UI layer; the companion HCD volume's Sections 17-19 (Vol 18) are the advisory context on agentic authoring tooling).
- **UI-G32** Generated UI passes the same gates as human-built UI: journey state completeness (UI-G1), accessibility conformance (Section 6), experience budgets (UI-G14), and a critique gate before merge - automated design critique where available, human design review for Tier 0-1 surfaces; generation speed never lowers the acceptance bar (CH-G8 evidence; QA-G16 gates).
- **UI-A8 - The generated sprawl.** Screens generated faster than the design system evolves, drifting into one-off patterns nobody owns. Remedy: UI-G31 contract binding; recurring generated patterns drive design-system evolution through UI-G2's product discipline, not screen-local exceptions.

# 4. UI Architecture

- **UI-G8** Components are small, composable units with typed prop contracts (SE-P4), unidirectional data flow, and isolated side effects; rendering stays pure with respect to its inputs, and I/O lives at named edges (SE-G1, SE-G29 applied to UI).
- **UI-G9** State is tiered explicitly, per application: **server-state cache** (fetched data with freshness and invalidation rules), **application state** (cross-view business state in a store), **URL state** (location, filters, view modes - shareable and restorable), and **transient component state** (local interaction). Each tier has one owner and one mutation path; shadow copies of server state in local stores are prohibited (DA-G21 coherence rules applied to UI caches).
- **UI-G10** The URL is the source of truth for location: every meaningful view is deep-linkable, back/forward behaves correctly, and navigation guards exist for UX only - **authorization is enforced server-side** (SC-G11); client checks are interface, never the boundary.
- **UI-G11** Rendering strategy is a per-page-class decision, recorded: client-rendered, server-rendered, statically generated, or island/partial hydration - justified by measured TTFB/interactivity needs and SEO requirements, not default (CH-P7).
- **UI-G12** Code splitting and lazy loading follow usage: route-level splitting by default, heavy components on demand, and no speculative pre-loading of everything (CH-A7); hydration cost is measured and budgeted like any runtime (UI-P2).
- **UI-G13** Frontend dependencies follow the full supply-chain discipline of Vol 2 (pinned, scanned, tiered); the UI package ecosystem carries elevated risk from transitive npm-class trees and is reviewed accordingly (DS-G3, DS-G16).
- **UI-A3 - The state monolith.** One global store absorbing server cache, URL state, and transient UI state until mutations become unknowable. Remedy: UI-G9 tier separation.
- **UI-A4 - Client-side authorization theater.** Hidden routes/menu items as "security". Remedy: UI-G10 server enforcement; client hides are UX polish only.

# 5. Web Performance

- **UI-G14** Experience budgets are set per page class using user-centric metrics - Core Web Vitals as the representative standard (loading responsiveness, interactivity, visual stability) - and enforced in both CI (lab audits, Lighthouse-class) and production (field/RUM data); lab-only optimization is optimization of the wrong thing (CH-G8 evidence rules applied to UX).
- **UI-G15** Bundle discipline: per-route JavaScript budgets enforced in the pipeline (QA-G16 commit/merge gates); dependency additions weigh their bundle cost (Vol 2 evaluation includes size); dead code and unused polyfills pruned on cadence.
- **UI-G16** Asset engineering: images served in modern formats with reserved dimensions (layout stability), fonts subset with deliberate loading strategy, static assets content-hashed and immutable-cached at CDN/edge (Vol 4 hosting and IR-G13), HTTP caching semantics correct per resource class.
- **UI-G17** The render path is engineered: render-blocking resources minimized, third-party scripts gated and lazy-loaded (Section 7), long tasks broken up, and interaction latency budgeted - a page that renders fast but locks up on tap fails its budget.
- **UI-A5 - Score theater.** Chasing lab scores while field experience degrades (device/network diversity ignored). Remedy: UI-G14 dual measurement with field data as the source of truth.

# 6. Accessibility

- **UI-G18** The conformance baseline is WCAG (2.2 Level AA as the representative standard) for all user-facing UI; legal mandates derived from such standards (ADA-class litigation risk, Section 508, the European Accessibility Act / EN 301 549 - representative drivers) make accessibility a **compliance requirement, not a preference** (Vol 3, SC-G34 legal posture applied to interfaces). Accessibility obligations are tracked like security requirements: owned, tested, and evidenced.
- **UI-G19** Semantic HTML first: native elements and landmark structure before any ARIA; ARIA only where semantics are genuinely insufficient, and never as repair for wrong markup (the first rule of ARIA is not to use it).
- **UI-G20** Keyboard operability is complete: every interactive element reachable and operable, no focus traps without designed exits, visible focus indicators preserved (removing outlines without replacement is a defect), and logical tab order matching visual order.
- **UI-G21** Perceivability: contrast ratios per standard, information never conveyed by color alone, text alternatives for meaningful media, reduced-motion preferences honored, and dynamic updates announced via deliberate live-region usage.
- **UI-G22** Forms and dialogs: labels programmatically associated with inputs, errors announced and described for recovery, focus managed across modal transitions and route changes.
- **UI-G23** Verification is layered: automated accessibility scans in CI (axe-class tooling representative, catching the mechanical classes) plus scheduled manual audits (screen reader and keyboard-only passes) for Tier 0-1 surfaces; accessibility defects are triaged as functional defects (QA-G8), not cosmetic backlog; a current, accurate accessibility statement is published and maintained.
- **UI-G24** Inclusive content design: plain language, consistent navigation and predictable patterns, meaningful link text ("read the migration guide", never "click here").
- **UI-A6 - Retrofit accessibility.** Attempting to add accessibility after launch; it is architecture (UI-P3) - semantic structure, focus management, and token-level contrast are design-time decisions.

# 7. Browser Security and Privacy

- **UI-G25** Browser output follows context-aware encoding (SC-G8 applied to HTML/attribute/URL/JS contexts) with a Content Security Policy as defense in depth; state-changing requests carry CSRF defenses; `target=_blank` links use rel noopener - the browser is an attack surface with Vol 3 rules.
- **UI-G26** Token and credential storage follows the declared policy: sensitive tokens favor httpOnly cookies or memory-with-refresh patterns over web storage where exfiltration risk matters (SC-G14 spirit); nothing sensitive lands in URLs, logs, or analytics payloads (CH-G3, CH-G9).
- **UI-G27** Third-party scripts are inventory-governed: each is a dependency (Vol 2 - owner, tier, justification), integrity-checked (SRI representative), loaded lazily, and reviewed for the data it exfiltrates; an unaccounted tracker is treated as a data-incident, not a marketing convenience (CH-G9).
- **UI-G28** Privacy UX is lawful by design: consent flows aligned to lawful-basis requirements (SC-G34), cookie/tracking hygiene with real opt-outs, no dark-pattern consent, and analytics configured for data residency and minimization (SC-G17).
- **UI-A7 - The tracker pile.** Marketing tags accumulating past governance until page weight, privacy posture, and CSP all suffer. Remedy: UI-G27 inventory plus periodic removal review (SE-G2 discipline at the tag level).

# 8. Testing the UI

- **UI-G29** UI testing is layered like all testing (QA-G2): component tests as the fast majority, visual regression on design-system components and key pages, E2E restricted to critical user journeys (Vol 10, Section 2.5), accessibility scans per UI-G23, and a browser/device matrix chosen from real user analytics - not every browser ever shipped.
- **UI-G30** UI test hygiene: stable purpose-built selectors (UI-G3), deterministic waits driven by state rather than sleep, per-run data isolation, and viewport-independent assertions where design allows (QA-G29 companion).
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

# Design

## Context

Vol 7 §7.4 owns the Jev/Kev method canonically (`AI-P19` - code enumerates, the judge answers, policy decides; `AI-G58`-`AI-G61` - narrow versioned packs over curated evidence, declared confidence bands, fail-closed, shadow-mode-first, judge never deploys). Two applications exist: `OP-G28` (Vol 9 §3.3, review-attention triage) and `DF-G46` (Vol 12 §2.5, factory typed decisions: proposal triage, review-risk classification, evidence-bundle completeness). The release gate exists as QA-G16 item 5 - checklist evidence, rollback rehearsal currency (OP-C3), error-budget status (OP-G17), UAT sign-off - but no statement says who or what evaluates it, and `DF-G46`'s qualified list omits it. The release stage is Vol 9 Section 3's (`DF-G1`: evidence → reconciled production state via GitOps), and in a dark factory it runs unattended (DF-G9 async approvals, DF-G10 authority matrix, DF-G12 decision-ready escalations) - so the question "which releases clear without waking a human" is live and unanswered. Repo-wide sweep confirms OP maxima P9, G28, A9, C15 and DF maxima P13, G47, A12, C16 - this change takes OP-G29, OP-C16, DF-C17.

## Goals / Non-Goals

**Goals:**

- Answer the question in normative form: a Jev/Kev gate *determines* release-gate outcomes (evaluation + policy routing inside a deterministic envelope) and never *is* the deploying authority (AI-G60 unchanged; promotion authority stays with DF-G10's matrix).
- State the canonical release-gate-triage statement where the release decision's flow is owned (Vol 9 §3.2) and the factory delta where the lights-out operation lives (Vol 12, DF-G46's clause).
- Keep every existing statement canonical: new text points to Vol 7 §7.4 for the method, Vol 10 §9 for gate architecture and evidence bundles, and DF-G9/G10/G12 for the lights-out approval machinery.

**Non-Goals:**

- No restatement or renumbering of Vol 7's method; no new gate checks added to QA-G16's sequence; no new volume; no changes to volumes 1-6, 8, 11, or companions 13-16.
- No change to who holds promotion authority for Tier 0-1: human approval and UAT sign-off remain human; the gate focuses that attention, never replaces it.
- No product naming beyond the established representative-instance convention (Jev/Kev named once, per Vol 7 §7.4's precedent).

## Decisions

1. **Home: Vol 9 §3.2 (GitOps guardrails), not Vol 10 §9.1 and not Vol 7.** Vol 10 owns gate *architecture* (which checks exist, QA-G16) and stays untouched except an additive pointer; the release *decision* is delivery flow, and `DF-G1` routes the release stage to Vol 9 Section 3. Precedent: `OP-G28` sits in the section owning its decision flow (§3.3). Vol 7 stays method-canonical - the new statement cites §7.4 and restates no method.
2. **Role wording: "determines whether the release gate passes and where attention goes" - never authority transfer.** This is the precise answer to "can Jev/Kev determine release gates?": determination = typed evaluation + deterministic policy routing (AI-P19's pattern); deployment authority remains DF-G10's. The statement hard-codes: pack read from the base revision (AI-G58, so a release cannot relax its own gate), fail-closed routing (AI-G60), Tier 0-1 human approval and UAT sign-off always human, never overrides red checks, never waives a check.
3. **Numbering: OP-G29, OP-C16, DF-C17.** Next unused per class, verified repo-wide immediately before writing; strictly additive; no existing statement renumbered or reworded beyond additive pointer extensions named in the tasks.
4. **Tier routing mirrors OP-G28.** Tier 2-3: clear answers proceed to promotion on the GitOps path (OP-G7) where the delegated-authority matrix allows; uncertain band, red signal, or Tier 0-1: escalate decision-ready (DF-G12) into DF-G9's approval queue. The distinct-from-OP-G28 note is stated explicitly: promotion PRs still receive review triage; OP-G29 owns the release-gate evaluation over runtime and release evidence, not diff review.
5. **Factory delta rides DF-G46 rather than a new DF statement.** The composition rule ("component controls live in their owning volumes, never duplicated") forbids restating the gate in Vol 12; what Vol 12 owns is the lights-out delta - which releases clear unattended, which wake a human - so DF-G46 gains the qualified-list entry plus one lights-out clause. DF-C17 carries the adherence line.
6. **Charter and Vol 7/Vol 10 touches are map-only additive pointers** (§2.1 Volume 9 entry, §7.1 loading route, §7.4 intro's application list, §10 cross-references, QA-G16 item 5 tail) - same precedent as the stage-model-economics change.

## Risks / Trade-offs

- [Judgment gate read as rubber-stamping releases] → The statement hard-codes fail-closed, never-waive, never-override, Tier 0-1 human hold, and gating authority earned per AI-G61 (shadow first, labeled evidence); DF-G46 keeps AI-G30's expansion gate so cheap judgment does not silently acquire more release decisions.
- [Overlap with OP-G28 - the promotion PR also receives review triage] → Scoped explicitly: OP-G28 triages diff review; OP-G29 evaluates the release gate over the release evidence packet (checklist, rollback currency, error budget, drift, deploy-gate results, risk-class consistency). One PR can pass both.
- [Unprovisioned gates leave today's behavior unchanged] → "Where provisioned" wording keeps the statement opt-in per factory, with shadow-mode-first as the adoption path; a factory that never provisions keeps human evaluation of the item-5 checks.
- [Numbering collision if OP/DF statements land concurrently from another change] → Tasks re-run the next-unused sweep immediately before writing; edits are strictly additive.

## Migration Plan

Not applicable - documentation-only, additive. Rollback is `git revert` of the change's edits; identifiers introduced by a reverted change are not reused until the next change re-verifies next-unused numbers.

## Open Questions

None. Placement is dictated by the composition rule and the release stage's owning section; numbering is mechanical; the spec delta pins the factory relationship.

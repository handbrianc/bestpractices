# Design

## Context

The corpus states the *normative posture* for legal and regulatory compliance in two places: Vol 3 §2.3 (SC-G34 obligations-identified-tracked-evidenced, SC-G35 privacy-by-design, SC-G36 regulated-data handling, SC-G40 AI regulation, SC-A2 compliance-as-paperwork) and Vol 11 (UI-G18 accessibility mandates, UI-G28 privacy UX). What the corpus lacks is the *identification layer* those statements presume: a collated account of which obligations attach to internet-accessible applications, in which jurisdictions, with which deadlines. Volumes 16-19 establish the companion class for exactly this kind of long-form research content: advisory, no identifiers, preserved subject to registered corrections. Research for this change was collected in four web-verified lanes (US; EU/UK; APAC + Canada/LATAM/MENA/Africa; cross-cutting mechanics), dated 2026-12-04, saved under `/tmp/opencode/compliance-research/`.

## Goals / Non-Goals

**Goals:**
- One companion volume that answers, for any internet-accessible application: what legal/compliance obligations exist (US + international), when they attach (triggers, thresholds, extraterritorial reach), and what each demands of engineering (features, endpoints, processes, evidence).
- Obligations land in a form the dark factory (Vol 12) can execute: per-work-item obligation instantiation, pipeline-evidence gates, and provenance duties for machine-generated content — by citation to owning statements, not restatement.
- Charter/spec/AGENTS.md wiring so agents route legal/regulatory questions to Vol 20 as advisory context without touching the identifier scheme.
- Per-entry currency marking (dates + sources) so the report ages gracefully under the registered-correction mechanism.

**Non-Goals:**
- No new statement identifiers, domain codes, or charter class changes; no edits to any existing numbered statement; no restructuring across files.
- Not legal advice; no jurisdiction-by-jurisdiction legal interpretation beyond what primary sources state; no compliance certification claims (charter §1.3).
- No deep coverage of sector regimes a typical internet app can assume away (DORA, ITAR, FISMA/FedRAMP) beyond applicability triggers.

## Decisions

1. **Companion research report, not a statement volume.** Alternative considered: a new statement volume 20 with a new charter domain code (e.g., `LC`). Rejected: the identifier scheme would need a charter amendment, the normative guidance is already canonically owned by SC-G34/SC-G35/SC-G36/SC-G40 and UI-G18 (restating it would violate the exactly-one-owner rule), and jurisdiction inventories are fast-aging facts — the wrong material for dense normative statements. The companion class carries collated evidence and method, not compliance targets (charter §2.5).
2. **Numbering: Volume 20 appends to the companion block (16-19 → 16-20)** per the charter's "new volumes append to their class block" rule. No renumbering of anything.
3. **Report structure mirrors the research lanes**, unified under one obligation-oriented frame: (1) how obligations attach to engineering (the trigger model); (2) US federal + state; (3) EU/EEA; (4) UK; (5) Asia-Pacific; (6) Canada/LATAM; (7) Middle East/Africa; (8) cross-cutting mechanics (breach matrix, transfers, accessibility, payments, marketing, content/IP, platform rules, governance artifacts); (9) per-region launch checklists + universal obligation register; (10) maintenance/currency note; (11) source register.
4. **Every law entry carries the same anatomy**: official name + jurisdiction; applies-when (triggers, thresholds, extraterritoriality); engineering-observable obligations; penalties; status/effective dates as of 2026-12; source URL. This is the report's internal review structure and makes registered corrections surgical.
5. **Currency policy**: every entry dated; a maintenance note states the decay profile (legal facts age in months) and routes changes through the registered-correction mechanism rather than silent edits; statuses verified 2026-12 against primary sources (EUR-Lex, Ofcom, ICO, FTC, OAIC, CAC, MeitY, PCI SSC, ENISA, etc.).
6. **Statement-volume pointers are purely additive**: one narrative line in Vol 3 §2.3 and one in Vol 11 §6 citing Vol 20 by volume number (companion citations by number are an established pattern, e.g., Vol 11's HCD reference). Companion citations by volume number are spec-recognized; no statement text is modified.
7. **Not-legal-advice boundary** stated in the report's front matter and in the charter-adjacent descriptions: obligations are engineering inputs; counsel owns legal interpretation.
8. **Dark-factory applicability is explicit, by pointer.** The dark factory (Vol 12) is the corpus's executor of change to internet-facing products, so the obligations are only actionable if its stages can consume them. Vol 20 therefore carries a dedicated dark-factory applicability section covering both directions: the factory as *producer* (each work item's surfaces — payments, consent, age, geo, UGC, AI content — map to the obligations binding them, with the evidence the pipeline must produce, per SC-G34's evidence-by-pipeline mechanism realized in Vol 12's stage contracts; machine-generated content shipped to end users carries provenance per SC-G40) and the factory as *data handler* (agent-context personal data under CH-G9, egress under SC-G47, test data under QA-G5). Vol 12 §10's composition map gains one additive line routing shipped-product legal/regulatory obligations through Vol 3 §2.3 (normative) to Vol 20 (advisory catalog). Alternative considered: a DF-statement change — rejected: it would restate SC-G34/SC-G40 (violating single ownership) and expand scope beyond the research mandate; the pointer plus the report section is the additive, single-owner-conformant route.

## Risks / Trade-offs

- [Legal currency decay — statutes and enforcement statuses shift monthly] → every entry dated 2026-12 with source URL; maintenance section declares the decay profile; corrections flow through the registered-correction mechanism (charter §2.5), never silent edits.
- [Overbreadth — trying to be a lawyer's treatise] → scope fixed to obligations observable in engineering (consent flows, DSAR APIs, breach clocks, age gates, geo-gating, logs, SBOM); sector regimes named only as applicability triggers.
- [Apparent conflict with statement volumes] → advisory status + statement-volume precedence (charter §2.5); the report cites SC-G34/SC-G35/UI-G18 as the normative owners rather than restating them as rules.
- [Pending-reform churn (EU Digital Omnibus, UK CSR Bill, US state-wave continuation)] → report marks proposal-stage items explicitly as "not law" and records the pending direction, so readers do not build to drafts.
- [Volume size] → per-law anatomy keeps entries scannable; jurisdiction detail lives in its region section, mechanics live once in the cross-cutting section with cross-references instead of duplication.

## Migration Plan

Documentation-only change; no runtime migration. Apply order: write `src/vol-20-legal-regulatory-compliance.md` → charter edits (§2.1, §2.5, §7.1) → Vol 3 §2.3, Vol 11 §6, and Vol 12 §10 additive pointers → `AGENTS.md` series description and loading map → verify cross-references and markdown → `openspec validate --all`. Rollback is a revert of the applied commits.

## Open Questions

None — the research lanes fill the content; placement and wiring are decided above.

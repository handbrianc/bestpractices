# Proposal: Add legal and regulatory compliance companion volume

## Why

The series carries the normative posture for legal and regulatory compliance — Vol 3 §2.3 states obligations as engineering requirements with owners and evidence (SC-G34, SC-G35, SC-G36, SC-G40), and Vol 11 carries the accessibility mandates (UI-G18) and privacy UX (UI-G28) — but it carries no collated account of *which* obligations attach to internet-accessible applications, *where* they attach, and *what each demands of engineering*. That identification layer is what SC-G34's first clause ("identified, tracked") presumes. The jurisdiction surface is also moving fast: 2025-2026 brought the European Accessibility Act into application, the EU Data Act and AI Act waves, UK Online Safety Act enforcement, a US state-privacy and minors-law wave, China's AI-labeling measures, and India's DPDP rules — none of which the corpus currently inventories.

## What Changes

- Add **`src/vol-20-legal-regulatory-compliance.md`** as a new **companion research-report volume** (advisory, non-normative, no `{Domain}-{Class}{Number}` identifiers, subject to the charter's registered-correction mechanism) collating the obligations of internet-accessible applications:
  - Jurisdiction catalog: United States (federal + state), European Union/EEA, United Kingdom, Asia-Pacific, Canada/LATAM, Middle East/Africa — per law: applicability triggers (incl. extraterritorial reach), engineering-observable obligations, penalties, effective dates, sources.
  - Cross-cutting mechanics: breach-notification matrix, cross-border transfer mechanisms, accessibility standards, payments (PCI DSS/SCA), marketing and consent regimes, content/IP safe harbors, platform-store rules, governance artifacts engineering must support (RoPA, DPIA, DPO/local representatives, DSAR workflows, retention, age assurance, geo-restriction).
  - Per-region launch checklists and a universal engineering-obligation register (obligation → laws → engineering surface → evidence).
  - **Dark-factory applicability**: how the obligations instantiate in machine-authored change — per-work-item obligation mapping with pipeline-evidence gates (SC-G34's evidence-by-pipeline realized in Vol 12's stage contracts), provenance/disclosure duties for machine-generated content shipped to end users (SC-G40 cited), and the factory's own data-handling duties (CH-G9, SC-G47, QA-G5 cited, not restated).
  - Currency-decay and maintenance note (obligations dated 2026-12; report is not legal advice).
- **Charter (Vol 0) additive:** §2.1 volume map names Volume 20 (companion class block extends 16-19 → 16-20); §2.5 companion-volume class covers it; §7.1 loading map routes legal/regulatory/jurisdiction-compliance questions to Vol 20 as advisory context.
- **Vol 3 §2.3, Vol 11 §6, and Vol 12 §10: additive pointers only** — one narrative line each citing Vol 20 as the jurisdiction catalog behind SC-G34/UI-G18 and, in the factory's composition map, routing shipped-product compliance obligations through Vol 3 §2.3 (normative) to Vol 20 (advisory catalog); no existing statement touched, purely added lines per the section-narrative requirement.
- **Library spec:** series requirement extended twenty volumes (0-19) → twenty-one (0-20); companion-class and charter-map requirements extended to Volume 20; one new requirement charters the compliance companion volume and its advisory boundary.
- **`AGENTS.md`:** series description and the agent loading map updated to match.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `best-practices-library`: *Volume series present under src* — the series extends from twenty volumes (0-19) to twenty-one (0-20): volumes 0-15 remain normative statement volumes, 16-20 are companion volumes; the complete-series scenario enumerates the new compliance report.
- `best-practices-library`: *Companion documents are advisory* / *Charter maps and routes the companion volumes* — the companion class and the charter's maps extend to Volume 20 (a companion authored 2026-12, subject to the same registered-correction mechanism rather than the supplied-report preservation rule).
- `best-practices-library`: new requirement *Legal and regulatory compliance companion volume is chartered and present* — pins the file, its scope (jurisdiction catalog, cross-cutting mechanics, checklists, obligation register, dark-factory applicability section, source register), the advisory/no-identifiers boundary, and that the charter's volume map, companion class, and loading map each reference Volume 20.

## Impact

- **Files added:** `src/vol-20-legal-regulatory-compliance.md`.
- **Files edited:** `src/vol-00-charter.md` (§2.1 volume map, §2.5 companion class, §7.1 loading map), `src/vol-03-security-practices.md` (§2.3 additive narrative pointer only), `src/vol-11-frontend-web-ui.md` (§6 additive narrative pointer only), `src/vol-12-dark-factory.md` (§10 composition map, additive narrative pointer only), `AGENTS.md` (series description, loading map), `openspec/specs/best-practices-library/spec.md` (delta applied at archive).
- **Not edited:** statement volumes other than the two pointer lines above; companion volumes 16-19 (byte-fidelity constraint); no identifier is added, changed, or deprecated anywhere.
- **Compatibility:** additive per charter §3.4 — companion volumes carry no statement identifiers, so the identifier scheme is untouched; no **BREAKING** changes.
- **Consumers:** agents mapping tasks at intake (charter §7.1) load Vol 20 as advisory context for legal/regulatory questions; dark-factory stage agents (Vol 12) resolve shipped-product compliance obligations through the §10 composition map to Vol 3 §2.3 (normative) and Vol 20 (advisory catalog); Vol 3 §2.3 and Vol 11 §6/§7 statements remain the normative owners — on any conflict, statement volumes govern per charter §2.5.
- **Evidence base:** four research lanes web-verified as of 2026-12 (US federal/state; EU/UK; APAC + Canada/LATAM/MENA/Africa; cross-cutting mechanics), each law entry carrying a source URL; consolidated in the report's source register.
- **Explicit limit:** the report is an engineering input, not legal advice; normative force stays with the statement volumes it supports.

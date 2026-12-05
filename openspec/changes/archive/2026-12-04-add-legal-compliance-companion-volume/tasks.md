# Tasks

## 1. Companion volume content (`src/vol-20-legal-regulatory-compliance.md`)

- [x] 1.1 Write front matter (title, compiled 2026-12, method = web research across regulator/primary sources, scope table) and Section 1 "How obligations attach to engineering" (the trigger model: serving/targeting a jurisdiction, data classes, feature triggers — payments, UGC, accounts/minors, AI, health) with the not-legal-advice boundary; verify the section's trigger list covers every trigger theme the four research lanes raise
- [x] 1.2 Write the United States section from the US research lane (federal: FTC Act/ROSCA and Negative Option Rule status, COPPA 2025 amended rule, VPPA, DMCA §512, CAN-SPAM, TCPA, INFORM Consumers Act, FTC Health Breach Notification Rule, HIPAA/GLBA/FERPA triggers, encryption export controls + OFAC geo-blocking; states: comprehensive privacy laws in effect through 2026 incl. CCPA/CPRA + CPPA regs, state breach-notification pattern, minors/age-verification laws, state AI laws, auto-renewal laws, biometrics); verify every entry carries name / applies-when / obligations / penalties / status-as-of-2026-12 / source URL
- [x] 1.3 Write the European Union/EEA section (GDPR incl. Art 27 reps and DPF status, ePrivacy cookies, DSA, NIS2, Cyber Resilience Act, Data Act, AI Act with the 2026-12 wave dates, EAA, P2B, Geo-blocking, consumer law, VAT-OSS/eIDAS/DORA one-liners); verify the same per-entry anatomy and that proposal-stage items (Digital Omnibus) are marked not-law
- [x] 1.4 Write the United Kingdom section (UK GDPR + DUAA 2025 changes, PECR, Online Safety Act duties and 2025-2026 enforcement dates, accessibility one-liner, Cyber Security and Resilience Bill note)
- [x] 1.5 Write the Asia-Pacific section (China: PIPL/DSL/NDSMR/CSL, ICP + MIIT app filing, algorithm/genAI/AIGC-labeling rules, cross-border thresholds; Japan APPI + 2026 amendment; Korea PIPA + Sep 2026 amendment; India DPDP Act/Rules phased dates + IT Rules + CERT-In; Australia Privacy Act reforms + NDB + Online Safety Act under-16 ban; Singapore, Indonesia, Vietnam, Thailand, Malaysia, Philippines, NZ, Hong Kong, Taiwan)
- [x] 1.6 Write the Canada/LATAM/MENA/Africa section (PIPEDA + Quebec Law 25/Law 96 + CASL; Brazil LGPD + ECA Digital + AI-bill status; Mexico 2025 LFPDPPP; Saudi PDPL, UAE PDPL, Turkey KVKK, Israel; South Africa POPIA, Nigeria NDPA, Kenya DPA)
- [x] 1.7 Write the cross-cutting mechanics section (breach-notification matrix table; cross-border transfer mechanisms summary; accessibility standards table; payments: PCI DSS 4.0.1 scope/SAQ A eligibility + PSD2 SCA/PSD3 status; marketing consent regime comparison; content/IP: DMCA mechanics + DSA notice-and-action; platform-store rules with de facto force; governance artifacts table; contract baseline; cookie/consent UX legality)
- [x] 1.8 Write the launch checklists (US, EU/UK, APAC, Canada/LATAM/MENA/Africa) and the universal engineering-obligation register (obligation → laws → engineering surface → evidence), each checklist item traceable to a section above
- [x] 1.9 Write the maintenance/currency note (entries dated 2026-12; decay profile; corrections via the charter's registered-correction mechanism; not legal advice) and the consolidated source register; verify every per-law entry's source appears in the register and the volume carries no `{Domain}-{Class}{Number}` identifiers
- [x] 1.10 Write the dark-factory applicability section: producer side — per-work-item obligation mapping (payments, consent, age assurance, geo-restriction, UGC, AI-generated content) with the pipeline-evidence gates each work item must satisfy per SC-G34's evidence-by-pipeline mechanism and provenance per SC-G40; subject side — the factory's own data-handling duties cited from CH-G9, SC-G47, and QA-G5; verify it cites owning statements without restating them and covers both directions of applicability

## 2. Charter wiring (`src/vol-00-charter.md`, additive only)

- [x] 2.1 §2.1: extend the class-block sentence to companion advisory reports (16-20) and add the Volume 20 bullet to the volume map; verify the map enumerates Volume 20 with its topic and companion marking in series order after Volume 19
- [x] 2.2 §2.5: extend the companion-volume class to cover Volume 20 (preserved as authored, same registered-correction mechanism, advisory status); verify the section names Volumes 16-20 consistently
- [x] 2.3 §7.1: add the loading-map row routing legal, regulatory, and jurisdiction-compliance questions to Volume 20 as advisory context; verify the table renders and the row reads advisory-only

## 3. Statement-volume pointers (purely additive narrative lines)

- [x] 3.1 Vol 3 §2.3: append one narrative line citing the jurisdiction catalog (Vol 20) behind SC-G34's identification duty; verify the diff against the prior revision contains only added lines and the citation resolves by volume number
- [x] 3.2 Vol 11 §6: append one narrative line citing the accessibility-mandate catalog (Vol 20); verify the diff is additive-only and the citation resolves
- [x] 3.3 Vol 12 §10: append one narrative line to the composition map routing shipped-product legal/regulatory obligations through Vol 3 §2.3 (normative) to the Vol 20 catalog; verify the diff is additive-only and the citation resolves

## 4. Repository instructions update

- [x] 4.1 `AGENTS.md`: update the series description to twenty-one volumes with Volume 20 named as the legal/regulatory compliance companion report, and add the matching row to the agent loading list; verify the described layout matches `src/` and the charter

## 5. Final verification

- [x] 5.1 Cross-reference sweep: every statement-identifier citation inside Vol 20 (SC-G34, SC-G35, SC-G40, CH-G9, SC-G47, QA-G5, UI-G18, etc.) resolves to its owning volume with matching meaning, and the new Vol 3/Vol 11/Vol 12 pointers resolve to `src/vol-20-legal-regulatory-compliance.md`
- [x] 5.2 Run `openspec validate --all`; verify markdown renders correctly and document links resolve to real files

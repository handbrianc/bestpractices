# Design

## Decisions

### 1. Correction class: clarification, not deprecation

Charter Section 3.4 makes MINOR = "additive statements and clarifications" and MAJOR = changes that "alter precedence, classes, or the adherence protocol" (illustrated by "changing what an existing identifier means"). Every statement-text edit in this change preserves the statement's **intent and force** - the obligation it places on practitioners - while correcting an invalidated mechanism, term, or anchor:

- **AI-G5** keeps its rule (control non-determinism where it matters; verify outputs); the invalidated mechanism (sampling-parameter tuning as a general lever) is replaced by the surviving ones (snapshot pinning, structural constraint).
- **OP-G1** keeps its rule (measure delivery health with the DORA set as representative standard, as trends, never scores); the set itself evolved upstream (rename 2023, fifth metric 2024) - the statement tracks the standard it cites.
- **QA-G2 / QA-G43** keep their rules (deliberate balance; contracts not drifting from their source); the reword adds the contested-framing nuance the audit found missing.
- **DF-G36** keeps its rule (bounded, versioned class set with declared cost-of-delay); "investigative" → "intangible" corrects a term of art to the canon it cites.
- **DA-G5 / IR-G38** keep their rules (restorable backups); immutability makes the intent (backups survive compromise of the primary estate) explicit rather than new.
- **IR-G30** corrects a factual claim about what PSS covers; the enforcement intent (resource specs enforced at admission) is unchanged - only the mechanism's home moves.
- **SC-G40** gains operative dates; the tracking obligation is unchanged.
- **AI-G86/87/88, AI-G85** gain conditionality and interaction nuances; their core rules stand.

**Rule for apply:** if a fix is found to change what a statement *directs* (not just what it cites or how it is achieved), stop on that item and record it for a deprecate-and-replace decision instead of editing in place. No such case is identified at proposal time; the series takes a MINOR version step.

### 2. Companion volumes: inline replacement per maintainer decision

Byte-fidelity preservation was the anchor while companions were treated as immutable supplied artifacts. The maintainer decision of 2026-12-04 replaces that: **false statements are replaced inline and offending content removed** - no corrigenda apparatus, original wording not retained. The preservation requirement is modified accordingly ("content-faithful except registered corrections"), and the charter's Section 2.5 and volume-map bullet are amended to state the same mechanism so charter and spec do not diverge. Guardrails kept: edits confined to registered passages; no restructuring, restyling, or unregistered changes; the conflict-resolution scenario ("resolving a conflict never requires modifying a companion volume") still holds - precedence conflicts are resolved by the ladder, corrections by ratified register, and the two paths stay distinct.

### 3. One new identifier, everything else prose

The audit found exactly one missing *rule* (agent egress control) - it becomes **SC-G47**, the next unused number in the SC-G domain (SC-G46 was taken by the round-2 gap-closing change; verified against the corpus at apply). All other additions are unnumbered provisions, extension notes (the charter's Section 3.4 mechanism for technology sections: Kafka 4.0 in Vol 6, MCP pinning in Vol 7), table rows, or register corrections - no new numbers, so no checklist items are added under the round-2 convention (Vol 3's checklist is thematic/selective and gains no SC-C item; Vol 2's checklist maps guardrails one-to-one and gains none because the slopsquatting gate is a provision, not a guardrail).

### 4. Verification anchors (first-party, verified during the audit)

Apply should not re-research; these were verified against primary sources:

- Anthropic API removed `temperature`/`top_p`/`top_k` 2026-10-21 (400 on any value, every model); Opus-5-era guidance warns against unconditional verification/self-check instructions (over-verification).
- OWASP Top 10 for Agentic Applications released 9 Dec 2025; ASI04 mitigation #7 = pin-by-content-hash; egress control class = ASI02.
- AI Omnibus Regulation (EU) 2026/1744 in force 27 Jul 2026; Article 50 transparency from 2 Aug 2026; Annex III high-risk from 2 Dec 2027; Annex I from 2 Aug 2028.
- MCP donated to the Linux Foundation AAIF 9 Dec 2025 (no text change needed; Vol 7 §6 already neutral).
- Cursor CVE-2025-54136: MCP tool-description rug-pull.
- USENIX Security 2025 slopsquatting measurement: 5.2% of commercial-model package suggestions hallucinated, 21.7% open-weight.
- DORA: "time to restore" → "failed deployment recovery time" (2023); rework rate added (2024); 2024 report: ~25% AI adoption ↔ -1.5% throughput, +7.2% instability; 2025 report: throughput association positive, instability still elevated, "AI is an amplifier".
- Kafka 4.0 (2025): KIP-848 next-generation consumer groups GA/default; KIP-932 share groups across the 4.x line.
- ISO/IEC 25010:2023 nine characteristics; Patton essay live at jpattonassociates.com (8 Oct 2008); Norman 2013 seven principles; EN 301 549 v4.1.1 adopts WCAG 2.2; EAA applies 28 Jun 2025; Jeffries 2019 story-points quote; Johnson XP 2002 / Cohn 2015 / Pendo 2019 for the 64% lineage; Miller 2005 / Sy 2007 / Cagan for dual-track; Nygard 2011 for ADRs.

### 5. What verified clean - untouched

Little's Law/queueing claims; DF-P3 autonomy levels; lights-out stance; exactly-once framing (EV-P6/EV-G9); zero trust (NIST SP 800-207); passwords (NIST SP 800-63B-4); SBOM/SLSA/sigstore framing; GitOps four properties; error-budget arithmetic; C4/strangler/fitness functions; Vol 11 WCAG 2.2 + post-INP Core Web Vitals; Vol 14/15 harness, compaction, cache, and single-writer claims (already match current provider guidance); Jev/Kev coinages (charter convention). Volumes 8, 11, 15 need no edits from this change.

### 6. Diff discipline

This is a correction change: diffs include modifications and removals at registered locations, unlike the purely-additive prior changes. Every modified or removed line must trace to a register entry; `git diff` review at apply checks exactly that, plus: statement headers still bold-identified exactly once repo-wide, all newly-cited identifiers resolve (DS-G19, IR-G15, AI-G93, AI-G1, AI-G90, AI-P24, SC-G17, SC-G31, SC-G42, QA-P3 among them), and `openspec validate --all` passes.

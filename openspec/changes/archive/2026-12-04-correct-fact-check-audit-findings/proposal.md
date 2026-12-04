# Proposal: Apply the 2026-12 fact-check audit's corrections across the series

## Why

A fact-check audit (2026-12, eight parallel review lanes against first-party sources, every high-impact finding spot-verified) reviewed all twenty volumes and split its findings into three classes:

1. **Confirmed errors** - four places where the text contradicts a verifiable fact, including one internal arithmetic contradiction (Vol 5's cache-staleness example), one superseded standards list (Vol 19's ISO/IEC 25010 characteristics), one misattributed source-register entry (Vol 17), and one broken cross-volume reference (Vol 1).
2. **AI-currency gaps** - the AI landscape moved after these volumes were written: the Anthropic API removed temperature/top-p/top-k sampling controls (2026-10-21); chain-of-thought prompting is unnecessary - and can be harmful - on reasoning models, where effort is an API parameter; MCP tool-description rug-pulls became a named attack class; package hallucination (slopsquatting) became a measured supply-chain attack; DORA renamed a metric and added a fifth; Kafka 4.0 changed the rebalance economics; Pod Security Standards turned out not to cover what one guardrail claims; the EU AI Act's obligation dates moved under the AI Omnibus Regulation (EU) 2026/1744.
3. **Contested framings** - thirteen places where the text asserts one side of a live professional debate (test-pyramid shape, spec-first vs consumer-driven contracts, story points/velocity, the Standish 64% provenance, prescriptiveness-vs-capability) as settled.

A library whose product is accurate guidance cannot carry known-false content, and it cannot state one side of a contested practice as fact. Per the maintainer decision of 2026-12-04, corrections are applied **by replacing false statements inline and removing the offending content** - including in companion volumes 16-19, whose verbatim-preservation requirement is amended by this change to admit registered factual corrections.

## What Changes

Fixes are grouped by the maintainer's chosen order: confirmed errors first, then AI-currency updates, then both-sides rewording of contested framings. Statement-text edits are clarification-class: each statement's intent and force is preserved while an invalidated mechanism, term, or anchor is corrected (see design.md). One new guardrail is added (SC-G47, agent egress - the only case where the audit found a missing rule rather than a wrong one); everything else edits prose, adds unnumbered provisions or extension notes, or corrects references. Texts below are the canonical replacement texts.

### Group 1 - Confirmed errors

- **Vol 5, §6 (DA-G21 discussion), line 219.** The staleness example contradicts its own claim: the change lands exactly when the TTL expires, so staleness is ~0, yet the text concludes "worst-case staleness equal to the TTL". Replace the example's second sentence with:
  > The cache entry is filled at 09:55 under a five-minute TTL; the price changes in the store at 09:56. With TTL alone, users see the old price until the entry expires at 10:00 - worst-case staleness just under the TTL (approached when a write lands just after a fill), average roughly half.

- **Vol 19, §9 (line 838).** The ISO/IEC 25010:2023 characteristic list is a 2011/2023 chimera (it carries 2023's interaction capability alongside 2011's portability and usability, and omits flexibility and safety). Replace the list sentence with:
  > ISO/IEC 25010:2023 formalizes the internationally recognized NFR taxonomy across nine quality characteristics — functional suitability, performance efficiency, compatibility, interaction capability, reliability, security, maintainability, flexibility, and safety [S3]. (The 2023 revision replaced the 2011 edition's portability and usability with flexibility and safety; lists mixing the two editions are a known citation error.)

- **Vol 17, §15 Source Register, entry [3].** Patton's essay "The New User Story Backlog is a Map" is misattributed to Mountain Goat Software; it is Patton's, live at jpattonassociates.com (published 8 Oct 2008). Replace entry [3] with:
  > |3|jpattonassociates.com — The<br>new user story backlog is a map<br>(Patton, 8 Oct 2008)|Context for the flat-backlog critique (this essay is Patton's, live at jpattonassociates.com; the original register entry misattributed it to Mountain Goat Software — corrected 2026-12)|

- **Vol 1, §12 (line 312).** The cross-reference "(Vol 7, SC-G29)" points to the wrong volume - SC-G29 is defined in Vol 3. Change to "(Vol 3, SC-G29)". (Found during apply's cross-reference sweep: the same wrong citation appears in Vol 10 at QA-G40 and Section 11 - fixed there too and registered.)

### Group 2 - AI-currency updates

- **Vol 7, §2 (AI-G5), line 34.** The Anthropic API removed `temperature`, `top_p`, and `top_k` on 2026-10-21 (400 on any value, every model); sampling-parameter tuning is no longer a general stability lever. Replace AI-G5 with:
  > - **AI-G5** Non-determinism is controlled where it matters: sampling parameters are configuration with stated rationale where the provider still exposes them (providers increasingly do not - Anthropic removed temperature and top-p/top-k from its API in October 2026), and stability comes from pinning the model snapshot (AI-G93), constraining outputs structurally (AI-G1), and verifying outputs regardless - never from assuming repetition implies determinism.

- **Vol 7, §3.3 (line 69 bullet).** The unconditional "close with a verification instruction" rule conflicts with current provider guidance (unconditional verification closers induce over-verification on strong reasoning models). Amend the bullet's tail to:
  > ...and close with a verification instruction only where observation shows the model missing the contract ("check your output against the schema; if unresolvable, emit the defined failure") - an unconditional closer can induce over-verification on strong reasoning models, so the closer is a rung applied on evidence (Vol 13, AI-G87) and enforcement stays in the harness (AI-G90).

- **Vol 7, §6.3 (after AI-G47).** Add a consumer-side rug-pull defense extension note:
  > - Consumer-side description pinning (extension note, 2026): the rug-pull attack - a server changing its tool descriptions or schemas after approval - is a documented incident class (Cursor MCP CVE-2025-54136 is the representative case; the OWASP Top 10 for Agentic Applications names pin-by-content-hash among ASI04's mitigations). Consumers pin what they evaluated: hash the tool description and schema at adoption, and re-run adoption review (or re-consent) when either changes (DS-G20's discover-then-block applied to tool-metadata change feeds).

- **Vol 13, §3.1 (AI-G86, line 32).** Reasoning models reason natively; CoT prompting adds tokens without adding reasoning. Amend the reasoning-control rung to:
  > ...structural output control where consumers parse mechanically (AI-G7); reasoning control where the task is multi-step - on reasoning models this is set with the effort or reasoning-budget parameter rather than chain-of-thought prompting, which adds tokens without adding reasoning; chaining where a single prompt's jobs exceed its reliability; ...

- **Vol 13, §3.1 technique table.** Amend the "Reasoning control" row's standing cost to:
  > Tokens spent on every run; on reasoning models, an effort-parameter setting rather than CoT scaffolding

- **Vol 13, §3.1 (AI-G87, line 33).** Amend the verification-closer clause to:
  > ...and the prompt closes with a verification instruction only where observation shows the model missing the contract (check the output against the contract; on unresolvable violation, emit the defined failure output, AI-G1) - on reasoning models an unconditional closer induces over-verification rather than reliability, and enforcement belongs in the harness (AI-G90).

- **Vol 13, §3.1 (AI-G88, line 34).** Few-shot value is task-type-dependent. Append to AI-G88:
  > Few-shot value is task-type-dependent: format-bound and judgment-bound tasks gain most; a task a strong reasoning model already solves may need no examples at all - the set earns its place by measured lift (AI-P24's budget applied to examples), not by canon.

- **Vol 13, §7 (line 123).** The standing assumption "prescriptiveness decreases as capability rises" is a prior, not a law (capability gains are uneven across task types; format-bound work still rewards explicit specification). Replace the first sentence with:
  > Standing assumptions this volume records: prescriptiveness decreases as capability rises (the same prompt needs fewer crutches on each model generation - re-simplify deliberately on upgrade per AI-G93). The trend is a prior, not a law: capability gains are uneven across task types, and format-bound work still rewards explicit specification even on models that need no scaffolding for reasoning - re-test the canon's rungs on each upgrade rather than assuming they decay uniformly.

- **Vol 2, §1 (line 5).** "The most common origin of security incidents" overstates; DBIR 2025 puts third-party involvement at roughly 30% of breaches with credential abuse the leading initial access vector. Replace with:
  > - Third-party code is the largest share of modern software and a leading contributor to security incidents - third-party involvement appears in roughly 30% of analyzed breaches, with credential abuse the most common initial access vector (Verizon DBIR 2025) - so dependency decisions are engineering decisions with owners, not conveniences.

- **Vol 2, §7 (line ~152-160).** Add the package-hallucination attack class: a table row after the typosquatting row
  > | Package hallucination (slopsquatting) | AI-suggested package name that does not exist, later squatted by an attacker | Verify the package exists in the registry before adoption; treat AI-suggested dependencies as unverified input (Section 2.2; Vol 12 for machine-authored manifests) |

  and a provision paragraph after the DS-G20 economics paragraph:
  > - AI-suggested packages are untrusted input: a model-proposed dependency name is verified to exist (registry lookup) and evaluated like any other candidate (Section 2.2) before it enters a lockfile - hallucinated names are an attack class (slopsquatting: attackers pre-register plausible AI-hallucinated names; USENIX Security 2025 measured the suggestion rate at 5.2% for commercial and 21.7% for open-weight models), and Vol 12's machine-authored manifests pass the same gate.

- **Vol 2, §8 (after the "not affected" bullet).** Add a triage-ranking bullet:
  > - Triage ranking uses threat intelligence over raw scores: a known-exploited catalog (KEV), exploitation probability (EPSS), and SSVC-style decision tables are the representative instances; CVSS is a base-severity input only, and 3.1 and 4.0 scores are not comparable - a mixed estate is never ranked by raw CVSS across versions.

- **Vol 3, §7 (after SC-G33).** Add the egress guardrail (the audit's one missing-rule finding; next unused number verified at apply):
  > - **SC-G47** Agent egress is allowlisted per agent principal and declared purpose (the OWASP Agentic Applications guidance's egress class, ASI02): the destinations an agent's runtime may contact are declared and enforced at the network boundary - default-deny for new destinations, DS-G19's allowlist discipline applied to outbound traffic - and data leaving the estate through model providers or tool calls passes the same classification and minimization rules as any other egress (SC-G17, SC-G31). An agent with unrestricted egress has an exfiltration channel that no prompt-level control closes.

- **Vol 3, §7 (SC-G40, line 48).** Add the operative dates (AI Omnibus Regulation (EU) 2026/1744): Article 50 transparency duties from 2 Aug 2026, Annex III high-risk obligations from 2 Dec 2027, Annex I product-embedded obligations from 2 Aug 2028. Amend the statement's parenthetical and the matching "*Obligations:*" bullet below it.

- **Vol 0, glossary (line 272).** Update the DORA entry to the five-metric set:
  > **DORA metrics** - The delivery-performance measures: lead time for changes, deployment frequency, change-failure rate, failed deployment recovery time (renamed from "time to restore" in 2023), and rework rate (added 2024).

- **Vol 9, §2.2 (OP-G1, line 25).** Amend to the five-metric set with rename provenance:
  > - **OP-G1** Delivery health is measured by the DORA flow metrics (lead time for changes, deployment frequency, change-failure rate, failed deployment recovery time - "time to restore" before 2023 - and rework rate, added in 2024), tracked as trends per system, never as individual performance scores (metrics gaming is an anti-pattern, not a target).

- **Vol 9, §2.2 metrics table.** Retitle the intro to "The DORA flow metrics of OP-G1..."; rename the "Time to restore" row to "Failed deployment recovery time"; add a rework-rate row:
  > | Rework rate | How much delivered change is re-done? | Excluding unplanned rework or refactoring done "off the books" |

- **Vol 9, §6 (line 170).** "Time to restore is the set's safety valve" → "Recovery time is the set's safety valve".

- **Vol 9, §6 (after line 170).** Add the DORA 2024/2025 AI findings provision:
  > AI assistance is itself a delivery-process change and is measured as one. DORA's 2024 report found roughly 25% AI adoption associated with a 1.5% decrease in delivery throughput and a 7.2% increase in instability; the 2025 report, with a revised model, found a positive throughput association while instability remained elevated - the through-line being that AI is an amplifier of the surrounding system's strengths and dysfunctions, not an independent productivity dial. Adopting AI assistance therefore lands through OP-G24's review cadence with the flow metrics read before and after (Vol 12's learning loop applied to the delivery machine).

- **Vol 6, §2 (EV-G8 discussion).** Add the Kafka 4.0 extension note:
  > Extension note (2026): Kafka 4.0 ships KIP-848's next-generation consumer group protocol - server-side, incremental rebalancing that removes the stop-the-world event - as the default, and KIP-932's share groups add queue-style consumption across the 4.x line. The engineering stance of EV-G8 is unchanged (ordered processing still scales to partition count), but the rebalance blast radius these mechanisms govern is smaller by design, and share groups are the representative instance of work-queue consumption where partition ordering is not required.

- **Vol 4, §5.3 (IR-G30, line 134).** Pod Security Standards do not cover resource requests/limits. Replace the middle clause:
  > ...admission policy rejects privileged mode, host namespaces and devices - resource requests and limits are not covered by PSS and are enforced separately, by LimitRange or validating admission policy (IR-G15); exceptions are namespaced, owned, and time-boxed (Vol 0, Section 3.3).

- **Vol 4, §8.2 (IR-G38, line 183)** and **Vol 5, §2.2 (DA-G5, line 28).** Add the immutable/offline copy requirement (3-2-1-1-0):
  > Vol 4: "...access-controlled, kept with at least one copy immutable or offline (the 3-2-1-1-0 pattern - three copies, two media, one off-site, one immutable or offline, zero restore-verification errors) so ransomware or a compromised administrator cannot reach every copy, and - crucially - **restored on a cadence to verify**..."
  > Vol 5: "...access-controlled, kept with at least one copy immutable or offline (3-2-1-1-0, so compromise of the primary estate cannot reach every copy - Vol 4 IR-G38), and **restore-tested on a recurring cadence**; a backup that has never been restored is a rumor (SC-G42)."

- **Vol 14, §5 (AI-G85, line 141).** Make the clearing-vs-cache interaction explicit (clearing rewrites the prefix from its first changed byte). Append to AI-G85:
  > ...is a defect against this statement; and so is hygiene that rewrites the prefix from its first changed byte - AI-G79's tool-result clearing is sequenced at cache breakpoints, with cleared entries replaced in place (placeholders, not removals) so a hygiene win does not convert the whole prefix into a cache miss.

- **Vol 14, §3.1 (after AI-P26's miniature, line ~63).** Add the entitlement-enforcement advantage of retrieval:
  > One advantage of retrieval over window-stuffing survives every capability generation: entitlement enforcement. Retrieved content can be permission-filtered per principal before it enters the window - a retrieval index scoped by access control serves each user only what they may see - while a shared long-context dump cannot filter what it holds; where corpora are access-controlled, AI-P26's economics compound with SC-G17 and SC-G31's classification duties.

- **Vol 18, §8.3.** Norman's current canon (2013 revised edition) is seven principles; the report carries the 1988 four. Replace §8.3 with the seven (discoverability, feedback, conceptual model, affordances, signifiers, mappings, constraints), noting the four-principle distillation is from the first edition.

- **Vol 19, §9.14 (line ~1023) and §8.3 (line ~798) + Vol 17, §6.3 (line 187).** WCAG 2.1 AA → WCAG 2.2 AA as the default (EN 301 549 v4.1.1 adopts WCAG 2.2; the European Accessibility Act applies since 28 June 2025).

### Group 3 - Contested framings, reworded with both sides

- **Vol 10, §2.2 (QA-G2, line 27)** and **Vol 1, §4 (line 136).** The pyramid is the default shape, not a law; shape follows where the system's logic lives (honeycomb for service-rich, trophy for UI-heavy, SMURF-style for SQL-heavy estates). QA-G2 reworded to make "deliberately balanced" the constant and the pyramid the default; Vol 1's bullet gains the same both-sides sentence citing QA-G2's risk-based-adjustments clause.

- **Vol 10, §4 (QA-G43, line 104).** Spec-first generation and consumer-driven contracts (Pact) answer different drift directions and are layered, not rivals. Reword to name both, keeping the specification as source of truth.

- **Vol 17, §6.2/§7.5 (lines 183, 211).** Story points and velocity are a live controversy: add a caveat paragraph after the §6.2 step-7 bullet (Jeffries 2019 "I may have invented story points, and if I did, I'm sorry now"; #NoEstimates; velocity gaming; points as team-local relative measure, never cross-team comparison, never a productivity target) and a parenthetical cross-reference at §7.5's velocity mention.

- **Vol 16, Executive Summary (line 16).** The 64% provenance: replace the unqualified Standish attribution with the traced provenance (Jim Johnson, XP 2002, four internal applications; Cohn 2015 methodology caveat; Pendo 2019 ~80% pointing the same direction) - the direction survives, the precision does not.

- **Vol 2, §1 (line 5).** Covered in Group 2 - the reword carries both sides (third-party involvement is significant but not "the most common origin").

- **Vol 13, §7 (line 123).** Covered in Group 2 - the prescriptiveness assumption gains its counterpoint.

- **Vol 12, §7 (DF-G36, line 52).** "Investigative" is not a canonical class of service; the Kanban canon's fourth class is "intangible" (deferred-cost work - the tech-debt and maintenance archetype). Replace the class term and its matching sentence.

- **Vol 12, §8 (DF-G9 discussion).** Approval-by-timeout needs its own measurement and its non-response risk named: add a paragraph after the DF-G10 discussion (timeout rate tracked per gate and role as a standing flow metric; mis-sized delegation or staffing is the signal; silence-learns-safe training risk escalated as a delegation defect).

- **Vol 14, §5 (AI-G85).** Covered in Group 2 - the clearing-vs-cache interaction is the both-sides point between hygiene and cost.

- **Vol 14, §3.1 (line ~63).** Covered in Group 2 - the entitlement-enforcement paragraph is retrieval's surviving advantage, stated with its limit.

- **Vol 19, §2 (line 25).** The SEI 60-80% rework estimate: keep the figure, footnote its provenance (a 2001-era estimate whose methodology has been criticized) and instruct readers to treat it as illustrative.

- **Vol 19, Source Register [6] (line ~1317).** Credit Michael Nygard (2011, "Documenting Architecture Decisions") as the ADR practice's originator in the register entry.

- **Vol 17, §13 (line ~450).** Credit dual-track development's lineage: Lynn Miller (2005), Desirée Sy (2007), popularized by Marty Cagan.

### Optional minor items (apply on maintainer approval, listed in tasks as a separate group)

- **Vol 16, §2.3 (lines 95-99).** The Lawrence definition quote: provenance reported but unconfirmed at compile time - soften the attribution ("widely attributed to Lawrence (provenance reported but not verified at compile time)").
- **Vol 18, §18.1/§18.2.** Align the OpenDesign design-system count (register [13] says 152+, body says 150+) and mark the product-site metrics as of the October 2026 compile date.
- **Vol 17, §1 (line 20).** Patton naming date: "described the practice in 2005 and gave it the name 'user story mapping' in his 2008 essay [11]".
- Internal coinages Jev/Kev (Vol 7 §7.4) remain as-is: acceptable under the charter's reserved-namespace and local-coinage conventions - no change.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `best-practices-library`: gains a requirement registering the fact-check audit's corrections ("Fact-check audit corrections are registered and applied") alongside the 2026-12 review registers, pinning the three-group fix register above; and three requirements are modified to implement the maintainer's 2026-12-04 decision that false content in companion volumes is replaced inline and offending content removed: the companion-preservation requirement (byte fidelity → content fidelity except registered corrections), the advisory-companions requirement (preservation phrasing aligned), and the charter-routing requirement (Section 2.5's companion-class definition gains the registered-correction mechanism, which the charter's Section 2.5 and its volume-map bullet are likewise amended to state).

## Impact

- **Files edited (at apply):** `src/vol-00-charter.md` (glossary DORA entry, Section 2.5 correction mechanism, volume-map bullet), `src/vol-01-software-engineering-foundations.md` (cross-ref, pyramid bullet), `src/vol-02-dependency-supply-chain.md` (line 5, §7 attack table + provision, §8 triage bullet), `src/vol-03-security-practices.md` (SC-G40 dates, SC-G47 added), `src/vol-04-infrastructure-runtime.md` (IR-G30, IR-G38), `src/vol-05-data-systems.md` (DA-G5, DA-G21 example), `src/vol-06-eventing-workflow.md` (EV-G8 extension note), `src/vol-07-ai-native-engineering.md` (AI-G5, §3.3 bullet, §6.3 extension note), `src/vol-09-delivery-operations.md` (OP-G1, metrics table, §6 provision), `src/vol-10-quality-assurance.md` (QA-G2, QA-G43), `src/vol-12-dark-factory.md` (DF-G36 class term, DF-G9 discussion), `src/vol-13-prompt-engineering-practice.md` (AI-G86, AI-G87, AI-G88, §7 assumption), `src/vol-14-context-engineering-practice.md` (AI-G85, §3.1 addition), and companion volumes `src/vol-16-requirements-to-epics.md`, `src/vol-17-story-mapping.md`, `src/vol-18-human-centered-design.md`, `src/vol-19-epic-to-solution-architecture.md`.
- **Not edited:** volumes 8, 11, 15 (audit verified them clean for these classes of findings); the optional-minor items in Vol 7 §7.4 (Jev/Kev stay).
- **Compatibility:** MINOR version step per charter Section 3.4 - clarifications plus one additive statement (SC-G47); no identifier deprecated, renumbered, or changed in meaning; no **BREAKING** changes. Companion edits are confined to the registered corrections (no restructuring or restyling).
- **Consumers:** agents loading the touched volumes at task intake (charter Section 7.1); the DORA five-metric set is the only terminology change agents may encounter in checklists (OP-C12 wording unaffected); companion citations [3], [6], [13] change attribution text only, not citation keys.

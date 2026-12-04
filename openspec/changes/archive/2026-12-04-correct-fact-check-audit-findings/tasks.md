# Tasks

## 1. Pre-flight

- [x] 1.1 Verified: `grep -rn "SC-G47" src/` returned 0 hits pre-apply; SC-G46 exists (Vol 3, line 112, round-2 change) - SC-G47 is the next unused number, taken by task 3.10.
- [x] 1.2 All target lines re-read and matched the register's quoted defects; no re-derivation needed. One addition discovered during validation (see 2.5).

## 2. Group 1 - Confirmed errors

- [x] 2.1 Vol 5 §6: staleness example replaced (fill 09:55, change 09:56, stale until 10:00; worst case just under the TTL, approached when a write lands just after a fill). Surrounding sentences byte-identical.
- [x] 2.2 Vol 19 §9 (line 838): ISO/IEC 25010:2023 list replaced with the correct nine characteristics + the 2011/2023 mixing note.
- [x] 2.3 Vol 17 §15: register entry [3] corrected to Patton's essay (jpattonassociates.com, 8 Oct 2008) with the misattribution noted; citation keys [3]/[11] unchanged.
- [x] 2.4 Vol 1 §12 (line 312): "(Vol 7, SC-G29)" → "(Vol 3, SC-G29)".
- [x] 2.5 Vol 10 (found during apply's cross-reference sweep, same defect class): "(Vol 7, SC-G29)" → "(Vol 3, SC-G29)" at QA-G40 (line 114) and Section 11 (line 244). Register amended in proposal.md and the spec delta to cover both.

## 3. Group 2 - AI-currency updates

- [x] 3.1 Vol 7 §2: AI-G5 re-anchored (2026-10-21 temperature/top-p/top-k removal named; AI-G93 + AI-G1 + verification).
- [x] 3.2 Vol 7 §3.3: bullet's verification-closer tail amended (closer on evidence; over-verification note; AI-G90 enforcement).
- [x] 3.3 Vol 7 §6.3: consumer-side description-pinning extension note inserted after AI-G47 (CVE-2025-54136; OWASP ASI04 pin-by-content-hash; DS-G20 analogy).
- [x] 3.4 Vol 13 §3.1: AI-G86's reasoning-control rung set to effort/reasoning-budget on reasoning models; technique table's Reasoning-control row cost amended.
- [x] 3.5 Vol 13 §3.1: AI-G87 verification-closer clause amended; AI-G88 gained the task-type-dependence sentence.
- [x] 3.6 Vol 13 §7: standing assumption replaced with the prior-not-law version.
- [x] 3.7 Vol 2 §1: line-5 claim softened to the DBIR 2025 framing.
- [x] 3.8 Vol 2 §7: slopsquatting table row added (after typosquatting) + AI-suggested-packages provision after the DS-G20 economics paragraph (USENIX 2025 figures).
- [x] 3.9 Vol 2 §8: KEV/EPSS/SSVC triage bullet added (CVSS 3.1/4.0 non-comparability named).
- [x] 3.10 Vol 3 §7: SC-G47 inserted after SC-G33, before the closing defense-in-depth bullet; DS-G19, SC-G17, SC-G31 cross-refs resolve.
- [x] 3.11 Vol 3 §7: operative dates added to SC-G40's parenthetical and the matching "*Obligations:*" anatomy bullet.
- [x] 3.12 Vol 0 glossary: DORA entry replaced with the five-metric version (rename provenance + rework rate).
- [x] 3.13 Vol 9 §2.2: OP-G1 replaced with the five-metric version; table intro retitled "DORA flow metrics"; row renamed to "Failed deployment recovery time"; rework-rate row added; §6's "Time to restore is the set's safety valve" → "Recovery time...".
- [x] 3.14 Vol 9 §6: DORA 2024/2025 AI-findings provision inserted between the metrics-trading paragraph and the "Improvement work" bullet.
- [x] 3.15 Vol 6 §2: Kafka 4.0 extension note added after EV-G8's rebalancing discussion.
- [x] 3.16 Vol 4 §5.3: IR-G30's resource-specification clause corrected (PSS does not cover requests/limits; LimitRange/validating admission policy; IR-G15 cross-ref).
- [x] 3.17 Vol 4 §8.2 IR-G38 and Vol 5 §2.2 DA-G5: immutable/offline copy clause (3-2-1-1-0) added per proposal texts.
- [x] 3.18 Vol 14 §5: clearing-vs-prefix interaction appended to AI-G85 (cache breakpoints; placeholders in place).
- [x] 3.19 Vol 14 §3.1: entitlement-enforcement paragraph added after AI-P26's miniature.
- [x] 3.20 Vol 18 §8.3: replaced with Norman 2013's seven principles (1988 four noted as first-edition); source register [7] contribution aligned ("seven design principles (2013 revision)"); no other cross-references to the old subsection title existed.
- [x] 3.21 WCAG default: Vol 19 §8.3 (line 798) and §9.14 (line 1023) and Vol 17 §6.3 (line 187) now 2.2 AA; EN 301 549 v4.1.1 + EAA 28 Jun 2025 anchor added at Vol 19 §9.14.

## 4. Group 3 - Contested framings, both sides

- [x] 4.1 Vol 10 §2.2: QA-G2 replaced with the both-sides version (balance as the constant; pyramid default; honeycomb/trophy/SMURF named; AR-G1 kept).
- [x] 4.2 Vol 1 §4: pyramid bullet amended to "deliberately balanced" with the shape-follows-logic sentence citing QA-G2.
- [x] 4.3 Vol 10 §4: QA-G43 replaced with the layered spec-first/consumer-driven version (Pact named; specification stays source of truth).
- [x] 4.4 Vol 17 §6.2: story-points/velocity caveat paragraph added before §6.3; §7.5's velocity sentence carries the cross-reference.
- [x] 4.5 Vol 16 Executive Summary: Standish attribution replaced with the provenance-traced version (Johnson XP 2002; Cohn 2015; Pendo 2019).
- [x] 4.6 Vol 12 §7: DF-G36's fourth class stated as intangible (deferred-cost/tech-debt archetype); both occurrences in the statement fixed.
- [x] 4.7 Vol 12 §8: approval-by-timeout paragraph added after the DF-G10 discussion (timeout-rate metric; mis-sized delegation/staffing signal; non-response training risk; DF-A3 tie).
- [x] 4.8 Vol 19 §2: SEI 60-80% rework sentence reworded (2001-era provenance, methodology criticized, illustrative not measured).
- [x] 4.9 Vol 19 §15 register [6]: Nygard 2011 credit appended.
- [x] 4.10 Vol 17 §13: dual-track lineage added (Miller 2005; Sy 2007; Cagan popularized).

## 5. Charter consistency

- [x] 5.1 Vol 0 §2.5: preservation bullet amended to the registered-correction mechanism (2026-12 fact-check audit as first register).
- [x] 5.2 Vol 0 volume-map bullet (line 51): aligned ("preserved as supplied subject to registered factual corrections").
- [x] 5.3 Conflict-resolution bullet verified unamended - corrections and precedence conflicts remain distinct paths.

## 6. Optional minor items (approved by the maintainer's blanket "apply the change" instruction)

- [x] 6.1 Vol 16 §2.3: Lawrence attribution softened (provenance reported but not verified at compile time).
- [x] 6.2 Vol 18 §18.1/§18.2: design-system count aligned to 152+; product-site metrics marked "as of the October 2026 compile date".
- [x] 6.3 Vol 17 §1: Patton naming date corrected (described 2005, named in the 2008 essay [11]).

## 7. Final validation

- [x] 7.1 `openspec validate --all`: 2 passed, 0 failed (advisory >500-char notes only, matching the main spec's existing pattern).
- [x] 7.2 Identifier integrity: SC-G47 appears exactly once as a definition (Vol 3) and is the SC-G domain's next number; bold-header duplicate check flagged only inline citations (Vol 13 prose) and the `**ID - Title**` definition style (AI-P24 at Vol 14:20, DF-A3 at Vol 12:161 both resolve); no identifier deprecated, renumbered, or deleted.
- [x] 7.3 Cross-reference resolution: all newly-cited identifiers resolve to defining statements (DS-G19, DS-G20, IR-G15, AI-G1, AI-G90, AI-G93, AI-P24, SC-G17, SC-G31, SC-G42, AR-G1, EV-G12, SE-G20, OP-G24, DF-G10, DF-G11, DF-A3). The sweep found and fixed the two Vol 10 cross-refs (task 2.5).
- [x] 7.4 Diff discipline: `git diff --numstat src/` shows changes only in the 17 registered files (volumes 8, 11, 15 untouched); every hunk traces to a register entry; statement-line edits limited to the clarification-class list; companion diffs confined to registered passages.
- [x] 7.5 Markdown renders: Vol 17 register table column counts intact; no cross-references to Vol 18's old subsection title remain; no stray "WCAG 2.1", "investigative", or un-updated "time to restore" mentions (remaining "time to restore" strings are the intentional rename-provenance quotes in OP-G1 and the glossary).

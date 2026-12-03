# Tasks

## 1. Identifier collision renumbering (P1)

- [x] 1.1 In `src/vol-1-software-engineering-foundations.md`, rename the duplicate anti-pattern IDs in place: line 36 → `SE-A10` (Catch-and-log-and-continue), line 89 → `SE-A11` (Contract leakage), line 90 → `SE-A12` (Chatty interfaces), line 116 → `SE-A13` (Shotgun debugging), line 117 → `SE-A14` (Heisen-fix); lines 19–20 keep `SE-A1`/`SE-A2`. Verify: `grep -nE 'SE-A(1|2|10|11|12|13|14)\b' src/vol-1-software-engineering-foundations.md` shows each ID exactly once as a statement header.
- [x] 1.2 In `src/vol-2-dependency-supply-chain.md`, rename line 99 → `DS-A7` (Shelf-ware SBOM) and line 100 → `DS-A8` (Stale SBOM); lines 38–39 keep `DS-A1`/`DS-A2`. Verify: same uniqueness grep for `DS-A(1|2|7|8)`.
- [x] 1.3 Add a collision-resolution mapping note (old ID → new ID, one line each) to vol-1's and vol-2's closing cross-references sections. Verify: the note appears once per volume and matches the renames from 1.1–1.2.
- [x] 1.4 Update the inbound citation in `src/vol-7-ai-native-engineering.md` line 141 (AI-G42) from "SE-A2 chatty-interface" to the new chatty-interface ID (`SE-A12`). Verify: `grep -rn 'SE-A2 chatty' src/` returns nothing and the new ID resolves in vol-1.
- [x] 1.5 Sweep the repo (including `openspec/`) for every moved ID used with the old meaning. Verify: `grep -rnE '(SE-A(1[0-4])|DS-A[78])' src/ openspec/` shows no citation whose meaning contradicts the mapping note.

## 2. Mis-citation fixes and referent promotion (P1)

- [x] 2.1 Promote the unnumbered backup bullet at `src/vol-3-security-practices.md:90` to `SC-G42` (next free SC-G number, verified) keeping its text verbatim. Verify: the bullet carries the `SC-G42` header in the same statement style as neighbors.
- [x] 2.2 Promote the unnumbered restore bullet at `src/vol-4-infrastructure-runtime.md:123` to `IR-G38` (next free IR-G number, verified) keeping its text verbatim. Verify: bullet carries `IR-G38` header; the "SC-G24 extended" phrasing is replaced by the correct attribution.
- [x] 2.3 Fix the six mis-citations, re-reading each citing line first (design D5 "make the claim true"): `vol-4:123` and `vol-5:21` (DA-G5) cite `SC-G42`/`IR-G38`; `vol-4:155` (IR-C7) cites the correct IR statement for its claim; `vol-2:130` (DS-G27) cites CH-G7 correctly or restates the rule without the "in spirit" citation; `vol-12:53` (DF-G17) attributes containment-first to the correct SC statement; `vol-1:228` (SE-G40) drops the self-citation or points to the intended volume. Verify: for each of the six, following the citation lands on a statement whose text supports the citing claim.

## 3. SLA consolidation (P1)

- [x] 3.1 Confirm `SC-G27` (`src/vol-3-security-practices.md:102`) as the canonical remediation-SLA statement; only reword if its table is missing a tier the other volumes state. Verify: SC-G27 states all tiers (days / sprint / policy window), measured clock, expiring exceptions.
- [x] 3.2 Slim `DS-G25` (`src/vol-2-dependency-supply-chain.md:120`) to a pointer to SC-G27 plus the dependency-specific delta (Tier 0 dependency scope), preserving the statement ID. Verify: no SLA values are restated that contradict SC-G27; inbound DS-G25 references still resolve.
- [x] 3.3 Check `QA-G8` (`src/vol-10-quality-assurance.md:60`) values against SC-G27 and align any drift while keeping the defect-triage framing. Verify: severity-tier SLA values in QA-G8 match SC-G27.

## 4. Vol 12 dark-factory readiness (P2)

- [x] 4.1 Slim the shadow twins in `src/vol-12-dark-factory.md` keeping IDs and positions: `DF-G19` (line 55) → pointer to AI-G31 + fleet-scale delta; `DF-G22` (line 63) → pointer to AI-G57 + stage-level degradation/durability delta kept verbatim; `DF-G25` (line 70) → pointer to the vol-0 challenge-path statement + factory-speed cadence delta. Verify: clause-by-clause diff against the original bodies shows no factory-specific clause dropped, and `grep -n 'DF-G19' src/vol-12-dark-factory.md` still shows DF-C2's inbound reference resolving.
- [x] 4.2 Declare the canonical work-item taxonomy in Vol 12 §3 as the `DF-G5` referent: the Vol 14 three-level Epic → Feature → Story hierarchy (size bands months / 1–2 sprints / days) with the two adopted vol-13 rules (keep epic as context; technical/security/debt intake is not forced into story form) and a provenance note; companions untouched. Verify: §3 names the taxonomy as normative for intake triage, cites both companions as advisory sources, and `git status` shows no change under `src/vol-13*`/`src/vol-14*`.
- [x] 4.3 Extend Vol 12 §10 composition map to include Volume 1 (software engineering foundations) and Volume 2 (dependency and supply chain) with the subjects they own. Verify: every statement volume 0–11 appears in §10 and each factory subject names an owning volume.

## 5. Agent-facing docs and charter marker (P2)

- [x] 5.1 Update `AGENTS.md`: "twelve-volume" → seventeen-volume series, add the `DF` domain code to the volume mapping, extend the loading map with Vol 12 and companion routing (vols 13–16 as advisory context). Verify: the mapping lists all domain codes CH–UI + DF and routes dark-factory work to Vol 12.
- [x] 5.2 Fix the library spec Purpose line (`openspec/specs/best-practices-library/spec.md` line 4): "twelve-volume" → "seventeen-volume". Verify: no remaining "twelve-volume" in the file.
- [x] 5.3 Add a current-version marker to charter §3.4 (`src/vol-0-charter.md`), additive only (e.g., "v1.0, current as of 2026-12"). Verify: marker present; no §3.4 rule text reworded.

## 6. Optional hygiene (P3)

- [x] 6.1 Mark the top shadow-duplication clusters with canonical pointers instead of restatements: untrusted-input chain (CH-G4/SE-G6/SC-G5/SC-G29), strangler fig (CH-A2/vol-1:193/AR-G15), alert-on-symptoms (vol-4:116/142), test pyramid (vol-1:95/QA-G2), pipeline-as-code (DS-G23/IR-G22/OP-G6), IR-G28 vs vol-4 §9, agent-bounds OP-G23. Skip any cluster where slimming would lose a load-bearing nuance; record skips. Verify: each slimmed pointer names the canonical statement and its delta; cluster grep shows one canonical body per cluster.
- [x] 6.2 Fix the typo `effectively-exonce` → `effectively-exactly-once` in `src/vol-6-eventing-workflow.md:71`. Verify: grep returns no `exonce`.
- [x] 6.3 Write the companion rendering-defect report for the maintainer (vol-14:544 figure inside HTML comment; vol-15:24 "Eleven facts" with 12 bullets; vol-16 page footers ×86 and `<mark>` ×69) as a note in the change folder or issue text — no edits to `src/vol-13*`–`vol-16*`. Verify: `git status` shows companions unchanged.

## 7. Final validation

- [x] 7.1 Run `openspec validate --all` and fix any reported issues. Verify: validation passes.
- [x] 7.2 Verify all cross-references added or changed in this change resolve: follow each edited citation to its target statement and check meaning. Verify: spot-check list of every citation touched in groups 1–4.
- [x] 7.3 Confirm identifier integrity: every `{Domain}-{Class}{Number}` touched by this change maps to exactly one statement. Verify: uniqueness greps for SE-A, DS-A, SC-G, IR-G, DF-G across `src/`.

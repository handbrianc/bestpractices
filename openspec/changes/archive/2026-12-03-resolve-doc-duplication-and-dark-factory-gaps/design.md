# Design

## Context

The library is a documentation-first repo: seventeen markdown volumes in `src/` governed by the vol-0 charter (identifier scheme §2.3, additive evolution §3.4, companion class §2.5, agent loading map §7.1). The Dec 2026 audit found charter violations that are mechanical to fix (collisions, mis-citations, typo) and a few that need a decision (canonical SLA home, work-item taxonomy, companion re-supply). Companions (vols 13–16) are byte-fidelity-bound; only statement volumes 0–12, `AGENTS.md`, the charter, and the library spec are editable here. See proposal.md for motivation and scope.

## Goals / Non-Goals

**Goals:**

- Every `{Domain}-{Class}{Number}` identifier maps to exactly one statement (charter §2.3 contract restored).
- Every cross-reference means what the citing volume claims; cited referents are numbered statements.
- One canonical home per substantively restated guidance (SLAs, shadow twins), with pointers naming deltas.
- Vol 12 is machine-triagable: canonical intake taxonomy declared, composition map complete.
- Agent-facing docs (`AGENTS.md`, spec Purpose, charter §3.4 marker) reflect the seventeen-volume reality.

**Non-Goals:**

- No edits to companion volumes 13–16 (byte-fidelity spec constraint; re-supply is a maintainer decision, reported separately).
- No restructuring of volumes, no renumbering of healthy identifiers, no charter precedence/class changes.
- Not an exhaustive deduplication of every shadow cluster — P3 list is optional and limited to the audit's top clusters.

## Decisions

### D1 — Collision fix: renumber later duplicates, keep first definition canonical

Per charter §3.4 (additive evolution; never delete or renumber a retired statement, never change an identifier's meaning). The first definitions keep their IDs — `SE-A1` "Clever one-liners" (vol-1:19), `SE-A2` "God objects" (vol-1:20), `DS-A1` "Resume-driven dependencies" (vol-2:38), `DS-A2` "Novelty adoption" (vol-2:39). Later duplicates take the next free numbers in document order (verified): vol-1:36 → SE-A10, vol-1:89 → SE-A11, vol-1:90 → SE-A12, vol-1:116 → SE-A13, vol-1:117 → SE-A14; vol-2:99 → DS-A7, vol-2:100 → DS-A8.

*Alternatives considered:* renumbering the first definitions instead — rejected, they are the most-referenced IDs and the inbound citation (vol-7:141 → chatty-interface) is cheaper to move; deleting duplicates — rejected, each carries distinct remediation text and deletion violates additive evolution.

*Mechanics:* rename in place; add one collision-resolution mapping note (old ID → new ID) to vol-1's and vol-2's closing cross-references section rather than inline "(formerly …)" annotations — four statements all wore `SE-A1`, so an inline note would be ambiguous. Update vol-7:141 to the new chatty-interface ID. A grep sweep for every moved ID across the repo (including `openspec/`) confirms no other inbound citations; the audit found only vol-7:141.

### D2 — Canonical SLA home: SC-G27 (vol-3:102)

SC-G27 is the most complete formulation (actively exploited → days; critical → current sprint; high → policy window; measured clock; expiring exceptions). QA-G8 (vol-10:60) already cites it as "the SC-G27 pattern", so only its values need checking against the canonical table; DS-G25 (vol-2:120) slims to a pointer plus its dependency-specific delta (Tier 0 dependency scope). *Alternatives:* canonical in vol-2 — rejected, remediation SLAs are broader than supply chain; a new charter-level statement — rejected, the charter does not own operational tables.

### D3 — Shadow-twin slimming keeps the DF statement IDs

`DF-G19` (≈AI-G31), `DF-G22` (≈AI-G57), `DF-G25` (≈vol-0:121 challenge-path) keep their IDs and positions (inbound: DF-C2 → DF-G19) but their bodies become "AI-G31 applied at fleet scale: \<factory delta\>" pointers. Factory-specific clauses stay verbatim (e.g., DF-G22's stage-level degradation testing and in-flight durability). Same pattern applies to the DS-G25/QA-G8 pointers from D2. *Alternative:* delete the DF statements and re-point inbound references — rejected, breaks additive rules and DF-C2.

### D4 — Canonical work-item taxonomy: ratify the Vol 14 hierarchy, adopt Vol 13's discipline rules

The companions conflict: vol-13:211–219 (Cohn/XP) says epic = a big user story, feature = a tag, "don't fight your tool"; vol-14:94–110 (SAFe/general practice) fixes a three-level Epic → Feature → Story hierarchy with size bands (months / 1–2 sprints / days) and story-map roles. Vol 12 §3 declares the vol-14 three-level hierarchy as the taxonomy `DF-G5` intake triage resolves against, because triage needs an operational decision table (size bands + map roles) and vol-13's own framing treats its terms as refinement-state signals. Adopted from vol-13 as annotations: keep the epic as context when decomposing (Patton), and not everything is a story — technical/security/debt intake enters as technical backlog items, not forced story form, which matters for factory intake. Companions stay untouched (charter §2.5 advisory class); the routing note in Vol 12 §3 records provenance. *Alternatives:* "both, context-dependent" — rejected, that is the current ambiguity DF-G5 cannot execute against; a charter-level global taxonomy — rejected, out of scope and the companions remain the method authorities.

### D5 — Mis-citation fixes promote the referent, not just reword the citation

Two referents exist only as unnumbered prose and get promoted (next free numbers verified): vol-3:90 backup-protection bullet → `SC-G42`; vol-4:123 restore-on-cadence bullet → `IR-G38`. Then: vol-4:123 and vol-5:21 (DA-G5) cite the new IDs; vol-4:155 (IR-C7) re-cites the correct IR statement; vol-2:130 (DS-G27) either cites CH-G7 correctly or restates the rule in its own words; vol-12:53 (DF-G17) re-attributes containment-first to the correct SC statement; vol-1:228 (SE-G40) drops the self-citation or points to the intended volume. Each fix is "make the claim true" — apply must re-read the citing line and choose cite-fix vs reword per case.

### D6 — Companion rendering corruption is reported, not repaired

Corrupted artifacts (vol-14:544 figure inside an HTML comment; vol-15:24 "Eleven facts" with 12 bullets; vol-16 page footers ×86 and `<mark>` ×69) live in the supplied originals, which the spec requires byte-identical. Repair means the maintainer re-supplies corrected originals (byte fidelity then anchors to the new supply). This change delivers the defect report only. *Alternative:* editing companions in place — rejected, spec violation.

### D7 — Agent-facing doc fixes ride along as convention edits

`AGENTS.md`: "twelve-volume" → seventeen-volume series, `DF` added to the domain-code mapping, loading map extended with Vol 12 and companion routing. Library spec Purpose line 4: "twelve-volume" → "seventeen-volume" (applied with the delta at archive time). Charter §3.4: add a current-version marker (e.g., "v1.0, current as of 2026-12"), additive only.

## Risks / Trade-offs

- [Undiscovered inbound citations to moved IDs break] → grep sweep per moved ID repo-wide (including archived changes) before finalize; the vol-1/vol-2 mapping notes keep old IDs resolvable to human readers.
- [Pointer-slimming drops a factory-specific clause] → each pointer must name its delta; apply reviews the original body against the slimmed one clause-by-clause.
- [Taxonomy ratification overrules companion method guidance] → charter §2.5 already makes companions advisory; provenance note records what was adopted from each.
- [Charter edit scope creep] → charter changes limited to §3.4 marker (+ optional §2.5 routing table); no renumbering, no class changes.
- [Concurrent edits to vol-12 from multiple lanes] → tasks.md orders vol-12 work last and as a single lane.

## Migration Plan

Apply order: (1) vol-1/vol-2 renumbering + mapping notes; (2) vol-7:141 citation update; (3) promotions (SC-G42, IR-G38) then the six mis-cite fixes in their citing volumes; (4) SLA consolidation (vol-2, vol-10 → vol-3); (5) vol-12 slimming + §3 taxonomy + §10 map; (6) AGENTS.md, spec Purpose, charter §3.4; (7) optional P3 (shadow pointers, vol-6:71 typo, companion defect report). Rollback is per-volume git revert; no generated artifacts are affected.

## Open Questions

None. The taxonomy choice (D4) is made; companion re-supply timing belongs to the maintainer and blocks nothing here.

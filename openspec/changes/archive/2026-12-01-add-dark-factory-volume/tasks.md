# Tasks

## 1. Charter foundation (Vol 0)

- [x] 1.1 Add Volume 12 to the volume map (§2.1) and domain code `DF` to the identifier scheme (§2.3) — verify `grep -n "DF" src/vol-0-charter.md` shows both entries and no existing code changed
- [x] 1.2 Add the factory routing rule to the agent loading map (§7.1) and the factory-speed evidence-loop note to §3.4 — verify both sections reference Vol 12 / `DF` statements
- [x] 1.3 Add the companion-documents subsection (§2.5) classifying non-`vol-` reports as advisory — verify it states no-identifiers, no-SHAL, yield-to-guardrails, and that no companion file is modified (`git status src/` shows no report edits)

## 2. Vol 12 skeleton and system core

- [x] 2.1 Create `src/vol-12-dark-factory.md` with scope statement, section map, and DF statement numbering starting at the first unused DF numbers — verify valid GFM, `# 1. Scope` heading, and every section from the delta spec's subject list has a placeholder or content
- [x] 2.2 Write the factory reference architecture section: stages (intake → spec → build → verify → release → operate), stage input/output artifacts, buffers, WIP limits, batch-size-one semantics — verify each stage names its consuming volume's cross-references (Vols 1, 6, 8, 9, 10)
- [x] 2.3 Write the lights-out exception protocol section: async approval queues, approval-timeout policies, delegated-authority matrix, residual attention budget — verify statements cite Vol 0 tiers (§3.2) and AI-G18, and define what proceeds, degrades, and pages
- [x] 2.4 Write the control room section: fleet health telemetry (per-stage success/abandon/rework rates, queue depths, interventions-per-run), watchdogs, kill switch, quarantine-and-hold, factory-wide stop, unit economics — verify kill-switch and quarantine semantics are normative and cost-per-shipped-change tracking cites AI-G27

## 3. Vol 12 resilience and learning

- [x] 3.1 Write the intake QC section: mechanized counterparts of the companion reports' human methods (agent-run elicitation, async requester input, investability auto-scoring, auto-rejection criteria) — verify it cites the companion reports as the human-method source without quoting them normatively
- [x] 3.2 Write the factory DR and lights-on fallback section: degraded manual mode, provider-outage posture handoff, restore drills — verify cross-references to Vol 4 §8 and AI-G4, and that the lights-on mode has entry/exit criteria
- [x] 3.3 Write the factory-speed learning loop section: agent failures and rule violations → evidence bundles → charter §3.4 challenge proposals — verify the loop references charter §3.4 and produces records, not prose
- [x] 3.4 Write the operating organization and control-tower UX section: factory ownership, RACI for agent actions, exception-queue staffing, supervisor onboarding, control-tower interface requirements — verify statements distinguish factory-control surfaces from product UI (Vol 11)

## 4. Component volume amendments

- [x] 4.1 Vol 3: add agent identity & credential lifecycle at fleet scale (issuance/rotation/revocation, per-stage scoping, agent-to-agent auth), AI-regulation duties (AI Act-class regimes, machine-authored content disclosure), and pipeline red-team/penetration-test cadence — verify new SC statements use the next unused SC numbers and §7/§6 placement matches the domain
- [x] 4.2 Vol 7: add cross-run memory and learning governance and fleet-level capacity planning / provider-outage posture — verify new AI statements use the next unused AI numbers and cite AI-G19/AI-G4 as their per-run/per-call bases
- [x] 4.3 Vol 10: add mutation testing / test-strength verification for machine-authored tests — verify the new QA statement cites QA-G10 (tests as production code) and the extensibility note's AI-judged-suite line
- [x] 4.4 Vol 11: add a light agentic-UI-generation extension (design-system-bound generation, critique gates) — verify new UI statements use the next unused UI numbers and reference the HCD report's Sections 17–19 as context

## 5. Vol 12 closure and cross-reference audit

- [x] 5.1 Write Vol 12's agent adherence checklist (DF-C items) and extensibility/cross-references section — verify every DF statement referenced in the checklist exists and the checklist follows the charter §7.3 pattern
- [x] 5.2 Cross-reference audit: every DF statement cites existing identifiers it builds on; every factory subject appears in exactly one owning volume — verify no duplicated normative statements between Vol 12 and Vols 3/7/10/11 and all cited identifiers resolve (`grep -o "{DF\|SC\|AI\|QA\|UI\|OP\|IR\|CH\|SE\|DS\|EV\|DA\|AR\}-[PGALC][0-9]+" src/vol-12-dark-factory.md` targets exist in their volumes)

## 6. Validation and conformance

- [x] 6.1 Run `openspec validate --all` — verify it passes with the delta recognized (1 modified + 2 added requirements)
- [x] 6.2 Charter conformance sweep: additive-only check across all touched volumes — verify `git diff` shows no renumbering, no deleted statements, no precedence edits, and vol-0 version/evolution notes updated per §3.4
- [x] 6.3 Render check: all touched files are valid GitHub-flavored markdown with intact heading hierarchies and statement identifier formats — verify heading levels and `{Domain}-{Class}{Number}` patterns across the five amended volumes and the new volume

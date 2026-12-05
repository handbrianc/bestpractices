# Design: Add role foundations volume (Vol 22)

## Context

The series is additive: Vol 21 (2026-12) established the precedent for appending a normative statement volume with a fresh domain code after the companion block. Vol 12 §8 already owns the factory's system-level organization (DF-G27 named owner, DF-G28 declared remaining roles with authority limits, DF-G29 control tower, DF-G30 inspectability) — this volume sits beneath that: it owns the role catalog the factory's supporting agents instantiate from. The user confirmed the direction: normative statement volume, worktree lane.

## Goals / Non-Goals

**Goals:**

- One canonical, citable foundation per delivery role: a full job description plus the deltas an agent instantiation must declare.
- Numbered `RL` statements own each role's normative core so agent designs and reviews can cite them the way they cite every other volume's statements.
- Charter §7.1 mapping routes role/agent-foundation work to the volume.

**Non-Goals:**

- No restatement of practices (test strategy, security, ops, agent mechanics) — cited by identifier per the shadow-duplication rule.
- No factory system-level organization content — that stays with Vol 12 §8.
- No org-chart or team-topology prescription; the volume is role-level, org-shape agnostic.
- No per-company compensation, leveling, or hiring-process content.

## Decisions

1. **Normative statement volume with a new `RL` domain code, appended as Vol 22** (user-confirmed; alternative considered: companion advisory report — rejected: agent instantiation needs citable normative statements, and the Vol 21 precedent shows the append pattern works). Numbers start at 1 in the new domain; verified against the corpus at apply time (no `RL` identifiers exist today).
2. **Statement allocation**: the method section owns the cross-role principles (a role is declarable, decision rights are declared not implied, handoffs are contracts, every agent instantiation declares its human handoff points); each role section owns 2-4 statements — typically a decision-boundary guardrail, a handoff-contract guideline, and where merited an anti-pattern (orphan role, agent in name only); the checklist section carries the instantiation checklist (`RL-C*`). Estimated ~45-55 statements; exact counts settle at apply.
3. **Fixed per-role section contract** (eight parts, same order in every section): mission; responsibilities; competencies; artifacts owned; interfaces upstream/downstream; decision rights and escalation; success measures; agent-foundation notes. Rationale: uniform shape is what makes sections machine-loadable as agent foundations — an instantiation reads the same eight fields for every role.
4. **Catalog of 19 roles in 5 lifecycle families**, following the idea → maintained-production arc the user set: Define (product manager, UX researcher, product designer); Architect & plan (software architect, delivery manager); Build & verify (software engineer, frontend engineer, data engineer, AI/ML engineer, platform engineer, security engineer, QA engineer, technical writer); Release & operate (DevOps/release engineer, site reliability engineer); Sustain & lead (support engineer, privacy & compliance engineer, engineering manager, head of engineering / CTO). Near-roles fold as named variants into their nearest owner: DBA → data engineer; tech lead → software engineer; scrum master → delivery manager; product operations and business analyst → product manager. Frontend engineering gets its own section (Vol 11's distinct practice base justifies it); backend and full-stack share the software engineer section. Alternatives considered: separate tech-lead section (rejected: content overlaps software engineer + engineering manager; folded with delta note), separate scrum-master section (rejected: folded into delivery manager).
5. **Volume structure** mirrors the series: 1 Scope; 2 The Role-Foundation Method; 3-7 the five families; 8 Role-to-Factory Mapping (DF-G27/DF-G28 instantiations); 9 Agent Adherence Checklist; 10 Extensibility and Cross-References.
6. **Citation discipline**: every practice a role executes cites its owning volume (test strategy → Vol 10; secure development → Vol 3; GitOps/release gates → Vol 9; harness/delegation/evaluation → Vol 15; bounded agency → Vol 7 AI domain; factory authority → Vol 12 DF statements). The role statement states only the role-level delta (what this role must ensure exists, decides, or hands off).
7. **`openspec/config.yaml` rules quoting fix in the same lane**: the 2026-12-05 `rules.proposal` entries contain `: ` and parse as YAML mappings, so the branch/worktree + proposal rule fails to load (CLI warning on every command). Fix by quoting the two entries. Kept in this change because this is the first change the rule governs — shipping the volume with the rule still broken would leave the lane's own governance unenforced.
8. **Evidence base**: role content is grounded in the series' own canon (each role executes practices its volumes own) and established role models (SDLC role definitions, DORA research, SRE and platform-engineering practice, privacy/accessibility mandates); a currency pass on titles and boundaries runs at apply. No platform facts that expire — the vol-21-style first-party research lanes are not needed here.

## Risks / Trade-offs

- [Catalog omissions — a real role the user expects is missing] → Nineteen roles cover the idea-to-production arc end to end; near-roles are folded as named variants; the extensibility section invites additive role sections (new roles take the next unused RL numbers, per charter §3.4).
- [Overlap with Vol 12 §8 — restating authority limits] → Boundary pinned in the spec delta: Vol 12 owns system-level organization and authority limits; Vol 22 owns role descriptions and instantiations, citing DF-G27/DF-G28. The role-to-factory mapping section cites, never restates.
- [Volume size — 19 role sections inflate] → Fixed eight-part contract bounds each section; statements per role capped at ~4; narrative carries the description compactly (series-register prose, not handbook length).
- [Identifier numbering drift] → All `RL` numbers assigned in section order in one apply; apply-time sweep verifies no `RL` identifier exists elsewhere and no existing identifier changes meaning.
- [AGENTS.md/README drift] → Both updated in the same change; verification step diffs the described series against `src/`.

## Migration Plan

Additive only — no migration. Rollback: the lane branch reverts cleanly; `git revert` of the merge commit removes the volume and restores charter/spec text byte-for-byte (no existing lines are modified except the charter/spec/AGENTS/README additive extensions and the config.yaml quoting fix).

## Open Questions

None material — the catalog and volume class were confirmed by the user; per-role statement counts and exact section wording settle at apply under the fixed contract.

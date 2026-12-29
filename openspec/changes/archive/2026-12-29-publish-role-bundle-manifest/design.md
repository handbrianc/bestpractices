# Design

## Context

See `proposal.md - Why`. Unicron's `crates/config` bundle module loads `bundles.json` from the sidecar repository root, parses strict JSON with schema `1` and only the fields `schema`, `universal`, and `roles`, validates every id against the indexed library built from `src/*.md`, deduplicates preserving first occurrence, applies ancestor subsumption, and enforces caps before writing project memory. The library indexes selectable pieces from Markdown headings without code fences: document keys are file stems (`vol-NN-<topic>`), heading ids are `<doc-key>#<heading-slug>` where the slug keeps lowercase ASCII alphanumerics joined by single hyphens (punctuation and markup stripped; empty slug becomes `section`), and duplicates receive numeric suffixes. Root `AGENTS.md` is not part of `src/` and must stay outside the library and manifest.

The sidecar is a documentation repository with no build step. Its OpenSpec workflow requires a proposal, spec delta, tasks, archive/sync, and a pull request to `main`; this change is authored on branch `publish-role-bundle-manifest`.

## Goals / Non-Goals

**Goals:**
- Publish a valid root `bundles.json` that Unicron can load and resolve without fallback selection.
- Cover all sixteen Unicron role slugs, including the four core roles and twelve specialist roles.
- Keep the shared universal base substantive and compact: charter precedence, exceptions, universal guardrails, compliance gates, and self-audit checklist, with exact existing piece ids.
- Stay inside all caps after resolution: universal ≤20 pieces and ≤8,000 characters; each role ≤25 pieces and ≤10,000 characters; each combined universal+role ≤40 pieces and ≤18,000 characters.
- Document the manifest contract and maintenance expectations so future volume edits keep ids and caps valid.
- Leave every file under `src/` unchanged.

**Non-Goals:**
- No new statements, volumes, identifiers, or narrative edits in `src/`.
- No prose guardrail text in `bundles.json`; the manifest is selection metadata only.
- No new validation tooling or dependency in the repository; Unicron remains the consumer that enforces the schema and caps.
- No guarantee that role overlays are exhaustive of every relevant section; the optional lookup library remains the on-demand reference path.
- No edits to Unicron or Pong repositories in this change.

## Decisions

- **D1 - Root-level schema 1 manifest.** Place `bundles.json` at the repository root beside `README.md` and `AGENTS.md`, outside `src/`. The object carries `schema: 1`, `universal: [piece-id...]`, and `roles: { "<role>": [piece-id...] }`. Unicron's strict parser rejects other fields, so the manifest intentionally has no metadata, comments, or prose. Alternative rejected: YAML or per-role files because the consumer expects one strict JSON manifest at the root.
- **D2 - Universal base selects charter machinery and binding guardrails.** The universal array selects `vol-00-charter#3-1-precedence-order`, `vol-00-charter#3-3-exceptions`, `vol-00-charter#5-universal-guardrails`, `vol-00-charter#7-2-compliance-gates`, and `vol-00-charter#7-3-universal-self-audit-checklist` in that order: 5 pieces, 7,525 characters. This gives every role the precedence ladder, exception process, ten cross-volume guardrails, compliance gates, and self-audit checklist within the 8,000-character base cap. Alternative rejected: selecting whole Vol 0 sections (far over the cap) or only procedural charter sections without the ten universal guardrails.
- **D3 - Role overlays are curated per role within budgets.** Each role selects leaf-level sections from the owning volumes, ordered from governing principles and guardrails through role-specific practice, and no role repeats a universal id. Selected pieces are exact ids from the indexed library; no root `AGENTS.md` content and no prose text appears. Character budgets include the 7,525-character universal base, leaving at least 488 characters of headroom under the 18,000 combined cap for the largest role. Alternative rejected: including whole chapters or all role-foundation sections, which would exceed piece or character caps.
- **D4 - All sixteen Unicron role slugs are present.** The `roles` object includes `planner`, `ux_researcher`, `product_designer`, `gatekeeper`, `implementer`, `frontend_engineer`, `data_engineer`, `ai_ml_engineer`, `platform_engineer`, `security_engineer`, `technical_writer`, `verifier`, `devops_release_engineer`, `site_reliability_engineer`, `support_engineer`, and `privacy_compliance_engineer`. Every value is an array of exact piece ids; empty arrays are syntactically allowed but none are used because each role has role-specific guidance.
- **D5 - Resolution and caps are checked after deduplication and subsumption.** The manifest lists only distinct, non-overlapping leaf pieces so resolved counts equal listed counts. If a future edit adds a duplicate or an ancestor/descendant pair, Unicron resolves it once and applies caps to the resolved bundle; the sidecar contract requires the resolved manifest to remain within caps. Alternative rejected: relying on duplicate/ancestor resolution to hide intentional bloat.
- **D6 - Contract is documented beside the library and captured in the capability spec.** `README.md` explains the manifest shape, role list, exact-id form, caps, fail-closed behavior, and update discipline for external consumers; `AGENTS.md` records the layout and convention that every manifest change must be validated against the indexed library; the `best-practices-library` delta records the normative requirement and scenarios. Alternative rejected: documenting only in the Unicron repository, which would leave the sidecar contract without a source-of-truth owner.
- **D7 - Verification mirrors the consumer.** Validation parses `src/*.md` with the same heading/fence/slug rules as Unicron's library indexer, checks every listed id exists and is unique, checks resolved piece and character counts against all caps, verifies all sixteen roles are present, and parses the manifest as strict JSON. This change is documentation-only, so no script is committed; the procedure is recorded in tasks and `AGENTS.md`.

## Risks / Trade-offs

- **Heading edits invalidate piece ids** - adding or renaming a heading under `src/` can change a slug the manifest names, causing Unicron to fail closed with an unknown-id error. Mitigation: `AGENTS.md` requires manifest validation against the indexed library whenever source headings change.
- **Cap headroom is tight for large roles** - the universal base consumes 7,525 of the combined 18,000-character budget, so role overlays are near their own 10,000-character cap. Mitigation: leaf-level selections and documented headroom; future edits must verify resolved totals after subsumption.
- **Role overlays omit useful sections** - curated role bundles cannot include every relevant passage. Mitigation: the contract keeps the manifest to high-value selected pieces while the lookup library remains the on-demand reference path; roles can be updated in later additive changes.
- **Consumer-only enforcement** - no validator runs in this repository. Mitigation: the manifest contract is explicit, the spec carries scenarios, and the change's verification checks exact ids and caps against the library representation.
- **Root guidance exclusion** - repository `AGENTS.md` is useful to contributors but must not leak into guardrails. Mitigation: the manifest names only `src/` piece ids and the contract states `AGENTS.md` stays outside the library and manifest.

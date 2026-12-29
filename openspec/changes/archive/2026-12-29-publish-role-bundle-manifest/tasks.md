# Tasks

## 1. Manifest authoring

- [x] 1.1 Create root `bundles.json` with strict schema-1 JSON (`schema`, `universal`, `roles` only): universal array of exact charter piece ids covering precedence, exceptions, universal guardrails, compliance gates, and universal self-audit checklist; `roles` object covering all sixteen Unicron role slugs (`planner`, `ux_researcher`, `product_designer`, `gatekeeper`, `implementer`, `frontend_engineer`, `data_engineer`, `ai_ml_engineer`, `platform_engineer`, `security_engineer`, `technical_writer`, `verifier`, `devops_release_engineer`, `site_reliability_engineer`, `support_engineer`, `privacy_compliance_engineer`) with exact `src/` piece ids only, no duplicates or ancestor/descendant overlaps, and no repository prose
- [x] 1.2 Validate `bundles.json` against the indexed `src/` library using the heading/fence/slug parsing rules: parse strict JSON, confirm every id exists exactly once in the library, resolve all bundles, and verify universal ≤20 pieces/8,000 chars, each role ≤25 pieces/10,000 chars, and each combined bundle ≤40 pieces/18,000 chars; record the piece and character counts in the change verification summary

## 2. Contract documentation

- [x] 2.1 Update `README.md` with the `bundles.json` repository-layout row and a role-bundles contract section stating the schema-1 shape (`schema`, `universal`, `roles`), the sixteen role slugs, exact `<doc-key>#<heading-slug>` id form from indexed `src/` headings, caps, duplicate/ancestor resolution, fail-closed error behavior, exclusion of root `AGENTS.md`, and maintenance/validation duties; verify links and headings render correctly
- [x] 2.2 Update `AGENTS.md` repository layout and conventions to record root `bundles.json`, the manifest contract, and the requirement to revalidate ids, resolution, and caps whenever source headings or the manifest change, and add manifest validation to the verification guidance; verify existing workflow rules remain intact

## 3. Specification sync and validation

- [x] 3.1 Confirm the delta requirement records schema 1, all sixteen roles, exact-id vocabulary, caps, resolution, fail-closed behavior, `AGENTS.md` exclusion, fingerprint participation, and documentation/validation duty; sync it into `openspec/specs/best-practices-library/spec.md` per the OpenSpec archive workflow without altering existing requirements or `src/` content
- [x] 3.2 Run `openspec validate --all` and confirm it passes; after archive run `openspec validate --archived` and confirm it passes; verify no file under `src/` changed

## 4. Landing

- [x] 4.1 Commit the change on branch `publish-role-bundle-manifest`, push the branch, and open a pull request against `main` whose description links this proposal; do not push directly to `main`

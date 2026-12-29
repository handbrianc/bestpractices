# IT Best Practices

A compilation of information technology best practices, primarily in Markdown.

## Repository layout

| Path | Purpose |
| --- | --- |
| `src/` | The best-practice documents (Markdown) — one topic per file |
| `bundles.json` | Root selection manifest consumed by Unicron: schema version 1, universal base plus per-role exact piece-id arrays (no prose guardrail text) |
| `openspec/` | [OpenSpec](https://github.com/Fission-AI/OpenSpec) workspace: `specs/` for current specifications, `changes/` for change proposals and their archive |
| `.opencode/` | OpenCode integration: OpenSpec skills and `opsx-*` slash commands |

## The volume series

Twenty-three volumes in `src/`, numbered so each class occupies one contiguous
block; read in number order:

| Volumes | Group | Covers |
| --- | --- | --- |
| `vol-00` | Charter | Conventions, statement classes, identifier scheme, precedence, agent adherence protocol |
| `vol-01`–`vol-11` | Core statement volumes | Software engineering, dependencies/supply chain, security, infrastructure, data, eventing, AI-native engineering, architecture, delivery/operations, QA, frontend/UI |
| `vol-12` | Dark factory | The agentic software factory as a first-class system |
| `vol-13`–`vol-15` | AI practice deep-dives | Practice manuals for Vol 7: prompt engineering (§3), context engineering (§4), agentic engineering (§5) |
| `vol-16`–`vol-19` | Companion volumes (advisory) | Agile-planning research reports: requirements to epics, story mapping, human-centered design, epic to solution architecture |
| `vol-20` | Companion volume (advisory) | Legal & regulatory compliance research report: obligations of internet-accessible applications by jurisdiction, with launch checklists and an obligation register |
| `vol-21` | Hardware practice (statement volume) | Embedded & edge hardware: microcontroller-class firmware (ESP32, Raspberry Pi Pico, Arduino as representative instances) and SBC-class edge Linux (Raspberry Pi family) |
| `vol-22` | Role foundations (statement volume) | Full job descriptions of the roles that take software from idea to maintained production, each written as a foundation from which an agent supporting dark factory agents is instantiated |

## Role bundles (`bundles.json`)

Unicron builds role project memory deterministically from `bundles.json` at this repository's root. The manifest is selection metadata only — it names exact piece ids from the indexed `src/` library and carries no guardrail prose. Root `AGENTS.md` stays outside both the library and the manifest. Excerpt of the shape (the published manifest covers all sixteen roles):

```json
{
  "schema": 1,
  "universal": ["vol-00-charter#3-1-precedence-order"],
  "roles": {
    "planner": ["vol-16-requirements-to-epics#2-1-the-invest-standard-for-stories-wake-2003"],
    "implementer": ["vol-01-software-engineering-foundations#2-1-clarity-and-structure"]
  }
}
```

- **Shape.** Strict JSON object with exactly `schema` (integer `1`), `universal` (array of exact piece ids), and `roles` (object mapping role slugs to arrays of exact piece ids). Duplicate ids are resolved once preserving first occurrence, and an ancestor selection subsumes its descendant range.
- **Piece ids.** Every id is `<doc-key>#<heading-slug>` from an existing Markdown heading in `src/*.md` outside a code fence: the document key is the file stem (for example `vol-01-software-engineering-foundations`), and the heading slug lowercases ASCII alphanumerics and joins runs with single hyphens (punctuation and markup are stripped; an empty slug becomes `section`; duplicate slugs receive numeric suffixes). Unknown ids, malformed JSON, unsupported schema, non-array entries, or a missing manifest fail closed in Unicron with the `bestpractices_bundle` stage — there is no fallback selection.
- **Role slugs.** `roles` covers Unicron's sixteen factory roles: `planner`, `ux_researcher`, `product_designer`, `gatekeeper`, `implementer`, `frontend_engineer`, `data_engineer`, `ai_ml_engineer`, `platform_engineer`, `security_engineer`, `technical_writer`, `verifier`, `devops_release_engineer`, `site_reliability_engineer`, `support_engineer`, and `privacy_compliance_engineer`.
- **Caps.** Resolved counts are bounded by the consumer: universal ≤20 pieces and ≤8,000 characters; each role ≤25 pieces and ≤10,000 characters; each combined universal-plus-role bundle ≤40 pieces and ≤18,000 characters (characters measured on verbatim piece text). The manifest bytes and resolved structure participate in the deterministic library fingerprint, so a manifest-only change invalidates stored project memory.
- **Maintenance.** Heading edits, added statements, or volume restructuring can invalidate ids or change character counts. Whenever `src/` headings or `bundles.json` change, revalidate every listed id against the indexed library and recheck resolved caps before opening a pull request. Do not place repository guidance or prose guardrails in the manifest.

## Working with OpenSpec

Every change - no exceptions, including small edits - follows the full
spec-driven workflow (schema configured in `openspec/config.yaml`): a
dedicated branch or worktree, then

- `/opsx-propose` — propose a new change with specs and tasks
- `/opsx-apply` — implement the tasks from a change
- `/opsx-archive` — archive a completed change

and finally a pull request against `main` — the PR is the only route to
`main`; direct pushes are prohibited.

## Contributing documents

- One topic per file, named in kebab-case (e.g. `backup-and-restore.md`).
- Start each document with an `# Title` and a one-paragraph summary.

# IT Best Practices

A compilation of information technology best practices, primarily in Markdown.

## Repository layout

| Path | Purpose |
| --- | --- |
| `src/` | The best-practice documents (Markdown) — one topic per file |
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

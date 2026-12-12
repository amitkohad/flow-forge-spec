# Flowforge Spec Kit (`flow-froge-spec`)

Spec-driven specifications for **Flowforge** — a Temporal-backed low-code / no-code platform.

> Repo spelling is `flow-froge-spec` (historical). Product brand in all docs is **Flowforge**.

## Layout (GitHub Spec Kit)

```text
├── .specify/
│   ├── memory/constitution.md    # Project principles + ten capability gates
│   ├── templates/                # spec / plan / tasks / checklist / constitution
│   └── scripts/bash/             # Spec Kit helper scripts
├── specs/
│   ├── 000-product-overview/     # Product + capability map
│   ├── 001…005-…                 # Capability #2 workflow deep specs (Temporal)
│   └── 006…014-…                 # Capabilities #1, #3–#10
├── adr/                          # Architecture decision records
└── docs/                         # Indexes and cross-links
```

Feature folders follow Spec Kit: `spec.md` (required), plus `plan.md` / `tasks.md` for planned work.

## Ten core capabilities

| # | Capability | Primary specs |
| --- | --- | --- |
| 1 | Visual application builders | `specs/006-visual-app-builder` |
| 2 | Workflow & process automation | `specs/001`–`005` (canvas, joins, approvals, schedules, runs) |
| 3 | Data modeling & management | `specs/007-data-modeling` |
| 4 | Integrations & connectors | `specs/008-connectors` |
| 5 | Templates & pre-built components | `specs/009-templates-components` |
| 6 | Deployment & hosting | `specs/010-publish-hosting` |
| 7 | Collaboration & governance | `specs/011-governance-rbac` |
| 8 | Extensibility | `specs/012-extensibility` |
| 9 | Responsive & multi-channel | `specs/013-multichannel` |
| 10 | Analytics & monitoring | `specs/014-analytics-monitoring` (+ `005-run-browser`) |

Start at [`specs/000-product-overview/spec.md`](specs/000-product-overview/spec.md) and [`.specify/memory/constitution.md`](.specify/memory/constitution.md).

## Platform language

- **Durable execution:** Temporal **Python** SDK — interpreter Workflow, Activities, Python sandbox (ADR 0004)  
- **Designer / product UI:** **Python + React** — FastAPI BFF/API + React SPA (not TypeScript/Node-only designer)  

## Research sources (encoded, not reinvented)

- Architecture plan: Temporal Cloud + platform Workers; interpreter Workflow; Fairness/TQ tenancy  
- End-user flow + Figma: Flows home, Designer (dotted grid, edge `+`, Split/Merge), Publish, Run detail, Approvals, Schedules  
- Join policies: Wait all / Wait any / N of M / Fail fast / Ignore failures / timeouts  
- Language decision: Python Workers + sandbox (ADR 0004)  

## Spec Kit usage

Templates and scripts mirror [github/spec-kit](https://github.com/github/spec-kit). Acceptance-depth and ADRs follow patterns from `amitkohad/rolevia_specs` without replacing Spec Kit structure.

```bash
# Example: create a new feature folder (after Spec Kit CLI/scripts are configured)
.specify/scripts/bash/create-new-feature.sh "my-feature-name"
```

## License / status

Draft specifications for MVP and near-term roadmap. Implementation lives in separate application repos.

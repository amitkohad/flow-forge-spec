# Flowforge Constitution

**Product:** Flowforge (repo: `flow-froge-spec`)  
**Domain:** Temporal-backed low-code / no-code (LCNC) platform

## Core Principles

### I. Temporal as Platform, Not Fork
Flowforge MUST build on Temporal Cloud (MVP) and platform-managed Workers via official SDKs/APIs. The product MUST NOT fork, reimplement, or patch Temporal Server for MVP features. Durable timers, retries, history, matching, Schedules, Visibility, and Updates remain Temporal’s responsibility.

### II. Interpreter Workflow First
MVP execution MUST use a single generic interpreter Workflow (e.g. `LcncFlow` / `FlowforgeFlow`) that runs versioned IR from published flow definitions. Connector side effects MUST run as Activities. Codegen MAY be added later; it MUST NOT block MVP.

### II-a. Python Platform Stack (Workers + Web)
Platform Workers, the interpreter Workflow, and connector/sandbox Activities MUST use the **Temporal Python SDK**. Extensibility MVP custom snippets MUST prefer a **sandboxed Python** step (not JavaScript) unless a later ADR explicitly adds dual-language.

The **Designer and product web UI MUST also be Python + React**: a Python web API (canonical MVP pattern: **FastAPI**) serving or coexisting with a **React** SPA for canvas, Flows home, Approvals, Schedules, and app-builder surfaces. Do **not** specify a TypeScript/Node-only designer backend. React component code may use JSX/TSX for the SPA, but the application server, BFF, and Workers remain Python (ADR 0004).

### III. Ten Capabilities Are First-Class
Every roadmap and constitution-compliant feature MUST map to one or more of:

1. Visual application builders  
2. Workflow and process automation  
3. Data modeling and management  
4. Integrations and connectors  
5. Templates and pre-built components  
6. Deployment and hosting  
7. Collaboration and governance  
8. Extensibility  
9. Responsive and multi-channel output  
10. Analytics and monitoring  

Specs MUST state MVP vs later for each capability they touch. Capability #2 (workflow automation) is the Temporal-deep core for MVP; other capabilities MUST still have explicit Spec Kit feature folders so none are missing.

### IV. Determinism and Side-Effect Boundaries
Interpreter Workflow code MUST remain deterministic (Workflow APIs for time/randomness; no direct I/O). All external I/O (HTTP, DB, email, SaaS, secrets fetch) MUST occur in Activities with idempotency and retry-safe design. Human-in-the-loop MUST prefer Temporal **Updates** (sync ack) over Signals unless fire-and-forget is required.

### V. Immutable Publish + Pinned Runs
Publishing MUST create an immutable `flow_version`. New runs MUST pin that version (Search Attributes + memo). In-flight runs MUST stay on their pinned IR. Breaking connector changes MUST use new Activity type names or explicit versions—never silent signature changes.

### VI. Tenancy: Fairness / Task Queues First
MVP multi-tenancy MUST start with `TenantId` Search Attribute plus Task Queue Fairness (or per-tenant Task Queues). Namespace-per-tenant is enterprise/rare and MUST NOT be the default at scale. Product RBAC is separate from Temporal Cloud RBAC and MUST be enforced in the platform plane.

### VII. Visibility Without Secrets
Run lists MUST use Temporal Visibility with List Filters. Detail views MUST fall back to authoritative Describe when needed (Visibility is eventually consistent). Search Attributes MUST NEVER contain PII or secrets. Connector credentials MUST live in a secret store, not Temporal payloads or Visibility.

### VIII. Spec-Driven Delivery
Features MUST be specified under `specs/NNN-name/` with Spec Kit artifacts (`spec.md`, and `plan.md` / `tasks.md` when planned). User stories need priorities, independent tests, and Given/When/Then acceptance. Non-goals and Temporal mapping notes are required for orchestration-touching features. Constitution supersedes informal chat decisions.

### IX. Simple Mode Before Power
Expose Zapier/n8n-class Core canvas and app-builder surfaces first. Temporal power (raw retry policies, Local Activities, Nexus, Worker Versioning UX, custom Search Attributes) MUST sit behind Advanced or later phases unless a Core story explicitly requires it.

### X. Observability and Governance by Default
Platform audit (who published, who approved), org/project RBAC stubs, and run/ops monitoring MUST be designed in from MVP stubs—not bolted on after scale. Analytics (capability #10) includes both product usage metrics and Temporal-backed run Visibility.

## Capability Gates

| # | Capability | MVP posture | Later |
| --- | --- | --- | --- |
| 1 | Visual app builders | Screens/forms for internal tools (stub/near-term after workflow MVP) | Full dashboards, mobile layout studio |
| 2 | Workflow automation | Designer canvas, Split/Merge joins, Update approvals, Schedules, Runs | Nexus, codegen, advanced Schedule policies |
| 3 | Data modeling | Entity/table stubs + connector-backed data | Built-in DB, relationships, views without SQL |
| 4 | Integrations | HTTP, Webhook, email/Slack, Python sandbox step | CRM/ERP/payments marketplace |
| 5 | Templates | Starter flow templates (approval, sync) | App packs: auth, carts, CRM kits |
| 6 | Deploy/hosting | One-click publish of flow versions to env; managed Python Workers | Customer-hosted Workers, BYO Temporal |
| 7 | Collaboration/governance | Version history, editor/publisher/operator RBAC v0 | Commenting, enterprise audit/compliance packs |
| 8 | Extensibility | Python sandbox step (low-code) | Plugin SDK, custom Python Activities |
| 9 | Multi-channel | Responsive web internal tools | Mobile/PWA/shared design targets |
| 10 | Analytics/monitoring | Run browser + Temporal Visibility; basic fail rates | Product usage analytics, SLA warehouse |

## Non-Negotiable Non-Goals (MVP)

- Forking Temporal Server into the product  
- Replacing Temporal Web UI entirely (deep links OK)  
- Full Nexus marketplace day one  
- Namespace-per-customer as default tenancy  
- Storing secrets or PII in Search Attributes  

## Governance

- This constitution supersedes conflicting feature docs; amend via PR with version bump.  
- MAJOR: remove/redefine principles; MINOR: add principles or capability gates; PATCH: clarifications.  
- All feature `plan.md` files MUST include a Constitution Check.  
- Product decisions that contradict research docs (`architecture plan`, end-user flow, Figma) require an ADR under `adr/`.

**Version**: 1.2.0 | **Ratified**: 2026-12-12 | **Last Amended**: 2026-12-12

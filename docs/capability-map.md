# Flowforge — Capability map

Maps the ten LCNC core capabilities to Spec Kit features, MVP vs later, and Temporal touchpoints.

| # | Capability | Spec folders | MVP | Later | Temporal mapping |
| --- | --- | --- | --- | --- | --- |
| 1 | Visual application builders | `006-visual-app-builder` | Internal-tool screens/forms shell | Full layout studio, dashboards, mobile designer | App actions may `StartWorkflow` / Update; UI is platform |
| 2 | Workflow & process automation | `001`–`005` | Canvas, Split/Merge, Update approvals, Schedules, Runs | Nexus, codegen, advanced Schedule UX | Python interpreter Workflow; Activities; Updates; Schedules; Visibility |
| 3 | Data modeling & management | `007-data-modeling` | Schema stubs + connector-backed CRUD | Built-in DB, relationships, views, no-SQL forms | Data access via Activities; definitions in platform DB |
| 4 | Integrations & connectors | `008-connectors` | HTTP, Webhook, email/Slack, Python sandbox | CRM/ERP/payments/storage marketplace | Python Activities (+ retries/heartbeats); secrets outside Temporal |
| 5 | Templates & pre-built components | `009-templates-components` | Flow starters (approval, sync) | Auth/notif/reporting/cart/CRM packs | Templates compile to same IR / Workflow type |
| 6 | Deployment & hosting | `010-publish-hosting` | Publish immutable version; managed Python Workers/Cloud | BYO Temporal; customer Workers | Python Worker fleet; optional Worker Versioning later |
| 7 | Collaboration & governance | `011-governance-rbac` | RBAC v0, version history, publish audit | Comments, compliance exports | Platform audit DB; Temporal Cloud RBAC separate |
| 8 | Extensibility | `012-extensibility` | Python sandbox Activity | Plugin SDK, custom Python Activities | Sandboxed Activities; never Workflow-side I/O |
| 9 | Responsive & multi-channel | `013-multichannel` | Responsive web for internal tools | Mobile, PWA, shared design | Channel is presentation; orchestration unchanged |
| 10 | Analytics & monitoring | `014-analytics-monitoring`, `005-run-browser` | Run browser + Visibility; fail-rate basics | Product analytics, SLA warehouse | Visibility List/Describe; history for debug; metrics |

## Screen inventory (capability #2 UX)

| Screen | Spec |
| --- | --- |
| Flows home | `001-workflow-automation` |
| Designer (canvas) | `002-canvas-split-merge` |
| Publish | `010-publish-hosting` |
| Run detail | `005-run-browser` |
| Approvals | `003-human-approvals` |
| Schedules | `004-schedules` |

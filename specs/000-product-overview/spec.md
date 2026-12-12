# Feature Specification: Flowforge Product Overview

**Feature Branch**: `000-product-overview`  
**Created**: 2026-12-12  
**Status**: Draft  
**Input**: Flowforge Temporal LCNC platform — ten core capabilities, MVP + near-term

## Summary

Flowforge is a low-code / no-code platform for ops builders (persona: Priya Shah, Acme Ops). Builders design apps and durable workflows without writing Temporal SDK code. Runtime: Temporal Cloud + **platform Python Workers** (Temporal Python SDK); interpreter Workflow + connector Activities. **Designer and product UI: Python + React** (FastAPI + React SPA; ADR 0004).

Primary UX chrome (Figma): charcoal shell, copper accent, IBM Plex Sans; workflow canvas uses light dotted grid.

## Ten capabilities (first-class)

See [docs/capability-map.md](../../docs/capability-map.md) and constitution §III.

| # | Capability | MVP intent | Spec Kit home |
| --- | --- | --- | --- |
| 1 | Visual application builders | Near-term after workflow core: screens/forms for internal tools | `006` |
| 2 | Workflow & process automation | **MVP core** — canvas, joins, approvals, schedules, runs | `001`–`005` |
| 3 | Data modeling & management | Stubs + connector-backed data | `007` |
| 4 | Integrations & connectors | HTTP/Webhook/email/Slack/Python sandbox pack | `008` |
| 5 | Templates & pre-built components | Flow starter templates | `009` |
| 6 | Deployment & hosting | One-click publish; managed Python Workers | `010` |
| 7 | Collaboration & governance | RBAC v0 + version history | `011` |
| 8 | Extensibility | Python sandbox step | `012` |
| 9 | Responsive & multi-channel | Responsive web internal tools | `013` |
| 10 | Analytics & monitoring | Run Visibility + basic ops metrics | `014`, `005` |

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Ship Vendor onboarding end-to-end (Priority: P1)

Priya opens Flows, builds Vendor onboarding on the canvas (Split → parallel checks → Merge → Human Approve → Notify), publishes v4 to Prod, watches a run, Finance clears the approval Update, and creates a Nightly sync Schedule.

**Why this priority**: Proves capability #2 + #4 + #6 + #7 + #10 happy path.

**Independent Test**: Demo flow survives Worker restart mid-run; non-engineer completes without SDK.

**Acceptance Scenarios**:

1. **Given** Acme Ops / Prod workspace, **When** Priya completes the journey map screens (Home → Designer → Publish → Run → Approvals → Schedules), **Then** each screen fulfills its feature spec acceptance criteria.  
2. **Given** a published flow version, **When** a Worker restarts during an Activity, **Then** the run resumes without manual recovery.

### User Story 2 - Capability coverage without Temporal fork (Priority: P1)

Architecture and specs encode all ten capabilities with MVP vs later, without forking Temporal Server.

**Why this priority**: Constitution I + III.

**Independent Test**: Capability map lists all ten; each has a `specs/` folder.

**Acceptance Scenarios**:

1. **Given** this repo, **When** a reviewer opens `docs/capability-map.md`, **Then** capabilities 1–10 each link to at least one feature folder with MVP/later stated.

### Edge Cases

- Compliance requiring self-hosted Temporal → BYO path (later), same Worker IR  
- Tenant noisy neighbor → escalate Fairness → per-tenant TQ (ADR 0003)

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: Product MUST expose Flows, Designer, Publish, Runs, Approvals, Schedules as MVP workflow surfaces.  
- **FR-002**: Runtime MUST use Temporal Cloud + platform **Python** Workers with interpreter Workflow (ADR 0001, 0002, 0004).  
- **FR-003**: Specs MUST cover all ten capabilities with MVP vs later.  
- **FR-004**: Brand name in docs is Flowforge; repo folder name remains `flow-froge-spec`.  
- **FR-005**: Human approvals MUST use Temporal Updates by default.  
- **FR-006**: Tenancy MVP MUST use Fairness/`TenantId` before Namespace-per-tenant.

### Key Entities

- **Organization / Tenant**: Product isolation unit; maps to Fairness key + `TenantId` SA  
- **FlowDefinition / flow_version**: Immutable published IR + metadata in platform DB  
- **Run**: Temporal Workflow Execution  
- **Connector**: Activity implementation + auth config  
- **AppScreen** (near-term): Visual builder page bound to data/actions  

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: Non-engineer ships approval + HTTP flow in one session.  
- **SC-002**: All ten capabilities have Spec Kit feature folders.  
- **SC-003**: Zero MVP requirements that require forking Temporal Server.

## Assumptions

- Figma file `h5gLcqIZmtUozN2MtIUjOH` is UX source of truth for workflow screens.  
- Vertical for first connectors is ops/approval + HTTP integrations.  
- App builder (cap #1) follows workflow MVP chronologically but is specified now.  
- Interpreter / Activities / sandbox use Temporal **Python** SDK; Designer/web use **FastAPI + React** (ADR 0004). No TypeScript/Node-only designer backend.

## Non-Goals

- Replacing Temporal Web UI  
- Full Nexus marketplace in MVP  
- Mobile native apps in MVP  

## Temporal Mapping Notes

| Concept | Temporal |
| --- | --- |
| Flow run | Workflow Execution (Python interpreter Worker) |
| Step / connector | Python Activity |
| Approval | Update (Python Workflow handler) |
| Cron / nightly | Schedule |
| Run list/search | Visibility + Search Attributes |
| Progress panel | Query |
| Custom snippet | Sandboxed Python Activity |

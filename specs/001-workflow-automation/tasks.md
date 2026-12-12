# Tasks: Workflow & Process Automation

**Input**: `specs/001-workflow-automation/`  
**Prerequisites**: constitution, ADR 0001–0003, spec.md, plan.md

## Phase 1: Setup

- [ ] T001 Create app-repo project structure (Python BFF + `temporalio` worker, TypeScript/React frontend shells)
- [ ] T002 [P] Provision Temporal Cloud Namespace + API keys/mTLS
- [ ] T003 [P] Postgres schema for Flow / FlowVersion

## Phase 2: Foundational

- [ ] T004 Register Python interpreter Workflow + noop Activity on Worker (`temporalio`)
- [ ] T005 BFF: create/list flows; save draft graph JSON (Python client start preferred)
- [ ] T006 Start Workflow with `TenantId`, `FlowId`, `FlowVersion` Search Attributes
- [ ] T007 Fairness key = tenant on Workflow starts

**Checkpoint**: Hello-world IR “HTTP then done” runs on Cloud via Python Worker

## Phase 3: User Story 1 — Flows home (P1)

- [ ] T008 [US1] Flows list UI with search/filter and version status
- [ ] T009 [US1] New flow → empty draft → open Designer shell
- [ ] T010 [US1] Sidebar nav stubs: Runs, Approvals, Schedules, Connectors

## Phase 4: User Story 2 — Linear process (P1)

- [ ] T011 [US2] IR schema for Manual, HTTP, Wait, End nodes
- [ ] T012 [US2] Interpreter executes linear IR
- [ ] T013 [US2] Publish gate: validate graph before immutable version (see `010`)

## Phase 5: User Story 3 — Triggers (P2)

- [ ] T014 [US3] Manual Run now from UI
- [ ] T015 [US3] Webhook trigger endpoint → StartWorkflow

## Phase 6: Polish

- [ ] T016 Restart resilience test mid-Activity
- [ ] T017 [P] Docs link screens to Figma frame names

## Dependencies & Execution Order

Setup → Foundational → US1 → US2 → US3 → Polish. Canvas Split/Merge (`002`) can parallelize after T011 IR schema exists.

# Implementation Plan: Workflow & Process Automation

**Branch**: `001-workflow-automation` | **Date**: 2026-12-12 | **Spec**: [spec.md](./spec.md)

## Summary

Deliver Flows home + definition store + interpreter Worker skeleton so graphs become durable Temporal executions. Canvas deep UX in `002`; human/schedule/runs in `003`–`005`.

## Technical Context

**Language/Version**: Python 3.11+ Workers (`temporalio`) + **FastAPI** BFF + **React** Designer SPA  
**Primary Dependencies**: `temporalio`, FastAPI, React (Vite), Postgres (definitions), secret store  
**Storage**: Postgres for Flow/FlowVersion; Temporal for execution state  
**Testing**: pytest + Temporal Python SDK integration tests against Temporal Cloud/dev Namespace  
**Target Platform**: Web SaaS + Python Worker fleet on Linux  
**Project Type**: web-service + Python workers  
**Performance Goals**: Interactive designer; Workflow task latency dominated by Temporal  
**Constraints**: Deterministic interpreter; no PII in Search Attributes  
**Scale/Scope**: Multi-tenant Fairness; MVP single vertical connectors  

## Constitution Check

- [x] I Temporal as platform, not fork  
- [x] II Interpreter first  
- [x] II-a Python durable runtime (ADR 0004)  
- [x] III Capability #2 first-class  
- [x] IV Determinism / Activities for I/O  
- [x] VI Fairness tenancy  
- [x] VIII Spec-driven  

## Project Structure

### Documentation (this feature)

```text
specs/001-workflow-automation/
├── plan.md
├── spec.md
└── tasks.md
```

### Source Code (future app repo — indicative)

```text
backend/   # FastAPI BFF — definition CRUD, start Workflow, auth
worker/    # Python interpreter Workflow + Activities (temporalio)
frontend/  # React SPA — Flows home, Designer shell (served/proxied by FastAPI)
```

**Structure Decision**: Specs-only repo; implementation in application repos later. Full platform stack = Python Workers + FastAPI/React (ADR 0004).

## Complexity Tracking

| Violation | Why Needed | Simpler Alternative Rejected Because |
|-----------|------------|-------------------------------------|
| N/A | — | — |

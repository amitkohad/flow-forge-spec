# Implementation Plan: Workflow & Process Automation

**Branch**: `001-workflow-automation` | **Date**: 2026-12-12 | **Spec**: [spec.md](./spec.md)

## Summary

Deliver Flows home + definition store + interpreter Worker skeleton so graphs become durable Temporal executions. Canvas deep UX in `002`; human/schedule/runs in `003`–`005`.

## Technical Context

**Language/Version**: Python 3.11+ Workers (Temporal Python SDK); platform BFF preferably Python; React/TypeScript designer UI  
**Primary Dependencies**: `temporalio` Python SDK, Postgres (definitions), secret store  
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
backend/   # definition CRUD, start workflow BFF (Python preferred)
worker/    # Python interpreter Workflow + Activities (temporalio)
frontend/  # Flows home, designer shell (TypeScript/React — UI only)
```

**Structure Decision**: Specs-only repo; implementation in application repos later. Durable runtime = Python (ADR 0004).

## Complexity Tracking

| Violation | Why Needed | Simpler Alternative Rejected Because |
|-----------|------------|-------------------------------------|
| N/A | — | — |

---
status: accepted
capabilities: [2, 6, 8]
date: 2026-12-12
---

# ADR 0001: Interpreter Workflow over codegen for MVP

## Context

Flowforge must map a visual flow DSL to durable Temporal execution. Two strategies: (1) one generic interpreter Workflow that runs versioned IR, or (2) codegen that emits native Workflow code per flow.

## Decision

MVP uses an **interpreter Workflow** (`FlowforgeFlow` / `LcncFlow`) plus an Activity catalog. Publishing stores immutable IR; Workers execute the same Workflow type with pinned `flow_version`.

## Consequences

- Instant publish without per-flow deploy pipelines  
- Interpreter MUST stay deterministic; history growth needs Continue-As-New  
- Optional codegen remains Phase 3+ for power users  

## Alternatives considered

- Codegen-first — rejected for MVP (Worker Versioning / deploy complexity)  
- Fork Temporal Server to embed DSL — rejected (wrong layer; constitution I)

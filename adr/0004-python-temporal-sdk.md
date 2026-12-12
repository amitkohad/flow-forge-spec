---
status: accepted
capabilities: [1, 2, 4, 6, 8]
date: 2026-12-12
---

# ADR 0004: Python platform — Temporal SDK Workers + FastAPI/React UI

## Context

Flowforge needs one primary implementation language for Workers (interpreter Workflow + Activities) and for the product web plane (Designer, Flows, Approvals, etc.). An earlier draft allowed a TypeScript-only designer; that is corrected: UI must also be **Python + React**.

## Decision

1. **Durable execution:** **Temporal Python SDK** for platform Workers — interpreter Workflow, connector Activities, Python sandbox Activity.  
2. **Web / Designer:** **Python + React** — canonical MVP pattern **FastAPI** (BFF/API) + **React** SPA (Vite) for Designer canvas, Flows home, Publish, Runs, Approvals, Schedules, Connectors, and visual app builder. FastAPI serves the API and may serve/proxy the SPA build.  
3. **Extensibility MVP:** sandboxed **Python** snippets only; JS dual-language sandbox deferred.  
4. React SPA source MAY use JSX or TSX for components; that does **not** imply a Node/TypeScript application backend. No TypeScript/Node-only designer BFF for MVP.

## Consequences

- Shared Python skills across Workers and API  
- One deploy story: Python services + static React assets  
- Canvas/UI packages stay in the React SPA; Temporal clients in FastAPI/`temporalio` Workers  

## Alternatives considered

- TypeScript Workers — rejected (user-selected Python)  
- TypeScript/React-only designer (Node BFF) — **rejected** (user correction: Designer must be Python + React)  
- Django + React — acceptable alternate Python web stack; FastAPI is the documented default for consistency  
- JS sandbox alongside Python Workers — deferred  

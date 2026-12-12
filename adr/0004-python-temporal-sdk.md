---
status: accepted
capabilities: [2, 4, 6, 8]
date: 2026-12-12
---

# ADR 0004: Temporal Python SDK for durable runtime

## Context

Flowforge Workers must run an interpreter Workflow and connector Activities. Language choice affects SDK idioms, sandbox extensibility, hiring, and ops images. UI (designer) can differ from the execution runtime.

## Decision

**Durable execution runtime is Python** via the official **Temporal Python SDK**:

- Interpreter Workflow and all MVP Activities (HTTP, Webhook handlers as Activities, email/Slack, Python sandbox) are implemented in Python Workers  
- Extensibility MVP custom snippets use a **sandboxed Python** Activity — not JavaScript  
- Dual-language sandboxes (e.g. JS) are deferred unless a future ADR adds them  
- Designer / app-builder UI MAY remain TypeScript/React; BFF MAY be Python (preferred for one language with Workers) or a separate service — presentation is out of band from this ADR’s Worker decision  

## Consequences

- Single Worker language and image for MVP  
- Python sandbox aligns with connector/runtime skills  
- Join-policy / Update / Schedule client usage follows Python SDK patterns  
- Non-Python UI must call platform APIs; browsers never embed Workflow code  

## Alternatives considered

- TypeScript Workers — rejected for this product decision (user-selected Python)  
- Go Workers — rejected for MVP  
- JS sandbox alongside Python Workers — deferred; adds dual runtime surface  

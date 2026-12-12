---
status: accepted
capabilities: [2, 6, 7]
date: 2026-12-12
---

# ADR 0003: Tenancy — Fairness / Task Queues first

## Context

SaaS tenancy isolation options: Fairness keys, Task Queue per tenant, Namespace per tenant. Namespace-per-customer does not scale to large tenant counts.

## Decision

MVP: single (or few) Namespace(s) with **`TenantId` Search Attribute** on every start and **Task Queue Fairness** (fairness key = tenant), escalating to per-tenant Task Queues if needed. Product org/project RBAC is separate.

## Consequences

- Simple ops; Visibility filters by `TenantId`  
- No PII/secrets in Search Attributes  
- Enterprise Namespace-per-customer remains a rare offering later  

## Alternatives considered

- Namespace-per-tenant from day one — rejected as default  
- Shared queues without fairness — rejected (noisy-neighbor risk)

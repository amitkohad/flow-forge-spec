---
status: accepted
capabilities: [2, 4, 6, 10]
date: 2026-12-12
---

# ADR 0002: Temporal Cloud + platform-managed Workers

## Context

Orchestration can run on Temporal Cloud or self-hosted Temporal Server. Workers always run application Workflow/Activity code.

## Decision

MVP default: **Temporal Cloud** Namespaces + **platform-hosted Python Workers** (Temporal Python SDK; see ADR 0004) registering the interpreter Workflow and connector Activities. Self-host / BYO Temporal is Phase 2+.

## Consequences

- Low ops for History/Matching/Visibility  
- Auth via Cloud API keys/mTLS + Cloud RBAC (complementary to product RBAC)  
- Same Python Worker code can later point at BYO endpoints  

## Alternatives considered

- Self-host Temporal Server day one — rejected unless compliance forces it  
- Customer-only Workers day one — deferred; dual mode by Phase 2

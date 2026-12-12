# Feature Specification: Integrations & Connectors (Capability #4)

**Feature Branch**: `008-connectors`  
**Created**: 2026-12-12  
**Status**: Draft  
**Capability**: #4 — **MVP connector pack**; marketplace **later**  

## Scope posture

| Horizon | Scope |
| --- | --- |
| MVP | HTTP, Webhook, email/Slack, JS sandbox step; secrets UX |
| Later | CRM, ERP, payments, spreadsheets, cloud storage marketplace |

## User Scenarios & Testing *(mandatory)*

### User Story 1 - HTTP connector (Priority: P1)

Builder configures HTTP step (method, URL, headers from secrets, body mapping).

**Acceptance Scenarios**:

1. **Given** HTTP node, **When** run executes, **Then** Activity performs request with retries per preset.  
2. **Given** secret header, **When** Activity runs, **Then** secret is fetched from store—not stored in Visibility.

### User Story 2 - Connector catalog (Priority: P2)

Connectors screen lists installed connectors and auth status.

**Acceptance Scenarios**:

1. **Given** Connectors nav, **When** opened, **Then** MVP pack is listed with configure actions.

### Edge Cases

- Activity retry double-charge → idempotency keys required for payments (later connectors)  
- Breaking connector change → new Activity type/version (constitution V)

## Requirements *(mandatory)*

- **FR-001**: MVP MUST ship HTTP, Webhook inbound, email or Slack, JS step.  
- **FR-002**: Credentials MUST live in secret store / KMS.  
- **FR-003**: Connectors MUST be Activities with heartbeat/retry guidance.  
- **FR-004**: Catalog MUST be extensible toward marketplace (capability #5/#8).

### Key Entities

- **ConnectorType**, **ConnectorInstance**, **SecretRef**, **ActivityName**

## Success Criteria

- **SC-001**: Approval+HTTP flow demo uses catalog HTTP connector.  
- **SC-002**: No connector secrets in Search Attributes or logs by default.

## Non-Goals (MVP)

- Full CRM/ERP/payments catalog  
- Customer-authored marketplace publishing  

## Temporal Mapping Notes

Each connector = Activity implementation registered on Workers. Auth material never in Workflow code.

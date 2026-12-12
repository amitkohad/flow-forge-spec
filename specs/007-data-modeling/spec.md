# Feature Specification: Data Modeling & Management (Capability #3)

**Feature Branch**: `007-data-modeling`  
**Created**: 2026-12-12  
**Status**: Draft  
**Capability**: #3 — **MVP stubs** + connector-backed data; **built-in DB later**  

## Scope posture

| Horizon | Scope |
| --- | --- |
| MVP | Entity stubs; forms/views over connector/HTTP data; no raw SQL required for builders |
| Later | Built-in managed DB, relationships, generated forms/views, migrations UX |

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Define entities without SQL (Priority: P1 near-term)

Builder defines a **Vendor** table (fields/types) visually and binds a form/view.

**Acceptance Scenarios**:

1. **Given** data modeler, **When** Priya adds Vendor with name/email/risk fields, **Then** schema stores without writing SQL.  
2. **Given** schema, **When** form bound, **Then** create/read works via platform data Activity or built-in store.

### User Story 2 - Connector-backed records (Priority: P1 MVP)

Until built-in DB ships, builders use connectors (HTTP/DB Activity) as data plane.

**Acceptance Scenarios**:

1. **Given** HTTP connector to CRM, **When** Lookup vendor step runs, **Then** data returns into flow IR variables.

### Edge Cases

- Schema change with in-flight runs → versioned schema / pinned flow IR  
- Cross-tenant data leak → TenantId enforcement on all queries  

## Requirements *(mandatory)*

- **FR-001**: Builders MUST NOT be required to write SQL for MVP happy paths.  
- **FR-002**: MVP MAY use external systems via connectors as system of record.  
- **FR-003**: Later built-in DB MUST isolate per tenant.  
- **FR-004**: Data access from flows MUST use Activities (never Workflow I/O).

### Key Entities

- **DataEntity**, **Field**, **Relationship**, **View**, **FormBinding**

## Success Criteria

- **SC-001**: Vendor entity usable from form or flow without SQL.  
- **SC-002**: Capability #3 documented with MVP vs later.

## Non-Goals (MVP)

- Full relational designer with migrations studio  
- Cross-tenant analytics warehouse  

## Temporal Mapping Notes

All reads/writes are Activities. Entity definitions live in platform DB, not Temporal.

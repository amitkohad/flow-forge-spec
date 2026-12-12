# Feature Specification: Extensibility (Capability #8)

**Feature Branch**: `012-extensibility`  
**Created**: 2026-12-12  
**Status**: Draft  
**Capability**: #8 — **MVP JS sandbox (low-code)**; **plugin SDK later**  

## Scope posture

| Horizon | Scope |
| --- | --- |
| MVP | Sandboxed JS/script step as Activity; pure no-code remains default path |
| Later | Connector plugin SDK, custom Activities, optional codegen export |

## User Scenarios & Testing *(mandatory)*

### User Story 1 - JS step (Priority: P1)

Builder adds **Script** node to transform JSON between HTTP and Approve.

**Acceptance Scenarios**:

1. **Given** Script node with pure function, **When** run executes, **Then** Activity returns transformed payload.  
2. **Given** script tries network I/O, **When** executed, **Then** sandbox denies (network only via other connectors).

### User Story 2 - Plugin SDK (Priority: P3 later)

Partners register custom Activities with schemas appearing in Insert Node popover.

**Acceptance Scenarios**:

1. **Given** later SDK, **When** plugin installed for tenant, **Then** node type appears in catalog.

## Requirements *(mandatory)*

- **FR-001**: MVP MUST offer sandboxed script Activity.  
- **FR-002**: No-code nodes MUST remain usable without scripts.  
- **FR-003**: Custom code MUST NOT run inside Workflow task thread as arbitrary I/O.  
- **FR-004**: Later plugins MUST version like connectors (constitution V).

## Success Criteria

- **SC-001**: Script transforms payload in Vendor onboarding without leaving designer.  
- **SC-002**: Sandbox blocks raw network/fs in tests.

## Non-Goals (MVP)

- Arbitrary npm install on Workers  
- Workflow-side eval of user code  

## Temporal Mapping Notes

Scripts/plugins = Activities. Interpreter remains deterministic.

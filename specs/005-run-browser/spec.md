# Feature Specification: Run Browser & Debug

**Feature Branch**: `005-run-browser`  
**Created**: 2026-12-12  
**Status**: Draft  
**Capability**: #2 (ops) + #10 (monitoring) — **MVP**  

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Runs list (Priority: P1)

**Runs** lists executions via Visibility filters (`TenantId`, `FlowId`, `FlowVersion`, status).

**Acceptance Scenarios**:

1. **Given** multiple runs, **When** Priya filters by FlowId, **Then** Visibility-backed list shows matches (eventually consistent).  
2. **Given** stale list suspicion, **When** she opens a run, **Then** detail uses Describe for authoritative state.

### User Story 2 - Run detail timeline (Priority: P1)

Selected run shows step timeline, Search Attributes, event-history slice for debugger context.

**Acceptance Scenarios**:

1. **Given** Vendor onboarding run, **When** detail opens, **Then** parallel Activities then Merge appear in timeline.  
2. **Given** failed step, **When** user inspects history, **Then** error context is visible; Cancel/Terminate available if stuck.

### Edge Cases

- Visibility lag → empty list briefly; detail still works via Describe  
- Never put secrets/PII in Search Attributes  

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: List MUST use Temporal Visibility List Filters.  
- **FR-002**: Detail MUST use Describe + history for authoritative debug.  
- **FR-003**: Platform MUST set `TenantId`, `FlowId`, `FlowVersion` on start.  
- **FR-004**: Ops MUST support cancel and terminate actions.

## Success Criteria

- **SC-001**: Builder debugs failed HTTP step without Temporal Web UI (deep link optional).  
- **SC-002**: Zero secrets indexed in Visibility.

## Non-Goals (MVP)

- Full replacement of Temporal Web UI  
- Analytics warehouse (see `014` later)

## Temporal Mapping Notes

Visibility (eventual) vs Describe (authoritative). Event History → step debugger. Metrics from SDK/Cloud OpenMetrics feed capability #10.

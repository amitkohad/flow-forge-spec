# Feature Specification: Analytics & Monitoring (Capability #10)

**Feature Branch**: `014-analytics-monitoring`  
**Created**: 2026-12-12  
**Status**: Draft  
**Capability**: #10 — **MVP run monitoring via Visibility + basic fail rates**; **product analytics later**  
**Related**: `005-run-browser`  

## Scope posture

| Horizon | Scope |
| --- | --- |
| MVP | Run browser; fail-rate / backlog basics; Cloud/SDK metrics hooks |
| Later | Product usage analytics, reporting dashboards, SLA warehouse export |

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Ops monitoring (Priority: P1)

Operator sees failing runs and per-flow fail rates.

**Acceptance Scenarios**:

1. **Given** failed HTTP steps, **When** monitoring view opens, **Then** counts by FlowId/TenantId appear.  
2. **Given** stuck run, **When** drill-down, **Then** user lands on run detail (`005`).

### User Story 2 - Product usage analytics (Priority: P3 later)

Admins see builder adoption (flows published, active builders).

**Acceptance Scenarios**:

1. **Given** later analytics, **When** admin opens usage, **Then** publish/run counts show without payload PII.

### Edge Cases

- Visibility eventual consistency → annotate freshness  
- Never index PII in custom SAs for analytics shortcuts  

## Requirements *(mandatory)*

- **FR-001**: MVP MUST expose run monitoring atop Temporal Visibility + Describe.  
- **FR-002**: Platform MAY scrape Cloud OpenMetrics / SDK metrics for Worker health.  
- **FR-003**: Product analytics MUST stay in platform warehouse later—not overload Visibility.  
- **FR-004**: Alerts on backlog/fail rate are Phase 2 hardening.

## Success Criteria

- **SC-001**: Operator finds and opens a failed run in <1 minute.  
- **SC-002**: Capability #10 covers both Temporal run ops and future product analytics.

## Non-Goals (MVP)

- Full BI suite  
- Replacing Temporal Cloud metrics UI  

## Temporal Mapping Notes

Run analytics → Visibility list/count + history. Worker health → SDK/service metrics. Product usage → platform DB events (publish, login)—not Temporal.

# Feature Specification: Schedules

**Feature Branch**: `004-schedules`  
**Created**: 2026-12-12  
**Status**: Draft  
**Capability**: #2 (triggers) — **MVP** (simple); advanced overlap/backfill **later**  

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Create schedule (Priority: P1)

**Schedules → New schedule:** name, flow version, cadence (e.g. daily 02:00 Asia/Kolkata), overlap **Skip if previous running**, preview next fires, **Create schedule**.

**Why this priority**: Recurring automation without cron nodes reinvented.

**Independent Test**: Create schedule; Temporal Schedule appears; next fire starts pinned version.

**Acceptance Scenarios**:

1. **Given** published Nightly sync version, **When** Priya creates daily 02:00 Asia/Kolkata with Skip overlap, **Then** schedule is created and preview shows next fires.  
2. **Given** previous run still open, **When** next fire would start, **Then** overlap policy skips.

### User Story 2 - Pause / ops (Priority: P2)

Ops can pause Schedule from UI.

**Acceptance Scenarios**:

1. **Given** an active schedule, **When** Pause, **Then** Temporal Schedule pauses and UI reflects state.

### Edge Cases

- One-shot “run tomorrow” → Start Delay, not Schedule  
- Invalid timezone → validation error  

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: MVP MUST support interval + basic calendar cadence via Temporal Schedules.  
- **FR-002**: MUST bind to specific `flow_version`.  
- **FR-003**: MUST expose at least Skip-if-running overlap.  
- **FR-004**: MUST NOT reimplement scheduler inside platform (use Temporal Schedule APIs).

## Success Criteria

- **SC-001**: Nightly sync demo works in Kolkata TZ.  
- **SC-002**: No custom cron runner in Workers.

## Non-Goals (MVP) / Later

- Backfill, jitter, exclusions, pause-on-failure rich UX (Phase 2)  
- CHASM internals exposure  

## Temporal Mapping Notes

Schedule Spec + Action + Overlap Policy → StartWorkflow of interpreter with pinned version.

# Feature Specification: Human Approvals (Temporal Updates)

**Feature Branch**: `003-human-approvals`  
**Created**: 2026-12-12  
**Status**: Draft  
**Capability**: #2 (human tasks) + #7 (audit of decisions) — **MVP**  

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Approval inbox (Priority: P1)

Approver opens **Approvals**, selects **Approve vendor for Globex**, reviews context, Approve/Reject + note, **Submit decision**.

**Why this priority**: Human-in-the-loop is Core MVP.

**Independent Test**: Run waits at Human node; Submit completes Update; flow continues.

**Acceptance Scenarios**:

1. **Given** a run waiting on Approve vendor, **When** approver opens Approvals, **Then** task appears with run context.  
2. **Given** Approve + note, **When** Submit decision, **Then** Temporal Update succeeds and UI shows confirmation.  
3. **Given** Reject, **When** Submit, **Then** flow follows reject path per graph.

### User Story 2 - Platform task table (Priority: P2)

Platform maintains an inbox projection for listing; Workflow remains source of truth via Update.

**Acceptance Scenarios**:

1. **Given** Human node entered, **When** interpreter awaits Update, **Then** inbox row is created for assignees.  
2. **Given** Update accepted, **When** inbox refreshes, **Then** task marked completed with actor + timestamp (audit).

### Edge Cases

- Duplicate Submit → Update rejection / idempotent handling  
- Approver lacks RBAC → forbidden  
- Workflow already completed → clear error in UI  

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: Human steps MUST use Temporal **Update** by default (Signal only as Advanced).  
- **FR-002**: Approvals screen MUST list open tasks with context and decision form.  
- **FR-003**: Decisions MUST be auditable (who/when/note) in platform store.  
- **FR-004**: Queries MAY power progress panels; Updates MUST validate payloads.

### Key Entities

- **HumanTask**, **ApprovalDecision**, **UpdateName/Handler**

## Success Criteria *(mandatory)*

- **SC-001**: Approver gets sync confirmation on Submit.  
- **SC-002**: 100% of MVP human steps use Update, not Signal.

## Non-Goals

- Multi-stage approval chains UI (can compose via graph)  
- Email-only approval without opening Approvals (later)

## Temporal Mapping Notes

Human node → Workflow Update handler with validation + result. Inbox is platform projection. Prefer Update over Signal when UI needs ack.

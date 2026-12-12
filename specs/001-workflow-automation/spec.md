# Feature Specification: Workflow & Process Automation (Capability #2)

**Feature Branch**: `001-workflow-automation`  
**Created**: 2026-12-12  
**Status**: Draft  
**Capability**: #2 Workflow and process automation — **MVP core**  
**Related**: `002`–`005`, Figma Flowforge LCNC, end-user journey  

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Flows home (Priority: P1)

Priya opens **Flows**, searches/filters, opens **Vendor onboarding** or **+ New flow**.

**Why this priority**: Entry point for all automation work.

**Independent Test**: List shows versioned status; New flow creates editable draft.

**Acceptance Scenarios**:

1. **Given** Acme Ops workspace, **When** Priya opens Flows, **Then** she sees sidebar nav (Flows, Runs, Approvals, Schedules, Connectors) and copper **New flow**.  
2. **Given** existing flows, **When** she filters/searches, **Then** matching rows open into Designer.

### User Story 2 - Linear + branch process (Priority: P1)

Builder composes multi-step business logic: triggers, HTTP/connector steps, delays, human approval, end.

**Why this priority**: Core LCNC automation value.

**Independent Test**: Publish and run a linear Manual → HTTP → End flow.

**Acceptance Scenarios**:

1. **Given** a new flow, **When** Priya adds Manual start → Lookup → Approve → Notify → End, **Then** the graph validates and can publish.  
2. **Given** a published version, **When** she starts a run, **Then** Temporal creates an interpreter Workflow pinned to that version.

### User Story 3 - Triggers (Priority: P2)

Flows start via manual, webhook, or Schedule (detail in `004`).

**Acceptance Scenarios**:

1. **Given** a published flow, **When** user clicks Run now, **Then** a Workflow starts with inputs.  
2. **Given** webhook trigger configured, **When** HTTP POST hits platform webhook, **Then** a run starts for that `flow_version`.

### Edge Cases

- Invalid graph (Merge with zero inbound) → block publish with actionable errors  
- History size growth → interpreter Continue-As-New (platform; not a designer node)

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: System MUST provide Flows home with search, filter, version status, New flow.  
- **FR-002**: System MUST persist draft graphs and immutable published `flow_version` IR in platform DB.  
- **FR-003**: Runtime MUST execute IR via one interpreter Workflow type on platform **Python** Workers (Temporal Python SDK).  
- **FR-004**: Core nodes MVP: Manual start, HTTP, Wait/delay, Human approval, Split, Merge, End; if/else and bounded loops as Core.  
- **FR-005**: System MUST NOT fork Temporal Server to add automation features.  
- **FR-006**: Error handling MUST expose retry presets (none/standard/aggressive) and catch → compensate paths as Core.

### Key Entities

- **Flow**, **FlowVersion (IR)**, **Run**, **Trigger**, **Node**, **Edge**

## Success Criteria *(mandatory)*

- **SC-001**: Ops builder ships approval+HTTP flow without SDK.  
- **SC-002**: Run survives Worker restart.  
- **SC-003**: Screens match Figma journey map roles.

## Assumptions

- Interpreter over codegen (ADR 0001).  
- Temporal Cloud (ADR 0002).  
- Temporal Python SDK for Workers (ADR 0004).

## Non-Goals (MVP)

- Nexus cross-namespace marketplace  
- Standalone Activity “jobs” product surface  
- Codegen export  

## Temporal Mapping Notes

| Builder | Temporal |
| --- | --- |
| Flow / process | Workflow Type + Execution |
| Step | Activity / Local Activity (advanced) |
| Branch / loop | Interpreter control flow |
| Wait | Workflow Timer |
| Human | Update (default) |
| Subflow | Child Workflow |
| Cancel/terminate | Cancel / Terminate APIs |

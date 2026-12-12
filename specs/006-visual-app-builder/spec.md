# Feature Specification: Visual Application Builders (Capability #1)

**Feature Branch**: `006-visual-app-builder`  
**Created**: 2026-12-12  
**Status**: Draft  
**Capability**: #1 — **Near-term / Phase 1.5** (after workflow MVP); stub in MVP roadmap  
**Stack**: FastAPI + React (same Python+React platform as Designer; ADR 0004)  

## Scope posture

| Horizon | Scope |
| --- | --- |
| MVP | Spec + shell nav; optional single internal form bound to StartWorkflow / Update |
| Near-term | Drag-drop screens, forms, simple dashboards for internal tools |
| Later | Full mobile/web layout studio, rich dashboard widgets |

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Internal tool screen (Priority: P1 for near-term)

Builder creates an internal **Vendor intake** form screen that starts or feeds a Flowforge flow.

**Why this priority**: Connects app UI to automation without a separate custom app stack (uses Flowforge FastAPI + React).

**Independent Test**: Publish screen; end user submits form; Workflow starts or Update accepted.

**Acceptance Scenarios**:

1. **Given** app builder, **When** builder drops Form + Submit bound to flow trigger, **Then** runtime renders responsive web form.  
2. **Given** submit, **When** validation passes, **Then** platform starts pinned flow version with form payload.

### User Story 2 - Component palette (Priority: P2)

Palette includes inputs, tables, buttons, containers for web internal tools.

**Acceptance Scenarios**:

1. **Given** empty screen, **When** components added, **Then** layout persists with screen versioning (ties to capability #6/#7).

### Edge Cases

- Binding to unpublished flow → block or warn  
- Mobile layout — see `013` (later full; responsive web near-term)

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: Specs MUST keep visual app builders first-class (constitution III).  
- **FR-002**: Near-term MUST support form screens that trigger or continue flows.  
- **FR-003**: Screen definitions MUST version separately from or linked to flow versions.  
- **FR-004**: MVP MAY ship nav stub only if workflow MVP is prioritized—but MUST NOT omit this feature folder.

### Key Entities

- **App**, **Screen**, **Component**, **DataBinding**, **ActionBinding** (start/update flow)

## Success Criteria

- **SC-001**: Internal form starts a flow without custom code.  
- **SC-002**: Capability #1 remains visible in capability map with horizon labels.

## Non-Goals (MVP)

- Pixel-perfect marketing sites  
- Native iOS/Android builders (later under #9)

## Temporal Mapping Notes

UI is platform-hosted. Actions map to StartWorkflow, Query, or Update. No Workflow code in the browser.

# Feature Specification: Collaboration & Governance (Capability #7)

**Feature Branch**: `011-governance-rbac`  
**Created**: 2026-12-12  
**Status**: Draft  
**Capability**: #7 — **MVP RBAC v0 + version history + publish/approve audit**; commenting/compliance **later**  

## Scope posture

| Horizon | Scope |
| --- | --- |
| MVP | Org/project roles: editor, publisher, operator, approver; version history; audit who published/approved |
| Later | Inline commenting on canvas/screens; enterprise compliance exports; SSO harden |

## User Scenarios & Testing *(mandatory)*

### User Story 1 - RBAC v0 (Priority: P1)

Editor can edit drafts; only Publisher can Publish; Operator can cancel runs; Approver can Submit decisions.

**Acceptance Scenarios**:

1. **Given** Editor role, **When** Publish clicked, **Then** forbidden.  
2. **Given** Publisher, **When** Publish, **Then** succeeds and audit row written.  
3. **Given** Approver, **When** Submit decision, **Then** Update allowed.

### User Story 2 - Version history (Priority: P1)

Builder views prior `flow_version`s and changelogs.

**Acceptance Scenarios**:

1. **Given** v1–v4 published, **When** history opened, **Then** list shows versions + changelog + actor.

### User Story 3 - Commenting (Priority: P3 later)

Reviewers comment on nodes/screens.

**Acceptance Scenarios**:

1. **Given** later commenting, **When** comment on Merge node, **Then** thread stored without changing IR.

## Requirements *(mandatory)*

- **FR-001**: Product RBAC MUST be enforced in BFF (separate from Temporal Cloud RBAC).  
- **FR-002**: Publish and approval MUST write audit events.  
- **FR-003**: Version history MUST list immutable versions.  
- **FR-004**: Tenancy isolation MUST prevent cross-tenant reads.

## Success Criteria

- **SC-001**: Role matrix tested for edit/publish/operate/approve.  
- **SC-002**: Audit query shows publisher and approver for Vendor onboarding demo.

## Non-Goals (MVP)

- Full SOC2 pack  
- Canvas commenting  

## Temporal Mapping Notes

RBAC is platform. Temporal Cloud RBAC governs Namespace API access for platform service accounts—not end-user product roles.

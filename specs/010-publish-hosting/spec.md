# Feature Specification: Deployment, Publish & Hosting (Capability #6)

**Feature Branch**: `010-publish-hosting`  
**Created**: 2026-12-12  
**Status**: Draft  
**Capability**: #6 — **MVP publish + managed Python Workers**; BYO later  

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Publish modal (Priority: P1)

**Publish** opens modal: version **v4**, changelog, env **Prod**, **Pin new runs to this version**, **Publish to Prod**.

**Acceptance Scenarios**:

1. **Given** valid graph, **When** Priya publishes v4 to Prod with pin, **Then** immutable `flow_version` stored and new runs pin it.  
2. **Given** in-flight run on v3, **When** v4 publishes, **Then** in-flight stays on v3.

### User Story 2 - Managed hosting (Priority: P1)

Platform hosts **Python** Workers (Temporal Python SDK) talking to Temporal Cloud; builder does not operate Temporal Server.

**Acceptance Scenarios**:

1. **Given** publish success, **When** Run now, **Then** platform Python Workers execute without user provisioning Temporal.

### User Story 3 - Environments (Priority: P2)

Dev/Stage/Prod via Namespace or TQ prefix.

**Acceptance Scenarios**:

1. **Given** env selector Prod, **When** publish, **Then** version is available only to that env’s start path.

### Edge Cases

- Invalid graph → publish blocked  
- Worker Versioning for interpreter builds — Phase 2 Advanced  

## Requirements *(mandatory)*

- **FR-001**: Publish MUST create immutable content-hashed `flow_version`.  
- **FR-002**: New runs MUST pin version via SA + memo.  
- **FR-003**: MVP hosting MUST be platform-managed **Python** Workers + Temporal Cloud (ADR 0004).  
- **FR-004**: One-click/simplified publish UX per Figma Publish screen.

## Success Criteria

- **SC-001**: Publish-to-run path works without SSH/server ops by builder.  
- **SC-002**: Rollback = start pinning prior version (document).

## Non-Goals (MVP)

- Customer-hosted Workers  
- BYO Temporal endpoint  
- Full CI lint marketplace  

## Temporal Mapping Notes

Publish is platform DB. Execution pin maps to Search Attributes / memo; interpreter build rollout later uses Worker Versioning Pinned behavior for long-lived flows.

# Feature Specification: Templates & Pre-built Components (Capability #5)

**Feature Branch**: `009-templates-components`  
**Created**: 2026-12-12  
**Status**: Draft  
**Capability**: #5 — **MVP flow starters**; **app packs later**  

## Scope posture

| Horizon | Scope |
| --- | --- |
| MVP | Flow templates: approval, nightly sync, HTTP webhook relay |
| Later | Auth, notifications, reporting, carts, CRM starter packs (apps + flows) |

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Start from template (Priority: P1)

From New flow, Priya picks **Approval + notify** template and customizes.

**Acceptance Scenarios**:

1. **Given** template gallery, **When** template selected, **Then** draft graph pre-populated and editable.  
2. **Given** customization, **When** published, **Then** runs use new `flow_version` (not mutable template).

### User Story 2 - App component packs (Priority: P3 later)

Install **Notifications pack** providing screens + flow snippets.

**Acceptance Scenarios**:

1. **Given** marketplace/pack install (later), **When** applied, **Then** screens/flows appear under tenant without overwriting customer edits by default.

## Requirements *(mandatory)*

- **FR-001**: MVP MUST include ≥2 flow templates aligned to Vendor onboarding patterns.  
- **FR-002**: Templates MUST instantiate copies, not live-linked mutable graphs.  
- **FR-003**: Later packs MUST declare capability tags (auth, CRM, etc.).

## Success Criteria

- **SC-001**: New user creates approval flow from template in <5 minutes.  

## Non-Goals (MVP)

- Paid marketplace  
- Cart/CRM full packs  

## Temporal Mapping Notes

Templates compile to same IR / interpreter Workflow type as hand-built flows.

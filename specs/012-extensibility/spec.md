# Feature Specification: Extensibility (Capability #8)

**Feature Branch**: `012-extensibility`  
**Created**: 2026-12-12  
**Status**: Draft  
**Capability**: #8 — **MVP Python sandbox (low-code)**; **plugin SDK later**  

## Scope posture

| Horizon | Scope |
| --- | --- |
| MVP | Sandboxed **Python** step as Activity; pure no-code remains default path |
| Later | Connector plugin SDK (Python Activities), optional codegen export |
| Deferred | JavaScript / dual-language sandboxes (unless a future ADR adds them) |

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Python step (Priority: P1)

Builder adds **Script** node to transform JSON between HTTP and Approve using sandboxed Python.

**Acceptance Scenarios**:

1. **Given** Script node with pure Python function, **When** run executes, **Then** Activity returns transformed payload.  
2. **Given** script tries network I/O, **When** executed, **Then** sandbox denies (network only via other connectors).

### User Story 2 - Plugin SDK (Priority: P3 later)

Partners register custom **Python** Activities with schemas appearing in Insert Node popover.

**Acceptance Scenarios**:

1. **Given** later SDK, **When** plugin installed for tenant, **Then** node type appears in catalog.

## Requirements *(mandatory)*

- **FR-001**: MVP MUST offer sandboxed **Python** Activity for custom snippets.  
- **FR-002**: No-code nodes MUST remain usable without scripts.  
- **FR-003**: Custom code MUST NOT run inside Workflow task thread as arbitrary I/O.  
- **FR-004**: Later plugins MUST version like connectors (constitution V) and target Python Workers.  
- **FR-005**: MVP MUST NOT require a JavaScript sandbox; dual-language is explicitly deferred.

### Key Entities

- **ScriptNode**, **SandboxPolicy**, **PluginManifest** (later)

## Success Criteria

- **SC-001**: Python script transforms payload in Vendor onboarding without leaving designer.  
- **SC-002**: Sandbox blocks raw network/fs in tests.

## Non-Goals (MVP)

- Arbitrary `pip install` of untrusted packages on Workers without review  
- Workflow-side eval of user code  
- JS sandbox as MVP alternative  

## Temporal Mapping Notes

Scripts/plugins = Python Activities on the same Worker fleet as the interpreter. Interpreter remains deterministic.

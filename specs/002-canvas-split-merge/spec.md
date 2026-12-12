# Feature Specification: Visual Canvas — Split / Merge & Join Policies

**Feature Branch**: `002-canvas-split-merge`  
**Created**: 2026-12-12  
**Status**: Draft  
**Capability**: #2 (canvas UX) — **MVP**  
**Stack**: React Designer SPA + FastAPI graph APIs; join execution on Python Workers (ADR 0004)  
**UX sources**: Figma; WorkflowCanvas build-mode reference video; end-user flow doc  

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Dotted-grid designer chrome (Priority: P1)

Priya edits **Vendor onboarding** in Build mode on a light dotted-grid canvas inside charcoal shell.

**Why this priority**: Matches product UX contract.

**Independent Test**: Open Designer; grid + node cards render; Dup/Del on hover.

**Acceptance Scenarios**:

1. **Given** a flow draft, **When** Designer opens, **Then** canvas shows dotted grid, rounded card nodes (title, subtitle, colored type badge).  
2. **Given** hover on a node, **When** Dup/Del shown, **Then** actions duplicate or delete the node.

### User Story 2 - Edge `+` insert (Priority: P1)

Edges expose inline circular `+` opening Insert Node popover (HTTP, Human approval, Split, Merge, Wait).

**Acceptance Scenarios**:

1. **Given** an edge between two nodes, **When** Priya clicks `+`, **Then** popover lists icon + title + short description.  
2. **Given** she picks HTTP, **When** insert confirms, **Then** node is spliced onto the edge.

### User Story 3 - Split paths (Priority: P1)

**Split** fans out horizontally with **PATH A / B / C** pills on edges.

**Acceptance Scenarios**:

1. **Given** Split inserted, **When** three paths exist, **Then** PATH A/B/C labels appear and branches lay out horizontally.

### User Story 4 - Merge select-nodes mode (Priority: P1)

Dedicated **Merge** node with **SELECT NODES**: banner “Pick a Node to Route to…”, dim canvas, grey ineligible, highlight eligible, **STOP SELECTING NODES** cancel; pink inbound edge; orphan End removed; subtitle e.g. “Merges 2 branches together”.

**Acceptance Scenarios**:

1. **Given** Merge on canvas, **When** SELECT NODES, **Then** select-mode UX matches above.  
2. **Given** Sanctions selected, **When** routed to Merge, **Then** pink edge appears and Merge subtitle updates.

### User Story 5 - Join policy inspector (Priority: P1)

Merge inspector exposes:

| Option | Meaning |
| --- | --- |
| Wait all | Barrier — all branches complete |
| Wait any / first success | Continue on first success |
| N of M | Continue when N of M complete |
| Fail fast | Abort remaining on any failure |
| Ignore failures | Continue on error (+ optional per-branch) |
| Per-branch timeout | e.g. 10 minutes |
| Overall join timeout | e.g. 30 minutes |

**Acceptance Scenarios**:

1. **Given** Merge selected, **When** inspector opens, **Then** all policies above are configurable.  
2. **Given** Wait all + Fail fast + timeouts set, **When** published and run, **Then** interpreter enforces the policy via concurrent Activity/Child Workflow futures.

### Edge Cases

- N > M in N-of-M → validation error  
- Zero branches into Merge → block publish  
- Branch timeout vs overall timeout — overall wins as hard stop  

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: Canvas MUST use dotted grid Build mode per Figma/video.  
- **FR-002**: System MUST support edge `+` Insert Node popover.  
- **FR-003**: System MUST support Split path pills and Merge select-mode.  
- **FR-004**: System MUST persist join policy on Merge in IR.  
- **FR-005**: Interpreter MUST implement Wait all / Wait any / N of M / Fail fast / Ignore failures / timeouts.  
- **FR-006**: Merge MUST be a first-class node (not freehand wire-only join).

### Key Entities

- **SplitNode**, **MergeNode**, **JoinPolicy**, **BranchEdge** (path label)

## Success Criteria *(mandatory)*

- **SC-001**: Builder completes Vendor onboarding parallel checks without code.  
- **SC-002**: Each join policy has at least one automated interpreter test.

## Assumptions

- Concurrent Activity futures default; Child Workflows for heavy/subflow branches later.  
- Happy path: Manual → Lookup → Split → PATH A/B/C → Merge → Approve → Notify → End.

## Non-Goals (MVP)

- Freehand multi-wire joins without Merge node  
- Unlimited fan-out (platform may cap N)

## Temporal Mapping Notes

Split/Merge → concurrent Activity (or Child Workflow) futures + barrier semantics in interpreter. Timeouts → Workflow timers / future cancellation patterns. Fail fast → cancel remaining futures.

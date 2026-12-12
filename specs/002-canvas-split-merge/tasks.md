# Tasks: Canvas Split / Merge

**Input**: `specs/002-canvas-split-merge/`

## Phase 1: Setup

- [x] T001 Designer canvas dotted-grid shell matching Figma Build mode
- [x] T002 [P] Node card component (title, subtitle, type badge, Dup/Del)

## Phase 2: Foundational

- [x] T003 Edge rendering with inline circular `+`
- [x] T004 Insert Node popover (HTTP, Human approval, Split, Merge, Wait)
- [x] T005 IR serialization for Split/Merge/JoinPolicy

## Phase 3: US1–US3 Chrome / Insert / Split

- [x] T006 [US1] Pan/zoom dotted grid
- [x] T007 [US2] Splice node on edge insert
- [x] T008 [US3] Split horizontal fan-out + PATH A/B/C pills

## Phase 4: US4 Merge select-mode

- [x] T009 [US4] SELECT NODES banner + dim/grey/highlight
- [x] T010 [US4] Route-to-Merge pink edge; orphan End cleanup; subtitle update
- [x] T011 [US4] STOP SELECTING NODES cancel

## Phase 5: US5 Join policies

- [ ] T012 [US5] Merge inspector UI for all policies + timeouts
- [ ] T013 [US5] Interpreter: Wait all
- [ ] T014 [US5] Interpreter: Wait any / first success
- [ ] T015 [US5] Interpreter: N of M
- [ ] T016 [US5] Interpreter: Fail fast + Ignore failures
- [ ] T017 [US5] Per-branch + overall join timeouts

## Phase 6: Polish

- [ ] T018 Policy matrix automated tests
- [ ] T019 Publish validation for illegal Merge graphs

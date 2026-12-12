# Implementation Plan: Canvas Split / Merge

**Branch**: `002-canvas-split-merge` | **Date**: 2026-12-12 | **Spec**: [spec.md](./spec.md)

## Summary

Implement dotted-grid designer interactions (edge `+`, Split, Merge select-mode, join inspector) and interpreter join-policy execution.

## Technical Context

**Language/Version**: React + graph editor (React Flow-class); TS/Go interpreter  
**Primary Dependencies**: UI graph lib; Temporal SDK futures  
**Storage**: Graph + JoinPolicy in FlowVersion IR (Postgres)  
**Testing**: UI interaction tests; interpreter unit tests per policy  
**Target Platform**: Web  
**Project Type**: web frontend + worker  
**Performance Goals**: Smooth pan/zoom for <200 nodes MVP  
**Constraints**: Deterministic join wait; no I/O in Workflow  
**Scale/Scope**: Cap parallel branches (e.g. ≤10) MVP  

## Constitution Check

- [x] II Interpreter implements joins  
- [x] IV Futures/timers only in Workflow  
- [x] IX Simple mode: presets, not raw future APIs in UI  

## Project Structure

```text
specs/002-canvas-split-merge/
├── plan.md
├── spec.md
└── tasks.md
```

**Structure Decision**: Specs here; UI in frontend designer module; policies in worker interpreter.

## Complexity Tracking

| Violation | Why Needed | Simpler Alternative Rejected Because |
|-----------|------------|-------------------------------------|
| Full join policy set in MVP | Enterprise UX already designed in Figma | Wait-all-only too weak for researched Vendor onboarding |

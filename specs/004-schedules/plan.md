# Implementation Plan: Schedules

**Branch**: `004-schedules` | **Date**: 2026-12-12 | **Spec**: [spec.md](./spec.md)

## Summary

UI + BFF wrapping Temporal Schedule APIs for cadence, overlap Skip, pause.

## Technical Context

**Primary Dependencies**: Temporal Schedule client APIs  
**Storage**: Optional platform mirror for UX list; Temporal is authority  
**Testing**: Create/pause/trigger integration against Cloud  

## Constitution Check

- [x] I Use Temporal Schedules; do not rebuild  
- [x] V Pin flow_version on scheduled starts  

# Implementation Plan: Schedules

**Branch**: `004-schedules` | **Date**: 2026-12-12 | **Spec**: [spec.md](./spec.md)

## Summary

UI + BFF wrapping Temporal Schedule APIs (Python client preferred) for cadence, overlap Skip, pause; scheduled starts hit Python Workers.

## Technical Context

**Language/Version**: FastAPI + Temporal Python Schedule client; React Schedules UI  
**Primary Dependencies**: Temporal Python SDK Schedule APIs; FastAPI  
**Storage**: Optional platform mirror for UX list; Temporal is authority  
**Testing**: Create/pause/trigger integration against Cloud  

## Constitution Check

- [x] I Use Temporal Schedules; do not rebuild  
- [x] V Pin flow_version on scheduled starts  
- [x] II-a Python durable runtime  

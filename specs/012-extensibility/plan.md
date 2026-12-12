# Implementation Plan: Extensibility

**Branch**: `012-extensibility` | **Date**: 2026-12-12 | **Spec**: [spec.md](./spec.md)

## Summary

Python sandbox Activity for MVP; Python plugin SDK Phase 3. JS sandbox deferred (ADR 0004).

## Technical Context

**Language/Version**: Python 3.11+ sandbox (RestrictedPython, subprocess jail, or equivalent — TBD in impl)  
**Primary Dependencies**: Temporal Python SDK Activity wrapper  
**Testing**: pytest deny-network / timeout / memory-limit cases  

## Constitution Check

- [x] II/IV No user code I/O in Workflow  
- [x] II-a Python durable runtime / Python sandbox  
- [x] III Capability #8  
- [x] IX Simple mode default without scripts  

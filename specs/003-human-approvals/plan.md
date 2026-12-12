# Implementation Plan: Human Approvals

**Branch**: `003-human-approvals` | **Date**: 2026-12-12 | **Spec**: [spec.md](./spec.md)

## Summary

Wire Human approval nodes to Temporal Updates; build Approvals inbox UX and audit projection.

## Technical Context

**Language/Version**: Python Worker Update handlers; BFF preferably Python; React Approvals UI  
**Primary Dependencies**: Temporal Python SDK Updates; platform task table  
**Storage**: Inbox/audit in Postgres; wait state in Workflow history  
**Testing**: Update acceptance/rejection integration tests  
**Target Platform**: Web  
**Project Type**: web-service + worker  
**Constraints**: Update validators must be deterministic-safe  

## Constitution Check

- [x] IV Prefer Updates for human-in-the-loop  
- [x] X Audit who approved  

## Project Structure

```text
specs/003-human-approvals/ → spec.md, plan.md, tasks.md
```

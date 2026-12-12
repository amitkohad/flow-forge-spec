# Implementation Plan: Connectors

**Branch**: `008-connectors` | **Date**: 2026-12-12 | **Spec**: [spec.md](./spec.md)

## Summary

MVP Python Activity pack + secrets + Connectors UI; later marketplace types.

## Technical Context

**Language/Version**: Python 3.11+ (`temporalio` Activities)  
**Primary Dependencies**: httpx/aiohttp (or equivalent), secret store client  
**Testing**: pytest Activity tests with Temporal test environment  

## Constitution Check

- [x] IV Side effects in Activities  
- [x] V Versioned breaking changes  
- [x] VII No secrets in Visibility  
- [x] II-a Python durable runtime  

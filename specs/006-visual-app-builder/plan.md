# Implementation Plan: Visual Application Builders

**Branch**: `006-visual-app-builder` | **Date**: 2026-12-12 | **Spec**: [spec.md](./spec.md)

## Summary

Phase after workflow core: screen/form builder whose actions invoke Temporal via platform BFF.

## Technical Context

**Language/Version**: FastAPI + React app builder (same stack as Designer)  
**Primary Dependencies**: React UI builder kit; FastAPI auth shared with Flows; Temporal via Python Workers  
**Storage**: App/Screen definitions in Postgres  
**Project Type**: FastAPI + React web  

## Constitution Check

- [x] III Capability #1 first-class  
- [x] I UI does not fork Temporal  
- [x] II-a Python + React web stack (FastAPI); durable execution on Python Workers  

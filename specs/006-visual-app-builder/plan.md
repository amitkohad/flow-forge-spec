# Implementation Plan: Visual Application Builders

**Branch**: `006-visual-app-builder` | **Date**: 2026-12-12 | **Spec**: [spec.md](./spec.md)

## Summary

Phase after workflow core: screen/form builder whose actions invoke Temporal via platform BFF.

## Technical Context

**Language/Version**: TypeScript/React app/runtime UI; flow actions via BFF → Temporal (Python Workers)  
**Primary Dependencies**: UI builder kit; same BFF auth as Flows  
**Storage**: App/Screen definitions in Postgres  
**Project Type**: web  

## Constitution Check

- [x] III Capability #1 first-class  
- [x] I UI does not fork Temporal  
- [x] II-a Durable execution remains Python; this feature is presentation  

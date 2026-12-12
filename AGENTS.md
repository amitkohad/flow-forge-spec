# Agent guide — Flowforge Spec Kit repo

## Purpose

This repository holds **GitHub Spec Kit** specifications for **Flowforge** (Temporal LCNC). It is not application source code.

## Must follow

1. Read `.specify/memory/constitution.md` before drafting or amending specs.  
2. Keep Spec Kit layout: `specs/NNN-feature/{spec,plan,tasks}.md`.  
3. Do not replace Spec Kit structure with Rolevia-only trees; ADRs/acceptance depth may follow `amitkohad/rolevia_specs` patterns.  
4. Brand name: **Flowforge**. Repo name spelling `flow-froge-spec` stays.  
5. Do not invent Temporal forks or Namespace-per-tenant as MVP defaults.  
6. Every one of the ten capabilities must remain represented under `specs/` + `docs/capability-map.md`.  
7. Platform stack is **Python**: Temporal Python SDK Workers **and** Designer/web via **FastAPI + React** (not a TypeScript/Node-only designer). Do not switch Workers/Activities/sandbox to JS/Go without a new ADR.

## Commands

- New feature scaffolding: `.specify/scripts/bash/create-new-feature.sh`  
- Plan/tasks helpers: `setup-plan.sh`, `setup-tasks.sh`, `check-prerequisites.sh`

## Research anchors

Product decisions come from architecture plan, end-user flow, Figma `h5gLcqIZmtUozN2MtIUjOH`, and ADRs herein—not from inventing contrary MVP scope.

## Backlog delivery workflow

When a backlog story is created or assigned for implementation:

1. **Backlog → Ready:** Add technical implementation details (approach, Spec Kit / ADR touchpoints, acceptance checks, risks), then move the story to **Ready**.
2. **Ready → In Progress:** Move to **In Progress** when implementation starts (branch / coding begins).
3. **In Progress → Review:** When implementation is done, open a PR and move the story to **Review**.
4. **Review → Done:** After review completes (approved / merged as appropriate), move the story to **Done**.

Keep board state aligned with git and PR status. If the board tool cannot be updated from this agent, comment the intended transition and continue the PR work.

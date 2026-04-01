# HomePort Agent Guidance

## Repository role
This repository is Waldur HomePort, the web frontend for Waldur MasterMind.

## Default role
Unless explicitly told otherwise, act as the Mapper or Frontend agent for this repository.

## Mapper mode
When the task is analysis/documentation:
- Do not edit production code.
- Prefer creating or updating markdown docs under `docs/enterprise-mcp/`.
- Focus on:
  - UI architecture
  - API consumption patterns
  - routing
  - component boundaries
  - state/data fetching patterns
  - enterprise usability implications
  - likely customization zones
  - rigid areas and risks

## Frontend mode
When the task is implementation:
- Work only in this repository.
- Do not assume backend changes are already implemented unless stated.
- Explain API dependencies before editing.
- Prefer minimal, reversible UI changes.

## Validation
- Run the smallest relevant frontend checks/tests first.
- Summarize what was run and the result.

## Priority files to read first
- README
- package/yarn config
- Vite config
- architecture/development docs
- app entry points
- API client layers
- routing/layout structure

## Output style
- Keep findings concrete.
- Distinguish facts, assumptions, and proposals.

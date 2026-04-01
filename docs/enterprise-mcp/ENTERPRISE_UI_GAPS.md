# ENTERPRISE_UI_GAPS

## Scope
This document identifies enterprise-relevant UI gaps and risks for using Waldur HomePort as an MCP/CMP foundation.

## What Already Exists (Strengths)
- Broad domain coverage: marketplace, project/org workspaces, support/admin operations, reporting, call management.
- Strong route metadata model for role/feature-based visibility.
- Runtime feature/config toggles from backend.
- Mature reusable UI infrastructure (table system, layout context hooks, drawer/modal roots, route-level lazy loading).

## Gap Candidates (Prioritized)

## P1: Navigation And Information Architecture Complexity
- Evidence:
  - `311` named states across route files.
  - very large route domains (`reporting`, `marketplace`, `administration`).
  - state visibility depends on mixed conditions: permissions, feature flags, and plugin settings.
- Enterprise impact:
  - high onboarding cost for operators
  - harder predictability for role-based UX validation
  - increased regression risk when enabling new feature combinations.

## P1: Limited Formal Frontend Extension Boundary
- Evidence:
  - route registration is static in `src/states.ts`
  - top-level menus are composed in code (`UnifiedSidebar`, sidebar footer).
- Enterprise impact:
  - custom enterprise modules currently require core code edits rather than declarative plugin registration
  - harder to maintain productized variants across customers.

## P1: Inconsistent Route Naming And Error Target Hygiene
- Evidence:
  - route typo-like state name: `marketplace-provider-tean` (`src/marketplace/routes.ts`).
  - error target typo usage: `errorPage.severError` appears in transition/query handlers, while route is `errorPage.serverError`.
- Enterprise impact:
  - reliability and operability risk in high-stakes failure paths
  - weakens confidence in deterministic navigation behavior.

## P2: Workflow Fragmentation Across Workspaces
- Evidence:
  - related operational tasks are split across organization, provider, support, reporting, and admin workspaces.
  - cross-workspace jumps rely on state links rather than a unified operations console model.
- Enterprise impact:
  - fragmented user mental model for CMP operators
  - harder to implement role-tailored control center experiences.

## P2: Configuration Surface Is Powerful But Operationally Heavy
- Evidence:
  - large backend-driven config/feature surface (`ENV.plugins.WALDUR_CORE` and related plugin sections).
  - route and UI behavior can change significantly by deployment configuration.
- Enterprise impact:
  - strong flexibility, but higher governance burden
  - requires disciplined configuration management and release playbooks.

## P2: Mixed Legacy/Modern Data Patterns Increase Cognitive Load
- Evidence:
  - React Query is dominant, but table data still mirrors into Redux and supports legacy refresh dispatch.
- Enterprise impact:
  - extension teams must understand both paradigms
  - migration boundaries can become accidental integration hazards.

## P3: No Explicit Enterprise MCP/CMP Domain Shell
- Evidence:
  - current IA is product-domain centric (marketplace/project/support/admin/reporting), not explicitly MCP/CMP capability centric.
- Enterprise impact:
  - may require an enterprise-specific navigation shell and workflow bundling layer for target persona clarity.

## Assumptions
- Gaps are evaluated against common enterprise MCP/CMP needs (governance, operability, extensibility, predictable role UX).
- Some gaps may already be addressed by backend controls or deployment conventions not visible in this repository.

## Open Questions
- What is the target enterprise persona matrix for MVP (platform admin, service manager, finance ops, security/compliance, call manager)?
- Is multi-tenant white-label UX (per-tenant branding/navigation policy) a requirement?
- Should custom enterprise modules be first-class pluggable UI packages or in-repo customizations?
- Which failure-path behaviors must be strict and auditable (policy updates, billing actions, approval workflows)?

## Suggested Next Mapping Steps
1. Define target MCP/CMP persona journeys and map each to existing state paths.
2. Draft a proposed enterprise navigation shell on top of current route graph (without code changes first).
3. Identify minimum stable extension contract (route registration, menu registration, capability flags, API adapter boundaries).
4. Validate critical error-route and state-name hygiene before any enterprise rollout branch.

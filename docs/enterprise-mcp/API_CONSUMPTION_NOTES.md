# API_CONSUMPTION_NOTES

## Scope
This document summarizes how the frontend consumes backend APIs, with emphasis on patterns, coupling points, and enterprise implications for MCP/CMP suitability.

## Facts

## 1. API Bootstrap And Runtime Configuration
- API endpoint is discovered at runtime from `<meta name="api-url">` (`src/core/bootstrap.ts`).
- Startup calls `configurationRetrieve` to load backend configuration and feature flags into `ENV`.
- API client is initialized once config is known (`initApiClient` in `src/core/api.ts`).

## 2. Primary API Client Pattern
- Main transport is `waldur-js-client`.
- `src/core/api.ts` configures generated client behavior:
  - base URL
  - auth header provider
  - query serialization
  - static headers (including `Accept-Language` and impersonation header)
  - response/error interceptors.
- Auth prefix is dynamic:
  - `Token` for local auth or when OIDC access token mode is disabled
  - `Bearer` when OIDC access token mode is enabled.

## 3. API Consumption Styles In Use

### Direct SDK Usage
- Many UI components call generated endpoint functions directly in components/hooks.
- Measured import footprint (`from 'waldur-js-client'` in `src/`): `1785` matches.

### Module-Scoped API Wrappers
- `22` dedicated `api.ts` files exist across domains (examples: administration, issues, reporting, marketplace, table, user data access).
- Complex domains often expose React Query hooks with consolidated query keys and invalidation strategies (example: `src/administration/arrow/api.ts`).

### Route Resolver API Calls
- Workspace context is hydrated before entering key states:
  - `fetchCustomer` resolver for organization/call-management/provider roots
  - `loadProject` resolver for project root.

## 4. Server State Management
- React Query is widely adopted:
  - `useQuery` matches in `src/`: `356`
  - `useMutation` matches in `src/`: `109`
- Global query error handling is centralized in `src/core/queryClient.ts` with status-based navigation fallbacks.
- Cache refresh is primarily key invalidation (`queryClient.invalidateQueries`).

## 5. Table Data Pipeline
- Core table consumption path:
  - UI table components use `useTable`.
  - `useTable` delegates remote loading to `useTableQuery` (React Query).
  - Results are synced back into Redux table state for compatibility.
- Table fetch helper `createFetcher` (`src/table/api.ts`) standardizes SDK list consumption and pagination metadata parsing.
- Legacy refresh compatibility:
  - Redux `FETCH_LIST_START` actions are translated into query invalidation by `tableMiddleware`.

## 6. Error And Auth Handling Flow
- API 401 behavior:
  - redirect context is saved
  - local auth cache is cleared
  - user is redirected to login.
- Route transition errors map HTTP statuses to route targets (`src/transitions.ts`).
- Query-level errors can also trigger navigation (403/404/428/500/503 handling in `src/core/queryClient.ts`).

## 7. Non-SDK Calls
- Most backend calls are via SDK, but some explicit `fetch` usage remains:
  - helper methods in `src/core/api.ts`
  - health-check in footer indicator (`src/navigation/footer/BackendHealthStatusIndicator.tsx`).

## 8. Configuration-Driven API Behavior
- Many API/UI decisions are driven by backend-provided plugin config (`ENV.plugins`) and feature flags (`ENV.FEATURES`).
- Configuration contract is strongly typed at frontend level (`src/auth/types.ts`).

## Enterprise Implications (Facts)
- Strong typed SDK-first approach is a good base for enterprise API governance.
- Hybrid table architecture allows incremental migration without breaking legacy integrations.
- Runtime feature/config contract enables deployment-specific behavior without rebuilding frontend.

## Assumptions
- This note evaluates consumption from frontend call sites only; backend endpoint semantics, SLAs, and policy enforcement are outside this repo.
- Metric counts are grep-based and indicative, not semantic call-graph totals.

## Open Questions
- Which API surfaces are considered stable contracts for external enterprise extensions?
- Is there a planned deprecation path for Redux table state mirroring once React Query migration is complete?
- Are there enterprise requirements for request correlation IDs, per-request audit metadata, or tenant-bound tracing headers in frontend-originated calls?
- Should critical domain APIs (billing, approvals, policy writes) have standardized frontend retry/idempotency UX patterns?

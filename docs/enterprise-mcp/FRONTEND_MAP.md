# FRONTEND_MAP

## Scope
This map focuses on frontend architecture, route topology, UI composition, API integration touchpoints, and extension seams relevant to evaluating Waldur HomePort as a foundation for an enterprise-oriented MCP/CMP platform.

## Priority Files Inspected First
These were the highest-value files to inspect before drafting enterprise mapping notes:

- `README.md`
- `package.json`
- `vite.config.ts`
- `docs/architecture.md`
- `docs/menu-navigation.md`
- `src/index.tsx`
- `src/Application.tsx`
- `src/router.ts`
- `src/states.ts`
- `src/transitions.ts`
- `src/core/bootstrap.ts`
- `src/core/api.ts`
- `src/core/queryClient.ts`
- `src/navigation/Layout.tsx`
- `src/navigation/useTabs.tsx`
- `src/navigation/sidebar/UnifiedSidebar.tsx`
- `src/table/useTable.ts`
- `src/table/useTableQuery.ts`
- Route modules: `src/*/routes.ts`, `src/auth/callbacks/routes.ts`

## Facts

### 1. App Bootstrap And Runtime Shell
- Entry point is `src/index.tsx`, which renders `<Application />`.
- `src/Application.tsx` composes global providers in this order:
  - UI Router (`<UIRouter>`)
  - React Query (`<QueryClientProvider>`)
  - Redux (`<Provider>`)
  - Layout and Theme providers
  - AI Assistant thread/runtime providers
  - Global UI roots (`NotificationContainer`, modal root, confirm root, drawer root, `<UIView />`)
- `src/core/bootstrap.ts` loads runtime backend config (`configurationRetrieve`) and populates `ENV`.
- `src/afterBootstrap.tsx` initializes transitions, telemetry (Matomo), optional Sentry, language checks, and runtime CSS variables.

### 2. Routing Architecture
- Router technology is `@uirouter/react` (`src/router.ts`), with `strictMode(false)` and initial state `profile.details`.
- Global state registry is static aggregation via `src/states.ts`.
- Route configuration is feature-module based (`src/<module>/routes.ts`), using lazy-loaded components (`lazyComponent`).
- Measured named states in route files: `311`.
- Large route domains by count:
  - `reporting`: 56
  - `marketplace`: 54
  - `administration`: 52
  - `proposals`: 32
  - `issues/support`: 31

### 3. Navigation And Layout Model
- Primary authenticated layout: `src/navigation/Layout.tsx`.
- Sidebar is composed in `src/navigation/sidebar/UnifiedSidebar.tsx` and conditionally displays sections by feature flags, role, and profile completeness context.
- Header tab menu is generated dynamically by scanning registered router states (`src/navigation/useTabs.tsx`) using state metadata (`data.title`, `data.breadcrumb`, `data.priority`, `data.permissions`, `data.feature`).
- Staff/support footer links to Support/Admin are injected from `src/navigation/sidebar/SidebarFooter.tsx`.

### 4. Route Guarding, Access, And Redirection
- `src/transitions.ts` centralizes route transitions:
  - Redirect unauthenticated users from `data.auth` states to login (or marketplace landing in `catalogue_only` mode).
  - Redirect authenticated users away from `data.anonymous` states.
  - Enforce feature flags (`data.feature`) and state-level permission predicates (`data.permissions`).
  - Enforce profile completeness for authenticated users via `UsersService.isCurrentUserValid()`.
  - Normalize HTTP transition errors to dedicated error pages.
- Resolver-based workspace hydration is used in key domains:
  - `fetchCustomer` (`src/customer/workspace/fetchCustomer.tsx`) for organization/service provider/call-manager contexts.
  - `loadProject` (`src/project/resolve.ts`) for project context.

### 5. State Management Pattern
- Redux remains for app-wide UI/workspace/table slices (`src/store/*`, `src/workspace/*`, `src/table/store.ts`).
- React Query is widely used for server state and mutations.
- Table subsystem is a hybrid:
  - `useTable` + `useTableQuery` handle fetch/caching with React Query.
  - Results are mirrored into Redux table state for backward compatibility.
  - `tableMiddleware` bridges legacy table refresh actions to query invalidation.

### 6. API Consumption Surface (Top-Level)
- Primary API contract is `waldur-js-client`.
- Core client config and interceptors are in `src/core/api.ts` (`client.setConfig`, auth headers, impersonation header, language header, 401 handling).
- Multiple module-local API wrappers exist (`22` `api.ts` files under `src/`).
- Feature/config-driven UI behavior is extensive via `ENV.plugins` and `ENV.FEATURES` (see `src/auth/types.ts`, `src/FeaturesEnums.ts`).

### 7. Major Enterprise-Relevant UI Domains
- Administration workspace (`src/administration/routes.ts`) includes operational and policy controls (system, identity, marketplace, telemetry, site agents, reporting settings, call-management settings, Arrow integration).
- Reporting workspace (`src/reporting/routes.ts`) is deep and category-structured (resources, proposals, provider, users, financial, operations).
- Marketplace + service provider + call management flows are richly represented across `src/marketplace/routes.ts` and `src/proposals/routes.ts`.
- Support workspace (`src/issues/routes.ts`) includes support tickets, logs, onboarding reviews, and user/admin support flows.

## Extension Points
- Add/extend routes via module `routes.ts` and metadata (`breadcrumb`, `feature`, `permissions`, `priority`, `useExtraTabs`, `skipHero`).
- Add top-level sidebar entries in `UnifiedSidebar.tsx` or sidebar footer components.
- Add table-backed screens through `createFetcher` + `useTable`.
- Add admin configuration UIs through settings components backed by `SettingsDescription.ts` and `ENV.plugins`.
- Add page-level hero/toolbars/tabs/breadcrumbs through `navigation/context` hooks.

## Rigid Areas And Risks
- Route and navigation behavior depends heavily on naming conventions and metadata consistency.
- Significant coupling to backend configuration shape (`ENV.plugins.*`) and feature flags.
- Large route graph and mixed workspace concepts increase complexity for enterprise onboarding.
- Several hard-coded state-name checks in UI behaviors (for opening specific sidebar accordions) may not scale cleanly with custom domains.

## Assumptions
- This mapping reflects current repository state only (frontend), without backend code validation.
- Route counts are based on named state declarations in route files.
- Feature availability in production deployments depends on backend-provided `FEATURES` and plugin config values.

## Open Questions
- Which enterprise workflows (MCP/CMP-specific) must be first-class in navigation versus hidden behind feature flags?
- Is there a target plugin/extension architecture for adding new domain workspaces without editing core route aggregation?
- Which reporting categories are considered production-grade versus experimental in the target enterprise rollout?
- What governance model is expected for per-tenant branding and policy variation in a shared deployment?

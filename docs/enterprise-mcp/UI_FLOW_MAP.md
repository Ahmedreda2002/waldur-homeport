# UI_FLOW_MAP

## Scope
This document maps key user-facing UI flows using state routing, layout behavior, and guard logic relevant to enterprise MCP/CMP evaluation.

## Facts

## 1. Authentication And Entry Flows

### Anonymous Entry
- Entry states include `login` and callback states under `home.*`.
- Successful auth callback path:
  - `home.login_completed` or `home.oauth_login_completed` -> authenticated user context -> redirected to saved target or `profile.details` (`src/auth/AuthService.ts`).

### Protected State Access
- If user is not authenticated and attempts `data.auth` state:
  - Redirects to `login` with `toState` and `toParams` preserved.
  - Special case: if `marketplace.catalogue_only` feature is enabled, redirect target is `public.marketplace-landing`.

### Authenticated Access To Anonymous States
- Authenticated users entering `data.anonymous` states are redirected to `profile.details`.

## 2. Profile And Personal Workspace Flow

- Primary personal root: `profile` (`/profile/`).
- Typical user journey:
  - `profile.details` (dashboard)
  - Optional credential paths (`profile-keys`, `profile-freeipa`, `profile-remote-accounts`, `profile-api-key`)
  - `profile-manage` for settings/completeness.
- Profile completeness enforcement is global in transitions:
  - Incomplete required profile redirects authenticated users to `profile-manage` for most protected states.

## 3. Organization And Project Workspace Flow

### Organization Workspace
- Organization root: `organization` (`/organizations/:uuid/`) with resolver `fetchCustomer`.
- Organization page hero (`OrganizationUIView`) can switch between:
  - Customer view (`organization.dashboard`)
  - Call management (`call-management.dashboard`) when enabled and linked
  - Service provider view (`marketplace-provider-dashboard`) when applicable
  - Edit (`organization-manage`) when permissions allow

### Project Workspace
- Project root: `project` (`/projects/:uuid/`) with resolver `loadProject`.
- Core flow:
  - `project.dashboard`
  - `project.resources`
  - team area (`project-users`, `project-invitations`, optional service/course accounts)
  - `project-manage`.

## 4. Marketplace And Resource Lifecycle Flow

### Marketplace Discovery
- Main public discovery entry: `public.marketplace-landing`.
- Other discovery states:
  - `public.marketplace-category`
  - `public.marketplace-category-group`
  - `public.offerings`
  - public offering details states.

### Ordering And Resource Detail Flow
- Authenticated order list/details:
  - `auth-marketplace-orders`
  - `marketplace-orders.details`
- Resource detail route:
  - `marketplace-resource-details` with `useExtraTabs` and skipped default hero.

### Provider And Service Management
- Provider workspace root: `marketplace-provider` with customer + provider resolvers.
- Main provider flows:
  - dashboard/events/team/maintenance/compliance
  - offerings/offering-users/offering permissions
  - provider resources/orders/robot accounts.

## 5. Calls For Proposals And Reviews Flow

- Public call discovery: `calls-for-proposals*` and `public-calls*`.
- Personal workspaces:
  - `proposals*` for user proposals
  - `reviews*` for user reviews and assignments.
- Organization-linked call manager workspace:
  - `call-management*`
  - call editing/management states (`protected-call.main`, `protected-call.manage`)
  - proposal detail/review authoring states.

## 6. Support And Administration Flow

### Support Workspace
- Root: `support` (`/support/`) for staff/support roles.
- Includes ticketing, communication, logs, onboarding, organization credits/requests, invoice-related support views.

### Administration Workspace
- Root: `admin` (`/administration/`) for staff/support.
- Category-based IA with many operational screens:
  - system management
  - user interface
  - configuration
  - organizations/compliance
  - marketplace.

## 7. Reporting Workspace Flow

- Reporting root: `reporting` (`/reporting/`), staff/support only.
- Category-structured navigation:
  - resources
  - proposals
  - provider
  - users
  - financial
  - operations.
- Child availability is heavily controlled by `ENABLED_REPORTING_SCREENS` and feature flags.

## 8. Global UI Control Flow Behavior

- Route metadata (`data.*`) controls:
  - auth requirements
  - feature visibility
  - permission checks
  - breadcrumb and tab generation.
- Layout-level composition supports dynamic page behaviors:
  - custom hero, toolbar actions, extra tabs, and breadcrumbs via context hooks (`src/navigation/context.ts`).
- Modal and drawer flows are centralized through Redux-backed root containers.

## Enterprise Usability Observations (Facts)
- The frontend already supports multiple enterprise personas: end user, project member, org owner/manager, service provider manager, support, and staff admin.
- Navigation is powerful but dense; discoverability for first-time enterprise operators likely depends on tailored role defaults and curated menu exposure.
- Feature flags can dramatically alter available flow paths, which is good for staged rollout but increases configuration complexity.

## Assumptions
- Flow descriptions are route-level and shell-level; component internals for every page are not exhaustively modeled here.
- Enterprise MCP/CMP target flows may require additional cross-domain orchestration beyond current page/state boundaries.

## Open Questions
- Which personas are in-scope for MCP/CMP v1, and which existing flows should be hidden versus adapted?
- Should call-management, marketplace-provider, and reporting be merged into a unified enterprise operations workspace?
- What are the required default landing pages per role for enterprise deployments?
- Is there a need for explicit guided flow UX for high-risk operations (policy change, billing sync, site-agent config)?

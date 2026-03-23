# Constraint Brief — Concierge Squad

> Developer-owned. Updated at every Retro. This document tells agents what they can and can't do in this codebase. Every rule exists for a reason. See Session Learnings Log for the reason behind each rule added after session 1.

---

## Environment

**Platform:** React Native (iOS + Android)
**Node version:** [To be confirmed by Technical Infrastructure]
**Package manager:** [To be confirmed — npm or yarn]
**Minimum iOS:** [To be confirmed]
**Minimum Android API level:** [To be confirmed]
**Development OS:** macOS

**Environment variables required:**
- `CIRCLES_GATEWAY_URL` — base URL for the Circles integration gateway
- `SODEXO_API_URL` — base URL for Sodexo's internal API
- `APP_ENV` — environment name (`development`, `staging`, `production`)

All environment variables must be in `.env.[environment]` files. Never hardcode environment URLs or keys.

---

## Stack

| Layer | Technology | Notes |
|-------|-----------|-------|
| Mobile framework | React Native | Existing app; Concierge is additive |
| Navigation | [To be confirmed — React Navigation or similar] | Do not modify the root navigation structure |
| State management | [To be confirmed] | Use the existing pattern, do not introduce a new one |
| API layer | REST | Circles gateway + Sodexo internal API |
| Design system | Sodexo React Native component library | All UI must use this; see design-system.md |
| Testing | [To be confirmed — Jest + React Native Testing Library] | All new code requires tests |

---

## Approved Libraries

Only libraries already in `package.json` are approved. To add a new library:
1. Developer evaluates the library (security, bundle size, maintenance status)
2. Developer approves and adds to this list
3. Technical Infrastructure reviews if the library touches native modules

**Never add a library mid-session without explicit Developer review and approval.**

---

## Forbidden Patterns

| Pattern | Reason |
|---------|--------|
| `fetch()` or `axios` called with a Circles endpoint URL directly | All Circles calls must go through the gateway |
| Hardcoded `employee_id`, `tenant_id`, or service ID values | Must come from auth context or API response |
| Inline styles (e.g., `style={{ color: '#000' }}`) | Use design system tokens only |
| `StyleSheet.create` with hardcoded colour/spacing values | Use design system tokens only |
| Any import from `/auth/` module for purposes other than reading the authenticated user | Auth module is read-only; do not modify or re-implement |
| Any file path containing `/payment/` | Payment processing is out of scope entirely |
| `console.log` in committed code | Use the project's approved logging utility |
| TODO comments in committed code | Either implement or defer to a named ticket — no open TODOs in the codebase |

---

## File Access Boundaries

### Allowed (create and modify)
- `src/features/concierge/**` — all Concierge module files
- `src/navigation/ConciergeNavigator.*` — Concierge navigation (only this file, not root navigation)
- `src/api/conciergeApi.*` — Concierge API layer
- `src/store/concierge*` — Concierge state management
- `__tests__/concierge/**` — Concierge test files

### Read-only (can read, must not modify)
- `src/auth/**` — read to get authenticated employee context; never modify
- `src/components/**` — use the design system components; never modify them
- `src/navigation/RootNavigator.*` — understand the navigation structure; never modify
- `src/store/auth*` — read auth state; never modify

### Never touch (not even to read unless explicitly needed)
- Any file containing `/payment/` in its path
- `src/core/**` — core app infrastructure
- `android/` and `ios/` native code directories (unless Technical Infrastructure explicitly tasks this)
- `package.json` and `package-lock.json` / `yarn.lock` — Developer manages dependencies manually

---

## API Rules

### Circles Gateway API
- Base URL from environment variable `CIRCLES_GATEWAY_URL` only
- Authentication: handled by the gateway — include the employee's Sodexo auth token in the `Authorization` header
- All requests must include `employee_id` from the auth context
- Rate limits: [To be confirmed by Circles Integration Lead]
- Timeout: 10 seconds; always handle timeout explicitly
- Error handling: the gateway returns standardised error codes — handle 400, 401, 403, 404, 422, 500 explicitly; never silently swallow errors

### Sodexo Internal API
- Base URL from environment variable `SODEXO_API_URL`
- Authentication: same auth token as Circles gateway
- Always scope requests with the authenticated employee's tenant ID

---

## Code Quality Gates

Before any code is accepted as Done, it must pass all of these:

- [ ] No TypeScript errors (run `tsc --noEmit`)
- [ ] No ESLint errors or warnings
- [ ] All new functions and components have corresponding tests
- [ ] No hardcoded values (run linter check for magic strings/numbers)
- [ ] No `console.log` statements
- [ ] No TODO comments
- [ ] Error states handled for all API calls (400, 401, 403, 404, 422, 500, timeout)
- [ ] Loading state rendered for all async operations
- [ ] Empty state rendered where the user could legitimately have no data
- [ ] Accessibility: all interactive elements have `accessibilityLabel`

---

## Deployment Path

*To be documented by Technical Infrastructure before Session 1.*

**Staging deployment:**
1. [Step 1]
2. [Step 2]

**Staging URL:** [To be confirmed]

**Production deployment:** [Requires explicit Technical Infrastructure and Programme Leader sign-off — not in scope for POC sessions]

**Rollback procedure:** [To be documented]

---

## Session Learnings Log

*Updated at every Retro. New rules added from agent behaviour observations.*

**Pre-session:**
- Circles gateway integration rule added based on architectural decision (all API calls via gateway, never direct)
- Payment processing prohibition added based on project scope (Circles handles payments)

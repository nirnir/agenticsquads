# Product Context — Concierge Module

> This file is loaded at the start of every agent session. It gives agents accurate context about the product they're building, so they produce output that fits the real system — not a generic assumption.

---

## Product Overview

**Product:** Sodexo Employee App — Concierge Module
**Platform:** Mobile (React Native), iOS and Android
**Audience:** Sodexo employees with access to benefits and employee services
**Status:** Not yet shipped. Previous traditional squad attempt: 6 months, not delivered.

The Concierge module is a new section within the existing Sodexo employee app. It surfaces personal lifestyle services that employees can request through Sodexo — services that are fulfilled by Circles (a company acquired by Sodexo).

This is not a standalone app. It is a module inside an existing React Native application with an established design system, existing authentication, and existing employee profile management.

---

## Vision

Give Sodexo employees seamless access to personal services through the app they already use for their work benefits — no extra accounts, no new apps, no friction. Circles' fulfilment capability delivered through Sodexo's employee experience.

---

## Current State

**What exists today:**
- The Sodexo employee app (React Native, existing) — employees use it for work benefits
- Circles (acquired) — fulfils lifestyle services including: dog walking, car rental, dry cleaning, home cleaning, personal errands, and others
- No integration between the two yet — employees who want Circles services must use a separate channel

**What does NOT exist yet (what this squad builds):**
- The Concierge section/tab in the Sodexo app
- The service browsing and selection UI
- The service request flow (select service → configure request → confirm → submitted)
- The integration with Circles via the gateway API
- Request status tracking for the employee

---

## The Services

The Concierge module initially supports a subset of Circles' service catalogue. The exact list is confirmed with the Circles Integration Lead, but the POC scope includes:

| Service | Description | Notes |
|---------|-------------|-------|
| Dog walking | Schedule a dog walker | Date/time + address required |
| Car rental | Book a rental car | Dates + pickup location required |
| Dry cleaning | Schedule pickup and delivery | Address + preferred times required |
| Home cleaning | Schedule a cleaner | Date/time + address required |

Additional services can be added in later sprints once the core pattern is established.

---

## Key Integrations

### Circles Gateway API
- All Circles API calls go through Sodexo's integration gateway — never directly to Circles
- The gateway handles authentication with Circles, rate limiting, and error standardisation
- API documentation provided by: Circles Integration Lead
- Environment: Staging endpoint available for development; production requires separate approval

### Sodexo Employee Authentication
- The app uses an existing auth module — DO NOT modify auth code
- Employee identity (employee ID, tenant ID) is available from the existing auth context
- All Circles requests must include the employee's Sodexo ID for attribution

### Sodexo Design System
- The app has an established React Native design system
- All UI must use components from this design system — no custom components, no hardcoded styles
- Design system documentation is in `design/design-system.md`

---

## Users

**Primary user:** Sodexo employees (benefit-eligible)
- Use the app primarily for work-related benefits
- Variable technical sophistication — the app must work for non-tech-native employees
- Typically on mobile (not desktop)
- May use the app infrequently — interface must be self-explanatory

**Who is NOT the user:**
- HR administrators (they have separate tooling)
- Circles service providers (they use Circles' own systems)
- Sodexo managers approving benefits (separate flow)

---

## Success Metrics

**POC success (programme level):**
- Concierge module shipped and functional within the POC period
- At least 2 service types working end-to-end (request flows through to Circles)
- Build time per feature significantly lower than the 6-month traditional squad benchmark

**Feature success (per build day):**
- Feature passes Triple Sign-Off without requiring post-session fixes
- No production incidents in the first 2 weeks after deployment

---

## What Agents Must Always Know

1. This is an additive module — you are building new features inside an existing app, not modifying the app's foundations
2. All Circles API calls go through the gateway — never direct
3. Employee authentication is already handled — use it, don't re-implement it
4. The design system is non-negotiable — use its components exactly as specified
5. Payment processing is Circles' responsibility — the app only submits the request, never handles payment

## What Agents Must Never Do

1. Modify authentication code
2. Call Circles APIs directly (bypass the gateway)
3. Build payment processing features
4. Add new npm packages without Developer approval
5. Modify the app's navigation structure outside the Concierge section
6. Hardcode employee IDs, service IDs, or tenant identifiers

# CLAUDE.md — Concierge Squad

> This is the first file every agent reads. Keep it current. Update it at every Wrap anchor.

---

## Project Metadata

**Initiative:** Concierge Module — Sodexo Employee App
**Squad:** Concierge Squad
**Programme:** Agentic Squads POC
**Session count:** 0 (pre-launch)
**Status:** Setup — first build day not yet run

---

## What We're Building

The Concierge module is a section of the Sodexo employee app that lets employees request personal services — dog walking, car rental, dry cleaning, home cleaning, and similar lifestyle services. These services are fulfilled through Circles (an acquired company that Sodexo now owns).

The module was previously attempted by a traditional development squad over 6 months and was not delivered. This squad is the first agentic attempt.

**The core user story:**
An employee opens the Sodexo app, navigates to Concierge, requests a service, and the request is routed to Circles for fulfilment — all without leaving the Sodexo app.

---

## Current Sprint

*To be updated at the Frame anchor of Session 1.*

**Active brief:** [Not yet assigned]
**Sprint goal:** [Not yet set]
**Build days this week:** Tuesday / Thursday

---

## What We've Learned

*Updated at every Wrap anchor. Most recent entry at the top.*

*No entries yet — session 1 not run.*

---

## Prompt Patterns That Work

*Updated at every Retro. Prompts with 3+ clean uses.*

| Task | Prompt Summary | Reuse Count | Location |
|------|---------------|-------------|---------|
| — | — | — | — |

---

## Known Agent Behaviours to Watch

*Things this squad has observed agents do that require extra constraint or attention.*

*No entries yet — session 1 not run.*

---

## Constraint Brief Summary

> Full detail in `design/constraint-brief.md`. This is the 60-second version for agents.

**Stack:** React Native (Sodexo app), REST APIs, Circles integration API

**Hard rules:**
- Never hardcode service IDs or employee IDs — always use variables
- Always scope data queries to the authenticated employee's tenant
- Never build any feature that touches payment processing — Circles handles payments, we only hand off the request
- Circles integration must go through the approved gateway API — never call Circles services directly

**Files never to touch:**
- Core authentication modules
- Payment processing modules (any file with `/payment/` in the path)
- Existing employee profile management (pre-dates this project)

---

## Key Decisions Made

*Decisions made by the squad that future agents should know about.*

**Decision: Circles integration via gateway, not direct**
Date: Pre-session (architectural)
The Circles API has rate limits and authentication requirements that are managed by Sodexo's integration gateway. All Circles API calls must go through the gateway — not directly to Circles endpoints. This decision was made by Technical Infrastructure to maintain security and rate limit management centrally.

**Decision: POC scope — Concierge first**
Date: Pre-session (programme)
The Concierge module was selected as the first POC because it has a clear benchmark (the 6-month traditional squad attempt), a contained scope (one module in an existing app), and measurable success criteria (module shipped and working within the POC period).

---

## Stakeholders

| Name | Role | Contact | Involvement |
|------|------|---------|-------------|
| [To be confirmed] | Sodexo Product Owner | — | Feature brief approval, Triple Sign-Off PM input |
| [To be confirmed] | Circles Integration Lead | — | API specifications, integration testing |
| [To be confirmed] | Sodexo Tech Lead | — | Technical constraints, architecture review |
| Nir Erlich | Programme / Enabling Team | nir.erlich@gmail.com | Programme oversight |

---

## External Dependencies

| Dependency | Owner | Status | Notes |
|-----------|-------|--------|-------|
| Circles Integration API documentation | Circles Integration Lead | Needed before Session 1 | Required for constraint brief |
| Sodexo app codebase access | Technical Infrastructure | Required before Session 1 | Developer must have read access |
| Staging environment | Technical Infrastructure | Required before Session 1 | For Integration anchor |
| Circles staging credentials | Circles Integration Lead | Required before Session 1 | For integration testing |

---

## Definition of Done

A Concierge module feature is Done when:

1. The employee can complete the full flow defined in the brief without error
2. Circles receives the correctly formatted request via the gateway API
3. The UI uses only Sodexo design system components — no custom styles
4. All error states are handled (API failure, timeout, invalid request)
5. Triple Sign-Off confirmed: PM (intent met) + Designer (experience holds) + Developer (deployable)
6. Code review passed with no blocking issues
7. Deployed to staging and smoke tests passed

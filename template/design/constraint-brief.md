# Technical Constraint Brief

> Owned by the Developer. Written during Monday prep. Updated after every build day based on what was learned. Every agent that writes code reads this file before executing.
> This is a living document — it gets sharper every session.

---

## Environment

**Repository:** [PLACEHOLDER — repo URL or name]
**Branch strategy:** [PLACEHOLDER — e.g. "feature branches off main, PR required before staging merge"]
**Staging URL:** [PLACEHOLDER]
**Local dev setup:** [PLACEHOLDER — how to run the project locally]
**Agent execution framework:** [PLACEHOLDER — e.g. "Claude Code / Cursor / Copilot"]

---

## Stack

| Layer | Technology | Version | Notes |
|-------|-----------|---------|-------|
| Frontend | [PLACEHOLDER] | [PLACEHOLDER] | [PLACEHOLDER] |
| Backend | [PLACEHOLDER] | [PLACEHOLDER] | [PLACEHOLDER] |
| Database | [PLACEHOLDER] | [PLACEHOLDER] | [PLACEHOLDER] |
| Auth | [PLACEHOLDER] | [PLACEHOLDER] | [PLACEHOLDER] |

---

## Approved Libraries

> Agents may only use libraries on this list. Any new dependency requires explicit Developer approval before introduction.

- [PLACEHOLDER — list approved libraries]

---

## Forbidden Patterns

> Agents must never produce code that contains these patterns. If an agent produces output with a forbidden pattern, it is a Mode 2 correction minimum.

- [PLACEHOLDER — e.g. "No direct database calls outside the service layer"]
- [PLACEHOLDER — e.g. "No try/catch at the route level — use the existing error middleware"]
- [PLACEHOLDER — e.g. "No inline styles — all styling through the design system token layer"]

---

## File Access Boundaries

> Agents may read and write files in these directories only.

**Allowed:**
- [PLACEHOLDER — e.g. `src/features/`, `src/components/`, `src/api/`]

**Read-only:**
- [PLACEHOLDER — e.g. `src/shared/`, `src/auth/`]

**Never touch:**
- [PLACEHOLDER — e.g. `src/core/`, `database/migrations/`, `.env`]

---

## API Rules

**Internal APIs:**
- [PLACEHOLDER — rules for calling internal APIs]

**External APIs:**
- [PLACEHOLDER — e.g. "All Circles API calls go through `src/services/circles.js` — never call the Circles API directly from components or routes"]
- Rate limits: [PLACEHOLDER]
- Auth pattern: [PLACEHOLDER]

---

## Code Quality Gates

Before any agent output is accepted into the codebase:

- [ ] Follows naming conventions: [PLACEHOLDER — describe your conventions]
- [ ] No console.log or debug statements left in
- [ ] No hardcoded values — environment variables for all config
- [ ] Tests exist for: [PLACEHOLDER — what must be tested]
- [ ] No new dependencies introduced without Developer approval
- [ ] No modification of files outside the allowed directories

---

## Deployment Path

1. [PLACEHOLDER — step 1, e.g. "Commit to feature branch"]
2. [PLACEHOLDER — step 2, e.g. "PR opened and reviewed"]
3. [PLACEHOLDER — step 3, e.g. "Merge to main"]
4. [PLACEHOLDER — step 4, e.g. "Auto-deploy to staging via CI/CD"]
5. [PLACEHOLDER — step 5, e.g. "Smoke test at staging URL"]

**Smoke test checklist:**
- [ ] [PLACEHOLDER — critical path 1]
- [ ] [PLACEHOLDER — critical path 2]
- [ ] [PLACEHOLDER — critical path 3]

---

## Session Learnings Log

> Updated after every build day. Newest first.

| Session | What changed | Why |
|---------|-------------|-----|
| [PLACEHOLDER] | [PLACEHOLDER] | [PLACEHOLDER] |

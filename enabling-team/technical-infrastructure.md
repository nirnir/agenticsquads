# Technical Infrastructure

**Type:** Enabling Team
**Time commitment:** 50–80%

---

## Role Summary

Technical Infrastructure owns everything squads run on. Dev environments, CI/CD pipelines, access management, tooling, and the technical health of the repository. When a squad is blocked by an environment issue, this role unblocks them — fast.

This is not a passive role. Infrastructure problems kill squad momentum. The Technical Infrastructure owner is proactive: environments are ready before build days, not scrambled together during them.

---

## Core Responsibilities

### Environment Management
- Own the setup and maintenance of development environments for all squads
- Ensure every squad member can run the project locally without custom configuration
- Maintain staging and production environment configuration
- Document environment setup in each squad's `constraint-brief.md` Environment section

### Repository & Access
- Maintain the GitHub repository structure (template + teams folders)
- Manage branch protection rules, merge requirements, and review settings
- Manage access permissions — who can read, write, and deploy what
- Ensure new squad members can be onboarded to the repo in under 30 minutes

### CI/CD Pipeline
- Own the build, test, and deployment pipelines
- Ensure CI runs on every push and results are visible to squads
- Keep deployment to staging fast (target: under 10 minutes from merge)
- Maintain rollback capability for every deployed environment

### Tooling
- Manage API keys, service accounts, and third-party integrations
- Own the agent framework infrastructure (where agents run, how they're invoked)
- Evaluate and onboard new tools when squads need them
- Maintain a list of approved tools and services in the constraint brief

### Incident Response
- Respond to environment-level incidents that block build sessions
- Own post-incident review for infrastructure failures
- Maintain an on-call or response commitment during build days

---

## One-Time Setup Tasks

| Task | When | Notes |
|------|------|-------|
| Set up GitHub repo structure | Before first squad | `/template` + `/teams` + `/enabling-team` |
| Configure branch protection | Before first squad | Require review before merge to main |
| Set up dev environment | Before first squad | Document in constraint-brief.md |
| Configure CI pipeline | Before first squad | Build + test on every push |
| Set up staging environment | Before first squad | Required for Integration anchor |
| Configure access management | Before first squad | Each squad member gets correct permissions |
| Document deployment path | Before first squad | Step-by-step in constraint-brief.md |
| Set up agent framework | Before first squad | Where agents run; how squad members invoke them |

---

## Ongoing Tasks

| Task | Cadence | Notes |
|------|---------|-------|
| Environment health check | Weekly (Monday) | Are all squad environments healthy before build days? |
| Dependency updates | Monthly | Review for security issues and breaking changes |
| Access audit | Monthly | Are permissions still correct? Any leavers to remove? |
| CI/CD performance review | Monthly | Build times, failure rates, deployment frequency |
| Tooling procurement | As needed | Evaluate new tool requests from squads |
| Incident response | As incidents occur | Respond, resolve, document |

---

## Relationship with Agentic Systems

Technical Infrastructure owns the environment that agents run in. Agentic Systems owns what agents do. These roles must coordinate:

- When new agent capabilities require infrastructure changes (new APIs, new compute)
- When infrastructure changes affect what agents can access (file system, network, services)
- When a new squad starts and both the environment and the agent setup need configuring simultaneously

The two roles should sync at least weekly and before any new squad is onboarded.

---

## What Technical Infrastructure Does NOT Do

- Write code for squad features (this is the squad Developer's job)
- Maintain the OS files in `/template` (this is Agentic Systems' job)
- Make product or design decisions
- Attend squad build sessions unless there's an infrastructure-specific agenda item

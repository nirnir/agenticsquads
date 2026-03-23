# Agentic Systems

**Type:** Enabling Team
**Time commitment:** 60–80%

---

## Role Summary

Agentic Systems owns the operating system that squads work within. The `/template` directory, all skills, rules, policies, agent team workflows, and the principles that govern how agents behave — this role builds, maintains, and improves all of it.

When a Mode 3 fix requires a change to the shared OS, it comes to Agentic Systems. When a squad discovers a prompt pattern that should become a standard skill, Agentic Systems promotes it. When a new squad starts, Agentic Systems sets up their OS files from the template.

This role is the keeper of how the programme gets better over time.

---

## Core Responsibilities

### OS Ownership
- Own and maintain the `/template` directory — the canonical reference for all squads
- Update templates when the programme learns something that should be standard
- Version-control template changes so squads can adopt improvements at their own pace
- Document the rationale for every template decision so future maintainers understand why

### Skills Library
- Write, test, and maintain all skills in `template/skills/`
- Promote squad-generated prompts to standard skills when they generalise
- Retire skills that have been superseded or are no longer effective
- Ensure every skill has clear usage notes, not just a prompt

### Rules & Policies
- Own `template/rules/policies.md` and `template/rules/trust-levels.md`
- Update policies when Mode 3 patterns reveal systemic gaps
- Communicate policy changes to squads clearly — squads must know when the rules change
- Review access rules when new infrastructure or tooling is added

### Agent Team Workflows
- Own the multi-agent workflow definitions in `template/agents/`
- Design new agent teams when squads need capabilities not yet in the OS
- Test agent team workflows against real briefs before releasing them to squads
- Document agent team capabilities and limitations honestly

### Squad Onboarding
- When a new squad starts: copy template to `teams/{squad-name}/`, configure CLAUDE.md, brief the Developer on constraint-brief.md setup
- Run a 60-minute OS orientation for new squad members before their first build day
- Be available for the first two build sessions of a new squad

### Mode 3 Response
- When a squad triggers Mode 3, Agentic Systems is the first call
- Diagnose the root cause: Prompt Gap / Context Gap / Constraint Missing / Ambiguous / Model Limitation
- Generate the upstream fix: updated skill, new constraint rule, or revised policy
- Test the fix before deploying it back to the squad
- Update the relevant OS file and notify all squads if the fix applies programme-wide

---

## One-Time Setup Tasks

| Task | When | Notes |
|------|------|-------|
| Finalise template directory | Before first squad | All files in `/template` must be complete |
| Configure agent framework | Before first squad | Coordinate with Technical Infrastructure |
| Write OS orientation guide | Before first squad | 60-minute onboarding session guide for new squads |
| Set up squad onboarding checklist | Before first squad | What every new squad needs before day one |
| Define Mode 3 escalation path | Before first squad | How squads reach Agentic Systems; response SLA |

---

## Ongoing Tasks

| Task | Cadence | Notes |
|------|---------|-------|
| Retro review | Weekly (Friday) | Review all squad retros; identify what should be promoted to OS |
| Mode 3 response | As triggered | Target: fix delivered to squad within 24 hours |
| OS update review | Monthly | Are templates still current? Any stale skills or policies? |
| Cross-squad pattern analysis | Monthly | What are squads converging on independently? Should it be standard? |
| Prompt library curation | Monthly | Review contributions; accept, refine, or decline each one |
| Template version review | Quarterly | Major template version bump; notify all squads; migration guide |

---

## What Agentic Systems Does NOT Do

- Write code for squad features
- Make product or design decisions for squads
- Override squad-specific constraint briefs (squad Developer owns those)
- Attend build sessions unless a Mode 3 fix requires real-time support
- Make infrastructure decisions (that's Technical Infrastructure)

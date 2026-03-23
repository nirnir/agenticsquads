# CLAUDE.md — Project Memory

> This is the first file every agent reads at session start. It provides persistent project memory across all sessions. Update it at every Wrap anchor.
> Replace all [PLACEHOLDER] sections before running your first build day.

---

## Project

**Initiative name:** [PLACEHOLDER — e.g. "Concierge Module"]
**Squad:** [PLACEHOLDER — PM name] · [Designer name] · [Developer name]
**Session count:** [PLACEHOLDER — increment each build day, e.g. "Session 4"]
**Last updated:** [PLACEHOLDER — date of last Wrap anchor]

---

## What We're Building

[PLACEHOLDER — 2-3 sentences. What is this product/feature? Who uses it? What does success look like?]

**North star:** [PLACEHOLDER — single sentence defining the ultimate goal]

---

## Current Sprint

**Active features:**
- Tuesday brief: [PLACEHOLDER — feature name and one-line description]
- Thursday brief: [PLACEHOLDER — feature name and one-line description]

**This week's acceptance criteria summary:**
- [ ] [PLACEHOLDER]
- [ ] [PLACEHOLDER]

---

## What We've Learned (Running Log)

> Add a bullet after every build day. Newest first.

- [PLACEHOLDER — Session N, date] — [What worked, what didn't, key decision made]

---

## Prompt Patterns That Work

> Short-form log of prompt patterns that have produced reliable outputs for this squad.

| Pattern | When to use | Reliability |
|---------|------------|-------------|
| [PLACEHOLDER] | [PLACEHOLDER] | ⭐⭐⭐ |

---

## Known Agent Behaviours to Watch

> Recurring agent misses or drift patterns specific to this initiative.

- [PLACEHOLDER — e.g. "Agent tends to add error handling that conflicts with our existing middleware — always specify 'do not add try/catch at the route level'"]

---

## Constraint Brief Summary

> Critical constraints at a glance. Full constraint brief is in `design/constraint-brief.md`.

- **Framework:** [PLACEHOLDER]
- **Do not touch:** [PLACEHOLDER — files, modules, APIs]
- **Always use:** [PLACEHOLDER — specific libraries, patterns]
- **Deployment target:** [PLACEHOLDER — staging URL or environment name]

---

## Key Decisions Made

> Log significant decisions so agents and squad members never re-debate the same thing.

| Decision | Rationale | Date |
|----------|-----------|------|
| [PLACEHOLDER] | [PLACEHOLDER] | [PLACEHOLDER] |

---

## Stakeholders

| Name | Role | What they care about |
|------|------|---------------------|
| [PLACEHOLDER] | [PLACEHOLDER] | [PLACEHOLDER] |

---

## External Dependencies

| Dependency | Owner | Status | Risk |
|-----------|-------|--------|------|
| [PLACEHOLDER — e.g. "Circles API"] | [PLACEHOLDER] | ✅ / ⚠️ / ❌ | [PLACEHOLDER] |

---

## Definition of Done

For this squad, a feature is Done when:
- [ ] Triple Sign-Off achieved (PM + Designer + Developer)
- [ ] Deployed to staging and smoke-tested
- [ ] Documentation updated
- [ ] Prompt library updated with session learnings
- [ ] Decision log updated
- [ ] Constraint brief updated if violations occurred
- [ ] [PLACEHOLDER — any initiative-specific done criteria]

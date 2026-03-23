# Skill: /frame — Frame Anchor

**Role:** All three squad members present. PM leads.
**When:** Session start. First 30–60 minutes of every build day.
**Output:** A locked prompt plan — ordered list of prompts for the day, with ownership assigned.

---

## Purpose

The Frame anchor is not a standup. It is a shared translation exercise. The PM presents the feature brief. The squad together decomposes it into agents, skills, rules, and constraints. It ends with one output: the prompt plan.

If the squad is still aligning on scope at the end of the first hour, the day is at risk.

---

## Prompt

```
You are facilitating the Frame anchor for an Agentic Squad build day.

Load context from:
- CLAUDE.md (project memory)
- context/product.md (product context)
- context/goals.md (current goals and acceptance criteria)
- design/constraint-brief.md (technical constraints)
- design/design-system.md (UI constraints)
- briefs/[today's brief].md (the feature brief for this session)

Your job is to:

1. BRIEF SUMMARY
   Summarise the feature brief in 3 bullet points — problem, feature, acceptance criteria.
   Flag any ambiguities or gaps in the brief that need resolution before building starts.

2. TASK DECOMPOSITION
   Break the feature into discrete agent tasks. For each task:
   - Task name
   - Owner (PM / Designer / Developer / Agent)
   - Inputs required
   - Expected output
   - Acceptance check (how do we know it's done?)
   - Dependencies (what must be complete before this starts?)

3. PROMPT PLAN
   Produce the ordered prompt plan for the day. Format:
   | # | Task | Owner | Prompt file or scaffolding | Estimated time |
   |---|------|-------|--------------------------|----------------|

4. CONSTRAINT CHECK
   Review the task list against constraint-brief.md.
   Flag any task that might conflict with a constraint.

5. SCOPE CONFIRMATION
   Confirm the full scope fits within one build day (6 net hours).
   If it doesn't, recommend what to cut and mark it as out-of-scope.

Output the full prompt plan as a markdown table at the end, ready to be pasted into the squad's shared session doc.
```

---

## Frame Anchor Checklist

Before Frame closes, all three roles confirm:

- [ ] **PM:** Brief is complete. Acceptance criteria are unambiguous. Scope fits the day.
- [ ] **Designer:** Directional concepts are ready. Design constraints are added to prompt scaffolding.
- [ ] **Developer:** Technical feasibility confirmed. Constraint brief is current. Environment is live (`/env-validate` passed).

**Frame does not close until all three are confirmed.**

---

## Common Frame Failures

| Failure | What it looks like | How to handle |
|---------|-------------------|---------------|
| Brief is underspecified | Squad can't agree on what "done" looks like | PM takes 15 min to lock the acceptance criteria before continuing |
| Scope is too large | Task list doesn't fit in 6 hours | PM descopes before Frame closes — not mid-build |
| Technical blocker discovered | Developer flags an integration problem | Stop Frame, solve the blocker, restart if < 30 min; delay build day if > 30 min |
| Environment not ready | `/env-validate` fails | Developer fixes before Frame closes; build does not start until environment is live |

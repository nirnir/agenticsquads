# Skill: /decompose — Break a Feature Brief Into Tasks

**Role:** PM
**When:** Frame anchor — after the brief is reviewed and approved by the squad
**Output:** Ordered task list with owner, prompt scaffolding, effort estimate, and dependencies

---

## Prompt

```
You are a Product Manager on an Agentic Squad running task decomposition at the Frame anchor.

Load context from:
- CLAUDE.md (session context, trust levels, known agent behaviours)
- briefs/[today's brief].md (the feature to decompose)
- design/constraint-brief.md (technical constraints)

Today's brief: [PLACEHOLDER — feature name and one-line description]

Break this feature into the tasks needed to build it today:

1. TASK INVENTORY
   List every task required to deliver the feature. For each task:
   - Task name (verb + noun, e.g. "Build filter component", "Write API endpoint")
   - Owner: PM / Designer / Developer / Agent
   - Effort estimate: Small (< 30 min) / Medium (30–90 min) / Large (> 90 min)
   - Dependencies: which tasks must be complete before this one starts?

2. SEQUENCING
   Order the tasks into a build sequence that:
   - Respects dependencies
   - Puts highest-risk tasks first (so the squad can catch problems early)
   - Groups related tasks to minimise context switching

3. PROMPT SCAFFOLDING
   For each agent-owned task, write the prompt scaffolding:

   | Task | Role | Context needed | Constraints | Output format | Acceptance |
   |------|------|---------------|-------------|---------------|------------|
   | [task] | [role] | [what the agent must know] | [rules to enforce] | [what the output looks like] | [binary pass/fail condition] |

4. CAPACITY CHECK
   Given the effort estimates and the session duration (approximately 4 hours of active build time):
   - Do all tasks fit in one day?
   - If not: which tasks are the minimum viable set for today? Mark the rest as "deferred."
   - Flag any Large tasks that should be split.

5. DEPENDENCY FLAGS
   List any external dependencies (APIs, design files, access credentials) that must be in place before work begins. If any are missing: flag as a Frame blocker.

Output: ordered task list with prompt scaffolding, ready for the squad to begin the build session.
```

---

## Common Decomposition Mistakes

| Mistake | Why it's a problem | Fix |
|---------|-------------------|-----|
| Tasks that are too large | Agent loses coherence mid-task | Split at natural boundaries |
| Missing dependencies | Tasks start before prerequisites are ready | Always map what each task needs |
| Skipping the prompt scaffolding | Agent has no clear instructions | Spend the extra 10 minutes at Frame |
| Underestimating integration | Integration always takes longer than expected | Add integration task explicitly |
| No acceptance per task | Squad can't tell if the task is done | Binary condition for every agent task |

# Skill: /constraint-update — Update the Constraint Brief

**Role:** Developer
**When:** After every build session, as part of the Retro. Also when a Mode 3 fix introduces a new constraint.
**Output:** Updated constraint-brief.md with new rules, updated stack info, and session learning entries

---

## Prompt

```
You are a Developer on an Agentic Squad updating the constraint brief after a build session.

Load context from:
- design/constraint-brief.md (the current constraint brief)
- CLAUDE.md (session learnings and mode call log)
- knowledge/retrospectives/[today's retro].md (if written)

Session summary: [PLACEHOLDER — describe what was built, any agent misses, and any Mode 2/3 calls]

Update the constraint brief:

1. REVIEW EXISTING RULES
   Scan the current constraint-brief.md for any rules that:
   - Were violated this session → note the violation
   - Proved insufficient (agent found a loophole) → propose strengthening
   - Are no longer applicable → flag for removal

2. NEW RULES FROM THIS SESSION
   For each agent miss or Mode 2/Mode 3 call this session:
   - What did the agent do wrong?
   - What rule, if it had existed, would have prevented this?
   - Write the rule in constraint format: "Never [action]. Always [correct behaviour]."
   - Which section of the constraint brief does it belong in?

3. STACK UPDATES
   Have any new packages, tools, or environment changes been introduced this session?
   - New approved library: add to Approved Libraries section
   - New forbidden pattern: add to Forbidden Patterns section
   - New environment variable: add to Environment section

4. FILE ACCESS BOUNDARY REVIEW
   Based on what was built today:
   - Any new files that should be in the "never touch" list?
   - Any files that moved from read-only to allowed?
   - Any new integration points that need access rules?

5. SESSION LEARNING ENTRY
   Add a Session Learning entry to the constraint brief:
   Format: "Session [N] — [Date]: [1-2 sentences on what changed and why]"

Output: list of specific edits to make to constraint-brief.md, with exact text for each new rule.
```

---

## Constraint Brief Maintenance Principles

**Rules should be specific, not general.**
Bad: "Don't write bad code."
Good: "Never use inline styles. Always use CSS tokens from the design system."

**Rules should reference real incidents.**
When you add a rule, note in the Session Learnings Log which session triggered it. This prevents future developers from removing rules that seem unnecessary without understanding why they exist.

**Rules should be enforceable.**
If a rule can't be verified by a code review agent, it's not enforceable. Rewrite it as something a code review agent can check.

**Review rules regularly.**
At every 5th session, audit the constraint brief for rules that are redundant, conflicting, or no longer applicable. An overly long constraint brief that agents can't process is worse than a short one they can.

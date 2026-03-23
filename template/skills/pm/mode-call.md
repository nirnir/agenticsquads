# Skill: /mode-call — Document a Mode Decision

**Role:** PM (documents). Developer (leads Mode 3).
**When:** Any time during a build day when an agent miss needs to be addressed.

---

## Mode Reference

**Mode 1** — Normal operation. Agent output meets the brief. Accept and continue.

**Mode 2** — Manual correction. Agent output misses. Squad corrects manually. Use for first occurrences.

**Mode 3** — Upstream tuning. Agent is producing the same type of miss repeatedly. Tune the prompt, context, or system upstream. Developer leads; PM documents.

---

## Prompt

```
You are documenting a Mode Call for an Agentic Squad build day.

Session: [PLACEHOLDER]
Time in session: [PLACEHOLDER — e.g. "2.5 hours in, between Proof and Integration"]

Describe what happened:
- Agent task: [what the agent was asked to do]
- What the agent produced: [what the output was]
- What was expected: [what it should have been]
- First occurrence or repeat pattern: [first / repeat — how many times has this happened?]

Based on the above, recommend:

MODE 2 if:
- This is the first time this type of miss has occurred
- The fix is straightforward and takes < 15 minutes
- The root cause is unclear or likely one-off

MODE 3 if:
- This is the second or third occurrence of the same miss
- The fix is repetitive (developer keeps correcting the same thing)
- The root cause is a gap in the prompt, context, or constraint brief

If MODE 3:
1. Identify root cause: prompt gap / context gap / constraint missing / model limitation
2. Generate the upstream fix: [updated prompt / new constraint rule / context addition]
3. Confirm the fix with the Developer before implementing
4. Document what changed and why (PM adds to CLAUDE.md and constraint-brief.md)

Decision: MODE 2 / MODE 3
Action: [specific action to take]
PM documentation: [entry for CLAUDE.md or constraint-brief.md]
```

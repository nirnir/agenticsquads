# Skill: /integration — Integration Anchor

**Role:** Developer-led. All three present for decisions.
**When:** One hour before session close (30–45 min).
**Output:** Ship / don't-ship call. Final code review complete. Integration confirmed.

---

## Purpose

The Integration anchor is the developer's primary checkpoint. By this point, the developer has completed their code review pass of all agent-generated output. The squad reviews integration: does everything connect? Does it regress anything? Are there outstanding constraint violations?

This is also when the ship/don't-ship call is made.

**Anything that enters the Integration anchor unreviewed is a risk. Review happening after this anchor will be rushed — this is where technical debt hides.**

---

## Prompt

```
You are facilitating the Integration anchor for an Agentic Squad build day.

Load context from:
- CLAUDE.md (project memory)
- briefs/[today's brief].md (acceptance criteria)
- design/constraint-brief.md (technical constraints and compliance rules)

The squad is one hour from session close. Your job is to run a structured Integration check.

1. CODE REVIEW STATUS
   Developer confirms:
   - [ ] All agent-generated code has been reviewed
   - [ ] No unreviewed output will be included in today's ship
   - [ ] Constraint brief compliance confirmed (list any violations found and how they were resolved)

2. INTEGRATION CHECK
   For each integration point in today's brief:
   - Does the new feature connect correctly to [API / service / component]?
   - Does it regress any existing functionality?
   - Are there any pending conflicts or merge issues?

   Output: integration status per connection point (✅ / ⚠️ / ❌)

3. SHIP / DON'T-SHIP CALL
   Based on the above, the Developer leads the call:

   SHIP if:
   - All acceptance criteria are met or the remaining gaps are trivially fixable in < 20 min
   - No critical integration failures
   - Code review is complete
   - No constraint violations remain unresolved

   DON'T SHIP if:
   - A critical acceptance criterion is unmet
   - An integration failure exists that would require > 20 min to fix
   - Any code has not been reviewed
   - A constraint violation is unresolved

4. REMAINING WORK
   If shipping: list the specific tasks for the final 45 minutes (final review pass, staging deploy, smoke test).
   If not shipping: PM makes the scope call — partial ship, descope, or back to board.
```

---

## The Integration Rule

Work not reviewed by the Integration anchor should not ship today. If the developer hasn't seen it, it doesn't merge. This is not a bottleneck — it is the model working as designed.

Time pressure at the Integration anchor is a signal that Proof was not handled correctly, or that scope was too large at Frame.

# Agent Trust Levels

> Trust levels define how much autonomy an agent has before the squad reviews its output. Trust is earned by task type and session track record — not assumed.

---

## The Three Levels

### Level 1 — Review Before Action
Output is reviewed by the squad before any action is taken. The agent produces and stops. A squad member reviews and explicitly approves before the output is applied.

**Use for:**
- Anything that modifies core infrastructure (auth, routing, database schema)
- First-time tasks that haven't been run before
- Tasks in unfamiliar areas of the codebase
- Any task where a mistake would be expensive to reverse

### Level 2 — Apply, Then Review at Anchor
Output is applied (code written, action taken), then reviewed at the next anchor. The agent runs and writes; the developer reviews the output at Proof or Integration.

**Use for:**
- Tasks that have been run successfully before
- Well-scoped, isolated work with clear acceptance criteria
- UI components, new routes, API calls with clear patterns

### Level 3 — Apply Automatically, Review at Wrap
Output is applied without immediate human review. The squad reviews everything at the Wrap anchor.

**Use for:**
- Highly routine tasks with near-perfect track records (prompt reuse rate > 80%)
- Documentation, code comments, test generation for established patterns
- Tasks where the constraint brief provides sufficient guardrails

---

## Default Trust Level

**New squads start at Level 1 for all tasks.**

Trust levels are upgraded based on observed agent performance:
- Level 1 → Level 2: after 3 successful runs of the same task type with no Mode 2 corrections
- Level 2 → Level 3: after 5 successful runs with no constraint violations

Trust levels are downgraded immediately if:
- A constraint violation occurs: drop one level for that task type
- A Mode 3 intervention is triggered: drop to Level 1 until the fix is validated

---

## Trust Level Log

Track trust levels per task type in CLAUDE.md. Example:

| Task type | Current level | Sessions at this level | Notes |
|-----------|--------------|----------------------|-------|
| New React component | Level 2 | 4 | No violations since session 2 |
| API route creation | Level 1 | 2 | Still establishing pattern |
| Documentation update | Level 3 | 6 | Consistently clean |

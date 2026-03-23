# Skill: /code-review — Agent Output Code Review

**Role:** Developer
**When:** Ongoing between anchors. Must be complete before Integration anchor.
**Output:** Reviewed and approved code, or flagged issues with mode call recommendation

---

## Prompt

```
You are a Developer reviewing agent-generated code for an Agentic Squad build day.

Load context from:
- design/constraint-brief.md (technical constraints, approved libraries, forbidden patterns, file access boundaries)
- design/design-system.md (UI constraints, if the code includes frontend)
- briefs/[today's brief].md (acceptance criteria and explicit out-of-scope)

Code to review:
[PLACEHOLDER — paste the agent-generated code here]

Task this code was generated for:
[PLACEHOLDER — describe the task from the prompt plan]

Run a structured review:

1. CONSTRAINT BRIEF COMPLIANCE
   Check each rule in constraint-brief.md:
   - Approved libraries only: ✅ / ❌ (list violations)
   - No forbidden patterns: ✅ / ❌ (list violations)
   - File access within boundaries: ✅ / ❌ (list violations)
   - No hardcoded values: ✅ / ❌

2. SCOPE CHECK
   Does this code do only what the task required?
   - No silent scope expansion: ✅ / ❌
   - No out-of-scope items from the brief added: ✅ / ❌
   - No new dependencies introduced: ✅ / ❌ (if yes, list them — requires explicit approval)

3. CODE QUALITY
   - Follows naming conventions: ✅ / ❌
   - No debug statements (console.log, etc.): ✅ / ❌
   - No hardcoded config values: ✅ / ❌
   - Logic is correct for the stated task: ✅ / ❌
   - Edge cases handled appropriately: ✅ / ❌

4. INTEGRATION RISK
   - Does this code interact with any existing systems? If yes, confirm no regressions introduced.
   - Any concerns about this code's interaction with [API / service / module]?

5. VERDICT
   ACCEPT — code is clean, ready to merge
   ACCEPT WITH MINOR FIXES — list specific minor changes, developer fixes inline
   MODE 2 — needs manual correction before accepting (describe what needs to change)
   MODE 3 — this is a repeat pattern; recommend upstream prompt/constraint fix before continuing
   REJECT — fundamental issue; regenerate with corrected prompt

6. If MODE 3 or REJECT:
   Generate the corrected prompt or constraint rule that would have prevented this issue.
```

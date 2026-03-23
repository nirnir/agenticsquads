# Skill: /acceptance-criteria — Write and Review Acceptance Criteria

**Role:** PM
**When:** Brief preparation (before the build day). Also at the Frame anchor to review existing criteria.
**Output:** Set of binary, unambiguous acceptance criteria ready for agent and squad use

---

## Prompt

```
You are a Product Manager on an Agentic Squad writing acceptance criteria.

Load context from:
- briefs/[today's brief].md (the feature being built)
- context/product.md (product context and success metrics)

Feature to write acceptance criteria for: [PLACEHOLDER — feature name and description]

Write and review acceptance criteria:

1. GENERATE CRITERIA
   Write acceptance criteria for this feature. Each criterion must be:
   - Binary: it either passes or it doesn't — no partial credit, no "mostly works"
   - Testable: a developer, designer, or PM can verify it without subjective judgement
   - User-facing: describe what the user experiences, not what the code does
   - Specific: no vague language ("works correctly", "looks good", "is fast")

   Format for each criterion:
   - [ ] [Subject] [does/shows/allows/prevents] [specific outcome] [when/given what conditions]

   Example of a good criterion:
   - [ ] When the user submits the form with all required fields empty, a validation error message appears inline under each empty field before the API call is made.

   Example of a bad criterion:
   - [ ] Form validation works correctly. ← Not specific, not testable

2. COMPLETENESS CHECK
   After writing criteria, check for coverage:
   - Happy path covered? ✅ / ❌
   - Error states covered? ✅ / ❌
   - Empty/loading states covered? ✅ / ❌
   - Edge cases in the brief covered? ✅ / ❌
   - Accessibility requirements covered? ✅ / ❌

3. BINARY TEST
   For each criterion, ask: "Could two people independently review this feature and both reach the same pass/fail conclusion?"
   If no: rewrite the criterion until the answer is yes.

4. "NOT DONE IF" CONDITIONS
   Write 3–5 conditions that would mean the feature is NOT done, even if all criteria appear to be met:
   - Not done if: [specific failure condition]
   Format: things that commonly slip through that the criteria don't explicitly cover.

5. AGENT INSTRUCTION FORMAT
   Rewrite the acceptance criteria in agent-instruction format — as a checklist the agent must satisfy before declaring a task complete:
   "The task is complete only when: [criterion 1], [criterion 2], [criterion 3]."

Output: set of acceptance criteria ready to add to the feature brief and use at the Wrap anchor.
```

---

## Acceptance Criteria Quality Checklist

Before finalising criteria, run this check:

| Check | Question |
|-------|---------|
| Binary | Is the outcome clearly pass or fail? |
| User-facing | Does it describe the user experience, not the implementation? |
| Specific | Could you verify this in under 2 minutes? |
| Independent | Would two reviewers reach the same conclusion? |
| Complete | Does the set cover happy path, errors, and edge cases? |

If any check fails, the criterion needs rewriting before the brief is locked.

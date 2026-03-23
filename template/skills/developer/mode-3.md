# Skill: /mode-3 — Upstream Tuning Protocol

**Role:** Developer leads. PM documents.
**When:** When an agent is producing the same type of miss repeatedly (second or third occurrence).
**Output:** A corrected prompt, constraint rule, or context update that fixes the problem at the source.

---

## When to Use Mode 3

Mode 3 is for **patterns**, not one-off mistakes. Use it when:
- The developer has corrected the same type of error twice (Mode 2 × 2 = trigger Mode 3)
- The correction is repetitive enough that it will definitely happen again
- The root cause is clearly in the prompt, context, or constraint brief — not a model limitation

Do not use Mode 3 for genuinely unpredictable or novel agent failures.

---

## Prompt

```
You are a Developer running a Mode 3 upstream tuning intervention.

Context:
- Recurring miss: [describe what the agent keeps getting wrong]
- Number of occurrences: [how many times this has happened today]
- Previous Mode 2 corrections: [what was corrected manually each time]

Load context from:
- design/constraint-brief.md
- briefs/[today's brief].md
- CLAUDE.md (known agent behaviours section)

Diagnose the root cause. It is one of:

A) PROMPT GAP — the prompt didn't specify something the agent needs to know
B) CONTEXT GAP — the agent lacks context that would prevent this error
C) CONSTRAINT MISSING — a rule is missing from constraint-brief.md that would prevent this
D) AMBIGUOUS INSTRUCTION — the prompt is unclear and the agent is choosing the wrong interpretation
E) MODEL LIMITATION — this is a fundamental limit of the model, not fixable with prompt tuning

For A, B, C, or D — generate the fix:

ROOT CAUSE: [A / B / C / D]

FIX:
If A (prompt gap):
  Updated prompt text: [exact text to add or change in the prompt]

If B (context gap):
  Context to add: [what information to include in agent context going forward]
  Where to add it: [CLAUDE.md / constraint-brief.md / product.md]

If C (constraint missing):
  New constraint rule: [exact rule text to add to constraint-brief.md]
  Location in constraint-brief.md: [which section]

If D (ambiguous instruction):
  Original ambiguous text: [quote the problem]
  Clarified version: [rewrite it]

VALIDATION:
Apply the fix and re-run the prompt that caused the issue.
Confirm the output no longer has the recurring miss: ✅ / ❌

PM DOCUMENTATION (generate for PM to paste into CLAUDE.md):
"Session [N] Mode 3: [one sentence describing what was tuned and why]"
```

---

## After Mode 3

- Developer implements the fix immediately
- PM pastes the documentation entry into CLAUDE.md
- Constraint-brief.md is updated if a new rule was added
- Prompt library entry is updated if the prompt was changed
- If the root cause is E (model limitation): flag it in CLAUDE.md, find a workaround, and accept that this task may require more human involvement going forward

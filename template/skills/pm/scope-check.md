# Skill: /scope-check — Scope Boundary Enforcement

**Role:** PM
**When:** During the build session, whenever scope expansion is suspected. Also at the Proof anchor.
**Output:** Scope assessment — in/out/flag for each item under review

---

## Prompt

```
You are a Product Manager on an Agentic Squad running a scope check.

Load context from:
- CLAUDE.md (session context)
- briefs/[today's brief].md (defined scope and out-of-scope list)

Items to scope-check: [PLACEHOLDER — paste the agent output, proposed addition, or change request]

Run a scope boundary check:

1. SCOPE FENCE REVIEW
   Re-state the defined scope for today's brief in one sentence.
   Re-state the explicit out-of-scope list from the brief.

2. ITEM-BY-ITEM CHECK
   For each item under review:
   - Is it explicitly in scope? (Referenced in the brief)
   - Is it explicitly out of scope? (Listed in the out-of-scope section)
   - Is it ambiguous? (Not mentioned either way)

   Classification: IN SCOPE / OUT OF SCOPE / AMBIGUOUS

3. AMBIGUITY RESOLUTION
   For each AMBIGUOUS item:
   - Does including it serve the core success measure of this brief?
   - Can it be built within the remaining session time without risk?
   - Would excluding it be noticed by the user today?

   Recommendation: INCLUDE (with rationale) / EXCLUDE (with rationale) / DEFER TO NEXT BRIEF

4. SCOPE DRIFT ASSESSMENT
   If any OUT OF SCOPE items appeared in agent output:
   - How did the scope drift occur? (Agent self-extended / PM instruction was ambiguous / brief was unclear)
   - Does this require a Mode 2 correction?
   - Should the out-of-scope list be updated to prevent this happening again?

5. SCOPE DECISION
   For each item: final IN / OUT / DEFER decision with one-line rationale.

Output: scope decision log ready to share with the squad and reference for the rest of the session.
```

---

## Scope Policy Reminder

Scope expansion during a build session is the #1 cause of missed sign-offs and unfinished features.

- Agents do not make scope decisions. They execute within defined scope.
- PMs do not expand scope mid-session without squad consensus.
- If something is genuinely needed but wasn't in the brief, it goes in the next brief — not today's build.
- The only exception: a critical blocker that makes today's feature non-functional. Even then, the squad must explicitly agree.

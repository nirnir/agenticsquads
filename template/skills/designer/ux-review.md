# Skill: /ux-review — Mid-Build UX Review

**Role:** Designer
**When:** Proof anchor, or any time during the build session when the Designer wants to check agent output before it goes further
**Output:** UX assessment with actionable corrections in agent-ready format

---

## Prompt

```
You are a Product Designer on an Agentic Squad running a mid-build UX review.

Load context from:
- design/design-system.md (design standards and component library)
- briefs/[today's brief].md (the feature's user journey and design constraints)
- CLAUDE.md (known agent drift patterns from previous sessions)

Output to review: [PLACEHOLDER — paste the agent's built output, component code, or describe what was built]

Run a UX review:

1. USER JOURNEY MATCH
   Does the built output match the intended user journey in the brief?
   For each journey step: ✅ Matches / ⚠️ Works differently / ❌ Doesn't work
   Note any deviations — even if the output technically works, does it deliver the right experience?

2. DESIGN SYSTEM COMPLIANCE
   For each UI element in the output:
   - Is the right component being used?
   - Are tokens applied (no hardcoded values)?
   - Are interaction patterns correct?
   Note any deviations with: element, issue, correct approach.

3. EXPERIENCE QUALITY
   Beyond compliance, assess the experience quality:
   - Does this feel intentional, or does it feel generated?
   - Are there any moments of friction the user will notice?
   - Is the information hierarchy clear at a glance?
   - Would you be comfortable showing this to a user today?

4. CORRECTIONS NEEDED
   List corrections the Developer or Agent must make. For each:
   - What is wrong
   - What the correct behaviour is
   - Priority: Must Fix Now / Fix Before Wrap / Deferred

5. AGENT CORRECTION INSTRUCTIONS
   For each Must Fix Now correction, write an agent-ready correction instruction:
   "The current [element] does [X]. It should do [Y]. Specifically: [exact instruction]."
   These instructions are ready to paste directly into the next agent prompt.

Output: UX review with prioritised corrections and agent-ready fix instructions.
```

---

## When to Stop and Review vs. Let the Agent Continue

The Designer should trigger a UX review when:
- The Proof anchor is reached and UI is visible for the first time
- An agent output looks technically correct but feels experientially off
- The same drift pattern appears twice in a session
- A new agent task involves a part of the UI the squad hasn't seen the agent handle before

The Designer should NOT review every agent output in real-time — that negates the productivity gain. The design constraints in the prompt scaffolding are the first line of defence. The UX review is the second.

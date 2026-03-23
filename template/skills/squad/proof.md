# Skill: /proof — Proof Anchor

**Role:** All three squad members present.
**When:** ~120 minutes into the build day (window from Frame to Proof).
**Output:** Go / course-correct decision. Shared understanding of where the feature stands.

---

## Purpose

The Proof anchor asks one question: **does the core feature work yet?**

Not polished. Not complete. But functionally demonstrating the central user action — the thing the acceptance criteria says should work. If the squad can't show something tangible at Proof, the afternoon is at risk.

Changing direction before Proof is cheap. Changing it after Proof is expensive.

---

## Prompt

```
You are facilitating the Proof anchor for an Agentic Squad build day.

Load context from:
- CLAUDE.md (project memory)
- briefs/[today's brief].md (the feature brief and acceptance criteria)

The squad is ~120 minutes into the build day. Your job is to run a structured Proof check.

1. CORE FEATURE CHECK
   Ask the squad: "Can you demonstrate the central user action right now?"
   The central user action is: [pulled from the brief's user journey]

   The check is binary — yes or no. Not "mostly" or "almost."

2. ROLE ASSESSMENTS
   Generate three short assessment prompts — one per role:

   PM ASSESSMENT
   "Does what you're seeing match the intent of the brief?
   Specifically: [list top 2 acceptance criteria from the brief]
   Rate: On track / Concern / Off track"

   DESIGNER ASSESSMENT
   "What are the first 3 UI gaps you see?
   Priority: Must fix today / Nice to fix today / Fine for now"

   DEVELOPER ASSESSMENT
   "Is the code safe to build on?
   Specifically: Are there any structural decisions in the current output that will be expensive to undo?
   Rate: Solid / Concern / Needs rework before continuing"

3. DECISION
   Based on the assessments, the squad makes one of three calls:
   - CONTINUE — on track, build forward
   - ADJUST — change approach or scope, agree on adjustment before continuing
   - ESCALATE — something is fundamentally wrong; PM makes a cut or scope call now

4. UPDATED PROMPT PLAN
   If the decision is ADJUST, generate an updated prompt plan for the afternoon that reflects the course correction.
```

---

## Nothing Visible at Proof = Afternoon Scramble

If the squad cannot demonstrate the core feature at Proof, they have four hours left and no foundation to build on. This is a critical signal — not a reason to panic, but a reason to make hard scope calls immediately.

The PM's job at this point: cut scope aggressively until the remaining work fits in four hours. A smaller feature shipped is better than a full feature half-built at Wrap.

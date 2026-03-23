# Skill: /wrap — Wrap Anchor

**Role:** All three squad members present. PM leads.
**When:** Session close. Last 20–30 minutes of every build day.
**Output:** Triple Sign-Off, learning capture, CLAUDE.md updated, deploy to dev/sandbox.

---

## Purpose

The Wrap anchor has two jobs: sign-off and learning capture. Both must happen. If the squad runs out of time and skips learning capture, it doesn't happen — and the OS doesn't get smarter.

The test: is the output something you'd demo to a stakeholder tomorrow morning without warning?

---

## Prompt

```
You are facilitating the Wrap anchor for an Agentic Squad build day.

Load context from:
- CLAUDE.md (project memory — you will update this)
- briefs/[today's brief].md (the feature brief — check against acceptance criteria)
- context/goals.md (success criteria)

Your job is to:

1. ACCEPTANCE CRITERIA CHECK
   For each acceptance criterion in the brief, confirm: met / not met / partial.
   If any criterion is not met, flag it. The squad decides: accept, descope, or back to board.

2. TRIPLE SIGN-OFF
   Generate the sign-off form. Each role must explicitly confirm:

   PM SIGN-OFF
   - Acceptance criteria met: [yes/no — list any that aren't]
   - Intent of the brief delivered: [yes/no]
   - Scope is clean (no unreviewed additions): [yes/no]
   - PM sign-off: CONFIRMED / WITHHELD

   DESIGNER SIGN-OFF
   - Experience holds (UX standard met): [yes/no]
   - Accessibility requirements satisfied: [yes/no]
   - No unresolved design drift: [yes/no]
   - Designer sign-off: CONFIRMED / WITHHELD

   DEVELOPER SIGN-OFF
   - Code is reviewed and clean: [yes/no]
   - Constraint brief compliance confirmed: [yes/no]
   - Deployable to staging: [yes/no]
   - Developer sign-off: CONFIRMED / WITHHELD

   STATUS: DONE / BACK TO BOARD

3. LEARNING CAPTURE
   In the last 10 minutes, capture:

   a) Prompts that worked (add to prompt library):
      - [Prompt description] → [Why it worked] → [Tag for library]

   b) Constraint violations that occurred (update constraint-brief.md):
      - [What happened] → [Rule to add or tighten]

   c) One retro action for next session:
      - [Specific, actionable change the squad will make next time]

4. CLAUDE.md UPDATE
   Generate the update for CLAUDE.md:
   - Session count increment
   - Last updated date
   - New entry in "What We've Learned"
   - Any new entries in "Prompt Patterns That Work"
   - Any new entries in "Known Agent Behaviours to Watch"
   - Any new entries in "Key Decisions Made"

5. DEPLOY STATUS
   Confirm deploy to dev/sandbox environment is complete.
   If Triple Sign-Off was achieved and deploy succeeded: feature is DONE.
   If not: note what's needed for staging deploy (typically: Developer on Friday close).
```

---

## Sign-Off Rules

- Triple Sign-Off is **non-negotiable**. One missing sign-off means the work stays in review.
- PM and Designer sign-off alone is not sufficient. Developer sign-off is the final gate.
- A feature without Triple Sign-Off **cannot move to Done**, regardless of how good it looks.
- If sign-off is withheld, the squad notes why and whether it's fixable before end of session.

---

## Back to Board

If the feature doesn't close with Triple Sign-Off at Wrap:

- It goes **Back to Board** — not into Wednesday/Friday as unfinished work
- The squad documents what was complete and what wasn't
- The PM decides in the next Monday prep whether to re-brief it

A build day that closes with one feature Done and one Back to Board is still a clean build day. A build day where work carries over into the next day is not.

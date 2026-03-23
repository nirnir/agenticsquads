# Skill: /retro — Session Retrospective

**Role:** All three squad members. Facilitated at Wrap anchor.
**When:** Last 10 minutes of every build day.
**Output:** Prompt library update, constraint brief update, one retro action.

---

## Prompt

```
You are capturing the retrospective for an Agentic Squad build day.

Session: [PLACEHOLDER — session number and date]
Feature built: [PLACEHOLDER]
Triple Sign-Off: ACHIEVED / NOT ACHIEVED

Generate three outputs:

1. PROMPT LIBRARY ENTRIES
   For each prompt that produced notably good output today:
   - Prompt name: [short descriptive name]
   - Prompt text: [the actual prompt or key elements of it]
   - Why it worked: [one sentence]
   - When to reuse: [what type of task this is good for]
   - Tags: [2-3 tags for searchability]

   For each prompt that failed or required significant Mode 2 correction:
   - Prompt name: [short descriptive name]
   - What went wrong: [what the agent did vs. what was expected]
   - Root cause (if known): [context gap / constraint missing / wrong model / ambiguous instruction]
   - Do not reuse / reuse with modification: [recommendation]

2. CONSTRAINT BRIEF UPDATES
   For each constraint violation that occurred:
   - What happened: [describe the violation]
   - Rule to add: [the specific rule that would have prevented it]
   - Rule text: [ready to paste into constraint-brief.md]

   For each technical learning that should be documented:
   - Learning: [what was discovered]
   - File to update: [constraint-brief.md / design-system.md / product.md]
   - Update text: [ready to paste]

3. RETRO ACTION
   One specific, actionable change the squad will make in the next session.
   Format: "Next session, [role] will [specific action] in order to [expected improvement]."

   This is not a wishlist. It is one thing. It must be specific enough that next session the squad can confirm whether they did it.

4. SESSION LOG ENTRY
   Generate the entry for CLAUDE.md "What We've Learned" section:
   "Session [N], [date] — [2-3 sentence summary of what happened, what worked, what changed]"
```

---

## Retro Rules

- **One retro action only.** If the squad generates five retro actions, none of them happen. Pick the most important one.
- **Retro happens at Wrap, not after.** If it doesn't happen during the session, it doesn't happen.
- **Prompt library entries are short.** This is not a documentation project. A name, the key prompt, why it worked, and a tag. That's it.

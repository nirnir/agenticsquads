# Retrospective — [Date] — Session [N]

**Squad:** [squad name]
**Brief:** [feature brief title]
**Build day:** [Tuesday / Thursday]
**Session duration:** [start time → end time]

---

## Session Outcome

**Feature shipped?** ✅ Yes / ❌ No / ⚠️ Partial

**Triple Sign-Off status:**
- PM sign-off: ✅ CONFIRMED / ❌ WITHHELD
- Designer sign-off: ✅ CONFIRMED / ❌ WITHHELD
- Developer sign-off: ✅ CONFIRMED / ❌ WITHHELD

**What was built:** [2–3 sentences describing what was actually delivered]

**What was not built (if anything):** [what went back to the board and why]

---

## Prompt Performance

### Prompts That Worked
Prompts that produced output requiring no Mode 2 correction:

| Task | Prompt Summary | Add to Library? |
|------|---------------|-----------------|
| [task name] | [what the prompt did well] | ✅ Yes / ❌ No |
| [task name] | [what the prompt did well] | ✅ Yes / ❌ No |

### Prompts That Failed
Prompts that required Mode 2 correction or produced unusable output:

| Task | What Failed | Root Cause | Fix Applied |
|------|-------------|------------|-------------|
| [task name] | [what went wrong] | [Prompt Gap / Context Gap / Constraint Missing / Ambiguous / Model Limit] | [what was done to fix it] |

---

## Mode Calls

| Mode | Task | Trigger | Resolution |
|------|------|---------|------------|
| Mode 2 | [task] | [what the agent got wrong] | [what was manually corrected] |
| Mode 3 | [task] | [pattern that required upstream fix] | [prompt or constraint updated] |

*If no mode calls: "No mode calls this session."*

---

## Constraint Brief Updates

New rules added to constraint-brief.md based on agent behaviour this session:

| Rule Added | Why (what violation triggered it) |
|------------|----------------------------------|
| [new rule] | [agent behaviour that necessitated the rule] |

*If no updates: "No constraint brief updates this session."*

---

## One Retro Action

> **There is exactly one retro action. One.**

**Action:** [specific, concrete action to take before or during the next session]
**Owner:** [PM / Designer / Developer / Enabling Team]
**Done when:** [binary condition — how will the squad know this is complete?]
**Target session:** [session N+1 / N+2]

---

## Session Log Entry

*This section is copied directly into CLAUDE.md under "What We've Learned."*

**Session [N] — [Date] — [Brief Title]**
- [Key learning 1 — what the squad knows now that they didn't before]
- [Key learning 2]
- [Key learning 3 — keep to 3 maximum; prioritise what affects future sessions]

---

## Prompt Library Updates

*List any prompts added, updated, or flagged in the prompt library as a result of this session.*

| Action | Prompt | Location |
|--------|--------|---------|
| Added | [prompt name] | knowledge/prompt-library/[role]/[file].md |
| Updated | [prompt name] | knowledge/prompt-library/[role]/[file].md |
| Flagged | [prompt name] | Failure mode: [description] |

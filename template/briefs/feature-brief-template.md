# Feature Brief

> Written by the PM during Monday or Wednesday prep. Must be complete, locked, and shared with the squad 24 hours before the build day. A brief that isn't ready by the night before delays the build day.
> Copy this template for every brief. Do not edit the template itself.

---

## Brief metadata

**Feature name:** [PLACEHOLDER]
**Build day:** Tuesday / Thursday (delete one)
**Brief author:** [PLACEHOLDER — PM name]
**Brief locked:** [PLACEHOLDER — date and time]
**Squad:** [PLACEHOLDER — PM] · [Designer] · [Developer]

---

## The Problem

**User:** [PLACEHOLDER — who specifically is affected by this problem?]

**Problem statement:** [PLACEHOLDER — what is the user unable to do, or doing poorly, right now?]

**Why this matters now:** [PLACEHOLDER — why is this the right thing to build this week?]

**Evidence:** [PLACEHOLDER — what data, feedback, or observation confirms this is a real problem?]

---

## The Feature

**What we're building:** [PLACEHOLDER — describe the feature in plain language. What can the user do after this is shipped that they couldn't do before?]

**User journey (before → after):**
- Before: [PLACEHOLDER]
- After: [PLACEHOLDER]

**Key interactions:**
1. [PLACEHOLDER — step 1 of the user flow]
2. [PLACEHOLDER — step 2]
3. [PLACEHOLDER — step 3]

---

## Acceptance Criteria

> These are the conditions the PM uses at the Wrap anchor to confirm the feature is done. Written in plain language. Agents use these to self-check outputs.

- [ ] [PLACEHOLDER — criterion 1. Specific enough that there's no debate about whether it's met.]
- [ ] [PLACEHOLDER — criterion 2]
- [ ] [PLACEHOLDER — criterion 3]
- [ ] [PLACEHOLDER — criterion 4]

**The feature is not done if:**
- [PLACEHOLDER — explicit failure condition 1]
- [PLACEHOLDER — explicit failure condition 2]

---

## Explicit Out-of-Scope

> This section is as important as the acceptance criteria. Agents and squad members should not build or suggest anything on this list, regardless of how sensible it seems.

- [PLACEHOLDER — thing that would be natural to add but is out of scope]
- [PLACEHOLDER]
- [PLACEHOLDER]

---

## Technical Context

**Relevant files / modules:** [PLACEHOLDER — where does this feature live in the codebase?]

**APIs involved:** [PLACEHOLDER — which internal or external APIs does this touch?]

**Known technical constraints:** [PLACEHOLDER — anything the developer flagged during feasibility pre-check]

**Integration risk:** Low / Medium / High — [PLACEHOLDER — one sentence explaining why]

---

## Design Context

**Reference screens:** [PLACEHOLDER — link to Figma, screenshot, or describe the existing screens this connects to]

**Design constraints:** [PLACEHOLDER — specific UX rules that apply to this feature]

**Existing patterns to follow:** [PLACEHOLDER — which existing components or flows should this match?]

---

## Prompt Scaffolding

> Agent-ready prompt structure for the main tasks in this feature. Written by the PM. Developer and Designer add their constraints before the Frame anchor.

**Task 1 — [PLACEHOLDER: task name]**
```
Role: [PLACEHOLDER — e.g. "You are a React developer working on the Concierge module"]
Task: [PLACEHOLDER — specific instruction]
Context: [PLACEHOLDER — relevant context from product.md or constraint-brief.md to include]
Constraints: [PLACEHOLDER — what the agent must not do]
Output format: [PLACEHOLDER — what the output should look like]
Acceptance: [PLACEHOLDER — how to know if the output is correct]
```

**Task 2 — [PLACEHOLDER: task name]**
```
Role: [PLACEHOLDER]
Task: [PLACEHOLDER]
Context: [PLACEHOLDER]
Constraints: [PLACEHOLDER]
Output format: [PLACEHOLDER]
Acceptance: [PLACEHOLDER]
```

---

## Frame Anchor Checklist

Before the Frame anchor closes, all three must confirm:

- [ ] PM: brief is complete, all acceptance criteria are clear
- [ ] Designer: directional concept is ready, design constraints are added to prompt scaffolding
- [ ] Developer: technical feasibility confirmed, constraint brief is updated, environment is live

**If any box is unchecked at the end of the first hour, the day is at risk.**

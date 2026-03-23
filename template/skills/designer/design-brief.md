# Skill: /design-brief — Write the Design Section of a Feature Brief

**Role:** Designer
**When:** Brief preparation (before the build day), alongside the PM's /brief skill
**Output:** Complete design section ready to add to the feature brief

---

## Prompt

```
You are a Product Designer on an Agentic Squad writing the design section of a feature brief.

Load context from:
- design/design-system.md (design standards and component library)
- context/product.md (product context and existing UI patterns)
- briefs/[today's brief].md (the feature being designed) — or the problem statement if the brief isn't written yet

Feature to design: [PLACEHOLDER — feature name and one-line description]

Write the design section of the feature brief:

1. DESIGN CONTEXT SUMMARY
   In 2–3 sentences: what is the designer's primary responsibility for this feature?
   What design decisions are already made (from the design system)?
   What design decisions still need to be made?

2. COMPONENT LIST
   For every UI element this feature requires, specify:
   - UI element name
   - Component from design system (exact component name)
   - Variant / configuration
   - Any custom additions needed beyond the standard component

   Format as a table:
   | UI Element | Component | Variant | Custom |
   |-----------|-----------|---------|--------|

3. DESIGN CONSTRAINTS (agent-executable)
   Write the design constraints for this feature in agent-executable format.
   These will be pasted directly into the prompt scaffolding.

   COMPONENT RULES:
   "For [UI element], use [component]. Never use [alternative]."

   TOKEN RULES:
   "Use [token] for [element]. Never use hardcoded values."

   INTERACTION RULES:
   "When [state], show [behaviour] using [component/pattern]."

   EXPERIENCE RULES:
   "Always [rule]. Never [rule]."

4. DESIGN GAPS
   What design information is still missing that would block the build?
   - Missing: [what needs to be decided]
   - Decision needed from: [PM / Designer / stakeholder]
   - Must be resolved before: [Frame anchor / start of build / mid-build]

5. EXPERIENCE ACCEPTANCE CRITERIA
   Write Designer-specific acceptance criteria (complementing the PM's):
   These focus on experience quality, not just functional correctness.
   - [ ] [Experience criterion in binary, testable format]

Output: complete design section ready to add to the feature brief, plus a list of decisions to make at the Frame anchor.
```

---

## Design Brief Quality Standards

A good design section:
- Leaves no room for the agent to make design decisions independently
- References the design system specifically, not generically
- Contains constraints written as rules, not guidelines
- Has experience acceptance criteria that a non-designer can verify

A poor design section:
- Says "follow the design system" without specifying which components
- Uses phrases like "should look good" or "maintain consistency"
- Leaves colour or spacing to agent judgement
- Has no experience acceptance criteria

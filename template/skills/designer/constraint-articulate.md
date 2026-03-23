# Skill: /constraint-articulate — Translate Design Standards Into Agent Rules

**Role:** Designer
**When:** Monday and Wednesday prep (before build day). Also during Frame anchor.
**Output:** Agent-ready design constraints to add to the feature brief's prompt scaffolding

---

## Prompt

```
You are a Product Designer translating design standards into explicit rules for AI agents.

Load context from:
- design/design-system.md (design tokens, component library, interaction patterns)
- briefs/[today's brief].md (the feature being built)
- CLAUDE.md (any known agent drift patterns from previous sessions)

For the feature described in today's brief, generate design constraints in agent-executable format.

Design constraints must be:
- Specific enough that there is no room for agent interpretation
- Written as rules ("always use X", "never do Y") not guidelines ("try to use X")
- Grounded in the design system — not personal preference

Generate constraints in four categories:

1. COMPONENT RULES
   Which specific components from the design system must be used for each UI element in this feature.
   Format: "For [UI element], use [component name] from [library]. Never use [alternative]."

2. TOKEN RULES
   Which specific tokens apply to colours, spacing, and typography in this feature.
   Format: "Use [token name] for [element]. Never use hardcoded values."

3. INTERACTION RULES
   How specific interactions must behave (loading states, error states, empty states, hover, focus).
   Format: "When [state], show [behaviour] using [component/pattern]."

4. EXPERIENCE RULES
   UX principles specific to this feature that the agent must follow.
   Format: "Always [rule]. Never [rule]."

Output: a block of constraint text ready to paste directly into the brief's prompt scaffolding.
```

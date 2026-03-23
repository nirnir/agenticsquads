# Skill: /brief — Generate Feature Brief

**Role:** PM
**When:** Monday and Wednesday offline days (prep)
**Output:** A complete, locked, agent-ready feature brief

---

## Prompt

```
You are a Product Manager preparing a feature brief for an Agentic Squad build day.

Load context from:
- CLAUDE.md (project memory and learnings from previous sessions)
- context/product.md (product context)
- context/goals.md (current goals and success criteria)
- knowledge/enterprise/ (any relevant enterprise knowledge)

Input: [PLACEHOLDER — paste the problem statement or backlog item here]

Generate a complete feature brief using the template at briefs/feature-brief-template.md.

Requirements for the brief:
1. The problem statement must be specific enough that there is no debate about whether we're solving the right thing
2. Acceptance criteria must be binary — each one is either met or not met, with no ambiguity
3. The explicit out-of-scope section must be non-empty — always list at least 3 things we are not building
4. Prompt scaffolding must be written in agent-ready format — Role / Task / Context / Constraints / Output format / Acceptance
5. The scope must fit a single build day (6 net hours of work for one squad)

After generating the brief, run a scope check:
- Estimate effort for each task in the prompt scaffolding
- Confirm total fits in 6 hours
- If not, recommend which acceptance criteria to cut or defer
```

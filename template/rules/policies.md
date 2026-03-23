# Agent Policies

> These policies govern how agents behave across all sessions. They are enforced automatically when agents run skills. Policies apply to all agents in all squads. Squad-specific rules live in `design/constraint-brief.md`.

---

## Scope Policy

**Every agent task has a scope fence.**

Agents do not make scope decisions. They execute within the boundaries defined at the Frame anchor. If an agent produces output that goes beyond the defined scope, it must flag the drift rather than continue.

Agents must:
- Complete only what was explicitly tasked
- Flag scope expansion attempts (e.g. "I notice you might also want X — I have not done this")
- Never silently add features, refactors, or improvements that weren't requested

Agents must never:
- Self-extend their task based on what "seems logical"
- Modify files outside the stated scope
- Make product or design decisions without human confirmation

---

## Code Quality Policy

Agent-generated code must meet the same standards as human-written code. There are no exceptions for "it's just AI output."

All agent-generated code is subject to:
- Developer code review before acceptance (`/code-review`)
- Constraint brief compliance check
- No merge without developer sign-off

---

## Triple Sign-Off Policy

Nothing moves to Done without sign-off from all three roles.

- **PM** confirms intent was met
- **Designer** confirms experience holds
- **Developer** confirms it's deployable and technically clean

One missing sign-off means the work stays in review. There is no override. There are no exceptions.

---

## Mode Call Policy

**First occurrence of an agent miss → Mode 2 (manual correction)**
**Repeat pattern → Mode 3 (upstream tuning)**

The threshold for Mode 3 is the second occurrence of the same type of miss. At the second occurrence, the Developer triggers `/mode-3`. Continuing to apply Mode 2 to a repeat pattern is a process failure.

---

## Context Window Policy

Agents are loaded with context at session start. They do not retain memory between sessions.

Every session: CLAUDE.md, constraint-brief.md, product.md, goals.md, vocabulary.md, and the day's feature brief are loaded. Knowledge layer materials are indexed and routed based on relevance to the brief.

Agents do not have access to materials outside the `/teams/{squad}/` folder unless explicitly added.

---

## Escalation Policy

Agents escalate (stop and flag) when:
- The task requires a decision outside their scope
- The output would violate the constraint brief
- A critical ambiguity would cause the output to be meaningless without clarification
- The task cannot be completed with the context provided

Agents do not guess. They flag and wait.

---

## Learning Policy

After every build day, the OS is updated:
- Prompts that worked are added to the prompt library
- Constraint violations result in new rules in constraint-brief.md
- CLAUDE.md is updated with session learnings
- One retro action is agreed and committed for the next session

An OS that is not updated after a session is an OS that doesn't improve.

# Agentic Squads — Operating System

A structured repository of context files, skills, agent team definitions, rules, and knowledge assets that powers the Agentic Squads working model.

> The OS is what separates a squad that gets faster every week from one that starts from scratch every Monday.

---

## What Is This

The Agentic Squads model is a new way of working between a Product Manager, Product Designer, and Software Developer in the age of agentic AI. A three-person squad works in two live build days per week — Tuesday and Thursday — shipping one complete feature per build day, backed by three offline prep and close days.

This repository is the operating infrastructure that makes that possible. It contains everything an agent needs to know before it receives a single prompt — and everything the squad needs to run a build day without setup, without configuration, and without re-explaining the product from scratch.

---

## Repository Structure

```
agenticsquads/
├── template/                  # Canonical templates — never modified directly
│   ├── CLAUDE.md              # Project memory template (first file every agent reads)
│   ├── context/               # Product, goals, vocabulary
│   ├── design/                # Design system + technical constraint brief
│   ├── briefs/                # Feature brief and acceptance criteria templates
│   ├── skills/                # Reusable commands by role (pm / designer / developer / squad)
│   ├── agents/                # Pre-built multi-agent team definitions
│   ├── knowledge/             # Prompt library, retrospectives, enterprise knowledge, decision log
│   └── rules/                 # Policies, access rules, trust levels
├── enabling-team/             # Enabling team role definitions and responsibilities
└── teams/                     # One folder per squad — copied from template, modified per initiative
    └── concierge-squad/       # Concierge POC — first live squad
```

---

## How to Start a New Squad

1. **Copy the template** — duplicate the `/template` folder into `/teams/{your-squad-name}`
2. **Fill in the context files** — replace all `[PLACEHOLDER]` content in `CLAUDE.md`, `context/product.md`, `context/goals.md`
3. **Adapt the constraint brief** — the developer fills in `design/constraint-brief.md` during Monday prep
4. **Load enterprise knowledge** — the Knowledge & Assets owner populates `knowledge/enterprise/` with relevant materials
5. **Run the enabling team checklist** — see `enabling-team/README.md`
6. **Run Session Zero** — a learning exercise before the first real build day. No delivery pressure. Discover gaps.
7. **Begin Week 1** — Monday prep → Tuesday build day → Wednesday prep → Thursday build day → Friday close

> Templates in `/template` are the canonical reference. They are **never edited directly**. All modifications happen inside `/teams/{squad-name}`.

---

## The Six OS Layers

| Layer | What it is | Key files |
|-------|-----------|-----------|
| **1 — Context** | What every agent knows at session start | `CLAUDE.md`, `context/*.md` |
| **2 — Knowledge** | Enterprise intelligence indexed per initiative | `knowledge/enterprise/`, `knowledge/prompt-library/` |
| **3 — Skills** | Reusable commands per role | `skills/pm/`, `skills/designer/`, `skills/developer/`, `skills/squad/` |
| **4 — Agent Teams** | Pre-built multi-agent workflows | `agents/*/` |
| **5 — Rules & Policies** | What governs agent behaviour | `rules/policies.md`, `rules/access-rules.md` |
| **6 — Governance** | How the OS is maintained and scaled | This README + `enabling-team/` |

---

## The Enabling Team

The enabling team makes sure the squad never has to stop and figure something out during a build day. Five roles:

- **Program Leader** — budget, resource authority, external relationships, governance
- **Technical Infrastructure** — environments, APIs, CI/CD, ready-to-fly checklist
- **Agentic Systems** — agents, skills, rules, commands, templates, policies
- **Knowledge & Assets** — enterprise knowledge ingestion, prompt library, retrospectives
- **Agentic AI Expert Coach** — squad capability building, role-specific coaching

See `enabling-team/README.md` for full role definitions and task backlog.

---

## Working Model Reference

Key concepts from the working model:
- **Two live build days per week** (Tuesday + Thursday) — full squad synchronous
- **Three offline days** (Monday, Wednesday, Friday) — individual prep and close
- **Four sync anchors** per build day: Frame → Proof → Integration → Wrap
- **Triple Sign-Off** at Wrap — PM (intent) + Designer (experience) + Developer (code)
- **Mode 2 / Mode 3** — how the squad handles agent misses in real time

---

## Contributing to the Template

Template files represent the best current understanding of how agentic squads should operate. Changes to `/template` are reviewed by the Agentic Systems owner before merging. Changes to `/teams/{squad}` are owned by that squad and their enabling team.

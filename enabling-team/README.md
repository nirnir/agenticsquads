# Enabling Team

The Enabling Team supports agentic squads without being part of them. Squads build. The Enabling Team makes sure squads can build well — removing blockers, maintaining infrastructure, routing knowledge, and raising the floor on agent quality over time.

The Enabling Team does not attend build sessions. They work in the background, on offline days, and through async communication.

---

## The Five Roles

| Role | Primary Responsibility | Time Commitment |
|------|----------------------|-----------------|
| [Program Leader](program-leader.md) | Strategic direction, stakeholder alignment, budget, and hiring | 40–60% |
| [Technical Infrastructure](technical-infrastructure.md) | Dev environments, CI/CD, tooling, access | 50–80% |
| [Agentic Systems](agentic-systems.md) | Agent framework, skills, rules, templates, policies | 60–80% |
| [Knowledge & Assets](knowledge-assets.md) | Enterprise knowledge ingestion, routing to squads | 30–50% |
| [Agentic AI Expert Coach](agentic-ai-coach.md) | Coaching squads on agent collaboration, prompt quality, escalation | 20–40% |

---

## How the Enabling Team Operates

### Weekly Rhythm

| Day | Enabling Team Activity |
|-----|----------------------|
| Monday | Review squad briefs for the week; route knowledge; check infrastructure readiness |
| Tuesday | Available for squad blockers; observe build sessions as needed |
| Wednesday | Enabling Team sync (30 min): surface cross-squad learnings, escalate blockers |
| Thursday | Available for squad blockers; observe build sessions as needed |
| Friday | Review retros from the week; update OS templates, skills, and prompt library |

### Decision Authority

The Enabling Team has authority over:
- The `/template` directory (canonical templates)
- `rules/policies.md` and `rules/access-rules.md`
- Agent framework configuration
- Budget allocation and team assignments

The Enabling Team does not have authority over:
- A squad's `design/constraint-brief.md` (Developer-owned)
- A squad's feature briefs or prompt plans (PM-owned)
- A squad's go/no-go decisions at anchors

### Escalation to the Enabling Team

Squads escalate to the Enabling Team when:
- A Mode 3 fix requires a change to the shared OS (templates, policies, rules)
- An infrastructure blocker cannot be resolved by the Developer within the session
- A cross-squad knowledge gap is identified
- A squad needs coaching on a recurring prompt quality problem

---

## Enabling Team Onboarding Checklist

When a new person joins the Enabling Team:

- [ ] Read the full `/template` directory — understand every file and why it exists
- [ ] Read `rules/policies.md` and `rules/trust-levels.md`
- [ ] Observe at least two full squad build sessions before making changes
- [ ] Shadow the outgoing holder of your role for at least one week
- [ ] Complete the role-specific onboarding document (see your role file)

---

## One Team, Not Five Individuals

The Enabling Team works as a unit. Role boundaries exist to define ownership, not to create silos. When a squad has a blocker, the first Enabling Team member to see it picks it up — even if it's not strictly their domain.

Cross-role collaboration is especially important between:
- **Agentic Systems + Agentic AI Coach** — every new policy should be accompanied by coaching on how squads use it
- **Technical Infrastructure + Agentic Systems** — environment changes affect what agents can do; coordinate before changing either
- **Knowledge & Assets + Program Leader** — knowledge routing priorities should reflect strategic squad priorities

# Goals & Success Criteria — Concierge Squad

> This file defines what success looks like for this squad. Agents use it to understand whether their output is moving toward the goal — not just completing the task.

---

## North Star

**The Concierge module ships — fully functional, production-quality — proving that an agentic squad can deliver what a traditional squad couldn't in 6 months.**

This is not just a product goal. It's a proof of concept for the entire agentic squads programme. Every decision the squad makes should be made with this standard in mind.

---

## POC Success Criteria

The POC is successful when:

- [ ] At least 2 service types (e.g., dog walking + car rental) work end-to-end: employee selects service → configures request → request received by Circles
- [ ] The UI passes Designer sign-off: uses the Sodexo design system, handles all states (loading, error, empty, success)
- [ ] Code review passes: no constraint violations, no hardcoded values, error handling complete
- [ ] The squad has completed at least 4 build sessions (8 build days)
- [ ] Build velocity is meaningfully faster than the 6-month traditional squad benchmark
- [ ] The squad retro log shows improvement from session 1 to session 4 (prompts reused, mode calls declining)

---

## Weekly Goals

*Updated at each Frame anchor. These are the goals for the current week's build sessions.*

**Week of [date]:** [To be set at first Frame anchor]
- Tuesday goal: —
- Thursday goal: —

---

## Definition of a Successful Build Day

A build day is successful when:
1. The squad ships what was in the brief — or makes an explicit, documented decision to scope it down
2. Triple Sign-Off is achieved for everything shipped
3. The retro produces at least one actionable learning
4. CLAUDE.md is updated before the squad ends the session

A build day is not successful if:
- Work was done but no Triple Sign-Off was achieved
- The retro was skipped
- CLAUDE.md was not updated

---

## OKRs

### Objective: Deliver a functional Concierge module through agentic squad working

| Key Result | Metric | Target | Cadence |
|-----------|--------|--------|---------|
| Module features shipped | Count of features with Triple Sign-Off | 1 per week minimum | Weekly |
| Agent prompt reuse rate | % of prompts taken from library vs. written fresh | >50% by session 4, >80% by session 8 | Per session |
| Mode 2 call rate | Mode 2 calls per build day | Declining trend; <3 by session 4 | Per session |
| Mode 3 call rate | Mode 3 calls per week | 0 for same root cause twice | Per week |
| Triple Sign-Off first-pass rate | % of features that achieve sign-off without post-session fixes | >80% by session 4 | Per session |

### Objective: Validate the agentic squad model for Sodexo

| Key Result | Metric | Target | Cadence |
|-----------|--------|--------|---------|
| Time to first shipped feature | Days from squad start to first Triple Sign-Off | ≤ 2 build days | Once |
| Qualitative squad confidence | Squad rates their confidence in the model (1–5) | ≥4 by session 4 | Per session |
| Enabling Team intervention rate | How often the squad needs Enabling Team support | Declining from session to session | Per session |

---

## Session Metrics Log

| Session | Date | Brief | Shipped? | Mode 2 Calls | Mode 3 Calls | Sign-Off | Prompt Reuse % |
|---------|------|-------|---------|-------------|-------------|---------|----------------|
| 1 | — | — | — | — | — | — | — |
| 2 | — | — | — | — | — | — | — |
| 3 | — | — | — | — | — | — | — |
| 4 | — | — | — | — | — | — | — |
| 5 | — | — | — | — | — | — | — |

---

## Anti-Goals

What this squad should never optimise for:

- **Speed at the cost of quality.** Shipping fast is only valuable if it passes Triple Sign-Off. Rushed output that requires post-session fixing is not faster — it's slower.
- **Coverage over completeness.** One feature fully done is better than three features half-done. The squad should always finish what they start before taking on more.
- **Agent output without human judgement.** The squad doesn't accept agent output because it looks plausible. They accept it because it meets the acceptance criteria.
- **Scope expansion mid-session.** If it wasn't in the brief, it doesn't get built today. It goes in the next brief.

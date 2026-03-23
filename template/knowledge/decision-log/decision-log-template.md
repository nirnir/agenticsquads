# Decision Log

A running record of significant decisions made by the squad. Decisions are logged here so future squad members, agents, and the Enabling Team can understand why things are the way they are — not just what was decided.

---

## How to Use This Log

Add an entry whenever the squad makes a decision that:
- Affects how agents are prompted or constrained
- Changes the technical approach to a feature
- Modifies scope mid-build day
- Overrides a default from the template or OS
- Will be confusing to future squad members without context

You do not need to log every decision. Log the ones that would be hard to reverse-engineer from the codebase or files alone.

---

## Decision Entry Format

```
## [Decision Title] — [YYYY-MM-DD]

**Context:** [What situation created the need for this decision?]
**Options considered:** [What alternatives were evaluated?]
**Decision:** [What was decided?]
**Reason:** [Why this option over the others?]
**Consequences:** [What does this decision mean for future work? What becomes easier? What becomes harder?]
**Owner:** [PM / Designer / Developer / Enabling Team]
**Status:** Active / Superseded by [link to newer decision]
```

---

## Decision Log

*Add entries below. Most recent at the top.*

---

## [Decision Title] — [YYYY-MM-DD]

**Context:** [What situation created the need for this decision?]

**Options considered:**
- Option A: [description]
- Option B: [description]
- Option C: [description]

**Decision:** [What was decided?]

**Reason:** [Why this option over the others?]

**Consequences:**
- [What becomes easier because of this decision?]
- [What becomes harder or more constrained?]
- [What must be revisited if conditions change?]

**Owner:** [PM / Designer / Developer]
**Status:** Active

---

## Architectural Decision Records (ADRs)

Technical architectural decisions that affect the codebase long-term should be written as ADRs and placed in `knowledge/decision-log/adr/`. Use the format above with an additional section:

```
**Impact on constraint-brief.md:** [Any rules that should be added to the constraint brief as a result of this decision]
```

ADRs are never deleted. When superseded, they are marked "Superseded by [ADR-XXX]" and kept for historical context.

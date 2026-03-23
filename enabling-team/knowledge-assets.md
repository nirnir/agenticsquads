# Knowledge & Assets

**Type:** Enabling Team
**Time commitment:** 30–50%

---

## Role Summary

Knowledge & Assets makes sure squads have the enterprise context they need to build the right thing — not just the technically correct thing.

This role ingests enterprise knowledge (strategic documents, competitive analysis, research, product specs, Sodexo decks, market data) and routes the relevant pieces to squads based on what they're building. A squad building the Concierge module shouldn't have to hunt for Circles integration documentation — it should be in their context before the build session starts.

The goal is that agents produce output informed by the full picture of the business, not just the feature brief.

---

## Core Responsibilities

### Enterprise Knowledge Ingestion
- Identify and collect enterprise knowledge that is relevant to squads' work
- Examples: company strategy decks, product documentation, competitive analysis, user research, market reports, brand guidelines, compliance requirements, integration specifications
- Convert raw documents into agent-readable format (structured markdown with metadata headers)
- Store in `template/knowledge/enterprise/` with correct topic tags and source attribution

### Knowledge Routing
- Review each squad's active brief at the start of each week
- Match enterprise knowledge files to the brief's topic area
- Add matched files to the squad's context load for their build sessions
- Notify the squad PM of what has been added and why

### Knowledge Maintenance
- Keep enterprise knowledge files current — outdated context is worse than no context
- Archive superseded documents (never delete; they're historical record)
- Update topic tags as squads' focus areas evolve
- Flag to squads when a knowledge file they've relied on has been updated

### Asset Management
- Maintain a library of reusable assets that squads can reference: UI screenshots, brand assets, example outputs, approved copy blocks
- Coordinate with the Designer on design asset accessibility for squads
- Ensure agents can access assets they need through the approved context load mechanism

### Cross-Squad Knowledge Sharing
- When one squad's retrospective contains learnings relevant to another squad, route that learning to the relevant team
- When one squad produces a knowledge artefact (research synthesis, decision log entry, architectural learning) that generalises, promote it to the shared enterprise knowledge folder

---

## One-Time Setup Tasks

| Task | When | Notes |
|------|------|-------|
| Audit existing enterprise knowledge | Before first squad | What do we already have that's relevant? |
| Create knowledge folder structure | Before first squad | `template/knowledge/enterprise/` subfolder hierarchy |
| Define topic tag taxonomy | Before first squad | Standardise tags so routing is consistent |
| Identify knowledge gaps | Before first squad | What do squads need that doesn't exist yet? |
| Set up intake process | Before first squad | How do new documents get submitted for ingestion? |

---

## Ongoing Tasks

| Task | Cadence | Notes |
|------|---------|-------|
| Brief review + knowledge routing | Weekly (Monday) | Before build days; review briefs, route knowledge |
| New document intake | As they arrive | Ingest, tag, store, and notify relevant squads |
| Knowledge currency check | Monthly | Are all active enterprise knowledge files still current? |
| Cross-squad routing review | Weekly (Friday) | After retros: what learnings should be shared? |
| Asset library update | As needed | New examples, new approved assets |

---

## Knowledge Quality Standards

**Every enterprise knowledge file must have:**
- Source (where it came from)
- Date (when it was created and last updated)
- Topic tags (so routing matches it to the right briefs)
- Relevance note (one sentence on why agents should read this)

**A knowledge file is not useful if:**
- It's outdated (more than 6 months old without a review date)
- It has no topic tags (can't be routed)
- It's in a format agents can't process (e.g., raw PowerPoint, scanned PDF without OCR)
- Its provenance is unclear (agents should know whether to trust it)

---

## What Knowledge & Assets Does NOT Do

- Make decisions about what squads build (that's the PM's job)
- Write feature briefs or acceptance criteria
- Attend build sessions (knowledge is routed before the session, not during)
- Own the prompt library (that belongs to individual squads and is maintained by the Developer)
- Replace a squad's own research — enterprise knowledge supplements squad work, it doesn't replace it

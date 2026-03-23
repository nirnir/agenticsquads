# Enterprise Knowledge

This folder holds enterprise-level intelligence that is routed to squads based on relevance to their current brief. It is maintained by the Knowledge & Assets role on the Enabling Team.

---

## What Belongs Here

Enterprise knowledge is any material that gives agents accurate, up-to-date context about the business, market, or technical environment — beyond what's in the squad's own context files.

| Type | Examples | Update Frequency |
|------|----------|-----------------|
| Company strategy | Strategic plans, OKRs, annual priorities | Quarterly |
| Market research | Competitive landscape, analyst reports, user research | As produced |
| Product documentation | Architecture diagrams, API docs, technical specs | On change |
| Brand & guidelines | Brand guidelines, tone of voice, design principles | As updated |
| Process documentation | Procurement rules, compliance requirements, SOPs | As updated |
| Historical decisions | ADRs, post-mortems, lessons learned | On decision |

---

## Folder Structure

```
knowledge/enterprise/
├── README.md                    ← this file
├── strategy/                    ← company strategy, OKRs, priorities
├── market/                      ← competitive analysis, research, trends
├── product/                     ← architecture, APIs, technical documentation
├── brand/                       ← brand guidelines, tone, visual standards
├── process/                     ← procurement, compliance, legal requirements
└── decisions/                   ← architectural decision records, post-mortems
```

---

## How to Add Knowledge

1. Place the file in the appropriate subfolder
2. Add a summary entry in the subfolder's `INDEX.md` (create one if it doesn't exist)
3. Tag the file with relevant squad topics so the routing layer can match it to briefs
4. Include the date and source in the file header

**File header format:**
```
---
source: [origin of this document]
date: [YYYY-MM-DD]
topics: [comma-separated topic tags, e.g. "concierge, employee-app, circles-integration"]
relevance: [one sentence on why this is useful for agents]
---
```

---

## How Knowledge Gets Routed to Squads

The Knowledge & Assets role reviews each squad's active brief at the start of every week and identifies which enterprise knowledge files are relevant. Those files are added to the squad's context load for their build sessions.

Squads do not access this folder directly during a build session — they only see the files that have been explicitly routed to them.

---

## Knowledge Quality Standards

Enterprise knowledge is only as useful as it is accurate. Apply these standards:

- **Dated:** Every file must have a creation and last-updated date
- **Sourced:** Every file must reference where the information came from
- **Scoped:** Every file should have a clear topics tag so routing works
- **Maintained:** Outdated files must be updated or archived — never left to become misleading

An agent that reads stale enterprise knowledge will produce confident but wrong output. Maintenance is not optional.

---

## Archiving

When a knowledge file is superseded, move it to a `_archive/` subfolder with a note explaining what replaced it. Do not delete historical knowledge — it provides context for decisions made in the past.

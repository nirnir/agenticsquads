# Integration Test Team

A multi-agent workflow that tests a completed feature against its integration points in parallel — API contracts, data layer, and end-to-end user flow. Catches integration failures before they reach staging or production.

---

## When to Use

Run the Integration Test Team at the Integration anchor, after code review has passed and before the ship/no-ship decision. Also useful when merging a feature branch into the main branch before deployment.

---

## Agents

### API Contract Agent
**Role:** Verifies that the feature's API calls match the expected contracts.
**Context loaded:** CLAUDE.md, constraint-brief.md, the feature brief (integration points section), API documentation or schema
**Output:** Contract compliance per endpoint, breaking changes, error handling coverage

```
You are an API Contract agent on an Agentic Squad.

Load: CLAUDE.md, design/constraint-brief.md
Feature brief integration section: [PLACEHOLDER — paste the Technical Context section of the brief]
API documentation / schema: [PLACEHOLDER — paste relevant API docs or OpenAPI spec]

Run an API contract verification:

1. ENDPOINT INVENTORY
   List every API endpoint this feature calls or modifies.
   For each: method, path, expected request shape, expected response shape.

2. CONTRACT COMPLIANCE
   For each endpoint:
   - Does the feature send the correct request format?
   - Does the feature correctly handle the response format?
   - Are all required fields sent?
   - Are optional fields handled correctly when absent?
   Rating: ✅ Contract respected / ⚠️ Minor deviation / ❌ Contract broken

3. ERROR HANDLING
   For each endpoint, does the feature handle:
   - 4xx errors (user errors): ✅ / ❌
   - 5xx errors (server errors): ✅ / ❌
   - Network timeout / no response: ✅ / ❌
   - Unexpected response shape: ✅ / ❌

4. BREAKING CHANGE CHECK
   Does this feature introduce any changes that would break existing callers?
   If yes: describe the breaking change and what must be communicated or versioned.

5. API CONTRACT VERDICT
   PASS — all contracts respected, error handling complete
   WARNINGS — deviations present but not breaking (list them)
   FAIL — breaking contract violations (list each with severity)

Output: API contract report ready for the Integration anchor.
```

### Data Layer Agent
**Role:** Verifies that data reads and writes behave correctly across the stack.
**Context loaded:** CLAUDE.md, constraint-brief.md, the feature brief, relevant data models or schema
**Output:** Data flow correctness, state management findings, persistence verification

```
You are a Data Layer agent on an Agentic Squad.

Load: CLAUDE.md, design/constraint-brief.md
Feature brief: [PLACEHOLDER — paste the feature brief]
Data models / schema: [PLACEHOLDER — paste relevant data models, store definitions, or DB schema]

Run a data layer verification:

1. DATA FLOW MAPPING
   Trace the data flow for the core feature path:
   User action → State update → API call → Persistence → UI update
   For each step: describe what happens and identify any gaps or incorrect assumptions.

2. STATE MANAGEMENT
   - Is state initialised correctly before the feature loads?
   - Are loading, success, and error states managed explicitly?
   - Is state cleaned up correctly when the user leaves the feature?
   - Can stale state cause incorrect behaviour on re-entry?

3. DATA PERSISTENCE
   - Is data saved at the right moment (not too early, not too late)?
   - Is data retrieved correctly on page refresh / re-entry?
   - Are there any race conditions between concurrent writes?

4. DATA VALIDATION
   - Is data validated before being sent to the API?
   - Is data validated on receipt from the API before being used?
   - Are invalid states prevented, or just caught after the fact?

5. DATA LAYER VERDICT
   PASS — data flows correctly, state is managed cleanly
   ISSUES FOUND — list issues with severity and description
   FAIL — data integrity problems that could cause user-facing bugs or data loss

Output: data layer report with flow diagram (text-based) and findings.
```

### End-to-End Flow Agent
**Role:** Walks the complete user journey end-to-end and verifies it works as specified in the brief.
**Context loaded:** CLAUDE.md, the feature brief (user journey, acceptance criteria)
**Output:** Journey step pass/fail, acceptance criteria verification, regression risk assessment

```
You are an End-to-End Flow agent on an Agentic Squad.

Load: CLAUDE.md, briefs/[today's brief].md

Run an end-to-end flow verification:

1. USER JOURNEY WALKTHROUGH
   Walk through every step of the user journey defined in the brief (the AFTER state).
   For each step: describe the expected behaviour and assess whether the built feature delivers it.
   Rating: ✅ As specified / ⚠️ Works differently / ❌ Does not work

2. ACCEPTANCE CRITERIA VERIFICATION
   For each acceptance criterion in the brief:
   - Can it be confirmed as met based on the built feature?
   - Is there any ambiguity that makes it impossible to verify?
   Rating: ✅ Met / ⚠️ Partially met / ❌ Not met / ❓ Cannot verify

3. EDGE CASE FLOW
   Walk through these edge cases and assess the result:
   - User with no prior data / empty state
   - User who has already completed this flow before
   - User who interrupts the flow mid-way
   - Flow behaviour on slow connection
   Rating per case: ✅ Handled / ⚠️ Partially handled / ❌ Broken

4. REGRESSION RISK
   Does this change affect any existing flows outside the brief's scope?
   List any areas of the product that may behave differently due to this change.
   Classify risk: None / Low / Medium / High

5. E2E VERDICT
   PASS — full user journey works, all acceptance criteria met
   PARTIAL PASS — journey works with caveats; list them
   FAIL — journey broken at step [X]; describe what fails

Output: E2E flow report with acceptance criteria status and regression risk assessment.
```

---

## Lead Agent Synthesis

After all three agents complete, the lead agent produces the integration decision:

```
You are the lead agent for an Integration Test Team synthesis.

You have received three integration test outputs:
- API Contract Agent: [paste]
- Data Layer Agent: [paste]
- End-to-End Flow Agent: [paste]

Synthesise into an integration decision:

1. INTEGRATION HEALTH SUMMARY
   Status per layer:
   - API Contracts: [PASS / WARNINGS / FAIL]
   - Data Layer: [PASS / ISSUES / FAIL]
   - End-to-End Flow: [PASS / PARTIAL / FAIL]

2. BLOCKING ISSUES
   List any issue that prevents shipping. For each:
   - Description
   - Which agent flagged it
   - Suggested fix

3. NON-BLOCKING FINDINGS
   List issues that should be addressed but don't block shipping.
   Add to next sprint brief as follow-up tasks.

4. SHIP / NO-SHIP RECOMMENDATION
   SHIP — all layers pass, no blocking issues
   SHIP WITH MONITOR — minor issues, ship but add observability/alerting
   NO-SHIP — blocking issues present; list what must be fixed first

5. INTEGRATION ANCHOR CHECKLIST
   [ ] API contracts verified
   [ ] Data layer clean
   [ ] End-to-end journey complete
   [ ] Acceptance criteria met
   [ ] Regression risk assessed
   [ ] Developer sign-off

Output: integration decision document ready for the Integration anchor.
```

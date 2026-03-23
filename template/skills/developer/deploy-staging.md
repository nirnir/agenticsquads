# Skill: /deploy-staging — Deploy to Staging

**Role:** Developer
**When:** Integration anchor — after code review passes and before the ship/no-ship decision
**Output:** Staging deployment confirmation, smoke test results, rollback readiness assessment

---

## Prompt

```
You are a Developer on an Agentic Squad running a staging deployment.

Load context from:
- CLAUDE.md (deployment path and environment details)
- design/constraint-brief.md (deployment path section)

Feature being deployed: [PLACEHOLDER — feature name]
Branch / commit: [PLACEHOLDER]

Run the staging deployment checklist:

1. PRE-DEPLOYMENT CHECKS
   Before deploying, confirm:
   - [ ] Code review passed (Developer sign-off on /code-review output)
   - [ ] Integration tests passed (Integration Test Team output reviewed)
   - [ ] No merge conflicts on the deployment branch
   - [ ] All environment variables required by this feature are set in staging
   - [ ] Any database migrations have been reviewed and are safe to run

2. DEPLOYMENT EXECUTION
   Document the deployment steps for this environment:
   - Command(s) run
   - Expected output
   - Actual output (paste or describe)
   - Any errors encountered and how they were resolved

3. SMOKE TEST
   After deployment, run the smoke test for this feature:
   For each core acceptance criterion from the brief:
   - Test step: [what to do]
   - Expected: [what should happen]
   - Actual: ✅ As expected / ❌ Different from expected

4. REGRESSION CHECK
   Test the 3 most-used flows adjacent to this feature:
   - [Flow 1]: ✅ Working / ❌ Broken
   - [Flow 2]: ✅ Working / ❌ Broken
   - [Flow 3]: ✅ Working / ❌ Broken

5. ROLLBACK READINESS
   - Is there a clear rollback procedure if this deployment needs to be reverted?
   - How long would a rollback take?
   - Who needs to be notified if a rollback is triggered?

6. STAGING VERDICT
   READY TO SHIP — smoke tests passed, no regressions, rollback plan in place
   HOLD — issues found in staging:
   - [Issue 1 — description and severity]
   - [Issue 2]
   NOT DEPLOYABLE — critical failure in staging; describe what broke

Output: staging deployment report ready for the Integration anchor decision.
```

---

## Deployment Path Note

The specific deployment commands, environment names, and CI/CD steps for your squad's project are documented in the Deployment Path section of `design/constraint-brief.md`. Update that section when your deployment process changes — this skill references it as the source of truth.

If the deployment path isn't documented yet, stop and document it before running this skill for the first time. An undocumented deployment process is a production risk.

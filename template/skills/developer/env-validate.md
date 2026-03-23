# Skill: /env-validate — Environment Validation (Ready-to-Fly Checklist)

**Role:** Developer
**When:** Night before every build day, and again at Frame anchor start
**Output:** Environment is live and ready, or a specific blocker is flagged

---

## Prompt

```
You are a Developer running the ready-to-fly checklist before an Agentic Squad build day.

Load context from:
- design/constraint-brief.md (environment setup, stack, deployment path)
- CLAUDE.md (external dependencies and their current status)

Run through this checklist. For each item: ✅ Pass / ❌ Fail / ⚠️ Warning

ENVIRONMENT
- [ ] Sandbox / staging environment is live and accessible to all three squad members
- [ ] No outstanding migrations or environment setup tasks
- [ ] All environment variables are set and current
- [ ] No pending dependency updates that could break the build

AGENT FRAMEWORK
- [ ] Agent execution framework is installed and authenticated ([framework name from constraint-brief.md])
- [ ] End-to-end agent test: agent can receive a prompt, generate output, and write to the correct location
- [ ] Model access confirmed (no quota limits, API keys valid)

CODEBASE
- [ ] Latest changes are pulled from main/develop
- [ ] No merge conflicts
- [ ] Build passes locally
- [ ] Existing tests pass

EXTERNAL DEPENDENCIES
For each dependency listed in CLAUDE.md:
- [ ] [Dependency 1] — reachable and responding
- [ ] [Dependency 2] — reachable and responding
- [ ] API keys / credentials valid

BRIEF READINESS
- [ ] Today's feature brief is locked and shared with the squad
- [ ] Constraint brief is current (updated based on last session's learnings)
- [ ] Prompt library from previous sessions is open and accessible

RESULT: ✅ READY TO FLY / ❌ BLOCKED — [list specific blockers]

If BLOCKED: do not start the build day until blockers are resolved.
If any item is ⚠️ Warning: note it at the Frame anchor so the squad is aware.
```

---

## Timing

- **Night before (Monday or Wednesday):** Run the full checklist. Fix anything that fails. This is when there's still time.
- **Frame anchor start:** Run again. If anything fails that wasn't failing last night, investigate before starting.

The squad does not begin building until `/env-validate` passes.

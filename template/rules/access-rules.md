# Access Rules

> Access rules define what agents can read, write, and execute. They are the technical boundary of the scope fence. Violation of access rules is treated as a constraint violation and triggers an immediate trust level downgrade.

---

## Rule Categories

### Read Access
Files an agent may read during a session.

**Always allowed to read:**
- Everything in the squad's `/teams/{squad-name}/` folder
- Files explicitly added to the agent's context load for this session

**Read with caution (log access):**
- Files in other teams' folders (only when explicitly sharing knowledge between squads)
- Enterprise knowledge files routed by the Knowledge & Assets role

**Never read:**
- Files outside the repository
- Environment files (`.env`, `.env.*`) — use environment variable access through code only
- Other teams' constraint briefs (may create conflicting constraint assumptions)

---

### Write Access
Files an agent may create or modify.

**Allowed to write:**
- Files within the feature scope defined in the current brief
- New files in directories the brief explicitly names
- Test files corresponding to code being written

**Never write:**
- `CLAUDE.md` — the Developer writes this at Wrap, not the agent
- `design/constraint-brief.md` — the Developer writes this after the Retro, not the agent
- Any file in the `/template` directory
- Configuration files (`.eslintrc`, `tsconfig.json`, `package.json`, etc.) unless explicitly tasked
- Database schema or migration files without explicit developer review at Level 1 trust

---

### Execute Access
Commands and scripts an agent may run.

**Allowed to execute:**
- Test runners for the project's test suite
- Linting and formatting scripts defined in `package.json` or equivalent
- Build commands for the current environment

**Never execute:**
- Deployment scripts (staging or production) — these are always run by the Developer
- Database migration commands — Level 1 trust only, with Developer review
- Scripts that modify environment variables
- Any command that requires elevated permissions (sudo, admin, etc.)

---

## Multi-Tenant Access Rules

When a squad's work involves multi-tenant data (multiple client organisations in the same system):

- Agents must never write queries without tenant-scoping unless explicitly building tenant-agnostic infrastructure
- No test using production tenant IDs
- No hardcoded tenant identifiers — always use variables
- Data access patterns must be reviewed against the multi-tenancy section of the constraint brief

---

## Inter-Squad Knowledge Sharing

Squads may share knowledge with other squads through the Enabling Team's Knowledge & Assets role. Direct squad-to-squad file access is not permitted.

To share a prompt, constraint, or learning with another squad:
1. Add it to `knowledge/prompt-library/` or `knowledge/retrospectives/` with a clear tag
2. Notify the Knowledge & Assets role
3. The Knowledge & Assets role routes it to the appropriate squad

---

## Access Violation Response

If an agent attempts to access a file or execute a command outside these rules:

1. **Stop the task immediately** — do not allow the agent to continue
2. **Log the violation** — add a note to CLAUDE.md under "Known Agent Behaviours to Watch"
3. **Add a constraint rule** — add a specific rule to `constraint-brief.md` preventing this access
4. **Downgrade trust level** — the task type drops one trust level
5. **Assess impact** — did the agent actually access or modify something it shouldn't have? If yes, assess and remediate.

---

## Emergency Access Suspension

If an agent produces output that suggests it has modified files outside its scope, the Developer has authority to suspend the agent session immediately and revert any uncommitted changes.

The PM documents the suspension and root cause in CLAUDE.md. The squad does not continue the session until the root cause is understood.

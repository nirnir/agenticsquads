# Shared Vocabulary

> These definitions are shared across all roles and all agents. Agents should use these terms precisely. When a squad member uses one of these terms, it means exactly what is defined here — not approximately.

---

## Core Terms

**Squad**
The three-person unit: one PM, one Designer, one Developer. All three must be present for a build day to begin. The squad is synchronous on live build days only.

**Build Day**
A live, synchronous session (Tuesday or Thursday) where the full squad works together from session open to Wrap anchor. The output of a build day is one shippable feature deployed to staging with triple sign-off.

**Offline Day**
Monday, Wednesday, or Friday. Each role works independently. The squad does not meet. Offline days exist to make build days possible.

**Brief**
A structured document written by the PM that defines a single feature: the problem, the user, the acceptance criteria, the explicit out-of-scope, and the prompt scaffolding. A brief is locked before the build day begins. It does not change after the Frame anchor.

**Prompt Plan**
The output of the Frame anchor. A shared, ordered list of prompts the squad will run that day, with ownership assigned. Agreed by all three roles at Frame. Not changed after Frame closes.

**Skill**
A reusable, pre-built command that loads context automatically and executes a defined workflow. Skills replace ad-hoc prompting for repeatable tasks.

**Agent**
An AI system delegated a scoped task with defined inputs, constraints, and expected outputs. Agents do not make scope or design decisions — they execute within a defined fence.

**Scope Fence**
The explicit boundary of an agent's task. Anything outside the fence is not the agent's job. If the agent produces output outside the fence, it flags the drift rather than continuing.

**Constraint Brief**
A document (owned by the Developer) that defines the technical rules every agent must follow during a session: approved libraries, forbidden patterns, security rules, file access boundaries, deployment path.

**Prompt Library**
The accumulated collection of prompts that have worked well for this squad, tagged and organised for reuse. The prompt library grows each session. A squad in session 10 should be drawing heavily from it.

**Decision Log**
A running record of significant decisions made during build days — what was decided, why, and by whom. Prevents the squad from re-debating the same questions.

---

## Mode Calls

**Mode 1**
Normal operation. Agent produces output that meets the brief. Squad accepts and continues.

**Mode 2**
Manual correction. The agent produced output that misses — the squad corrects it manually. Used for first occurrences or one-off mistakes. Developer or squad member edits directly.

**Mode 3**
Upstream tuning. The agent is producing the same type of miss repeatedly. Rather than correcting each instance (Mode 2), the squad tunes the prompt, context, or system upstream so future outputs are correct. Developer leads Mode 3; PM documents what changed and why.

---

## Anchor Points

**Frame**
Session start anchor (30–60 min). PM presents the brief. Squad decomposes it into agents, skills, and constraints. Output: locked prompt plan with ownership assigned.

**Proof**
Midday anchor (~120 min into session). Single question: does the core feature work yet? Not polished — functionally demonstrating the central user action.

**Integration**
One hour before session close (30–45 min). Developer-led. Ship/don't-ship call is made here. Anything not reviewed at Integration does not ship today.

**Wrap**
Session close (20–30 min). Triple Sign-Off. Learning capture. CLAUDE.md updated. Deploy to sandbox/dev environment.

---

## Sign-Off

**Triple Sign-Off**
Required before anything moves to Done. All three:
- **PM** confirms intent was met (acceptance criteria satisfied)
- **Designer** confirms experience holds (UX standard met)
- **Developer** confirms it's deployable and technically clean (code quality, constraint brief compliance)

One missing sign-off means the work stays in review. There are no exceptions.

---

## Delivery States

**In Progress** — actively being built during a build day

**In Review** — at an anchor point, awaiting sign-off or decision

**Done** — Triple Sign-Off achieved, deployed to staging, documented

**Back to Board** — did not close at Wrap; returned to backlog without carrying into the next day

> "Back to Board" is not failure. A build day that closes cleanly with one feature on staging is a success, even if a second feature went back to the board.

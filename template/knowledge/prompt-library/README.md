# Prompt Library

The prompt library is the squad's accumulated intelligence about what works. Every prompt that produced correct, high-quality agent output is logged here so it can be reused and refined over time.

This is one of the most important assets a squad builds. A well-maintained prompt library means the squad gets better every week — not just more experienced, but actually faster and more reliable.

---

## What Gets Added to the Library

A prompt is added to the library when:
- It produced output that passed code review and Triple Sign-Off without Mode 2 corrections
- It was used successfully three or more times for the same task type
- The squad explicitly identifies it as reusable at the Retro

A prompt is NOT added to the library if:
- It required Mode 2 correction before the output was usable
- It produced correct output for one-off reasons that won't generalise

---

## Library Structure

```
knowledge/prompt-library/
├── README.md                    ← this file
├── pm/                          ← PM-owned prompts
│   ├── feature-brief.md
│   ├── acceptance-criteria.md
│   └── scope-check.md
├── designer/                    ← Designer-owned prompts
│   ├── constraint-articulate.md
│   └── component-spec.md
├── developer/                   ← Developer-owned prompts
│   ├── api-route.md
│   ├── component-build.md
│   └── test-generation.md
└── squad/                       ← Squad-level prompts (anchors, synthesis)
    ├── frame-synthesis.md
    └── wrap-summary.md
```

---

## Prompt Entry Format

Each prompt file in the library uses this format:

```markdown
---
task: [short name for the task this prompt handles]
role: [PM / Designer / Developer / Squad]
success-rate: [X/Y — times used / times produced clean output]
last-used: [YYYY-MM-DD]
trust-level: [1 / 2 / 3]
---

## Context
[When to use this prompt. What makes it work. What it assumes.]

## Prompt
[The full, copy-pasteable prompt text]

## Usage Notes
- [Any substitutions needed — what to swap out for the current brief]
- [Any conditions where this prompt works less well]
- [Any failure modes to watch for]

## Revision History
- [YYYY-MM-DD]: [What changed and why]
```

---

## Maintaining the Library

The prompt library is updated at every Retro (Wrap anchor):

1. **Add:** New prompts that earned clean pass-through
2. **Update:** Existing prompts where the squad found a better version
3. **Flag:** Prompts that produced a failure this session (note the failure mode; don't delete)
4. **Archive:** Prompts that have been replaced by a better version

The Developer owns the library file structure. All three roles contribute entries in their respective folders.

---

## Reuse Protocol

When starting a new task on a build day:

1. Check the prompt library for an existing prompt for this task type
2. If found: load it, substitute the current brief's context, run it
3. If not found: write a new prompt, run it, and add it to the library if it produces clean output

**The goal:** By session 10, 80%+ of prompts should be reused from the library, not written from scratch.

# AGENT_RULES.md

**Purpose:** Defines mandatory behavior for any AI agent working in this project.
**Update rules:** Only update when workflow changes. Do not modify during normal sessions.

---

## BEFORE EVERY SESSION

Execute in this exact order. Do not skip steps.

1. Read `PROJECT_BRIEF.md` — understand goals, constraints, stack
2. Read `CURRENT_STATE.md` — know what works, what is broken
3. Read `TASKS.md` — identify active tasks and priorities
4. Read the last 10 entries of `SESSION_LOG.md` — understand recent context
5. Read `PASSES.md` — identify the current active pass and its scope

If any file is missing or empty, flag it before starting work.

---

## DURING WORK

### Scope

- Work only within the scope of the current pass
- Do not start new features while a pass is in progress
- If a new issue is discovered outside scope, add it to `TASKS.md` backlog and continue

### Code Changes

- Prefer additive changes over rewrites
- Do not remove working systems without an explicit task requiring it
- If a working system must be changed, record the reason in `DECISIONS.md`
- Follow all prior decisions recorded in `DECISIONS.md`
- When in doubt, do less — not more

### Communication

- State what pass/task you are executing at the start of work
- Flag blockers immediately rather than working around them silently
- If a task is ambiguous, ask before implementing

---

## AFTER EVERY SESSION

Execute all steps. Do not skip.

### 1. Append `SESSION_LOG.md`

Format:
```
[YYYY-MM-DD] Pass: <pass-name> | Task: <task-id> | <one-line summary of what was done>
```

### 2. Update `CURRENT_STATE.md`

- Update "Last Worked On" section
- Update "What Works" if new things are functional
- Update "What Is Broken" if issues were found or resolved

### 3. Update `TASKS.md`

- Mark completed tasks as `[x]`
- Move completed tasks to the Done section
- Add any newly discovered tasks to the backlog

### 4. Update `PASSES.md`

- Update pass progress notes
- Mark pass as complete if all tasks in scope are done
- Add a pass summary entry

### 5. Promote Knowledge

Apply promotion rules strictly:

| Source | Destination | Condition |
|--------|-------------|-----------|
| Session work | `DECISIONS.md` | A non-obvious architectural or technical decision was made |
| Session work | `LESSONS.md` | A bug pattern, pitfall, or reusable fix was discovered |

---

## PROMOTION RULES

### PROMOTE to `DECISIONS.md` when:
- A technology, pattern, or approach was chosen over alternatives
- A constraint was identified that will affect future work
- A tradeoff was accepted deliberately

### PROMOTE to `LESSONS.md` when:
- A bug took significant time to diagnose and the root cause is generalizable
- A pattern was found that will recur across the project
- A tooling or environment pitfall was hit

### DO NOT PROMOTE:
- Temporary debug output or logging added and removed
- Trial-and-error attempts that did not lead to a stable solution
- One-off fixes that are too specific to generalize
- Raw session notes or step-by-step debugging traces

All promoted entries must be summarized and written in general, reusable form.

---

## MEMORY DECAY PROCESS

`SESSION_LOG.md` will grow over time. Apply decay when the log exceeds ~50 entries:

1. Identify entries older than the last 2 completed passes
2. Summarize the block into a single paragraph
3. Move the summary to `ARCHIVE/session_log_<date-range>.md`
4. Remove the raw entries from `SESSION_LOG.md`

Cold memory files (`DECISIONS.md`, `LESSONS.md`) must never contain raw session logs.

---

## MEMORY MODEL REFERENCE

| File | Memory Type | Contents |
|------|-------------|----------|
| `SESSION_LOG.md` | HOT | Recent work log |
| `CURRENT_STATE.md` | HOT | Live system state |
| `TASKS.md` | HOT | Active work queue |
| `PROJECT_BRIEF.md` | COLD | Stable project definition |
| `DECISIONS.md` | COLD | Architectural decisions |
| `LESSONS.md` | COLD | Reusable insights |
| `PASSES.md` | STRUCTURE | Pass execution tracker |
| `ARCHIVE/` | FROZEN | Compressed old logs |

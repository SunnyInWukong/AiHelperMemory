# PASSES.md

**Purpose:** Defines and tracks the structured development cycle. Each pass is a focused, scoped unit of work.
**Update rules:** Update after every session. Add a summary when a pass completes. Never modify completed pass records.

---

## What Is a Pass?

A pass is a **focused development cycle** with a defined scope and exit condition.

Rules:
- One pass is active at a time
- A pass has a clear goal expressible in one sentence
- A pass is complete when all tasks in its scope are done and verified
- Passes are additive — each pass builds on the last without breaking what exists
- Scope creep within a pass is not allowed — new work goes to the backlog

---

## Naming Passes

Use lowercase kebab-case. Name should describe what the pass accomplishes.

**Pattern:** `<area>-<outcome>`

Good names:
- `setup` — initial scaffolding
- `auth-foundation` — core auth system built
- `db-schema-v1` — first stable database schema
- `api-crud-users` — CRUD endpoints for users
- `perf-query-optimization` — targeted query performance work
- `bugfix-login-edge-cases` — focused bug fixing pass

Avoid:
- `improvements` (too vague)
- `misc` (not a pass — put items in backlog)
- `v2` (use a meaningful descriptor)

---

## Pass Scope Definition

Before starting a pass, define:

```
Pass: <pass-name>
Goal: <one sentence — what will be true when this pass is done>
Scope: <bullet list of tasks included>
Out of scope: <things explicitly excluded>
```

---

## Active Pass

```
Pass: setup
Goal: ai_memory scaffold initialized and ready to use
Scope:
  - Create all template files
  - Populate with format and examples
Out of scope:
  - Any project-specific content
Status: in progress
Started: YYYY-MM-DD
```

---

## Pass Summary Format

When a pass completes, append a summary block:

```
### [Pass] <pass-name>
**Dates:** YYYY-MM-DD → YYYY-MM-DD
**Goal:** <original goal>
**Outcome:** <what was actually delivered — one sentence>
**Tasks completed:** T-XXX, T-XXX, T-XXX
**Decisions made:** D-XXX (if any)
**Lessons captured:** L-XXX (if any)
**Notes:** <anything worth knowing for the next pass>
```

---

## Completed Passes

> Append summaries below as passes complete.

---

## Example Completed Pass (remove before use)

### [Pass] setup
**Dates:** 2025-10-28 → 2025-10-28
**Goal:** Initialize project structure and dev tooling
**Outcome:** TypeScript project with linting, formatting, and CI pipeline configured
**Tasks completed:** T-001, T-002
**Decisions made:** D-001 (Fastify over Express)
**Lessons captured:** none
**Notes:** Node version must stay pinned at 20.x — see CURRENT_STATE.md environment notes.

---

### [Pass] auth-foundation
**Dates:** 2025-11-01 → 2025-11-05
**Goal:** Working JWT authentication with login, token issuance, and validation
**Outcome:** Login endpoint functional; JWT middleware validates all protected routes; 12 integration tests passing
**Tasks completed:** T-003, T-004, T-007
**Decisions made:** D-002 (refresh tokens in DB)
**Lessons captured:** L-001, L-002, L-004
**Notes:** T-008 (rate limiting) was descoped — added to backlog as high priority for next pass.

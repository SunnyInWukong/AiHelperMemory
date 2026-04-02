# TASKS.md

**Purpose:** Tracks all work — active, queued, and done.
**Update rules:** Update after every session. Mark tasks done immediately when complete. Never delete tasks — move them to Done.

---

## Active Tasks

Tasks currently in progress. Limit to 1-3 at a time.

| ID | Task | Pass | Notes |
|----|------|------|-------|
| — | No active tasks | — | — |

**Example:**
| ID | Task | Pass | Notes |
|----|------|------|-------|
| T-004 | Implement refresh token rotation | auth-foundation | Depends on T-003 being merged |
| T-007 | Write integration tests for `/api/login` | auth-foundation | Use existing test fixture setup |

---

## Backlog

Queued work not yet started. Ordered by priority (high → low).

| ID | Task | Priority | Notes |
|----|------|----------|-------|
| T-001 | Initialize project structure | high | First task |

**Example:**
| ID | Task | Priority | Notes |
|----|------|----------|-------|
| T-008 | Add rate limiting to auth endpoints | high | Required before staging deploy |
| T-009 | Improve error messages for validation failures | medium | UX polish |
| T-012 | Investigate ARM Docker build failure | low | Not blocking anything |

---

## Blocked

Tasks that cannot proceed and why.

| ID | Task | Blocker |
|----|------|---------|
| — | None | — |

**Example:**
| ID | Task | Blocker |
|----|------|---------|
| T-010 | Deploy to staging | Staging environment is down — waiting on infra team |

---

## Done

Completed tasks. Do not delete — archive after 20+ entries accumulate.

| ID | Task | Completed | Pass |
|----|------|-----------|------|
| — | — | — | — |

**Example:**
| ID | Task | Completed | Pass |
|----|------|-----------|------|
| T-001 | Initialize project structure | 2025-10-28 | setup |
| T-002 | Configure TypeScript and linter | 2025-10-28 | setup |
| T-003 | Implement password hashing with bcrypt | 2025-11-01 | auth-foundation |

---

## Task ID Counter

Last used ID: `T-000`
Next ID: `T-001`

> Increment this when adding a new task.

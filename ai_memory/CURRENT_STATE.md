# CURRENT_STATE.md

**Purpose:** Snapshot of the system right now. The agent reads this before every session.
**Update rules:** Update after EVERY session. Replace outdated entries — do not accumulate stale state. This file describes NOW, not history.

---

## Last Worked On

> Date and brief description of the most recent session.

```
Date: YYYY-MM-DD
Pass: <pass-name>
Summary: <one sentence describing what was done>
```

**Example:**
```
Date: 2025-11-04
Pass: auth-foundation
Summary: Implemented JWT issuance and validation middleware; tests passing.
```

---

## What Works

List features/systems that are confirmed functional. Be specific.

- [ ] Nothing confirmed yet — project just initialized

**Example:**
- [x] User registration endpoint (`POST /api/users`)
- [x] JWT auth middleware (validates tokens, rejects expired)
- [x] Database connection pooling (stable under load test)
- [x] CI pipeline runs on push to `main`

---

## What Is Broken

List known issues. Include the symptom, not just the label.

- None known

**Example:**
- `POST /api/login` returns 500 when email contains special characters — not yet investigated
- WebSocket disconnects under high message frequency (>50msg/s) — suspected buffer issue
- Docker build fails on ARM — no fix scheduled yet

---

## Current Pass

> Which pass is actively in progress?

```
Pass: <pass-name>
Goal: <one sentence>
Status: not started | in progress | blocked | complete
```

---

## Environment Notes

> Anything unusual about the current dev environment that affects work.

- None

**Example:**
- Local DB requires manual migration before running tests (`npm run db:migrate`)
- Staging environment is currently down — do not depend on it for validation
- Node version must be pinned to 20.x; 21+ breaks the build

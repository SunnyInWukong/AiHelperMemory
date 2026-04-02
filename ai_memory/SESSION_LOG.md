# SESSION_LOG.md

**Purpose:** Chronological record of work done. Provides recent context for the agent at session start.
**Update rules:** Append one entry per session. Entries must be short (1-2 lines max). No explanations — just facts. When log exceeds ~50 entries, apply memory decay (see AGENT_RULES.md).

---

## Format

```
[YYYY-MM-DD] Pass: <pass-name> | Task: <task-id> | <what was done>
```

One line per session. If multiple tasks were touched, use multiple lines for that date.

---

## Log

> Entries are appended below, newest at the bottom.

```
[YYYY-MM-DD] Pass: setup | Task: T-001 | Initialized ai_memory scaffold; all template files created
```

---

## Example Entries (remove before use)

```
[2025-10-28] Pass: setup | Task: T-001 | Created folder structure, added base config files
[2025-10-28] Pass: setup | Task: T-002 | Configured TypeScript strict mode, ESLint, Prettier
[2025-11-01] Pass: auth-foundation | Task: T-003 | Implemented bcrypt password hashing, added unit tests
[2025-11-02] Pass: auth-foundation | Task: T-003 | Fixed salt rounds config not loading from env — now reads process.env.BCRYPT_ROUNDS
[2025-11-04] Pass: auth-foundation | Task: T-004 | JWT issuance working; validation middleware complete; all tests green
[2025-11-05] Pass: auth-foundation | Task: T-007 | Wrote 12 integration tests for /api/login; discovered special char bug in email field
```

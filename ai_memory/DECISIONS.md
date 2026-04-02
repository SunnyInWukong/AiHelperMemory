# DECISIONS.md

**Purpose:** Records major technical decisions and the reasoning behind them. Cold memory — stable and rarely changes.
**Update rules:** Add entries when a non-obvious choice is made. Never remove entries. If a decision is reversed, mark it as superseded and add a new entry explaining the change.

---

## Format

```
### [D-XXX] Title of Decision
**Date:** YYYY-MM-DD
**Status:** active | superseded by D-XXX
**Context:** Why this decision was needed.
**Decision:** What was chosen.
**Alternatives considered:** What was rejected and why.
**Consequences:** What this decision locks in or rules out.
```

---

## Decisions

> Add entries below as they are made.

---

### [D-001] Template initialized — no decisions yet
**Date:** YYYY-MM-DD
**Status:** active
**Context:** Project is starting fresh.
**Decision:** N/A — placeholder entry.
**Alternatives considered:** N/A
**Consequences:** N/A

---

## Example Entries (remove before use)

---

### [D-001] Use Fastify over Express
**Date:** 2025-10-28
**Status:** active
**Context:** Need a Node.js HTTP framework. Express was the default assumption.
**Decision:** Use Fastify. Schema-based validation and serialization built in; benchmark shows 2x throughput over Express for our use case.
**Alternatives considered:** Express (more ecosystem support but slower and no built-in schema validation); Hono (too new, less tooling).
**Consequences:** All route handlers use Fastify's request/reply API. Cannot use Express-only middleware without wrapping.

---

### [D-002] Store refresh tokens in the database, not cookies
**Date:** 2025-11-01
**Status:** active
**Context:** Needed a revocation mechanism for refresh tokens. Cookie-only storage does not allow server-side invalidation.
**Decision:** Store hashed refresh token in `user_sessions` table. Token is validated against DB on each refresh request.
**Alternatives considered:** HttpOnly cookies only (cannot revoke without a blocklist); Redis blocklist (additional infra dependency we want to avoid early).
**Consequences:** Every token refresh requires a DB read. Acceptable given refresh cadence (~15 min). Adds `user_sessions` table as a hard dependency.

---

### [D-003] Supersede D-001 — Migrate from Fastify to Hono
**Date:** 2025-12-10
**Status:** active (supersedes D-001)
**Context:** Project now targets edge runtimes (Cloudflare Workers). Fastify does not run on edge.
**Decision:** Migrate to Hono. Native edge runtime support; similar API surface to Fastify.
**Alternatives considered:** Keep Fastify with a proxy layer (too complex); Express (same runtime issue).
**Consequences:** All route handlers must be rewritten. Fastify plugins are not compatible.

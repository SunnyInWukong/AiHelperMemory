# LESSONS.md

**Purpose:** Reusable insights distilled from project experience. Cold memory — generalizable facts, not session notes.
**Update rules:** Add entries only when a lesson is confirmed reusable. Write in general form. Do not record one-off fixes or debug noise. Review and prune stale entries when the project changes significantly.

---

## Format

```
### [L-XXX] Title
**Category:** bug-pattern | tooling | architecture | process | performance | security
**Applies to:** <what part of the codebase or workflow>
**Lesson:** One clear, actionable statement.
**Detail:** Brief explanation of how this was discovered and why it matters.
**Watch for:** Symptoms that indicate this issue is occurring.
```

---

## Lessons

> Add entries below as they are discovered.

---

### [L-001] Template initialized — no lessons yet
**Category:** process
**Applies to:** all
**Lesson:** Read AGENT_RULES.md before every session.
**Detail:** Placeholder entry. Replace with real lessons as the project progresses.
**Watch for:** N/A

---

## Example Entries (remove before use)

---

### [L-001] Environment variables are not loaded during test runs unless explicitly initialized
**Category:** bug-pattern
**Applies to:** Test suite, any code that reads `process.env`
**Lesson:** Always call the env loader (e.g., `dotenv.config()`) at the top of the test setup file.
**Detail:** Tests that rely on env vars silently use `undefined` when the loader is missing. This causes hard-to-trace failures where config values appear correct in app code but not in tests.
**Watch for:** Tests that pass in isolation but fail in CI; config-related `undefined` errors only in test output.

---

### [L-002] bcrypt comparison is async — awaiting it is mandatory
**Category:** bug-pattern
**Applies to:** Auth module, any bcrypt usage
**Lesson:** `bcrypt.compare()` returns a Promise. Forgetting `await` causes it to always evaluate to truthy.
**Detail:** A missing `await` allowed any password to pass validation silently. No error is thrown — the bug only surfaces via behavioral testing.
**Watch for:** Auth always succeeding regardless of input; any use of bcrypt functions without `await`.

---

### [L-003] Database connection pool exhaustion under test parallelism
**Category:** performance
**Applies to:** Integration tests, DB layer
**Lesson:** Set `max` pool connections to match or exceed the number of parallel test workers.
**Detail:** Running 8 parallel test workers against a pool capped at 5 connections caused intermittent timeout failures. Not a code bug — a config mismatch.
**Watch for:** Intermittent `connection timeout` errors only under parallel test runs; tests that pass when run serially.

---

### [L-004] Never log raw request bodies — they may contain credentials
**Category:** security
**Applies to:** HTTP middleware, logging layer
**Lesson:** Sanitize or omit request body from access logs, especially on auth endpoints.
**Detail:** Debug logging added during development included full request bodies. Passwords and tokens appeared in plain text in the log output.
**Watch for:** Any `console.log(req.body)` or logger middleware configured to log full payloads.

---

### [L-005] Schema validation errors return 400 with no message by default in Fastify
**Category:** tooling
**Applies to:** Fastify route handlers
**Lesson:** Add a custom `schemaErrorFormatter` to Fastify config to return human-readable validation errors.
**Detail:** Default schema validation failures return `{"statusCode":400,"error":"Bad Request","message":"body must have required property 'email'"}` — acceptable for APIs, confusing for frontend teams without documentation.
**Watch for:** Frontend teams reporting "unhelpful 400 errors"; missing fields silently failing.

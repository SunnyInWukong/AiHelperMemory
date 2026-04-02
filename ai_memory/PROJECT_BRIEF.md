# PROJECT_BRIEF.md

**Purpose:** Stable definition of the project. Rarely changes.
**Update rules:** Only update when goals, stack, or constraints fundamentally change. Never overwrite — append new sections with a date.

---

## Project Name

> Replace with your project name

## One-Line Description

> What does this project do? One sentence.
> Example: "A REST API service that aggregates sensor data from IoT devices and exposes it over WebSocket."

---

## Goals

List the primary objectives. Keep each to one line.

- [ ] Goal 1
- [ ] Goal 2
- [ ] Goal 3

**Example:**
- [ ] Implement user authentication with JWT
- [ ] Build a real-time dashboard for system metrics
- [ ] Deploy to cloud with zero-downtime releases

---

## Constraints

Hard limits that cannot be violated.

- **Performance:** e.g., API response time must be under 200ms at p95
- **Platform:** e.g., Must run on Linux, Node.js 20+
- **External:** e.g., No paid third-party services during development
- **Security:** e.g., No sensitive data in logs or version control

---

## Tech Stack

| Layer | Technology | Notes |
|-------|------------|-------|
| Language | | |
| Framework | | |
| Database | | |
| Testing | | |
| Deployment | | |

**Example:**

| Layer | Technology | Notes |
|-------|------------|-------|
| Language | TypeScript | Strict mode enabled |
| Framework | Fastify | Chosen over Express for performance |
| Database | PostgreSQL | Primary store; Redis for caching |
| Testing | Vitest | Unit + integration |
| Deployment | Docker + GitHub Actions | Self-hosted runner |

---

## Success Criteria

Measurable conditions that define "done" for the project.

- [ ] All core features pass integration tests
- [ ] No known critical bugs open
- [ ] Deployed and accessible in target environment
- [ ] Documentation updated

---

## Out of Scope

Things explicitly excluded from this project.

- Feature X (deferred to v2)
- Platform Y (not a target)

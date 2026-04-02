# ARCHIVE/

**Purpose:** Stores compressed, summarized versions of hot memory files after they have decayed.
**Contents:** Summarized session log blocks, old task dumps.
**Rules:**
- Never store raw session logs here — summarize first
- Files are named by type and date range: `session_log_2025-10-28_2025-11-15.md`
- Archive files are read-only — do not edit them after writing
- Cold memory files (DECISIONS.md, LESSONS.md) are never archived — they are pruned in place

---

## Archive Index

| File | Type | Date Range | Summary |
|------|------|------------|---------|
| — | — | — | No archives yet |

---

## Archive Entry Format

Each archive file should begin with:

```
# Archive: <type> <date-range>
**Archived on:** YYYY-MM-DD
**Source:** <original file>
**Sessions covered:** <N> sessions
**Summary:**
<2-5 sentence paragraph summarizing the period of work>
```

Followed by the compressed content.

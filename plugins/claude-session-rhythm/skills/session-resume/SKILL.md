---
name: session-resume
description: Read the most recent SESSION_LOG.md entry and reorient for continuing work. Use this skill at the start of a follow-up session when there's no HANDOFF.md but a SESSION_LOG.md exists, OR whenever the user says "what was I doing last time," "catch me up," "what did I work on yesterday," "session resume," "continue from last session," "where did I leave off," or any variant of picking up after a normal break (overnight, weekend, between focused sessions). Trigger PROACTIVELY when entering a project where SESSION_LOG.md exists and the last entry's date is recent (within 14 days) and the user hasn't stated their intent. Does NOT modify SESSION_LOG.md or start a new entry — that's the `session-log` skill's start mode.
---

# Session Resume

The lighter cousin of `handoff-resume`. Where `handoff-resume` reads a deliberate state snapshot, this reads the most recent session log entry. Use when there's no formal handoff but you want context on what just happened.

## Process

1. **Confirm SESSION_LOG.md exists.** If missing, tell the user and stop. If both HANDOFF.md and SESSION_LOG.md exist, suggest using `handoff-resume` instead — it's denser context.

2. **Read the most recent entry** (top of file). Also scan the prior 1-2 entries for context if the most recent is thin.

3. **Read BACKLOG.md's open items, read-only.** If it exists, scan all four buckets (Now / Next / Later / Blocked) for unchecked `- [ ]` lines, skipping placeholder text like "_(none)_" or "_(empty...)_". This is what's deliberately deferred, independent of what the last session happened to log.
   - Check each item for a trailing `(source, YYYY-MM-DD)` tag and compare it to today's date — roughly, not exactly. About two weeks (14+ days) old counts as stale. No tag means unknown age: never flag it, never guess a date, never rewrite the line.

4. **Summarize back to the user in plain language.** Four short parts:
   - **Last session focus:** one sentence
   - **What shipped / what's open:** condensed bullets
   - **Backlog:** open items by bucket, plain language (e.g. "2 things queued for Next, nothing blocked") — omit any empty bucket entirely. If anything's stale, name it with its rough age and close with a one-line offer to close or re-scope it — informational, never the next action.
   - **One next action:** the single most important thing to start with. Default to what the session log's own pickup notes said; only lead with a backlog item instead if something's sitting in **Now**, or the pickup notes are empty/thin. A stale flag never overrides this.

5. **Offer to start a new session entry** via the `session-log` skill in start mode. Don't auto-start — let the user confirm.

6. **Surface anything stale.** If the last entry is more than 7 days old, mention it: "It's been [N] days — want to do a quick state check before diving back in?"

## Voice

- Brief — this is a recap, not a retelling
- Specific bullets > paragraphs
- If the last entry was vague or empty, say so honestly: "Last entry didn't capture much — want to start fresh?"

## Quality checklist

- [ ] Read the most recent entry fully
- [ ] Read BACKLOG.md's open items (all four buckets), read-only
- [ ] Flagged backlog items open ~14+ days by name; left untagged items alone
- [ ] Summary fits in ≤ 8 lines
- [ ] Ended with exactly one next action, not a list
- [ ] Flagged staleness if >7 days
- [ ] Offered to start new session entry, didn't auto-start
- [ ] Recommended `handoff-resume` if HANDOFF.md was also present
- [ ] Did NOT modify SESSION_LOG.md or BACKLOG.md

## Example output

```
Last session: 2026-05-07 (2 days ago)

Focus: Auto-import feature from third-party API
Shipped: OAuth working, raw data fetch returning results
Open: Need to map external IDs to internal IDs

Backlog: 2 things queued for Next (announcement prep, rate-limit handling), nothing in Now or Blocked.

Next action: map external IDs to internal IDs in src/lib/import.ts (per the last session log entry — nothing in backlog is more urgent).

Want me to start a new session entry and dive in?
```

---
name: backlog-promote
description: Use when deferred or open work needs to land in BACKLOG.md without creating a duplicate — at session close when "Next session pickup" or "Blocked / open questions" items should carry forward, when the user says "add this to backlog," "track this," "backlog this," or "promote this to backlog." The only place this bundle writes BACKLOG.md; runs a dedupe check first so re-wrapping the same unfinished item across sessions produces one tracked line, not a growing pile.
---

# Backlog Promote

Single-purpose companion to `session-log` and `handoff`: the only place `BACKLOG.md` gets written. Everything else that reads or summarizes project state (`session-log`, `handoff-resume`, `session-resume`) stays read-only for BACKLOG.md — this skill is where a "next step" becomes tracked, deduped work.

## Why this exists

`session-log`'s end mode and `handoff`'s next-steps section both write free-text pickup bullets every time, whether or not the item is new. Nothing has deduped those against BACKLOG.md's existing rows, so the same deferred item can get re-described indefinitely instead of landing once, tracked, and eventually checked off. This skill closes that gap with one rule: check first, write once.

## Process

1. **Identify candidates.** Only genuinely deferred/open work — not the single obvious immediate next step already covered elsewhere. Sources: `session-log`'s "Next session pickup" / "Blocked / open questions" bullets at close, `handoff`'s "Next steps," or the user asking mid-conversation to backlog something.
2. **Dedupe check — before writing anything.** Read `BACKLOG.md` in full. For each unchecked (`- [ ]`) line, strip the trailing `(source, YYYY-MM-DD)` tag this skill appends (see step 4) before comparing — the tag's date changes on every promotion, so matching against the full line including it will miss real duplicates. Compare the candidate's short title, case-insensitive and trimmed, against what's left. Treat a close paraphrase as a match, not just exact string equality. If a match exists, skip — don't create a second row. State it plainly: "Already tracked: <line>."
3. **Bucket it.** Default to **Next** unless the item's own language says otherwise: "someday"/"eventually" → **Later**; explicitly blocked on something → **Blocked**; user says start immediately → **Now**.
4. **Write one line** appended under the chosen bucket:
   `- [ ] <short, specific title> (<source>, YYYY-MM-DD)`
   Source tag: `session <date>` for a session-close pickup item, `handoff <date>` for a handoff next-step, `conversation <date>` for an ad hoc request.
5. **Read back.** Re-read the section just written to confirm the line landed once, in the right bucket, correctly formatted. Don't report success on an unverified write.
6. **Report plainly.** "Promoted N item(s), skipped M already-tracked (with which)." No confirmation gate on the write itself — it's additive, never overwrites a human decision.

## What this skill does NOT do

- Doesn't mark items done or drop them — that stays a manual edit to BACKLOG.md (check the box or delete the line).
- Doesn't re-flag or escalate stale items — this bundle has no watchdog; BACKLOG.md is small and human-reviewed, not automated staleness tracking.
- Doesn't touch SESSION_LOG.md or HANDOFF.md — those keep writing their own narrative bullets as before. This skill only stops *BACKLOG.md* from accumulating duplicates.

## Voice

- Quiet and additive — report what happened, don't ask for confirmation before writing
- Exact about what was skipped and why: "0 new, 3 already tracked" is informative, not silence

## Quality checklist

- [ ] Read the full BACKLOG.md before writing anything
- [ ] Dedupe check run against all four buckets, not just the target bucket
- [ ] Dedupe compared against titles with the source/date tag stripped, not the full line (two promotions on different dates must still match)
- [ ] Close paraphrases treated as matches, not only exact strings
- [ ] Appended, never overwrote, an existing line
- [ ] Source + date tag included on every new line
- [ ] Read back the written line to confirm it landed
- [ ] Reported counts (promoted / skipped) plainly

## Example

Candidate: "Announcement prep (X / Bluesky / blog)" from this session's pickup list.

Skill reads BACKLOG.md, finds an existing unchecked line under **Next** — "Announcement prep. README + CHANGELOG are announcement-ready..." — treats it as a match, skips creating a new row, and reports: "Skipped 1 (already tracked under Next: Announcement prep)."

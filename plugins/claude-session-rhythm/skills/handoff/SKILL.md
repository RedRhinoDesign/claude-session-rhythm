---
name: handoff
description: Generate or update HANDOFF.md — a state snapshot for picking up clean after a break, or for handing off to a parallel Claude Code agent (Conductor worktree). Two modes: FULL (the default — comprehensive snapshot) and QUICK (5-line minimal snapshot for small wraps). Use FULL when the user says "create a handoff," "write handoff," "wrap up before break," "save state," "prep for parallel agent," or any variant of capturing project state before a real context switch. Use QUICK when the user says "quick handoff," "tiny handoff," "fast snapshot," "just the essentials," or signals a minor wrap (under 30 min away, simple state). Trigger PROACTIVELY before the user spawns a Conductor worktree or starts a long break (>1 day). Produces a single HANDOFF.md that overwrites the previous one — only the LATEST handoff lives, no history.
---

# Handoff

Captures project state in a single, current HANDOFF.md. Unlike SESSION_LOG.md (history) or LESSONS.md (wisdom), HANDOFF is the *one* current state document. Overwrite, don't append.

## Process

This skill has **two modes**. Default to FULL unless the user explicitly asks for "quick." If unsure, ask once: "Full handoff or quick?"

### Token budget

- **FULL ≤500 tokens** (~350 words). If it won't fit, that's the signal — promote detail into a SESSION_LOG entry or a LESSONS entry and link from HANDOFF instead of inlining.
- **QUICK ≤100 tokens** (5 lines).
- Breach is a smell, not a hard wall: write what's load-bearing, flag the breach explicitly to the user if you exceed.
- HANDOFF.md is on-demand — it's read by `handoff-resume`, not auto-loaded. **Do NOT wire HANDOFF.md into project CLAUDE.md as an always-read file.** That converts a one-time read into a per-turn tax. (Run `/claude-session-rhythm:context:audit` to measure.)

### FULL mode

1. **Gather state.** Pull from:
   - Latest commit hash + message
   - Current branch
   - Last file edited (and any uncommitted changes)
   - Most recent SESSION_LOG.md entry if it exists
   - Whether the dev server is running
   - Open Conductor worktrees, if applicable

2. **Write HANDOFF.md** using this template. Branch / last commit / uncommitted diff are derivable from git — keep them only if they materially change how the next agent orients (e.g., the branch name encodes intent). Otherwise drop and let the resume command re-derive.

```
# Handoff — [YYYY-MM-DD HH:MM]

**Project:** [name]
**Branch:** [branch name]              <!-- optional; `git branch --show-current` re-derives -->
**Last commit:** [hash] — [message]    <!-- optional; `git log -1 --oneline` re-derives -->

## Current focus
[One paragraph: what's the active task and where it stands]

## What works right now
- 

## What's broken or in-progress
- 

## Failed approaches (DO NOT REPEAT)
[The most valuable section. List things that were tried and didn't work, with WHY they failed. Saves the next session/agent from re-running the same dead ends.]
- Tried [X]. Failed because [Y]. Don't retry unless [condition changes].
- (Or: "(none this session)")

## Where I left off (be specific)
- File: `path/to/file.ext` near line N
- Last command run: `[command]`
- Last test result: [passing / failing / not run]

## Uncommitted changes
[One-line summary or "(none)". Do NOT paste the diff — `git diff` re-derives it.]

## Next steps (in order)
1. 
2. 
3. 

## Run to resume working state
```bash
cd ~/Code/[project]
[commands to restart dev server, etc.]
```

## Notes for the next agent / next-me
[Anything weird, fragile, or in-flight that someone resuming wouldn't know]
```

3. **Save it,** overwriting any existing HANDOFF.md.

4. **Promote deferred work.** If **Next steps** contains anything genuinely deferred beyond the single immediate next action (item 1 is usually that immediate action — items 2+ are the more likely candidates), run the `backlog-promote` skill on those items. It dedupes against BACKLOG.md before writing, so the same open item surviving across multiple handoffs doesn't pile up duplicates.

5. **If a Conductor worktree is being created**: offer to copy this handoff into the new worktree's `.conductor/HANDOFF.md` so the parallel agent starts with full context.

6. **Confirm:** "Handoff saved. Resume command at the top of HANDOFF.md."

### QUICK mode

For minor wraps (under 30 min away, simple state). Same file (HANDOFF.md), much smaller template:

```
# Handoff — [YYYY-MM-DD HH:MM] (quick)

**Branch:** [branch]
**Where I left off:** [one specific sentence]
**Next step:** [one specific sentence]
**Resume with:** `[one command]`
```

Five lines. No "what works," no "what's broken," no detailed file paths. If the situation needs more, it's not actually a quick handoff — switch to FULL. QUICK's single **Next step** is the immediate action itself, not a deferred-work list — skip `backlog-promote` here; it only applies to FULL mode's **Next steps**.

## Voice

- Specific over polished — file paths and commands, not prose
- Written for a stranger who knows the project but not today's session
- Honest about what's broken — broken things are MORE important to flag than working things
- **Failed approaches are mandatory** — even "(none)" is better than skipping the section. The whole point is preventing the next agent from rerunning the same dead ends.
- **If a section would be empty, drop it** — except Failed approaches, which is mandatory even when `(none)`. Empty placeholder sections are dead weight (Rule 5 of `/claude-session-rhythm:context:audit`).
- **Don't inline what `git` already knows.** Branch name, commit hash, full diff — drop in favor of the resume command. Save the tokens for what isn't derivable.

## Quality checklist

- [ ] Resume commands actually work as written
- [ ] Names specific files/lines, not vague areas
- [ ] Calls out anything fragile or in-flight
- [ ] Failed approaches section is filled in (even with "(none)")
- [ ] Date+time stamped at top
- [ ] OVERWROTE previous handoff, did not append
- [ ] FULL fits in ≤500 tokens (~350 words); QUICK fits in ≤100 tokens. If not, content belongs in SESSION_LOG / LESSONS — link, don't inline.
- [ ] No git-derivable state pasted inline (branch / commit hash / full diff) unless it materially changes orientation
- [ ] FULL mode: genuinely deferred Next-steps items routed through `backlog-promote` (QUICK mode skips this — its Next step is a single immediate action, not a deferred list)

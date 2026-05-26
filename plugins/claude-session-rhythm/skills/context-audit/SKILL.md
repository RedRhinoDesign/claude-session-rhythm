---
name: context-audit
description: Audit the token cost of Session Rhythm doc-bundle files in the current project (CLAUDE.md, HANDOFF.md, SESSION_LOG.md, LESSONS.md, DECISIONS.md, GOTCHAS.md, BACKLOG.md) against an explicit 7-rule rubric. Use this skill whenever the user says "context audit," "token audit," "how big is my CLAUDE.md," "is my HANDOFF too big," "lean the docs," "trim my context," "what's burning tokens," "how much context am I paying for," or any variant of measuring per-turn context cost. Trigger PROACTIVELY when the user mentions context windows, token cost, slow sessions, repeated context-compaction, or asks for guidance on what should/shouldn't go in CLAUDE.md vs HANDOFF.md vs LESSONS.md. READ-ONLY — does NOT write or modify any file. Reports token estimates per doc, flags rule violations with specific line ranges, and recommends the highest-leverage trim. Offers to invoke the `handoff` skill afterwards if a regenerated lean HANDOFF.md would help.
---

# Context Audit

Reports the token cost of the Session Rhythm doc bundle in the current project and flags what's earning its tokens vs. what's dead weight. Read-only — produces a report, never edits files.

The framing comes from ccmd.dev's context-cost model: **per-line reference rate × turns**. A 500-token HANDOFF.md with 200 tokens that never get pulled is still 40% dead weight every time the doc loads. Soft size caps matter, but reference rate is the sharper signal.

## The rubric — 7 rules

These are the checks the audit runs. Each finding cites the rule by number.

1. **Token budgets are not advisory.** Explicit caps; surface breaches, don't silently overrun.
   - Project `CLAUDE.md`: **≤300 tokens** (truly resident every turn — the only doc the harness auto-loads)
   - `HANDOFF.md` FULL: **≤500 tokens**
   - `HANDOFF.md` QUICK: **≤100 tokens**
   - `SESSION_LOG.md` per-entry: **≤80 tokens** (file as a whole grows for the project's life)
   - `LESSONS.md` / `DECISIONS.md` / `GOTCHAS.md` / `BACKLOG.md`: no per-file cap — informational; on-demand only

2. **Reference rate > file size.** A line that won't be pulled when the doc is read is dead weight regardless of length. Empty `(none)` placeholders, restated git state, boilerplate headers, and "for completeness" sections all fail this rule.

3. **Resident vs on-demand discipline.** Only project `CLAUDE.md` is resident every turn by harness convention. `HANDOFF.md`, `LESSONS.md`, `SESSION_LOG.md`, `DECISIONS.md`, `GOTCHAS.md`, `BACKLOG.md` are on-demand — they should NOT be referenced inside `CLAUDE.md` as "always read this" or wired into a hook that re-reads them per turn. That's how a 2k-token HANDOFF turns into a per-turn tax.

4. **If code or state can answer, docs don't.** Anything derivable from `git status` / `git log` / `git diff` shouldn't be duplicated in `HANDOFF.md`. Branch, last commit hash, uncommitted-diff summaries — drop in favor of the resume command that re-derives them on demand.

5. **Each section earns its tokens.** Bullets > prose. `file:line` > full quotes. Empty placeholder sections kept "for the template" fail. Exception: `HANDOFF.md`'s **Failed approaches** section is mandatory even when `(none)` — that's a documented contract, not bloat.

6. **No duplication across docs.** `HANDOFF.md` shouldn't restate yesterday's `SESSION_LOG.md` entry. Project `CLAUDE.md` shouldn't restate preferences from `~/.claude/CLAUDE.md`. Pick one home; flag the other.

7. **Fail loud on breach.** Report exact token count, exact section name, exact rule violated. No softening, no "could be tighter." Either it's under budget or it isn't.

Rule provenance: rules 1, 3, 5, 6, 7 lift the load-bearing parts of `/Users/caleb/Code/calebs-templates/12-rule-CLAUDE.md` (rules #6, #3, #7, #12 respectively). Rule 2 is the ccmd.dev reference-rate framing. Rule 4 is rule #5 from the same template ("if code can answer, code answers") applied to documentation.

## Process

1. **Identify the bundle files present in the current project root.** Check for: `CLAUDE.md`, `HANDOFF.md`, `SESSION_LOG.md`, `LESSONS.md`, `DECISIONS.md`, `GOTCHAS.md`, `BACKLOG.md`. Skip files that don't exist — say so once at the top.

2. **Estimate tokens per file.** Use the `chars ÷ 4` heuristic — fast, close enough, and matches how Claude Code surfaces context size in practice. Mention in output that it's an estimate. Run via shell:

   ```bash
   for f in CLAUDE.md HANDOFF.md SESSION_LOG.md LESSONS.md DECISIONS.md GOTCHAS.md BACKLOG.md; do
     [ -f "$f" ] && printf "%-16s %5d tok (%d chars)\n" "$f" $(( $(wc -c < "$f") / 4 )) $(wc -c < "$f")
   done
   ```

3. **Compare to budget (Rule 1).** For each file with a cap, flag breach with the exact overage in tokens. For uncapped files, label `(no budget — informational)`.

4. **Auto-load hazard check (Rule 3).** Grep project `CLAUDE.md` for references to the other six bundle files that imply persistent loading. Patterns to flag:
   - `read HANDOFF.md` / `always read` / `load on every turn` / `at session start, read…`
   - References to `LESSONS.md` / `SESSION_LOG.md` as "auto-load" or "every session"
   - Any hook configuration (in `.claude/settings.json`) that runs a Read on bundle files

   ```bash
   grep -nE "(always|every|auto[- ]?load|each turn|read).{0,40}(HANDOFF|LESSONS|SESSION_LOG|DECISIONS|GOTCHAS|BACKLOG)" CLAUDE.md 2>/dev/null
   test -f .claude/settings.json && grep -nE "(HANDOFF|LESSONS|SESSION_LOG)" .claude/settings.json
   ```

5. **Per-doc rule pass on the biggest offenders.** Read the top 1–3 files (largest first, or any over budget) and apply rules 2 / 4 / 5 / 6. For HANDOFF.md specifically, check for:
   - **Branch / Last commit** lines — flag Rule 4 (git-derivable)
   - **Uncommitted changes** diff summary — flag Rule 4 (re-derive via `git diff`)
   - Empty bullet sections beyond `Failed approaches` — flag Rule 5
   - Content that restates the most recent `SESSION_LOG.md` entry — flag Rule 6

   For CLAUDE.md, check for:
   - Personal-preference content (approval gates, autonomous mode, etc.) better suited to `~/.claude/CLAUDE.md` — flag Rule 6
   - Tech-stack boilerplate that exceeds the four-section template (tech stack / run / conventions / GOTCHAS pointer) — flag Rule 5

6. **Emit the report.** Use this format:

   ```
   ## Context audit — <project name>

   File              Tokens    Budget    Status
   ────────────────  ────────  ────────  ──────────────────────────
   CLAUDE.md             412   ≤300      ⚠ +112 OVER
   HANDOFF.md          1,847   ≤500      ⚠ +1,347 OVER  ← biggest offender
   SESSION_LOG.md        934   —         informational (entry-level only)
   LESSONS.md            612   —         informational
   ...

   Auto-load hazards (Rule 3):
   - CLAUDE.md:14 — "always read HANDOFF.md at session start" → forces HANDOFF resident
   - (none) — if clean

   Top trim recommendations:
   1. HANDOFF.md:29-32 — Rule 4. Branch + Last commit duplicate git state. Drop; resume command re-derives. (~60 tok)
   2. CLAUDE.md:14-22 — Rule 6. Restates ~/.claude/CLAUDE.md preferences (approval gate). Drop. (~140 tok)
   3. HANDOFF.md:67-95 — Rule 2. "Notes for next agent" section is 350 tokens of unreferenced prose. Trim or move to SESSION_LOG entry. (~280 tok)

   Single highest-leverage action: trim HANDOFF.md first — biggest per-load cost.
   ```

7. **Offer next step (only if findings warrant).** If HANDOFF.md is over budget, end with:

   > Want me to invoke `/claude-session-rhythm:handoff` to regenerate a lean HANDOFF.md against the updated template? It writes; this skill is read-only.

   Do not invoke automatically — the user runs the handoff skill themselves.

## Voice

- Specific over diplomatic — exact line ranges, exact rule numbers, exact token deltas
- Plain numbers, plain breaches — Rule 7
- No "could be improved" hedging — either it breaches a rule or it doesn't
- Don't audit files that don't exist; don't pad the report

## Quality checklist

- [ ] Token estimate uses `chars ÷ 4`; report labels it as an estimate
- [ ] Every finding cites a numbered rule from the rubric (1–7)
- [ ] Budget breaches stated with exact overage in tokens, not "too big"
- [ ] Auto-load hazard check ran against `CLAUDE.md` AND `.claude/settings.json`
- [ ] Top trim recommendations are line-ranged and rule-tagged
- [ ] Zero writes attempted — this skill is read-only
- [ ] Closing line names the single highest-leverage action (usually HANDOFF.md)

## What this skill does NOT do

- Does not modify any file (use `/claude-session-rhythm:handoff` to regenerate a lean HANDOFF.md)
- Does not call a real tokenizer — uses `chars ÷ 4` heuristic; off by ~10% in either direction
- Does not audit global `~/.claude/CLAUDE.md` — different ownership, different blast radius
- Does not audit doc-bundle coverage (which files exist where) — that's `docs:audit`
- Does not enforce; it reports. The user decides what to trim

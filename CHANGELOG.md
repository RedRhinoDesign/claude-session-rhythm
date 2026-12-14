# Changelog

All notable changes to claude-session-rhythm are documented here.
Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/);
versioning follows [SemVer](https://semver.org/spec/v2.0.0.html).

## [1.5.0] — 2026-12-14

### Changed
- **`gotchas-add` entries now end with `Hook words:` and `Retire when:`.**
  The command and skill both require the two lines, so a prompt hook can
  match on hook words and the next cleanup can retire entries by a
  checkable condition instead of by judgment.

## [1.4.0] — 2026-08-11

### Added
- **Stale BACKLOG.md flagging in `session-resume` and `handoff-resume`.**
  Both skills already read `BACKLOG.md`'s open items read-only during
  orientation; they now also check each unchecked item's trailing
  `(source, YYYY-MM-DD)` tag (written by `backlog-promote`) against
  today's date and mention anything roughly two weeks (14+ days) old in
  plain language (e.g. "1 item has been open about three weeks"), closing
  with a one-line offer to close or re-scope it. This is a plain-language
  nudge, not a precise cutoff — a day either way doesn't matter. Untagged
  lines (items predating `backlog-promote`, or added by hand) are always
  treated as unknown age: never flagged, never guessed, never rewritten.

### Notes
- No new skill or command. Both skills' existing BACKLOG.md read step is
  extended in place — skill/command counts stay at 11 + 14.
- Fully read-only, verified against a scratch copy of the real
  `BACKLOG.md`: a synthetic item tagged ~30 days back flagged correctly,
  the real untagged "Announcement prep" line was left alone (not flagged,
  not rewritten), and the scratch file was byte-identical before and
  after the check.
- This release is **additive, not breaking**. Existing `session-resume`
  and `handoff-resume` invocations still work; the only behavioral
  difference is the new staleness clause in the Backlog line, present
  only when an item actually qualifies.

## [1.3.0] — 2026-08-11

### Added
- **`backlog-promote` skill + `/claude-session-rhythm:backlog:promote` command** —
  the only place this bundle writes `BACKLOG.md`. Dedupe-checks a deferred
  item's title (source/date tag stripped) against every unchecked `- [ ]`
  line across all four buckets, case-insensitive and paraphrase-aware, before
  appending — skips instead of creating a duplicate row if a match exists.
  Read-back after every write confirms it landed. New `backlog/` command
  namespace.

### Changed
- **`session-log/SKILL.md`** — End mode adds a step that runs
  `backlog-promote` on genuinely deferred "Blocked / open questions" /
  "Next session pickup" items before the entry is saved.
- **`handoff/SKILL.md`** — FULL mode adds the same `backlog-promote` step for
  deferred `Next steps` items (item 1 is usually the immediate action; items
  2+ are the more likely candidates). QUICK mode explicitly skips this — its
  single `Next step` is an immediate action, not a deferred list.
- **`session-resume/SKILL.md`** and **`handoff-resume/SKILL.md`** — both now
  read `BACKLOG.md`'s open items (read-only, all four buckets) as part of
  orientation, and end their summary with exactly one next action in plain
  language instead of just relaying the source doc's own next-step text.
- Plugin manifest description updated to reflect 11 skills + 14 commands and
  the new dedupe-checked backlog promotion path.
- Project `CLAUDE.md` skill count corrected to match.

### Notes
- Closes the "captured but never surfaced" gap: `BACKLOG.md` previously had
  no skill writing to it and no skill reading from it — items only landed
  there via manual editing. It's now both populated (deduped) and surfaced
  (at session/handoff resume) automatically.
- This release is **additive, not breaking**. Existing `session-log` and
  `handoff` invocations still work; the only behavioral difference is the
  new backlog-promote step at close, and the new Backlog section in resume
  summaries.

## [1.2.0] — 2026-05-25

### Added
- **`context-audit` skill + `/claude-session-rhythm:context:audit` command** —
  read-only audit of the doc bundle's per-turn token cost against an explicit
  7-rule rubric. Reports per-doc token estimates (chars ÷ 4 heuristic), flags
  budget breaches with exact overage, runs an auto-load-hazard grep against
  `CLAUDE.md` and `.claude/settings.json`, and surfaces the top 3–5
  highest-leverage trim recommendations tagged by rule number. Offers to invoke
  `/claude-session-rhythm:handoff` afterwards if HANDOFF.md breaches budget;
  does not auto-invoke. New `context/` command namespace.
- **Explicit token budgets in `handoff` and `docs-init` skill templates.**
  HANDOFF.md FULL ≤500 tokens, QUICK ≤100 tokens. Project CLAUDE.md ≤300 tokens
  (it's the only bundle doc the harness loads every turn). Per-entry SESSION_LOG
  guidance clarified to ~80 tokens (existing 15-line cap re-framed in token terms).

### Changed
- **`handoff/SKILL.md`** — added Token Budget subsection under `## Process`;
  added Voice lines about dropping empty sections (except Failed approaches,
  which remains mandatory) and not inlining git-derivable state (branch, commit
  hash, full diff); two new quality-checklist items; explicit warning against
  wiring HANDOFF.md into project CLAUDE.md as an always-read file.
- **`docs-init/SKILL.md`** — CLAUDE.md template guidance now states the
  300-token cap explicitly (replaces the older "under 60 lines"); HANDOFF.md
  scaffold now carries inline budget comments; auto-load-discipline note added
  (the six non-CLAUDE docs are on-demand only).
- Plugin manifest description updated to reflect 10 skills + 13 commands and
  the measurable-token-budget framing.

### Notes
- The 7-rule rubric blends a private 12-rule CLAUDE.md template
  (rules #3, #5, #6, #7, #12) with ccmd.dev's per-line-reference-rate framing
  and a resident-vs-on-demand principle from context engineering. Provenance
  documented in `DECISIONS.md` so the next maintainer doesn't re-derive it.
- Token estimate uses `chars ÷ 4` — fast, ~10% accurate, no SDK dependency.
  Swap to a real tokenizer if the heuristic misleads.
- This release is **additive, not breaking**. Existing handoff invocations
  still work; the only behavioral difference is that generated HANDOFF.md files
  now flag budget breaches explicitly. Existing CLAUDE.md / HANDOFF.md files
  are untouched until you run `/claude-session-rhythm:context:audit` and decide
  what to trim.

## [1.1.0] — 2026-05-12

### Added
- **`lessons-recall` skill** — on-demand consultation of `~/.claude/LESSONS.md`,
  the cross-project lessons knowledge base. Loads only when Claude judges it
  relevant, keeping the global file out of every session's context by default.
  Read-only; surfaces matching entries verbatim with date + source. Gracefully
  reports the missing-file case without auto-creating.
- **`gotchas-add` skill + `/claude-session-rhythm:gotchas:add` command** —
  captures project-local `GOTCHAS.md` entries with the symptom + fix shape,
  paralleling the existing `lessons-add` flow. Closes the gap noted in
  `GOTCHAS.md` ("no `/gotchas:add` slash command exists").

### Changed
- **`lessons-add` skill now prompts for scope at capture time** — project-local
  vs. global. Routes to `./LESSONS.md` (the 2-sentence prose format) or
  `~/.claude/LESSONS.md` (the structured Context / Observation / Rule /
  Confidence / Source template). Pre-seed the scope by starting the lesson
  text with `project:` or `global:` to skip the prompt. The structured global
  template is auto-drafted from free-form input. Defaults to project-local
  when scope is ambiguous.
- Plugin manifest description updated to reflect 9 skills + 12 slash commands
  and the new cross-project lessons knowledge base.

### Notes
- The `lessons-add` change is **additive, not breaking**: existing invocations
  still work; the only difference is that scope-unspecified invocations get a
  one-question prompt before writing. Power users can keep their muscle memory
  by prefixing `project:` to the lesson text.
- Recommended installer path remains marketplace install via
  `/plugin marketplace add RedRhinoDesign/claude-session-rhythm` followed by
  `/plugin install claude-session-rhythm`. See `README.md` for the four-step
  update pipeline (bump → push → marketplace update → plugin update →
  reload-plugins).

## [1.0.0] — 2026-05-12

### Added
- Initial public release. 7 skills + 11 slash commands maintaining the Session
  Rhythm doc bundle (`HANDOFF.md`, `SESSION_LOG.md`, `LESSONS.md`,
  `DECISIONS.md`, `BACKLOG.md`, `GOTCHAS.md`).
- Install via `/plugin marketplace add RedRhinoDesign/claude-session-rhythm`
  and `/plugin install claude-session-rhythm`.

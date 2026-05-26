---
description: Audit per-turn token cost of this project's doc bundle against the 7-rule rubric. Read-only.
---

Run the `context-audit` skill against the current project root. Estimate tokens for each doc-bundle file (CLAUDE.md, HANDOFF.md, SESSION_LOG.md, LESSONS.md, DECISIONS.md, GOTCHAS.md, BACKLOG.md), compare against the budgets (Rule 1), flag auto-load hazards (Rule 3), and surface the top 3–5 highest-leverage trims. Cite each finding by rule number. Report-only — never edit a file. If HANDOFF.md breaches budget, offer to invoke `/claude-session-rhythm:handoff` afterwards to regenerate a lean version.

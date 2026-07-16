---
name: memory-promote
description: Review recent daily notes and promote durable facts into MEMORY.md. Use when the user asks to "update long-term memory", "promote my notes", "clean up memory", do a weekly memory review, or at the end of a work session when notable decisions or facts should be remembered long-term.
---

# Memory Promote

Turn raw episodic notes (`memory/YYYY-MM-DD.md`) into curated long-term memory
(`MEMORY.md`). This is the "review daily notes and promote what matters" step
from `AGENTS.md`, made into a repeatable skill.

## When to run

- The user asks to update / curate / clean up long-term memory
- A weekly or end-of-session review
- After a session where important decisions, preferences, or facts came up

## Steps

1. **Read the raw material.** Read `MEMORY.md` and the last 7 days of
   `memory/YYYY-MM-DD.md` files that exist. If a date file is missing, skip it.

2. **Extract promotion candidates.** From the daily notes, pull out things that
   are *durable* — true beyond today:
   - Decisions and their rationale
   - Stable preferences ("always X", "never Y")
   - Project facts, names, paths, credentials-locations (not the secrets themselves)
   - Lessons learned / mistakes not to repeat

   Ignore transient chatter, one-off tasks, and anything already in `MEMORY.md`.

3. **De-duplicate against MEMORY.md.** If a candidate is already captured, skip
   it. If it *updates* something outdated, replace the stale line rather than
   adding a duplicate.

4. **Propose the diff, don't silently overwrite.** Show the user the exact
   additions/edits you intend to make to `MEMORY.md` and ask for a quick
   confirmation before writing — this file is the user's editable source of
   truth.

5. **Write MEMORY.md.** On confirmation, apply the edits. Keep it organized
   (group by theme: Preferences, Projects, Decisions, Lessons). Prune anything
   the user marks as outdated.

6. **Note what you did.** Append a one-line entry to today's daily note:
   `Promoted N items to MEMORY.md` so the trail is visible.

## Guardrails

- Never store secrets/tokens/passwords in `MEMORY.md` — store *where to find*
  them, not the values.
- Prefer editing over appending: `MEMORY.md` is curated, not a log.
- If nothing durable surfaced, say so — don't pad the file.

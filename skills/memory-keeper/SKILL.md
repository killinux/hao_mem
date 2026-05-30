---
name: memory-keeper
description: >-
  Persist and restore a project's plan and progress across separate Claude Code
  sessions using PLAN.md and PROGRESS.md at the project root. Use at the START of
  a session to resume prior work ("resume", "where were we", "continue the
  project", "继续上次的项目", "接着上次做", "上次到哪了") and to SAVE state before a
  session ends or context fills up ("save progress", "checkpoint", "hand off",
  "保存进度", "存档", "记一下进度"). Also use proactively when PLAN.md/PROGRESS.md
  already exist in the project, and before wrapping up a work session.
allowed-tools: [Read, Write, Edit, Glob, Bash]
---

# Memory Keeper

Keep two plain-markdown files at the project root so any fresh Claude Code session
can pick the project back up:

- **`PLAN.md`** — STABLE. Goal, approach/constraints, milestone checkboxes, key
  decisions. Changes only when scope or architecture changes.
- **`PROGRESS.md`** — LIVING. Current task, next steps, what was just done,
  blockers, gotchas/failed-approaches, files touched, last-updated date. Changes
  every checkpoint.

Use today's REAL date (`date +%Y-%m-%d`); never guess it.

## When to act
- **Resume (CATCHUP)** at the start of a session, or when the user says "resume",
  "continue", "where were we", "继续/接着上次", "上次到哪了".
- **Save (CHECKPOINT)** after a meaningful unit of work, when the user says
  "save progress"/"checkpoint"/"保存进度"/"存档", and ALWAYS before the session
  ends or when context is getting tight (do this proactively).

## CATCHUP procedure (resume)
1. Locate the files: check `./PROGRESS.md` and `./PLAN.md` at the project root
   (use `Glob` if unsure). If neither exists, tell the user there's no memory yet
   and offer to bootstrap (below).
2. **Read `PROGRESS.md` first** — it is the cursor (current task, next steps,
   blockers, gotchas). This is what you act on.
3. **Read `PLAN.md`** — goal, approach, milestone checkboxes, key decisions.
4. **Reconcile:** the first unchecked `[ ]` milestone in PLAN should match
   PROGRESS "Current task". If they disagree, trust PROGRESS for the cursor but
   FLAG the mismatch to the user.
5. **Reality-check** against the actual code (does a file a milestone calls "done"
   exist?). If memory and code disagree, trust the code and fix the file on the
   next checkpoint.
6. Give a **3-line restart brief**: where we are (current task), what's next, any
   blocker. Do NOT dump the whole files. Then continue work on "Next steps".
7. Respect the **Gotchas / failed-approaches** list — do not retry what's listed.

## CHECKPOINT procedure (save)
Edit the files in place — never rewrite them wholesale.
1. **Always update `PROGRESS.md`:** set `Updated:` to today; rewrite `Current task`
   and `Next steps` to concrete, imperative actions ("wire OrderService into the
   checkout handler", not "continue"); move finished items into `Done`; append any
   new `Decisions`, `Gotchas`, and `Files touched`.
2. **Update `PLAN.md` only when** a milestone completed (flip its box to `[x]`) or
   a decision/scope/approach changed (add to `Key decisions` / `Out of scope`).
3. **Sync rule (the one that matters):** if you check a milestone box, in the SAME
   edit advance PROGRESS `Current task` to the next unchecked box. Invariant:
   *Current task == first unchecked milestone; a checked box ⇔ it's in `Done` and
   is NOT the current task.*
4. Keep both files terse: trim `Done` to recent items (git history is the archive);
   target each file under ~150 lines.
5. If the user is committing, include `PLAN.md`/`PROGRESS.md` in the commit so the
   handoff travels with the code.

## Bootstrap (no files yet)
If asked to start tracking and no `PLAN.md`/`PROGRESS.md` exist at the root, create
them from the templates below — fill `PLAN.md` from the user's stated goal (confirm
the goal first); leave `PROGRESS.md` minimal with one `[ ]`-aligned current task and
a concrete first `Next step`. NEVER overwrite a pre-existing `PLAN.md`/`PROGRESS.md`
that you did not create without confirming with the user first.

## Templates
Write these verbatim; keep the headers stable so future sessions parse reliably.

`PLAN.md`:

```markdown
# PLAN — <project name>

## Goal
<one paragraph: the north star + what "done" looks like. Rarely changes.>

## Approach / constraints
- <stack, key strategy, hard rules, non-goals>

## Milestones
- [ ] M1: <milestone> — <one-line definition of done>
- [ ] M2: ...
- [ ] M3: ...

## Key decisions
- <YYYY-MM-DD> — <decision> — <one-line why>

## Out of scope / deferred
- <thing> — <why>
```

`PROGRESS.md`:

```markdown
# PROGRESS — <project name>
Updated: <YYYY-MM-DD>

## Current task   (= first unchecked PLAN milestone)
<the one thing in flight, specific enough to resume cold>

## Next steps
1. <next concrete action>
2. ...

## Done   (recent; git history holds the rest)
- <YYYY-MM-DD> — <what changed>

## Blockers
- <blocker + what unblocks it>   (or "none")

## Gotchas / failed approaches  (DO NOT RETRY)
- <thing tried> → <why it failed> → <what to do instead>

## Files touched
- <path> — <what/why>
```

## Rules
- Two files only; never spawn extra memory files.
- PLAN changes rarely; PROGRESS changes every checkpoint. Don't restate PLAN inside PROGRESS.
- Be terse — these are a handoff, not documentation.

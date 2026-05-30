# memory-keeper

A minimal Claude Code plugin for **resuming a large project across separate
sessions**. When work outgrows a single context window, each new session starts
blank — `memory-keeper` keeps just enough on disk so a fresh session knows the
plan, what's done, and what to do next.

It distills the useful core of heavier frameworks (Superpowers, GSD, spec-kit):
a **stable plan** + a **living progress/handoff file**, in plain git-tracked
markdown. No vector store, no JSON, no multi-file `.planning/` tree.

## The two files (live at your project's root, git-tracked)

- **`PLAN.md`** — STABLE. Goal, approach/constraints, milestone checkboxes, key
  decisions. Changes rarely.
- **`PROGRESS.md`** — LIVING. Current task, next steps, recently done, blockers,
  gotchas/failed-approaches, files touched, last-updated date. Changes every
  checkpoint.

Core invariant: **`Current task` in PROGRESS == the first unchecked milestone in PLAN.**

## How to use it

Two slash commands (named to avoid the built-in `/resume`, `/save`, `/memory`):

- **`/catchup`** — resume: reads `PROGRESS.md` then `PLAN.md` and gives a 3-line
  "where we are / next / blockers" brief before continuing.
- **`/checkpoint [note]`** — save: updates `PROGRESS.md` (and `PLAN.md` only when a
  milestone completes or a decision changes).

It also triggers **automatically** on natural language — e.g. "继续上次的项目",
"上次到哪了", "save progress", "存档" — via the bundled skill.

A typical flow:

```
# first time on a project
"start tracking this project: <goal>"   → bootstraps PLAN.md + PROGRESS.md

# during / end of a session
/checkpoint "finished the auth module"  → updates state, flips a milestone box

# next session (fresh context)
/catchup                                 → "We're on M3 (Stripe webhook); next: …"
```

## Install

### A. Drop-in (personal, instant — recommended)
```sh
cp -r skills/memory-keeper ~/.claude/skills/memory-keeper
cp commands/catchup.md commands/checkpoint.md ~/.claude/commands/
```
Claude Code auto-discovers user-level skills (`~/.claude/skills/`) and commands
(`~/.claude/commands/`) on next launch. No marketplace needed.

### B. As a shareable plugin
Add a `.claude-plugin/marketplace.json` listing this plugin, then:
```sh
claude plugin marketplace add /path/to/memory-keeper
claude plugin install memory-keeper@<marketplace>
```

## Layout

```
memory-keeper/
├── .claude-plugin/plugin.json
├── skills/memory-keeper/SKILL.md   # the brain: triggers + procedures + templates
├── commands/
│   ├── catchup.md                  # /catchup
│   └── checkpoint.md               # /checkpoint
└── README.md
```

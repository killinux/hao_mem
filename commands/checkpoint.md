---
description: Save current project state into PROGRESS.md (and PLAN.md only if a milestone or decision changed).
argument-hint: "[short note on what was just done]"
allowed-tools: [Read, Write, Edit, Bash]
---

Run the **memory-keeper** skill's CHECKPOINT procedure: update `./PROGRESS.md`
(Updated date, Current task, Next steps, Done, Blockers, Gotchas, Files touched).
Touch `./PLAN.md` only if a milestone completed (flip its box) or a key
decision/scope changed, and keep the sync invariant (Current task == first
unchecked milestone). Extra context from me: $ARGUMENTS

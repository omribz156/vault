---
name: session-closeout
description: "Close work sessions with durable receipts. Use when ending work, preparing to commit, preparing a handoff, or checking docs, tasks, decisions, coordination notes, verification, and git state before stopping."
---

# Session Closeout

Use this skill when the user asks to close a session, prepare to commit, prepare a handoff, run end-of-day cleanup, or make sure the work is durably exposed before stopping.

Goal:
- close the work intelligently
- keep important truth out of chat-only memory
- avoid stale docs, stale tasks, mystery processes, and unparked follow-ups
- produce a compact final Closing Receipt

This is not a script gate. Scripts can help, but the core work is judgment over the session conversation, diff, docs, and task state.

## Closeout Loop

1. Understand the session scope.
   - What did this session actually change?
   - Which files, docs, tasks, services, or lanes did it own?
   - Are there unrelated dirty files from other sessions? Do not absorb them.

2. Inspect repo state.
   - Run the repo's cheap git/diff checks when available.
   - At minimum check branch, changed files, diff stat, and whitespace/errors.
   - Review the real diff before claiming clean closeout.
   - Always capture git state for the receipt: branch, staged/unstaged state, ahead/behind state, and push state when knowable.
   - If commits were created this session or the branch is ahead of its remote, capture each relevant commit hash, subject, and a short explanation of what changed.
   - If the user says "prepare to commit" or the closeout leaves staged changes, draft the commit note from the staged/owned diff before any commit happens.

3. Run scope-matching verification.
   - Docs/tasks only: git/diff sanity is usually enough.
   - Code changed: run the smallest test/typecheck/smoke that proves the touched behavior.
   - Runtime/browser changed: verify the touched surface, not the whole platform by reflex.
   - UI, public page, deploy, form, auth, or browser-visible behavior changed: use `surface-proof` or an equivalent browser proof pass with screenshots/snapshots.
   - If verification is skipped, state why.

4. Lock durable truth.
   - If behavior, structure, workflow, or architecture changed, update the owning doc.
   - If a durable decision was made, update the decision log or owning decision doc.
   - If files moved or ownership changed, update the repo index/map.
   - If the truth is temporary, put it in a task/handoff, not a doctrine doc.

5. Lock task truth.
   - Update active task notes for in-flight work.
   - Move or write completed notes when work is done and the repo uses them.
   - Park real follow-ups in queued/backlog/reference docs.
   - Do not close a task while hiding a real tail in the final answer only.

6. Clean coordination.
   - If the session used lane coordination files, clear stale notes or leave an explicit current note.
   - If a process, dev server, watcher, or long-running lane should stay up, document that.
   - Stop processes you started unless they intentionally remain useful.

7. Final answer with Closing Receipt.
   - Lead with the result.
   - Then include the receipt fields below.
   - Be direct about skipped checks and leftovers.
   - Always print the `Git` receipt line.
   - If a user-visible surface changed, print `Surface Proof` with target, snapshot, flow, console/network, viewport, and result; if skipped, say why.
   - If this is a prepare-to-commit closeout, print one `Commit Note` block with the exact suggested commit title and bullets before committing. Stop there unless the user explicitly asked to commit in the same request.
   - When commits exist, print `Commit Brief` with a paste-ready summary the user can send onward without rereading the diff.

## Self-Audit

Before final answer, answer these silently and act on any "yes":

- Did this session create durable repo truth that is only in chat?
- Did this make an index, README, task note, or decision doc stale?
- Did I start or leave a process/session/watch running?
- Did I touch a lane that has coordination notes?
- Did I create follow-up work that needs a real parking place?
- Did I change a user-visible surface without running or reporting surface proof?
- Did I create commits without explaining what each one did?
- Did I omit the `Git` line because there was "nothing interesting" in git? If yes, add it anyway.
- Did the user say "prepare to commit" but I failed to show one clean final commit note before committing?
- Am I about to claim "done" while unrelated dirty files or staged files could confuse scope?

## Closing Receipt

```md
Scope:
- ...

Verified:
- ...

Surface Proof:
- ...

Git:
- ...

Commit Note:
```text
...
```

Commit Brief:
- ...

Docs:
- ...

Decisions:
- ...

Tasks:
- ...

Coordination:
- ...

Leftovers:
- ...
```

If a repo has its own required closeout template, follow it, but preserve these checks.

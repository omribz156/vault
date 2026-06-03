---
name: session-bootstrap
description: "Start repo sessions with the right context. Use when beginning work, after compaction, after switching projects, or when asked to read bootstrap/front doors/context first."
---

# Session Bootstrap

Session Bootstrap helps an agent start in the right context before acting.

Goal:
- read maps before wandering
- load current task/lane truth
- avoid stale docs and old task notes
- classify the requested domain and constraints
- report a compact ready model before implementation

This skill does not implement by itself. It prepares the session.

## Startup Loop

1. Identify the repo and user intent.
   - What repo/workspace is active?
   - Did the user name a lane, domain, file, page, subsystem, or task?
   - Is the request orientation-only, planning, audit, implementation, runtime, or closeout?

2. Read the repo front doors.
   - Prefer repo-owned bootstrap/index/task maps over broad search.
   - If the repo has `AGENTS.md`, `README.md`, `bootstrap.md`, `CONTEXT.md`, `CONTEXT-MAP.md`, `docs/`, `tasks/`, or similar entry files, read the relevant ones.
   - If maps disagree, say so instead of picking silently.

3. Load current task/status truth when present.
   - Read current/active task files before queued/completed/backlog files.
   - Treat queued/completed/history as supporting context, not current marching orders.
   - If task truth is stale or contradictory, flag it.

4. Read the named lane/domain.
   - Read only the exact lane docs needed after the baseline.
   - For code work, read the owning docs plus the relevant code/module files before planning.
   - For runtime work, classify machine/tooling constraints before promising runnable comfort.

5. Build the ready model.
   - Summarize what the repo says is true now.
   - Name the owned lane/domain and boundaries.
   - Name likely stale/conflicting context.
   - Name the next action shape: ask, plan, audit, implement, run, or stop.

6. Ask only if needed.
   - If structure is unclear or a decision is expensive to undo, ask one narrowing question.
   - If direction is clear, proceed with the appropriate next workflow.

## Ready Report

```md
Session:
- repo:
- intent:
- lane/domain:

Maps Read:
- ...

Current Truth:
- ...

Boundaries:
- ...

Risks / Stale Context:
- ...

Next Move:
- ...
```

For tiny requests, compress this into a few sentences.

## Guardrails

- Do not use old task notes to override current task truth.
- Do not read the whole repo when the user named a bounded lane.
- Do not start runtime systems just because boot docs exist.
- Do not redesign product direction while only orienting.
- Do not claim readiness after reading only the first front door when the repo defines a fuller baseline.
- Do not leave important orientation truth only in chat if it changes a durable decision; update docs during the later implementation/closeout pass.

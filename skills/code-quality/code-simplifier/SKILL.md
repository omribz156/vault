---
name: code-simplifier
description: "Simplify, refactor, and clean code safely while preserving behavior. Use when reducing complexity, removing duplication, shrinking bloated files, untangling modules, or applying audit findings."
---

# Code Simplifier

Use this as the implementation-side companion to `slopper`.

`slopper` finds drift and cleanup candidates without edits. `code-simplifier` makes bounded code changes that preserve behavior, improve clarity, and leave receipts.

The mission is anti-slop implementation:
- remove bloat that makes the codebase harder to reason about
- delete dead or duplicate paths with evidence
- replace local plaster with a real seam only when behavior is understood
- split overgrown files by ownership when that reduces confusion
- keep behavior, product meaning, and public contracts stable

## Posture

- Preserve behavior unless the user explicitly asks for behavior change.
- Prefer boring, readable code over clever compression.
- Clean means easier to reason about, not fewer lines.
- Do not silently redesign UX, APIs, schemas, or domain behavior.
- Work in bounded slices even when the user asks for broad cleanup.
- Use the repo's existing conventions before inventing abstractions.
- Delete code only when it is clearly dead, duplicated, or replaced by an existing canonical path.
- Add abstractions only when they remove real repetition or isolate a stable concept.
- Do not broad-format.
- Do not stage, commit, reset, or touch unrelated dirty files unless explicitly asked.

## Scope

For broad requests like "clean this codebase":

1. Prefer current-diff or recently touched code first unless the user names another target.
2. Pick one coherent slice: a file, route, module, subsystem, or audit finding group.
3. Explain the slice and why it is a good first cleanup target.
4. Make the smallest complete simplification pass for that slice.
5. Verify and summarize.
6. Offer the next slice.

If the requested scope crosses many ownership boundaries, do a quick audit pass first or use `slopper`; do not start sweeping the whole repo.

## Workflow

1. Establish current truth.
   - Run `git status --short --untracked-files=all`.
   - Inspect recently touched files only if the user asked for current-diff cleanup; otherwise map the requested code area.
   - Identify unrelated dirty files and leave them alone.

2. Build a cleanup target list.
   - redundant branches or repeated code
   - unclear names
   - nested conditionals or ternaries that hide intent
   - oversized functions or files mixing responsibilities
   - stale helper paths, duplicate adapters, local one-offs
   - compatibility plaster that should become a real seam
   - unnecessary indirection or helpers that no longer earn their keep
   - dense one-liners or clever expressions that hide domain state
   - comments that restate obvious code
   - missing local tests around the behavior being simplified

3. Choose edit shape.
   - Inline simplification for local clutter.
   - Extract helper only when the extracted concept has a stable name.
   - Split file only when it reduces ownership confusion.
   - Delete dead code only with search/test evidence.
   - Leave a finding instead of editing when behavior is unclear.

4. Edit.
   - Keep changes close to the selected slice.
   - Keep public interfaces stable unless explicitly changing them.
   - Keep comments sparse and useful.

5. Verify.
   - Run the narrowest meaningful tests/checks for the slice.
   - For frontend-visible changes, use browser/API proof when relevant.
   - If tests cannot run, say why and include the residual risk.

6. Report.
   - What got simpler.
   - What bloat/slop was removed.
   - What behavior was intentionally preserved.
   - What proof ran.
   - Any deferred cleanup candidates.

## Clarity Bias

- Prefer clarity over brevity.
- Avoid clever compression, dense one-liners, and nested ternaries.
- Keep helpful abstractions when they clarify ownership or isolate a stable concept.
- Remove abstractions that only forward, rename, or hide simple local logic.
- Use repo-local style rules such as `AGENTS.md`, `CLAUDE.md`, README, formatters, and nearby files when they exist.
- Do not impose external style rules that the repo does not already use.
- Document only changes that affect understanding, behavior risk, or future maintenance.

## Stop And Report First

Stop before editing when:

- behavior is not understood
- docs and code conflict on intended behavior
- cleanup would alter product/UX semantics
- DB schema or API contract changes are required
- many unrelated dirty changes touch the same files
- the slice needs a broad mechanical rename
- tests reveal behavior differences after simplification

In those cases, report the finding and propose the smallest safe next step.

## Output Shape

```md
Slice:
- ...

Changed:
- ...

Removed Slop/Bloat:
- ...

Preserved:
- ...

Verified:
- ...

Deferred:
- ...
```

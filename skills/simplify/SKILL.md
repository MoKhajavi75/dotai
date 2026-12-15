---
name: simplify
description: Simplify and clean up recently changed code for clarity, reuse, and efficiency while strictly preserving behavior. Edits modified code in place by default, or reports findings only when asked (for example during MR review).
argument-hint: '[optional: report | base ref | path]'
---

Simplify recently modified code so it is clearer, less repetitive, and cleaner without changing what it does.

## Non-negotiable invariant

**Never change behavior — only structure.** Every observable output, side effect, error code, status, edge case, and public signature stays intact. If a simplification would alter behavior, skip it and note why.

## Scope and mode

Parse `$ARGUMENTS`:

- **Mode:**
  - **Default (edit):** apply clear, high-value simplifications directly, then run the repo's verification checks.
  - **`report`:** read-only pass (use when reviewing someone else's MR or in a throwaway worktree). List concrete simplification findings with `file:line` and proposed changes; never leave edits behind.
- **Target:** default strictly to lines and functions touched in the current branch diff (`<base>..HEAD` against `origin/dev` or `origin/main`) plus any dirty working tree changes. Only inspect outside the diff to check for existing helpers you can reuse or callers affected by a local cleanup. If `$ARGUMENTS` names a specific path, scope to that path.

Never refactor unrelated code outside the target scope.

## Process

### 1. Map the diff and project conventions

1. Read the full diff (`git diff <base>..HEAD` and working tree changes) and every applicable `AGENTS.md` / `CLAUDE.md` rule (including static analysis or Sonar rules such as cognitive complexity limits, no nested ternaries, or language-specific conventions).
2. Understand what the changed code does and what tests cover it before touching anything.

### 2. Inspect through three lenses

For larger diffs (4+ files or 200+ changed lines), spawn parallel read-only `research` subagents via `invoke_subagent` (one per lens below) to spot candidates, then verify every candidate yourself before editing. On smaller diffs, run all three lenses inline.

1. **Reuse and duplication:**
   - New helpers or logic that duplicate an existing utility in the repo (search before keeping a duplicate).
   - Two or more newly added copies of non-trivial logic that must stay in sync and belong in one local helper.
   - Skip coincidental similarity: code that looks similar today but changes for different reasons stays separate.
2. **Clarity and structure:**
   - Deep nesting or long conditionals that flatten cleanly with early returns or guard clauses.
   - Nested ternaries: replace with `if`/`else`, a small helper, or a lookup map.
   - High cognitive complexity functions that split naturally along real boundaries.
   - Redundant indirection: single-use wrapper functions, pass-through variables, pointless intermediate allocations, or dead code/exports left behind by the diff.
   - Comments that narrate what the code already says (keep comments that explain *why*, invariants, or design-frame references).
   - **Clarity beats brevity:** never collapse readable steps into dense one-liners or clever tricks.
3. **Efficiency and hygiene:**
   - Redundant work inside loops, repeated scans over the same collection, or avoidable allocations on hot paths.
   - Sequential `await` calls on independent async operations that can run concurrently where safe.
   - Missing cleanup (listeners, timers, subscriptions) or stale state when inputs/keys change.
   - Skip micro-optimizations that hurt readability without measurable gain.

### 3. Apply and verify (edit mode)

1. Apply only changes that clearly improve the code. Skip taste-only renames, speculative abstractions for one caller, and churn that makes the diff harder to review.
2. Keep existing public APIs, exported types used elsewhere, and test expectations intact. Never weaken or rewrite tests just to match a refactor.
3. Run the repo's relevant checks (formatter, linter, typechecker, and tests for the touched area). If any check fails, fix or revert the offending simplification so everything stays green.

## Report

Keep the report brief and factual:

- **Changes made** (or **Proposed simplifications** in `report` mode): one bullet per change with `file:line`, what was simplified, and why.
- **Considered and skipped:** only non-obvious opportunities intentionally left alone (for example, kept separate because two callers diverge, or skipped to preserve behavior).
- **Verification:** exact check commands run and their outcome (in edit mode).

If the diff is already clean and nothing earns a change, say so and stop.

Focus: $ARGUMENTS

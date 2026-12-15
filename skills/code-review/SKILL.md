---
name: code-review
description: Multi-angle diff and MR code review with confidence filtering. Reviews branch diffs against project rules, correctness, security, performance, and cross-file contracts, verifying every claim against the code before reporting. Reports only, never edits files.
argument-hint: '[optional mode or base ref, e.g. high, origin/dev]'
---

Review the current branch diff (or working tree changes) with high precision and low noise. Find real bugs, broken contracts, security issues, and rule violations. Drop speculation and nitpick spam. Reports only: never edit files, commit, push, or post comments to GitLab/GitHub unless explicitly asked afterward.

## Scope and arguments

Parse `$ARGUMENTS` for two optional inputs:

- **Depth:** `high` enables a deeper pass that traces callers and callees outside the diff and runs parallel independent reviewer subagents. Default is standard depth.
- **Target:** a git ref or range (for example `origin/dev`, `origin/main`, `HEAD~3..HEAD`, or a path). When omitted:
  1. If `HEAD` has commits ahead of `origin/dev` (or `origin/main` if no `origin/dev`), review `<base>..HEAD`.
  2. Include staged and unstaged changes if the working tree is dirty.
  3. If `HEAD` is even with base, review the working tree diff (`git diff HEAD`).

If the diff is empty, say so and stop.

## Process

### 1. Gather context before judging

1. Run `git diff --stat <range>` and `git log --oneline <range>` to map the full scope of the change.
2. Read every `AGENTS.md`, `CLAUDE.md`, and `GEMINI.md` that applies to the touched directories (walk up to the repo root and workspace root). Collect concrete project rules that bear on the diff.
3. Check the goal first: does the change solve a real problem cleanly, introduce new failure modes, silently drop a working capability, or shift cost instead of removing it? If the goal itself is flawed, lead the review with that before line comments.

### 2. Run independent review lenses

For non-trivial diffs (4+ files or 150+ changed lines, or whenever `high` is requested), spawn parallel read-only `research` subagents via `invoke_subagent`, one per lens below, passing each the diff range, the changed file list, and the applicable `AGENTS.md` / `CLAUDE.md` rules. For small diffs, run all lenses inline in this session.

Each lens focuses strictly on what the diff introduces or breaks:

1. **Correctness and contracts:**
   - Logic bugs, inverted conditions, off-by-one, unhandled `null`/`undefined`/`None`/empty states, race conditions, and TOCTOU gaps.
   - Cross-file and cross-repo contracts: callers, callees, schemas, limits, constants, routes, and UI states outside the diff that the change invalidates or leaves out of sync.
   - Cache keys, invalidation, retries, timeouts, and partial failures.
2. **Security, reliability, and performance:**
   - Auth, authz, tenancy boundaries, IDOR, CSRF, untrusted input/prompt injection, secrets or PII leaks in logs/responses.
   - Unbounded work, N+1 queries, blocking I/O on an async event loop, expensive model/network calls on empty or no-op paths, memory/listener/timer leaks, and multi-worker in-memory state.
3. **Project rules, tests, and hygiene:**
   - Strict compliance with every `AGENTS.md` / `CLAUDE.md` rule in scope (for example, DevOps-owned files, migration rules, design tokens/dark mode, Sonar rules).
   - Untested branches added by the diff (especially infrastructure/Redis/fallback/error paths) and tests that mock out the thing under test.
   - Dead exports, orphaned helpers, or stale references created by the diff.

### 3. Verify every finding and filter by confidence

Never trust a subagent report, comment, docstring, commit message, or PR description on faith. Before keeping any finding:

1. Read the actual code on the target head and on the base ref at the exact `file:line`.
2. Trace the real execution path:
   - **"X can happen":** trace from the entry point (route, UI control, job) to the line. Unreachable code is not a bug.
   - **"Y breaks Z":** locate the live caller and verify it still runs against what changed.
   - **External assumptions** (another service, database, team decision): turn into a `question`, never state as fact.
3. Score confidence from `0` to `100`:
   - **90–100:** Proven bug, broken contract, or direct violation of an explicit rule in `AGENTS.md` / `CLAUDE.md`.
   - **80–89:** Verified, realistic failure mode or significant quality/test gap with a clear fix.
   - **Below 80:** Speculative, stylistic, already caught by linters/typecheckers, or pre-existing untouched code. **Drop it.**

Drop these false positives automatically:

- Pre-existing issues in untouched code unless the diff relies on them or breaks them.
- Formatting, import order, or style issues a linter or formatter already checks.
- Subjective naming or structural preferences with no concrete bug or maintainability cost.
- Claims whose line numbers or quotes were not checked on the current head.

### 4. Report

Keep every finding short, direct, and actionable. No filler, no praise blocks, no restating the diff.

- **Verdict on the goal:** 2 to 3 sentences on whether the change is sound and ready, plus any scope or dropped-capability concerns.
- **Summary table:** every surviving finding ordered by severity (`blocking`, `should fix`, `nit`, `question`), with columns `File`, `Line`, `Severity`, `Confidence`, and `Point` (one line).
- **Finding details:** one compact bullet per finding (location, concrete failure path, concrete fix). Group same-root-cause occurrences into one bullet. Drop empty sections. If no findings pass the confidence gate, say so plainly.

Focus: $ARGUMENTS

# Skills

My own skills. One folder each, `SKILL.md` inside.

## Install One

```bash
pnpx skills add MoKhajavi75/dotai --skill NAME -a claude-code -y       # one
pnpx skills add MoKhajavi75/dotai --skill NAME -a claude-code -y -g    # one (global)
```

## Install All

```bash
pnpx skills add MoKhajavi75/dotai -a claude-code -y         # all
pnpx skills add MoKhajavi75/dotai -a claude-code -y -g      # all (global)
```

---

## [`mvp`](./mvp/) — phased delivery

Cuts a feature list into 3–5 phases where **every phase contains every feature** — shallow at first, deeper each round. Skateboard, then scooter, then bike, then car. Prevents the "one feature finished, the rest missing" delivery a client can't react to, and makes progress visible every phase instead of once at the end.

```
/mvp plan     turn a feature list into a phased ROADMAP.md
/mvp status   current phase, what's left, what's faked
/mvp build    implement the current phase — hard stops at the phase boundary
/mvp next     close the phase, promote and re-scope the next one
/mvp demo     client-facing note for the current phase
```

State lives in `ROADMAP.md` in the project root, with a ledger of every shortcut taken and the phase that pays it off. Manual-only — `disable-model-invocation`, so it never fires on its own.

## [`audit`](./audit/) — production readiness

Principal-engineer review before launch: bugs, security holes and data leaks, DB schema and index problems, performance, reliability, concurrency, observability, architecture, and dead weight. Traces the hot paths end to end, then proposes concrete fixes, including DB migrations with DDL, zero-downtime notes, and the `EXPLAIN` to verify them. Asks before spawning parallel agents on big repos. Reports only, never fixes. Every finding cites `file:line`; ends with a verdict and a fix order.

```
/audit [optional path or area]
```

## [`qa`](./qa/) — test coverage review

Senior QA pass: maps features into risk-ranked scenarios across unit, integration, component, E2E, and native layers, checks which ones existing tests really prove, runs the suite, and triages red tests as bug, broken test, or flaky. Reports by default; `write` adds the missing tests, mocks only at boundaries, proves each new test can fail, and never forces green. Real bugs stay red and get reported, not patched. Asks before spawning parallel agents on big repos.

```
/qa [optional path or feature]         report gaps and suspected bugs
/qa write [scenario IDs | critical]    write the missing tests
```

## [`commit`](./commit/) — atomic commits

Splits the working tree into one logical change per commit, staging hunks where a file mixes concerns, ordered so each commit builds on its own. Conventional Commits, ≤50 char subject, plus a short body explaining why only when the diff can't. Matches repo history and commitlint config, stops on secrets or debug leftovers, never skips hooks, never pushes.

```
/commit [optional scope or focus]
```

## [`estimate`](./estimate/) — VPS sizing

Infers the stack from the codebase, asks only what it can't determine, then outputs a RAM/CPU table per concurrency tier plus the formula it used.

```
/estimate [app or stack description]
```

## [`code-review`](./code-review/) — diff and MR review

Multi-angle code review for branch diffs and MRs (intended for Antigravity; not linked into Claude Code to avoid colliding with its built-in command). Runs independent passes for correctness/contracts, security/reliability/performance, and project rules/tests, verifies every claim against the actual code at `HEAD` and base, and filters out anything under an 80/100 confidence gate. Reports only, never edits files.

```
/code-review [optional: high | base ref]
```

## [`simplify`](./simplify/) — behavior-preserving cleanup

Simplifies recently changed code for reuse, clarity, and efficiency without changing what it does (intended for Antigravity; not linked into Claude Code). Scoped strictly to the current diff, favors explicit readability over clever one-liners, and runs repo checks after editing. Supports a read-only `report` mode for reviewing someone else's MR.

```
/simplify [optional: report | base ref | path]
```

## [`agents-md`](./agents-md/) — project agent rules

Creates, audits, trims, or migrates project instructions into a clean `AGENTS.md` as the single vendor-neutral source of truth. Consolidates `CLAUDE.md`, `GEMINI.md`, Cursor, Copilot, Windsurf, Cline, and other agent rule files, verifies every claim against live code, strips git-history prose, and scales by byte size: one self-contained file for small repos, or a compact `<24 KB` router with on-demand `docs/agents/*.md` domain docs for large ones.

```
/agents-md [optional: init | audit | migrate | path]
```

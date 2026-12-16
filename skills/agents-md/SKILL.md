---
name: agents-md
description: Create, audit, trim, or migrate project agent rules into a clean AGENTS.md (single-file for small repos, or a compact <24 KB router with on-demand docs/agents/*.md references for large repos). Consolidates CLAUDE.md, GEMINI.md, Cursor, Copilot, Windsurf, Cline, and other agent rule files into one vendor-neutral source of truth without drift or history bloat.
argument-hint: '[optional: init | audit | migrate | path]'
---

Create, audit, trim, or migrate a repository's agent instructions into a crisp, verified `AGENTS.md` setup that works across coding agents without context waste or truncation.

## Non-negotiable invariants

1. **`AGENTS.md` is the canonical, vendor-neutral source of truth.** Never duplicate rules across tool-specific files.
2. **Hard byte budget (`< 24,000` bytes per rule file; target `≤ 12 KB` for root `AGENTS.md`).** Several harnesses (such as Antigravity) truncate each rule file at `24,000` bytes *after* expanding `@include` / `@[label](path)` directives and enforce an aggregate always-on budget (~20,000 tokens). Never use `@include` to dodge size limits; link plain Markdown files so agents read them on demand.
3. **Single source of truth.** Each rule lives in **one** file. Root `AGENTS.md` never repeats subsystem specs; domain docs never repeat global commands or stack boilerplate.
4. **Verify every claim against live code.** Check every file path, script, command, env var, route, schema constraint, and symbol before writing or keeping it. Never carry forward unverified statements.
5. **Invariants over git archaeology.** Keep active constraints, non-obvious traps, and cross-file sync contracts ("changing X also requires updating Y"). Cut changelog stories ("previously used X", "replaced in v1.2", deleted files/flags, fixed one-off bugs with no recurring trap) and anything obvious from manifests, directory layout, or types.
6. **Embed a same-commit living-doc rule in every `AGENTS.md`.** Every root `AGENTS.md` created or updated by this skill must instruct agents that after any change affecting documented commands, architecture boundaries, routes, schema rules, invariants, cross-file contracts, or known risks, they must update `AGENTS.md` (or the owning `docs/agents/*.md` file) **in place** (replace stale facts, never append changelog history) and include that doc update **in the same commit** as the change while staying under `24,000` bytes.

## Scope and modes

Parse `$ARGUMENTS` for an optional mode (`init`, `audit`, `migrate`) and/or target path. When omitted, auto-detect from the repository state:

- **`init` (Bootstrap — no agent rules yet):**
  1. Read manifests (`package.json`, workspace configs, `pyproject.toml`, `Cargo.toml`, `go.mod`), lockfiles, linters/formatters/hooks, CI workflows, Dockerfiles, `.env.example`, and entrypoints.
  2. Document stack and runtime versions, exact dev/test/lint/typecheck/build commands, destructive-operation guards, core architecture boundaries, and non-obvious gotchas.
  3. Skip generic engineering advice the model already knows and skip full directory dumps that rot quickly.

- **`migrate` (Consolidate multi-agent formats into `AGENTS.md`):**
  1. Scan the repository for legacy or vendor-specific instruction files, rule directories, and skill folders:
     - **Instruction files:** `CLAUDE.md`, `CLAUDE.local.md`, `GEMINI.md`, `CODEX.md`, `CONVENTIONS.md`, `.github/copilot-instructions.md`, `.github/instructions/*.instructions.md`, `.gemini/styleguide.md`, `.aider.conf.yml` (conventions entries).
     - **Rule files and folders:** `.cursorrules`, `.cursor/rules/*.{mdc,md}`, `.windsurfrules`, `.windsurf/rules/*.md`, `.clinerules` (file or directory), `.roo/rules/*.md`, `.continue/rules/*.md`, `.claude/rules/*.md`, `.agent/rules/*.md`, `.agents/rules/*.md`.
     - **Project-committed skills:** `.claude/skills/*`, `.cursor/skills/*`, `.github/skills/*` → relocate to `.agents/skills/<name>/SKILL.md` (the cross-agent skill discovery path). If the repo tracks a skill lockfile (such as `skills-lock.json`) and runs a formatter, add `.agents` to the formatter ignore file (such as `.prettierignore`) so third-party skill files stay verbatim.
  2. Deduplicate overlapping rules, resolve contradictions against the live codebase, and merge surviving invariants into `AGENTS.md` (and `docs/agents/*.md` if Tier 3 applies).
  3. **Preserve framework-managed blocks** (for example, Next.js `<!-- BEGIN:nextjs-agent-rules --> ... <!-- END:nextjs-agent-rules -->` inside `AGENTS.md`) so dev servers do not dirty the working tree.
  4. Update stale code/test/doc comments pointing to old rule filenames (such as `CLAUDE.md` or `GEMINI.md`) and delete superseded rule files. Only leave a thin pointer or symlink if the user explicitly confirms they still run a tool that cannot read `AGENTS.md`.
  5. **Ask before deleting non-rule local settings** (such as `.claude/settings.local.json`, MCP configs, or personal `*.local.*` files).

- **`audit` (Trim, de-drift, and re-tier existing `AGENTS.md`):**
  1. Measure current byte sizes (`wc -c`) across `AGENTS.md` and any linked docs.
  2. Verify every path, command, route, env var, schema rule, and convention against live source code; fix drift and internal contradictions.
  3. Strip git-history prose, deleted-code anecdotes, duplicated rules, and code restatements.
  4. Apply the size tier below based on the **post-trim** byte count.

## Size tiers

Decide the file structure **after** trimming history bloat and fluff. Never split a small repository prematurely.

| Tier | Trimmed size | Structure |
|---|---|---|
| **1 — Single file** | `≤ 12 KB` | Keep one self-contained root `AGENTS.md`. Zero `docs/agents/` files; extra indirection wastes tool calls on small repos. |
| **2 — Tighten first** | `12–20 KB` | Stay single-file if concerns overlap tightly. Extract `1–3` heavy domain specs only when distinct subsystems rarely overlap in one task. |
| **3 — Router + domain docs** | `> 20 KB` (or large monorepos) | Keep root `AGENTS.md` at `6–12 KB` (strictly `< 20 KB`) as a router, and split subsystem details into `3–7` cohesive domain files under `docs/agents/<domain>.md` (each `< 20 KB`). |

### Tier 3 router rules

- **Root `AGENTS.md` owns only repo-wide context:** stack and runtime versions, workspace commands, env and destructive-action guards, test/lint/hook contracts, core architecture boundaries, repo-wide domain conventions, known risks, and the routing table.
- **Make the routing table mandatory and trigger-driven:** Agents ignore passive "see also" links. Precede the table with an explicit instruction (*"Before editing code, schemas, tests, or config in an area below, read its reference document first:"*) and list concrete directory, module, route, or component triggers per row:

  ```markdown
  | Area / Trigger | Reference | Covers |
  |---|---|---|
  | `src/auth/**`, `/login`, `src/middleware.ts` | [docs/agents/auth.md](docs/agents/auth.md) | Session cookies, RBAC, rate limits |
  ```

- **Group by domain, not per component:** Keep `3–7` cohesive files (for example `auth-and-users.md`, `payments.md`, `ui-and-tables.md`) so one file read covers a task instead of chasing dozens of tiny fragments.
- **Nested `AGENTS.md`:** Place an `AGENTS.md` in a monorepo sub-package only when a framework manages it (such as Next.js) or that package has an independent language/toolchain. Keep domain references linked from the root router.
- **Container hygiene:** When a repo has `.dockerignore` or `Dockerfile.dockerignore` covering the repo root, exclude `docs` (or `docs/agents`) and `.agents` so doc edits do not bust container image caches.

## What earns a line vs. what gets cut

**Keep:**
- Exact non-obvious commands, flags, env vars, and destructive-operation guards.
- Hard architectural boundaries (entrypoints, client/server fetch splits, auth guards vs helpers).
- Cross-file sync contracts ("adding a field requires updating these 6 files"; "keep constant X synced with Y").
- Security, privacy, and data-integrity invariants ("always use explicit `select` so `adminNote` never leaks"; "never `unlink` in GC").
- Intentional oddities that look like bugs ("`as any` cast is intentional — do not remove"; "keep `dir='rtl'` on portals").
- Framework, native-addon, or bundler workarounds, parked tests, and known unresolved risks.

**Cut:**
- Changelog narratives ("in v1.12 we replaced X with Y", "an earlier version used float").
- Descriptions of deleted files, removed flags, or retired config keys with no active trap.
- Generic best practices any model already knows ("write clean TypeScript", "handle errors properly").
- Exhaustive file trees or line-by-line restatements of schemas, routes, and component props that one file read reveals directly.

## Verification

Before reporting completion:

1. Check byte sizes with `wc -c AGENTS.md` (and `docs/agents/*.md` when present). Confirm root `AGENTS.md` and every rule file sit well below `24,000` bytes.
2. Confirm every relative Markdown link and referenced repo path exists on disk.
3. Grep tracked files for stale legacy rule filenames (`CLAUDE.md`, `GEMINI.md`, `.cursorrules`, etc.) when migrating.
4. Confirm root `AGENTS.md` includes the same-commit living-doc sync rule so future changes keep agent docs up to date.
5. Run the repo's formatter/linter check (for example `prettier --check`) on modified files if configured. Do not commit or push unless explicitly asked.

## Report

Keep the report brief and factual:

- **Byte sizes:** before and after (`wc -c` per file).
- **Drift and contradictions fixed:** bullet list with verified `file:line` references.
- **Migrated or removed files:** legacy rule files, relocated skills, updated ignore files.
- **Resulting map:** final `AGENTS.md` + any `docs/agents/*.md` layout and verification command results.

Focus: $ARGUMENTS

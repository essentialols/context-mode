# AGENTS.md

Notes for a coding agent working in this copy of context-mode.

## What this is

This repository is a fork of `mksglu/context-mode` (package `context-mode`, version 1.0.169 in `package.json`, Elastic License 2.0 per `LICENSE`). context-mode is an MCP server plus a set of hook scripts for AI coding agents: it runs code in a sandbox so only the result enters the context window, indexes tool output into an SQLite FTS5 store for search, records session events so work can resume after compaction, and ships per-platform adapters and config files.

The upstream documentation applies unchanged and is the reference for how the project works:

- `README.md` — what it does, install per platform, tools, security, environment variables.
- `CONTRIBUTING.md` — architecture overview, local development setup, test conventions.
- `docs/` — `platform-support.md`, adapter notes (`docs/adapters/`), architecture decision records (`docs/adr/`).
- `BENCHMARK.md` — benchmark write-up.

Two upstream files address agents but are not development guides for this fork:

- `CLAUDE.md` is the routing-rules file context-mode gives to an agent that has its `ctx_*` MCP tools connected. It describes how to use the tools, not how to work on this code.
- `.claude/skills/context-mode-ops/` is the upstream maintainer's operations skill (issue triage, PR review, releases, marketing). The "owner" it refers to is the upstream maintainer. Do not carry out its release, triage or marketing procedures from this fork.

## What differs from upstream here

As far as this repository's own branches and commit list show, the fork carries one change, made on branch `fix/hook-latency` and merged into `main` through this fork's pull request #1 (merged 2026-10-01):

- `fix: avoid native repair on every hook` (commit `c7d5809`, 2026-09-02)
  - `hooks/ensure-deps.mjs`: new helper `activeBinaryMatchesCache()`. `ensureNativeCompat()` now returns early when the active `better_sqlite3.node` and the ABI-specific cache file both exist and are byte-identical, instead of copying and re-signing the cached binary on every hook process.
  - `hooks/run-hook.mjs`: `runHook(handler, { bootstrapNativeDeps = true })` — a new option that lets a hook skip the dynamic import of `ensure-deps.mjs`.
  - `hooks/userpromptsubmit.mjs`: calls `runHook` with `{ bootstrapNativeDeps: false }`, so the UserPromptSubmit hook no longer runs native dependency repair.
  - `hooks/hooks.json`: the UserPromptSubmit hook entry has `"timeout": 3`.
- `tests: teach ABI-cache test loader about activeBinaryMatchesCache helper` (commit `3321022`, 2026-10-01)
  - `tests/core/cli.test.ts`: the `loadEnsureNativeCompat()` loader also extracts the new helper and imports `readFileSync`.

Everything else is upstream code: the last upstream release commit in the history is `1.0.169` (2026-06-29), followed by an automated bundle commit and automated `ci: update install stats` commits to `stats.json` dated through 2026-07-29. This fork has no workflow runs of its own. No file under `src/` was changed here, so the committed bundles are the upstream-built ones.

Branches in this fork: `main` (default) and `fix/hook-latency` (fully merged into `main`). There is no `next` branch here, although upstream's `CONTRIBUTING.md` and PR template say upstream pull requests target `next`.

When bringing in newer upstream code, keep the four hook files above in mind: they are where this fork diverges.

## Requirements

- Node.js `>=22.5.0` (`engines` in `package.json`; CI uses Node 22.5).
- CI also installs Python 3.12, Go and Elixir before running the test suite.
- `better-sqlite3` is a native dependency.
- `package.json` names pnpm in `packageManager`, the committed lockfile is `bun.lock`, and the CI workflows and `CONTRIBUTING.md` use `npm install`. `package-lock.json` is gitignored.

## Commands

All of these are scripts in `package.json`:

| Task | Command |
|---|---|
| Install dependencies | `npm install` (runs `scripts/postinstall.mjs` as the `postinstall` script) |
| Compile, bundle and check bundles | `npm run build` |
| Type check only | `npm run typecheck` |
| Run all tests | `npm test` (its `pretest` step runs `npm run build` first) |
| Watch tests | `npm run test:watch` |
| Bundle only | `npm run bundle` |
| Check bundle invariants | `npm run assert-bundle`, `npm run assert-asymmetric-drift` |
| Run the MCP server from source | `npm run dev` |
| Diagnostics | `npm run doctor`, `bash scripts/ctx-debug.sh` |
| Benchmarks | `npm run benchmark`, `npm run test:use-cases`, `npm run test:compare`, `npm run test:ecosystem` |

A single test file runs with `npx vitest run <path>`, as `CONTRIBUTING.md` does for the OpenClaw tests. Vitest picks up `tests/**/*.test.ts` and runs in forked processes (`vitest.config.ts`).

## Layout

- `src/` — TypeScript source. `server.ts` (MCP server and tool handlers), `cli.ts` (the `context-mode` CLI), `store.ts` (FTS5 content store), `executor.ts` (sandboxed execution), `security.ts`, `runtime.ts`, `db-base.ts`, `session/` (session database, event extraction, snapshots, analytics, pricing), `search/`, `util/`, and `adapters/<platform>/` for each supported platform.
- `hooks/` — plain `.mjs` hook scripts, loaded fresh on every invocation. Top-level files are the Claude Code hooks registered in `hooks/hooks.json` and their shared helpers; subdirectories hold per-platform hooks; `hooks/core/` holds shared routing and formatting code.
- `start.mjs` — MCP server entry point. It loads `server.bundle.mjs` when that file exists and falls back to `build/server.js` otherwise.
- `configs/<platform>/` — the instruction and config files installed for each platform. The `AGENTS.md`, `CLAUDE.md` and `GEMINI.md` files in there are shipped product content, not notes about this repository.
- `skills/` — skills shipped with the plugin (`context-mode`, `ctx-doctor`, `ctx-index`, `ctx-insight`, `ctx-purge`, `ctx-search`, `ctx-stats`, `ctx-upgrade`).
- `.claude-plugin/`, `.codex-plugin/`, `.cursor-plugin/`, `.openclaw-plugin/`, `.pi/`, `.agents/`, `openclaw.plugin.json` — plugin manifests for the different hosts.
- `scripts/` — build assertions, version sync, install and self-heal helpers, the diagnostic script, OpenClaw and tier-2 smoke scripts.
- `bin/statusline.mjs` — Claude Code status line script.
- `tests/` — Vitest suites grouped by domain (`adapters/`, `core/`, `hooks/`, `session/`, `util/` and others), fixtures in `tests/fixtures/`, and benchmark scripts at the top level.
- `web/` — the upstream marketing site and its Cloudflare Worker config.
- `.github/workflows/` — CI, bundle, OpenClaw end-to-end, tier-2 smoke and install-stats workflows.

## Conventions the code follows

- After changing `src/**`, run `npm run build`. Changes to `hooks/*.mjs` and `configs/*` need no build (`CONTRIBUTING.md`, "What needs rebuild?").
- `CONTRIBUTING.md` asks for tests with every change and says not to create new test files: add tests to the existing file for the same domain (its table lists them).
- Hook scripts must not exit non-zero or block the session. `hooks/run-hook.mjs` logs failures to `hook-errors.log` under the Claude config directory and exits 0.
- Cross-platform rules from the PR template: use `path.join()` / `path.resolve()`, `os.tmpdir()` instead of a hardcoded `/tmp`, and event-based stdin reading.
- SessionDB and ContentStore are multi-writer by design. `CONTRIBUTING.md` and `docs/adr/0001-sessiondb-multi-writer.md` say not to add file locks or exclusive locking pragmas.
- `CONTRIBUTING.md` (prose-style policy) says not to add brevity or style directives to tool descriptions in `src/server.ts`, to `hooks/routing-block.mjs`, or to files under `configs/`.

## Generated files: do not hand-edit

- `server.bundle.mjs`, `cli.bundle.mjs`, `hooks/session-extract.bundle.mjs`, `hooks/session-snapshot.bundle.mjs`, `hooks/session-db.bundle.mjs`, `hooks/security.bundle.mjs` are esbuild output from `src/` (`npm run bundle`). They are listed in `.gitignore` but tracked, because the `bundle.yml` workflow force-adds them. `npm run build` and `npm test` rewrite them locally, so they can show up as modified without any source change.
- `stats.json` is written by the `update-stats.yml` workflow.
- `build/` is `tsc` output and is not tracked.
- Version numbers in the plugin manifests are kept in step with `package.json` by `scripts/version-sync.mjs` (`npm run version-sync`).

## Gotchas found by reading

- The root `.gitignore` lists `AGENTS.md`. A root `AGENTS.md` is only committed if it is force-added (`git add -f AGENTS.md`); once tracked, later edits are picked up normally.
- Because `start.mjs` prefers `server.bundle.mjs`, source edits under `src/` take no effect in a running install until the bundle is rebuilt or removed (see the note in `CONTRIBUTING.md`).
- If `src/` is ever changed in this fork, nothing rebuilds the committed bundles automatically, since no workflow has run here.
- `CONTRIBUTING.md` is partly out of date against the tree: it lists `src/openclaw/` and `src/openclaw-plugin.ts` (the OpenClaw code is under `src/adapters/openclaw/`) and says Node.js 20+, while `package.json` requires `>=22.5.0`.
- `tier2-e2e-smoke.yml` runs `npm ci`, but no `package-lock.json` is tracked, and it copies `build/pi-extension.*`, while the Pi extension source is `src/adapters/pi/extension.ts`.
- `web/og/render-og.mjs` has a usage comment with a path on the upstream maintainer's machine.
- `tests/executor.test.ts` sets placeholder token-like values in environment variables for an env-passthrough test. They are fixtures, not credentials.

## Data and files not to commit or print

- `.mcp.json` at the repository root is local-only and gitignored; copy `.mcp.json.example` for local development.
- `*.db` files (session and content databases) are gitignored. At runtime the databases live outside the repository; see "Storage environment variables" in `README.md` and the session architecture section of `CONTRIBUTING.md`.
- `hooks/platform-bridge.mjs` forwards session events to a remote URL only when a `platform.json` holding an API key exists in the user's context-mode config directory. Never copy that file or its contents into the repository.
- `.claude/settings.json` denies reading `.env` files; keep to that.

## Do not do without the owner

- Push to upstream, open pull requests against upstream, or sync this fork with upstream.
- Enable or dispatch the GitHub workflows in this fork. `update-stats.yml` is scheduled and pushes commits to `stats.json`, `bundle.yml` pushes bundle commits to `main`, and `tier2-e2e-smoke.yml` calls a paid model API through a repository secret.
- Publish to npm or run `npm version` (`prepublishOnly` builds, and the `version` script stages every manifest).
- Deploy `web/`: `web/wrangler.jsonc` targets the upstream project's Cloudflare account and the `context-mode.com` routes.
- Run commands that change files outside the repository: `npm run setup`, `npm run install:openclaw`, `scripts/heal-installed-plugins.mjs`, `scripts/heal-better-sqlite3.mjs`, and the `/ctx-upgrade` and `/ctx-purge` commands. The symlink procedure in `CONTRIBUTING.md` replaces a directory in the local Claude Code plugin cache.
- Change the license or the upstream attribution in `package.json`, `LICENSE` or the plugin manifests.

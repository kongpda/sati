# Implementation plan: server-first sati in Laravel Rust

The build order for ADR 0011. The work happens in a new repository, `kongpda/sati-next`, created in R0. The copy in `kongpda/sati-next` is the one kept up to date; the copy in the old repo is frozen at acceptance. Work one phase at a time, top to bottom, and tick `- [x]` in the same commit as the work, as `AGENTS.md` asks for `PLAN.md`. A phase starts only when the previous phase's gate passes. Record gate results and choices made on ambiguous items in `docs/progress.md`.

**Rules for every phase**

- Every write is one transaction and writes one activity row.
- Every input is validated: `serde` with `deny_unknown_fields` plus the framework's typed validation on the server, and `crates/domain` constructors that refuse invalid values.
- No `unwrap()` or `expect()` outside tests. `unsafe_code = "forbid"` in the workspace lints.
- Run `cargo fmt --check && cargo clippy --workspace --all-targets -- -D warnings && cargo test --workspace && cargo deny check` before every commit, and in CI.
- Pin the exact Laravel Rust version in `Cargo.toml` (`=0.x.y`), and upgrade it on purpose, one version at a time, with its `UPGRADE.md` notes.
- Work happens in the new repository (see `architecture.md`, Repository layout). The old TypeScript repo is only read, to port tests and behaviour.
- Each capability works through the agent (MCP/CLI) and through the web app, with a parity test.
- A test is ported from the TypeScript suite when it checks a rule callers rely on. Note the source test file in a comment on the first case.

Sizes: S is up to 3 days of agent work, M up to 2 weeks, L up to 4 weeks.

**Working with agents in Rust**

- Agents run `cargo check -p <crate>` while editing and the full checks above only before a commit.
- Keep `crates/domain` small and free of the framework, so most rule changes rebuild in seconds.
- Use sccache locally and in CI, and a large machine for clean builds.
- Give server, async, concurrency and auth work to strong models. A task marked `light` (renames, docs, test cases, one-file edits) can go to a small model; the claiming agent runs `cargo check` and the tests on its result.
- Use the agent skills that `laravel new --rust` ships in `.agents/skills/`; do not overwrite them with sati's rules.

---

## R0 — Decide and spike (S)

- [x] Owner accepts ADR 0011, or sends it back with changes (accepted 2026-12-06)
- [x] Owner decides the items marked **Owner** in `feature-review.md`: cut the people-facing terminal UI, fold `scan` into `init`, cycles, semantic recall
- [ ] Create the new repository `kongpda/sati-next` (private): Cargo workspace with `crates/domain`, `crates/api`, `cli/`; `[workspace.lints]` with `unsafe_code = "forbid"`; `deny.toml`; `rust-toolchain.toml`; CI running the checks above
- [ ] Copy `docs/rewrite/`, ADR 0011 and `docs/guide/agent-workflow*.md` into it; write its `AGENTS.md` (rules above, layout, commands, and that `../sati` is read only)
- [ ] `laravel new server --rust` inside it; the app builds, serves and runs its tests in CI
- [ ] Check the eight facts listed at the end of `architecture.md`, and write each answer into it:
  - [ ] personal access tokens
  - [ ] mounting rmcp on the router
  - [ ] Postgres arrays, `jsonb`, advisory locks and `ON CONFLICT … RETURNING`
  - [ ] Reverb and live props on self-hosted Docker
  - [ ] parallel database tests
  - [ ] build times with sccache
  - [ ] OAuth 2.1 endpoints for MCP connectors
  - [ ] claude.ai or Claude Desktop, and ChatGPT, add the server as a connector
- [ ] Spike: a `claims` table and one endpoint. 50 concurrent claimers on one task produce exactly one winner, in a test that runs 100 times
- [ ] Spike: two concurrent `lock_acquire` calls on overlapping globs, with no locks before them: exactly one succeeds, 100 runs
- [ ] Spike: rmcp at `/mcp` with a bearer token; Claude Code connects over HTTP and calls one tool
- [ ] Spike: one Inertia React page with a live prop that updates when another request writes
- [ ] Measure clean and incremental build times; record them in `docs/progress.md`
- [ ] Copy the CI shape from Proofr or Deplr where it fits: caching, sccache, cargo-dist releases

**Gate:** all spikes pass, the facts are written down, and the ADR is accepted. If two or more facts fail with no workaround, stop and return to the owner with the TypeScript Phase 6 fallback from the ADR.

## R1 — The domain crate (M)

`crates/domain` holds the rules with no I/O, no async and no framework. It is the successor of `packages/core/src/domain` and the rule parts of `packages/core/src/services`.

- [ ] IDs: prefixed ids (`tsk_`, `feat_`, `dec_`, `note_`, `mil_`, `lck_`, `card_`, `act_`, `prj_`), generation, and short-handle parsing with the same alphabet and minimum length as today
- [ ] Entities and limits: the types for every table in `architecture.md`, with today's limits from `LIMITS` (title, body, short text, path, facts, checklist)
- [ ] Path rules: repo-relative paths, globs, external keys, card paths (port of `RepoPath`, `CardPath`, `isExternalKey`)
- [ ] The status machine: allowed moves; who may move to `done` (review modes `agents`, `all`, `none`); review unblocks dependents (ADR 0010)
- [ ] Claims: lease, heartbeat, fencing token check (the token is the claim's own, so the holder's updates keep it valid), waiting on a person, the "held by" error with its hint
- [ ] "Today" in the project's time zone for due dates, overdue work and `--since 7d`, with cases on both sides of midnight UTC
- [ ] The ready queue: dependencies (a deleted dependency stops blocking), priority, due date, effort; picking the top task
- [ ] Locks: exclusive and shared; glob overlap, using `globset` with the same semantics as micromatch, checked against a shared table of cases
- [ ] The guard: map deleted and changed lines to features; block deleting a protected shipped feature's files without a decision; the removal ratio; warn on unprotected shipped features; the escaped-quote case from WP0
- [ ] Brief: assembly and the 1,500-token cap, sections in today's order plus the project overview; text from records is fenced as data
- [ ] Recall ranking (ADR 0007): recency, the files being edited, the 1,000-token cap
- [ ] Changes: plain, changelog (Added, Changed, Fixed, Removed) and digest formats; the feature list
- [ ] Inbox: the rule from `packages/core/src/domain/inbox.ts`, including the one mention rule
- [ ] Templates: parse the Markdown template format; the three starters as embedded files
- [ ] Plan import: a Markdown checklist to tasks
- [ ] Secret scan: port of `packages/core/src/domain/secrets.ts` with its cases
- [ ] Khmer word segmentation for search (ICU4X), with the Phase 9e cases
- [ ] Error type with today's codes (`held`, `stale`, `blocked`, `not_found`, `forbidden`, `invalid`) and hints
- [ ] Port the rule tests from `packages/core` as table-driven tests under `crates/domain/tests/`
- [ ] Property tests (proptest) for glob overlap and the status machine: no sequence of allowed moves reaches a state the machine forbids

**Gate:** every ported case passes, and `cargo test -p domain` finishes in under 10 seconds. A list in `docs/progress.md` names each TypeScript rule test and the Rust case that replaces it, or the reason it was dropped (for example, it tested the snapshot).

## R2 — Server core: data, auth, REST (L)

- [ ] Migrations for every table in `architecture.md` except those marked P2; indexes for project-scoped lists, claims by task, locks by project, activity by time, full-text search
- [ ] Models for each table
- [ ] Workspaces, users, memberships and roles; sign-in with GitHub and Google, plus email for people without either
- [ ] Agent tokens: create (shown once), list by prefix, revoke, scope, expiry, `last_used_at`; middleware that resolves user, token and project
- [ ] Project-scope middleware: every query filtered by project and membership; personal-scope records filtered by owner in the query layer
- [ ] Services that call `crates/domain` inside one transaction and write the activity row: tasks, claims, completions, review, checklist, handoffs, comments, features, locks, decisions, notes, cards, milestones, templates, overview
- [ ] Optimistic updates: `expectedVersion` on every update; a stale one returns `409` with the current record
- [ ] Claim and lock writes as designed in `architecture.md` (task row `FOR UPDATE` then the `ON CONFLICT` claim; lock writes behind a per-project advisory lock); leases compared with the database's `now()`
- [ ] Actors: one per user, and one per user, tool and worktree for agents, created on first use
- [ ] Agent sessions: open, heartbeat on any call, close on disconnect or idle; claims released after the 5-minute grace period unless the same actor starts a new session in it
- [ ] Scheduled job: clear expired claims and locks every minute and broadcast the change
- [ ] `/api/v1` for every resource listed in `architecture.md`, with errors in the same shape as today
- [ ] Full-text search index across every kind of record, with Khmer segmentation
- [ ] Brief, recall, search, changes and inbox endpoints
- [ ] Activity list with filters, and undo of one row when the record has not changed since
- [ ] An OpenAPI 3.1 document for `/api/v1`, checked in CI against the routes
- [ ] Secret scan on writes of cards, notes, comments, decisions and the overview
- [ ] Rate limits per token and IP
- [ ] Tests: an HTTP test per endpoint, with one refusal case each (wrong project, viewer writing, stale version, personal record of another user)

**Gate:** a scripted session through REST alone works end to end: create a project, create tasks with dependencies, claim, lock, check a feature, complete with files, approve, record a decision, save and recall a card, get the brief and the changelog. The 50-claimer test passes against the real endpoint.

## R3 — MCP on the server (M)

- [ ] rmcp Streamable HTTP at `/mcp`, behind the token middleware, with the `Origin` check
- [ ] OAuth 2.1 for connectors: protected-resource and authorization-server metadata, dynamic client registration, authorize with PKCE, token and refresh, a consent page that picks projects and access; each grant stored as an agent token
- [ ] The 25 tools in `architecture.md` (21 in a general project), each a thin call into the R2 services, with input schemas generated from the `crates/api` types
- [ ] Compact answers stay: `task_list` and `search` return short rows unless `detail: "full"`
- [ ] Aliases `context_get` and `context_put` for one release, marked deprecated in their descriptions
- [ ] Resources: `sati://workflow` (code and general variants, ported from `docs/guide/agent-workflow*.md`), `sati://project/overview`, `sati://project/roadmap`, `sati://feature/{id}`
- [ ] Prompts: `start-task`, `finish-task`, `plan-feature`
- [ ] A general project leaves out the feature and lock tools, as today
- [ ] Each MCP connection opens an agent session; closing it starts the claim grace period
- [ ] Tests: each tool through an MCP client against the running server; token scope enforced (a read token cannot claim)

**Gate:** Claude Code, connected over HTTP with a token and no CLI, runs the full agent loop (brief, claim, check, lock, complete, record) on a test project. Codex and Cursor connect and list the tools. Claude Desktop adds the server as a connector through OAuth and answers "what is left for the launch?" from it.

## R4 — The Rust CLI (M)

- [ ] `cli/` with clap; global `--json`, `--project`, `--no-color`; today's exit codes
- [ ] `sati login`: device flow in the browser; token in the OS keychain (the `keyring` crate), falling back to `~/.config/sati/credentials` with mode 0600
- [ ] `sati init`: find or create the project on the server; write `.sati.json`, or `sati.project` in `.git/config` with `--private`; MCP configs for the tools found or chosen; the AGENTS.md block of at most 8 lines; `@AGENTS.md` in CLAUDE.md; Claude Code hooks; git `pre-commit` and `pre-push`. Never overwrite a hook that is not ours; report it instead
- [ ] `sati init --uninstall`: remove exactly what `init` wrote
- [ ] `sati link`: join an existing project in a fresh clone
- [ ] The agent commands in `architecture.md`, each calling `/api/v1` through `crates/api`
- [ ] `sati mcp`: a stdio proxy to `/mcp` that adds branch, worktree, `HEAD`, git blob hashes for card paths, changed paths for `feature_check` with `diff: true`, and sibling-worktree overlap
- [ ] The guard: `--staged`, `--range`, `--hook` (the Claude Code `PreToolUse` input), with the conditional-request cache (500 ms timeout), cached locks only warning, and the fail-open and strict rules from `architecture.md`; `SATI_GUARD=off` logged as an activity row
- [ ] `SATI_TOKEN` for CI and machines without a keychain; a GitHub Actions example that runs `sati guard --range` with `SATI_GUARD_STRICT=1`
- [ ] `sati nudge` (the Stop hook) and `sati wait --hook` (Notification and UserPromptSubmit), as today
- [ ] `sati doctor`: server reachable, token valid and scoped, link file, hooks, MCP configs, cache age
- [ ] `sati open`: the project in the browser
- [ ] `sati server`: Docker Compose with the server image and Postgres on localhost, for one person
- [ ] Releases with cargo-dist: Linux, macOS (arm64, x64) and Windows binaries with checksums; Homebrew tap; `curl | sh` installer
- [ ] Tests: every command against a server started in the test; the guard decides the same as `feature_check` on 30 shared cases; a hook finishes in under 80 ms with a warm cache

**Gate:** in a fresh clone of a test repo, `sati login && sati init` takes under a minute. An agent then works a task through the proxy. A commit that deletes a protected feature's file is blocked, with the server running and with it stopped (from the cache). `git status` shows only `.sati.json`, `AGENTS.md`, `CLAUDE.md`, `.mcp.json` and `.claude/settings.json` as new or changed.

## R5 — The web app (L)

Port `packages/ui` to Inertia React pages in `server/resources/js`, keeping its components, keyboard shortcuts, words (`words.ts`), themes and accessibility.

- [ ] Layout and navigation: the workspace switcher, then Dashboard, Board, My work, Plan, Knowledge, Changes, Team, Agents, Settings
- [ ] Board: columns, drag and drop (dnd-kit), virtualised lists, bulk approve, the task panel, refusals shown before the click
- [ ] My work: approvals, assigned, due, plus the inbox
- [ ] Plan: milestones, templates ("New plan"), progress
- [ ] Knowledge: notes, decisions, cards, the overview, the Ask box (recall), scope badges
- [ ] Changes: the timeline, filters, copy changelog and feature list
- [ ] Team: members, roles, invites; people's display name, initials, colour
- [ ] Agents: sessions, claims, locks, last seen; release a stale claim
- [ ] Settings: project settings; workspace tokens, templates; personal notifications
- [ ] Live updates: Reverb events after commit; live props on each page; a subtle highlight on records another actor changed
- [ ] Command palette (⌘K) and keyboard help (`?`)
- [ ] Port the Playwright tests from `e2e/ui`: flows, refusals, toasts, phone width, performance, accessibility (axe in both themes)
- [ ] The parity test: one scripted scenario per capability through MCP and through the web app produces the same records

**Gate:** every ported Playwright test passes. Axe reports nothing on each page in both themes. No page scrolls sideways from 375 to 1920 px. Two browsers see each other's moves within a second.

## R6 — Move in and dogfood (M)

- [ ] `sati import <path>`: reads an old SQLite database or a `.sati/` folder and sends it to `/api/v1/import`. IDs are kept. Comments and handoffs stored as notes become real comments and handoffs. Actor names map to users, or to placeholder users the owner can merge. Private notes and cards import as personal scope. Clock stamps and tombstones are dropped
- [ ] The import is idempotent: running it twice changes nothing the second time
- [ ] An import report: counts by kind, records skipped with the reason
- [ ] Import the old `kongpda/sati` repo's sati data and check counts against `sati task list --json` and the other lists from the old CLI
- [ ] Connect `sati-next` itself to the server with the new `init`, so the rewrite tracks its own remaining work
- [ ] In other projects that use the old sati: import, then remove the old managed blocks, `.sati/` records (keep `templates/` until they are imported), the merge driver entry in `.gitattributes` and the old hooks; run the new `init`. `sati import --cleanup` does the removal and lists what it removed
- [ ] Two weeks of daily use by the owner and at least two agents; problems become tasks in sati itself
- [ ] Phase 6 gate from `PLAN.md`: two machines and two people work on one project through the server with no lost updates

**Gate (cutover):**

1. Every kept feature in `feature-review.md` section 1 works through MCP, the CLI and the web app.
2. The load test passes: 50 agents across 10 projects, no lost updates, no 5xx, budgets in `architecture.md` met.
3. The owner signs off.

Then record the cutover as a decision, rename `kongpda/sati` to `kongpda/sati-ts` and archive it (read only), and rename `sati-next` to `sati`. GitHub redirects the old URLs. The old `@kongpda/sati` npm package, if it was ever published, gets a final version whose README points to the new CLI.

## R7 — Project-management features (M)

P1 items from `feature-review.md` section 3 that R2–R5 did not already cover, then P2:

- [ ] P1: multi-project dashboard with counts, active agents, overdue work, milestone progress
- [ ] P1: saved views (list, board, calendar), personal or shared
- [ ] P1: watchers; in-app notifications; daily email digest with an unsubscribe link
- [ ] P2: milestone burn-up chart and "at risk" flag
- [ ] P2: recurring tasks (a scheduled job creates them from a template)
- [ ] P2: cycles
- [ ] P2: GitHub app: link branches and PRs by task handle; PR opened → review (setting); PR merged → approve (setting); CI status on the task; PR review comments → task comments
- [ ] P2: outgoing webhooks, signed, with retries and a delivery log; the public REST API documented
- [ ] Each item: MCP or CLI access where it applies, a web test, and a row in the parity test

**Gate:** a person plans a 20-task release from the template in the web app, watches it on the dashboard, gets a digest email, and the GitHub app moves a task to review when its PR opens.

## R8 — Brain features (M)

- [ ] P1: project overview: one document per project, versioned, editable in the web app, `sati://project/overview`, first in the brief within the token cap
- [ ] P1: memory scopes (personal, project, workspace) on notes, decisions and cards; scope filters in recall and search
- [ ] P1: cross-project recall with `scope: workspace`, naming each result's project, limited to the projects the token may read
- [ ] P1: brain export to a folder of Markdown files with front matter (zip, or pushed to a git repo), and import back. Round trip with no loss
- [ ] P2: knowledge review queue: stale cards, old decisions on moved files, unread notes; confirm, edit or archive
- [ ] P2: backlinks from `[[id]]` links in Markdown
- [ ] P2: glossary, with terms from the claimed task in the brief
- [ ] P2: semantic recall with pgvector: workspace setting for the provider, embedding jobs on the queue, merged ranking, off by default
- [ ] P2: lessons from `task_complete`, shown in later briefs for work on the same feature or paths
- [ ] Gate test from Phase 8, repeated on the server: an agent answers 20 questions about a folder of files, saving cards; a fresh session answers them again with at least 70% fewer tokens by the agent tool's own usage report

**Gate:** the Phase 8 token test passes. A question asked in one project finds a decision recorded in another project of the same workspace. A personal note never appears in another user's recall, search, export or MCP answer, with a test for each path.

## R9 — Operations and release (S)

- [ ] Docker image (one binary for server, workers, scheduler and Reverb) and a Compose file with Postgres
- [ ] Laravel Cloud deploy, documented
- [ ] Health and readiness endpoints; OpenTelemetry traces (built into the framework) pointed at the owner's collector
- [ ] Nightly `pg_dump` and per-project brain export; a restore test in CI
- [ ] Security review of auth, OAuth grants, token scopes, personal records, webhooks and the import; findings fixed or recorded with a reason
- [ ] `cargo deny` and `osv-scanner` in CI on the server and the CLI, as the old repo does for npm
- [ ] Docs: README (install the CLI, connect a project, connect Claude Desktop), self-hosting guide, MCP reference, CLI reference
- [ ] Release 2.0: CLI binaries, the server image, a changelog generated by `sati changes --format changelog`

**Gate:** a new person installs the CLI, signs in and connects a repo in under five minutes following only the README. A restore from last night's backup brings back every record.

# Architecture of the server-first sati

The target design for ADR 0011 (`docs/decisions/0011-server-first-laravel-rust.md`). `feature-review.md` says what is kept, cut and added; `implementation-plan.md` says in what order it is built.

## Shape

```text
 Agent (Claude Code, Codex, Cursor, Gemini CLI)      Assistant with no repo (Claude Desktop, ChatGPT)
        │ stdio MCP                                         │ Streamable HTTP MCP + token
        ▼                                                   │
 sati (Rust CLI, local)                                      │
   ├─ mcp proxy: adds branch, worktree, git blob hashes ─────┤
   ├─ guard: pre-commit, pre-push, editor hooks              │
   │   └─ cache: ~/.cache/sati/<project>.json                │
   └─ agent commands with --json ──────── HTTPS + token ─────┤
                                                             ▼
                                   sati server (Laravel Rust, one binary)
                                     ├─ /mcp           MCP tools, resources, prompts
                                     ├─ /api/v1        REST, OpenAPI
                                     ├─ web            Inertia + React (the board)
                                     ├─ queue workers  notifications, webhooks, digests, embeddings
                                     ├─ scheduler      lease expiry, recurring tasks, digests
                                     └─ Reverb         live updates
                                             │
                                       PostgreSQL 16+ (pgvector optional)
```

Rules live only in `crates/domain`. The server calls them inside a transaction; the CLI calls the same functions for the local guard. Nothing outside `crates/domain` decides whether a claim, lock, move or deletion is allowed.

## Repository layout

The rewrite is built in a **new repository** (working name `kongpda/sati-next`), not next to the TypeScript packages:

- The two toolchains (pnpm and Cargo) and their CI stay apart, and the old version stays releasable until cutover.
- Agents in the new repo don't crawl 50,000 lines of TypeScript they must not edit.
- History starts clean.

While porting, the old repo is cloned beside it as `../sati` (read only), so agents can read the TypeScript tests they port. At cutover the old repo is renamed `sati-ts` and archived, and the new one is renamed `sati`; GitHub redirects the old URLs.

```text
Cargo.toml         # the workspace
crates/
  domain/          # pure Rust: entities, validation, the status machine, claims, locks, the guard, brief and recall ranking. No I/O, no async
    tests/cases/   # cases ported from packages/core tests
  api/             # request and response types (serde), error codes, the HTTP client used by the CLI (reqwest)
server/            # the Laravel Rust app (laravel new server --rust)
  src/http/handlers/   # web (Inertia) and api/v1
  src/mcp/         # MCP server on rmcp, mounted at /mcp
  src/models/      # Laravel Rust models
  database/migrations/
  src/jobs/ src/events/ src/workflows/
  resources/js/    # React pages ported from packages/ui
cli/               # the `sati` binary (clap)
e2e/               # Playwright tests (ported from e2e/ui) and CLI-to-server tests
```

## Data model (PostgreSQL)

IDs keep today's prefixed form (`tsk_4rk8ee`) so imported records, handles in commit messages and links in notes stay valid. IDs are unique across the whole server; an import that meets an existing id from another project stops and names it. Short handles are looked up within one project, which fixes the `findBySuffix` item in `docs/ideas.md`. Every project-owned table has `project_id`, `version`, `created_at`, `updated_at` and `deleted_at`. Every query is scoped by project, through one middleware that loads the project and checks membership.

| Table | Main columns | Notes |
| --- | --- | --- |
| `workspaces` | id, slug, name, settings (embedding provider, digest time) | |
| `users` | id, email, display_name, initials, color, github_id | Laravel Rust auth |
| `memberships` | workspace_id, user_id, role | owner, admin, member, viewer |
| `projects` | id, workspace_id, slug, name, kind (`code`, `general`), repo_url, time_zone, settings (lease_minutes, review, auto_continue, guard thresholds) | `time_zone` decides "today" for due dates and overdue work, one clock for the whole team |
| `agent_tokens` | id, user_id, name, scope (project ids or all), access (`read`, `write`), hash, last_used_at, expires_at | Hashed; shown once |
| `actors` | id, project_id, user_id, kind (`human`, `agent`), tool null, worktree null | The "who" on records. One human actor per user, and one agent actor per user, tool and worktree ("claude-code for Dara in feature-a"). It stays the same across restarts, so "my tasks" and "since your last session" keep working |
| `agent_sessions` | id, actor_id, token_id, branch, head_commit, started_at, last_seen_at, closed_at | One run of an agent. Replaces claim `holder` (host and pid) |
| `milestones` | title, goal, target_date, status, position | |
| `features` | title, description, status, protected, paths[], tests[], acceptance[], milestone_id | |
| `tasks` | title, body, status, priority, effort, feature_id, milestone_id, parent_id, labels[], due_date, branch, worktree, review_note, blocked_reason, cycle_id | |
| `task_dependencies` | task_id, depends_on_id | |
| `task_assignees` | task_id, actor_id | |
| `task_checklist_items` | task_id, position, text, done | |
| `claims` | task_id (unique), actor_id, session_id, token, lease_until, heartbeat_at, waiting_kind, waiting_text, waiting_since | A separate table, so a claim is a single-row upsert |
| `completions` | task_id, summary, release_note, lesson, files_touched[], commit, branch, approved_commit, completed_by | |
| `locks` | paths[], actor_id, task_id, reason, mode, lease_until | |
| `decisions` | title, context, decision, consequences, supersedes_id, scope, owner_id | `decision_features` for links to features |
| `notes` | title, body, tags[], links[], pinned, scope (`personal`, `project`, `workspace`), owner_id | `scope = personal` replaces `private` |
| `comments` | target_type, target_id, body, author_id | Replaces notes tagged `comment` |
| `handoffs` | task_id, body, from_actor_id, to_actor_id null, acknowledged_by, acknowledged_at | |
| `cards` | path, summary, facts[], tags[], key_files[], content_hash, git_commit, source_seen, source_tokens, scope, owner_id, approved_hash, approved_by, approved_at | Unique on (project_id, path, scope, owner_id) |
| `overview_docs` | project_id, body, version | One per project |
| `glossary_terms` | term, definition | P2 |
| `templates` | workspace_id, name, body | Markdown, parsed by `crates/domain`. The three starters are built into the binary; this table holds only a workspace's own |
| `activity` | actor_id, verb, entity, entity_id, diff jsonb, branch, at | Written in the same transaction as every write |
| `links` | from_type, from_id, to_type, to_id | Backlinks, filled when Markdown is saved |
| `views` | owner_id null, project_id, name, kind (`board`, `list`, `calendar`), filter jsonb | |
| `watches`, `notifications` | | |
| `webhooks`, `webhook_deliveries` | | P2 |
| `embeddings` | record_type, record_id, vector, model | P2, pgvector |
| `search_documents` | record_type, record_id, scope, owner_id, tsv | One full-text index for every kind. Postgres has no Khmer dictionary, so Khmer text is split into words in Rust (ICU4X) and indexed with the `simple` configuration |
| `oauth_clients`, `oauth_grants` | | For remote MCP connectors (see MCP below) |

### Writes, versions and concurrency

- **One write, one transaction, one activity row.** This keeps the rule in `AGENTS.md` and drops the `issueStamp` exception, because no stamps remain.
- **Optimistic updates.** Every update takes `expectedVersion`. A stale version returns `409 stale` with the current record, as today.
- **Claims.** In one transaction: read the task with `SELECT … FOR UPDATE`, let `crates/domain` decide whether it can be claimed (status, dependencies, an existing live claim), then `INSERT … ON CONFLICT (task_id) DO UPDATE … WHERE claims.lease_until < now() OR claims.actor_id = $actor RETURNING *`. If no row comes back, the task is held, and the error names the holder and lease. Each new claim takes a fresh token from a sequence and stores it in `claims.token`. Writes on a claimed task must present that token, so the holder's own updates do not invalidate it.
- **Locks.** A `FOR UPDATE` on existing locks locks nothing when there are none, so two overlapping `lock_acquire` calls could both succeed. Lock writes therefore take `pg_advisory_xact_lock(project)` first. That serialises lock writes per project, which are rare, and then overlap is checked with `domain::globs_overlap`.
- **Time.** Leases are compared with the database's `now()`, never with an application server's clock or the client's.
- **Lease expiry.** No sweeper is needed for correctness, since an expired claim simply loses. A scheduled job each minute clears expired claims and locks so the board and briefs are tidy, and broadcasts the change.
- **Sessions.** The MCP proxy and each remote MCP connection open an `agent_session` for their actor. A session closes when its MCP connection ends or after `leaseMinutes` with no call. Claims of a closed session are released after a 5-minute grace period, unless a new session of the same actor starts in that time (an agent restarted or resumed), which keeps them.

## Server interfaces

### REST (`/api/v1`)

Resources: `projects`, `tasks` (with `/claim`, `/release`, `/complete`, `/approve`, `/send-back`, `/checklist`, `/handoff`), `features` (with `/check`), `locks`, `decisions`, `notes`, `comments`, `cards`, `milestones`, `templates`, `overview`, `brief`, `recall`, `search`, `changes`, `inbox`, `activity` (with `/undo`), `import`, `export`, `views`, `webhooks`, `tokens`.

The REST API, MCP and the web handlers call the same service functions, so behaviour can't drift between them. Errors carry a stable `code` (`held`, `stale`, `blocked`, `not_found`, `forbidden`, `invalid`), a message and a `hint` saying what to run next. These are today's codes and hints.

### MCP (`/mcp`, Streamable HTTP)

The official Rust SDK (`rmcp`) serves Streamable HTTP as an Axum service. Laravel Rust is built on Axum, so the service should mount on its router (this is checked in R0). Auth:

- **Agents in a repo** (through the proxy) send `Authorization: Bearer <agent token>`, which picks the user and the projects. The project comes from the token's scope or the `X-Sati-Project` header the proxy sends.
- **Assistants with no repo** (Claude Desktop, claude.ai, ChatGPT) add remote MCP servers as connectors, and connectors sign in with OAuth 2.1 as the MCP authorization spec describes, not with a pasted token. The server is its own authorization server: metadata discovery, dynamic client registration, PKCE, and a consent page where the person picks the projects and read or write access. Each grant is stored as an agent token, so scopes, revoking and `last_used_at` work the same for both.
- The server checks the `Origin` header on `/mcp` and rejects unknown browser origins.

The toolset stays small, at 25 tools (21 in a general project, which leaves out `feature_check`, `feature_upsert`, `lock_acquire` and `lock_release`, as today):

| Tool | Change from today |
| --- | --- |
| `sati_brief` | Adds the project overview |
| `overview_update` | New. Rewrites the project overview, with `expectedVersion` |
| `task_list`, `task_get`, `task_create`, `task_claim`, `task_update`, `task_release`, `task_complete` | `task_complete` takes an optional `lesson` |
| `handoff_write` | Writes a handoff row |
| `comment_add` | New. Replaces the `note_upsert` comment convention |
| `feature_check`, `feature_upsert` | Unchanged |
| `lock_acquire`, `lock_release` | Unchanged |
| `decision_record` | Takes a `scope` |
| `card_get`, `card_put` | Renamed from `context_get` and `context_put`. The old names stay as aliases for one release |
| `note_upsert`, `note_get` | Take a `scope` |
| `search`, `recall` | Take `scope: project\|workspace` |
| `milestone_upsert` | `roadmap_upsert` is removed |
| `changes`, `inbox` | Unchanged |

Resources: `sati://workflow` (one text for code projects and one for general ones, served from the server so the rules change without repo edits), `sati://project/overview`, `sati://project/roadmap`, `sati://feature/{id}`. Prompts: `start-task`, `finish-task`, `plan-feature`.

### Web app

Inertia + React 19, ported page by page from `packages/ui`: Board, My work, Plan, Knowledge, Changes, Team, Settings. Added pages: Dashboard (all projects), Agents, Views, and the workspace pages (members, tokens, templates, webhooks). TanStack Query is replaced by Inertia props and live props. dnd-kit, virtualised lists, the keyboard shortcuts, the command palette, both themes and the axe checks all carry over.

### Live updates

Each write broadcasts a small event on `private-project.{id}` with the entity, id and version, after the transaction commits. Pages refresh the affected Inertia props. The proxy does not subscribe; agents read on demand.

## The Rust CLI

One static binary per OS and architecture, released with checksums to GitHub Releases, Homebrew and `curl | sh`. An npm wrapper package is optional.

**Commands**

| Group | Commands |
| --- | --- |
| Setup | `login` (device flow in the browser, token stored in the OS keychain or `~/.config/sati/credentials` with mode 0600), `logout`, `init`, `link`, `doctor`, `open` |
| Agent work | `brief`, `next`, `task list\|show\|create\|claim\|update\|release\|complete\|approve\|send-back`, `handoff`, `comment`, `lock`, `feature`, `decision`, `note`, `card`, `milestone`, `template apply`, `plan import`, `search`, `recall`, `changes`, `inbox`, `activity`, `undo` |
| Hooks | `guard`, `nudge`, `wait`, `mcp` (stdio proxy) |
| Moving in | `import` (an old SQLite database or `.sati/` folder) |
| Server | `server` (starts a local server and Postgres with Docker Compose, for one person) |

Every command that returns data takes `--json`. Exit codes keep today's documented values.

**What `sati init` writes into a project**

| File | Content |
| --- | --- |
| `.sati.json` (committed) or `sati.project` in `.git/config` (`--private`) | `{ "server": "https://…", "project": "prj_…" }` |
| `.mcp.json` and the other tools' MCP configs, only for the tools found or chosen | `"sati": { "command": "sati", "args": ["mcp"] }` |
| `AGENTS.md` | A managed block of at most 8 lines: brief first, claim before coding, `feature_check` and `lock_acquire` before risky edits, record why, complete with a summary; details in `sati://workflow` |
| `CLAUDE.md` | `@AGENTS.md`, only if the file does not already reference it |
| `.claude/settings.json` | The `SessionStart`, `PreToolUse`, `Stop`, `Notification` and `UserPromptSubmit` hooks, as today |
| `.git/hooks/pre-commit`, `pre-push` | `sati guard --staged` and `sati guard --range` |

`sati init --uninstall` removes exactly these.

**The stdio MCP proxy (`sati mcp`)** forwards each tool call to `/mcp`, adding facts only the local machine knows:

- the branch, worktree path and `HEAD` commit, which go on claims, completions and the session;
- for `card_get`, `recall` and `sati_brief`, the git blob hashes (`git ls-files -s`) of the card paths, so the server can mark stale cards without seeing the files;
- for `feature_check` called with `diff: true`, the changed paths and line counts from `git diff`;
- worktree overlap: the paths changed in sibling worktrees of the same repo.

A tool with no repo connects to `/mcp` directly over HTTP and gets everything except these local facts.

**The guard and its cache.** `sati guard` needs the features (paths, protected, status), the live locks and the decisions that refer to features. It fetches them with a conditional request (ETag, 500 ms timeout) and keeps the result in `~/.cache/sati/<project>.json`.

- **Server answers:** the answer is fresh; usually a `304` that costs one round trip.
- **Server unreachable, cache under 24 hours old:** the guard decides from the cache and prints that it did. Protected features still block. Locks whose lease has passed are ignored, and the other cached locks only warn, because they may have been released since.
- **Server unreachable, no cache or an older one:** the guard fails open with a warning and logs a `guard` activity row on the next successful call.
- **CI:** `sati guard --range origin/main...HEAD` with a read-only token in `SATI_TOKEN` (a CI secret) and `SATI_GUARD_STRICT=1`, which fails closed when the server cannot be reached. `SATI_TOKEN` also serves any other machine without a keychain.

The decision logic is `domain::guard`, the same function the server uses for `feature_check`.

## Deployment

- **Hosted:** the Laravel Rust binary plus PostgreSQL, on Laravel Cloud or as a Docker image on any VPS. Reverb is managed on Laravel Cloud and built into the binary elsewhere. Queue workers and the scheduler run as the same binary with a subcommand. The scheduler runs in exactly one process, or its jobs take a database lock, so lease sweeps and digests never run twice.
- **One person:** `sati server` runs the same image and Postgres with Docker Compose on localhost, and `sati login` points at it.
- **Backups:** nightly `pg_dump` plus the brain export (Markdown) per project. Restores are tested in CI on a small fixture.

## Budgets

| Path | Budget (p95) |
| --- | --- |
| `sati_brief` on the server | 150 ms for a project with 5,000 tasks |
| MCP tool call through the proxy, same region | 250 ms |
| `sati guard --staged` with a warm cache | 80 ms plus one `304` round trip; 80 ms when it decides from the cache |
| `recall` | 200 ms full-text; 400 ms with embeddings, plus the provider's time to embed the question |
| Board first paint | 1 s; live update within 1 s of the write |
| Load test | 50 agents across 10 projects, 10 writes a minute each, no lost updates, no 5xx (Phase 6 target) |

## Security

- Agent tokens are hashed (SHA-256), shown once, scoped and expire. Tokens are never logged, and a token prefix identifies them in the UI.
- Text in tasks, notes, comments and handoffs is data. The brief keeps fencing it as data, as today.
- The secret scan runs on every write of a card, note, comment, decision and overview.
- Personal-scope records are filtered in the query layer, never only in the UI, with a test per endpoint, per MCP tool and for the brain export.
- Webhooks are signed with HMAC-SHA256 and a timestamp. GitHub webhooks are verified by their signature.
- Rate limits per token and per IP; CSRF and session protection from Laravel Rust for the web app.

## Facts to check in R0 before building on them

Laravel Rust has been out since 2026-12-01 and these are not confirmed yet:

1. Does Laravel Rust have personal access tokens (like Sanctum), or does sati need its own `agent_tokens` middleware? The table above works either way.
2. Can an Axum service (rmcp's) be mounted on a Laravel Rust route with its middleware?
3. Postgres array and `jsonb` columns, and `INSERT … ON CONFLICT … RETURNING`, through its models or query builder, or raw SQL where they lack them.
4. Can Inertia live props and Reverb run without Laravel Cloud (self-hosted Docker)?
5. Its testing helpers: parallel database tests and HTTP tests against the real router.
6. How long a clean build and an incremental build of the server take in CI, and whether sccache keeps a CI run under 10 minutes.
7. Whether Laravel Rust's auth helps with being an OAuth 2.1 authorization server for MCP connectors, or sati builds the few endpoints itself (metadata, registration, authorize with PKCE, token).
8. That claude.ai or Claude Desktop and ChatGPT can add the server as a connector and call one tool.

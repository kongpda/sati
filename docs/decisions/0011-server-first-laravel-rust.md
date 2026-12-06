# 0011. Server-first sati, rewritten in Laravel Rust

- Status: proposed (2026-12-05). Waiting for the owner's approval. Nothing in `docs/rewrite/` gets built until this ADR is accepted.
- Date: 2026-12-05

## Context

The owner considered abandoning sati. Using it in a project is tedious, and it bloats the project:

- **Files in every repo.** A `.sati/` snapshot (236 JSON files in this repo), managed rules blocks in up to seven agent rules files, `.gitattributes` and a merge driver, five git hooks, editor hooks and a Node 24 devDependency.
- **Three storage modes plus a share flag.** `git`, `stealth`, `standalone` and `share` each change where records live, and `mode` is read in about forty places.
- **Sync machinery.** A three-way JSON merge driver, hybrid logical clocks, tombstones, handling for conflicted copies in synced folders, a socket daemon for network drives, and imports after each checkout and merge. All of it only copies one SQLite database between clones.
- **A local web server per project** (`sati ui`), with a session token passed in the browser-open argv.

The features themselves are what people want: claims, the brief, the guard, locks, decisions, cards, recall, milestones, changes and the inbox. Phase 6 ("Hosted mode") already planned a server as the source of truth, but it was never built.

On 2026-12-01 Laravel released Laravel Rust in beta, and Laravel Go followed a day later. Laravel Rust is a full-stack framework on Axum and Tokio. It includes routing, typed validation, models with typed columns, migrations for PostgreSQL, auth, social login, queues, a scheduler, durable workflows, broadcasting over Reverb (a Reverb server written in Rust is included), Inertia with React, console commands built on clap, and testing helpers.

The owner's other projects are written in Rust: Proofr (runner, CLI, parser, protocol), Deplr (worker, helper, builder, CLI, server) and the Tauri desktop apps. A Laravel Rust prototype of Proofr already runs all four of its slices, in 89 MB of memory where Laravel PHP used 455 MB.

## Decision

1. **sati becomes a server.** One server holds every project's tasks, plans and memory (its "brain"). Agents reach it over MCP and people through a web app. A project repo keeps one small link file, a short rules block and git hooks that call one binary.
2. **The server is written in Laravel Rust** with PostgreSQL, and the web app uses Inertia + React. The current React board in `packages/ui` is ported to it.
3. **The CLI is written in Rust**, as its own small binary. It does not boot the Laravel app. It handles `login`, `init`, the hooks, the local guard, a stdio MCP proxy that adds local file facts to requests, and every agent command with `--json`.
4. **The rewrite lives in a new repository**, `kongpda/sati-next`, with one Cargo workspace that holds:
   - `crates/domain`: pure rules with no I/O, the successor of `packages/core`;
   - `crates/api`: request and response types and the HTTP client;
   - `server/`: the Laravel Rust app;
   - `cli/`: the CLI.

   The server and the CLI share the rules and the glob matching, so the guard gives the same answer on both sides.
5. **Everything copied between clones is removed:** the `.sati/` snapshot, the merge driver, the clocks, the shared-folder sync, the socket daemon and the local `sati ui` server.
6. **This TypeScript repo stays as it is** and keeps working until the cutover gate in `docs/rewrite/implementation-plan.md` passes. Then it is renamed `sati-ts` and archived, and `sati-next` is renamed `sati`.

## Why Laravel Rust

| | Laravel Rust | Laravel Go | Laravel PHP + a Rust CLI |
| --- | --- | --- | --- |
| Same language as the owner's other projects | Yes | No: a second language beside Proofr, Deplr and Tauri | No |
| One language for the server and the CLI | Yes | Yes | No: rules would exist in PHP and Rust |
| Mistakes caught before running (agents write most of the code) | Strongest: typed columns, typed validation, the borrow checker | Good | Weakest |
| Build speed | Slow (a clean build took about 8 minutes in the Proofr prototype) | Fast | Fast |
| Proven by the owner | Proofr prototype | No | Yes |
| MCP server | `rmcp`, the official Rust SDK, which serves Streamable HTTP on Axum | Official Go SDK | Official `laravel/mcp` |
| Maturity | Beta since 2026-12-01, "near feature parity" with Laravel PHP | Beta since 2026-12-02 | Stable |

Laravel Go builds faster and its code is simpler, but it would be a second language beside every other project the owner runs. Both are much faster than sati's load needs. Slow builds make agents slower, not less correct, and the plan limits them: a small `domain` crate, `cargo check` in edit loops, and sccache in CI.

## Consequences

- **Good:**
  - A project carries about three small files instead of hundreds.
  - Claims and locks become live across machines and people.
  - Every project shows on one dashboard, and memory can be shared across projects.
  - Workflow and rules text update on the server, with no edit to any repo.
  - The whole `sync` package (about 1,200 lines) and the mode, daemon, shared-folder and local-server code in the CLI and the store are not ported.
  - The domain crate could later be shared with Proofr and Deplr if they want to report work into sati.
- **Bad:**
  - sati needs a running server. A person working alone can run one locally (`sati server` with Docker Compose).
  - There is no offline mode. The guard falls back to a cached list of features and locks and fails open, with a warning.
  - "Private" now means visible only to its owner on the server, no longer "never leaves this machine".
  - Laravel Rust is days old, so its APIs may change. The rules are kept in a plain Rust crate to contain that risk.
  - Clean builds are slow.
- **Cost:** a rewrite of about 32,000 lines of TypeScript and 19,000 lines of tests. The tests are ported as table-driven Rust tests and serve as the spec.

## Rejected

- **Keep TypeScript and build Phase 6 as planned (Hono + Drizzle + Postgres).** This is the cheapest path. It was rejected because it keeps a language none of the owner's other projects use. If the Laravel Rust beta proves unusable in the R0 spike, this is the fallback.
- **Laravel Go.** It builds faster and reads more simply. It was rejected because it adds a second compiled language beside the owner's Rust projects and Tauri, which only works with Rust.
- **Laravel PHP for the server and Rust for the CLI.** It was rejected because the rules would exist in two languages.
- **Build the rewrite inside this repo, next to the TypeScript packages.** It was rejected because two toolchains would share one CI, and agents would crawl 50,000 lines of TypeScript they must not edit. The old repo is cloned beside the new one, read only, for porting tests.
- **Keep the git snapshot as an optional offline mode.** It was rejected because it keeps all the sync code the rewrite exists to remove.

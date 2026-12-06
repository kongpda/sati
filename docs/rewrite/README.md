# sati 2: server-first rewrite

**Status: proposed, 2026-12-05.** Nothing here gets built until the owner accepts [ADR 0011](../decisions/0011-server-first-laravel-rust.md).

sati moves from a tool that lives inside each repo to a server. The server holds every project's tasks, plans and memory (its brain). Agents use it over MCP, and people use it through a web app. Each repo keeps a link file, a short rules block and hooks that call one small binary.

- **Server:** Laravel Rust, PostgreSQL, Inertia + React (the current board is ported).
- **CLI:** a Rust binary for setup, hooks, the local guard and an MCP proxy.
- **Shared:** a `domain` crate with every rule, used by both.
- **Where:** a new repository, `kongpda/sati-next`, created in phase R0. This repo stays as it is, read only for the rewrite, until cutover; then it is archived as `sati-ts` and the new one takes the name `sati`.

| File | What it holds |
| --- | --- |
| [ADR 0011](../decisions/0011-server-first-laravel-rust.md) | The decision, why Laravel Rust, the trade-offs, rejected options |
| [feature-review.md](feature-review.md) | Every current feature kept, merged or cut; new project-management and brain features with priorities |
| [architecture.md](architecture.md) | Components, repo layout, Postgres tables, concurrency, REST, MCP tools, the CLI and what it writes into a project, the guard cache, deployment, budgets, security, facts to check |
| [implementation-plan.md](implementation-plan.md) | Phases R0 to R9 with checklists and gates |

## Before work starts, the owner decides

1. Accept ADR 0011, and the new repository `kongpda/sati-next`.
2. Cut the people-facing terminal UI from Phase 10 (home screen, board view, follow, pickers)? Proposed: yes.
3. Fold `sati scan` into `init`? Proposed: yes.
4. Cycles (time boxes)? Proposed: P2, only if wanted.
5. Semantic recall with embeddings from a provider the workspace picks? It would be off by default. Proposed: P2.

## What a project carries after the rewrite

```text
.sati.json            # server URL and project id (or in .git/config with --private)
AGENTS.md             # at most 8 lines of rules; the workflow is served by the server
CLAUDE.md             # @AGENTS.md
.mcp.json             # "sati": { "command": "sati", "args": ["mcp"] }
.claude/settings.json # editor hooks
.git/hooks/           # pre-commit and pre-push call `sati guard` (not committed)
```

Today it carries a `.sati/` folder with one JSON file per record, a merge driver in `.gitattributes`, five git hooks, rules blocks in up to seven files and a Node devDependency.

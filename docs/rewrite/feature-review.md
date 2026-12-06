# Feature review for the server-first rewrite

Reviewed 2026-12-05 against the code in `packages/*` and `PLAN.md` Phases 0–11. Each current feature is **kept**, **merged** into another, **cut**, or **replaced** by something the server makes simpler. New features for project management and for each project's brain follow, each with a priority:

- **P1:** in the first server release.
- **P2:** the release after.
- **P3:** only when someone asks.

Items marked **Owner** were decided by the owner on 2026-12-06, each as proposed.

## 1. What sati does well (kept, ported as is)

| Feature | Today | In the rewrite |
| --- | --- | --- |
| Tasks with claims | Lease, heartbeat, fencing token (`claim.token`), "held by X until 14:32" errors | Same rules in `domain/`; a claim is a row lock plus a version check in Postgres |
| Ready queue | `dependsOn`, priority, effort, `task_claim` with no id takes the top ready task | Same |
| Review gate | `review: agents\|all\|none`, approve and send back with a reason, review unblocks dependents (ADR 0010) | Same |
| Brief | Under 1,500 tokens: my tasks, ready queue, locks, recent decisions, "since your last session", pinned notes, cards for my task | Same budget; built by the server; the local proxy adds the branch and worktree |
| Features and the guard | Protected shipped features, paths, tests, acceptance; deleting or gutting their files is blocked without a decision | Same; the guard runs in the CLI from a cache of features and locks (see `architecture.md`) |
| Path locks | Exclusive and shared, with a lease | Same; now live across machines |
| Decisions | Context, decision, consequences, supersedes, features | Same |
| Cards | What an agent learned about a file: summary, facts, tags, `sourceSeen`, approval | Same; staleness is checked from git blob hashes the CLI sends |
| Notes | Markdown, tags, pin, links | Same |
| Recall and search | Ranked by recency and the files being edited (ADR 0007), capped at 1,000 tokens; Khmer word search | Postgres full-text search plus Khmer segmentation in Rust; optional semantic search (section 4) |
| Milestones and templates | Milestone with a task chain from a template (event, campaign, release) | Templates stored on the server per workspace, with the three starters built in |
| Changes | `changes --since … --format plain\|changelog\|digest`, feature list as Markdown | Same |
| Inbox | Questions, blocked tasks, mentions, approvals, assigned, due this week | Same, plus email digests (section 3) |
| People | Display name, initials, colour | Become real user accounts |
| Due dates and "today" | Counted in UTC (`docs/ideas.md`) | Counted in the project's time zone, one clock for the whole team |
| Effort routing | `light` tasks can go to a subagent on a small model | Same |
| Activity and undo | Every write logs an activity row; undo one row if the record has not changed since | Same rule: one transaction per write, with an activity row |
| Secret scan | On writes of cards and notes | Same, on the server |
| Waiting on a person | `sati wait --hook` marks a claim as waiting; the Stop hook nudges | Same hooks, through the Rust binary |
| Two ways to work | Every capability through the agent (MCP/CLI) and the UI, with a parity test | Same rule, same parity test |

## 2. Bloat and redundancy (removed)

| Removed | Why it existed | Why it can go |
| --- | --- | --- |
| `.sati/` snapshot (one JSON file per record, 236 files here) | Carry the database between clones through git | The server is the single source of truth |
| Git merge driver, `diff3.ts`, `.gitattributes` entry, conflict markers in JSON, `needsReview` | Merge two clones' snapshots | Nothing to merge |
| Hybrid logical clocks (`hlc.ts`, `actor.lastHlc`), tombstones kept forever, the `issueStamp` exception | Order writes from machines with skewed clocks | The database orders writes; `version` is enough |
| Modes `git`, `stealth`, `standalone` and the `share` flag | Choose where the database and snapshot live | One mode. The project link sits in a committed `.sati.json` or, to keep the repo clean, in `.git/config` (replacing stealth) |
| Shared-folder sync (ADR 0009): conflicted copies, size and modified-time lists, 5-second polling | Share without git through Dropbox or OneDrive | People open the web app |
| `sati serve` socket daemon, network-filesystem and Docker bind-mount detection, cloud-folder warnings | SQLite WAL is unsafe on those filesystems | No SQLite on the client |
| `sati ui` local Hono server, its session token, the desktop launcher (`npx sati app`) | A board without hosting | The web app is hosted; `sati open` opens the project in the browser |
| Post-merge, post-checkout and post-rewrite hooks; `sati sync`, `sati export`, `sati import` | Import teammates' snapshots | Only `pre-commit` and `pre-push` remain (the guard). One `sati import` remains for moving old projects (`implementation-plan.md` phase R6) |
| Managed rules blocks in `AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `.cursor/rules/sati.mdc`, `.github/copilot-instructions.md`, Windsurf, Cline and Kiro files | Each tool reads a different file | A block of at most 8 lines in `AGENTS.md`, plus `@AGENTS.md` in `CLAUDE.md`. The workflow is served by the server as `sati://workflow`, so it changes without editing repos. Other files only when the tool reads nothing else, with `--tool` |
| Comments stored as notes tagged `comment` with one link | Avoid a new snapshot folder | A real `comments` table |
| Handoffs stored as notes with `handoffTo`, `handoffToName`, `handoffFromName` | Actors were not in the snapshot | A `handoffs` table that refers to users |
| Actor names like `claude-code@feature-a#1234` | Identify a session without accounts | An agent actor is a user, a tool and a worktree ("claude-code for Dara in feature-a"); each run of it is a session |
| Claim `holder` (host and pid) | Release a claim whose local MCP process died | The server tracks MCP sessions; a closed session releases its claims after a grace period |
| `roadmap_upsert` (old name of `milestone_upsert`); CLI `card` beside `context`; "plan", "roadmap" and "milestone" for one record | History | One name each: milestone (shown as "Plan" in the UI), card |
| People-facing terminal UI: home screen and menu, `task list --board`, `activity --follow`, pickers and prompts for missing arguments, the pager (Phase 10) | sati had no server, so people needed a terminal UI | **Owner: cut.** People use the web app; the CLI is for agents, scripts and hooks. Interactive prompts stay only in `login` and `init` |
| `sati projects` (projects on this machine) | No central list | The dashboard |
| `sati scan` (propose features from top-level folders) | Bootstrapping features | **Owner: folded** into `init` as one optional step, not its own command |
| Doctor checks for filesystems, the database, the snapshot and hooks | Many local failure modes | `sati doctor` checks only the server, the token, the link file, the hooks and the MCP config |

## 3. New project-management features

The positioning in PLAN Phase 7 still holds: memory and planning for agents and their people, not a full project-management suite. No Gantt dependencies, time tracking, budgets or invoicing.

| Feature | What it does | Priority |
| --- | --- | --- |
| Workspaces, projects and members | A workspace (team) owns projects. Roles: owner, admin, member, viewer. Invites by email or GitHub. | P1 |
| Multi-project dashboard | Every project with ready, in-progress, review and blocked counts, active agents, overdue work and milestone progress | P1 |
| Agent tokens | Per user, scoped to one project or all, read-only or read-write, with expiry. Revoke from the web app. | P1 |
| Live board | Claims, locks and moves appear in every open browser within a second (Reverb and Inertia live props) | P1 |
| Saved views | List, board and calendar views over a saved filter (status, label, assignee, milestone, due, effort), personal or shared | P1 |
| Watchers and notifications | Watch a task, milestone or project. Notifications in the app, plus a daily email digest people can switch off | P1 |
| Agent activity page | Each agent session: who started it, tool, branch, claimed task, locks, last heartbeat, tasks finished; release a stale claim | P1 |
| Milestone progress | Done and open counts per milestone over time, with a burn-up chart; at risk when open work does not fit before the target date | P2 |
| Recurring tasks | "Every Monday" or "first of the month" creates a task from a template; scheduled job | P2 |
| Cycles | Optional time boxes of one or two weeks; open tasks move to the next cycle when one ends | P2 (**Owner**: yes) |
| GitHub link | A branch or PR named with a task handle links to the task; an opened PR can move it to review; a merged PR can approve it if the project allows; CI status on the task; review comments become comments on the task for the owning agent | P2 |
| Outgoing webhooks and a public REST API | Events `task.*`, `decision.created`, `milestone.*`, signed with HMAC; an OpenAPI document | P2 |
| Attachments | Files on tasks and notes, stored in S3-compatible storage, with a size limit per workspace | P3 |
| Slack or Telegram notifications | Per person, as a notification channel | P3 |
| Custom statuses | **Rejected.** Claims, review and the ready queue depend on the fixed status machine; labels and saved views cover grouping |  |

## 4. New brain features

Each project has a brain: its features, decisions, notes, cards, milestones and done work. The workspace has a shared brain across its projects.

| Feature | What it does | Priority |
| --- | --- | --- |
| Project overview | One living document per project (what it is, stack, conventions, how to run it), written by agents (`overview_update`) and people, versioned, shown first in the brief | P1 |
| Memory scopes | Each note, decision and card is personal, project or workspace. Workspace items show in every project's recall ("how did we do auth in billing?") | P1 |
| Cross-project recall | `recall` with `scope: workspace` searches every project the token may read and names each result's project | P1 |
| Remote MCP for assistants with no repo | Claude Desktop, claude.ai, ChatGPT and other assistants add sati as a connector over Streamable HTTP and sign in with OAuth, for planning and asking (Phase 7d) | P1 |
| Brain export and import | The whole brain as a folder of Markdown files with front matter, in a zip or committed to a docs repo; also the way back in. This keeps the data portable. | P1 |
| Knowledge review queue | Cards whose files changed, decisions older than N months on files that moved, notes nobody has read in 90 days; a person or agent confirms, edits or archives them | P2 |
| Backlinks | `[[tsk_…]]`, `[[dec_…]]`, `[[feat_…]]` links in Markdown are indexed; every record shows what links to it | P2 |
| Glossary | Terms with definitions per project; the brief includes the terms that appear in the claimed task | P2 |
| Semantic recall | Embeddings in pgvector beside full-text search, with ranks merged. The provider is set by the workspace (OpenAI, Voyage or a local Ollama); off by default, and recall works without it. This breaks "no model inside sati" only for embeddings, never for writing text. | P2 (**Owner**: yes) |
| Lessons learned | `task_complete` takes an optional `lesson`; lessons on the same feature or files appear in later briefs for work on those paths | P2 |
| Measured token savings | Agents report `sourceTokens` already; the server sums tokens served from cards against tokens the cards replaced, per project. The numbers come from the agents, not estimates. | P3 |

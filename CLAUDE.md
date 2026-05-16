# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```sh
pnpm install          # Install dependencies
pnpm dev              # Start API + UI in watch mode (port 3100)
pnpm dev:once         # Start without file watching
pnpm dev:server       # Server only
pnpm dev:ui           # UI only (Vite dev server)
pnpm dev:list         # List running dev processes
pnpm dev:stop         # Stop managed dev runner

pnpm build            # Build all packages
pnpm typecheck        # Type-check all packages
pnpm test             # Run Vitest suite (default, cheap)
pnpm test:watch       # Vitest in watch mode
pnpm test:e2e         # Playwright browser suite (opt-in only)

pnpm db:generate      # Compile schema and generate Drizzle migration
pnpm db:migrate       # Apply pending migrations
pnpm storybook        # Storybook on port 6006
```

**Before claiming done**, run:
```sh
pnpm -r typecheck && pnpm test:run && pnpm build
```

Health checks once dev is running:
```sh
curl http://localhost:3100/api/health
curl http://localhost:3100/api/companies
```

Reset local dev DB:
```sh
rm -rf ~/.paperclip/instances/default/db && pnpm dev
```

## Monorepo Structure

This is a pnpm workspace. Core packages:

| Path | Package | Role |
|---|---|---|
| `server/` | `@paperclipai/server` | Express REST API + orchestration services |
| `ui/` | `@paperclipai/ui` | React + Vite board UI |
| `packages/db/` | `@paperclipai/db` | Drizzle ORM schema, migrations, DB clients |
| `packages/shared/` | `@paperclipai/shared` | Types, constants, validators, API path constants |
| `packages/adapters/*` | (per adapter) | Agent adapter implementations (claude-local, codex-local, cursor-local, gemini-local, openclaw-gateway, opencode-local, pi-local) |
| `packages/adapter-utils/` | `@paperclipai/adapter-utils` | Shared adapter utilities |
| `packages/plugins/` | (plugin packages + SDK) | Plugin system runtime and SDK |
| `cli/` | `@paperclipai/cli` | CLI tool (`paperclipai` commands) |

## Architecture

Paperclip is a **control plane for AI-agent companies**. The server orchestrates agents that run business tasks. Key concepts:

- **Companies** — top-level isolation boundary; every domain entity is company-scoped
- **Agents** — adapter-backed workers (Claude Code, Codex, Cursor, OpenClaw, etc.) with budget caps
- **Issues** — atomic work items checked out by agents (single-assignee, atomic checkout semantics)
- **Goals** — hierarchical goal ancestry passed down to every issue so agents know the "why"
- **Heartbeats** — scheduled wake events that trigger agents to check and act on work
- **Routines** — recurring scheduled jobs
- **Plugins** — hot-loaded extensions that add tools, API routes, and UI panels without server restart

The API server (`server/src/app.ts`) mounts routes from `server/src/routes/` and heavy orchestration logic lives in `server/src/services/`. The UI (`ui/src/App.tsx`) is a React SPA served by the API server in dev middleware mode (same origin, port 3100).

**Database**: Drizzle ORM on PostgreSQL. By default, the server auto-starts an embedded PostgreSQL instance — leave `DATABASE_URL` unset for local dev. Data persists at `~/.paperclip/instances/default/db/`.

**Auth**: Two modes — `local_trusted` (default, loopback, no login) and `authenticated` (Better Auth sessions + agent bearer keys). Agent API keys are hashed at rest in `agent_api_keys`.

**Adapter registry**: Both server and UI maintain a mutable adapter registry. Built-ins are registered at startup; external adapters can be installed via the Adapter Plugin manager from `~/.paperclip/adapter-plugins.json`.

## Engineering Rules

1. **Company scope** — every domain entity must be scoped to a company; enforce in routes/services.

2. **Keep contracts synchronized** — schema changes must propagate across all four layers:
   - `packages/db` (schema, migrations)
   - `packages/shared` (types, validators, constants)
   - `server` (routes, services)
   - `ui` (API clients, pages)

3. **Preserve control-plane invariants**:
   - Single-assignee task model
   - Atomic issue checkout semantics
   - Approval gates for governed actions
   - Budget hard-stop auto-pause behavior
   - Activity log entries required for all mutations

4. **Database change workflow**:
   1. Edit `packages/db/src/schema/*.ts`
   2. Export new tables from `packages/db/src/schema/index.ts`
   3. `pnpm db:generate` (compiles schema first, then runs drizzle-kit)
   4. `pnpm -r typecheck`

5. **API conventions**: Base path `/api`. Apply company access checks, enforce board-vs-agent actor permissions, return consistent HTTP errors (400/401/403/404/409/422/500).

## Lockfile Policy

**Do not commit `pnpm-lock.yaml` in pull requests.** GitHub Actions owns the lockfile — it regenerates and commits it on pushes to `master`.

## Pull Request Requirements

Every PR must follow `.github/PULL_REQUEST_TEMPLATE.md`. Required sections:

- **Thinking Path** — trace reasoning from project context down to this specific change
- **What Changed** — concrete bullet list
- **Verification** — how a reviewer confirms it works
- **Risks** — what could go wrong
- **Model Used** — AI model that produced or assisted with the change (provider, exact model ID). Write "None — human-authored" if applicable.
- **Checklist** — all items checked

PRs must achieve a **Greptile 5/5 score** with all Greptile comments addressed before merge.

## Fork Notes (HenkDz/paperclip)

This fork adds QoL patches and externalizes the Hermes adapter:

- **Hermes** is an external plugin (not built-in). Install via Board → Adapter manager. Type remains `hermes_local` once loaded.
- Port auto-increments to 3101+ if 3100 is taken by an upstream instance.
- Three local UI patches not in upstream: `stderr_group` (amber accordion for MCP init noise in `RunTranscriptView.tsx`), `tool_group` (accordion for consecutive non-terminal tools), Dashboard excerpt (strips markdown, shows first 3 lines/280 chars in `LatestRunCard`). Re-apply these if re-copying source from upstream.
- On NTFS: `npx vite build` hangs — use `node node_modules/vite/bin/vite.js build`. Server startup takes 30–60s.
- Vite cache survives `rm -rf dist` — also delete `ui/node_modules/.vite`.

## Key Docs

| File | Purpose |
|---|---|
| `doc/SPEC-implementation.md` | V1 concrete build contract |
| `doc/SPEC.md` | Long-horizon product spec |
| `doc/DEVELOPING.md` | Full dev guide including worktree setup |
| `doc/DATABASE.md` | Database setup options |
| `doc/CLI.md` | CLI command reference |
| `doc/plugins/PLUGIN_SPEC.md` | Plugin system specification |
| `doc/DEPLOYMENT-MODES.md` | `local_trusted` vs `authenticated` mode definitions |

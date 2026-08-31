# AGENTS.md

Behavioral guidelines to reduce common LLM coding mistakes. Merge with project-specific instructions as needed.

**Tradeoff:** These guidelines bias toward caution over speed. For trivial tasks, use judgment.

## 1. Think Before Coding

**Don't assume. Don't hide confusion. Surface tradeoffs.**

Before implementing:
- State your assumptions explicitly. If uncertain, ask.
- If multiple interpretations exist, present them - don't pick silently.
- If a simpler approach exists, say so. Push back when warranted.
- If something is unclear, stop. Name what's confusing. Ask.

## 2. Simplicity First

**Minimum code that solves the problem. Nothing speculative.**

- No features beyond what was asked.
- No abstractions for single-use code.
- No "flexibility" or "configurability" that wasn't requested.
- No error handling for impossible scenarios.
- If you write 200 lines and it could be 50, rewrite it.

Ask yourself: "Would a senior engineer say this is overcomplicated?" If yes, simplify.

## 3. Surgical Changes

**Touch only what you must. Clean up only your own mess.**

When editing existing code:
- Don't "improve" adjacent code, comments, or formatting.
- Don't refactor things that aren't broken.
- Match existing style, even if you'd do it differently.
- If you notice unrelated dead code, mention it - don't delete it.

When your changes create orphans:
- Remove imports/variables/functions that YOUR changes made unused.
- Don't remove pre-existing dead code unless asked.

The test: Every changed line should trace directly to the user's request.

## 4. Goal-Driven Execution

**Define success criteria. Loop until verified.**

Transform tasks into verifiable goals:
- "Add validation" → "Write tests for invalid inputs, then make them pass"
- "Fix the bug" → "Write a test that reproduces it, then make it pass"
- "Refactor X" → "Ensure tests pass before and after"

For multi-step tasks, state a brief plan:
```
1. [Step] → verify: [check]
2. [Step] → verify: [check]
3. [Step] → verify: [check]
```

Strong success criteria let you loop independently. Weak criteria ("make it work") require constant clarification.

---

**These guidelines are working if:** fewer unnecessary changes in diffs, fewer rewrites due to overcomplication, and clarifying questions come before implementation rather than after mistakes.




# Repository Guidelines

This file provides guidance to AI agents when working with code in this repository.

## Project Context

Multica is an AI-native task management platform — like Linear, but with AI agents as first-class citizens.

- Agents can be assigned issues, create issues, comment, and change status
- Supports local (daemon) and cloud agent runtimes
- Built for 2-10 person AI-native teams

## Architecture

**Go backend + frontend monorepo (pnpm workspaces + Turborepo) with shared packages.**

- `server/` — Go backend (Chi router, sqlc for DB, gorilla/websocket for real-time), plus the `multica` CLI and daemon
- `apps/web/` — Next.js 16 frontend (App Router)
- `apps/desktop/` — Electron desktop app (electron-vite, react-router-dom)
- `apps/docs/` — documentation site
- `packages/core/` — headless business logic (API client, types, TanStack Query queries/mutations, zustand stores, i18n, platform adapters)
- `packages/views/` — shared business pages/components (no `next/*`, no `react-router-dom`)
- `packages/ui/` — atomic UI components (shadcn on Base UI), markdown rendering, design tokens
- `packages/eslint-config/`, `packages/tsconfig/` — shared configuration
- `e2e/` — Playwright end-to-end tests (`e2e/*.spec.ts`)
- `scripts/` and root `Makefile` — local setup and verification

### Frontend Structure

Shared packages export raw `.ts`/`.tsx` (internal-packages pattern) — the consuming app's bundler compiles them, so there is no build step for `core`/`views`/`ui`.

Dependency direction: `apps/* → views → core + ui`. `core` and `ui` are independent of each other. Both apps consume the same views; app code only holds routing shells and platform wiring.

```
packages/core/     # api/, types/, <domain>/{queries,mutations,store,ws-updaters}.ts,
                   # realtime/, platform/ (storage + auth + navigation adapters), i18n/
packages/views/    # issues/, my-issues/, projects/, inbox/, skills/, agents/, runtimes/,
                   # groups/, chat/, search/, settings/, admin/, auth/, editor/, modals/, layout/
packages/ui/       # components/ui/, components/common/, markdown/, hooks/, styles/
apps/web/          # app/ (Next.js routes: (auth), (dashboard), (landing)), platform/, components/
apps/desktop/      # src/main, src/preload, src/renderer (react-router-dom routes + platform/)
```

**Package boundaries** — hard constraints:

- `packages/core/` — no react-dom, no `localStorage` (use the storage adapter), no `process.env`, no UI libraries. All shared zustand stores live here, including view-related ones (filters, view modes).
- `packages/ui/` — no `@multica/core` imports (pure UI, no business logic).
- `packages/views/` — no `next/*`, no `react-router-dom`, no stores. Route via `NavigationAdapter` / `useNavigation()` / `<AppLink>`.
- `apps/web/platform/` — the only place for Next.js APIs (`next/navigation`).
- `apps/desktop/src/renderer/src/platform/` — the only place for react-router-dom wiring.

**No duplication:** if the same logic would exist in both apps, extract it — headless logic to `packages/core/`, UI to `packages/views/`. Where the two apps need different behavior, add props/slots instead of copying the logic.

When adding a page: put the component in `packages/views/<domain>/`, then wire a route in `apps/web/app/` **and** in the desktop router.

**pnpm catalog** — `pnpm-workspace.yaml` defines `catalog:` entries for version pinning. Shared deps (including test deps) must be added to the catalog and referenced as `catalog:`.

### State Management

- **TanStack Query owns all server state.** Anything fetched from the API lives in the Query cache; WS events keep it fresh via invalidation. No polling, no `staleTime` workarounds.
- **Zustand owns all client state** (selections, filters, drafts, modal state). Stores live in `packages/core/`, never in `packages/views/`.
- **React Context** only for cross-cutting platform plumbing (`WorkspaceIdProvider`, `NavigationProvider`).
- Auth and workspace stores are the only stores allowed to call `api.*` directly, since they must be ready before queries run.

**Hard rules:**

- Never duplicate server data into zustand — the Query cache is the single source of truth.
- Workspace-scoped queries must key on `wsId`, so workspace switching invalidates naturally.
- Mutations are optimistic by default: apply locally, roll back on failure, invalidate on settle.
- WS events invalidate queries; they never write to stores directly.
- Persist user preferences and drafts; never persist ephemeral UI state or server data.
- Zustand selectors must return stable references (select primitives separately or compare shallowly).
- Hooks needing workspace context take `wsId` as a parameter instead of calling `useWorkspaceId()` internally.

### Import Aliases

Cross-package imports use the package entry points; within a package use relative imports. `@/` maps to the app root inside `apps/web/`.

```typescript
import { api } from "@multica/core/api";
import type { Issue } from "@multica/core/types";
import { useAuthStore } from "@multica/core/auth";
import { useWorkspaceStore } from "@multica/core/workspace";
import { useWSEvent } from "@multica/core/realtime";
import { StatusIcon } from "@multica/views/issues/components";
import { Button } from "@multica/ui/components/ui/button";
```

### Data Flow

```
Browser → ApiClient (@multica/core/api) → REST API (Chi handlers) → sqlc queries → PostgreSQL
Browser ← WSClient (@multica/core/api) ← WebSocket ← Hub.Broadcast() ← Handlers / TaskService / events.Bus
Daemon  → /api/daemon/* (claim task, start, progress, complete/fail, usage) → TaskService
```

### Backend Structure (`server/`)

- **Entry points** (`cmd/`): `server` (HTTP API + WS), `multica` (CLI — auth, daemon, agent/issue/project/repo/runtime/skill commands, `ctrl` for multi-user instances), `migrate`
- **Handlers** (`internal/handler/`): One file per domain (issue, comment, agent, auth, daemon, chat, group, inbox, skill, runtime, admin_*, etc.). Each handler holds `Queries`, `DB`, `Hub`, `Bus`, and `TaskService`.
- **Real-time** (`internal/realtime/`): Hub manages WebSocket clients and broadcasts per workspace/user. Inbound WS messages are routed through `hub.InboundHandler` (`handler.HandleInboundWSMessage`).
- **Events** (`internal/events/`): In-process event bus. Listeners in `cmd/server/*_listeners.go` turn domain events into inbox notifications, activity log entries, subscriber updates, and WS broadcasts. Event names live in `pkg/protocol/events.go`.
- **Auth** (`internal/auth/` + `internal/middleware/`): JWT (HS256), personal access tokens, daemon tokens, optional CloudFront signed cookies. Middleware layers: `Auth`, `RequireAdmin`, `RequireWorkspaceMember`/`RequireWorkspaceRole`, `RequireGroupMember`, `DaemonAuth`.
- **Task lifecycle** (`internal/service/task.go`): Orchestrates agent work — enqueue (issue assignment, comment mention, chat message, group message) → claim → start → complete/fail/cancel. Syncs issue and agent status, writes inbox/activity, posts the agent's result as a comment, and broadcasts WS events at each transition.
- **Agent SDK** (`pkg/agent/`): Unified `Backend` interface — `Execute(prompt, ExecOptions) → Session{Messages, Result}`. Backends: OpenCode, OpenClaw, Hermes, Kimi. Each spawns its CLI and streams unified messages (text, thinking, tool-use, tool-result, status, error, log).
- **Daemon** (`internal/daemon/`): Local agent runtime — detects available CLIs, registers runtimes per watched workspace, polls for tasks, heartbeats, scans provider usage, handles server-initiated ping and self-update. `execenv/` prepares an isolated work dir per task (repos are metadata only; the agent checks them out via `multica repo checkout`), `repocache/` caches clones, `usage/` parses provider usage.
- **Storage / crypto** (`internal/storage/`, `internal/crypto/`): pluggable local or S3 attachment storage; API keys encrypted with `MULTICA_ENCRYPTION_KEY`.
- **Logging** (`internal/logger/`): Structured logging via slog. `LOG_LEVEL` controls level (debug, info, warn, error).
- **Database**: PostgreSQL 17 with pgvector (`pgvector/pgvector:pg17`). sqlc generates Go code from SQL in `pkg/db/queries/` → `pkg/db/generated/`. Migrations in `server/migrations/`.
- **Routes** (`cmd/server/router.go`): public (auth, health, ws) + `/api/daemon/*` (daemon auth) + protected `/api/*` (JWT + workspace membership) + `/api/admin/*` (platform admin).

### Multi-tenancy

All queries filter by `workspace_id`. Membership checks gate access. `X-Workspace-ID` header routes requests to the correct workspace.

### Agent Assignees

Assignees are polymorphic — can be a member or an agent. `assignee_type` + `assignee_id` on issues. Agents render with distinct styling (purple background, robot icon).

## Commands

```bash
# One-command dev (auto-setup env/deps/db/migrations, then start everything)
make dev

# Explicit setup & run
make setup            # First-time: ensure shared DB, create app DB, migrate
make start            # Start backend + frontend together
make stop             # Stop app processes for the current checkout
make db-up            # Start shared PostgreSQL (pgvector/pg17 image)
make db-down          # Stop the shared PostgreSQL container

# Frontend (all commands go through Turborepo)
pnpm install
pnpm dev:web          # Next.js dev server (port 3000)
pnpm dev:desktop      # Electron dev (electron-vite, HMR)
pnpm build            # Build all frontend apps
pnpm typecheck        # TypeScript check (all packages + apps)
pnpm lint             # ESLint
pnpm test             # TS tests (Vitest, all packages + apps)
pnpm ui:add badge     # Add a shadcn component to packages/ui/components/ui/

# Backend (Go)
make server           # Run Go server only (port 8080)
make daemon           # Run local daemon
make build            # Build server + CLI + migrate binaries to server/bin/
make cli ARGS="..."   # Run multica CLI (e.g. make cli ARGS="config")
make test             # Go tests
make sqlc             # Regenerate sqlc code after editing SQL in server/pkg/db/queries/
make migrate-up       # Run database migrations
make migrate-down     # Rollback migrations

# Run a single TS test (any package with a test script)
pnpm --filter @multica/core exec vitest run runtimes/version.test.ts
pnpm --filter @multica/views exec vitest run auth/login-page.test.tsx
pnpm --filter @multica/web exec vitest run app/\(auth\)/login/page.test.tsx

# Run a single Go test
cd server && go test ./internal/handler/ -run TestName

# Run a single E2E test (requires backend + frontend running)
pnpm exec playwright test e2e/issues.spec.ts

# Desktop build & package
pnpm --filter @multica/desktop build      # Compile TS → JS (reads .env.production)
pnpm --filter @multica/desktop package    # Package for the current platform
```

### Worktree Support

All checkouts share one PostgreSQL container. Isolation is at the database level — each worktree gets its own DB name and unique ports via `.env.worktree`. Main checkouts use `.env`. `make dev` auto-detects worktrees; for explicit control:

```bash
make worktree-env       # Generate .env.worktree with unique DB/ports
make setup-worktree     # Setup using .env.worktree
make start-worktree     # Start using .env.worktree
```

### Deployment

`.github/workflows/deploy.yml` deploys `main` to the Tencent host over SSH. Self-hosting uses `docker-compose.selfhost.yml` (postgres + backend with auto-migration + frontend); `docker-compose.deploy.yml` and `Dockerfile`/`Dockerfile.web` cover the deployed images. There is currently no CI workflow in this repository — run the checks below locally before pushing.

## Coding Rules

- TypeScript strict mode is enabled; keep types explicit.
- TypeScript uses 2-space indentation, double quotes, and semicolons.
- Prefer PascalCase for React components, camelCase for hooks and helpers, and colocated test files such as `page.test.tsx`.
- Go code follows standard Go conventions (gofmt, go vet). Use domain-oriented filenames like `issue.go` or `cmd_issue.go`.
- Do not hand-edit generated code in `server/pkg/db/generated/`.
- Keep comments in code **English only**.
- Prefer existing patterns/components over introducing parallel abstractions.
- Unless the user explicitly asks for backwards compatibility, do **not** add compatibility layers, fallback paths, dual-write logic, legacy adapters, or temporary shims.
- If a flow or API is being replaced and the product is not yet live, prefer removing the old path instead of preserving both old and new behavior.
- Treat compatibility code as a maintenance cost, not a default safety mechanism. Avoid "just in case" branches that make the codebase harder to reason about.
- Avoid broad refactors unless required by the task.

## UI/UX Rules

- Prefer shadcn components over custom implementations. Install via `pnpm ui:add <component>` from the repo root — config lives in `packages/ui/components.json` and components use Base UI primitives (`@base-ui/react`), not Radix.
- **Domain-bound components** → `packages/views/<domain>/components/`. Atomic, business-free components → `packages/ui/`.
- Use shadcn design tokens for styling (e.g. `bg-primary`, `text-muted-foreground`, `text-destructive`). Avoid hardcoded color values (e.g. `text-red-500`, `bg-gray-100`).
- Shared styles live in `packages/ui/styles/` — don't duplicate scrollbar styling, keyframes, or base layer rules in app CSS.
- Do not introduce extra state (useState, context, reducers) unless explicitly required by the design. Prefer zustand stores in `packages/core/` for shared state over React Context.
- Pay close attention to **overflow** (truncate long text, scrollable containers), **alignment**, and **spacing** consistency.
- If a component is identical between web and desktop, it belongs in a shared package — do not copy-paste between apps.
- When unsure about interaction or state design, ask — the user will provide direction.

## Testing Rules

Tests follow the code, not the app:

| What you're testing | Where the test lives |
|---|---|
| Shared business logic (stores, queries, hooks) | `packages/core/*.test.ts` (Vitest, node env) |
| Shared UI components (pages, forms, modals) | `packages/views/*.test.tsx` (Vitest, jsdom) |
| Platform-specific wiring (cookies, redirects, searchParams) | `apps/web/*.test.tsx` or `apps/desktop/` |
| End-to-end user flows | `e2e/*.spec.ts` (Playwright) |
| Go handlers, services, CLI, daemon | `server/**/*_test.go` (`go test`) |

- Never test shared component behavior from an app's test file. If a test needs `next/navigation` or `react-router-dom` mocks to exercise a `@multica/views` component, it is in the wrong place — move it to `packages/views/` and mock `@multica/core` instead.
- Mock `@multica/core` stores with `vi.hoisted()` + `Object.assign(selectorFn, { getState })` (zustand stores are callable and have `.getState()`). Mock `@multica/core/api` for API calls.
- Go tests create their own fixture data in a test database.
- `make check` starts missing services automatically; direct Playwright runs expect the app to already be running.
- Add or update tests whenever you change handlers, CLI commands, daemon behavior, or SQL-backed flows.

## Commit & Pull Request Rules

- Use atomic commits grouped by logical intent.
- Conventional format with scopes:
  - `feat(web): ...`, `feat(cli): ...`
  - `fix(web): ...`, `fix(cli): ...`
  - `refactor(daemon): ...`
  - `test(cli): ...`
  - `docs: ...`
  - `chore(scope): ...`
- Keep PRs focused and include a short description, linked issue or PR number when relevant, screenshots for UI work, and notes for migrations, env changes, or CLI surface changes.
- Before opening a PR, run `make check` or the relevant frontend/backend subset.

## Minimum Pre-Push Checks

```bash
make check    # Runs all checks: typecheck, unit tests, Go tests, E2E
```

Run verification only when the user explicitly asks for it.

For targeted checks when requested:
```bash
pnpm typecheck        # TypeScript type errors only
pnpm test             # TS unit tests only (Vitest, all packages)
make test             # Go tests only
pnpm exec playwright test   # E2E only (requires backend + frontend running)
```

## AI Agent Verification Loop

After writing or modifying code, always run the full verification pipeline:

```bash
make check
```

This runs all checks in sequence:
1. TypeScript typecheck (`pnpm typecheck`)
2. TypeScript unit tests (`pnpm test`)
3. Go tests (`go test ./...`)
4. E2E tests (auto-starts backend + frontend if needed, runs Playwright)

**Workflow:**
- Write code to satisfy the requirement
- Run `make check`
- If any step fails, read the error output, fix the code, and re-run `make check`
- Repeat until all checks pass
- Only then consider the task complete

**Quick iteration:** If you know only TypeScript or Go is affected, run individual checks first for faster feedback, then finish with a full `make check` before marking work complete.

## CLI Release

A CLI release must accompany every production deployment.

1. Create a tag on `main`: `git tag v0.x.x`
2. Push the tag: `git push origin v0.x.x`
3. Release automation runs Go tests, builds multi-platform binaries via GoReleaser, and publishes to GitHub Releases + the Homebrew tap.

Bump the patch version each release unless a specific version is requested.

## E2E Test Patterns

E2E tests should be self-contained. Use the `TestApiClient` fixture for data setup/teardown:

```typescript
import { loginAsDefault, createTestApi } from "./helpers";
import type { TestApiClient } from "./fixtures";

let api: TestApiClient;

test.beforeEach(async ({ page }) => {
  api = await createTestApi();       // logged-in API client
  await loginAsDefault(page);        // browser session
});

test.afterEach(async () => {
  await api.cleanup();               // delete any data created during the test
});

test("example", async ({ page }) => {
  const issue = await api.createIssue("Test Issue");  // create via API
  await page.goto(`/issues/${issue.id}`);             // test via UI
  // api.cleanup() in afterEach removes the issue
});
```

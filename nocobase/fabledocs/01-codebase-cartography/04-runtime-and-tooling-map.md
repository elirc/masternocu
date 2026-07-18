# Runtime & Tooling Map

## Package management & workspace

- **Yarn workspaces** (`packages/*/*`, `packages/*/*/*` in [package.json](../../package.json)) + **Lerna** ([lerna.json](../../lerna.json)) for versioning/publishing. Version pins live in root `resolutions` (one React, one antd 5.24.2, one dayjs — duplicate React would break hooks).
- The `nocobase-v1` CLI ([packages/core/cli-v1](../../packages/core/cli-v1)) fronts almost every script: `yarn dev` = `nocobase-v1 dev --rsbuild`, `yarn test` = `nocobase-v1 test`, etc. When a script behaves mysteriously, read the CLI command implementation, not the script line.

## Commands (all __inferred__ from package.json; see [command cheatsheet](../09-reference/command-cheatsheet.md))

| Task | Command |
| --- | --- |
| Dev (server + client) | `yarn dev` (rsbuild) / `yarn dev:umi` (legacy bundler) |
| Server only / v2 client only | `yarn dev-server` / `yarn dev:client-v2` |
| Tests | `yarn test <path>`; suites: `yarn test:server`, `yarn test:client` (vitest — root [vitest.config.mts](../../vitest.config.mts)) |
| E2E | `yarn e2e` (Playwright — root [playwright.config.ts](../../playwright.config.ts)) |
| Lint | `yarn lint`; pre-commit runs lint-staged + license header script (ghooks config in package.json) |
| Plugin mgmt | `yarn pm enable/disable <name>` |
| Upgrade/migrations | `yarn nocobase upgrade` |

## Runtime boundaries

| Boundary | Lives in | Constraints |
| --- | --- | --- |
| Node server | `src/server/` of each package/plugin | full Node API; DB access |
| Browser (v1 client) | `src/client/` | React 18, antd 5, Formily; no Node imports |
| Browser (v2 client) | `src/client-v2/` | FlowEngine; **must not import from `@nocobase/client`** (one-way rule, [AGENTS.md](../../AGENTS.md)) |
| Shared/isomorphic | e.g. [packages/core/sdk](../../packages/core/sdk), utils | must run in both — no `fs`, no `window` |
| Test | `__tests__/` colocated | server tests sequential; vitest for unit/integration, Playwright for e2e |

A plugin package typically contains both halves: `src/server/` and `src/client/` with separate entry points — always confirm which side you're editing before writing code (the same-named concept often exists on both sides, e.g. `Plugin`).

## Environment variables (high level, from [.env.example](../../.env.example) — no secrets here)

- `APP_ENV`, `APP_PORT` (13000), `APP_KEY` (JWT/crypto secret — rotate in prod), `API_BASE_PATH` (/api/).
- `DB_*` — dialect, host, credentials, underscored naming.
- `LOGGER_*` — transport (console/file/daily), level, format.
- `CLUSTER_MODE` + server running-mode — standalone vs master (HTTP only) vs worker (jobs); workflow honors this via `serving()` ([Plugin.ts#L451-L452](../../packages/plugins/@nocobase/plugin-workflow/src/server/Plugin.ts#L451-L452)).
- `PLUGIN_STATICS_PATH` — used by the Gateway when serving plugin assets ([gateway/index.ts#L415](../../packages/core/server/src/gateway/index.ts#L413-L479)).

## CI (from [.github/workflows](../../.github/workflows) file names; internals not audited)

`nocobase-test-backend.yml`, `nocobase-test-frontend.yml`, `nocobase-test-windows.yml` run per-PR test matrices; `manual-e2e.yml` gates Playwright runs; `build-docker.yml` / `release.yml` handle shipping. Practical consequence: your PR must pass backend tests on multiple databases — dialect-specific SQL is a common CI-only failure (the SQLite special case at [Dispatcher.ts#L144-L146](../../packages/plugins/@nocobase/plugin-workflow/src/server/Dispatcher.ts#L144-L146) exists for a reason).

Interview angle: "walk me through your project's build/test pipeline" — being able to sketch dev server, unit/integration split, e2e gate, and multi-DB matrix from a real project is a solid mid-level answer.

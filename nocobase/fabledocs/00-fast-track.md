# Fast Track: One Weekend in NocoBase

Goal by Sunday night: the app runs locally, you have traced two end-to-end flows out loud, made one safe change, run one test file, and can explain a flow as if in an interview.

## 1. Install and run (Saturday morning)

All commands below are __inferred__ from [package.json](../package.json) scripts and [.env.example](../.env.example) — they were read, not executed, during authoring. Node ≥ 18 is required (`engines` in package.json); Node 22 is known to be in use.

```bash
yarn install                 # workspaces install; postinstall runs `nocobase-v1 postinstall`
cp .env.example .env         # defaults: SQLite-free? No — check DB_* vars; APP_PORT=13000, APP_KEY=test-key
yarn dev                     # runs `nocobase-v1 dev --rsbuild` — server + client dev build
```

Notes from the actual config, not folklore:

- `APP_ENV=production` makes `http://localhost:13000/` return "Not Found" — the comment at the top of [.env.example](../.env.example) says so; keep `APP_ENV=development` locally.
- `yarn dev-server` starts server only; `yarn dev:client-v2` starts only the v2 client (`package.json` scripts).
- The HTTP entry point is not Express or bare Koa: a custom [Gateway](../packages/core/server/src/gateway/index.ts#L98) owns the Node `http.Server` ([createServer](../packages/core/server/src/gateway/index.ts#L772-L811)) and routes requests to one of possibly many `Application` instances (multi-app support) before Koa middleware ever runs.

## 2. First 10 files to open, in order

1. [packages/core/server/src/gateway/index.ts](../packages/core/server/src/gateway/index.ts#L413-L466) — `requestHandler`: how a raw request picks an app, serves static assets, or falls through to the API. Look for: the `AppSupervisor` lookup. Ignore: the HTML template plumbing.
2. [packages/core/server/src/application.ts](../packages/core/server/src/application.ts#L222) — `class Application extends Koa`. The whole backend is "a Koa app plus managers." Look for: `createMainDataSource` ([L1365](../packages/core/server/src/application.ts#L1365-L1381)) and the middleware wiring ([L1332-L1340](../packages/core/server/src/application.ts#L1332-L1340)).
3. [packages/core/server/src/helper.ts](../packages/core/server/src/helper.ts#L69) — `registerMiddlewares`: the ordered Koa chain (reqId → audit → logger → cors → bodyParser → bearer token → i18n → dataWrapping → **dataSourceManager**). This is the request pipeline in one screen.
4. [packages/core/resourcer/src/resourcer.ts](../packages/core/resourcer/src/resourcer.ts#L330) — `middleware()`: how `/api/users:list` becomes a resource + action.
5. [packages/core/actions/src/actions/list.ts](../packages/core/actions/src/actions/list.ts#L20-L100) — the default `list` action: pagination defaults, `findAndCount`.
6. [packages/core/database/src/repository.ts](../packages/core/database/src/repository.ts#L679-L724) — `Repository.create`: `@transaction()` decorator, `UpdateGuard` mass-assignment sanitization, association updates, lifecycle events.
7. [packages/core/acl/src/acl.ts](../packages/core/acl/src/acl.ts#L369-L407) — the ACL middleware: role resolution, `ctx.can`, `ctx.permission`.
8. [packages/core/auth/src/base/auth.ts](../packages/core/auth/src/base/auth.ts#L289-L309) — `signIn()`: validate → sign JWT. Then [basic-auth.ts](../packages/plugins/@nocobase/plugin-auth/src/server/basic-auth.ts#L28-L56) for the password check.
9. [packages/core/server/src/plugin.ts](../packages/core/server/src/plugin.ts#L119-L131) — the plugin lifecycle: `afterAdd`, `beforeLoad`, `load`, `install`, `upgrade`. Every one of the 100+ plugins hangs off these hooks.
10. [packages/core/test/src/server/mock-server.ts](../packages/core/test/src/server/mock-server.ts#L344) — `createMockServer`: how every server test boots a real app against a mock database.

## 3. Trace two flows aloud

Do these with the code open. Full trace tables live in [05-key-flows.md](01-codebase-cartography/05-key-flows.md).

**Flow A — `POST /api/auth:signIn`**: Gateway → Koa chain in `registerMiddlewares` → `auth` resource (defined at [application.ts L1314-L1317](../packages/core/server/src/application.ts#L1314-L1317)) → `BasicAuth.validate` password check → `BaseAuth.signIn` returns `{ user, token }`. Pause-and-predict: *before reading `signIn`, guess what happens when `validate` returns null.* (Answer: `ctx.throw(401, ...)` with `AuthErrorCode.NOT_EXIST_USER`, [auth.ts L298-L303](../packages/core/auth/src/base/auth.ts#L298-L303).)

**Flow B — `GET /api/users:list`**: same pipeline, but after auth the ACL middleware ([acl.ts L369](../packages/core/acl/src/acl.ts#L369-L407)) decides `ctx.permission.can`, then the default `list` action pages through the repository. Pause-and-predict: *where do `page` and `pageSize` defaults come from?* ([list.ts L33](../packages/core/actions/src/actions/list.ts#L33)).

## 4. One small safe change

Add a log line or comment locally (don't commit): in [list.ts](../packages/core/actions/src/actions/list.ts#L99), log `ctx.action.params` at the top of `list`, restart `yarn dev-server`, hit any list endpoint, watch the shape. Revert. The point is proving you can edit → observe → revert with confidence.

## 5. One test to run

```bash
yarn test packages/core/database/src/__tests__/repository.test.ts    # __inferred__
```

Server tests run sequentially — never parallelize them (team rule in [AGENTS.md](../AGENTS.md)). Skim [mock-server.ts](../packages/core/test/src/server/mock-server.ts#L226-L370) first so you know what `mockServer()` gives you.

## 6. Teach-back (the interview rep)

Stand up and explain Flow B for 90 seconds as if answering *"Walk me through how a request flows through a backend you know well."* Must include: where authentication happens (before ACL — the ordering at [application.ts L1332](../packages/core/server/src/application.ts#L1332) is `auth` **before** `acl` via toposort tags), where authorization happens, where the transaction boundary is, and one failure mode (e.g., a missing ACL check on a nested resource).

Self-grade — **Basic**: named the files. **Solid**: correct middleware order and where params are parsed. **Strong**: explained *why* auth must precede ACL, and what breaks if `dataWrapping` wrapped errors differently.

## What the fast track skips

Workflow engine internals (the best async-systems material — see [Flow 5](01-codebase-cartography/05-key-flows.md)), the v2 `FlowEngine` client, migrations, multi-app tenancy, e2e tests, and the entire interview track. Those are the next two weeks.

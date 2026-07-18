# System Map

## Repo shape

Yarn-workspaces + Lerna monorepo ([package.json](../../package.json): workspaces `packages/*/*` and `packages/*/*/*`). Three tiers:

- `packages/core/*` — ~30 framework packages (`@nocobase/server`, `@nocobase/database`, `@nocobase/client`, …).
- `packages/plugins/@nocobase/*` — 108 feature plugins (counted at authoring time). Nearly all product features live here.
- `packages/presets/*` — bundles of plugins shipped together.

Pro (closed-source) plugins live in separate repos, cloned under `packages/plugins/` or `packages/pro-plugins/` when needed ([AGENTS.md](../../AGENTS.md)) — treat any such directory as its own git project.

```
                 browser
                    │
        ┌───────────▼───────────┐
        │  Gateway (http server) │  gateway/index.ts — static assets, app selection
        │  + AppSupervisor       │  multi-app: one process, many Application instances
        └───────────┬───────────┘
                    │ /api/<resource>:<action>
        ┌───────────▼───────────┐
        │ Application (Koa)      │  application.ts — middleware toposort
        │  reqId→audit→logger→   │  helper.ts registerMiddlewares
        │  cors→body→i18n→wrap   │
        └───────────┬───────────┘
        ┌───────────▼───────────┐
        │ DataSourceManager      │  per data source:
        │  auth → acl → action   │  AuthManager mw, ACL mw, ResourceManager
        └───────────┬───────────┘
        ┌───────────▼───────────┐
        │ Repository / Database  │  @nocobase/database over Sequelize
        │  UpdateGuard, txns,    │
        │  events, eager loading │
        └───────────┬───────────┘
                    ▼
              SQL database        (PostgreSQL / MySQL / SQLite / more via dialects)

  side rails: PluginManager (lifecycle) · ACL (roles) · AuthManager (strategies)
              EventQueue + workflow Dispatcher (async jobs) · Cache · PubSub · Telemetry
```

Anchors: Gateway [L98/L413/L772](../../packages/core/server/src/gateway/index.ts#L413-L466) · Application [L222](../../packages/core/server/src/application.ts#L222) · middleware chain [helper.ts#L69-L126](../../packages/core/server/src/helper.ts#L69) · data source middleware composition [data-source.ts#L105-L107](../../packages/core/data-source-manager/src/data-source.ts#L105-L107) · Repository [repository.ts#L679](../../packages/core/database/src/repository.ts#L679).

## Ownership map

| Concern | Owner | Where |
| --- | --- | --- |
| HTTP entry, static assets, multi-app routing | Gateway + AppSupervisor | [packages/core/server/src/gateway](../../packages/core/server/src/gateway/index.ts), [app-supervisor](../../packages/core/server/src/app-supervisor) |
| Request pipeline, app lifecycle, CLI | Application | [packages/core/server/src](../../packages/core/server/src/application.ts) |
| URL → resource/action dispatch | ResourceManager | [packages/core/resourcer](../../packages/core/resourcer/src/resourcer.ts) |
| Default CRUD actions | actions package | [packages/core/actions/src/actions](../../packages/core/actions/src/actions) |
| ORM, collections, fields, migrations, transactions | database package | [packages/core/database/src](../../packages/core/database/src) |
| Multiple databases/external sources | data-source-manager | [packages/core/data-source-manager/src](../../packages/core/data-source-manager/src) |
| Authentication (strategies, JWT) | auth core + plugin-auth | [packages/core/auth](../../packages/core/auth/src/base/auth.ts), [plugin-auth](../../packages/plugins/@nocobase/plugin-auth) |
| Authorization (roles, actions, field perms) | acl core + plugin-acl | [packages/core/acl/src/acl.ts](../../packages/core/acl/src/acl.ts) |
| UI runtime v1 (schema-driven, Formily) | client | [packages/core/client/src](../../packages/core/client/src) |
| UI runtime v2 (FlowEngine) | client-v2 + flow-engine | [packages/core/flow-engine/src](../../packages/core/flow-engine/src) |
| HTTP client, auth headers | sdk | [packages/core/sdk/src/APIClient.ts](../../packages/core/sdk/src/APIClient.ts#L50) |
| Background automation | plugin-workflow (+satellite plugins) | [plugin-workflow/src/server](../../packages/plugins/@nocobase/plugin-workflow/src/server) |
| Stored UI pages | plugin-ui-schema-storage | [server.ts#L112](../../packages/plugins/@nocobase/plugin-ui-schema-storage/src/server/server.ts#L112) |
| Collection management UI/API | plugin-data-source-main | [packages/plugins/@nocobase/plugin-data-source-main](../../packages/plugins/@nocobase/plugin-data-source-main) |
| Users & roles data | plugin-users, plugin-acl | [users.ts](../../packages/plugins/@nocobase/plugin-users/src/server/collections/users.ts) |
| Test harness | test package | [mock-server.ts](../../packages/core/test/src/server/mock-server.ts#L82) |
| CLI/build tooling | cli, cli-v1, build, devtools | packages/core/{cli,cli-v1,build,devtools} |

## Public interfaces vs private internals

**Public** (changing these breaks users): the `/api/<resource>:<action>` grammar and action params (`filter`, `sort`, `page`, `pageSize`, `fields`, `appends`, `values`, `whitelist`); the `{ data, meta }` envelope ([dataWrapping](../../packages/core/server/src/helper.ts#L120-L122)); plugin lifecycle hooks ([plugin.ts#L119-L131](../../packages/core/server/src/plugin.ts#L119-L131)); collection/field definition options (`defineCollection`); exported package APIs (`@nocobase/client` exports used by every plugin); env vars in [.env.example](../../.env.example).

**Private** (fair game to refactor): middleware internals, dispatcher internals, eager-loading tree, anything under `__tests__`, un-exported helpers.

A mid-level habit worth stating in interviews: before touching a symbol, ask "who can see this?" — in a monorepo the import graph answers it (`grep -r "from '@nocobase/xxx'" packages/plugins | grep symbol`).

Senior noticing: the *real* public API of this product also includes stored data shapes — ui schemas and collection metadata in the DB. Code can be refactored; persisted schemas need migrations. That's why [plugin-ui-schema-storage/migrations](../../packages/plugins/@nocobase/plugin-ui-schema-storage/src/server) and friends exist.

# Key Flows

Eight end-to-end traces. Each is the "one true example" for its layer; the rest of the curriculum rotates among them instead of reusing one favorite. Read with the code open, fill the pause-and-predict answers before checking.

---

## Flow 1: HTTP request lifecycle — `GET /api/users:list`

Why this flow matters: it is the spine of the entire backend. Every API feature you'll ever touch rides this pipeline, and "walk me through a request" is a stock interview question.

Open these files first:
- [gateway/index.ts](../../packages/core/server/src/gateway/index.ts#L413-L466) — raw `http.Server` handler; picks the app before Koa exists.
- [helper.ts](../../packages/core/server/src/helper.ts#L69-L126) — `registerMiddlewares`, the ordered Koa chain.
- [resourcer.ts](../../packages/core/resourcer/src/resourcer.ts#L330) — URL → resource/action.
- [actions/list.ts](../../packages/core/actions/src/actions/list.ts#L20-L100) — the default list action.

Trace:

| Step | Owner | File | What happens | Data shape | Risk |
| --- | --- | --- | --- | --- | --- |
| 1 | Gateway | [gateway/index.ts#L772-L811](../../packages/core/server/src/gateway/index.ts#L772-L811) | Node `http.createServer` receives request; static handlers run first | raw `IncomingMessage` | any handler can hijack the request |
| 2 | Gateway | [gateway/index.ts#L424-L432](../../packages/core/server/src/gateway/index.ts#L424-L432) | `AppSupervisor` resolves which app instance handles it (multi-app) | app name string | wrong app = wrong tenant's data |
| 3 | Application (Koa) | [helper.ts#L69-L126](../../packages/core/server/src/helper.ts#L69) | middleware chain: reqId → audit → logger → cors → bodyParser → `getBearerToken` (L110) → i18n → dataWrapping → dataSource | `ctx.request.body` parsed JSON | order is a toposort of tags — reordering breaks contracts |
| 4 | DataSourceManager | [data-source.ts#L105-L107](../../packages/core/data-source-manager/src/data-source.ts#L105-L107) | composes `collectionToResourceMiddleware` + resourceManager middleware | `ctx.action` populated | unknown collection → auto-defined resource (L152-L164) |
| 5 | AuthManager | [application.ts#L1332](../../packages/core/server/src/application.ts#L1332) | `auth` middleware (tag `auth`, `before: 'default'`) verifies JWT, sets `ctx.state.currentUser`/`currentRole` | user model or 401 | token renewal edge cases ([auth.ts#L208-L243](../../packages/core/auth/src/base/auth.ts#L208)) |
| 6 | ACL | [acl.ts#L369-L407](../../packages/core/acl/src/acl.ts#L369-L407) | registered `after: ['auth']` ([data-source.ts#L80-L82](../../packages/core/data-source-manager/src/data-source.ts#L80-L82)); computes `ctx.permission.can` | `{ role, params }` or `null` | nested resource name resolution (L379-L388) is subtle |
| 7 | Action | [list.ts#L99-L107](../../packages/core/actions/src/actions/list.ts#L99) | `list` picks paginate vs non-paginate; defaults page=1, pageSize ([L33](../../packages/core/actions/src/actions/list.ts#L33)) | `ctx.action.params` (filter, sort, page…) | filter comes from the client — parsing is a security surface |
| 8 | Repository | [repository.ts (find/findAndCount)](../../packages/core/database/src/repository.ts#L548-L580) | builds Sequelize query, eager-loads relations via `EagerLoadingTree` | model instances | N+1 avoided here, not in callers |
| 9 | dataWrapping | [helper.ts#L120-L122](../../packages/core/server/src/helper.ts#L120-L122) | wraps result as `{ data, meta }` on the way out | JSON envelope | disabled via `options.dataWrapping === false` |

Validation and authorization: filter param validation runs **before** auth ([application.ts#L1333](../../packages/core/server/src/application.ts#L1333), `validateFilterParams` tagged `before: ['auth']`); authorization is ACL middleware (step 6); row-level scoping is injected by ACL params merge (see [03-validation-auth-and-permissions.md](../03-architecture-and-patterns/03-validation-auth-and-permissions.md)).

Persistence and side effects: read-only; no transaction.

Tests that cover it: [packages/core/actions/src/\_\_tests\_\_](../../packages/core/actions/src/__tests__) (list pagination), [packages/core/acl/src/\_\_tests\_\_](../../packages/core/acl/src/__tests__) (middleware behavior).

What juniors usually miss: middleware order is not the order of `app.use` calls — it's a **toposort** by `tag`/`before`/`after` ([resourcer.ts#L323-L328](../../packages/core/resourcer/src/resourcer.ts#L323-L328)). Reading the chain as "top to bottom of the file" gives wrong answers.

What seniors notice: the URL scheme `<resource>:<action>` means there is **one** route handler for the entire API — the contract lives in action params, not in route definitions. That's a deliberate trade: less boilerplate, but no per-route type safety and the ACL must be airtight because every collection is automatically an endpoint (step 4's auto-define).

Interview angle: "Design a REST API" / "walk me through a request." A mid-level answer names the pipeline stages and where auth vs authz happen; a senior answer flags the auto-resource default-open risk and the toposort ordering invariant.

Drill: predict, then verify — what happens if you request `/api/nonexistent:list` with a valid token? Trace steps 4 and 6 to find the exact place it's decided.
Self-grade — Basic: found `collectionToResourceMiddleware`. Solid: explained ACL's role for undefined resources. Strong: articulated the "collections are endpoints by default" invariant and how you'd test it.

---

## Flow 2: Sign-in — `POST /api/auth:signIn`

Why this flow matters: it's the authentication boundary — the code that decides who `ctx.state.currentUser` is for every other flow. Auth bugs have maximum blast radius.

Open these files first:
- [application.ts#L1306-L1317](../../packages/core/server/src/application.ts#L1306-L1317) — `AuthManager` construction (`X-Authenticator` header, default `basic`) and the `auth` resource definition.
- [base/auth.ts#L289-L309](../../packages/core/auth/src/base/auth.ts#L289-L309) — `signIn()` template method.
- [basic-auth.ts#L28-L56](../../packages/plugins/@nocobase/plugin-auth/src/server/basic-auth.ts#L28-L56) — the password check.

Trace:

| Step | Owner | File | What happens | Data shape | Risk |
| --- | --- | --- | --- | --- | --- |
| 1 | Resource action | [application.ts#L1314-L1317](../../packages/core/server/src/application.ts#L1314-L1317) | `auth:signIn` resolves to `authActions` | `{ account/email, password }` in body | none |
| 2 | AuthManager | [application.ts#L1306-L1310](../../packages/core/server/src/application.ts#L1306-L1310) | picks authenticator by `X-Authenticator` header (default `basic`) | authenticator name | header-driven strategy selection — validate it exists |
| 3 | BasicAuth | [basic-auth.ts#L28-L49](../../packages/plugins/@nocobase/plugin-auth/src/server/basic-auth.ts#L28-L49) | find user by username/email; `ctx.throw(400)` if missing input, `401` if not found | user Model | deliberately identical 401 message for "no user" vs "bad password" (L49 vs L55) — prevents user enumeration |
| 4 | PasswordField | [basic-auth.ts#L52-L53](../../packages/plugins/@nocobase/plugin-auth/src/server/basic-auth.ts#L52-L53) | `field.verify(password, user.password)` — hashing lives in the field type, not the controller | boolean | password hash never leaves the field abstraction |
| 5 | BaseAuth | [auth.ts#L289-L309](../../packages/core/auth/src/base/auth.ts#L289-L309) | `signIn` → `validate()` (subclass hook) → null user ⇒ 401 `NOT_EXIST_USER` | `{ user, token }` | template-method contract: subclasses must throw or return user |
| 6 | TokenController | [auth.ts#L271-L287](../../packages/core/auth/src/base/auth.ts#L271-L287) | `signNewToken`: server-side token record (`jti`) + JWT signed with expiry | JWT string | `jti` enables server-side revocation — pure-JWT setups can't do this |

Validation and authorization: input presence check at [basic-auth.ts#L37](../../packages/plugins/@nocobase/plugin-auth/src/server/basic-auth.ts#L37); username format via `validateUsername` ([auth.ts#L69](../../packages/core/auth/src/base/auth.ts#L69)); no ACL — sign-in is pre-identity by definition (the auth middleware allowlists it).

Persistence and side effects: token record insert (jti store); `signOut` blocks the token and clears role cache ([auth.ts#L311-L320](../../packages/core/auth/src/base/auth.ts#L311-L320)).

Tests that cover it: [token-controller.test.ts](../../packages/plugins/@nocobase/plugin-auth/src/server/__tests__/token-controller.test.ts) exercises `auth.signIn()` repeatedly; more under `plugin-auth/src/server/__tests__`.

What juniors usually miss: the difference between the JWT (stateless claim) and the server-side token record (stateful control). Expiry checks use both: JWT `exp` **and** `signInTime`-based session expiration ([auth.ts#L155](../../packages/core/auth/src/base/auth.ts#L155)).

What seniors notice: `BaseAuth.validate()` returning `null` by default ([L267-L269](../../packages/core/auth/src/base/auth.ts#L267-L269)) is the extension point for every SSO/SMS/OIDC plugin — authentication is a **strategy pattern** behind a stable `signIn` template. Also the enumeration-safe error messages.

Interview angle: "How would you design auth for a multi-strategy app?" and "JWT vs sessions?" This flow is a concrete hybrid answer: JWT for statelessness, `jti` + blacklist ([token-blacklist.ts](../../packages/plugins/@nocobase/plugin-auth/src/server/token-blacklist.ts)) for revocation.

Drill: find where a blacklisted token gets rejected. Start from `checkToken` ([auth.ts#L109-L155](../../packages/core/auth/src/base/auth.ts#L109)).
Self-grade — Basic: located blacklist check. Solid: explained jti/renewal flow. Strong: compared with pure-stateless JWT and named the tradeoff (revocation vs a DB read per request).

---

## Flow 3: UI page render — schema fetch to table data (client v1)

Why this flow matters: NocoBase UIs aren't compiled from JSX per page — they're **data**. The client fetches a JSON "ui schema" and interprets it. Understanding this flow is understanding the product.

Open these files first:
- [RemoteSchemaComponent.tsx#L54](../../packages/core/client/src/schema-component/core/RemoteSchemaComponent.tsx#L54) — chooses `uiSchemas:getJsonSchema` vs `getProperties`.
- [plugin-ui-schema-storage/src/server/server.ts#L112](../../packages/plugins/@nocobase/plugin-ui-schema-storage/src/server/server.ts#L112) — the server actions that serve schemas.
- [BlockProvider.tsx#L99-L117](../../packages/core/client/src/block-provider/BlockProvider.tsx#L99-L117) — block-level request context.
- [DataBlockRequestProvider.tsx#L247](../../packages/core/client/src/data-source/data-block/DataBlockRequestProvider.tsx#L247) — `useDataBlockRequest`.
- [sdk/APIClient.ts#L90-L96](../../packages/core/sdk/src/APIClient.ts#L90-L96) — where `Authorization`, `X-Role`, `X-Authenticator` headers are attached.

Trace:

| Step | Owner | File | What happens | Data shape | Risk |
| --- | --- | --- | --- | --- | --- |
| 1 | Application (client) | [Application.tsx#L110-L160](../../packages/core/client/src/application/Application.tsx#L110-L160) | client app boots: `APIClient`, `RouterManager`, plugin manager | — | client mirrors server's plugin architecture |
| 2 | Router | route-switch / RouterManager | URL → page component holding a schema id | uid string | — |
| 3 | RemoteSchemaComponent | [RemoteSchemaComponent.tsx#L54](../../packages/core/client/src/schema-component/core/RemoteSchemaComponent.tsx#L54) | fetches `uiSchemas:getJsonSchema/<uid>` | Formily JSON schema | schema is user-generated data rendering as UI — XSS surface |
| 4 | SchemaComponent | [schema-component/](../../packages/core/client/src/schema-component) | Formily interprets `x-component`, `x-decorator` into React components | React tree | unknown component names fail at render time, not compile time |
| 5 | BlockProvider | [BlockProvider.tsx#L99-L117](../../packages/core/client/src/block-provider/BlockProvider.tsx#L99-L117) | decorator wraps block, creates request service + context | `{ resource, service }` | context nesting (`__parent`, L103) is easy to misread |
| 6 | useDataBlockRequest | [DataBlockRequestProvider.tsx#L247](../../packages/core/client/src/data-source/data-block/DataBlockRequestProvider.tsx#L247) | issues `users:list` with filter/page params | `{ data, meta }` envelope | stale params on schema change |
| 7 | APIClient | [APIClient.ts#L90-L96](../../packages/core/sdk/src/APIClient.ts#L90-L96) | attaches `Authorization: Bearer`, `X-Role`, `X-Authenticator` | axios config | role header chooses privilege — server must never trust it beyond user's real roles |

Validation and authorization: none on the client that matters — the server's ACL is authoritative. The client only *hides* what you can't do; the server *forbids* it. Say this sentence in interviews.

Persistence and side effects: read-only; schema edits go through `uiSchemas:*` server actions with their own ACL snippets.

Tests that cover it: client tests under [packages/core/client/src/\_\_tests\_\_](../../packages/core/client/src/__tests__) and e2e Playwright suites (root [playwright.config.ts](../../playwright.config.ts)).

What juniors usually miss: there are **two client runtimes** — this trace is v1 (`@nocobase/client` + Formily). v2 is `FlowEngine` ([packages/core/flow-engine](../../packages/core/flow-engine/src)); v1 may import v2, never the reverse (team rule in [AGENTS.md](../../AGENTS.md)).

What seniors notice: schema-as-data means UI changes are *writes to a database*, with all the consequences: migration concerns, multi-tenant leakage risk, and no TypeScript safety across the schema boundary.

Interview angle: "How would you build a page builder / dynamic form system?" This is a production-grade reference answer.

Drill: in the running app, open devtools → network. Find the `getJsonSchema` call for a page and the subsequent `:list` call. Map each to trace steps 3 and 6.
Self-grade — Basic: found both calls. Solid: explained header roles. Strong: explained why client-side permission checks are UX, not security.

---

## Flow 4: Persistence write — `Repository.create`

Why this flow matters: this is the transaction boundary and the mass-assignment defense for every create in the platform.

Open these files first:
- [repository.ts#L679-L724](../../packages/core/database/src/repository.ts#L679-L724) — `create`.
- [update-guard.ts#L23-L69](../../packages/core/database/src/update-guard.ts#L23-L69) — whitelist/blacklist sanitizer.
- [repository.ts#L188-L190](../../packages/core/database/src/repository.ts#L188-L190) — the `@transaction()` decorator source.
- [actions/create.ts#L13-L17](../../packages/core/actions/src/actions/create.ts#L13-L17) — how HTTP params become repository options.

Trace:

| Step | Owner | File | What happens | Data shape | Risk |
| --- | --- | --- | --- | --- | --- |
| 1 | Action | [create.ts#L13-L17](../../packages/core/actions/src/actions/create.ts#L13-L17) | pulls `whitelist, blacklist, updateAssociationValues, values` from `ctx.action.params` | client JSON | whitelist/blacklist can be set by ACL fixed params — not by the client |
| 2 | @transaction() | [repository.ts#L679](../../packages/core/database/src/repository.ts#L679) | decorator opens a Sequelize transaction if none passed ([L188-L190](../../packages/core/database/src/repository.ts#L188-L190)) | `Transaction` | forgetting to pass `transaction` in a hook splits atomicity |
| 3 | UpdateGuard | [repository.ts#L689-L695](../../packages/core/database/src/repository.ts#L689-L695) | `guard.sanitize(values)` strips non-whitelisted keys | sanitized values | this is the mass-assignment defense — bypassing repository bypasses it |
| 4 | Model.create | [repository.ts#L697-L700](../../packages/core/database/src/repository.ts#L697-L700) | insert inside the transaction | Model instance | — |
| 5 | updateAssociations | [repository.ts#L706-L709](../../packages/core/database/src/repository.ts#L706-L709) | nested association writes, same transaction | related rows | association values from clients need `updateAssociationValues` allow-list |
| 6 | Events | [repository.ts#L711-L721](../../packages/core/database/src/repository.ts#L711-L721) | `emitAsync('<collection>.afterCreateWithAssociations')` — still **inside** the transaction | — | slow listeners hold the transaction open; throwing rolls the create back (by design) |

Validation and authorization: model-level `validate` at [L696](../../packages/core/database/src/repository.ts#L696); authorization happened upstream in ACL. `update` additionally requires a filter — `@mustHaveFilter()` at [L752-L755](../../packages/core/database/src/repository.ts#L752-L755) prevents accidental table-wide updates.

Persistence and side effects: the whole write, associations, and after-hooks share one transaction — consistency by construction.

Tests that cover it: [packages/core/database/src/\_\_tests\_\_](../../packages/core/database/src/__tests__) (extensive repository suites).

What juniors usually miss: `afterCreateWithAssociations` firing inside the transaction. A listener that calls an external API does network I/O inside a DB transaction — a classic reliability smell to check for in plugins.

What seniors notice: `@mustHaveFilter()` is an **invariant encoded as a decorator** — the type system can't express "update must be scoped," so a runtime guard does. Same for `UpdateGuard`: the ORM's raw `model.update` is reachable, so the invariant holds only if everyone goes through Repository.

Interview angle: "How do you prevent mass assignment?" and "Where do you put transaction boundaries?" — answer with steps 3 and 2.

Drill: find one plugin listener on `afterCreateWithAssociations` and classify its side effect as safe-in-transaction or not. (Workflow's [CollectionTrigger.ts#L215-L239](../../packages/plugins/@nocobase/plugin-workflow/src/server/triggers/CollectionTrigger.ts#L215-L239) subscribes to db events — check how it handles the transaction, [L113](../../packages/plugins/@nocobase/plugin-workflow/src/server/triggers/CollectionTrigger.ts#L113).)
Self-grade — Basic: found a listener. Solid: traced its transaction handling. Strong: explained outbox as the alternative and when it's worth it.

---

## Flow 5: Async work — collection event → workflow execution

Why this flow matters: it's a real production job system: queueing, dedup, sync-vs-async modes, idempotent acquisition, worker distribution. The richest async material in the repo.

Open these files first:
- [CollectionTrigger.ts#L215-L239](../../packages/plugins/@nocobase/plugin-workflow/src/server/triggers/CollectionTrigger.ts#L215-L239) — subscribes to collection db events.
- [Dispatcher.ts#L93-L134](../../packages/plugins/@nocobase/plugin-workflow/src/server/Dispatcher.ts#L93-L134) — `trigger`: guards, dedup, sync/async branch.
- [Dispatcher.ts#L136-L188](../../packages/plugins/@nocobase/plugin-workflow/src/server/Dispatcher.ts#L136-L188) — `saveEvent`: serialize events → executions → queue.
- [Plugin.ts#L505-L533](../../packages/plugins/@nocobase/plugin-workflow/src/server/Plugin.ts#L505-L533) — public trigger/dispatch API.

Trace:

| Step | Owner | File | What happens | Data shape | Risk |
| --- | --- | --- | --- | --- | --- |
| 1 | CollectionTrigger | [CollectionTrigger.ts#L215-L239](../../packages/plugins/@nocobase/plugin-workflow/src/server/triggers/CollectionTrigger.ts#L215-L239) | `db.on('<collection>.afterCreate…')` listeners registered per enabled workflow | model + options | listener leak if `off` missed on disable ([L263](../../packages/plugins/@nocobase/plugin-workflow/src/server/triggers/CollectionTrigger.ts#L263)) |
| 2 | Trigger | [CollectionTrigger.ts#L113-L137](../../packages/plugins/@nocobase/plugin-workflow/src/server/triggers/CollectionTrigger.ts#L113-L137) | builds event context; passes the **caller's transaction** for sync workflows | `{ data }` snapshot | async workflows must NOT hold the request transaction |
| 3 | Dispatcher.trigger | [Dispatcher.ts#L93-L124](../../packages/plugins/@nocobase/plugin-workflow/src/server/Dispatcher.ts#L93-L124) | guards: app ready, workflow enabled, `eventKey` dedup, null context; sync → `triggerSync` (L122-L123), else enqueue | in-memory event tuple | events in memory are lost on crash before `saveEvent` persists them |
| 4 | saveEvent | [Dispatcher.ts#L141-L188](../../packages/plugins/@nocobase/plugin-workflow/src/server/Dispatcher.ts#L141-L188) | single-flight loop (the `saving` promise): create `Execution` row, then local pending list or `eventQueue.publish` | Execution row (status queued) | note SQLite special-case L144-L146 — dialect-aware concurrency |
| 5 | EventQueue | [Plugin.ts#L451-L452](../../packages/plugins/@nocobase/plugin-workflow/src/server/Plugin.ts#L451-L452) | queue consumer runs only when `serving()` — worker-mode aware | `{ executionId }` message | at-least-once delivery ⇒ acquisition must dedupe |
| 6 | acquireExecution | [Dispatcher.ts#L519-L586](../../packages/plugins/@nocobase/plugin-workflow/src/server/Dispatcher.ts#L519-L586) | claims the execution (with retry) so exactly one worker processes it | Execution row (status started) | this is the idempotency keystone |
| 7 | Processor | [Plugin.ts#L533](../../packages/plugins/@nocobase/plugin-workflow/src/server/Plugin.ts#L533) → [Processor.ts](../../packages/plugins/@nocobase/plugin-workflow/src/server/Processor.ts) | walks node graph, each node an `Instruction`; persists `Job` rows per node | Job rows | long chains; timeout manager exists ([ExecutionTimeoutManager.ts](../../packages/plugins/@nocobase/plugin-workflow/src/server/ExecutionTimeoutManager.ts)) |

Validation and authorization: workflows execute with system privileges — the *configuration* of workflows is ACL-guarded, the *execution* is not. That's an authorization boundary worth saying out loud.

Persistence and side effects: `Execution` and `Job` rows are the durable state machine; effects (mail, HTTP requests) live in instruction plugins.

Tests that cover it: extensive suites in [plugin-workflow/src/server/\_\_tests\_\_](../../packages/plugins/@nocobase/plugin-workflow/src/server/__tests__).

What juniors usually miss: the sync/async fork at [Dispatcher.ts#L122](../../packages/plugins/@nocobase/plugin-workflow/src/server/Dispatcher.ts#L122-L124). Sync workflows run inside the originating request (and can share its transaction, [Dispatcher.ts#L457](../../packages/plugins/@nocobase/plugin-workflow/src/server/Dispatcher.ts#L451-L480)); async ones are queued. Same API, opposite consistency and latency profiles.

What seniors notice: the in-memory `events` array between trigger and `saveEvent` is a durability gap (crash window). Mitigated by the startup re-dispatch ([Plugin.ts#L190-L191](../../packages/plugins/@nocobase/plugin-workflow/src/server/Plugin.ts#L190-L191) "check for queueing executions") — a recovery sweep, the standard compensation for non-transactional enqueue.

Interview angle: this flow *is* the system-design interview: at-least-once delivery, dedup keys, worker claiming, recovery sweeps. See [08-interview-prep/04](../08-interview-prep/04-system-design-from-this-repo.md).

Drill: write down what happens if the process crashes (a) after step 3 before step 4, (b) after step 4 before step 6, (c) during step 7. Verify each against the recovery code.
Self-grade — Basic: (b) correct. Solid: all three correct with anchors. Strong: proposed how to close gap (a) and what it costs.

---

## Flow 6: Plugin lifecycle — add → enable → load → install

Why this flow matters: everything is a plugin; you cannot contribute without knowing when your code runs.

Open these files first:
- [server/plugin.ts#L119-L131](../../packages/core/server/src/plugin.ts#L119-L131) — the hooks: `afterAdd`, `beforeLoad`, `load`, `install`, `upgrade`, `beforeEnable`, `afterEnable`.
- [plugin-manager.ts#L370, L513, L556](../../packages/core/server/src/plugin-manager/plugin-manager.ts#L370) — `add`, `install`, `enable`.
- [plugin.ts#L169-L214](../../packages/core/server/src/plugin.ts#L169-L214) — `loadMigrations` (beforeLoad/afterSync/afterLoad buckets), `loadCollections`.

Trace (happy path for `pm enable my-plugin`):

| Step | Owner | File | What happens | Risk |
| --- | --- | --- | --- | --- |
| 1 | PluginManager.add | [plugin-manager.ts#L370](../../packages/core/server/src/plugin-manager/plugin-manager.ts#L370) | resolve package, instantiate Plugin subclass, `afterAdd()` | name/package mismatches |
| 2 | beforeLoad | [plugin.ts#L121](../../packages/core/server/src/plugin.ts#L121) | register events, collections *definitions*, ACL snippets — DB not synced yet | touching tables here fails |
| 3 | load | [plugin.ts#L123](../../packages/core/server/src/plugin.ts#L123) | register resources, middleware, triggers | order across plugins matters |
| 4 | install | [plugin-manager.ts#L513](../../packages/core/server/src/plugin-manager/plugin-manager.ts#L513) → [plugin.ts#L125](../../packages/core/server/src/plugin.ts#L125) | one-time seeding (first enable) | must be idempotent — reruns happen |
| 5 | migrations | [plugin.ts#L169-L194](../../packages/core/server/src/plugin.ts#L169) | three buckets: beforeLoad / afterSync / afterLoad; run by [application upgrade](../../packages/core/server/src/application.ts#L1082-L1096) | wrong bucket = migration sees wrong schema state |

New collections/columns don't need migrations — schema sync happens on `yarn nocobase upgrade` (team rule in [AGENTS.md](../../AGENTS.md)); migrations are for data transforms and destructive changes.

What juniors usually miss: `install` vs `load` — `load` runs every boot; `install` once. Seeding in `load` duplicates data.

What seniors notice: the three migration buckets are a dependency-ordering solution: some migrations must run before collections load (renames), some after sync (backfills). Compare with Rails' single linear migration stream — this is more expressive and more footgun-prone.

Interview angle: "How would you design a plugin system?" — lifecycle hooks + toposorted middleware + per-plugin migrations is a complete answer.

Drill: pick [plugin-auth/src/server/plugin.ts](../../packages/plugins/@nocobase/plugin-auth/src/server/plugin.ts) and label every method with the lifecycle stage it belongs to and why it couldn't be one stage earlier.
Self-grade — Basic: labeled. Solid: justified each. Strong: found one registration that could move earlier/later and what would break.

---

## Flow 7: Server test boot — `createMockServer`

Why this flow matters: you'll read and write tests before you write features; this is the harness everything server-side uses.

Open these files first:
- [mock-server.ts#L82](../../packages/core/test/src/server/mock-server.ts#L82) — `MockServer extends Application` — tests run the *real* app class.
- [mock-server.ts#L226-L370](../../packages/core/test/src/server/mock-server.ts#L226-L370) — `mockServer()` / `createMockServer()` (boots + installs + starts).

| Step | What happens | Why it matters |
| --- | --- | --- |
| 1 | `mockServer(options)` builds an Application with a mock database ([mock-database.ts](../../packages/core/database/src/mock-database.ts)) | isolation: each test file gets its own schema/db |
| 2 | `createMockServer` runs install + start ([L344-L370](../../packages/core/test/src/server/mock-server.ts#L344)) | tests exercise the same boot path as production |
| 3 | `app.agent()` issues supertest requests through the full middleware chain | integration tests cover auth/ACL, not just handlers |

Team rules: run single files with `yarn test <path>`; server tests must run **sequentially** ([AGENTS.md](../../AGENTS.md)).

What seniors notice: `MockServer extends Application` is a deliberate fidelity-over-speed choice. The cost is slow tests and DB coupling; the benefit is that middleware ordering bugs and plugin lifecycle bugs are caught by unit-priced tests.

Interview angle: "Unit vs integration — where do you draw the line?" Point at this harness and defend the tradeoff.

Drill: read one test in [plugin-auth \_\_tests\_\_](../../packages/plugins/@nocobase/plugin-auth/src/server/__tests__) and list which flows (1–6) it implicitly exercises.

---

## Flow 8: Upgrade — `yarn nocobase upgrade`

Why this flow matters: schema evolution with zero-migration sync is unusual; knowing the exact ordering saves you from the classic "migration ran before the table existed" failure.

Open: [application.ts#L1082-L1096](../../packages/core/server/src/application.ts#L1082-L1096) (`upgrade`), [application.ts#L809-L833](../../packages/core/server/src/application.ts#L809-L833) (`loadCoreMigrations` creating three migrators).

Sequence: core `beforeLoad` migrations → (plugins load, collections defined) → db sync (schema auto-applied) → `afterSync` migrations → app load completes → `afterLoad` migrations. Preset plugin migrations interleave via [pm.loadPresetMigrations](../../packages/core/server/src/application.ts#L1096).

What seniors notice: auto-sync (create-only) plus hand-written migrations (transform/destroy) splits schema changes by risk class. Additive changes are free; risky changes are explicit and ordered. Rollback story: **investigate** — down-migrations appear rarely used; treat upgrades as forward-only and plan restores via backups.

Interview angle: "How do you evolve a schema safely in production?" Use the three-bucket design and the additive/destructive split as your framework.

Drill: read one real migration, e.g. [20231218132032-fix-allow-signup.ts](../../packages/plugins/@nocobase/plugin-auth/src/server/migrations/20231218132032-fix-allow-signup.ts), and identify its bucket, its idempotency, and its blast radius if run twice.
Self-grade — Basic: bucket right. Solid: idempotency assessed with evidence. Strong: wrote the guard you'd add if it weren't idempotent.

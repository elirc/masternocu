# Data Model & Persistence

## Two planes of schema

**Metadata plane** — the platform's own tables: users ([users.ts](../../packages/plugins/@nocobase/plugin-users/src/server/collections/users.ts)), roles (plugin-acl), authenticators/tokens (plugin-auth [collections](../../packages/plugins/@nocobase/plugin-auth/src/server/collections)), ui schemas (plugin-ui-schema-storage), workflows/executions/jobs (plugin-workflow [collections](../../packages/plugins/@nocobase/plugin-workflow/src/server/collections)), and crucially `collections`/`fields` themselves (plugin-data-source-main) — the tables that describe user tables.

**Data plane** — a real SQL table per user-defined collection, created by schema sync at definition time, with real indexes (`unique: true` on username/email/phone in the users def) and real constraints.

## Key entities and relationships (metadata plane)

```
users ──< rolesUsers >── roles ──< rolesResources ──< rolesResourcesActions
users ──< tokens (jti records)          roles ──< snippets/strategies
collections ──< fields                  uiSchemas (tree via x-uid paths)
workflows ──< executions ──< jobs       workflows ──< flow_nodes
```

(Direction: `A ──< B` = one A, many B. Table names indicative; confirm in each plugin's `src/server/collections/` before relying on them.)

## How a collection definition becomes storage

`defineCollection({...})` files are loaded during plugin `beforeLoad`/`load` ([plugin.ts#L196](../../packages/core/server/src/plugin.ts#L196)); the database package turns fields into Sequelize attributes (type map under [database/src/fields](../../packages/core/database/src/fields)); `yarn nocobase upgrade` (or install) syncs schema — **additive changes need no migration files** (team rule, [AGENTS.md](../../AGENTS.md)).

Field definitions carry more than storage: `hidden: true` (never serialize — password, resetToken), `unique`, `interface` + `uiSchema` (how the UI renders it), `migrationRules` ([users.ts#L17](../../packages/plugins/@nocobase/plugin-users/src/server/collections/users.ts#L17)) and `dumpRules` for backup/restore grouping. One definition feeds four subsystems — storage, API, UI, backup. That's the architectural bet of the whole product.

## Transactions and consistency expectations

- Every repository write opens/joins a transaction via `@transaction()` ([repository.ts#L679](../../packages/core/database/src/repository.ts#L679), builder at [L188-L190](../../packages/core/database/src/repository.ts#L188-L190)).
- The unit of consistency is: **row + its association writes + all `after*WithAssociations` listeners** ([L706-L721](../../packages/core/database/src/repository.ts#L706-L721)). A listener throwing rolls back the user's write — powerful for invariants (e.g. cascading metadata), dangerous for slow or flaky listeners.
- Cross-collection multi-step operations must pass `transaction` explicitly through options; forgetting it silently splits atomicity (no error — the second call just starts its own transaction). Review focus: any repository call inside a hook that doesn't forward `options.transaction`.
- Sync workflows can join the request's transaction ([Dispatcher prepare, note at L457](../../packages/plugins/@nocobase/plugin-workflow/src/server/Dispatcher.ts#L451-L480)); async ones must not — they outlive the request.

## Reads: filters, eager loading, pagination

Client filter JSON → [filter-parser.ts](../../packages/core/database/src/filter-parser.ts) (operator allow-list) → [options-parser.ts](../../packages/core/database/src/options-parser.ts) → Sequelize options. Associations load through the [EagerLoadingTree](../../packages/core/database/src/eager-loading) ([used in find, repository.ts#L548-L580](../../packages/core/database/src/repository.ts#L548-L580)) — batched loading rather than JOIN explosions or per-row N+1. Counting has a big-table escape hatch: estimated row counts flip collections to `simplePaginate` ([list.ts#L51-L58](../../packages/core/actions/src/actions/list.ts#L51-L58)).

## How to safely change schema here (the procedure)

1. **Additive** (new column/collection/index): edit the collection def; no migration; note that deploys must run `nocobase upgrade` (docker does automatically).
2. **Transforming** (rename, backfill, split): collection def change **plus** a migration under the plugin's `src/server/migrations/`, in the right bucket — `beforeLoad` (must run before app code sees the schema), `afterSync` (needs the new columns to exist — backfills), `afterLoad` (needs the app running). Buckets: [plugin.ts#L169-L194](../../packages/core/server/src/plugin.ts#L169-L194); real examples: [plugin-auth migrations](../../packages/plugins/@nocobase/plugin-auth/src/server/migrations).
3. **Destructive**: same as 2, plus a backup story — down-migrations are not the practiced rollback path here (**investigate** before claiming otherwise; see [risk register](../09-reference/risk-register.md)). Plan rollback as restore-or-roll-forward.
4. Always: import column types from `DataTypes` in migrations; don't copy a neighbor's type without checking (team rule, [AGENTS.md](../../AGENTS.md)).
5. Write the migration idempotently (guard on column existence / data state) — upgrades can be re-run.

Interview angle: "How do you do zero-downtime schema changes?" — expand-migrate-contract maps cleanly onto this repo's additive-sync + bucketed-migrations design. Also "ORM tradeoffs": this repo shows the ORM wrapped in a Repository precisely because raw ORM surface is too permissive ([Pattern 4](05-pattern-catalog.md#pattern-4-repository-over-raw-orm)).

Drill: design (on paper) the migration plan to rename `users.nickname` to `users.displayName` without breaking stored ui schemas that reference the field name. List every consumer you'd have to update (storage, uiSchema rows, ACL field permissions, i18n labels). Self-grade — Strong: you noticed the uiSchema rows make this a *data* migration, not just DDL.

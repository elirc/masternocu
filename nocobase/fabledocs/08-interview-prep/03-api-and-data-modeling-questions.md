# API & Data Modeling Question Cards

Thirteen cards anchored to this repo's actual API grammar, schema machinery, and auth model.

## Q1: Design the URL scheme for a CRUD-heavy API. Defend it.
Repo anchor: `<resource>:<action>` grammar ([resourcer.ts#L330](../../packages/core/resourcer/src/resourcer.ts#L330)) vs REST verbs.
Junior: GET/POST/PUT/DELETE per entity.
Mid: this repo's RPC-flavored grammar handles custom actions (`users:export`, `auth:signIn`) uniformly — REST purity vs action extensibility tradeoff.
Senior: what's lost — HTTP-verb semantics for caches/proxies, per-route specs — and what's gained: one gate for authz and one client. Names when each wins.

## Q2: Where does validation belong?
Repo anchor: the seven-layer gauntlet in [03-validation-auth-and-permissions](../03-architecture-and-patterns/03-validation-auth-and-permissions.md) — param sanity pre-auth ([application.ts#L1333](../../packages/core/server/src/application.ts#L1333)), field validators, model validate ([repository.ts#L696](../../packages/core/database/src/repository.ts#L696)).
Mid: validate at the boundary for shape, at the model for domain rules; never trust client-only validation.
Senior: *ordering* — cheap syntactic checks before auth (DoS surface), semantic checks after; and duplication policy between client hints and server truth.

## Q3: AuthN vs AuthZ — show me the seam in a real system.
Repo anchor: separate middlewares, toposorted `auth` before `acl` ([application.ts#L1332](../../packages/core/server/src/application.ts#L1332), [data-source.ts#L80-L82](../../packages/core/data-source-manager/src/data-source.ts#L80-L82)); 401 vs 403.
Mid: identity vs permission, distinct failure codes, distinct storage (tokens vs roles).
Senior: the ordering as a *tested invariant* ([ticket 14](../06-contribution-practice/01-good-first-tickets.md#ticket-14-test-the-auth-before-acl-ordering)); role caching consistency edges.

## Q4: How do you stop IDOR in a multi-user API?
Repo anchor: ACL row-scope injection ([acl.ts#L412+](../../packages/core/acl/src/acl.ts#L412)); nested resource resolution ([L379-L388](../../packages/core/acl/src/acl.ts#L379-L388)).
Junior: "check the user id in the handler."
Mid: scoping *injected into the query* centrally so every read is filtered, not per-handler checks; the get-vs-list consistency trap.
Senior: nested/association paths as the classic gap; the negative test as a permanent fixture ([recipe 4](../05-quality-engineering/02-writing-tests-here.md#recipe-4--row-scope-rejection-the-idor-test)).

## Q5: Pagination for a table that could be 10 rows or 10 million.
Repo anchor: [list.ts#L33-L79](../../packages/core/actions/src/actions/list.ts#L33-L79) with the estimated-count fallback (L51-58); [cursor-builder.ts](../../packages/core/database/src/cursor-builder.ts) exists for cursor mode.
Full ladder in [JS/TS Q13](01-js-ts-node-deep-dive.md#q13-pagination--offset-vs-cursor-vs-estimated-counts) — the killer detail is that the *count strategy* is the bottleneck, not the page fetch.

## Q6: Model "users have roles, roles grant actions on resources."
Repo anchor: users/roles collections (plugin-users, plugin-acl), in-memory ACL hydration ([acl.ts#L179-L219](../../packages/core/acl/src/acl.ts#L179-L219)).
Mid: M2M users↔roles, roles→resource-action grants, plus default role; evaluate at request time.
Senior: hydrate-to-memory vs query-per-check tradeoff (latency vs invalidation complexity — see [debugging scenario 3](../05-quality-engineering/03-systematic-debugging.md#scenario-3-user-can-still-access-data-after-their-role-was-revoked)); field- and row-level extensions.

## Q7: When do you denormalize / when is a JSON column right?
Repo anchor: `systemSettings` JSON on users ([users.ts#L112-L116](../../packages/plugins/@nocobase/plugin-users/src/server/collections/users.ts#L112-L116)) vs first-class collections for anything queried/permissioned; ui schemas as JSON trees (queried by uid only).
Mid: JSON for opaque per-row config; columns for anything filtered, sorted, indexed, or constrained.
Senior: the migration asymmetry — moving JSON→columns later is a data migration under load; anchoring the choice to *query and permission needs*, not developer convenience.

## Q8: Transactions — where's the boundary and who decides?
Repo anchor: `@transaction()` at the repository method ([repository.ts#L679](../../packages/core/database/src/repository.ts#L679)); callers pass `transaction` to enlist ([createMany, L739](../../packages/core/database/src/repository.ts#L732-L744)); listeners run inside ([L711-L721](../../packages/core/database/src/repository.ts#L711-L721)).
Mid: unit-of-work = the API operation; join-if-present pattern.
Senior: the listener-in-transaction blast radius, sync workflows sharing request transactions ([Dispatcher.ts#L451-L480](../../packages/plugins/@nocobase/plugin-workflow/src/server/Dispatcher.ts#L451-L480)), and why cross-service transactions don't exist (→ sagas/outbox).

## Q9: How do you evolve a schema without downtime?
Repo anchor: additive auto-sync + three-bucket migrations ([plugin.ts#L169-L194](../../packages/core/server/src/plugin.ts#L169-L194), [application.ts#L1082-L1096](../../packages/core/server/src/application.ts#L1082-L1096)).
Mid: expand-migrate-contract; backwards-compatible deploys.
Senior: bucketing by *dependency on app state* (before-load renames vs after-sync backfills); idempotent migrations because reruns happen; roll-forward posture with backups for destructive steps.

## Q10: Design API auth: tokens, expiry, revocation, renewal.
Repo anchor: the whole [Flow 2](../01-codebase-cartography/05-key-flows.md#flow-2-sign-in--post-apiauthsignin) + renewal via `x-new-token` response header (observed in [token-controller.test.ts#L125](../../packages/plugins/@nocobase/plugin-auth/src/server/__tests__/token-controller.test.ts#L115-L126)).
Mid: short-lived JWT + renewal channel + server-side revocation list.
Senior: three independent expiries (token, session-age, blacklist — [auth.ts#L109-L155](../../packages/core/auth/src/base/auth.ts#L109-L155)) and why each exists; concurrent-renewal races (two tabs) and the jti cache handling it (`RENEWED_JTI_CACHE_MS` import, same test file L14).

## Q11: Bulk import 100k rows through your API — what breaks?
Repo anchor: [createMany's serial transactional loop](../../packages/core/database/src/repository.ts#L732-L744); [plugin-action-import](../../packages/plugins/@nocobase/plugin-action-import) and [plugin-async-task-manager](../../packages/plugins/@nocobase/plugin-async-task-manager) exist for the real answer.
Mid: request timeouts, memory, one-giant-transaction locks; chunking.
Senior: turn it into an async job with progress reporting and partial-failure semantics (per-row error report, not all-or-nothing) — and note that hooks/events per row are the hidden cost multiplier.

## Q12: Caching an authenticated API — what can you actually cache?
Repo anchor: role/permission caching + invalidation events (`cache:del:roles`, [auth.ts#L317](../../packages/core/auth/src/base/auth.ts#L311-L320)); cache manager core ([packages/core/cache](../../packages/core/cache)).
Mid: per-user vs shared cache split; TTL vs event invalidation.
Senior: ACL-scoped responses poison shared caches (the [system-design variation 3](04-system-design-from-this-repo.md#variation-prompts-practice-each-for-10-minutes-aloud)); cache *derived authorization state* (roles) rather than responses; the revoked-role staleness bug class.

## Q13: What makes an operation safe to retry?
Repo anchor: `firstOrCreate`/`updateOrCreate` ([repository.ts#L637-L666](../../packages/core/database/src/repository.ts#L637-L666)); workflow eventKey dedup + claim acquisition ([Dispatcher.ts#L108-L116, L519-L586](../../packages/plugins/@nocobase/plugin-workflow/src/server/Dispatcher.ts#L108-L116)).
Mid: idempotency via natural keys/upserts; idempotency keys for POSTs.
Senior: the uniqueness *enforcement point* must be the database (constraint/claim), not application checks — check-then-act races otherwise; ties back to [JS/TS Q1](01-js-ts-node-deep-dive.md#q1-javascript-is-single-threaded--can-you-still-get-race-conditions).

Practice protocol: cards 1, 4, 9, 10 aloud on separate days; card 11 as a 20-minute whiteboard. Grade with the golden rule — every answer carried an example + tradeoff + failure mode, or it doesn't count.

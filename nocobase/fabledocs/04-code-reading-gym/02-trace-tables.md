# Trace Tables

Fill these yourself first (columns: step, file/line, value shape, owner, transformation, risk); the seeded rows are training wheels. Rule: every row must name a real file — if you can't, you haven't found the step yet.

## Trace 1: UI → API — user clicks "refresh" on a table block

| Step | File/line | Value shape | Owner | Transformation | Risk |
| --- | --- | --- | --- | --- | --- |
| 1 | [DataBlockRequestProvider.tsx#L247](../../packages/core/client/src/data-source/data-block/DataBlockRequestProvider.tsx#L247) | `{ filter, page, pageSize, appends }` | client block | UI state → request params | stale params after schema edit |
| 2 | [APIClient.ts#L90-L96](../../packages/core/sdk/src/APIClient.ts#L90-L96) | axios config + auth headers | sdk | adds `Authorization`, `X-Role` | wrong role header ⇒ 403s that "work in another tab" |
| 3 | *(you fill: Koa entry through the chain — which middlewares touch this GET?)* | | | | |
| 4 | [acl.ts#L399-L403](../../packages/core/acl/src/acl.ts#L399-L403) | `ctx.permission` | ACL | role+resource+action → can/params | scope filter merged here — verify it lands in step 5's filter |
| 5 | [list.ts#L99-L107](../../packages/core/actions/src/actions/list.ts#L99-L107) | repository options | action | params → find options | client filter merged with ACL filter — precedence matters |
| 6 | [repository.ts#L548-L580](../../packages/core/database/src/repository.ts#L548-L580) | Sequelize options → rows | repository | eager-loading tree | appends width |
| 7 | *(you fill: where does `{ data, meta }` get wrapped on the way out?)* | | | | |

## Trace 2: Persistence — `users:create` with a nested role assignment

Seed rows given for 1 and 4; fill 2–3 and 5–7 (UpdateGuard, transaction open, model create, updateAssociations, events, commit).

| Step | File/line | Value shape | Owner | Transformation | Risk |
| --- | --- | --- | --- | --- | --- |
| 1 | [create.ts#L13-L17](../../packages/core/actions/src/actions/create.ts#L13-L17) | `{ values: { nickname, roles: [...] } }` | action | params → CreateOptions | `updateAssociationValues` gate for nested writes |
| 4 | [repository.ts#L706-L709](../../packages/core/database/src/repository.ts#L706-L709) | instance + values | repository | association sync in same txn | partial nested failures roll back everything — desired? |

## Trace 3: Auth — request with an about-to-expire token

Trace `checkToken` ([auth.ts#L109-L155](../../packages/core/auth/src/base/auth.ts#L109-L155)) and renewal ([L208-L243](../../packages/core/auth/src/base/auth.ts#L208-L243)): token claims in, statuses out, renewed token back to the client (find the response header or body path yourself — that's the exercise), plus which cache reads happen per request. Risk column focus: what happens when two tabs renew concurrently with the same jti.

## Trace 4: Error path — repository throws mid-create

Start: validation error at [repository.ts#L696](../../packages/core/database/src/repository.ts#L696). Trace: transaction rollback (decorator), how the error propagates up through action → resourcer `execute` ([resourcer.ts#L425](../../packages/core/resourcer/src/resourcer.ts#L425)) → Koa error handling → what JSON the client actually receives (find the error formatter — plugin-error-handler exists: [packages/plugins/@nocobase/plugin-error-handler](../../packages/plugins/@nocobase/plugin-error-handler)). Risk focus: which layer decides the HTTP status, and whether internal messages leak.

## Trace 5: Async — schedule-triggered workflow on a worker instance

From [ScheduleTrigger](../../packages/plugins/@nocobase/plugin-workflow/src/server/triggers/ScheduleTrigger) firing → `trigger` → queue publish ([Dispatcher.ts#L167](../../packages/plugins/@nocobase/plugin-workflow/src/server/Dispatcher.ts#L167)) → worker consumption ([Plugin.ts#L451-L452](../../packages/plugins/@nocobase/plugin-workflow/src/server/Plugin.ts#L451-L452)) → acquisition → processor → job rows. Risk focus per row: which steps can double-fire when two instances both think they're the scheduler (then find the actual dedup for schedules — **investigate**, document what you find).

## Self-grading (all traces)

Basic: rows filled with correct files. Solid: value-shape column accurate enough that a colleague could reconstruct payloads; every owner correct. Strong: every risk cell is *specific* ("scope filter could be overwritten by client filter merge order" — then you checked which wins and wrote the answer with an anchor).

Finished traces 1 and 3 feed directly into interview narration practice ([08/05](../08-interview-prep/05-debugging-and-code-review-rounds.md)).

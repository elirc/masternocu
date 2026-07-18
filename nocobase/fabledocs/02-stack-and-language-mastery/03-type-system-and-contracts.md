# Type System & Contracts

TypeScript's job in a codebase this dynamic: encode the contracts that *can* be encoded, and know precisely which ones can't.

## What types can hold here

- **Options objects as contracts**: `CreateOptions`, `UpdateOptions`, `FirstOrCreateOptions` on the Repository ([repository.ts#L637-L680](../../packages/core/database/src/repository.ts#L637-L680)) — the shape of every write in the platform. Read them before writing repository calls; they're the documentation.
- **Generics for framework extension**: `Application<StateT, DefaultContext>` ([application.ts#L222](../../packages/core/server/src/application.ts#L222)) threads your ctx extensions through Koa's types; the client Application takes similar type params ([Application.tsx#L110](../../packages/core/client/src/application/Application.tsx#L110)).
- **Discriminating by narrowing**: `instanceof` guards select capabilities, e.g. `dataSource.collectionManager instanceof SequelizeCollectionManager` before touching `.db` ([application.ts#L1319-L1330](../../packages/core/server/src/application.ts#L1319-L1330)) — the honest way to handle heterogeneous data sources.

## What types cannot hold here (know these cold)

1. **Runtime schemas**: collections and fields are rows, not types. `repository.create({ values })` can't type-check `values` against a user-defined collection. The compensation is runtime: `UpdateGuard` ([update-guard.ts#L23](../../packages/core/database/src/update-guard.ts#L23-L69)) and model validation ([repository.ts#L696](../../packages/core/database/src/repository.ts#L696)).
2. **Temporal facts**: `ctx.permission` exists only after ACL middleware ran ([acl.ts#L399-L403](../../packages/core/acl/src/acl.ts#L390-L403)). A type saying it always exists lies; `unknown`-until-checked is truthful but noisy. Teams pick a convention — this one leans on ordering guarantees (toposort tags) instead of types.
3. **Cross-boundary shapes**: ui schemas, workflow node configs, filter JSON — all `object`-ish at the boundary. The `filter` grammar (`$eq`, `$in`, nested keys) is parsed and allow-listed at runtime ([filter-parser.ts](../../packages/core/database/src/filter-parser.ts)), which is the security-relevant contract check types can't do.

Transferable framing (use in interviews): *types are compile-time contracts; guards are runtime contracts; tests are behavioral contracts.* A system needs all three, and the more dynamic the product, the more weight shifts right.

## House rules that shape your diffs

From [AGENTS.md](../../AGENTS.md): no new `any` — use a specific type, a generic, or `unknown` + narrowing; when touching code with existing `any`, tighten it if feasible. Practically: prefer `satisfies` for config literals (keeps inference, checks shape), type predicates (`x is Foo`) over `as` casts, and narrow at the boundary once instead of casting repeatedly downstream.

Real tightening candidates you'll meet: `protected middlewareHandlers = new Map<string, any>` ([resourcer.ts#L173](../../packages/core/resourcer/src/resourcer.ts#L173)) — [ticket 5](../06-contribution-practice/01-good-first-tickets.md#ticket-5-type-the-resourcers-middlewarehandlers-map).

## Drills

1. Write the type predicate that would replace one `as any` you find under `packages/core/actions` (search `as any`, pick the simplest). Don't PR it yet — grade it against the "would a maintainer accept this?" checklist in [06/01](../06-contribution-practice/01-good-first-tickets.md).
2. For `ctx.permission`, sketch three designs (declare-merge as always-present; optional + checks; branded post-ACL context type) and write one sentence on the failure mode of each.
3. Read `FirstOrCreateOptions` and answer from types alone: can `firstOrCreate` take a transaction? ([repository.ts#L637-L647](../../packages/core/database/src/repository.ts#L637-L647)).

## Interview angle

- "`unknown` vs `any`" and "typing middleware context" → [Q7](../08-interview-prep/01-js-ts-node-deep-dive.md#q7-unknown-vs-any-how-would-you-type-koas-ctx-extensions)
- "How do you type dynamic/user-defined data?" → the three-contracts framing above, with the UpdateGuard anchor.
- "Generics in practice" → Application's StateT/ContextT example beats any toy `identity<T>`.

# Annotation Drills

Ten real excerpts. For each: open the anchor, and **write down** (paper or scratch file) — inputs, outputs, dependencies, invariants, side effects, failure modes — *before* reading the "what to check" notes. Then self-grade with the rubric at the bottom.

The skill being trained: reading unfamiliar code the way a senior does — contracts first, happy path second.

---

## Drill 1 — `Repository.create`
Anchor: [repository.ts#L679-L724](../../packages/core/database/src/repository.ts#L679-L724)
Annotate especially: what opens/commits the transaction; which lines can throw after the INSERT; whether the emitted events are inside or outside the transaction.
What to check afterwards: the array branch delegating to `createMany`; `UpdateGuard.fromOptions` inputs (`whitelist` origin); `hooks !== false` escape hatch and who uses it.

## Drill 2 — ACL middleware
Anchor: [acl.ts#L369-L407](../../packages/core/acl/src/acl.ts#L369-L407)
Annotate: where the role comes from; the two resource-name rewrites; what `ctx.can` returning `null` means downstream; what `compose(acl.middlewares.nodes)` implies about extension.
Invariant to find: `ctx.state.currentRole` must be set by an earlier middleware — name it and its ordering guarantee ([data-source.ts#L80-L82](../../packages/core/data-source-manager/src/data-source.ts#L80-L82)).

## Drill 3 — `Dispatcher.trigger`
Anchor: [Dispatcher.ts#L93-L134](../../packages/plugins/@nocobase/plugin-workflow/src/server/Dispatcher.ts#L93-L134)
Annotate: all five early-return guards and whether each is observable (logged? failure recorded?); the return-type asymmetry (`void` vs `Promise<Processor>`) between async and sync paths and what callers can/can't rely on.
Failure mode to find: which guard silently drops an event with *no* `handleTriggerFail` call.

## Drill 4 — `saveEvent` single-flight loop
Anchor: [Dispatcher.ts#L136-L188](../../packages/plugins/@nocobase/plugin-workflow/src/server/Dispatcher.ts#L136-L188)
Annotate: why `this.saving` is a promise, not a boolean; the SQLite special case (L144-L146); the `finally` re-arm; where an event could be lost if the process dies.
This is the repo's best concurrency excerpt — do it twice, a day apart.

## Drill 5 — `BaseAuth.checkToken` region
Anchor: [auth.ts#L109-L155](../../packages/core/auth/src/base/auth.ts#L109-L155)
Annotate: every distinct token status and what the client should do for each; the difference between JWT expiry, session expiration (`signInTime`, L155), and blacklisting.
Contract to state: what exactly must be true for a request to proceed as `currentUser`.

## Drill 6 — `collectionToResourceMiddleware`
Anchor: [data-source.ts#L134-L164](../../packages/core/data-source-manager/src/data-source.ts#L134-L164)
Annotate: when a resource is auto-defined; what happens for names with dots; the security consequence (every collection is reachable unless ACL says no).
Ownership question: who *owns* the resource definition after auto-define — the middleware or the plugin that defined the collection?

## Drill 7 — default `list` action
Anchor: [list.ts#L20-L107](../../packages/core/actions/src/actions/list.ts#L20-L107)
Annotate: every value read from `ctx.action.params` (that's the public API contract); both pagination modes and what `meta` contains in each; the two repository calls and their cost profile.
Trap to find: which branch skips the exact COUNT and what UI feature that silently degrades.

## Drill 8 — client `BlockProvider` request context
Anchor: [BlockProvider.tsx#L99-L131](../../packages/core/client/src/block-provider/BlockProvider.tsx#L99-L131)
Annotate: what's in the context value; why `__parent` exists (nested blocks); the `useMemo` dependency list at L114 and what re-renders when `service` identity changes.
React-specific: is this context read-heavy or write-heavy, and what does that mean for render performance?

## Drill 9 — `signNewToken`
Anchor: [auth.ts#L271-L287](../../packages/core/auth/src/base/auth.ts#L271-L287)
Annotate: which claims go in the JWT vs which stay server-side; units (`Math.floor(...ms/1000)` — seconds vs milliseconds is a real bug class); what `temp: true` might imply (investigate — trace its readers before asserting).

## Drill 10 — plugin lifecycle stubs
Anchor: [plugin.ts#L119-L131](../../packages/core/server/src/plugin.ts#L119-L131) plus one real implementation: [plugin-auth server plugin.ts](../../packages/plugins/@nocobase/plugin-auth/src/server/plugin.ts)
Annotate the real plugin: for each method, why its registrations belong in that phase and the earliest phase they'd break in.

---

## Self-grading rubric (apply per drill)

| Level | Observable behavior |
| --- | --- |
| Weak | Named the file and paraphrased the happy path |
| Basic | Listed inputs/outputs correctly, missed a failure path |
| Solid | All inputs/outputs + at least one invariant stated as a sentence ("X must hold before Y runs") + all early returns found |
| Strong | Also: identified a side effect the function's *name* doesn't advertise, proposed the test that pins the riskiest behavior, and can say what a caller may NOT assume |

Keep your annotations. Drills 1–4 become interview material directly: they're the anchors cited in the [JS/TS question cards](../08-interview-prep/01-js-ts-node-deep-dive.md).

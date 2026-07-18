# Performance Thinking

## Measure first — the instruments that already exist

- **SQL timing**: every query logs with `executeTime` via the database logger ([application.ts#L1383-L1399](../../packages/core/server/src/application.ts#L1383-L1399)). This is your first stop for any "slow API" report — see [debugging scenario 4](03-systematic-debugging.md#scenario-4-list-endpoint-is-slow-on-one-big-collection).
- **Request logging** with reqId + duration ([helper.ts#L80](../../packages/core/server/src/helper.ts#L80)); perf hooks are available behind `options.perfHooks` ([application.ts#L1344-L1346](../../packages/core/server/src/application.ts#L1344-L1346)).
- **Workflow metrics**: queued-events gauge already observed ([Plugin.ts#L411](../../packages/plugins/@nocobase/plugin-workflow/src/server/Plugin.ts#L411)).
- **Benchmarks**: a `benchmark/` directory and `yarn benchmark`/`yarn perf` scripts exist at root (__inferred__; internals not audited).
- Browser: React DevTools profiler for block re-renders; network tab for the `{data, meta}` payload sizes.

The transferable law: *never optimize what you haven't measured; never measure without a hypothesis.* Ranked below are the hypotheses worth having in this codebase.

## Likely hotspot classes, with anchors

1. **COUNT on large collections** — mitigated by the estimated-count switch to `simplePaginate` ([list.ts#L51-L58](../../packages/core/actions/src/actions/list.ts#L51-L58)), but only under conditions; a large collection outside them pays full `findAndCount` ([L79](../../packages/core/actions/src/actions/list.ts#L79)).
2. **Un-indexed user-defined filters** — users create collections and filter on any field; nothing forces an index. Finding: SQL log shows a slow SELECT with a WHERE on an unindexed column. Fix: index via field config; product-level guardrails are a [senior project](../06-contribution-practice/03-senior-build-projects.md).
3. **Wide `appends`** — each appended association extends the eager-loading tree ([repository.ts#L548-L580](../../packages/core/database/src/repository.ts#L548-L580)); blocks requesting many relations multiply payloads. Look for `appends=` in slow requests before blaming the DB.
4. **Serial async that could batch** — e.g., row-by-row work in workflow loops or import paths; the `createMany` loop is serial *by transactional necessity* ([repository.ts#L732-L744](../../packages/core/database/src/repository.ts#L732-L744)) — bulk insert is the escape hatch when hooks aren't needed.
5. **Transaction length** — event listeners inside write transactions ([repository.ts#L711-L721](../../packages/core/database/src/repository.ts#L711-L721)) turn listener latency into lock time. Under write contention, *this* is the first suspect.
6. **Client re-render storms** — context values and services at block boundaries ([BlockProvider.tsx#L109-L117](../../packages/core/client/src/block-provider/BlockProvider.tsx#L99-L117)); a page is many blocks, each with its own service — profile before memoizing, but expect wins near context providers.
7. **Bundle size** — the v1 client ships a large component registry; lazy loading exists (`lazy-helper` in both client and flow-engine dirs). When touching client entry paths, check what your import drags into the initial chunk.
8. **Long-running executions starving the loop** — mitigated by deliberate `setImmediate` yields ([Dispatcher.ts#L228](../../packages/plugins/@nocobase/plugin-workflow/src/server/Dispatcher.ts#L228)) and worker-mode separation; a CPU-heavy custom instruction in a standalone deployment still hurts request latency.

## How to find each (cheap probes)

| Suspect | Probe |
| --- | --- |
| N+1 / query count | count queries per request in the SQL log; >20 for a list = investigate appends/hooks |
| Missing index | `EXPLAIN` the logged slow statement (DB client) |
| Serial awaits | wall time ≫ sum of SQL times ⇒ time is in JS/network between queries |
| Render storms | React Profiler "why did this render" on one block |
| Bundle | build with analyzer (rsbuild option) — __inferred__ |
| Lock contention | DB's lock/wait views while reproducing concurrent writes |

## Interview angle

- "How would you speed up a slow endpoint?" — narrate: SQL log → dominant statement → hypothesis class from the list above → fix → re-measure. Concrete beats generic ("I'd check for N+1").
- "Pagination at scale" → [Q13](../08-interview-prep/01-js-ts-node-deep-dive.md#q13-pagination--offset-vs-cursor-vs-estimated-counts).
- "What's the cost of ORMs?" → eager-loading tree vs JOINs vs N+1 — this repo shows the middle path.

Drill: pick any list endpoint locally, capture its SQL log for one request, and write the query inventory (count, total ms, slowest statement). Self-grade — Strong: you attributed >80% of wall time to named statements or named JS gaps.

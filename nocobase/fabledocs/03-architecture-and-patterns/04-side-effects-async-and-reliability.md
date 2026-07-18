# Side Effects, Async & Reliability

## Map of side-effect producers

| Side effect | Triggered by | Mechanism | Anchor |
| --- | --- | --- | --- |
| Workflow executions | collection writes, schedules, manual actions | db events → Dispatcher → queue | [CollectionTrigger.ts#L215-L239](../../packages/plugins/@nocobase/plugin-workflow/src/server/triggers/CollectionTrigger.ts#L215-L239) |
| Email / notifications | workflow nodes, notification manager | instruction plugins (plugin-workflow-mailer, plugin-notification-*) | [packages/plugins/@nocobase/plugin-notification-manager](../../packages/plugins/@nocobase/plugin-notification-manager) |
| External HTTP calls | workflow request node, custom-request action | plugin-workflow-request / plugin-action-custom-request | SSRF surface — see [security checklist](../05-quality-engineering/05-security-checklist.md) |
| Cache writes/invalidations | role changes, sign-out | events like `cache:del:roles` | [auth.ts#L317](../../packages/core/auth/src/base/auth.ts#L311-L320) |
| Audit records | every request (middleware) | audit manager, position `after: 'generateReqId'` | [helper.ts#L78](../../packages/core/server/src/helper.ts#L78) |
| Cross-instance sync | config changes in cluster | pub-sub + sync-message manager | [packages/core/server/src/pub-sub-manager](../../packages/core/server/src/pub-sub-manager), [sync-message-manager.ts](../../packages/core/server/src/sync-message-manager.ts) |
| File writes | uploads | plugin-file-manager storages | [packages/plugins/@nocobase/plugin-file-manager](../../packages/plugins/@nocobase/plugin-file-manager) |

## The reliability concepts, each with its local incarnation

- **Idempotency** — dedup by `eventKey` before enqueue ([Dispatcher.ts#L108-L116](../../packages/plugins/@nocobase/plugin-workflow/src/server/Dispatcher.ts#L108-L116)); claim-based acquisition so one execution runs once even with duplicate deliveries ([L519-L586](../../packages/plugins/@nocobase/plugin-workflow/src/server/Dispatcher.ts#L519-L586)); `firstOrCreate/updateOrCreate` as idempotent write primitives ([repository.ts#L637-L666](../../packages/core/database/src/repository.ts#L637-L666)). Definition to give in interviews: *an operation is idempotent when running it twice has the effect of running it once; you engineer it with natural keys, claims, or upserts.*
- **Retries** — `acquireWithRetry` ([Dispatcher.ts#L562](../../packages/plugins/@nocobase/plugin-workflow/src/server/Dispatcher.ts#L562)); queue publish failures are logged and the execution row remains for the recovery sweep. Rule: retry only idempotent steps; otherwise you need dedup on the consumer.
- **Recovery sweep (compensation for non-transactional enqueue)** — on start, "check for queueing executions" re-dispatches persisted-but-unprocessed work ([Plugin.ts#L190-L191](../../packages/plugins/@nocobase/plugin-workflow/src/server/Plugin.ts#L190-L191)). This is the pragmatic alternative to a full **outbox** (write the event in the same transaction as the data, ship it separately). Know both; be able to say when the sweep is enough (single system of record, tolerable delay) and when outbox is required (must-never-lose events).
- **Backpressure** — mostly *absent* by design at the trigger buffer (in-memory `events` array is unbounded — a burst grows memory; **possible risk**, see [risk register](../09-reference/risk-register.md)); present at processing via single-flight loops and `setImmediate` yields ([Dispatcher.ts#L228](../../packages/plugins/@nocobase/plugin-workflow/src/server/Dispatcher.ts#L228)).
- **Timeouts** — execution-level timeout management exists ([ExecutionTimeoutManager.ts](../../packages/plugins/@nocobase/plugin-workflow/src/server/ExecutionTimeoutManager.ts)); external HTTP nodes need their own (verify per instruction plugin before relying on it).
- **Failure visibility** — every early drop in `trigger` logs a warning with workflow id ([Dispatcher.ts#L99-L120](../../packages/plugins/@nocobase/plugin-workflow/src/server/Dispatcher.ts#L93-L124)); executions/jobs are durable rows you can query — the async system's black box recorder.

## Side effects in risky places (review checklist)

1. **Inside transactions**: `afterCreateWithAssociations` listeners run within the write transaction ([repository.ts#L711-L721](../../packages/core/database/src/repository.ts#L711-L721)). Network I/O there = held locks + rollbacks on flake. When reviewing a plugin hook, first question: does it stay in-process and fast, or does it defer real work to the queue?
2. **In request handlers before response**: sync workflows run in-request by design ([Dispatcher.ts#L122-L124](../../packages/plugins/@nocobase/plugin-workflow/src/server/Dispatcher.ts#L122-L124)) — latency budget now includes the workflow. Legitimate (validation-style automations), but a product decision, not a default.
3. **At module load / plugin `load`**: anything effectful during boot phases runs on *every* boot and in tests ([plugin lifecycle](../../packages/core/server/src/plugin.ts#L119-L131)) — seeding belongs in `install`.

## Drills

1. Take [Flow 5's crash quiz](../01-codebase-cartography/05-key-flows.md#flow-5-async-work--collection-event--workflow-execution) if you skipped it.
2. Design the outbox variant for this dispatcher on paper: which table, which transaction, who ships, how consumers dedupe. Compare cost vs the existing sweep.
3. Find one workflow instruction plugin that calls external services (e.g. mailer) and answer: what happens on failure — retry, fail the execution, or silent log?

Interview angle: this file is the vocabulary bank for the async third of system design interviews — idempotency, at-least-once, outbox, backpressure, recovery. Rehearse via [08/04 step 5](../08-interview-prep/04-system-design-from-this-repo.md#step-5--automations-async).

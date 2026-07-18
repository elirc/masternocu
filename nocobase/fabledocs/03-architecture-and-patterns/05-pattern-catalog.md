# Pattern Catalog

Eighteen patterns this repo actually uses, as recognition training. For each: the problem, the shape, two real anchors where found, when it fails, and the interview question it answers. Goal: next time you open *any* repo, you spot these in minutes.

---

## Pattern 1: Toposorted middleware (declarative ordering)

Problem it solves: middleware order matters (auth before authz, bodyParser before anything reading the body), but hardcoding registration order couples every plugin to every other.
General shape: each middleware registers with `{ tag, before, after }`; a topological sort computes execution order.
Real example: [resourcer.ts#L323-L328](../../packages/core/resourcer/src/resourcer.ts#L323-L328) (`use` adds to a `Toposort`).
Second example: [application.ts#L1332-L1340](../../packages/core/server/src/application.ts#L1332-L1340) — `auth` before `default`, `validate-filter-params` before `auth`, `parseVariables` after `acl`.
Why this implementation works: plugins loaded in any order still produce a deterministic, correct chain.
Failure modes: cycles in before/after; two plugins claiming the same tag; "works locally" ordering bugs that only appear with a different plugin set enabled.
Use it when: an open plugin ecosystem contributes to one pipeline. Avoid when: order is fixed and known — a plain array is simpler.
Interview angle: "How does Express/Koa middleware ordering work, and how would you make it plugin-safe?"
Drill: find the toposort inside ACL itself ([acl.ts#L105-L112](../../packages/core/acl/src/acl.ts#L105-L112)) and list what registers into it.

## Pattern 2: Template method (auth strategies)

Problem: many sign-in mechanisms (password, SMS, OIDC) share one token-issuing flow.
Shape: base class owns the invariant sequence; subclasses override one hook.
Real example: [BaseAuth.signIn](../../packages/core/auth/src/base/auth.ts#L289-L309) calls `this.validate()`, which defaults to `null` at [L267-L269](../../packages/core/auth/src/base/auth.ts#L267-L269).
Second example: [BasicAuth.validate](../../packages/plugins/@nocobase/plugin-auth/src/server/basic-auth.ts#L28-L56) — the password implementation.
Failure modes: subclass forgets a contract detail (e.g., throwing instead of returning null); base class grows flags for subclass quirks.
Use when: the sequence is the invariant. Avoid when: variants differ in sequence, not just steps — then use strategy objects.
Interview angle: "Explain a design pattern you've seen used well" — this beats reciting GoF definitions.

## Pattern 3: Registry + strategy (pluggable behavior by name)

Problem: behavior selected at runtime by string key (authenticator type, workflow trigger type, field type).
Real example: [Plugin.ts#L291](../../packages/plugins/@nocobase/plugin-workflow/src/server/Plugin.ts#L291) — `this.triggers.register(type, new trigger(this))`.
Second example: [AuthManager](../../packages/core/server/src/application.ts#L1306-L1310) resolves the authenticator named by the `X-Authenticator` header.
Failure modes: unregistered key at runtime (no compile-time check); name collisions between plugins.
Interview angle: "How do you avoid a giant switch statement?" — and its senior follow-up: "What did you lose?" (static analyzability).

## Pattern 4: Repository over raw ORM

Problem: Sequelize allows anything anywhere — no consistent place for sanitization, transactions, or events.
Shape: one Repository class wraps the model; all product code goes through it.
Real example: [repository.ts#L679-L724](../../packages/core/database/src/repository.ts#L679-L724) — `create` bundles guard, transaction, associations, events.
Second example: relation repositories in [database/src/relation-repository](../../packages/core/database/src/relation-repository).
Failure modes: the invariant only holds if nobody calls `model.create` directly — grep for bypasses during review; repository APIs ossify into a second ORM.
Interview angle: "Repository pattern — why, and when is it overkill?" Mid answer: centralizes cross-cutting write concerns. Senior answer: it's an *enforcement point*; its value is exactly the set of invariants it guards.

## Pattern 5: Invariants as decorators

Problem: some rules can't be expressed in types — "every update must have a filter," "every write runs in a transaction."
Real example: [`@transaction()` on create](../../packages/core/database/src/repository.ts#L679) built at [L188-L190](../../packages/core/database/src/repository.ts#L188-L190).
Second example: [`@mustHaveFilter()` on update](../../packages/core/database/src/repository.ts#L752-L755) — refuses unscoped mass updates.
Failure modes: decorators hide control flow (a nested call may open a second transaction if `options.transaction` isn't threaded through); newcomers don't know the rule exists.
Interview angle: "How do you prevent a developer from accidentally updating every row?" — a runtime guard at the choke point, not code review hope.

## Pattern 6: Input sanitizer at the write boundary (mass-assignment guard)

Problem: clients post arbitrary JSON; models have privileged columns.
Real example: [UpdateGuard](../../packages/core/database/src/update-guard.ts#L23-L69) with white/black lists; applied in [repository.create L689-L695](../../packages/core/database/src/repository.ts#L689-L695).
Second example: action layer passes ACL-controlled `whitelist`/`blacklist` from params ([create.ts#L13-L17](../../packages/core/actions/src/actions/create.ts#L13-L17)).
Failure modes: lists drift from the schema; association values sneak in via nested keys (hence `associationKeysToBeUpdate`).
Interview angle: the Rails `attr_accessible` / mass-assignment story; know it even in JS interviews.

## Pattern 7: Lifecycle-hook plugin architecture

Problem: 100+ features must extend one app without editing the core.
Real example: [plugin.ts#L119-L131](../../packages/core/server/src/plugin.ts#L119-L131) — `afterAdd/beforeLoad/load/install/upgrade/afterEnable`.
Second example: any plugin, e.g. [plugin-auth server](../../packages/plugins/@nocobase/plugin-auth/src/server/plugin.ts).
Failure modes: work done in the wrong phase (seeding in `load`, table access in `beforeLoad`); implicit inter-plugin ordering.
Interview angle: "Design a plugin system" — hooks + registries (P3) + toposort (P1) is the full answer this repo demonstrates.

## Pattern 8: Async domain events on the ORM

Problem: features must react to data changes without the writer knowing about them.
Real example: [repository.ts#L711-L721](../../packages/core/database/src/repository.ts#L711-L721) — `emitAsync('<collection>.afterCreateWithAssociations')` inside the transaction.
Second example: workflow's [CollectionTrigger subscribing db.on](../../packages/plugins/@nocobase/plugin-workflow/src/server/triggers/CollectionTrigger.ts#L215-L239).
Failure modes: listeners doing network I/O inside the transaction; listener errors rolling back writes (sometimes desired, often surprising); hidden coupling — nothing in the caller shows the cascade.
Interview angle: "Events vs direct calls" — plus the transactional-listener trap, which most candidates miss.

## Pattern 9: Single-flight async loop

Problem: many concurrent triggers, but persistence must happen serially without overlapping runs.
Real example: [Dispatcher.saveEvent](../../packages/plugins/@nocobase/plugin-workflow/src/server/Dispatcher.ts#L136-L188) — `if (this.saving) return;` then one async loop drains `this.events`, re-arming itself in `finally`.
Second example: the parallel `executing` promise in the same file ([L249](../../packages/plugins/@nocobase/plugin-workflow/src/server/Dispatcher.ts#L249)).
Failure modes: forgetting the `finally` re-check leaves queued items stranded; unbounded in-memory queue under burst load.
Interview angle: a superb concrete answer to "JavaScript is single-threaded — so what concurrency bugs can you still have?"

## Pattern 10: Claim-based job processing (idempotent acquisition)

Problem: at-least-once queues deliver duplicates; two workers must not run the same execution.
Real example: [acquireExecution / acquireWithRetry](../../packages/plugins/@nocobase/plugin-workflow/src/server/Dispatcher.ts#L519-L586) — claim the row before processing.
Second example: startup recovery sweep ([Plugin.ts#L190-L191](../../packages/plugins/@nocobase/plugin-workflow/src/server/Plugin.ts#L190-L191)) re-dispatching queued executions.
Failure modes: claim without expiry = stuck jobs after a crash mid-processing; retry storms.
Interview angle: core system-design vocabulary — at-least-once, dedup, visibility timeout. See [08/04](../08-interview-prep/04-system-design-from-this-repo.md).

## Pattern 11: Metadata-driven UI (schema as data)

Problem: end users build UIs at runtime; you can't ship a compile step per user.
Real example: field definitions embed `uiSchema` ([users.ts#L35-L96](../../packages/plugins/@nocobase/plugin-users/src/server/collections/users.ts#L35-L96)); pages are stored schemas served by [uiSchemas actions](../../packages/plugins/@nocobase/plugin-ui-schema-storage/src/server/server.ts#L112) and interpreted by [RemoteSchemaComponent](../../packages/core/client/src/schema-component/core/RemoteSchemaComponent.tsx#L54).
Failure modes: no type safety across the boundary; schema migrations become data migrations; render-time failures replace compile-time errors.
Interview angle: "Build a form builder / CMS" system design — this is the canonical architecture.

## Pattern 12: Convention-based resource routing

Problem: thousands of user-defined collections can't each get hand-written routes.
Real example: `<resource>:<action>` URLs resolved in [resourcer middleware](../../packages/core/resourcer/src/resourcer.ts#L330); undefined collections auto-defined by [collectionToResourceMiddleware](../../packages/core/data-source-manager/src/data-source.ts#L134-L164).
Failure modes: every table is an endpoint by default — authorization becomes the *only* gate; contract discoverability suffers (mitigated by [plugin-api-doc](../../packages/plugins/@nocobase/plugin-api-doc)).
Interview angle: REST resource modeling; "convention over configuration" tradeoffs.

## Pattern 13: Response envelope middleware

Problem: consistent `{ data, meta }` shape without every handler remembering it.
Real example: [dataWrapping registered after cors](../../packages/core/server/src/helper.ts#L120-L122).
Failure modes: double-wrapping when a handler returns pre-wrapped data; streaming/file endpoints needing opt-outs.
Interview angle: API versioning/consistency questions.

## Pattern 14: Context decoration (capability injection into ctx)

Problem: downstream code needs per-request capabilities (permission checks, i18n) without importing globals.
Real example: ACL middleware sets `ctx.can` and `ctx.permission` ([acl.ts#L390-L403](../../packages/core/acl/src/acl.ts#L390-L403)).
Second example: `getBearerToken` helper attached in [helper.ts#L110](../../packages/core/server/src/helper.ts#L110).
Failure modes: ctx becomes an untyped grab-bag (TS can't track what's attached when); hidden temporal coupling — `ctx.can` exists only after ACL middleware ran.
Interview angle: dependency injection vs context objects; also explains Koa idioms vs Express.

## Pattern 15: Test double = real app + mock persistence

Problem: middleware/lifecycle bugs escape handler-level unit tests.
Real example: [MockServer extends Application](../../packages/core/test/src/server/mock-server.ts#L82); [createMockServer](../../packages/core/test/src/server/mock-server.ts#L344) boots install+start.
Failure modes: slow suites; cross-test DB interference (hence the "sequential server tests" team rule).
Interview angle: "What's your testing pyramid?" — argue fidelity vs speed with this concrete example.

## Pattern 16: Phased migrations (three buckets)

Problem: some migrations must run before app code loads, some after schema sync.
Real example: [plugin.ts#L169-L194](../../packages/core/server/src/plugin.ts#L169-L194) buckets `beforeLoad/afterSync/afterLoad`; orchestrated in [application.upgrade](../../packages/core/server/src/application.ts#L1082-L1096).
Failure modes: choosing the wrong bucket; assuming linear global ordering across plugins.
Interview angle: safe schema evolution — pair with the auto-sync-for-additive-changes policy.

## Pattern 17: Behavior-encapsulating field types

Problem: hashing, encryption, sequences are column-level concerns, not controller logic.
Real example: password verification via the field — [`field.verify(password, user.password)`](../../packages/plugins/@nocobase/plugin-auth/src/server/basic-auth.ts#L52-L53); the `password` field type is declared in [users.ts#L86-L97](../../packages/plugins/@nocobase/plugin-users/src/server/collections/users.ts#L86-L97) with `hidden: true`.
Second example: field type zoo in [database/src/fields](../../packages/core/database/src/fields).
Failure modes: `hidden: true` is the only thing keeping hashes out of API responses — serialization paths that bypass it leak secrets (review focus).
Interview angle: "Where would you put password hashing?" — the layered answer.

## Pattern 18: Enumeration-safe error responses

Problem: different errors for "user not found" vs "wrong password" let attackers enumerate accounts.
Real example: identical 401 message at [basic-auth.ts#L49 and #L55](../../packages/plugins/@nocobase/plugin-auth/src/server/basic-auth.ts#L49-L56).
Failure modes: a later "helpful" error message reintroduces the leak; timing differences still distinguish the paths (possible risk — **investigate** if constant-time comparison is used in `field.verify`).
Interview angle: classic security screening question; citing real code beats reciting OWASP.

---

**Drill for the whole catalog**: pick any other plugin (e.g. [plugin-file-manager](../../packages/plugins/@nocobase/plugin-file-manager)) and find three of these patterns in it within 30 minutes. Self-grade — Basic: found P3/P7 (they're everywhere). Solid: found a P8 listener and assessed its transaction behavior. Strong: found a place a pattern is *missing* and argued whether adding it is worth the churn.

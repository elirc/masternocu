# JS / TS / Node Deep-Dive Question Cards

Fifteen cards. Every one is anchored to code in this repo, so your answers come with evidence. Format per the card template; practice = say the answer aloud in ≤90 seconds, then trace the anchor.

---

## Q1: JavaScript is single-threaded — can you still get race conditions?

Round: JS/TS deep-dive
What it's really testing: event-loop model beyond the slogan.
Repo anchor: [Dispatcher.saveEvent](../../packages/plugins/@nocobase/plugin-workflow/src/server/Dispatcher.ts#L136-L188) — without the `if (this.saving) return;` single-flight guard, two awaits interleave and the same event array is drained twice.
Junior answer sounds like: "No, JS is single-threaded."
Mid-level adds: interleaving at `await` points causes logical races (check-then-act across an await); shows the single-flight guard as the fix.
Senior includes: the `finally` re-arm (events arriving during the drain), and when you'd reach for a proper queue/mutex library instead.
Likely follow-ups: "What about worker_threads?" "How would you test this?"
Practice drill: cover the file, re-implement `saveEvent`'s guard from memory, then diff.

## Q2: Explain the event loop phases and where microtasks fit.

Round: JS/TS deep-dive
Repo anchor: [Dispatcher.ts#L228 and #L297](../../packages/plugins/@nocobase/plugin-workflow/src/server/Dispatcher.ts#L228) — `await new Promise((resolve) => setImmediate(resolve))` deliberately yields to the **macrotask** check phase so I/O and timers can run between heavy workflow steps.
Junior: recites "call stack, queue."
Mid: distinguishes microtask (promise continuations) from macrotask (`setImmediate`, timers); explains why `await Promise.resolve()` would *not* free the loop the same way.
Senior: names starvation — a microtask-only loop never lets I/O in — and points to this exact production example of intentional yielding.
Follow-ups: `setImmediate` vs `setTimeout(0)` vs `process.nextTick`.
Drill: explain aloud why the dispatcher chose `setImmediate` here.

## Q3: How do promises interact with error handling? Show a real mistake pattern.

Round: JS/TS deep-dive
Repo anchor: [Dispatcher.saveEvent#L141-L187](../../packages/plugins/@nocobase/plugin-workflow/src/server/Dispatcher.ts#L141-L187) — a stored async IIFE (`this.saving = (async () => {...})()`); inner try/catch per event so one failure doesn't kill the drain loop; queue publish failure is caught and logged ([L166-L172](../../packages/plugins/@nocobase/plugin-workflow/src/server/Dispatcher.ts#L166-L172)).
Junior: "use try/catch with async/await."
Mid: unhandled rejections from fire-and-forget promises; catching at the right granularity (per-item vs whole loop).
Senior: swallowed-error tradeoff — logging and continuing is a *policy decision* about durability vs progress; also notes this repo's own style rule against `void someAsyncCall()` ([AGENTS.md](../../AGENTS.md)).
Drill: find what happens to an event whose `createExecution` throws ([L175-L177](../../packages/plugins/@nocobase/plugin-workflow/src/server/Dispatcher.ts#L175-L177)) — is it lost? Say the answer with the anchor.

## Q4: Serial vs parallel async — when is `await` in a loop correct?

Round: JS/TS deep-dive
Repo anchor: [repository.createMany#L732-L744](../../packages/core/database/src/repository.ts#L732-L744) — awaits `create` per record *inside one transaction*; parallelizing would interleave statements on one DB connection.
Junior: "always use Promise.all, loops are slow."
Mid: ordering and resource constraints (single connection/transaction) force serial; Promise.all for independent I/O.
Senior: names backpressure and partial-failure semantics of `Promise.all` vs `allSettled`, and transaction-connection affinity as the real constraint here.
Drill: find one legitimate `Promise.all` in the repo and defend it (search `Promise.all` under `packages/core`).

## Q5: What does `class Application extends Koa` buy, and what's the cost of extending a framework class?

Round: JS/TS deep-dive / architecture
Repo anchor: [application.ts#L222](../../packages/core/server/src/application.ts#L222).
Junior: "inheritance reuses code."
Mid: the app *is* a Koa app (middleware, context) plus managers (db, acl, pm) — composition inside inheritance; alternative is wrapping.
Senior: inheritance couples you to Koa's internals and upgrade cadence; here it also enables `MockServer extends Application` ([mock-server.ts#L82](../../packages/core/test/src/server/mock-server.ts#L82)) so tests get production fidelity — the payoff that justifies the coupling.
Drill: list two things that would break if Application wrapped Koa instead (hint: `app.use` tag options are a Koa `use` override).

## Q6: Explain closures with a production example.

Round: JS/TS deep-dive
Repo anchor: [acl.middleware#L369-L407](../../packages/core/acl/src/acl.ts#L369-L407) — `const acl = this;` captured by the returned middleware; every request closes over the ACL instance. Same shape in [dataWrapping and friends](../../packages/core/server/src/helper.ts#L69-L126) — middleware factories are closures over options.
Junior: textbook counter example.
Mid: factory-returns-function as the standard middleware idiom; captured config vs per-call state.
Senior: closure lifetime = memory lifetime (capturing a large object in a long-lived handler pins it); `this`-binding motivation for the `const acl = this` capture.
Drill: find one more middleware factory in the repo and name what it closes over.

## Q7: `unknown` vs `any`; how would you type Koa's ctx extensions?

Round: JS/TS deep-dive
Repo anchor: `ctx.can` / `ctx.permission` attached at runtime ([acl.ts#L390-L403](../../packages/core/acl/src/acl.ts#L390-L403)); the Application generic parameters `<StateT, ContextT>` at [application.ts#L222](../../packages/core/server/src/application.ts#L222) are the typed extension mechanism.
Junior: "any disables checking, unknown is safer."
Mid: unknown forces narrowing; declaration merging / generics to type ctx additions; cost of untyped context grab-bags.
Senior: temporal typing problem — `ctx.can` exists only after ACL middleware; types can claim it always exists, which lies; options: branded phases, assertion functions, or accepting runtime checks. Cites this repo's no-`any` team rule ([AGENTS.md](../../AGENTS.md)).
Drill: write (on paper) a `declare module` or generic that types `ctx.permission`.

## Q8: What do decorators actually do? When are they the right tool?

Round: JS/TS deep-dive
Repo anchor: [`@transaction()`](../../packages/core/database/src/repository.ts#L679) built by `transactionWrapperBuilder` ([L188-L190](../../packages/core/database/src/repository.ts#L188-L190)); [`@mustHaveFilter()`](../../packages/core/database/src/repository.ts#L752-L755).
Junior: "annotations like in Java."
Mid: a decorator is a higher-order function over the method descriptor; good for cross-cutting invariants (transactions, guards).
Senior: hidden control flow cost; the transaction decorator must cooperate with an explicitly passed `options.transaction` — show how nested repository calls thread it ([createMany passing transaction](../../packages/core/database/src/repository.ts#L739)).
Drill: sketch `transactionWrapperBuilder` from memory; check against source.

## Q9: How does JWT authentication work, and what can't a pure JWT do?

Round: JS/TS deep-dive / API
Repo anchor: [signNewToken](../../packages/core/auth/src/base/auth.ts#L271-L287) — JWT carries `userId`, `iat`, `jti`; the `jti` points to a server-side token record; [signOut blocks the token](../../packages/core/auth/src/base/auth.ts#L311-L320).
Junior: header.payload.signature.
Mid: stateless verification; expiry; refresh/renewal ([L208-L243](../../packages/core/auth/src/base/auth.ts#L208-L243)).
Senior: revocation requires state (jti blacklist) — "stateless" auth is a spectrum; session-expiration policy separate from token expiry ([L155](../../packages/core/auth/src/base/auth.ts#L155)).
Drill: 90-second aloud answer ending with the jti tradeoff.

## Q10: Module systems and monorepos — how does a workspace package resolve?

Round: JS/TS deep-dive / tooling
Repo anchor: root [package.json](../../package.json) workspaces `packages/*/*` and `packages/*/*/*`; a plugin imports `@nocobase/database` and yarn links it to `packages/core/database`.
Junior: "npm install gets packages."
Mid: workspace hoisting/symlinks, why one React copy matters (`resolutions` pins react/antd versions in root package.json).
Senior: version-skew failure modes (duplicate React = broken hooks), `resolutions` as the blunt instrument, publish boundaries vs import boundaries (the v1/v2 client one-way rule in [AGENTS.md](../../AGENTS.md) is an *architectural* constraint the module system can't enforce).
Drill: run `yarn why react` (__inferred__ command) and interpret it.

## Q11: EventEmitter patterns — what's the risk of `db.on(...)` for features?

Round: JS/TS deep-dive
Repo anchor: workflow subscribing to collection events ([CollectionTrigger.ts#L215-L239](../../packages/plugins/@nocobase/plugin-workflow/src/server/triggers/CollectionTrigger.ts#L215-L239)) and unsubscribing on disable ([L263](../../packages/plugins/@nocobase/plugin-workflow/src/server/triggers/CollectionTrigger.ts#L263)); note also the max-listeners comment in [gateway/index.ts#L684-L685](../../packages/core/server/src/gateway/index.ts#L684-L685).
Junior: "on registers a callback."
Mid: leak on missing `off`; async listeners and `emitAsync` semantics (awaited listeners can roll back the transaction they run in — [repository.ts#L711-L721](../../packages/core/database/src/repository.ts#L711-L721)).
Senior: events as an architectural boundary: no type-checked contract, invisible coupling, ordering unspecified — when to switch to an explicit interface.
Drill: trace what happens to a `db.on` listener when its plugin is disabled.

## Q12: How do you keep a secret column out of API responses in a dynamic-schema system?

Round: JS/TS deep-dive / security
Repo anchor: `password` field declared `hidden: true` ([users.ts#L86-L97](../../packages/plugins/@nocobase/plugin-users/src/server/collections/users.ts#L86-L97)); hashing/verification encapsulated in the field type used at [basic-auth.ts#L52-L53](../../packages/plugins/@nocobase/plugin-auth/src/server/basic-auth.ts#L52-L53).
Junior: "don't select it."
Mid: default-hidden at the model layer beats remembering `attributes: { exclude }` at every call site.
Senior: enumerate the bypass paths to audit (raw queries, custom serializers, export features, logs) — a hidden flag is one gate, not a guarantee.
Drill: grep for how `hidden` is enforced in the database package (start at `packages/core/database/src/fields`), timebox 20 minutes; write down where you'd add a test.

## Q13: Pagination — offset vs cursor vs estimated counts.

Round: JS/TS deep-dive / API
Repo anchor: [list.ts#L33-L79](../../packages/core/actions/src/actions/list.ts#L33-L79) — offset pagination with `findAndCount`, but above `SIMPLE_PAGINATION_LIMIT` it switches to `simplePaginate` using `getEstimatedRowCount` ([L51-L58](../../packages/core/actions/src/actions/list.ts#L51-L58)); there is also a [cursor-builder.ts](../../packages/core/database/src/cursor-builder.ts) in the database package.
Junior: LIMIT/OFFSET.
Mid: COUNT(*) cost on big tables; deep-offset degradation; cursor pagination for stable ordering.
Senior: the estimated-count trick (planner statistics) as a pragmatic middle path, and that it silently changes the UI contract (no exact total) — a product decision hidden in a backend optimization.
Drill: answer "how would you paginate 10M rows?" citing this exact fallback.

## Q14: What is mass assignment and how do you prevent it in Node?

Round: JS/TS deep-dive / security
Repo anchor: [UpdateGuard.sanitize](../../packages/core/database/src/update-guard.ts#L112) applied in every repository write ([repository.ts#L689-L695](../../packages/core/database/src/repository.ts#L689-L695)); ACL supplies whitelist/blacklist via action params ([create.ts#L13-L17](../../packages/core/actions/src/actions/create.ts#L13-L17)).
Junior: "validate the body."
Mid: allow-lists at the write boundary; association-key traps (nested `values.role.id`).
Senior: enforcement-point argument — the guard works because Repository is the only sanctioned write path; a single `model.update` call elsewhere is a hole; that's a *review checklist item*, not a solved problem.
Drill: write the 3-line fake exploit payload that a missing guard would allow (label it fake), then say which line of UpdateGuard stops it.

## Q15: Node process roles — how do you run the same codebase as web server and worker?

Round: JS/TS deep-dive / ops
Repo anchor: [.env.example](../../.env.example) `CLUSTER_MODE` and the server running-mode setting (master serves HTTP only, workers process jobs); workflow honors it via `serving()` gating queue consumption ([Plugin.ts#L451-L452](../../packages/plugins/@nocobase/plugin-workflow/src/server/Plugin.ts#L451-L452)).
Junior: "pm2 -i max."
Mid: web/worker split, why CPU-bound job processing starves request latency in a shared process.
Senior: mode-aware code paths (the same Dispatcher chooses local pending list vs queue publish — [Dispatcher.ts#L158-L173](../../packages/plugins/@nocobase/plugin-workflow/src/server/Dispatcher.ts#L158-L173)), sticky concerns (cron singletons, in-memory caches) when scaling out.
Drill: explain which flows in [key flows](../01-codebase-cartography/05-key-flows.md) run in which process role.

---

**Scoring across all cards**: record yourself on three random cards. Basic — correct definition. Solid — definition + this repo's example + one failure mode. Strong — you volunteered the tradeoff and the alternative before being asked, under 90 seconds each.

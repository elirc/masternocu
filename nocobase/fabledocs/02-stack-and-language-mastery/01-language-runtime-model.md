# Language & Runtime Model (Node)

## Event loop, for people who ship servers

Mental model: one call stack; completed async work queues callbacks; **microtasks** (promise continuations) drain completely between tasks; **macrotasks** (timers, I/O, `setImmediate`) each get a turn. Consequence one: nothing runs concurrently with your synchronous code. Consequence two: any `await` is a yield point where *other requests run and shared state can change under you*.

Where this repo uses it well:
- Deliberate loop-yielding: `await new Promise((resolve) => setImmediate(resolve))` between heavy workflow steps ([Dispatcher.ts#L228](../../packages/plugins/@nocobase/plugin-workflow/src/server/Dispatcher.ts#L228)) — lets I/O breathe during long executions. `setImmediate`, not `Promise.resolve()`, because a microtask would *not* let I/O in.
- Check-then-act guarded across awaits: the single-flight `saving` promise ([Dispatcher.ts#L136-L141](../../packages/plugins/@nocobase/plugin-workflow/src/server/Dispatcher.ts#L136-L188)). Without it, two triggers interleave and drain the same queue twice.

Sharp edges checklist:
- [ ] Any `if (!this.x) { this.x = await ... }` — races with itself across requests.
- [ ] Fire-and-forget promises — this repo bans `void someAsyncCall()` style ([AGENTS.md](../../AGENTS.md)); unhandled rejections crash modern Node.
- [ ] CPU-bound work (large JSON, crypto) blocks *every* request — hence worker-mode instances for workflow processing ([.env.example](../../.env.example) running modes).

## Serial vs parallel

Serial when order or a shared resource demands it: `createMany` awaits each insert on one transaction/connection ([repository.ts#L732-L744](../../packages/core/database/src/repository.ts#L732-L744)). Parallel (`Promise.all`) only for independent I/O — and know that `all` rejects fast while the losers keep running.

## Errors

Async errors follow the promise chain, not the call stack. The repo's idioms: per-item try/catch inside a drain loop so one bad event doesn't kill the pump ([Dispatcher.ts#L155-L177](../../packages/plugins/@nocobase/plugin-workflow/src/server/Dispatcher.ts#L155-L177)); `ctx.throw(status, message, extras)` for request-scoped failures ([basic-auth.ts#L37-L55](../../packages/plugins/@nocobase/plugin-auth/src/server/basic-auth.ts#L28-L56)) — Koa converts these to HTTP responses in a top-level handler rather than every action try/catching.

Transferable rule: decide *per layer* whether an error is (a) request-fatal → throw, (b) item-fatal in a batch → catch/log/continue, (c) system-fatal → crash and let the supervisor restart. Being able to name which is which in your own code is a mid-level marker.

## Drills

1. Re-do [annotation drill 4](../04-code-reading-gym/01-annotation-drills.md) (saveEvent) and explain each `await` as a yield point: what can change underneath it?
2. Find `emitAsync` in [database/src](../../packages/core/database/src) and answer: are listeners serial or parallel? What does that mean for a slow listener inside a transaction ([repository.ts#L711-L721](../../packages/core/database/src/repository.ts#L711-L721))?
3. Predict-then-verify: in Node, `setImmediate` vs `setTimeout(fn, 0)` ordering — write a 5-line script and run it.

## Interview angle

- "Can single-threaded JS race?" → [Q1](../08-interview-prep/01-js-ts-node-deep-dive.md#q1-javascript-is-single-threaded--can-you-still-get-race-conditions)
- "Event loop phases / microtasks" → [Q2](../08-interview-prep/01-js-ts-node-deep-dive.md#q2-explain-the-event-loop-phases-and-where-microtasks-fit)
- "Promise error handling mistakes" → [Q3](../08-interview-prep/01-js-ts-node-deep-dive.md#q3-how-do-promises-interact-with-error-handling-show-a-real-mistake-pattern)
- "When is await-in-a-loop correct?" → [Q4](../08-interview-prep/01-js-ts-node-deep-dive.md#q4-serial-vs-parallel-async--when-is-await-in-a-loop-correct)

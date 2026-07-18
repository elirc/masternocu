# Good First Tickets

Sixteen junior-sized tickets, spread across subsystems. None require design approval; all follow an existing pattern. **Before starting any of them, re-verify the cited behavior against the current code** — these were written against `main@283c0a96c2`. Tickets adding tests are deliberately over-represented: test contributions have the smallest blast radius and the highest maintainer-acceptance rate, and every one teaches you a subsystem.

Common ground rules: run `yarn eslint --fix` on touched files; commit as `test(scope): ...` / `docs: ...` per [AGENTS.md](../../AGENTS.md); server tests run sequentially.

---

## Ticket 1: Test the estimated-count pagination fallback
Difficulty: Easy — Estimated time: 3–4 h
Skills practiced: mock server, seeding, reading action code.
Story: As a maintainer, I want the `simplePaginate` switch covered so the threshold behavior can't silently regress.
Why good: [list.ts#L51-L58](../../packages/core/actions/src/actions/list.ts#L51-L58) has branchy behavior (estimated row count, `loadedFromCollectionManager`) that's easy to break.
Acceptance criteria: test proves list responses with/without `simplePaginate`; meta shape asserted.
Read first: [list.ts#L20-L107](../../packages/core/actions/src/actions/list.ts#L20-L107); existing tests in `packages/core/actions/src/__tests__`.
Files likely touched: `packages/core/actions/src/__tests__/list-action.test.ts` (extend).
Plan: 1) read how existing list tests seed collections; 2) stub/force `getEstimatedRowCount`; 3) assert both branches.
What could go wrong: the estimate comes from DB planner stats — stub it rather than inserting 100k rows.
Review questions: does the test survive on both SQLite and Postgres CI matrices?
Interview story potential: "I found an untested pagination fallback and locked in its contract" — great for the testing round.

## Ticket 2: Regression test for `@mustHaveFilter()` on update
Difficulty: Easy — 2 h
Skills: repository API, error assertions.
Story: As a maintainer, I want a test proving `repository.update({})` without filter/filterByTk throws, so the table-wide-update guard is pinned.
Why good: the guard ([repository.ts#L752-L755](../../packages/core/database/src/repository.ts#L752-L755)) protects against catastrophic writes; a test documents the invariant. Check first whether one already exists (`grep -r mustHaveFilter packages/core/database/src/__tests__`) — if yes, extend it to `destroy`.
Acceptance: update/destroy without filter rejects; with `filterByTk` succeeds.
Interview story potential: "invariants encoded as decorators, and how I pinned one with a test."

## Ticket 3: Test enumeration-safe sign-in errors
Difficulty: Easy — 2–3 h
Story: As a security-minded maintainer, I want a test asserting that "unknown user" and "wrong password" return the same message and status.
Why good: the property is deliberate ([basic-auth.ts#L49-L56](../../packages/plugins/@nocobase/plugin-auth/src/server/basic-auth.ts#L49-L56)) but nothing stops a helpful refactor from splitting the messages.
Read first: [token-controller.test.ts](../../packages/plugins/@nocobase/plugin-auth/src/server/__tests__/token-controller.test.ts) for harness idioms.
Files: `packages/plugins/@nocobase/plugin-auth/src/server/__tests__/` new or extended spec.
What could go wrong: i18n — assert on status + code, and message equality between the two cases rather than exact English text.
Interview story potential: user-enumeration defense, with a test.

## Ticket 4: Test `firstOrCreate` / `updateOrCreate` filterKeys semantics
Difficulty: Easy–Medium — 3 h
Why good: [repository.ts#L637-L666](../../packages/core/database/src/repository.ts#L637-L666) builds filters from `filterKeys` including nested keys; concurrency and nested-key cases are subtle and worth pinning.
Acceptance: creates when absent; updates when present; nested filter key (e.g. `association.field`) case covered or documented as unsupported.
Interview story potential: idempotent upserts — pairs with the idempotency vocabulary.

## Ticket 5: Type the resourcer's `middlewareHandlers` map
Difficulty: Easy — 1–2 h
Story: As a contributor, I want `protected middlewareHandlers = new Map<string, any>` ([resourcer.ts#L173](../../packages/core/resourcer/src/resourcer.ts#L173)) narrowed to its real handler type, honoring the repo's no-`any` rule ([AGENTS.md](../../AGENTS.md)).
Why good: tiny surface, mechanical, teaches you the HandlerType/Toposort types.
What could go wrong: the map may hold heterogeneous values — if so, use a union, not `any`; if truly dynamic, `unknown` + narrowing.
Rejection risk: churn-only PRs get declined; bundle with a genuine readability win and keep the diff minimal.
Interview story potential: "tightened types in a core package without behavior change."

## Ticket 6: Document the three migration buckets
Difficulty: Easy — 2 h
Story: As a plugin author, I want `loadMigrations`' `beforeLoad/afterSync/afterLoad` buckets ([plugin.ts#L169-L194](../../packages/core/server/src/plugin.ts#L169-L194)) explained with one example each, so I stop putting backfills in the wrong phase.
Files: JSDoc on `loadMigrations` and/or plugin dev docs page under `docs/`.
Rejection risk: docs that restate code; instead document *choosing* a bucket (decision table).
Interview story potential: schema-evolution phases — feeds the migration interview question.

## Ticket 7: Test ACL nested-resource name resolution
Difficulty: Medium — 4 h
Why good: [acl.ts#L379-L388](../../packages/core/acl/src/acl.ts#L379-L388) resolves `posts.comments` to `comments` (and via `getCurrentRepository().targetCollection`); this is precisely where association-permission bugs would live.
Acceptance: a role allowed on parent but not child (and inverse) behaves as the code intends, asserted through a full mock-server request.
What could go wrong: you may discover surprising-but-intended behavior — document, don't "fix," and ask in the PR.
Interview story potential: authorization on nested resources — a favorite security interview probe.

## Ticket 8: Test session-expiration vs token-expiration separation
Difficulty: Medium — 4 h
Why good: [auth.ts#L155](../../packages/core/auth/src/base/auth.ts#L109-L155) expires sessions on `signInTime` age independently of JWT `exp`; time-based logic begs for fake timers.
Read first: how existing auth tests manipulate token policy config.
What could go wrong: real-time waits — use fake timers or config with tiny windows.
Interview story potential: "testing time-dependent auth logic" for the testing round.

## Ticket 9: Test dispatcher `eventKey` dedup
Difficulty: Medium — 4 h
Why good: [Dispatcher.ts#L108-L116](../../packages/plugins/@nocobase/plugin-workflow/src/server/Dispatcher.ts#L108-L116) drops duplicate events by `eventKey`; the guard only compares when both keys exist — pin that contract.
Acceptance: same eventKey twice → one execution; missing keys → both run.
Interview story potential: idempotency keys in an event system.

## Ticket 10: Test `validateUsername` boundaries
Difficulty: Easy — 1–2 h
Why good: [auth.ts#L69](../../packages/core/auth/src/base/auth.ts#L69) guards sign-up input; cheap, pure-function test.
Acceptance: valid/invalid unicode, length edges, empty.
Interview story potential: minor, but a clean first-PR story.

## Ticket 11: Improve `plugin-hello` as a learning artifact
Difficulty: Easy — 3 h
Story: As a newcomer, I want [plugin-hello](../../packages/plugins/@nocobase/plugin-hello) to demonstrate one collection + one custom action + one test, commented with lifecycle stages.
Rejection risk: maintainers may prefer the sample minimal — propose in an issue first (good practice in [maintainer communication](../07-career-and-collaboration/03-maintainer-communication.md)).
Interview story potential: "I improved the onboarding sample" — collaboration signal.

## Ticket 12: Test UpdateGuard nested association whitelist
Difficulty: Medium — 3–4 h
Why good: [update-guard.ts#L112-L133](../../packages/core/database/src/update-guard.ts#L112-L133) handles `association.field` whitelist keys — the exact place a field-permission bypass would hide.
Acceptance: whitelist `['title', 'author.name']` keeps `author.name`, strips `author.role`.
Interview story potential: mass-assignment defense in depth.

## Ticket 13: Assert `hidden: true` fields stay out of list/get responses
Difficulty: Medium — 4 h
Why good: `password`/`resetToken` are protected by field config ([users.ts#L86-L111](../../packages/plugins/@nocobase/plugin-users/src/server/collections/users.ts#L86-L111)); an end-to-end assertion (create user → `users:get` → no password key) guards every serialization path at once.
What could go wrong: check whether such a test already exists in plugin-users `__tests__` first.
Interview story potential: secret-leak prevention test — security round gold.

## Ticket 14: Test the auth-before-ACL ordering
Difficulty: Medium — 4 h
Why good: the whole security model rests on toposort tags ([application.ts#L1332](../../packages/core/server/src/application.ts#L1332), [data-source.ts#L80-L82](../../packages/core/data-source-manager/src/data-source.ts#L80-L82)). A test that asserts an unauthenticated request never reaches ACL-guarded handlers pins the ordering.
Acceptance: request without token → 401 from auth layer (not 403 from ACL); with token but no permission → 403.
Interview story potential: "middleware ordering as a security invariant, and how I tested it."

## Ticket 15: Clarify the `.env.example` running-mode comment
Difficulty: Easy — 1 h
Story: As an operator, I want the server running-mode / `CLUSTER_MODE` section of [.env.example](../../.env.example) to state which features need which mode (workflow workers, cron), with one sentence each.
Rejection risk: guessing — verify each claim in code (e.g. `serving()` gating at [Plugin.ts#L451-L452](../../packages/plugins/@nocobase/plugin-workflow/src/server/Plugin.ts#L451-L452)) and cite PRs in your description.
Interview story potential: ops-awareness signal.

## Ticket 16: Add a trace-level log for dropped workflow events
Difficulty: Easy — 2 h
Story: As an operator, I want every early-return in [Dispatcher.trigger](../../packages/plugins/@nocobase/plugin-workflow/src/server/Dispatcher.ts#L93-L124) to be observable. Most paths already `logger.warn`; verify each guard logs enough to answer "why didn't my workflow run?" and add the missing context (workflow id, eventKey) where absent.
What could go wrong: log-spam in hot paths — match existing levels; smallest possible diff.
Interview story potential: observability instinct — "how would you know it broke?"

---

**Choosing your first one**: 2, 3, or 10 for a first PR (pure test, one file); 7 or 14 once you've traced the flows. For each ticket, write the design-note comment *in the PR description*: what invariant you're pinning, why the blast radius is small, which existing test file you imitated. That habit is the [PR discipline](../07-career-and-collaboration/02-writing-prs-and-rfcs.md) reviewers reward.

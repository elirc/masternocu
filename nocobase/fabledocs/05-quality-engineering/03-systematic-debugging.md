# Systematic Debugging

The method, then five repo-specific scenarios to rehearse it on. The method is what interviewers grade in debugging rounds; the scenarios make it muscle memory.

## The method

1. **Reproduce** — a failing request/test you can run in under a minute. If reproduction takes 10 steps, script it first.
2. **Narrow** — binary-search the pipeline. In this repo the pipeline is explicit ([Flow 1](../01-codebase-cartography/05-key-flows.md#flow-1-http-request-lifecycle--get-apiuserslist)), so "which half?" means "before or after ACL?" / "action or repository?".
3. **Hypothesize** — one falsifiable sentence: "the filter param is dropped before reaching the repository."
4. **Test cheaply** — log/breakpoint at the boundary between halves, not at the symptom.
5. **Fix the root cause** — not the symptom; if the bug is a violated invariant, restate the invariant in the fix.
6. **Add regression coverage** — via [createMockServer](../../packages/core/test/src/server/mock-server.ts#L344); the test *is* the proof you understood the bug.

Actual tools here: request logs (every request logged with reqId — [helper.ts#L70-L80](../../packages/core/server/src/helper.ts#L70-L80)); SQL logging built into `createDatabase` ([application.ts#L1383-L1399](../../packages/core/server/src/application.ts#L1383-L1399), truncates INSERTs at 2000 chars); workflow's per-workflow loggers ([Plugin.ts#L258](../../packages/plugins/@nocobase/plugin-workflow/src/server/Plugin.ts#L258)); Node `--inspect` on `yarn dev-server`; browser devtools network tab for the `{ data, meta }` envelopes; Playwright traces for e2e.

---

## Scenario 1: "My new field saves but never comes back in the API response"

Reproduction: add a field via collection manager, POST a record with it, GET it back — field missing.
First question: is the value **in the database** or not? (Splits write path from read path.)
Narrowing path:
1. Check the row via SQL logging or a DB client. Absent → write path.
2. Write path: was it stripped by [UpdateGuard.sanitize](../../packages/core/database/src/update-guard.ts#L112)? Log `guard.sanitize` in/out at [repository.ts#L689-L695](../../packages/core/database/src/repository.ts#L689-L695). A whitelist from ACL field permissions is the usual culprit.
3. Present in DB but absent in response → read path: `fields`/`appends` params ([list.ts#L20](../../packages/core/actions/src/actions/list.ts#L20)) or the field is `hidden` ([users.ts#L86-L97](../../packages/plugins/@nocobase/plugin-users/src/server/collections/users.ts#L86-L97) shows the pattern).
Useful probes: SQL log for the INSERT column list; `ctx.action.params` log.
Likely root causes: ACL field whitelist; hidden flag; field defined on the wrong data source.
Regression test: create → get asserting the field round-trips under the role in question.
Senior lesson: in layered systems, "data disappears" almost always means *a guard did its job with the wrong configuration* — find the guard before blaming the ORM.
Interview version: narrate step "is it in the DB?" first — interviewers score the *split*, not the answer.

## Scenario 2: "Workflow doesn't fire when a record is created"

Reproduction: enable a collection-event workflow, create a matching record, no execution row appears.
First question: was the event **dropped before persistence** or did the execution fail after?
Narrowing path:
1. Check `executions` table. Row exists → processing problem; jump to 4.
2. No row → trigger path: the guards in [Dispatcher.trigger#L93-L124](../../packages/plugins/@nocobase/plugin-workflow/src/server/Dispatcher.ts#L93-L124) — app not ready, workflow disabled, duplicate `eventKey`, null context. Each logs a warning: read the workflow logger output ([getLogger](../../packages/plugins/@nocobase/plugin-workflow/src/server/Plugin.ts#L258)).
3. Still nothing → is the listener even attached? [CollectionTrigger.on](../../packages/plugins/@nocobase/plugin-workflow/src/server/triggers/CollectionTrigger.ts#L215-L239) requires the collection to exist in that db at subscription time (L227 guard).
4. Row exists but stuck `queued` → is any instance consuming? `serving()` gating at [Plugin.ts#L451-L452](../../packages/plugins/@nocobase/plugin-workflow/src/server/Plugin.ts#L451-L452); check running-mode env.
Likely root causes: workflow disabled/not deployed; wrong collection/data source; instance not in worker mode.
Regression test: trigger-level test asserting execution row creation for the event shape.
Senior lesson: async systems need a *definite* list of drop points; you just enumerated all of them from code, which is exactly what the warn-logs encode.
Interview version: "I'd check the durable state first — execution rows — because it splits producer from consumer" is a senior-sounding first sentence.

## Scenario 3: "User can still access data after their role was revoked"

Reproduction: revoke role, user's existing session still reads a restricted collection.
First question: is this a **caching** problem or an **authorization logic** problem?
Narrowing path:
1. Fresh sign-in with the revoked account: blocked? Then stale state, not logic.
2. Stale where: JWT is valid until expiry by design — check what the auth middleware recomputes per request vs what it trusts from the token ([checkToken region, auth.ts#L109-L155](../../packages/core/auth/src/base/auth.ts#L109-L155)).
3. Role caching: `signOut` emits `cache:del:roles` ([auth.ts#L317](../../packages/core/auth/src/base/auth.ts#L311-L320)) — does role *revocation* emit the same invalidation? Find the emitter of that event and its listeners (grep `cache:del:roles`).
4. Client's `X-Role` header ([APIClient.ts#L90](../../packages/core/sdk/src/APIClient.ts#L90-L96)) selects among the user's roles — confirm the server validates the header against actual roles rather than trusting it.
Likely root causes: role cache not invalidated on revocation; long token expiry as accepted risk.
Regression test: revoke → immediate request → 403, through the full middleware chain.
Senior lesson: every cache is a consistency decision someone made; your job is to find *where the invalidation event should originate* and whether it does.
Interview version: this doubles as the "how would you design permission caching?" question — answer with the invalidation event you traced.

## Scenario 4: "List endpoint is slow on one big collection"

Reproduction: `users:list`-style request takes seconds on a 5M-row collection.
First question: is time going to the **COUNT**, the **data query**, or **eager loading**?
Narrowing path:
1. SQL log ([application.ts#L1383-L1399](../../packages/core/server/src/application.ts#L1383-L1399)) shows each statement with `executeTime` — read it before touching code.
2. COUNT dominates → check whether the simplePaginate fallback engaged ([list.ts#L51-L58](../../packages/core/actions/src/actions/list.ts#L51-L58)); it only applies under specific conditions (`loadedFromCollectionManager`).
3. Data query dominates → missing index for the filter/sort columns (user-defined collections mean user-defined un-indexed filters — a product-level hazard).
4. Many small queries → association loading; see the [EagerLoadingTree](../../packages/core/database/src/eager-loading) usage at [repository.ts#L548-L580](../../packages/core/database/src/repository.ts#L548-L580) — appends pulling wide relations.
Regression: not a unit test — record the query plan; add an index via collection config; keep a perf note in the PR.
Senior lesson: measure at the SQL layer first; ORM-level guessing wastes hours. "Which statement is slow" converts an opinion fight into a fact.
Interview version: the narration "log shows COUNT(*) at 1800ms of the 2000ms budget" is exactly the measure-first evidence interviewers want.

## Scenario 5: "Login works in Postman but the web app gets 401 after a while"

Reproduction: SPA session dies after N minutes despite activity.
First question: which check is rejecting — JWT expiry, session expiration, or blacklist?
Narrowing path:
1. Decode the failing request's JWT (`exp`, `iat`, `jti`, `signInTime` claims — [signNewToken, auth.ts#L271-L287](../../packages/core/auth/src/base/auth.ts#L271-L287)).
2. Map the 401's error `code` to the branch in the token check region ([auth.ts#L109-L155](../../packages/core/auth/src/base/auth.ts#L109-L155)) — expired vs session-expired (L155) vs blacklisted are distinct statuses.
3. If expiry: is the client's renewal path running? Token renewal happens server-side around [auth.ts#L208-L243](../../packages/core/auth/src/base/auth.ts#L208-L243); check whether the SPA stores the renewed token (interceptors in [APIClient.ts#L151](../../packages/core/sdk/src/APIClient.ts#L151-L152)).
4. Postman "works" because each manual send is within expiry — the difference is renewal handling, not the endpoint.
Likely root causes: renewed token dropped by a custom client; `sessionExpirationTime` policy shorter than expected.
Regression test: fake-timer test crossing each threshold, asserting the distinct error codes.
Senior lesson: "works in Postman" = the *sequence* differs, not the request. Reproduce the sequence.
Interview version: strong candidates enumerate the three distinct rejection reasons before opening any file — from having read this auth model once.

---

**Rehearsal protocol**: for two of the five, actually perform the narrowing on a running dev instance (or against the test suite). Timed interview simulations of scenarios 2 and 5 live in [08-interview-prep/05](../08-interview-prep/05-debugging-and-code-review-rounds.md).

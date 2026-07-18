# Writing Tests Here

Seven recipes using the repo's actual helpers. The reference specimen for harness idioms is [token-controller.test.ts](../../packages/plugins/@nocobase/plugin-auth/src/server/__tests__/token-controller.test.ts#L54-L126): `createMockServer({ plugins: [...] })` in `beforeEach`, `db.getRepository(...)` for seeding, `await app.destroy()` in `afterEach`, config-shrinking instead of long sleeps (it sets `tokenExpirationTime: '1s'` rather than waiting a day — L115-L126).

Run any recipe: `yarn test <path-to-file>` (__inferred__); server tests sequential.

## Recipe 1 — Happy-path CRUD through the full pipeline

```ts
// Illustrative fake code: not from this repo (composite of real idioms from token-controller.test.ts and mock-server.ts)
import { createMockServer, MockServer } from '@nocobase/test';

let app: MockServer;
beforeEach(async () => {
  app = await createMockServer({ plugins: ['field-sort', 'users', 'auth', 'acl', 'data-source-main'] });
});
afterEach(async () => { await app.destroy(); });

it('creates and lists', async () => {
  const agent = await app.agent().loginUsingId(1);      // authenticated supertest agent
  const res = await agent.resource('posts').create({ values: { title: 't' } });
  expect(res.status).toBe(200);
  const list = await agent.resource('posts').list({});
  expect(list.body.data.length).toBe(1);                // note the { data, meta } envelope
});
```
Verify the exact agent helpers against [mock-server.ts](../../packages/core/test/src/server/mock-server.ts#L82-L370) before writing — `agent()`/resource-style calls appear throughout existing plugin tests; imitate a neighboring test file in the same plugin first.

## Recipe 2 — Validation failure

Seed nothing; POST values violating a field validator (e.g. bad email per the users collection's `x-validator: 'email'`, [users.ts#L62-L73](../../packages/plugins/@nocobase/plugin-users/src/server/collections/users.ts#L62-L73)); assert 400-class status and that **no row was written** (the transaction rolled back — [Flow 4](../01-codebase-cartography/05-key-flows.md#flow-4-persistence-write--repositorycreate)). The second assertion is the one juniors forget and the one that catches real bugs.

## Recipe 3 — Permission failure (403, not 401)

Boot with `acl`; create a role with no grant on the collection; login as that user; expect 403 with the request never reaching the action (assert no side effect). Then the twin test: no token at all → 401. Pinning the 401/403 split pins the auth-before-ACL ordering ([ticket 14](../06-contribution-practice/01-good-first-tickets.md#ticket-14-test-the-auth-before-acl-ordering)).

## Recipe 4 — Row-scope rejection (the IDOR test)

Two users, role scoped to `createdById: {{ currentUser }}`-style filter; user A creates a row; user B lists (expect: absent) and gets by id (expect: 403/404 — determine which this repo returns and **assert the specific one**, documenting the contract). This is the single highest-value security test pattern in multi-user systems.

## Recipe 5 — Async side effect (workflow)

Boot with `workflow` (+ trigger plugins); create an enabled workflow bound to a collection event; write a row; then **poll the durable state** — the executions repository — until status changes (bounded retries, no bare sleeps; the plugin's own tests under [plugin-workflow \_\_tests\_\_](../../packages/plugins/@nocobase/plugin-workflow/src/server/__tests__) show the idiom, imitate them). Assert execution count = 1 (dedup) and job rows exist.

## Recipe 6 — Cache invalidation (roles)

Reproduce [debugging scenario 3](03-systematic-debugging.md#scenario-3-user-can-still-access-data-after-their-role-was-revoked) as a test: user acts (warms role cache) → revoke role → user acts again → expect 403. If it fails, you've found the invalidation gap; if it passes, you've pinned the invalidation event — either result is valuable. Note the specimen file's Redis-vs-memory cache branching ([token-controller.test.ts#L62-L78](../../packages/plugins/@nocobase/plugin-auth/src/server/__tests__/token-controller.test.ts#L61-L78)) — cache tests should pass under both stores.

## Recipe 7 — Migration behavior

Boot a server on the *pre*-migration state (seed old-shaped data), run the migration (`app.db.createMigrator` pattern — see [application.ts#L809-L833](../../packages/core/server/src/application.ts#L809-L833) and existing migration tests, e.g. under plugin `__tests__/migrations`), assert transformed data **and** rerun the migration to assert idempotency. The rerun is the senior half of the test.

## Universal rules

Own your data (create what you assert on), never assert on auto-ids, shrink time via config not sleeps (specimen file does both — L115-L126 uses config shrink + a short sleep; prefer fake timers where possible), and when your test needs three unrelated plugins, ask whether it's really one test.

Interview angle: "Write a test for X" rounds reward narrating the *choice of layer* first ("this is an ACL-composition behavior, so integration through the real middleware chain") — recipe-picking aloud is the skill.

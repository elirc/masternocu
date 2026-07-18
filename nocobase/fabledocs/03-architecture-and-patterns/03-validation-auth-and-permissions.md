# Validation, Auth & Permissions

The complete map of "who may do what, and is the input sane," layer by layer. Interviewers probe exactly this: *where* does each check live and *why there*.

## The gauntlet, in order

| # | Check | Layer | Anchor |
| --- | --- | --- | --- |
| 1 | Filter param sanity (`validateFilterParams`, runs even **before** auth) | Koa/data-source mw | [application.ts#L1333](../../packages/core/server/src/application.ts#L1333) |
| 2 | Authentication: bearer token → user; renewal; blacklist; session expiry | auth middleware | [auth.ts#L109-L155](../../packages/core/auth/src/base/auth.ts#L109-L155), wired [application.ts#L1332](../../packages/core/server/src/application.ts#L1332) |
| 3 | Authorization: role × resource × action → allow/deny + scoping params | ACL middleware (`after: ['auth']`) | [acl.ts#L369-L407](../../packages/core/acl/src/acl.ts#L369-L407), registration [data-source.ts#L80-L82](../../packages/core/data-source-manager/src/data-source.ts#L80-L82) |
| 4 | Row scoping: ACL merges filter conditions into query params | ACL → action params | [acl.ts#L412+](../../packages/core/acl/src/acl.ts#L412) |
| 5 | Field-level write control: whitelist/blacklist → UpdateGuard | action → repository | [create.ts#L13-L17](../../packages/core/actions/src/actions/create.ts#L13-L17) → [repository.ts#L689-L695](../../packages/core/database/src/repository.ts#L689-L695) |
| 6 | Input validation: field validators (`x-validator`), model validate | model layer | [users.ts#L57-L95](../../packages/plugins/@nocobase/plugin-users/src/server/collections/users.ts#L57-L95), [repository.ts#L696](../../packages/core/database/src/repository.ts#L696) |
| 7 | Output control: `hidden` fields never serialize | field/model | [users.ts#L86-L111](../../packages/plugins/@nocobase/plugin-users/src/server/collections/users.ts#L86-L111) |

**AuthN vs AuthZ in one breath**: step 2 answers "who are you" and produces `ctx.state.currentUser/currentRole`; step 3 answers "may you" and produces `ctx.permission.can`. They are different middlewares, different packages, different failure codes (401 vs 403), deliberately ordered by toposort tags. Being crisp about this distinction is table stakes in interviews.

## Authentication specifics worth knowing

- Multi-strategy: `X-Authenticator` header selects among configured authenticators ([application.ts#L1306-L1310](../../packages/core/server/src/application.ts#L1306-L1310)); all strategies funnel through `BaseAuth.signIn`'s template ([auth.ts#L289-L309](../../packages/core/auth/src/base/auth.ts#L289-L309)).
- Tokens: JWT + server-side `jti` record; three independent kill switches — JWT `exp`, session age (`signInTime`, [L155](../../packages/core/auth/src/base/auth.ts#L155)), blacklist ([token-blacklist.ts](../../packages/plugins/@nocobase/plugin-auth/src/server/token-blacklist.ts)).
- Enumeration defense: identical 401 for unknown-user vs wrong-password ([basic-auth.ts#L49-L56](../../packages/plugins/@nocobase/plugin-auth/src/server/basic-auth.ts#L49-L56)).

## Authorization specifics

- Roles are hydrated from DB into the in-memory ACL (plugin-acl); requests evaluate in memory (`acl.can`, [acl.ts#L219](../../packages/core/acl/src/acl.ts#L219)) — fast, but creates a cache-invalidation edge on role changes (see [debugging scenario 3](../05-quality-engineering/03-systematic-debugging.md#scenario-3-user-can-still-access-data-after-their-role-was-revoked)).
- The client sends `X-Role` ([APIClient.ts#L90](../../packages/core/sdk/src/APIClient.ts#L90-L96)) to pick *among the user's own roles*; the middleware resolves effective roles into `ctx.state.currentRoles` ([acl.ts#L391](../../packages/core/acl/src/acl.ts#L390-L397)). Review instinct: any code trusting `X-Role` without membership validation would be privilege escalation — verify the resolution path when touching it.
- Nested resources: `posts.comments` resolves to the target collection for permission purposes ([acl.ts#L379-L388](../../packages/core/acl/src/acl.ts#L379-L388)) — the classic place IDOR-ish gaps appear in any framework: *can you reach child rows the parent scope shouldn't show?* [Ticket 7](../06-contribution-practice/01-good-first-tickets.md#ticket-7-test-acl-nested-resource-name-resolution) pins it.
- Public access is explicit: an allow-manager holds conditions for anonymous access ([acl.ts#L360-L366](../../packages/core/acl/src/acl.ts#L360-L367), [allow-manager.ts](../../packages/core/acl/src/allow-manager.ts)); default role is `anonymous` when unauthenticated ([acl.ts#L375](../../packages/core/acl/src/acl.ts#L375)).

## What a junior misses vs what a senior checks

| Junior misses | Senior checks |
| --- | --- |
| 401 vs 403 distinction | that the *ordering* producing it is enforced (toposort tags), and tested ([ticket 14](../06-contribution-practice/01-good-first-tickets.md#ticket-14-test-the-auth-before-acl-ordering)) |
| "the UI doesn't show the button, so it's safe" | server-side `can` for that exact action; UI hiding is UX only |
| body validation | *output* filtering (`hidden` fields) and every serialization path around it |
| per-record permission | row-scope filter injection and whether `count` and `list` apply the same scope |
| the happy path of a new endpoint | what the **anonymous** role and the **auto-defined resource** ([data-source.ts#L134-L164](../../packages/core/data-source-manager/src/data-source.ts#L134-L164)) make reachable by default |

## Isolation levels present here

User isolation (row scopes), role isolation (ACL), **tenant isolation** via sub-apps — separate Application instances with separate databases/collections behind one Gateway ([gateway/index.ts#L424-L432](../../packages/core/server/src/gateway/index.ts#L424-L432)). Strong model: cross-tenant leaks require Gateway routing bugs, not just missing WHERE clauses. Cost: per-tenant resource overhead.

Drill: chart the request `GET /api/roles:list` as anonymous, as a member role, and as root. Predict each outcome, then verify in code (start at acl `can`, [acl.ts#L219](../../packages/core/acl/src/acl.ts#L219)). Self-grade — Strong: you can name where root/superuser short-circuits, with the anchor.

Interview angle: [API/data cards Q6–Q10](../08-interview-prep/03-api-and-data-modeling-questions.md); the "design permissions for a SaaS" question maps 1:1 onto this file's table.

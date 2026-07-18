# Boundaries & Layers

## The server's layer stack, with ownership rules

| Layer | Owns | Must NOT own | Anchor |
| --- | --- | --- | --- |
| Gateway | raw HTTP, static files, app selection | business logic, auth decisions | [gateway/index.ts#L413](../../packages/core/server/src/gateway/index.ts#L413-L466) |
| Koa middleware | cross-cutting request concerns: parsing, logging, i18n, envelope | resource semantics | [helper.ts#L69-L126](../../packages/core/server/src/helper.ts#L69) |
| Auth middleware | *who* the caller is (`ctx.state.currentUser/currentRole`) | *what* they may do | wired at [application.ts#L1332](../../packages/core/server/src/application.ts#L1332) |
| ACL middleware | *may* role do action on resource; injects scoping params | fetching data | [acl.ts#L369-L407](../../packages/core/acl/src/acl.ts#L369-L407) |
| Actions | translate HTTP params → repository calls; response shaping | SQL, hashing, permissions | [list.ts#L99](../../packages/core/actions/src/actions/list.ts#L99-L107), [create.ts#L13](../../packages/core/actions/src/actions/create.ts#L13-L17) |
| Repository | transactions, sanitization, association writes, domain events | HTTP concepts (ctx, status codes) | [repository.ts#L679](../../packages/core/database/src/repository.ts#L679-L724) |
| Fields/Models | column-level behavior (hashing, sequences, hidden) | request context | [users.ts#L86-L97](../../packages/plugins/@nocobase/plugin-users/src/server/collections/users.ts#L86-L97) |

Test of understanding: for any line of code, you should be able to say which row it belongs to and *why moving it one row up or down would be wrong*.

## Good boundaries in evidence

- **Password hashing lives in the field type**, not the auth controller — the controller calls `field.verify(...)` ([basic-auth.ts#L52-L53](../../packages/plugins/@nocobase/plugin-auth/src/server/basic-auth.ts#L52-L53)). Auth changes and hash-algorithm changes are now independent.
- **Repository takes `options.context` but no Koa types** — actions pass `context: ctx` for hooks that want it ([create.ts#L17](../../packages/core/actions/src/actions/create.ts#L13-L17)) without the database package importing HTTP anything. Dependency direction stays clean: database ← actions ← server.
- **ACL knows names, not rows** — it computes permission from role/resource/action strings and merges *query params* for row scoping, leaving data access to the repository ([acl.ts#L412+](../../packages/core/acl/src/acl.ts#L412)).

## Boundary leaks and tensions (worth studying, labeled honestly)

- **`ctx` as a carry-all**: capabilities are attached progressively (`ctx.can`, `ctx.permission`, `ctx.getBearerToken`) — convenient, but the contract between middlewares is implicit and enforced only by toposort ordering. Not a bug; a known cost of the Koa style ([Pattern 14](05-pattern-catalog.md#pattern-14-context-decoration-capability-injection-into-ctx)).
- **Events blur write boundaries**: `afterCreateWithAssociations` listeners run inside the write transaction ([repository.ts#L711-L721](../../packages/core/database/src/repository.ts#L711-L721)). Any plugin can attach arbitrary work to any collection's writes — enormous power, and the reason reviews must ask "what listens to this?" ([Pattern 8](05-pattern-catalog.md#pattern-8-async-domain-events-on-the-orm)).
- **The action layer trusts params it forwards**: `whitelist`/`blacklist` arrive via `ctx.action.params` ([create.ts#L15](../../packages/core/actions/src/actions/create.ts#L13-L17)). They're set server-side (ACL fixed params), but the *shape* invites the question "could a client set them?" — a great review kata; verify the merge origin before assuming ([review kata 6](../04-code-reading-gym/04-review-katas.md)).
- **Two client runtimes** share the browser: v1 (`src/client/`) and v2 (`src/client-v2/`), with a one-way import rule (v2 must never import v1 — [AGENTS.md](../../AGENTS.md)). This is a live migration boundary; respect it or you create cycles the build can't untangle.

## Transferable checklist for any repo

1. Find the request pipeline and write down its order.
2. For each layer: what does it *add* to the request? What does it *decide*?
3. Find one place a lower layer imports an upper layer's types — that's your leak candidate.
4. Find who can bypass the enforcement layer (raw model access bypassing Repository here) — that's your invariant hole.

Interview angle: "Describe layered architecture" is junior; "show me a boundary you'd defend and one you'd renegotiate, with costs" is the mid/senior version — use the hashing-in-field example and the events-in-transaction tension.

Drill: pick [plugin-file-manager](../../packages/plugins/@nocobase/plugin-file-manager) and produce this file's ownership table for it in 45 minutes. Self-grade — Basic: table filled. Solid: one leak candidate found. Strong: leak assessed with a migration cost estimate.

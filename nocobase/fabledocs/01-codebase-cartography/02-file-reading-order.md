# File Reading Order

Twenty-six files in three ladders. Per file: why it matters, what to look for, what to skip. Don't read linearly top-to-bottom inside big files — read the symbols named here.

## Junior ladder (locate & explain) — files 1–10

Same as the [fast track's first ten](../00-fast-track.md#2-first-10-files-to-open-in-order): gateway `requestHandler`, `application.ts`, `helper.ts` middleware chain, resourcer `middleware()`, `actions/list.ts`, `repository.ts create`, `acl.ts middleware`, `base/auth.ts` + `basic-auth.ts`, `server/plugin.ts`, `mock-server.ts`. Complete those first.

## Mid ladder (modify safely) — files 11–20

11. [packages/core/database/src/update-guard.ts](../../packages/core/database/src/update-guard.ts#L23) — the mass-assignment sanitizer. Look for: `sanitize`, association whitelist keys (L112-L133). Skip: lodash gymnastics on first pass.
12. [packages/core/database/src/collection.ts](../../packages/core/database/src/collection.ts) — what a collection *is* (fields, model, repository binding). Look for: `setField`, options handling. Skip: inheritance features initially.
13. [packages/core/database/src/options-parser.ts](../../packages/core/database/src/options-parser.ts) — how `filter/fields/appends/sort` params become Sequelize options; this is where client input meets SQL. Security-relevant.
14. [packages/core/database/src/filter-parser.ts](../../packages/core/database/src/filter-parser.ts) — operator resolution (`$eq`, `$in`, …). Look for: how operators are looked up (allow-list of operators = injection defense).
15. [packages/core/actions/src/actions/create.ts](../../packages/core/actions/src/actions/create.ts#L13-L17) + neighbors (`update.ts`, `destroy.ts`) — the whole default CRUD surface in a few dozen lines.
16. [packages/core/acl/src/acl-role.ts](../../packages/core/acl/src/acl-role.ts) and [acl-resource.ts](../../packages/core/acl/src/acl-resource.ts) — how grants are stored in memory. Look for: strategy vs resource-level actions.
17. [packages/plugins/@nocobase/plugin-acl/src/server](../../packages/plugins/@nocobase/plugin-acl/src/server) — how DB-stored roles hydrate the in-memory ACL (the sync boundary between persistence and policy).
18. [packages/core/auth/src/auth-manager.ts](../../packages/core/auth/src/auth-manager.ts) — authenticator registry + middleware. Look for: how the `X-Authenticator` header picks a strategy.
19. [packages/core/client/src/application/Application.tsx](../../packages/core/client/src/application/Application.tsx#L110) — client boot: providers, router, plugins. Look for: the mirror-image of the server plugin system.
20. [packages/core/client/src/data-source/data-block/DataBlockRequestProvider.tsx](../../packages/core/client/src/data-source/data-block/DataBlockRequestProvider.tsx#L247) — how blocks fetch data. Look for: params assembly, context layering.

## Senior ladder (critique & design) — files 21–26

21. [plugin-workflow/src/server/Dispatcher.ts](../../packages/plugins/@nocobase/plugin-workflow/src/server/Dispatcher.ts#L93) — whole file. The repo's densest reliability engineering: single-flight, dedup, claiming, recovery.
22. [plugin-workflow/src/server/Processor.ts](../../packages/plugins/@nocobase/plugin-workflow/src/server/Processor.ts) — the execution state machine. Look for: how a node's result becomes a Job row and how branches resume.
23. [packages/core/server/src/plugin-manager/plugin-manager.ts](../../packages/core/server/src/plugin-manager/plugin-manager.ts#L66) — dynamic code loading (`addByNpm`, `addByCompressedFileUrl` L861-L895). Ask: what's the supply-chain story? (See [risk register](../09-reference/risk-register.md).)
24. [packages/core/server/src/gateway/index.ts](../../packages/core/server/src/gateway/index.ts#L413) — full file: multi-app request routing, static serving, error paths. Look for: `getStorageUploadSecurityHeaders` (L441) — why do uploads need special headers? (XSS via uploaded HTML.)
25. [packages/core/database/src/eager-loading](../../packages/core/database/src/eager-loading) — N+1 prevention machinery. Compare with what an interviewer means by "dataloader."
26. [packages/core/flow-engine/src/flowEngine.ts](../../packages/core/flow-engine/src/flowEngine.ts) — the v2 client runtime. Read last; ask "what problem with v1 (Formily schema everywhere) is this redesign solving?"

## How to read each file (the procedure)

1. Read exports first — the contract. 2. Read the constructor/registration — the dependencies. 3. Pick the one public method the key flows hit — trace it. 4. Only then read helpers. 5. Write one sentence: "This file owns X and must never Y." If you can't, you haven't finished.

Pause-and-predict habit: before opening each file, write down what you *expect* it to contain from its name and role. Wrong guesses are the highest-value learning events — log them in your notes.

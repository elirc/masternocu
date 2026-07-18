# System Design From This Repo

The exercise: **"Design a no-code platform where users define their own data tables and build admin UIs without deploying code."** That's NocoBase. You've read the production answer — now practice giving it on a whiteboard. Work each step yourself before reading the "what this repo chose" reveal.

Cross-reference: [architecture critique](../03-architecture-and-patterns/06-architecture-critique.md) supplies the tradeoff commentary interviewers push on.

## Step 1 — Requirements (5 min)

Functional: user-defined collections (CRUD on schema itself), auto-generated CRUD APIs, drag-and-drop UI persisted per page, roles/permissions per collection/field, automations ("when a record is created, send email").
Non-functional: multi-tenant option, extensibility (plugins), self-hosted (can't assume managed cloud services), auditability.

- **Junior answer**: jumps to tables and endpoints immediately.
- **Mid answer**: separates functional/non-functional, asks who the users are (builders vs end-users — two personas, two permission planes).
- **Senior answer**: identifies the defining constraint — *the data model is user data* — and derives everything (metadata storage, dynamic routing, runtime UI interpretation) from it.

## Step 2 — API sketch

What this repo chose: one generic route family `<resource>:<action>` (`/api/users:list`, `/api/posts:create`), resolved by a resource manager instead of per-entity routes — [resourcer.ts#L330](../../packages/core/resourcer/src/resourcer.ts#L330), with unknown collections auto-defined at request time ([data-source.ts#L134-L164](../../packages/core/data-source-manager/src/data-source.ts#L134-L164)). Params (`filter`, `sort`, `page`, `pageSize`, `whitelist`) are a uniform query language ([list.ts#L20-L100](../../packages/core/actions/src/actions/list.ts#L20-L100)).

Stronger/simpler alternative to discuss: plain REST with code-generated routes per collection (simpler mental model, better OpenAPI story) — but regeneration on every schema edit is exactly the deploy step the product exists to remove. GraphQL is the other alternative; costs: authorization complexity per field, caching.

Interviewer pushback to expect: *"Every table becomes an endpoint — what stops me reading `users`?"* Answer: authorization becomes the single gate; show you'd make ACL default-deny — this repo evaluates `ctx.permission.can` centrally ([acl.ts#L369-L407](../../packages/core/acl/src/acl.ts#L369-L407)).

## Step 3 — Data model

Two planes:

1. **Metadata plane**: `collections`/`fields` tables describing user schemas (see [plugin-data-source-main](../../packages/plugins/@nocobase/plugin-data-source-main)); UI pages as stored JSON schemas ([plugin-ui-schema-storage](../../packages/plugins/@nocobase/plugin-ui-schema-storage/src/server/server.ts#L112)); roles and permissions.
2. **Data plane**: one physical table per user collection, DDL executed at definition time (schema auto-sync), accessed through a generic Repository ([repository.ts#L679](../../packages/core/database/src/repository.ts#L679)).

Alternative you must be able to argue: **EAV or JSONB blobs** (no DDL at runtime, easier multi-tenancy) vs **real tables** (real indexes, real constraints, SQL analytics, sane performance). This repo chose real tables + runtime DDL. Mid-level: name both. Senior: note runtime DDL implies migration tooling *in the product* — hence the three-bucket migration design ([plugin.ts#L169-L194](../../packages/core/server/src/plugin.ts#L169-L194)) and additive auto-sync.

## Step 4 — AuthN/AuthZ

Repo's choices, usable verbatim in an interview: JWT with server-side `jti` records for revocation ([auth.ts#L271-L287](../../packages/core/auth/src/base/auth.ts#L271-L287)), pluggable authenticators behind a template method ([auth.ts#L289-L309](../../packages/core/auth/src/base/auth.ts#L289-L309)), RBAC middleware computing `can` from role + resource + action ([acl.ts#L369-L407](../../packages/core/acl/src/acl.ts#L369-L407)) with row-level scoping merged into query params, field-level control via whitelist/blacklist feeding the mass-assignment guard ([update-guard.ts#L23](../../packages/core/database/src/update-guard.ts#L23-L69)).

Pushback: "RBAC or ABAC?" — this is RBAC + parameterized row scopes, which covers most B2B needs; full ABAC is the escalation path.

## Step 5 — Automations (async)

Design the "on record created → send email" feature. The repo's answer is a full lesson ([Flow 5](../01-codebase-cartography/05-key-flows.md#flow-5-async-work--collection-event--workflow-execution)): ORM events → dispatcher with dedup keys ([Dispatcher.ts#L108-L116](../../packages/plugins/@nocobase/plugin-workflow/src/server/Dispatcher.ts#L108-L116)) → durable `Execution` rows → queue → **claim-based acquisition** so at-least-once delivery doesn't double-run ([Dispatcher.ts#L519-L586](../../packages/plugins/@nocobase/plugin-workflow/src/server/Dispatcher.ts#L519-L586)) → startup recovery sweep ([Plugin.ts#L190-L191](../../packages/plugins/@nocobase/plugin-workflow/src/server/Plugin.ts#L190-L191)).

Senior signal: point at the durability gap (in-memory event buffer before persistence) and name the outbox pattern as the strict fix, plus why a recovery sweep is an acceptable cheaper compromise.

## Step 6 — Scaling concerns

- Read scaling: generic list endpoints make caching hard (arbitrary filters); repo instead optimizes counting — estimated row counts switch big tables to `simplePaginate` ([list.ts#L51-L58](../../packages/core/actions/src/actions/list.ts#L51-L58)). Great detail to cite for "how do you paginate a 10M-row table?"
- Horizontal scaling: worker modes — a `CLUSTER_MODE` and a server running-mode env split request-serving from job-processing instances ([.env.example](../../.env.example)); the workflow queue consumer checks `serving()` ([Plugin.ts#L451-L452](../../packages/plugins/@nocobase/plugin-workflow/src/server/Plugin.ts#L451-L452)).
- Multi-tenancy: separate `Application` instances per sub-app behind one Gateway ([gateway/index.ts#L413-L432](../../packages/core/server/src/gateway/index.ts#L413-L432)) — isolation by process/app rather than by row. Contrast with row-level tenancy: stronger isolation, heavier resource cost.

## Step 7 — What junior/mid/senior sound like overall

| Step | Junior | Mid | Senior |
| --- | --- | --- | --- |
| API | lists endpoints | uniform resource grammar + validation story | names the default-open risk and the single-gate consequence |
| Data | one table per entity | metadata vs data plane split | argues EAV vs DDL with failure modes, migration plan |
| Auth | "use JWT" | JWT + revocation + RBAC placement in pipeline | field-level authz, enumeration-safe errors, token renewal races |
| Async | "use a queue" | durable state + retries | dedup keys, claim semantics, recovery sweep, outbox tradeoff |
| Scale | "add servers" | split web/worker, pagination strategy | tenancy isolation model, cache-hostility of dynamic filters |

## Variation prompts (practice each for 10 minutes aloud)

1. **Add hard multi-tenancy** (thousands of orgs, strict isolation). Decide: app-per-tenant (this repo's sub-app model) vs shared schema + tenant column vs schema-per-tenant. Costs of each in migrations, connection pools, noisy neighbors.
2. **Add real-time collaboration** on the UI builder. Where does the schema conflict resolution live? (Hint: schemas are DB rows — you're designing concurrent writes to a tree.)
3. **10× traffic on reads.** Where do you add caching given arbitrary filters? (Per-collection version keys, ETag on schema uid, read replicas — and why ACL-scoped results poison shared caches.)
4. **Add an audit requirement**: every change attributable and replayable. Compare the existing audit middleware position ([helper.ts#L78](../../packages/core/server/src/helper.ts#L78)) with event sourcing.
5. **Extract the workflow engine into its own service.** What contract crosses the boundary, what breaks (shared transactions with sync workflows — [Dispatcher.ts#L451-L480](../../packages/plugins/@nocobase/plugin-workflow/src/server/Dispatcher.ts#L451-L480) — cannot cross process lines)?

## Practice protocol

Whiteboard the full design in 35 minutes, alone, aloud. Then re-walk it reading the anchors. Score: **Basic** — covered steps 1–4 coherently. **Solid** — async design included dedup + claim; pagination and tenancy addressed when pushed. **Strong** — you volunteered a durability gap or cache-poisoning risk *before* the interviewer pushed, and gave the cheaper-compromise-vs-strict-fix framing.

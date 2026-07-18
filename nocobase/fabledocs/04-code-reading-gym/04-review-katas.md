# Review Katas

Eight fake PRs (all diffs are invented — the *files they resemble* are real). Review each in ≤20 minutes; classify findings **Blocking / Important / Optional**; write at least one comment in kind, specific reviewer language. Expected findings follow each kata — don't peek first.

## Kata 1: "feat(plugin-crm): welcome email on customer create"

Author intent: send an email when a `customers` row is created.
Fake diff summary: adds `db.on('customers.afterCreateWithAssociations', async (model) => { await mailer.send(...) })` in the plugin's `load()`.
Files this resembles: [repository.ts#L711-L721](../../packages/core/database/src/repository.ts#L711-L721), [CollectionTrigger.ts#L215](../../packages/plugins/@nocobase/plugin-workflow/src/server/triggers/CollectionTrigger.ts#L215-L239).
Expected findings — Blocking: SMTP call inside the write transaction (listener is awaited with the transaction open); mail failure rolls back customer creation. Important: no idempotency (retries double-send); should route through the notification/workflow queue instead. Optional: hardcoded strings need i18n.
Good review comment example:
> This listener runs inside the create transaction (see repository.ts#L711-721), so a slow/failing SMTP call holds the txn open and can roll back the insert. Could we enqueue a notification here instead and let the worker send it? That also buys retries.

## Kata 2: "fix(client): show user's role in header"

Fake diff summary: a header component calls `api.request({ url: 'roles:list' })` in a `useEffect` with `[]` deps, stores to state, renders `roles[0].title`; also adds `X-Role: 'admin'` as a default header "so admins see everything."
Files this resembles: [APIClient.ts#L90-L96](../../packages/core/sdk/src/APIClient.ts#L90-L96), [BlockProvider.tsx](../../packages/core/client/src/block-provider/BlockProvider.tsx#L99-L117).
Expected — Blocking: hardcoding `X-Role: admin` (role selection must come from the user's actual roles; server must reject non-membership — but don't ship the temptation). Important: unguarded `roles[0]` crash on empty; fetch bypasses the existing auth/role context providers. Optional: loading state.

## Kata 3: "perf(plugin-reports): faster totals"

Fake diff summary: replaces repository usage with `sequelize.query('SELECT SUM(amount) FROM orders WHERE ' + filterString)` where `filterString` is built from `ctx.action.params.filter` by string concatenation.
Files this resembles: [filter-parser.ts](../../packages/core/database/src/filter-parser.ts), [options-parser.ts](../../packages/core/database/src/options-parser.ts).
Expected — Blocking: SQL injection via concatenated client filter (the whole point of the operator allow-list parser being bypassed); also bypasses ACL row scoping. Important: dialect portability (CI runs multiple DBs). Optional: none — this PR needs redesign, and the review should say so kindly with the alternative (parameterized raw query fed by the parsed/scoped options, or an aggregate action like plugin-workflow-aggregate's approach).

## Kata 4: "feat(plugin-users): user export endpoint"

Fake diff summary: new action `users:exportAll` registered with `acl.allow('users', 'exportAll', 'loggedIn')`, streams all user rows to CSV including all fields.
Files this resembles: [allow-manager region, acl.ts#L360-L366](../../packages/core/acl/src/acl.ts#L360-L367), [users.ts hidden fields](../../packages/plugins/@nocobase/plugin-users/src/server/collections/users.ts#L86-L111).
Expected — Blocking: any logged-in user exports all users (authorization scope); hidden-field bypass if the CSV writer reads raw attributes (password hash, resetToken). Important: unbounded memory on large tables (no pagination/streaming); missing audit log for a bulk-PII action. Optional: filename/i18n.

## Kata 5: "refactor(database): simplify create"

Fake diff summary: removes the `UpdateGuard` call in `Repository.create` ("actions already validate input") and moves the `afterCreateWithAssociations` emit outside the transaction ("so listeners can't roll back writes").
Files this resembles: [repository.ts#L679-L724](../../packages/core/database/src/repository.ts#L679-L724).
Expected — Blocking: guard removal reopens mass assignment for every caller that isn't an action (workflow instructions, data sync); event-timing change is a **behavioral contract change** — listeners that rely on transactional rollback (metadata consistency) now see committed-but-inconsistent states. Important: either change needs a migration/deprecation plan and a benchmark, not a refactor PR. This kata teaches: "simplification" PRs in core packages are the highest-blast-radius category there is.

## Kata 6: "fix(actions): let clients control field whitelist"

Fake diff summary: documents `whitelist` as a public query param and merges the client-provided whitelist with the ACL one via union.
Files this resembles: [create.ts#L13-L17](../../packages/core/actions/src/actions/create.ts#L13-L17), [update-guard.ts](../../packages/core/database/src/update-guard.ts#L23-L69).
Expected — Blocking: union direction is backwards — client input may only *narrow* the server's whitelist (intersection), never widen it. A one-word bug (`union` vs `intersection`) that is a privilege escalation. Important: needs a test asserting the intersection property.

## Kata 7: "chore(workflow): remove noisy warning logs"

Fake diff summary: deletes the `logger.warn` calls from the early-return guards in `Dispatcher.trigger`.
Files this resembles: [Dispatcher.ts#L93-L124](../../packages/plugins/@nocobase/plugin-workflow/src/server/Dispatcher.ts#L93-L124).
Expected — Blocking: these warnings are the *only* observability for silently dropped events ("why didn't my workflow run" — [debugging scenario 2](../05-quality-engineering/03-systematic-debugging.md#scenario-2-workflow-doesnt-fire-when-a-record-is-created)). Important: if noise is real, the fix is log levels/sampling, not deletion. Optional: consolidate messages.

## Kata 8: "feat(plugin-api-keys): show key after creation"

Fake diff summary: returns the full API key in the create response *and* in subsequent `list` responses "for convenience," storing it in plaintext.
Files this resembles: [plugin-api-keys](../../packages/plugins/@nocobase/plugin-api-keys), password field handling ([users.ts#L86-L97](../../packages/plugins/@nocobase/plugin-users/src/server/collections/users.ts#L86-L97)).
Expected — Blocking: secrets must be shown once and stored hashed (the password-field pattern exists for exactly this); list responses leaking keys turns any read access into full impersonation. Important: audit existing rows if plaintext ever shipped; rotation guidance.

---

## Grading your reviews

Basic: caught each kata's Blocking item. Solid: correctly *tiered* findings (didn't block on style; didn't soft-pedal security) and each comment offers a path forward. Strong: your comments cite the real in-repo precedent (the anchor) instead of personal preference — that's the difference between "I disagree" and "this repo already solved this, here's where."

Katas 3, 5, and 6 reappear as timed interview rounds in [08/05](../08-interview-prep/05-debugging-and-code-review-rounds.md).

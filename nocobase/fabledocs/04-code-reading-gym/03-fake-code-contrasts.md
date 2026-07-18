# Fake-Code Contrasts

Ten bad-vs-better pairs. **Every snippet here is fake** (labeled per line 1) — written to expose a novice instinct, then corrected into the shape this repo actually uses, with the real anchor. Read the bad one, name the problem aloud, *then* read the fix.

## 1. Unscoped update

```ts
// Illustrative fake code: not from this repo
await Post.update({ status: 'archived' }, { where: buildWhere(req.query) }); // where can be {}
```
Problem: empty filter archives every row. Better shape: refuse unscoped updates at the API itself — this repo's `update` is decorated `@mustHaveFilter()` ([repository.ts#L752-L755](../../packages/core/database/src/repository.ts#L752-L755)). Transfer: encode "this must be scoped" in the function, not in every caller's discipline.

## 2. Mass assignment

```ts
// Illustrative fake code: not from this repo
await userRepo.create({ values: req.body }); // body may contain { roleId: 1, passwordChangeTz: ... }
```
Problem: client controls privileged columns. Better: sanitize at the write gate with allow-lists — [UpdateGuard in create](../../packages/core/database/src/repository.ts#L689-L695), lists supplied by ACL not by the client ([create.ts#L13-L17](../../packages/core/actions/src/actions/create.ts#L13-L17)).

## 3. Authorization in the handler

```ts
// Illustrative fake code: not from this repo
async function listOrders(ctx) {
  if (ctx.state.currentUser.role !== 'admin') ctx.throw(403); // per-handler, copy-pasted, drifts
  ...
}
```
Problem: N handlers × M roles = drift and gaps; new endpoints default open. Better: one ACL middleware computing `can` for every resource/action before handlers run ([acl.ts#L369-L407](../../packages/core/acl/src/acl.ts#L369-L407)). Transfer: authorization is pipeline infrastructure, not handler logic.

## 4. Two error messages, one enumeration leak

```ts
// Illustrative fake code: not from this repo
if (!user) ctx.throw(404, 'No account for this email');
if (!validPassword) ctx.throw(401, 'Wrong password');
```
Better: identical status+message for both ([basic-auth.ts#L49-L56](../../packages/plugins/@nocobase/plugin-auth/src/server/basic-auth.ts#L49-L56)).

## 5. Fire-and-forget side effect in a request

```ts
// Illustrative fake code: not from this repo
router.post('/orders', async (ctx) => {
  const order = await createOrder(ctx);
  void sendConfirmationEmail(order); // lost on crash; unhandled rejection risk
  ctx.body = order;
});
```
Better: persist intent, process from durable state — execution rows + queue + recovery sweep ([Dispatcher.saveEvent](../../packages/plugins/@nocobase/plugin-workflow/src/server/Dispatcher.ts#L136-L188)). Also a direct house-rule violation (`void` fire-and-forget banned, [AGENTS.md](../../AGENTS.md)).

## 6. Check-then-act across an await

```ts
// Illustrative fake code: not from this repo
if (!this.flushing) { this.flushing = true; await flushQueue(); this.flushing = false; } // throws leave it stuck; interleavings still race the check
```
Better: store the promise itself as the lock and re-arm in `finally` ([Dispatcher.ts#L136-L188](../../packages/plugins/@nocobase/plugin-workflow/src/server/Dispatcher.ts#L136-L188)).

## 7. N+1 in a loop

```ts
// Illustrative fake code: not from this repo
const posts = await postRepo.find();
for (const p of posts) p.author = await userRepo.findOne({ filterByTk: p.authorId });
```
Better: declare the association need and let batched eager loading do it — `appends` param feeding the [EagerLoadingTree](../../packages/core/database/src/repository.ts#L548-L580). Transfer: N+1 is an interface problem (per-item fetch API) before it's a query problem.

## 8. Coupling UI shape to DB shape

```ts
// Illustrative fake code: not from this repo
return <td>{user.password_change_tz}</td> // UI reads raw column names; renames break screens
```
Better: an interface layer between storage and UI — fields carry `interface` + `uiSchema` ([users.ts#L38-L59](../../packages/plugins/@nocobase/plugin-users/src/server/collections/users.ts#L38-L59)); the UI binds to the field abstraction, not the column.

## 9. Secrets in serialization

```ts
// Illustrative fake code: not from this repo
ctx.body = await userRepo.findOne({ filterByTk: id }); // model still carries password hash
```
Better: default-deny at the field level — `hidden: true` on password/resetToken ([users.ts#L86-L111](../../packages/plugins/@nocobase/plugin-users/src/server/collections/users.ts#L86-L111)), so *every* serialization path is covered, not just the endpoints someone remembered.

## 10. Casual public-contract change

```ts
// Illustrative fake code: not from this repo
- ctx.body = { data: rows, meta: { count, page, pageSize, totalPage } };
+ ctx.body = rows; // "cleaner!"
```
Problem: every client, SDK, and stored automation depends on the envelope ([dataWrapping](../../packages/core/server/src/helper.ts#L120-L122)). Better: treat response shapes as versioned contracts; changes go through deprecation, not cleanup. Transfer: grep for consumers before "simplifying" anything serialized.

---

Drill: for contrasts 1, 2, 5, and 6, write the one-sentence *invariant* the better shape enforces (e.g. #1: "no update executes without a scope"). Self-grade — Strong: your sentences name who enforces the invariant and who could still bypass it.

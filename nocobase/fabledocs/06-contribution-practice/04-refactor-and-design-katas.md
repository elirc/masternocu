# Refactor & Design Katas

Judgment training — most of these produce a document, not a PR. Timebox each; grade with the criteria given.

## Kata 1: Boundary-leak hunt
Task: find one place where layer knowledge leaks (per the [ownership table](../03-architecture-and-patterns/01-boundaries-and-layers.md)) — e.g., HTTP-shaped concerns below the action layer, or ACL logic inside an action. Write the two-paragraph fix proposal with migration cost.
Self-grade: named the layer rule violated; fix preserves behavior; cost estimate includes *callers*.

## Kata 2: Design the outbox (paper only)
Task: full design for [project P1](03-senior-build-projects.md#p1-outbox-mode-for-workflow-triggers-12-weeks) without reading P1 first if possible: table shape, transaction placement, shipper, dedup, retention.
Self-grade: your design handles crash-at-every-arrow of the flow diagram; you stated what the current sweep already covers.

## Kata 3: Split a module
Task: `Dispatcher.ts` handles triggering, persistence, queueing, acquisition, and processing coordination. Propose a split into 2–3 units with interfaces, preserving the single-flight semantics ([Dispatcher.ts#L136-L188](../../packages/plugins/@nocobase/plugin-workflow/src/server/Dispatcher.ts#L136-L188)).
Self-grade: interfaces are testable in isolation; you identified which state *cannot* be split (the saving/executing promises) and why. Bonus: argue the null option — that the current cohesion is fine — with evidence.

## Kata 4: Improve type safety at one boundary
Task: design (don't ship) typing for `ctx.action.params` for the built-in actions — today it's shaped by convention ([list.ts#L20](../../packages/core/actions/src/actions/list.ts#L20-L35)). Options: interface per action, generic Context param, zod-style runtime schema.
Self-grade: you addressed *who constructs* params (middleware merges — ACL injects into them) — typing the reader without typing the writers is theater.

## Kata 5: Reduce a hypothetical N+1
Task: a plugin lists 50 posts then fetches each author's department chain per row. Redesign using this repo's primitives (`appends`, eager-loading tree, or one prefetch + map).
Self-grade: query count before/after stated; you checked what [EagerLoadingTree](../../packages/core/database/src/eager-loading) already handles rather than hand-rolling.

## Kata 6: Design a migration (rename with consumers)
Task: the `users.nickname` → `displayName` rename from the [persistence drill](../03-architecture-and-patterns/02-data-model-and-persistence.md), now as a full plan: bucket choice, expand/contract phases, uiSchema data migration, rollback stance.
Self-grade: you chose expand-migrate-contract; every consumer class (storage, uiSchemas, ACL field perms, i18n) has a step; idempotency stated.

## Kata 7: Write the RFC
Task: pick M9 (auth webhooks) or P5 (boundary lint) and write the RFC per the [template](../07-career-and-collaboration/02-writing-prs-and-rfcs.md), including the "rejected alternatives" section.
Self-grade: a stranger can say yes/no in 10 minutes; risks section names the worst credible failure, not strawmen.

## Kata 8: Review the flawed PR, then defend the verdict
Task: re-do [review kata 5](../04-code-reading-gym/04-review-katas.md#kata-5-refactordatabase-simplify-create) (the UpdateGuard removal), then write the *author's* best possible rebuttal, then your final decision. Arguing both sides is the senior skill.
Self-grade: your rebuttal is genuinely strong (performance? layering purity?); your final decision cites blast radius and an empirical check, not authority.

## Kata 9: Deprecate an API kindly
Task: plan deprecating the legacy `BlockRequestContext_deprecated` ([BlockProvider.tsx#L53-L62](../../packages/core/client/src/block-provider/BlockProvider.tsx#L53-L62)) — inventory consumers (grep), design the shim period, write the changelog entry and codemod sketch.
Self-grade: no consumer breaks on day one; there's a measurable end state ("zero imports by vX"); communication plan exists.

Each kata's write-up is interview ammunition: katas 2, 6, and 9 map directly to "design a reliable pipeline," "safe schema change," and "how do you handle tech debt" questions.

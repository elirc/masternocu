# Mid-Level Feature Tickets

Ten cross-layer tickets. Non-negotiable process for each: **write the design note before implementing** (½–1 page: contract, layers touched, risks, test plan, rollback), because that habit — not the code — is what distinguishes mid-level. Each ends with risk/rollback and an interview story line. For anything user-visible: i18n keys for en-US and zh-CN, antd v5 components, a11y ([AGENTS.md](../../AGENTS.md)).

## Ticket M1: Anonymous-surface report command
Story: as an operator, `yarn nocobase acl:surface` (name negotiable) prints every resource:action reachable by the anonymous role.
Layers: CLI command registration (see `registerCli`, [application.ts#L1354](../../packages/core/server/src/application.ts#L1354)) + ACL introspection ([acl.can](../../packages/core/acl/src/acl.ts#L219), allow-manager).
Why valuable: directly mitigates the default-open risk ([critique risk 1](../03-architecture-and-patterns/06-architecture-critique.md#risks-and-tradeoffs-prioritized)).
Design note must decide: static analysis of grants vs simulated `can` calls per known resource/action.
Risk: read-only — minimal. Rollback: remove command.
Tests: snapshot of surface for a mock server with known roles.
Rejection risk: CLI naming/UX — propose in an issue first.
Interview story potential: "I built a security-surface audit tool for an RBAC system."

## Ticket M2: Workflow trigger drop-reasons counter
Story: as an operator, I can see *counts* of dropped workflow events by reason (not-ready/disabled/duplicate/null-context), not just warn logs.
Layers: [Dispatcher.trigger guards](../../packages/plugins/@nocobase/plugin-workflow/src/server/Dispatcher.ts#L93-L124) + telemetry (follow the existing gauge pattern, [Plugin.ts#L411](../../packages/plugins/@nocobase/plugin-workflow/src/server/Plugin.ts#L411)).
Risk: hot path — counters must be cheap. Rollback: metric removal is non-breaking.
Tests: trigger each drop path in a mock server; assert counter increments.
Interview story potential: "added failure-mode observability to an event pipeline."

## Ticket M3: Configurable sign-in throttle
Story: as an admin, repeated failed sign-ins for one account/IP are delayed/locked per policy.
Layers: plugin-auth action/middleware + cache for counters + admin setting + client error message (i18n).
Design note must cover: per-account vs per-IP vs both; distributed counters (cache store — memory vs redis, see the cache branching in [token-controller.test.ts#L61-L78](../../packages/plugins/@nocobase/plugin-auth/src/server/__tests__/token-controller.test.ts#L61-L78)); enumeration safety (throttle response must not reveal account existence — keep parity with [basic-auth.ts#L49-L56](../../packages/plugins/@nocobase/plugin-auth/src/server/basic-auth.ts#L49-L56)).
Risk: lockout DoS (attacker locks victims out) — design note must address. Rollback: feature-flag off by default.
Rejection risk: maintainers may consider this reverse-proxy territory — search existing issues/verification plugin first ([plugin-verification](../../packages/plugins/@nocobase/plugin-verification) may overlap).
Interview story potential: brute-force defense with lockout-DoS tradeoff — superb security-round story.

## Ticket M4: Export respects hidden fields — end-to-end guarantee
Story: as a security-minded maintainer, I want proof (tests + fix if needed) that `plugin-action-export` never emits `hidden: true` fields, whatever the export config says.
Layers: [plugin-action-export](../../packages/plugins/@nocobase/plugin-action-export) server path + database field metadata.
Start by writing the failing/passing test; only then touch code.
Risk: export format expectations of existing users. Rollback: test-only if behavior already correct.
Interview story potential: "chased a secret-leak class across a serialization boundary."

## Ticket M5: Collection index advisor (dev-mode)
Story: as a builder, when a list query filters/sorts an un-indexed field on a large collection, dev logs suggest an index.
Layers: options-parser/repository read path + logger; threshold heuristics.
Design note: false-positive policy; dev-only gating (`APP_ENV`).
Risk: log noise. Rollback: remove hook — no persisted state.
Interview story potential: "built a dev-time performance advisor from the query layer."

## Ticket M6: `users:list` cursor pagination option
Story: as an API consumer, I can request cursor-based pagination on large collections.
Layers: [list action](../../packages/core/actions/src/actions/list.ts#L99-L107) + [cursor-builder.ts](../../packages/core/database/src/cursor-builder.ts) (already exists — start by learning its current consumers) + client table option (v1) + docs.
Design note must define: cursor encoding, stable-sort requirement, interaction with ACL row scopes and the `{data, meta}` contract.
Risk: public API surface addition — contract review needed. Rollback: additive param, ignorable.
Rejection risk: duplicating an existing capability — investigate cursor-builder usage first.
Interview story potential: the pagination interview question, but you *shipped* it.

## Ticket M7: Workflow execution retention policy
Story: as an operator, executions/jobs older than N days auto-prune (configurable, default off).
Layers: workflow plugin cron (see [cron](../../packages/core/server/src/cron)) + settings UI + migration if a config collection is added (or none if env-based — argue it in the design note).
Risk: deleting audit-relevant history — default off, dry-run mode first.
Rollback: disable policy; deletions are irreversible → require explicit opt-in + docs.
Interview story potential: data-lifecycle design with irreversibility handling.

## Ticket M8: Per-block error boundary with retry (client v1)
Story: as an end user, one crashing block shows a contained error card with retry instead of blanking the page.
Layers: client error-boundary component around block renderers ([BlockProvider](../../packages/core/client/src/block-provider/BlockProvider.tsx)) + i18n + a11y (role="alert").
Design note: which errors retry vs surface; interaction with existing error handling (search for existing ErrorBoundary components in client first — likely present; extend rather than duplicate).
Risk: swallowing errors devs need — always log to console + telemetry.
Interview story potential: React error containment in a plugin-rendered UI.

## Ticket M9: Auth event webhooks
Story: as an integrator, I can subscribe a URL to sign-in/sign-out/token-blocked events.
Layers: plugin-auth events → queue (reuse eventQueue publish pattern, [Dispatcher.ts#L167](../../packages/plugins/@nocobase/plugin-workflow/src/server/Dispatcher.ts#L167)) → delivery worker with retries/timeouts → admin config UI.
Design note must cover: SSRF (URL validation), signing payloads (HMAC), retry policy, PII minimization.
Risk: outbound requests from the server — the full [security checklist SSRF row](../05-quality-engineering/05-security-checklist.md) applies. Rollback: disable subscriptions.
Rejection risk: may belong in the workflow/notification system instead — design note should compare and possibly conclude "extend workflow triggers" (a *negative* design conclusion is still a great contribution).
Interview story potential: webhook reliability + SSRF defense — two interview topics in one.

## Ticket M10: Migration dry-run mode
Story: as an operator, `nocobase upgrade --dry-run` lists pending migrations per bucket without executing.
Layers: [upgrade command path](../../packages/core/server/src/application.ts#L1082-L1096) + migrator introspection ([loadCoreMigrations](../../packages/core/server/src/application.ts#L809-L833)).
Risk: must be *provably* side-effect free — the test is "dry-run twice, schema hash unchanged."
Rollback: flag removal.
Interview story potential: deployment-safety tooling; pairs with the migration interview question.

---

For every ticket: PR description per the [PR guide](../07-career-and-collaboration/02-writing-prs-and-rfcs.md) (what/why/how tested/risks/follow-ups). If your design note reaches a "don't build this" conclusion, write it up and post it — maintainers value prevented work; interviews value the judgment ("tell me about a time you pushed back on a feature").

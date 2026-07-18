# Architecture Critique

An honest assessment, written the way you'd deliver it after three months owning this codebase. Confirmed observations are anchored; suspicions are labeled. This file doubles as system-design interview material — cross-linked from [08/04](../08-interview-prep/04-system-design-from-this-repo.md).

## Strongest design choices

1. **Plugin-first to the point of self-hosting** — auth, ACL storage, even the collection manager are plugins ([packages/plugins/@nocobase](../../packages/plugins/@nocobase)). The core stays a kernel: pipeline + registries + lifecycle ([plugin.ts#L119-L131](../../packages/core/server/src/plugin.ts#L119-L131)). This is why 100+ features coexist without a monolithic server file.
2. **Declarative middleware ordering** (toposort tags) — plugins insert into the pipeline without global knowledge ([application.ts#L1332-L1340](../../packages/core/server/src/application.ts#L1332-L1340)); the auth-before-ACL security invariant survives arbitrary plugin sets.
3. **Repository as the single write gate** — transactions, mass-assignment guard, and domain events in one choke point ([repository.ts#L679-L724](../../packages/core/database/src/repository.ts#L679-L724)); `@mustHaveFilter()` alone has probably prevented real disasters ([L752-L755](../../packages/core/database/src/repository.ts#L752-L755)).
4. **Workflow engine's durable state machine** — executions/jobs as rows, claim-based acquisition, recovery sweep ([Dispatcher.ts](../../packages/plugins/@nocobase/plugin-workflow/src/server/Dispatcher.ts#L93-L188)) — textbook-quality async design living in open source.
5. **Test harness fidelity** — `MockServer extends Application` ([mock-server.ts#L82](../../packages/core/test/src/server/mock-server.ts#L82)) means integration tests exercise real middleware ordering and plugin lifecycles.
6. **High-fidelity fallbacks for scale** — estimated-count pagination ([list.ts#L51-L58](../../packages/core/actions/src/actions/list.ts#L51-L58)) shows performance pragmatism reaching the API contract deliberately.

## Risks and tradeoffs (prioritized)

1. **Default-open surface via auto-defined resources** (confirmed behavior; risk depends on ACL config): every collection becomes an endpoint ([data-source.ts#L134-L164](../../packages/core/data-source-manager/src/data-source.ts#L134-L164)); authorization is the single gate. *Mitigation to verify per deployment*: default role strategies deny by default. *Improvement*: an explicit "unexposed" collection flag; a startup lint listing publicly reachable resource/action pairs. Test strategy: snapshot test of the anonymous-reachable surface.
2. **Trigger durability gap** (confirmed structure; impact depends on crash timing): events buffer in memory between `trigger` and `createExecution` ([Dispatcher.ts#L126-L133](../../packages/plugins/@nocobase/plugin-workflow/src/server/Dispatcher.ts#L126-L133)); a crash there loses events; the startup sweep only recovers *persisted* executions. *Improvement path*: optional outbox mode for must-not-lose workflows; migration = additive table + config flag, low blast radius. Test: kill-based integration test in CI.
3. **Listeners inside write transactions** (confirmed: [repository.ts#L711-L721](../../packages/core/database/src/repository.ts#L711-L721)): any plugin can lengthen every write's transaction. *Improvement*: a documented convention + lint for I/O in `after*WithAssociations`; move heavy work to queue. Blast radius of enforcement: wide (many plugins) — do it as guideline + gradual review, not a breaking change.
4. **`ctx` capability sprawl** (structural): capabilities accumulate untyped on ctx ([Pattern 14](05-pattern-catalog.md#pattern-14-context-decoration-capability-injection-into-ctx)). Cost shows up as onboarding time and "is this set yet?" bugs. *Cheap improvement*: one `ContextT` interface per phase documented in core types.
5. **Two client runtimes concurrently** (deliberate migration state): v1 (Formily) and v2 (FlowEngine) double the UI surface area; the one-way import rule ([AGENTS.md](../../AGENTS.md)) is discipline-enforced, not tool-enforced. *Improvement*: an ESLint boundary rule. (Check whether one already exists before proposing — **investigate**.)
6. **Runtime plugin installation from npm/URLs** ([plugin-manager.ts#L861-L895](../../packages/core/server/src/plugin-manager/plugin-manager.ts#L861-L895)): powerful, but supply-chain-sensitive in self-hosted contexts. Not a bug — an operational sharp edge to document and gate by permission (verify current gating before criticizing in public — **investigate**).
7. **Rollback story is roll-forward** (suspicion): migrations appear predominantly `up`-oriented; treat destructive deploys as backup-first. **Investigate** before asserting externally.

## "What I'd change owning this for 3 months"

Month 1 — visibility: anonymous-surface snapshot test (risk 1), transaction-time metrics around repository events (risk 3), memory gauge on the dispatcher event buffer (risk 2 — [an events count metric already exists](../../packages/plugins/@nocobase/plugin-workflow/src/server/Plugin.ts#L411), extend alerting on it). Month 2 — the outbox option behind a flag for selected workflows, with the kill-test. Month 3 — the ESLint boundary rule for v1/v2 imports and a `ContextT` cleanup RFC. Each lands independently, each is testable, none breaks plugin authors — that sequencing argument (visibility → optional hardening → conventions) is itself a senior interview answer.

## What juniors should NOT conclude

Not "this is insecure" (the single-gate model is coherent; it concentrates rather than scatters risk), not "events are bad" (they're the price of plugin decoupling), not "rewrite in Nest/GraphQL" (the uniform resource grammar is the product's core feature). Critique = tradeoffs + costs + migration paths, never taste.

Interview rehearsal: present "strongest three choices, riskiest two, and my 3-month plan" in 5 minutes. That structure answers "tell me about a system you know deeply" at senior-signal level.

# Senior Build Projects

Six projects, 2 days–4 weeks. Each is plausible upstream work — but for multi-week efforts, open a discussion/RFC with maintainers *before* building ([03-maintainer-communication](../07-career-and-collaboration/03-maintainer-communication.md)). Even unmerged, each produces a portfolio artifact and STAR stories.

## P1: Outbox mode for workflow triggers (1–2 weeks)
Problem: crash between trigger and execution-persistence loses events ([Dispatcher.ts#L126-L133](../../packages/plugins/@nocobase/plugin-workflow/src/server/Dispatcher.ts#L126-L133); [critique risk 2](../03-architecture-and-patterns/06-architecture-critique.md)).
Product value: "guaranteed" automations for financial/compliance flows.
Design checklist: outbox rows written in the caller's transaction (CollectionTrigger already receives it — [L113](../../packages/plugins/@nocobase/plugin-workflow/src/server/triggers/CollectionTrigger.ts#L113)); shipper loop → existing `createExecution`; per-workflow opt-in flag; dedup via existing eventKey.
Likely files: new collection in plugin-workflow, Dispatcher branch, migration (additive → auto-sync), settings UI toggle.
Test plan: kill-based integration test; duplicate-delivery test; perf delta on writes.
Security/perf: outbox table growth → retention job (pairs with [M7](02-mid-level-feature-tickets.md#ticket-m7-workflow-execution-retention-policy)).
Rollout: flag default-off → docs → opt-in beta. Rollback: flag off; outbox table inert.
Open questions: interaction with sync workflows (they don't need it); multi-instance shipper election.
Stretch: metrics on outbox lag.
Interview story potential: the definitive at-least-once-delivery STAR story.

## P2: Anonymous/role surface audit + CI gate (3–5 days)
Extends [M1](02-mid-level-feature-tickets.md#ticket-m1-anonymous-surface-report-command) into: snapshot file of reachable resource:action pairs per built-in role, checked in CI so surface changes require an explicit snapshot update in the PR.
Value: turns the default-open risk into a reviewed diff.
Files: CLI command, snapshot test harness, CI workflow addition.
Rejection risk: snapshot churn annoyance — design the snapshot to be stable (sorted, filtered to built-ins).
Interview story potential: "I made authorization changes visible in code review."

## P3: Load-test rig + performance baseline for core CRUD (1 week)
Problem: perf claims in PRs are anecdotal; a benchmark dir exists ([benchmark/](../../benchmark)) but (investigate) may not cover CRUD-at-scale baselines.
Deliverable: reproducible k6/autocannon scenarios (list with filters/appends, create with associations, sign-in), seeded datasets, one-command run, baseline report checked into docs.
Test plan: the rig *is* the test; validate stability across 3 runs <5% variance.
Rollout: docs + CI-optional job (manual trigger, like [manual-e2e.yml](../../.github/workflows/manual-e2e.yml)).
Interview story potential: "I built the measurement before the optimization" — the measure-first story.

## P4: Field-level encryption for designated fields (2–4 weeks)
Problem: compliance deployments want at-rest encryption for chosen columns beyond the existing AES encryptor's uses ([aes-encryptor.ts](../../packages/core/server/src/aes-encryptor.ts)).
Design checklist: new field type (follows [Pattern 17](../03-architecture-and-patterns/05-pattern-catalog.md#pattern-17-behavior-encapsulating-field-types) — the password field precedent); key rotation plan; filtering limitations (encrypted ⇒ no LIKE/sort — the UI must degrade honestly); migration path for existing plaintext columns (dual-read window).
Test plan: round-trip, rotation, filter-degradation UX, migration idempotency.
Blast radius: contained to new field type + migration tooling; zero change for non-users.
Open questions: KMS integration vs APP_KEY derivation.
Interview story potential: key rotation + dual-read migration = senior systems story.

## P5: v1→v2 client boundary linting + migration playbook (1 week)
Problem: the v1/v2 import direction rule is discipline-enforced ([AGENTS.md](../../AGENTS.md); [critique risk 5](../03-architecture-and-patterns/06-architecture-critique.md)).
Deliverable: ESLint no-restricted-imports (or boundary plugin) rule wired into `yarn lint`; violation inventory; a written migration playbook for one representative v1 block → v2 FlowModel.
Rejection risk: rule flagging legacy exceptions — needs an allowlist and maintainer buy-in; do the inventory first and share it as data.
Interview story potential: "I turned a convention into a CI-enforced architecture boundary."

## P6: End-to-end tenant-isolation test suite for multi-app (1–2 weeks)
Problem: sub-app isolation rests on Gateway routing ([gateway/index.ts#L424-L432](../../packages/core/server/src/gateway/index.ts#L424-L432)); a dedicated cross-tenant test suite (data, schema, uploads, workflows can't leak across apps) would pin it.
Design checklist: two sub-apps in one mock process; per-flow leak probes (list/get/upload URL guessing/workflow triggers); negative tests that *fail loudly* if isolation weakens.
Files: test-only (plugin-multi-app-manager `__tests__`), possibly test-harness helpers.
Blast radius: zero production code.
Interview story potential: "I wrote the isolation proof for a multi-tenant platform" — the tenancy interview question with receipts.

---

Rubric for all projects: a maintainer should be able to say yes/no to your RFC in 10 minutes (crisp problem, options considered, chosen tradeoff, rollback). If your RFC can't be skimmed that fast, the design isn't done.

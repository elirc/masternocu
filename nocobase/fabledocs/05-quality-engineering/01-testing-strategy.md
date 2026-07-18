# Testing Strategy

## The layers as actually built

| Layer | Tool | Boots | Catches | Cost |
| --- | --- | --- | --- | --- |
| Pure unit | Vitest | nothing | logic in parsers, guards, utils (e.g. [update-guard](../../packages/core/database/src/update-guard.ts), [filter-parser](../../packages/core/database/src/filter-parser.ts) suites in their `__tests__`) | ms |
| Integration (the workhorse) | Vitest + [createMockServer](../../packages/core/test/src/server/mock-server.ts#L344) | real Application + plugins + mock DB | middleware order, ACL, lifecycle, repository+SQL behavior | seconds each |
| E2E | Playwright ([playwright.config.ts](../../playwright.config.ts)) | full app + browser | schema-driven UI flows, regressions across the client/server contract | minutes |

The center of gravity is the integration layer — unusual vs typical webapp advice (mostly-unit), and *correct here*: the risky behavior lives in composition (toposorted middleware, plugin hooks, dynamic schemas), which unit tests can't see. `MockServer extends Application` ([mock-server.ts#L82](../../packages/core/test/src/server/mock-server.ts#L82)) is the enabling decision — say this in interviews when asked to defend a testing pyramid that isn't a pyramid.

## What belongs at each layer

- Unit: anything callable without an app — parsers, guards, calculators (workflow's [logicCalculate.ts](../../packages/plugins/@nocobase/plugin-workflow/src/server/logicCalculate.ts) has this shape).
- Integration: anything touching ctx, ACL, repository, events, migrations. Default here when unsure.
- E2E: only flows whose failure mode is *client/server contract drift* (schema renders wrong component, action button loses params). Not for logic coverage — too slow, too flaky-prone.
- Don't test: framework behavior (Koa routing), Sequelize itself, antd rendering — test *your configuration* of them.

## Isolation, fixtures, flake prevention

- Each test file boots its own MockServer with chosen plugins (`createMockServer({ plugins: [...] })` pattern — see any plugin's `__tests__`); DB state is per-file. **Server tests run sequentially** — parallel runs interfere (team rule, [AGENTS.md](../../AGENTS.md)); design tests to own their data, not to share seeds.
- Time: token expiry/session tests must fake time or shrink policy windows ([ticket 8](../06-contribution-practice/01-good-first-tickets.md#ticket-8-test-session-expiration-vs-token-expiration-separation)); never `sleep`-and-hope.
- Randomness/ids: assert shapes and invariants, not concrete auto-increment ids.
- Dialects: CI runs several databases; avoid raw SQL in tests, or gate by dialect the way source does ([Dispatcher.ts#L144-L146](../../packages/plugins/@nocobase/plugin-workflow/src/server/Dispatcher.ts#L144-L146)).
- Async: workflow tests must await the *durable state* (execution/job rows), not timers — poll or hook events, mirroring how the [dispatcher exposes state](../../packages/plugins/@nocobase/plugin-workflow/src/server/Dispatcher.ts#L136-L188).

## Commands

`yarn test <path>` for one file (`--run --reporter=verbose` for client tests), `yarn test:server` / `yarn test:client` for suites, `yarn e2e` for Playwright — all __inferred__ from [package.json](../../package.json).

## Interview angle

- "Describe your testing strategy" → the not-a-pyramid defense above, with the MockServer anchor.
- "How do you make integration tests non-flaky?" → own-your-data isolation + sequential DB tests + fake time + durable-state polling.
- "What would you not test?" → configuration-vs-framework distinction; interviewers reward knowing what *not* to spend on.

Drill: open two test files — one under [packages/core/database/src/\_\_tests\_\_](../../packages/core/database/src/__tests__) and one under [plugin-auth \_\_tests\_\_](../../packages/plugins/@nocobase/plugin-auth/src/server/__tests__) — and classify every `beforeEach` line as: boot, seed, or configuration. Self-grade — Strong: you can say which lines would break if tests ran in parallel.

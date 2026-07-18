# Frontend Framework Question Cards

Twelve cards on React 18 + the realities of a schema-driven UI. Anchored to the v1 client.

## Q1: Walk me through what happens between setState and pixels.
Round: frontend. Testing: render vs commit mental model.
Repo anchor: any block — e.g. state changes in providers around [BlockProvider.tsx#L99-L117](../../packages/core/client/src/block-provider/BlockProvider.tsx#L99-L117).
Junior: "React re-renders the component."
Mid: render phase (pure, interruptible) → diff → commit (DOM) → effects after paint; state placement controls how much re-renders.
Senior: interruptible rendering implications (don't mutate during render), why effects seeing old DOM is impossible but stale *closures* are.
Follow-ups: "Why is my effect seeing an old value?"
Drill: explain using a block's service update as the example.

## Q2: Context — when does it hurt, and what do you do about it?
Round: frontend. Repo anchor: layered request contexts with `__parent` chaining ([BlockProvider.tsx#L53-L117](../../packages/core/client/src/block-provider/BlockProvider.tsx#L53-L117)); memoized value at L109-L117.
Junior: "Context avoids prop drilling."
Mid: every consumer re-renders on value identity change; hence `useMemo` around the value; split contexts by change frequency.
Senior: context as *architecture* — this app nests request contexts so nested blocks (form in table row) resolve the nearest data scope, the same composition trick as Router; alternative (external stores/selectors) and when granular subscriptions win.
Drill: predict what re-renders when `service` resolves, from the dep array at L114.

## Q3: Why can a stale closure bug survive even correct dep arrays, and how does this repo dodge one class of them?
Round: frontend. Repo anchor: `useDataBlockRequestGetter` ([DataBlockRequestProvider.tsx#L277](../../packages/core/client/src/data-source/data-block/DataBlockRequestProvider.tsx#L277)) — handing out a getter instead of the object so callbacks read *current* state at call time.
Junior: "add it to the deps."
Mid: callbacks captured by long-lived subscribers keep old references; getter/ref pattern reads latest.
Senior: identity vs value staleness; when a getter hides a real dependency and breaks memoization contracts — the tradeoff of the trick.

## Q4: How would you build a page whose layout comes from a database?
Round: frontend/system. Repo anchor: [RemoteSchemaComponent](../../packages/core/client/src/schema-component/core/RemoteSchemaComponent.tsx#L54) fetching `uiSchemas:getJsonSchema`, components resolved by registered name.
Junior: "map over JSON and render components."
Mid: registry of allowed components (never eval), schema versioning, loading/error states, recursion for nested schemas.
Senior: failure modes — unknown component names at render time, schema/data skew after deploys, XSS discipline (schema is user data), and testing strategy (e2e over unit for contract drift).
This is the signature question this repo prepares you for — rehearse it aloud.

## Q5: Where do you put data-fetching state?
Round: frontend. Repo anchor: block-scoped services via `useDataBlockRequest` ([L247](../../packages/core/client/src/data-source/data-block/DataBlockRequestProvider.tsx#L247)) rather than one global store.
Junior: "Redux" (reflex).
Mid: server state ≠ UI state; per-block request objects with `{data, loading, refresh}`; cache keys and invalidation on mutation.
Senior: this app scopes server-state to *block* granularity because blocks are user-composed — global normalization would fight the product model. Matching state architecture to composition model is the senior point.

## Q6: How do you keep a large component library app's bundle sane?
Round: frontend. Repo anchor: lazy helpers exist in both runtimes ([client/src/lazy-helper](../../packages/core/client/src/lazy-helper), [flow-engine/src/lazy-helper.tsx](../../packages/core/flow-engine/src/lazy-helper.tsx)); single antd version pinned via resolutions ([package.json](../../package.json)).
Mid: route/block-level code splitting, dedup heavy deps, measure with an analyzer.
Senior: plugin architectures bundle-split along *plugin* lines; version pinning as the price of singletons (React, antd).

## Q7: Controlled forms at scale — why did this app pick Formily over vanilla React state?
Round: frontend. Repo anchor: `x-component`/`x-validator` in field uiSchemas ([users.ts#L42-L96](../../packages/plugins/@nocobase/plugin-users/src/server/collections/users.ts#L42-L96)).
Junior: useState per field.
Mid: hundreds of dynamic fields ⇒ per-field subscription model beats top-down re-renders; validation declared as data.
Senior: two sources of truth risk (observable form state vs React state), and why validators-as-data enables server-defined forms — the product requirement driving the tech choice. Generic transfer: react-hook-form's subscription model, same reasoning.

## Q8: Accessibility — what do you actually do, concretely?
Round: frontend. Repo anchor: team rule requiring ARIA/semantics/keyboard paths ([AGENTS.md](../../AGENTS.md)); antd v5 primitives as the baseline.
Mid: semantic elements first, ARIA to fill gaps, keyboard traps checked, focus management on dialogs, `role="alert"` for async errors ([ticket M8](../06-contribution-practice/02-mid-level-feature-tickets.md#ticket-m8-per-block-error-boundary-with-retry-client-v1)).
Senior: a11y in a *user-composed* UI — you can't audit pages that don't exist yet; the component registry is where a11y must be guaranteed.

## Q9: How do you test React components here — what's worth it?
Round: frontend. Repo anchor: client tests under [client/src/\_\_tests\_\_](../../packages/core/client/src/__tests__); Playwright e2e config at [root](../../playwright.config.ts).
Mid: behavior over implementation (testing-library idioms), mock at the APIClient boundary, e2e for schema-render contract.
Senior: in schema-driven UIs, unit-testing every block underdelivers — the risk is in schema↔component drift, hence e2e-weighted strategy ([testing strategy](../05-quality-engineering/01-testing-strategy.md)).

## Q10: What triggers unnecessary re-renders and how do you find them?
Round: frontend. Repo anchor: context value memoization ([BlockProvider.tsx#L109-L117](../../packages/core/client/src/block-provider/BlockProvider.tsx#L99-L117)).
Mid: unstable identities (objects/functions rebuilt per render) crossing memo boundaries; React Profiler to find, memo/useMemo/useCallback to fix — *after* measuring.
Senior: memoization as contract (deps honesty), and when restructuring (state colocation, children-as-props) beats memo calls.

## Q11: Two SPA runtimes are migrating side by side (v1 Formily, v2 FlowEngine). How do you keep that sane?
Round: frontend/architecture. Repo anchor: one-way import rule, v2 never imports v1 ([AGENTS.md](../../AGENTS.md)); [flow-engine](../../packages/core/flow-engine/src).
Mid: strangler-fig migration, boundary rules, shared design tokens.
Senior: enforce the boundary with tooling not discipline ([project P5](../06-contribution-practice/03-senior-build-projects.md#p5-v1v2-client-boundary-linting--migration-playbook-1-week)); define "done" per surface; resist rewriting v1 features in place.

## Q12: A block renders blank with a 200 response. Go.
Round: frontend/debugging. Repo anchor: the render pipeline of [Flow 3](../01-codebase-cartography/05-key-flows.md#flow-3-ui-page-render--schema-fetch-to-table-data-client-v1).
Mid: split schema-fetch vs data-fetch vs render: is the schema present (network), does the component name resolve (console), does data shape match (envelope `data` vs raw)?
Senior: names the class — interpretation-time failure — and the observability gap (server-healthy/UI-broken), proposing an error boundary + telemetry ([ticket M8](../06-contribution-practice/02-mid-level-feature-tickets.md#ticket-m8-per-block-error-boundary-with-retry-client-v1)).

Practice: cards 4, 7, 11 aloud in 90s each; card 12 as a 15-minute mock with a friend playing interviewer using the follow-up "what if only some users see it blank?" (answer through ACL field permissions).

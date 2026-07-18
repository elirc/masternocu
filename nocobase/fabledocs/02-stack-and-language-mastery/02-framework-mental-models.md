# Framework Mental Models

## Koa: ctx + composed middleware, nothing else

Koa's whole model: a request produces a `ctx`; an onion of `async (ctx, next) => {}` functions runs down then back up. Everything else (routing, body parsing, auth) is userland. This repo leans in: Application *is* Koa ([application.ts#L222](../../packages/core/server/src/application.ts#L222)), and its `app.use` accepts toposort options (`tag/before/after`) so plugins can insert middleware declaratively ([helper.ts#L69-L126](../../packages/core/server/src/helper.ts#L69), [Pattern 1](../03-architecture-and-patterns/05-pattern-catalog.md#pattern-1-toposorted-middleware-declarative-ordering)).

The onion's return path matters: `dataWrapping` wraps the response *after* `await next()` — downstream handlers set `ctx.body`, the wrapper envelopes it on the way back out ([helper.ts#L120-L122](../../packages/core/server/src/helper.ts#L120-L122)). Sharp edge: code after `await next()` runs when the response is already decided — too late to authenticate, right time to format/log.

Koa vs Express in one line you can say in interviews: Express passes `(req, res, next)` callbacks and mutates; Koa composes async functions over one ctx — errors propagate as rejections up the chain to one handler, instead of `next(err)` plumbing.

## React (client v1): schema in, components out

The v1 client renders **interpreted UI**: pages come from the server as Formily JSON schemas ([RemoteSchemaComponent.tsx#L54](../../packages/core/client/src/schema-component/core/RemoteSchemaComponent.tsx#L54)), where `x-component`/`x-decorator` names map to registered React components. Your mental model must therefore split into:

1. **Render model** (standard React 18): render = pure function of props/state; commit applies DOM; effects run after commit. State placement decides re-render blast radius.
2. **Interpretation model** (this repo's addition): the tree shape itself is data. Components are looked up by name at render time — a typo'd `x-component` fails at runtime, not compile time.

Real hook hygiene examples to study: the memoized context value in [BlockProvider.tsx#L109-L117](../../packages/core/client/src/block-provider/BlockProvider.tsx#L99-L117) — the `useMemo` dep array (L114) controls how far a `service` identity change ripples. Contexts here are layered (`__parent` chains, L103): a block reads its nearest request context, enabling nested blocks (form inside table row) — the same pattern as Router/Theme context nesting.

Data fetching: `useRequest`-style hooks wrap the APIClient; the block's `service` carries `{ data, loading, refresh }` ([useDataBlockRequest, DataBlockRequestProvider.tsx#L247](../../packages/core/client/src/data-source/data-block/DataBlockRequestProvider.tsx#L247)). Stale-closure hazard: callbacks capturing `service.data` from a previous render — prefer reading through the getter hook ([L277](../../packages/core/client/src/data-source/data-block/DataBlockRequestProvider.tsx#L277)), which exists precisely to dodge stale captures.

Client v2 (FlowEngine, [packages/core/flow-engine](../../packages/core/flow-engine/src)) replaces schema-interpretation with model-driven flows and its own reactivity (`reactive/` directory). For this curriculum: know it exists, know the one-way import rule (v1 may import v2; never the reverse — [AGENTS.md](../../AGENTS.md)), and don't mix idioms.

## Formily (the third framework)

Formily manages form state outside React state — fields are observable objects; React components subscribe. Consequence: form value changes don't re-render the page tree, only bound field components. Pitfall: mixing `useState` copies of form values with Formily state creates two sources of truth. When touching v1 forms, find the field's `uiSchema` (often defined server-side in the collection — [users.ts#L42-L59](../../packages/plugins/@nocobase/plugin-users/src/server/collections/users.ts#L42-L59)) before touching the component.

## Pitfall checklist

- [ ] Server: middleware assuming another middleware ran without declaring `after:` on it.
- [ ] React: context value objects rebuilt every render (missing `useMemo`) → child re-render storms.
- [ ] React: effect dependencies on unstable identities (`service` object instead of `service.data`).
- [ ] Schema UI: hardcoded English strings instead of the i18n template (`{{t("...")}}` in uiSchema).
- [ ] Ant Design: hand-rolling components antd v5 already ships (team rule: prefer antd + a11y — [AGENTS.md](../../AGENTS.md)).

## Drills

1. In [helper.ts#L69-L126](../../packages/core/server/src/helper.ts#L69), draw the onion: which middlewares do work on the way *out*? (dataWrapping; logger timing.)
2. Trace one `x-component` string from a stored schema to the React component registration that satisfies it (start at [schema-component](../../packages/core/client/src/schema-component)).
3. Break the `useMemo` at [BlockProvider.tsx#L114](../../packages/core/client/src/block-provider/BlockProvider.tsx#L114) mentally: list what re-renders per keystroke if the memo is removed.

## Interview angle

- "Koa vs Express" / "explain middleware" → [Flow 1](../01-codebase-cartography/05-key-flows.md) is your worked example.
- "Render vs commit; why is my context re-rendering everything" → [frontend cards Q1–Q5](../08-interview-prep/02-frontend-framework-questions.md).
- "Build a dynamic form engine" → this file + [Pattern 11](../03-architecture-and-patterns/05-pattern-catalog.md#pattern-11-metadata-driven-ui-schema-as-data).

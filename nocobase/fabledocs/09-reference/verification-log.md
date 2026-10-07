# Verification Log

Running log of what was actually inspected while authoring this curriculum. Anything not listed here should be treated as inferred.

**Authoring date:** 2026-07-11. **Working tree:** branch `main`, HEAD `283c0a96c2` ("fix(app): isolate cache Redis configuration (#10065)"), clean status. **Environment:** Windows 11, Node v22.16.0 (checked via `node -e "console.log(process.version)"`).

> **Status note (2026-10-06, frozen record).** The tables below are the 2026-07-11 authoring pass, kept as written. `283c0a96c2` is the **upstream NocoBase commit** the snapshot was taken from; it is not in this repository's history, which starts at a single snapshot commit — cite the snapshot, not that hash, when filing issues against this copy. A static re-check on 2026-10-06 (no installs, tests or servers) confirmed the anchors sampled from this table and the fast track still match: `Gateway` L98, `requestHandler` L413, `http.createServer` L772; `Application extends Koa` L222, `acl` getter L421, `loadCoreMigrations` L809, `upgrade` L1082, data-source middleware wiring L1332-L1340, `createMainDataSource` L1365; `PluginManager` L66 with `add`/`install`/`enable` at L370/L513/L556; ACL `getRole` L179, `can` L219, `middleware` L369; workflow `Dispatcher.trigger` L93, `saveEvent` L136, `triggerSync` L318; `MockServer` L82 and `createMockServer` L344. `packages/plugins/@nocobase` still holds 108 plugin directories.

## Commands run

| Command | Result |
| --- | --- |
| `ls` of repo root, `packages/`, `packages/core/`, `packages/plugins/@nocobase/` | 108 plugin dirs counted under `packages/plugins/@nocobase` |
| `cat package.json` (root) | scripts, workspaces `packages/*/*` and `packages/*/*/*`, AGPL-3.0, engines node>=18 |
| `git log --oneline -3` | HEAD 283c0a96c2 |
| Many `grep -n` / file reads listed below | line anchors confirmed |
| **Not run**: `yarn install`, `yarn dev`, `yarn test`, `yarn build`, any migration or e2e command | all such commands in these docs are marked `__inferred__` |

## Files read (sections) and what was confirmed

| File | Confirmed |
| --- | --- |
| `packages/core/server/src/gateway/index.ts` | `class Gateway` L98; `requestHandler` L413–466 (app-name resolution L424–432, storage/dist static serving); `http.createServer` L772; `listen` L811; static `requestHandlers` L838–850 |
| `packages/core/server/src/application.ts` | `class Application extends Koa` L222; `acl` getter L421; `loadCoreMigrations` L809–833 (three migrators); `upgrade` L1082–1096; init: PluginManager L1295, AuthManager L1306–1310 (X-Authenticator, default basic), auth resource L1314–1317, dataSourceManager middleware tags L1332–1340 (auth before default; validate-filter-params before auth; parseVariables/dataTemplate after acl); `registerMiddlewares` call L1348; `createMainDataSource` L1365–1381; `createDatabase` logging L1383+ |
| `packages/core/server/src/helper.ts` | `registerMiddlewares` L69; audit L78; logger L80; cors L82–90 (after bodyParser); bodyParser L94–104; getBearerToken L110; i18n L118; dataWrapping L120–122; dataSourceManager.middleware L124; extractClientIp L126 |
| `packages/core/server/src/plugin.ts` | lifecycle methods L119–131; `loadMigrations` L169–194 (beforeLoad/afterSync/afterLoad); `loadCollections` L196 |
| `packages/core/server/src/plugin-manager/plugin-manager.ts` | `class PluginManager` L66; `add` L370; `install` L513; `enable` L556; addByNpm/File/CompressedFileUrl L861–895 |
| `packages/core/resourcer/src/resourcer.ts` | toposort middlewares L173–178; `define` L212; pre-action handlers L278–292; `getResource` L298; `use` L323–328; `middleware` L330; `execute` L425 |
| `packages/core/data-source-manager/src/data-source.ts` | acl/resourceManager creation L67–82 (acl middleware tag 'acl' after ['auth'] L80–82); `middleware` L85–107 (compose + logging wrapper); `collectionToResourceMiddleware` L134–164 |
| `packages/core/data-source-manager/src/data-source-manager.ts` | `use` L88–90; `middleware` L92–106 |
| `packages/core/acl/src/acl.ts` | toposort middlewares L105–112; `getRole` L179; `can` L219; `middleware` L369–407 (role default 'anonymous' L375, nested resource name L379–388, ctx.can L390–397, ctx.permission L399–403); `getActionParams` L412 |
| `packages/core/auth/src/base/auth.ts` | `validateUsername` L69; token check/renewal L109–155 (sessionExpirationTime L155); `validate` default null L267–269; `signNewToken` L271–287 (jti, expiresIn); `signIn` L289–309 (401 NOT_EXIST_USER L298–303); `signOut` L311–320 (cache del + jwt.block) |
| `packages/plugins/@nocobase/plugin-auth/src/server/basic-auth.ts` | `validate` L28+; 400 missing input L37; 401 identical message L49/L55; PasswordField.verify L52–53; signup 403 L119 |
| `packages/core/database/src/repository.ts` | transaction builder L188–190; `create` L679–724 (UpdateGuard L689–695, validate L696, updateAssociations L706–709, afterCreateWithAssociations inside txn L711–721); `createMany` L732–744; `update` decorators L752–755 (@transaction @mustHaveFilter @injectTargetCollection); firstOrCreate L637–647; updateOrCreate L649+; find/eager loading L548–580 |
| `packages/core/database/src/update-guard.ts` | `class UpdateGuard` L23–29 (whiteList/blackList/associationKeysToBeUpdate); `sanitize` L112+ |
| `packages/core/database/src/collections & fields` | dir listing only |
| `packages/core/actions/src/actions/list.ts` | params L20; page/pageSize defaults L33; simplePaginate & estimated row count L37–58; findAndCount L79; `list` L99–107 |
| `packages/core/actions/src/actions/create.ts` | whitelist/blacklist/updateAssociationValues from params L13–17 |
| `packages/plugins/@nocobase/plugin-workflow/src/server/Plugin.ts` | dispatcher field L61; dispatch on start L177–191; triggers.register L291; event queue binding L451–452; `trigger` L505–511; `dispatch` L517; `createProcessor` L533 |
| `packages/plugins/@nocobase/plugin-workflow/src/server/Dispatcher.ts` | `trigger` L93–134 (ready guard L99–103, enabled L104–107, eventKey dedup L108–116, null context L117–120, sync branch L122–124); `saveEvent` L136–188 (single-flight, SQLite special case L144–146, eventQueue.publish L167); `triggerSync` L318; `createExecution` L385; `prepare` transaction note L451–480; `acquireExecution` L519; `acquireWithRetry` L562 |
| `packages/plugins/@nocobase/plugin-workflow/src/server/triggers/CollectionTrigger.ts` | transaction reuse L113; trigger calls L122–137; `on` L215 (db.on L239); `off` region L263; sync trigger with transaction L307–309 |
| `packages/core/test/src/server/mock-server.ts` | `MockServer extends Application` L82; `mockServer` L226; `createMockServer` L344 |
| `packages/core/sdk/src/APIClient.ts` | `class APIClient` L50; X-Role L90; X-Authenticator L93; Authorization Bearer L96; `interceptors` L151–152 |
| `packages/core/client/src/application/Application.tsx` | `class Application` L110; APIClient creation L147; RouterManager L160; renderComponent L220 |
| `packages/core/client/src/block-provider/BlockProvider.tsx` | BlockRequestContext_deprecated L53–62; parent context L103; provider L117; useBlockRequestContext L130; usage L304; `useDataBlockRequest` used at L99 |
| `packages/core/client/src/data-source/data-block/DataBlockRequestProvider.tsx` | `useDataBlockRequest` L247; getter L277; data L290 |
| `packages/core/client/src/schema-component/core/RemoteSchemaComponent.tsx` | `getProperties`/`getJsonSchema` switch L54 |
| `packages/plugins/@nocobase/plugin-ui-schema-storage/src/server/server.ts` | action names incl. getJsonSchema/getProperties L112 |
| `packages/plugins/@nocobase/plugin-users/src/server/collections/users.ts` | full file: collection def, unique username/email/phone, hidden password (type `password`), resetToken hidden+unique, migrationRules, uiSchema-in-field pattern |
| `.env.example` | APP_ENV production note; APP_PORT 13000; APP_KEY; API_BASE_PATH; LOGGER_*; CLUSTER_MODE; server running-mode comment |
| `.github/workflows/` | dir listing: nocobase-test-backend.yml, nocobase-test-frontend.yml, nocobase-test-windows.yml, manual-e2e.yml, build/release pipelines |
| `packages/plugins/@nocobase/plugin-auth/src/server/migrations/` | 4 migration files listed by name |
| `packages/core/flow-engine/src/` | dir listing only (FlowEngine, models, reactive, JSRunner, …) |
| `AGENTS.md` | team rules: two client runtimes + import direction, migrations policy, sequential server tests, i18n, commit conventions |

## Uncertainties / not covered

- No command from `package.json` was executed; dev-server behavior, test pass/fail status, and e2e are **unverified**.
- `plugin-workflow/Processor.ts` internals read only partially (via symbol grep); node-by-node execution semantics summarized from structure, labeled where uncertain.
- Down-migration/rollback practice: **investigate** — not confirmed either way.
- v2 client (`client-v2`, `flow-engine`) covered at directory/identity level only; no deep flow traced.
- Pro plugins (separate repos) not present locally; excluded.
- Sub-app proxying, telemetry, pub-sub-manager, snowflake-id internals: directory-level only.

Additions after this point are appended by section as files were authored.

- `packages/core/acl/src/allow-manager.ts` — public/allow-list mechanism, skim (registerAllowCondition usage confirmed via acl.ts L360–366).
- `.github/workflows/nocobase-test-backend.yml` — not opened; CI claims in docs limited to file names.

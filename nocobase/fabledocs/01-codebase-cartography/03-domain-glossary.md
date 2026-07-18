# Domain Glossary

The nouns this codebase thinks in. Confusions are flagged — several terms have near-synonyms that mean different things.

| Term | Meaning here | Code home |
| --- | --- | --- |
| **Collection** | A user- or plugin-defined table: name + fields + options. The central noun. | [database/src/collection.ts](../../packages/core/database/src/collection.ts); defined via `defineCollection` ([users.ts](../../packages/plugins/@nocobase/plugin-users/src/server/collections/users.ts#L12)) |
| **Field** | A column *plus* behavior (hashing, sequence, relation) *plus* optional `uiSchema`/`interface` for the UI. | [database/src/fields](../../packages/core/database/src/fields) |
| **Interface** (field interface) | The UI-facing field kind (`input`, `email`, `createdAt`) — not a TS interface. | `interface:` keys in collection defs ([users.ts#L36](../../packages/plugins/@nocobase/plugin-users/src/server/collections/users.ts#L36)) |
| **Repository** | The sanctioned data-access API over a collection's model (find/create/update/destroy with guards + transactions). | [database/src/repository.ts](../../packages/core/database/src/repository.ts#L679) |
| **Resource** | The HTTP-facing name in `/api/<resource>:<action>`; usually 1:1 with a collection, auto-defined if absent. | [resourcer/src/resource.ts](../../packages/core/resourcer/src/resource.ts), auto-define at [data-source.ts#L134-L164](../../packages/core/data-source-manager/src/data-source.ts#L134-L164) |
| **Action** | A named operation on a resource (`list`, `get`, `create`, custom ones). Confusion: also "actions" as UI buttons in the client. | [actions/src/actions](../../packages/core/actions/src/actions) |
| **Data source** | A database (main or attached external) with its own collections, ACL, resource manager. | [data-source-manager/src/data-source.ts](../../packages/core/data-source-manager/src/data-source.ts#L67-L82) |
| **Association / appends** | Relation between collections; `appends` param eager-loads them in reads. | [eager-loading](../../packages/core/database/src/eager-loading), [options-parser.ts](../../packages/core/database/src/options-parser.ts) |
| **UI schema** | The JSON tree describing a page/block/field UI; stored in DB, interpreted by the client. | [plugin-ui-schema-storage](../../packages/plugins/@nocobase/plugin-ui-schema-storage/src/server/server.ts#L112), [RemoteSchemaComponent](../../packages/core/client/src/schema-component/core/RemoteSchemaComponent.tsx#L54) |
| **Block** | A UI unit on a page (table, form, kanban) bound to a collection via providers. | [client/src/block-provider](../../packages/core/client/src/block-provider/BlockProvider.tsx) |
| **Plugin** | Unit of feature delivery, server and/or client halves, with lifecycle hooks. | [server/src/plugin.ts](../../packages/core/server/src/plugin.ts#L119-L131) |
| **Preset** | A curated plugin bundle. | [packages/presets](../../packages/presets) |
| **PM** | PluginManager (`yarn pm enable xxx`). | [plugin-manager.ts](../../packages/core/server/src/plugin-manager/plugin-manager.ts#L66) |
| **Role / strategy / snippet** | ACL role; its default rule set ("strategy"); named grant bundles ("snippets") for admin UI capabilities. | [acl/src](../../packages/core/acl/src), [snippet-manager.ts](../../packages/core/acl/src/snippet-manager.ts) |
| **Authenticator** | A configured sign-in method instance (basic, SMS, OIDC…), chosen per request by `X-Authenticator`. Confusion: *authentication* ≠ *authorization* (ACL). | [auth-manager.ts](../../packages/core/auth/src/auth-manager.ts), [application.ts#L1306-L1310](../../packages/core/server/src/application.ts#L1306-L1310) |
| **Workflow / trigger / node / instruction** | Automation graph; trigger starts it (collection event, schedule…); nodes execute instructions. | [plugin-workflow/src/server](../../packages/plugins/@nocobase/plugin-workflow/src/server) |
| **Execution / Job** | Durable run of a workflow; per-node result rows. The async state machine's persistence. | [Dispatcher.ts#L385](../../packages/plugins/@nocobase/plugin-workflow/src/server/Dispatcher.ts#L385), [Processor.ts](../../packages/plugins/@nocobase/plugin-workflow/src/server/Processor.ts) |
| **Sub-app / multi-app** | Additional Application instances behind one Gateway (tenancy model). | [gateway/index.ts#L424-L432](../../packages/core/server/src/gateway/index.ts#L424-L432), [plugin-multi-app-manager](../../packages/plugins/@nocobase/plugin-multi-app-manager) |
| **Main data source** | The app's own database, as opposed to attached ones. | [application.ts#L1365-L1381](../../packages/core/server/src/application.ts#L1365-L1381) |
| **FlowEngine / FlowModel** | The v2 client runtime's core (replaces Formily-schema-driven v1 rendering). | [flow-engine/src](../../packages/core/flow-engine/src) |
| **Gateway** | The raw HTTP layer before Koa; owns static files and app selection. Confusion: not an API gateway in the microservices sense. | [gateway/index.ts#L98](../../packages/core/server/src/gateway/index.ts#L98) |
| **dataWrapping** | The `{ data, meta }` response envelope middleware. | [helper.ts#L120-L122](../../packages/core/server/src/helper.ts#L120-L122) |

Near-synonym traps to rehearse: **collection vs resource vs model** (storage definition vs HTTP name vs Sequelize class); **action (server) vs action (UI button)**; **interface (field UI kind) vs TypeScript interface**; **authenticator vs auth middleware vs ACL**; **execution (workflow run) vs job (node result)**.

Drill: without looking, write the path a *collection* takes to become a *resource* with *actions* guarded by a *role*. Check against [Flow 1](05-key-flows.md).

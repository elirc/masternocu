# Security Checklist

Each risk class mapped to where this repo handles it (or where you must). Definitions inline — this is also interview vocabulary.

| Risk | What it is | Where it lives here | Status/notes |
| --- | --- | --- | --- |
| **Authorization gaps** | endpoint reachable without a `can` check | single ACL gate for all resources ([acl.ts#L369-L407](../../packages/core/acl/src/acl.ts#L369-L407)); every collection auto-exposed ([data-source.ts#L134-L164](../../packages/core/data-source-manager/src/data-source.ts#L134-L164)) | strong center, but default-open surface means role config is load-bearing — audit anonymous strategy per deployment |
| **IDOR** (Insecure Direct Object Reference — guessing ids of others' rows) | `get?filterByTk=7` returning someone else's record | row scoping merged by ACL into query params ([acl.ts#L412+](../../packages/core/acl/src/acl.ts#L412)); nested resource resolution ([L379-L388](../../packages/core/acl/src/acl.ts#L379-L388)) | test per collection with [recipe 4](02-writing-tests-here.md#recipe-4--row-scope-rejection-the-idor-test) |
| **Mass assignment** | client sets privileged columns | [UpdateGuard](../../packages/core/database/src/update-guard.ts#L23-L69) at the repository gate | holds only for repository-path writes; review raw model/query usage |
| **SQL injection** | client input concatenated into SQL | filter grammar parsed with operator allow-list ([filter-parser.ts](../../packages/core/database/src/filter-parser.ts)); params validated pre-auth ([application.ts#L1333](../../packages/core/server/src/application.ts#L1333)) | danger zone: any plugin using raw `sequelize.query` with interpolation ([kata 3](../04-code-reading-gym/04-review-katas.md#kata-3-perfplugin-reports-faster-totals)) |
| **XSS** | stored user content executing in browsers | uploaded-file headers hardened at the Gateway (`getStorageUploadSecurityHeaders`, [gateway/index.ts#L441-L443](../../packages/core/server/src/gateway/index.ts#L441-L450)); ui schemas are user-generated data rendered as UI — the interpreter must never eval strings into components | markdown/iframe/rich-text plugins are the audit surface (plugin-block-iframe, plugin-field-markdown-vditor) |
| **CSRF** | cross-site request forging using ambient cookies | auth is bearer-token via `Authorization` header ([APIClient.ts#L96](../../packages/core/sdk/src/APIClient.ts#L90-L96)), not cookies — largely neutralizes classic CSRF | any cookie-based sub-flow (SSO callbacks) needs its own review |
| **SSRF** (server fetching attacker-chosen URLs) | workflow HTTP-request nodes, custom-request action, webhook targets | plugin-action-custom-request, workflow request instruction | verify URL allow-listing/private-IP blocking before exposing to non-admin roles — **investigate**, treat as deployment hardening |
| **User enumeration** | error differences revealing account existence | identical 401s ([basic-auth.ts#L49-L56](../../packages/plugins/@nocobase/plugin-auth/src/server/basic-auth.ts#L49-L56)) | keep it that way in reviews |
| **Secrets at rest/in responses** | hashes, tokens, keys leaking | `hidden: true` fields ([users.ts#L86-L111](../../packages/plugins/@nocobase/plugin-users/src/server/collections/users.ts#L86-L111)); AES encryptor exists ([aes-encryptor.ts](../../packages/core/server/src/aes-encryptor.ts)); `APP_KEY` is the crypto root ([.env.example](../../.env.example)) | audit every new serialization path (export, logs, audit records) |
| **Token/session control** | stolen or immortal tokens | expiry + session age + jti blacklist ([auth.ts#L109-L155](../../packages/core/auth/src/base/auth.ts#L109-L155), [token-blacklist.ts](../../packages/plugins/@nocobase/plugin-auth/src/server/token-blacklist.ts)) | logout invalidates server-side ([auth.ts#L311-L320](../../packages/core/auth/src/base/auth.ts#L311-L320)) |
| **Uploads** | executable/HTML files served from your origin | storage path security headers at Gateway ([gateway/index.ts#L434-L450](../../packages/core/server/src/gateway/index.ts#L434-L450)); file-manager storage rules | verify content-type allow-lists per storage backend |
| **Supply chain** | malicious plugin/dependency code | runtime plugin install from npm/URL ([plugin-manager.ts#L861-L895](../../packages/core/server/src/plugin-manager/plugin-manager.ts#L861-L895)); CI dependency review workflow exists ([dependency-review.yml](../../.github/workflows/dependency-review.yml)) | plugin install rights = code execution rights; restrict to admins, prefer pinned sources |
| **Rate limiting / brute force** | credential stuffing sign-in | not observed in core sign-in path — **investigate** (may exist in a plugin or be a deployment concern) | put reverse-proxy limits on `auth:signIn` regardless |
| **Open redirects** | `?redirect=` to attacker sites post-login | SSO/OIDC callback plugins | check redirect allow-lists in idp/oauth plugins when touching them |

## Pre-merge security checklist (paste into PRs touching server code)

- [ ] New action/resource: which roles can reach it? What does **anonymous** get? (Prove with a test.)
- [ ] Any new query built from client params goes through filter-parser/options-parser — zero string-built SQL.
- [ ] Any new write path passes the repository (UpdateGuard) — no raw model writes with client values.
- [ ] Any new response path checked against hidden fields (create/list/get/export/logs).
- [ ] Errors identical for exists/doesn't-exist where enumeration matters.
- [ ] New secrets: encrypted at rest, absent from logs, one-time display ([kata 8](../04-code-reading-gym/04-review-katas.md#kata-8-featplugin-api-keys-show-key-after-creation)).
- [ ] New outbound fetches: URL validation, timeouts, private-network blocking.
- [ ] i18n keys, not string-built HTML, for user-visible messages.

Interview angle: "How do you secure a REST API?" — answer as this table's *rows*, each with a one-line mechanism, instead of reciting OWASP names. The IDOR row + recipe 4 test is the strongest 60 seconds you can give.

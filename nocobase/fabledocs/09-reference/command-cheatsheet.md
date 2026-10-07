# Command Cheatsheet

All commands read from [package.json](../../package.json) scripts and repo config. **None were executed during authoring** — every entry is __inferred__ unless marked otherwise. `nocobase-v1` is the in-repo CLI fronting most of these.

| Task | Command | Notes |
| --- | --- | --- |
| Install | `yarn install` | Node ≥18 (engines); postinstall runs CLI hook |
| Env setup | `cp .env.example .env` | keep `APP_ENV=development` locally (comment in .env.example) |
| Dev, full stack | `yarn dev` | rsbuild-based; app at :13000 |
| Dev, legacy bundler | `yarn dev:umi` | |
| Dev, server only | `yarn dev-server` | pair with a running client build |
| Dev, v2 client only | `yarn dev:client-v2` | |
| Production start | `yarn start` | build first |
| Build | `yarn build` (`yarn build:client-v2` for v2 only) | |
| Single test file | `yarn test <path>` | client tests: add `--run --reporter=verbose` ([AGENTS.md](../../AGENTS.md)) |
| Server test suite | `yarn test:server` (alias `yarn ts`) | **sequential only** — never parallelize |
| Client test suite | `yarn test:client` (alias `yarn tc`) | vitest, [vitest.config.mts](../../vitest.config.mts) |
| Coverage | `yarn test:server-coverage` / `yarn test:client-coverage` | |
| E2E | `yarn e2e` | Playwright, [playwright.config.ts](../../playwright.config.ts) |
| Lint all / fix touched | `yarn lint` / `yarn eslint --fix <files>` | run --fix before declaring work done (team rule) |
| Plugin manager | `yarn pm <enable|disable|add> <name>` | wraps `nocobase-v1 pm` |
| Upgrade + schema sync + migrations | `yarn nocobase upgrade` | additive schema changes need no migration files |
| Benchmarks / perf | `yarn benchmark` / `yarn perf` | internals not audited |
| Changelog | `yarn changelog` | auto-changelog |
| Release (maintainers) | `yarn release`, `yarn version:alpha` | lerna |
| Run an example | `yarn run:example <path>` | tsx runner |
| Docker | `docker-compose up` with root [docker-compose.yml](../../docker-compose.yml) | container start runs upgrade |
| Docs site | `yarn docs <cmd>` | separate workspace under `docs/` |

**Verified during authoring** (the only executed environment checks): `node --version` → v22.16.0; `git log` → HEAD `283c0a96c2` (the upstream commit the snapshot was taken from; this repository's own history is a single snapshot commit); directory listings and file reads per the [verification log](verification-log.md).

# Tooling & Build System

## The moving parts

| Tool | Role | Evidence |
| --- | --- | --- |
| Yarn workspaces | link ~140 packages by symlink; single lockfile | root [package.json](../../package.json) `workspaces` |
| Lerna | version/publish coordination (`yarn release`) | [lerna.json](../../lerna.json), `version:alpha`/`release` scripts |
| `nocobase-v1` CLI | fronts dev/build/test/pm commands | every root script; source in [packages/core/cli-v1](../../packages/core/cli-v1) |
| Rsbuild (default) / Umi (legacy) | client dev server + bundling | `dev` vs `dev:umi` scripts |
| Vitest | unit/integration tests | [vitest.config.mts](../../vitest.config.mts), `yarn test` |
| Playwright | e2e | [playwright.config.ts](../../playwright.config.ts), `yarn e2e` |
| ESLint + Prettier + commitlint + ghooks | style, commit conventions, pre-commit license headers | package.json `config.ghooks`, [commitlint.config.js](../../commitlint.config.js) |

## Monorepo resolution: the two facts that explain most weirdness

1. **Workspace symlinks**: `@nocobase/database` resolves to `packages/core/database` locally. Your edit is live everywhere instantly — and so is your bug. Blast radius of a core package edit = every plugin; check importers before changing exported behavior: `grep -rl "@nocobase/database" packages/plugins | wc -l`.
2. **`resolutions` force single versions** of react, antd, dayjs, react-router ([package.json](../../package.json)). Why: two React copies break hooks ("Invalid hook call"), two antd copies double the CSS. When adding a dependency that peers on React, verify it dedupes (`yarn why <pkg>` — __inferred__).

## Build boundaries

Each package builds separately (server: tsc-style transpile; client: bundler). Plugins declare externals — they consume `@nocobase/client`, react, antd from the host at runtime instead of bundling them. Consequence: a plugin using an API removed from core compiles fine in isolation and explodes at load time — integration tests, not builds, catch it. That's a transferable monorepo lesson: **the type-checker only guards edges it can see at compile time; runtime plugin loading reintroduces dynamic-linking failure modes** ([plugin-manager addByNpm/addByCompressedFileUrl](../../packages/core/server/src/plugin-manager/plugin-manager.ts#L861-L895) even installs plugins at runtime).

## Day-to-day workflow

```bash
yarn dev                      # __inferred__ — full stack at :13000
yarn test <file> --run        # vitest single file (client example adds --reporter=verbose)
yarn eslint --fix <files>     # before declaring done (team rule)
yarn pm enable <plugin>       # toggle features locally
yarn nocobase upgrade         # after pulling schema-affecting changes
```

Commits: Conventional Commits with scope — `fix(plugin-workflow): ...`, `feat(client): ...` ([AGENTS.md](../../AGENTS.md)); commitlint enforces it at commit time.

## Drills

1. Pick any plugin's `package.json` and classify each dependency: bundled, external-from-host, or dev-only. Verify one guess by finding where it's imported.
2. `yarn why antd` (__inferred__) — explain the output in two sentences.
3. Explain to a rubber duck why editing `packages/core/database/src/repository.ts` requires running plugin tests too, in symlink terms.

## Interview angle

- "Monorepo vs polyrepo — tradeoffs?" → symlinked instant propagation vs blast radius; resolutions vs version drift.
- "How does your team enforce quality gates?" → hooks + commitlint + multi-DB CI matrix ([04-runtime-and-tooling-map](../01-codebase-cartography/04-runtime-and-tooling-map.md)).
- "What breaks when two React versions load?" → [Q10](../08-interview-prep/01-js-ts-node-deep-dive.md#q10-module-systems-and-monorepos--how-does-a-workspace-package-resolve).

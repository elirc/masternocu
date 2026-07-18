# NocoBase Upskill Curriculum

A training lab built from this repository for one learner: a **junior fullstack JS engineer** (React/Node/TS CRUD experience) who wants to reach mid-level fast, build senior judgment, and pass interviews for mid-level fullstack roles.

Every page teaches two things at once:

1. **This codebase** — where things live, how its real flows work, with exact file/line anchors.
2. **The transferable skill** — why the pattern exists, its alternatives and failure modes, and how to talk about it in an interview.

## What this repo is (the 30-second identity)

NocoBase is an open-source, plugin-driven **no-code/low-code platform**: users define data collections (tables) and drag-and-drop UI at runtime, and the platform persists both the data model and the UI as data. The backend is a **Koa application** ([application.ts](../packages/core/server/src/application.ts#L222)) where every HTTP endpoint is a generic **resource action** (`/api/<collection>:<action>`) resolved by a resource manager ([resourcer.ts](../packages/core/resourcer/src/resourcer.ts#L330)) and executed against a Sequelize-backed **Repository** layer ([repository.ts](../packages/core/database/src/repository.ts#L679)). The frontend is React 18 + Ant Design 5, with two runtimes: legacy v1 (`@nocobase/client`, schema-driven via Formily) and v2 (`@nocobase/client-v2`, `FlowEngine`). Nearly all product functionality — auth, ACL, workflow, file storage, even the collection manager itself — ships as one of 100+ **plugins** under [packages/plugins/@nocobase](../packages/plugins/@nocobase), each with the same server lifecycle ([plugin.ts](../packages/core/server/src/plugin.ts#L119-L131)). It is a Lerna/Yarn workspaces monorepo of ~30 core packages plus plugins.

Why it's a great training lab: it contains, in one repo, a real HTTP pipeline, a real ORM abstraction with transactions and mass-assignment guards, a real RBAC authorization engine, a real async job system (workflow engine with queues and idempotent execution acquisition), a plugin architecture, migrations, i18n, multi-app tenancy, and three tiers of tests (unit, integration, Playwright e2e).

## Learning tracks

| Track | Directory | What you get |
| --- | --- | --- |
| Cartography | [01-codebase-cartography](01-codebase-cartography/README.md) | System map, reading order, glossary, 8 traced key flows |
| Stack mastery | [02-stack-and-language-mastery](02-stack-and-language-mastery/README.md) | Node/TS/React mental models anchored to real files |
| Architecture | [03-architecture-and-patterns](03-architecture-and-patterns/README.md) | Layers, persistence, auth, async, pattern catalog, critique |
| Reading gym | [04-code-reading-gym](04-code-reading-gym/README.md) | Annotation drills, trace tables, fake-code contrasts, review katas |
| Quality engineering | [05-quality-engineering](05-quality-engineering/README.md) | Testing, debugging, performance, security, observability |
| Contribution practice | [06-contribution-practice](06-contribution-practice/README.md) | Junior tickets → mid-level features → senior projects |
| Career | [07-career-and-collaboration](07-career-and-collaboration/README.md) | Review mindset, PRs/RFCs, maintainer communication |
| **Interview prep** | [08-interview-prep](08-interview-prep/README.md) | 50+ question cards (mostly repo-anchored), system design, STAR stories, cram plan |
| Reference | [09-reference](09-reference/) | Commands, risk register, rubrics, verification log |

## How to use it

- **One weekend** — [00-fast-track.md](00-fast-track.md). Run it, trace two flows, make one safe change, do one teach-back.
- **Two weeks** — Fast track, then [key flows](01-codebase-cartography/05-key-flows.md), [pattern catalog](03-architecture-and-patterns/05-pattern-catalog.md), 4 annotation drills, 2 junior tickets, and the [two-week cram plan](08-interview-prep/07-two-week-cram-plan.md) if interviewing.
- **Eight weeks** — All of tracks 01–05 in order, one mid-level ticket per week from track 06, one mock interview round per week from track 08.
- **Ongoing contributor** — Track 06 tickets and projects, with [07-career](07-career-and-collaboration/README.md) as your PR discipline.

### Recommended paths by profile

- **Brand-new junior**: 00 → 01 (all) → 02 → 04 (drills as you go) → one good-first ticket.
- **Junior who knows React/Node**: 00 → 01/05-key-flows → 03 (all) → 04 → 06 tickets.
- **Mid-level, new to this repo**: 00 → 01/01-system-map + 05-key-flows → 03/06-architecture-critique → 06/02 mid-level tickets.
- **Senior doing architecture review**: 01/01-system-map → 03/06-architecture-critique → [09-reference/risk-register.md](09-reference/risk-register.md).
- **Candidate with an interview in two weeks**: start at [08-interview-prep/07-two-week-cram-plan.md](08-interview-prep/07-two-week-cram-plan.md) — it schedules everything else.

## Conventions used throughout

- **File anchors**: `[file.ts](../relative/path.ts#L10-L20)` — every claim about this codebase points at real code. Line numbers were confirmed against the working tree at the date in the [verification log](09-reference/verification-log.md); if the repo has moved on, search for the named symbol.
- **Fake code is labeled**: any snippet not from this repo begins with `// Illustrative fake code: not from this repo`. Everything else is quoted from the repo.
- **Verified vs inferred commands**: `__verified__` means the command was actually run during authoring; `__inferred__` means it was read from `package.json`/CI config but not executed here.
- **Drills and self-grading**: most sections end with a drill and a Basic/Solid/Strong rubric. Grade yourself honestly — the rubric is the point, not the answer.
- **Uncertainty labels**: "investigate" or "possible risk" marks a suspicion, never a confirmed bug.
- **Interview angle**: sections flag where a concept maps to a standard interview question, with the junior/mid/senior answer contrast.

## Senior vocabulary (also interview vocabulary)

You will meet these terms defined in context: **invariant** (a condition the code assumes always holds), **boundary** (where one layer's responsibility ends), **contract** (the promised shape of inputs/outputs), **ownership** (which module is allowed to change a piece of state), **idempotency** (safe to run twice), **isolation** (one tenant/user/test can't see another's data), **authorization** (may this identity do this action — distinct from authentication), **consistency** (related writes land together or not at all), **blast radius** (how much breaks if this change is wrong), **migration/rollback**, **observability** (can you tell it broke from the outside). Interviewers for mid-level roles listen for exactly these words used correctly.

## The mindset ladder

- Junior asks: *"How do I make it work?"*
- Mid-level asks: *"Is this the right pattern? What does it cost?"*
- Senior asks: *"What does this commit us to, who pays the cost, and how do we reduce risk?"*

Mid-level interviews are testing whether you've moved from the first question to the second — and whether you can occasionally reach the third. This curriculum trains that transition on real code.

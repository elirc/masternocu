# Writing PRs & RFCs

## Commits

Conventional Commits with scope, enforced by commitlint ([commitlint.config.js](../../commitlint.config.js)): `fix(plugin-workflow): prevent duplicate executions on retry`, `feat(client): add per-block error boundary`, `test(database): pin mustHaveFilter behavior`. One logical change per commit; the subject states the *effect*, not the activity ("prevent X", not "update Dispatcher.ts").

## PR description template (use every time)

```markdown
## What
One paragraph: the behavior change, user-visible first.

## Why
The problem/issue link. For bugs: reproduction. For features: the use case.

## How tested
- [ ] `yarn test packages/.../x.test.ts` — new tests: <list them>
- Manual: <what you clicked/curled, on which DB dialect>

## Risks
Blast radius (which callers/plugins touched), behavioral contract changes,
migration implications (bucket + idempotency), rollback story.

## Follow-ups
Deliberately out of scope, with issue links if filed.
```

The Risks section is where mid-level shows. "Risks: none" on a PR touching [repository.ts](../../packages/core/database/src/repository.ts) tells a maintainer you haven't counted the 108 plugins downstream. Compare a real upstream example: HEAD commit `283c0a96c2` "fix(app): isolate cache Redis configuration (#10065)" — scoped fix, scope-named.

## When to RFC instead of PR

RFC first when: touching a public contract (API params, response envelope, plugin hooks), adding a dependency, any schema change beyond additive, anything cross-plugin, anything with a flag/rollout. PR directly when: bug fix with regression test, test-only, docs, single-plugin internal change.

## RFC template (tailored to this repo)

```markdown
# RFC: <title>

## Problem
What breaks/hurts today, with anchors (file:line) and, if possible, an issue link.

## Constraints
Which invariants must survive (e.g. "auth before ACL ordering", "repository is
the only write path", "v2 client must not import v1").

## Options
### A (recommended): ...
### B: ...
### Do nothing: what it costs
Each: behavior, migration path, blast radius, test strategy.

## Rollout & rollback
Flagged? Default? Bucketed migration? How do we retreat?

## Open questions
The 2–3 things you genuinely want maintainer input on.
```

Rejected-alternatives honesty is what makes an RFC credible — a document with one option is a sales pitch, not a design.

## Interview mapping

"Walk me through a PR you're proud of" — structure your answer exactly like the template: what/why/tested/risks. Interviewers recognize the discipline instantly. Practice: write the full PR description for [ticket 14](../06-contribution-practice/01-good-first-tickets.md#ticket-14-test-the-auth-before-acl-ordering) without writing the code; grade against the template.

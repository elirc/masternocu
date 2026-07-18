# Code Review Mindset

## The five layers (review in this order, comment in this order)

1. **Does it work?** — happy path, stated acceptance criteria.
2. **Is it correct?** — edge cases, error paths, concurrency across awaits, transaction boundaries.
3. **Will it stay correct?** — tests pinning the new invariants; will the next editor break it innocently?
4. **Does it fit?** — uses the repo's existing patterns ([catalog](../03-architecture-and-patterns/05-pattern-catalog.md)) instead of inventing parallel ones; right layer per the [ownership table](../03-architecture-and-patterns/01-boundaries-and-layers.md).
5. **Is it kind to future maintainers?** — names, comment-worthy constraints, no gratuitous cleverness.

Block on 1–2 and security; push on 3–4; suggest on 5. Mixing these tiers (blocking on naming while missing a transaction bug) is the most common junior-reviewer failure.

## Repo-specific checklist

- [ ] Server writes go through repositories; any raw model/SQL write flagged ([Pattern 4](../03-architecture-and-patterns/05-pattern-catalog.md#pattern-4-repository-over-raw-orm)).
- [ ] Multi-step writes thread `transaction` through options — look for a repository call inside a hook missing it.
- [ ] New listeners on `after*WithAssociations`: fast + in-process only ([repository.ts#L711-L721](../../packages/core/database/src/repository.ts#L711-L721)); heavy work deferred.
- [ ] New resource/action: ACL story stated in the PR; anonymous access considered.
- [ ] New middleware: `tag/before/after` declared, not implicit position ([Pattern 1](../03-architecture-and-patterns/05-pattern-catalog.md#pattern-1-toposorted-middleware-declarative-ordering)).
- [ ] Client strings i18n'd (both locales); antd v5 components; a11y attributes ([AGENTS.md](../../AGENTS.md)).
- [ ] No new `any`; no `void asyncCall()`; no async IIFE in handlers (house rules).
- [ ] Schema changes: additive (no migration needed) vs transforming (migration in correct bucket) identified explicitly.
- [ ] Tests exist at the right layer ([testing strategy](../05-quality-engineering/01-testing-strategy.md)); security-sensitive changes have the negative test.
- [ ] The [security pre-merge list](../05-quality-engineering/05-security-checklist.md#pre-merge-security-checklist-paste-into-prs-touching-server-code) for server-touching PRs.

## Comment language that works

Pattern: **observation → consequence → suggestion → openness.**

> This listener runs inside the create transaction (repository.ts#L711-721), so the SMTP timeout becomes lock-hold time under load. Could we publish to the event queue here instead? Happy to pair on it if the queue API is unfamiliar.

> `union` here lets the client widen the server's whitelist — I think we need `intersection` so client input can only narrow permissions. Test suggestion: assert a client-supplied extra field is stripped.

Anti-patterns: "why didn't you just…", unanchored taste ("I don't like this"), rewriting the PR in comments, and silence on the biggest risk because it's hard to phrase.

Practice ground: the [review katas](../04-code-reading-gym/04-review-katas.md) — write real comments for each, then compare with the expected findings.

Interview mapping: "How do you review code?" → the five layers, then *one concrete story* (a kata or real PR) where you caught a layer-2 issue kindly. "What do you do when the author disagrees?" → tier honesty: state whether it's blocking and why, offer the empirical test that would settle it.

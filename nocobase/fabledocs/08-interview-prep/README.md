# 08 — Interview Prep

Target: **mid-level fullstack JS/TS roles.** The premise of this track: you answer with evidence from a real production codebase instead of memorized trivia. Across these files there are ~55 question cards, and well over 60% are anchored to NocoBase code you have actually read.

## How mid-level loops are typically structured

1. **Screen** (30–45 min): JS/TS fundamentals + one small coding exercise → [01-js-ts-node-deep-dive.md](01-js-ts-node-deep-dive.md).
2. **Technical deep-dive** (60 min): "walk me through a system you know" → [key flows](../01-codebase-cartography/05-key-flows.md) + [architecture critique](../03-architecture-and-patterns/06-architecture-critique.md).
3. **Practical coding / debugging** (60 min): fix or extend unfamiliar code → [05-debugging-and-code-review-rounds.md](05-debugging-and-code-review-rounds.md).
4. **System design** (45–60 min): scoped for mid-level (they want structure, not novelty) → [04-system-design-from-this-repo.md](04-system-design-from-this-repo.md).
5. **Behavioral** (45 min): STAR stories with senior signals → [06-behavioral-star-stories.md](06-behavioral-star-stories.md).

Frontend and API/data question banks: [02](02-frontend-framework-questions.md) and [03](03-api-and-data-modeling-questions.md). Two weeks out? Go straight to the [cram plan](07-two-week-cram-plan.md).

## The golden rule

Every answer = **concrete example + tradeoff + failure mode.** Never a bare definition. "Idempotency means safe-to-repeat — for example, the workflow engine I studied claims executions by row acquisition so duplicate queue deliveries can't double-run, at the cost of a DB round-trip per claim; the failure mode it guards is at-least-once delivery." That sentence pattern, everywhere.

Using this repo as your portfolio: you may say "a large open-source low-code platform I've studied in depth" or name NocoBase. Studying deeply is legitimate interview material — just be precise about what you *studied* vs *shipped* (tickets from [06-contribution-practice](../06-contribution-practice/README.md) convert study into shipping).

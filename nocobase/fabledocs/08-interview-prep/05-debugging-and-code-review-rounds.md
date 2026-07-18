# Debugging & Code Review Rounds (Timed Simulations)

Seven timed simulations converted from earlier modules. Run them under real constraints: timer visible, narrate aloud continuously (interviewers grade the narration), no peeking at the source material until grading.

## Format

- Debugging rounds: 25 minutes — 5 to restate + plan, 15 to narrow aloud, 5 to state root cause + regression test.
- Review rounds: 20 minutes — read, then deliver findings verbally as if to the author, tiered Blocking/Important/Optional.
- Grade yourself with the rubric at the bottom *immediately* after, while the narration is fresh.

## Round D1 — "Workflow didn't fire" (from [scenario 2](../05-quality-engineering/03-systematic-debugging.md#scenario-2-workflow-doesnt-fire-when-a-record-is-created))

Interviewer setup: "A customer's on-create automation stopped running after they scaled to two instances. Nothing errors."
Interviewer follow-ups to simulate: "Logs show the event was received. Now what?" → (executions table: row exists, stuck queued) → "Why would no instance consume it?" (worker-mode `serving()` gating — [Plugin.ts#L451-L452](../../packages/plugins/@nocobase/plugin-workflow/src/server/Plugin.ts#L451-L452)).
Pass bar: you asked about the durable state (executions) before reading any code.

## Round D2 — "Session dies randomly" (from [scenario 5](../05-quality-engineering/03-systematic-debugging.md#scenario-5-login-works-in-postman-but-the-web-app-gets-401-after-a-while))

Follow-ups: "The token isn't expired per its `exp`." → session-age policy ([auth.ts#L155](../../packages/core/auth/src/base/auth.ts#L109-L155)). "Only one customer reports it." → they run a custom client that drops the `x-new-token` renewal header.
Pass bar: you enumerated the three distinct rejection reasons within the first five minutes.

## Round D3 — "Field vanishes" (from [scenario 1](../05-quality-engineering/03-systematic-debugging.md#scenario-1-my-new-field-saves-but-never-comes-back-in-the-api-response))

Follow-ups: "It's in the database." → read path: fields/appends params or hidden flag. "Only for the 'support' role." → ACL field permissions → UpdateGuard/whitelist chain.
Pass bar: your very first question was "is it in the DB?"

## Round D4 — "Deploy made lists slow" (from [scenario 4](../05-quality-engineering/03-systematic-debugging.md#scenario-4-list-endpoint-is-slow-on-one-big-collection))

Follow-ups: "SQL log shows 40 queries per request where there were 3." → appends/N+1 class, then "what changed in the deploy?" discipline (diff the schema/blocks, not vibes).
Pass bar: you asked for the SQL timing log before hypothesizing.

## Round R1 — The raw-SQL "optimization" ([kata 3](../04-code-reading-gym/04-review-katas.md#kata-3-perfplugin-reports-faster-totals))

Deliver the review aloud. Must land: SQL injection via concatenated filter (Blocking, said kindly), ACL bypass (Blocking), the redesign path offered. The empathy test: your opening sentence acknowledges the legitimate perf goal.

## Round R2 — The guard removal ([kata 5](../04-code-reading-gym/04-review-katas.md#kata-5-refactordatabase-simplify-create))

Must land: distinguishing "this changes a behavioral contract" from "I disagree stylistically"; naming non-HTTP callers (workflow instructions, sync) as the reason action-layer validation isn't equivalent; asking for the deprecation/benchmark path rather than just blocking.

## Round R3 — The whitelist union ([kata 6](../04-code-reading-gym/04-review-katas.md#kata-6-fixactions-let-clients-control-field-whitelist))

Must land: the one-word privilege escalation (union vs intersection), the property-based test suggestion, and — senior bonus — the generalization: "client input may narrow, never widen, server-granted capability."

## Grading rubric (all rounds)

| Dimension | Weak | Solid | Strong |
| --- | --- | --- | --- |
| Structure | jumps to code | states plan, splits the system | plan names the *cheapest discriminating probe* first |
| Narration | silent stretches | continuous, legible reasoning | narrates dead ends gracefully ("ruled out X because Y") |
| Evidence | guesses | cites observable signals (logs, rows, headers) | asks for exactly the signal that halves the space |
| Landing | fix without cause | root cause + fix | + regression test + the invariant sentence |
| (Review) tiering | style-blocks | correct Blocking/Important split | offers the path forward for every Blocking item |

Do D1 and R1 in week one of the [cram plan](07-two-week-cram-plan.md); repeat the weakest one in week two.

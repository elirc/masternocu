# Learning Rubrics

Observable behaviors, not vibes. Self-assess monthly; the **Interview-ready** column is the bar for saying "yes, I can discuss this in a loop."

| Skill | Junior (observable) | Mid (observable) | Senior (observable) | Interview-ready when… |
| --- | --- | --- | --- | --- |
| Codebase navigation | finds a named symbol with grep | given a *behavior*, finds the owning layer in <15 min using the [ownership map](../01-codebase-cartography/01-system-map.md#ownership-map) | predicts where code will be before looking; notices what's *missing* | you can trace an unseen endpoint end-to-end aloud in 10 min |
| Request pipeline | names the middleware in order | explains why auth precedes ACL and what each tag guarantees | can design the toposort scheme and its failure modes | you can draw [Flow 1](../01-codebase-cartography/05-key-flows.md) from memory |
| Persistence | CRUD via repository | threads transactions correctly through hooks; writes a migration in the right bucket | designs expand-contract migrations; argues listener-in-txn tradeoffs | you answer [API Q8/Q9](../08-interview-prep/03-api-and-data-modeling-questions.md) with anchors |
| AuthN/AuthZ | distinguishes 401/403 | writes the IDOR test unprompted ([recipe 4](../05-quality-engineering/02-writing-tests-here.md#recipe-4--row-scope-rejection-the-idor-test)) | audits a new endpoint's full gauntlet incl. anonymous surface | 60-second IDOR answer with a mechanism, not a slogan |
| Async/reliability | uses a queue API | explains dedup, claims, at-least-once; knows where events drop | designs outbox vs sweep with cost argument | you tell the [Flow 5](../01-codebase-cartography/05-key-flows.md#flow-5-async-work--collection-event--workflow-execution) crash story without notes |
| Testing | writes a happy-path test | picks the right layer; owns test data; fakes time | designs the harness; argues fidelity-vs-speed | you defend the not-a-pyramid strategy in 90s |
| Debugging | reproduces and reads stack traces | binary-searches layers; states hypotheses | picks the cheapest discriminating probe; adds the regression test unasked | you pass rounds [D1–D4](../08-interview-prep/05-debugging-and-code-review-rounds.md) at Solid |
| Code review | spots bugs in small diffs | tiers findings; reviews for invariants; kind specific comments | catches contract changes disguised as refactors ([kata 5](../04-code-reading-gym/04-review-katas.md#kata-5-refactordatabase-simplify-create)) | R1–R3 at Solid, incl. the empathy test |
| Performance | notices "it's slow" | reads SQL logs; names the dominant cost; knows N+1/appends/COUNT classes | builds baselines; knows when to stop | you narrate scenario 4 with measure-first ordering |
| Communication | asks questions with context | PRs follow what/why/tested/risks; design notes before mid tickets | RFCs a stranger can decide on in 10 min | 3 STAR stories <2 min each, impact-final |

## Self-assessment protocol

For each row, don't ask "do I know this?" — perform the *interview-ready* action cold and grade the artifact. Keep the artifacts (recordings, traces, notes); they're both your progress log and your evidence bank for [behavioral stories](../08-interview-prep/06-behavioral-star-stories.md).

Mindset calibration (from the [root README](../README.md#the-mindset-ladder)): if your notes are full of "how do I make it work," you're operating junior; when they fill with "is this the right pattern and what does it cost," you're operating mid; when they fill with "what does this commit us to and who pays," you're borrowing senior judgment — which is exactly what mid-level interviews want to see glimpses of.

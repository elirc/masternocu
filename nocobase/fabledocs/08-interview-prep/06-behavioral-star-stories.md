# Behavioral STAR Story Worksheets

Nine worksheets. Sources: tickets/projects from [06-contribution-practice](../06-contribution-practice/README.md) (do them and the stories become literally true) plus the study of this repo itself. Fill Situation/Task/Action/Result in your own words — the scaffolding below gives the senior-signal details to make sure you hit. Rehearsal check for all: under 2 minutes, concrete, ends with impact.

## Story 1: Learning a huge unfamiliar codebase fast
Prompts: "How do you ramp up?" / "Tell me about learning something complex."
Source: this curriculum's Phase-1 method on a ~140-package monorepo.
Action beats: entry-point-first procedure (gateway → pipeline → repository), traced 8 flows with file anchors, wrote the map as docs.
Senior signals: a *repeatable procedure*, verified claims against code before trusting docs, produced artifacts others can use.
Evidence to cite: your key-flow trace notes; the system map.
Resume bullet: "Reverse-engineered a 100+-plugin open-source platform (Koa/React/Sequelize), documenting its request pipeline, RBAC, and async job engine."

## Story 2: Pinning a security invariant with a test
Prompts: "A time you improved quality" / "Security you're proud of."
Source: [ticket 14](../06-contribution-practice/01-good-first-tickets.md#ticket-14-test-the-auth-before-acl-ordering) (auth-before-ACL ordering) or [ticket 3](../06-contribution-practice/01-good-first-tickets.md#ticket-3-test-enumeration-safe-sign-in-errors) (enumeration-safe errors).
Senior signals: identified that the invariant lived in *middleware ordering config*, not code logic; wrote the test that fails if ordering regresses.
Result shape: "the property is now enforced by CI, not tribal knowledge."

## Story 3: Debugging across layers
Prompts: "Hardest bug" / "Walk me through your debugging."
Source: run [debugging scenario 1 or 2](../05-quality-engineering/03-systematic-debugging.md) on a live instance and narrate what you actually found.
Senior signals: durable-state-first narrowing; cheapest discriminating probe; regression test at the end.
Trap to avoid: don't tell it as "I knew immediately" — interviewers trust the method, not the heroics.

## Story 4: Technical tradeoff decision
Prompts: "A decision with competing options."
Source: the design note from [ticket M9](../06-contribution-practice/02-mid-level-feature-tickets.md#ticket-m9-auth-event-webhooks) (webhooks: new subsystem vs extend workflow) — especially if your conclusion was "don't build it separately."
Senior signals: you compared against an existing mechanism, chose less code, documented the rejected option.
Resume bullet: "Authored design notes comparing delivery-guarantee options (outbox vs recovery sweep) for an event pipeline."

## Story 5: Performance investigation
Prompts: "Made something faster?"
Source: the SQL-log query inventory drill ([performance thinking](../05-quality-engineering/04-performance-thinking.md)) or [project P3](../06-contribution-practice/03-senior-build-projects.md#p3-load-test-rig--performance-baseline-for-core-crud-1-week).
Senior signals: measured before touching; attributed wall time to named statements; knew when to stop.
Result shape: numbers ("COUNT was 87% of latency; the estimated-count path cut p95 from Xms to Yms" — only claim numbers you actually produced).

## Story 6: Handling ambiguity
Prompts: "Task with unclear requirements."
Source: any mid-level ticket's design-note phase — e.g. [M6 cursor pagination](../06-contribution-practice/02-mid-level-feature-tickets.md#ticket-m6-userslist-cursor-pagination-option): you discovered cursor-builder already existed and had to define scope against it.
Senior signals: converted ambiguity into a written list of decisions-needed; got cheap answers (code archaeology, maintainer issue) before building.

## Story 7: Disagreement handled well
Prompts: "Disagreed with a senior/maintainer."
Source: real review exchange on any submitted ticket; or honestly framed as the [kata 8 both-sides exercise](../06-contribution-practice/04-refactor-and-design-katas.md#kata-8-review-the-flawed-pr-then-defend-the-verdict).
Senior signals: the 5-step script from [maintainer communication](../07-career-and-collaboration/03-maintainer-communication.md#respectful-disagreement-the-script); pre-committed to the experiment's result.
Trap: pick a story where you were *partly wrong* — full-vindication stories read as ego.

## Story 8: A mistake and what changed
Prompts: "Tell me about a mistake."
Source: genuine — e.g., a wrong assumption you logged during this study (your pause-and-predict misses are a mine for this), or a real bug you shipped elsewhere told with this repo's vocabulary (blast radius, missing regression test).
Senior signals: the mistake's *system* fix (checklist/test/tooling), not "I'll be more careful."

## Story 9: Helping someone else level up
Prompts: "Mentorship / leadership without authority."
Source: teach-backs — you explained the request pipeline or async engine to a peer using your own docs; or your improved [plugin-hello ticket](../06-contribution-practice/01-good-first-tickets.md#ticket-11-improve-plugin-hello-as-a-learning-artifact).
Senior signals: you built a reusable artifact rather than a one-off explanation; you checked their understanding with a drill, not a nod.

---

## Prompt → story map (fill the gaps with your real history)

| Common prompt | Primary | Backup |
| --- | --- | --- |
| Ramp-up / complexity | 1 | 6 |
| Quality/security | 2 | 5 |
| Hardest bug | 3 | 5 |
| Tradeoff | 4 | 6 |
| Conflict | 7 | 4 |
| Mistake | 8 | 3 |
| Leadership | 9 | 1 |
| Ambiguity | 6 | 4 |

Rehearse three per day during the [cram plan](07-two-week-cram-plan.md); record story 1 and 3 and listen back — cut every sentence that doesn't carry situation, action, or impact.

# Two-Week Cram Plan

Assumes ~2.5 focused hours/day (more on weekends), an interview at the end of week 2, and that you've at least done the [fast track](../00-fast-track.md). Everything cites its source file; nothing here is new material.

## Week 1 — Build the evidence base

**Day 1** — Trace Flows 1 and 2 aloud with code open ([key flows](../01-codebase-cartography/05-key-flows.md)). Cards: [JS/TS Q5, Q6, Q9](01-js-ts-node-deep-dive.md). Rehearse [story 1](06-behavioral-star-stories.md#story-1-learning-a-huge-unfamiliar-codebase-fast).
**Day 2** — Flow 4 (persistence) + [annotation drill 1](../04-code-reading-gym/01-annotation-drills.md#drill-1--repositorycreate). Cards: Q4, Q8, Q14. Story 2 draft.
**Day 3** — Flow 5 (async) + drills 3–4. Cards: Q1, Q2, Q3. This is the heaviest day; the async material is your differentiator.
**Day 4** — AuthZ deep-dive: [03-validation-auth-and-permissions](../03-architecture-and-patterns/03-validation-auth-and-permissions.md). API cards [Q3, Q4, Q6](03-api-and-data-modeling-questions.md). Story 3: actually run [debugging scenario 2](../05-quality-engineering/03-systematic-debugging.md#scenario-2-workflow-doesnt-fire-when-a-record-is-created) narrowing on paper.
**Day 5** — Timed round [D1](05-debugging-and-code-review-rounds.md#round-d1--workflow-didnt-fire-from-scenario-2) + review round [R1](05-debugging-and-code-review-rounds.md#round-r1--the-raw-sql-optimization-kata-3). Grade honestly with the rubric.
**Day 6 (weekend)** — Full mock system design, 35 min alone: [04-system-design-from-this-repo](04-system-design-from-this-repo.md) protocol. Then read the reveal sections and log every gap. Frontend cards [Q4, Q7, Q12](02-frontend-framework-questions.md).
**Day 7 — Checkpoint** — Self-assess against the [learning rubrics](../09-reference/learning-rubrics.md) interview-ready column. Red flags to fix in week 2: any card where you gave a definition without an example; any silence >20s in the timed rounds; any STAR story over 2 minutes.

## Week 2 — Sharpen and simulate

**Day 8** — Weakest 6 cards from week 1, re-done aloud. API cards Q9, Q10, Q13. Story 4 + 7 drafts.
**Day 9** — Frontend day: cards Q1–Q3, Q5, Q10; re-trace Flow 3. If the role is backend-lean, swap for API cards Q1, Q2, Q11.
**Day 10** — Timed rounds [D2](05-debugging-and-code-review-rounds.md#round-d2--session-dies-randomly-from-scenario-5) + [R3](05-debugging-and-code-review-rounds.md#round-r3--the-whitelist-union-kata-6). Rehearse stories 3, 7, 8 back-to-back (conflict/mistake questions cluster).
**Day 11** — System design variation prompts 1 and 3 ([multi-tenancy, 10× reads](04-system-design-from-this-repo.md#variation-prompts-practice-each-for-10-minutes-aloud)), 10 minutes each aloud. Vocabulary sweep: say one crisp sentence each for invariant, idempotency, blast radius, boundary, consistency, observability — with this repo's example.
**Day 12** — Full loop simulation with a friend or recorder: 10-min "walk me through a system you know" (your Flow 1+5 narrative) + one timed debugging round + 3 STAR stories. Watch/listen back once.
**Day 13** — Light day. Re-read [architecture critique](../03-architecture-and-patterns/06-architecture-critique.md) (your "opinions" bank) and the [README golden rule](README.md#the-golden-rule). Pick your 3 default stories and 2 default systems examples; write them on an index card.
**Day 14 — Interview eve** — No new material. One easy timed round for confidence (repeat your best one). Sleep.

## Daily invariants (every day, 15 min total)

- One teach-back: explain any one anchor file to an empty room in 90 seconds.
- One golden-rule rep: take any definition you used today and upgrade it to example + tradeoff + failure mode.

## Day-7 and Day-14 self-assessment checklist

- [ ] I can draw the request pipeline from memory with auth/ACL placement and say *why* the order matters.
- [ ] I can tell the async story (dedup → durable execution → claim → recovery) without notes.
- [ ] Every vocabulary word on Day 11's list has a repo-anchored sentence.
- [ ] Three STAR stories under 2 minutes each, ending in impact.
- [ ] In timed rounds I state a plan before touching "code."
- [ ] I have one honest "what I'd improve in this system" answer ([critique](../03-architecture-and-patterns/06-architecture-critique.md) risks 1–3) and one "strongest design I've seen" answer (pattern 1, 10, or 15).

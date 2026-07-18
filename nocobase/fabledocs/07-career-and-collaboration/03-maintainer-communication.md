# Maintainer Communication

Open-source maintainers optimize for signal per minute. Every template below front-loads what they need to act.

## Asking a question (without outsourcing thinking)

```markdown
**Goal**: I'm trying to <outcome>.
**What I've found**: <files/anchors read; what they told me>.
**Where I'm stuck**: <the specific gap — one sentence>.
**My current best guess**: <hypothesis> — is that right, or am I missing a mechanism?
```

The last line matters: a guess (even wrong) proves you did the work and gives the maintainer a one-word answer path ("yes" / "no, look at X"). Never ask what a grep would answer; always ask when a day of reading hasn't resolved *intent* ("is this ordering deliberate?").

## Reporting a bug

```markdown
**Version/commit**: <e.g. main@283c0a96c2>, DB dialect, Node version.
**Repro** (minimal): steps or a failing test file — a `createMockServer` test is the gold standard.
**Expected / Actual**: one line each.
**Suspected cause**: <anchor> — labeled as suspicion.
**Workaround**: if found.
```

A failing test attached to a bug report is the single most-loved artifact in OSS. You know the harness ([mock-server](../../packages/core/test/src/server/mock-server.ts#L344)) — use it.

## Proposing a feature

Issue first, RFC if warranted ([template](02-writing-prs-and-rfcs.md#rfc-template-tailored-to-this-repo)). Include: the use case (not the solution), why existing plugins don't cover it (name the ones you checked — e.g. "plugin-verification handles OTP but not lockout"), and your willingness to build it. Expect and welcome "this belongs in a plugin, not core" — that's the architecture working.

## Responding to review

- Every comment gets a response: change, or a reasoned "kept as-is because X — happy to change if you disagree."
- Push back with evidence, not endurance: "I benchmarked both; the map lookup is 40ns vs 2µs" ends debates kindly.
- When wrong, say so fast: "Good catch — fixed in <commit>, added a test so it can't recur."
- Batch your fixes into clearly named commits; don't force-push away the review context mid-review.

## Respectful disagreement (the script)

1. Restate their position so they'd endorse the restatement. 2. Name the shared goal. 3. Present the evidence for your view. 4. Propose the cheap experiment that would settle it. 5. Pre-commit to the result. This script is also verbatim a strong answer to the "disagreement with a senior engineer" behavioral question ([STAR story 7](../08-interview-prep/06-behavioral-star-stories.md)).

## Triage etiquette for this repo

Check existing issues before filing; search both the plugin name and the symptom. Note the dual-license context ([LICENSE](../../LICENSE.txt); pro plugins live out-of-repo) — features touching commercial-plugin territory may be declined regardless of quality; ask early.

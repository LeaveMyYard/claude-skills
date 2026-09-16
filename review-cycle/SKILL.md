---
name: review-cycle
description: Drive a PR to merge through an author/reviewer subagent loop — an independent reviewer agent posts a severity-tagged review as a PR comment, the author agent evaluates and responds or fixes, repeat until clean, then merge on green CI. Use after a subagent has opened a PR, or when asked to review-and-merge, run the review cycle, or take a PR to merge in an agentic flow.
---

# Review cycle

Two subagents, reused across rounds: one **author** (the agent that wrote the PR)
and one **reviewer** (independent). They alternate until the review is clean,
then the PR merges on green CI.

Reuse matters. Spawn each agent once and continue it with `SendMessage` for every
subsequent round, so neither rebuilds its understanding of the change from
scratch. A fresh reviewer each round re-reads the whole diff and re-litigates
settled points; a fresh author has to relearn its own PR.

## The loop

1. **Author** opens the PR **as a draft** (`gh pr create --draft`). (Usually already
   done by the time this skill runs; if the PR is not a draft, convert it with
   `gh pr ready --undo <n>` before the first review round.)
2. **Reviewer** reviews the diff and posts the review as a PR comment.
3. If there are findings, the **author** evaluates each one and either fixes it or
   replies saying why not — as a PR comment.
4. **Reviewer** re-reviews, seeing its previous round and the author's responses.
5. Repeat from 3 until the reviewer signs off.
6. **Mark the PR ready** (`gh pr ready <n>`). CI runs once, on the reviewed head.
   Then VERIFY a run actually started for that head (`gh run list --branch <head>`):
   the `ready_for_review` run is often skipped or cancelled by the concurrency group.
   If only skipped draft-time runs exist, `gh pr close <n> && gh pr reopen <n>` (or
   `gh workflow run`). Never merge on skipped checks — they read as green but are not.
7. Merge on green CI.

## Draft PRs and CI

Every PR stays a **draft** until the reviewer has signed off. Pipelines are gated
to skip draft PRs (operator rule, 2026-09-13), so a review round costs no CI
minutes. Never mark a PR ready "to see CI" mid-review; the local gates are the
proof during the loop. `gh pr ready` happens exactly once, after sign-off, and a
push after that point sends the PR back to draft and to the reviewer.

## Gate economy (operator rule, 2026-09-16)

Running the full suite three times per round (author, reviewer, CI) was the
largest avoidable cost, so the gates are split:

- **The author** runs the full gate set once, at the frozen head it hands to the
  reviewer (tests, type-check, lint, format, migrations check, size and import
  guards), and pastes the numbers in its PR comment.
- **The reviewer** runs the static gates (type-check, lint, format, size and
  import guards, migrations check) plus the **targeted** tests for the changed
  paths, and reproduces any mutation or failure claim it relies on. It does
  **not** rerun the full suite.
- **CI on a clean machine**, at readiness, is the full-suite proof.
- Do not re-gate because the base branch moved, unless the move touches the PR's
  own paths. A docs-only merge on the base never requires it.
- Give each checkout a private build directory (for Rust, `CARGO_TARGET_DIR`): a
  shared one has served a stale binary and produced a false pass.

## Risk tiers and models (operator rule, 2026-09-16)

Pick the tier when the PR opens and state it in the PR body. The orchestrator may
raise it; nobody lowers it mid-cycle.

| Tier | What it covers | Author | Reviewer | Rounds |
|---|---|---|---|---|
| **Safety-critical** | anything that can lose data, re-run completed work, bypass a lock or fence, or silently fabricate evidence | `opus` | `sonnet`, then **one final `fable` pass** after sign-off | full cycle to sign-off |
| **Normal** | ordinary features and fixes | `sonnet` | `sonnet` | one review; the re-review checks **only the fix diff**, unless the fix introduces something new |
| **Docs** | documentation-only PRs | `sonnet` | `sonnet` | at most two rounds; Low and NIT are recorded, never iterated on |

A `fable` final-pass finding of High or above goes back through the same author
and the same `sonnet` reviewer before the PR proceeds. The `fable` pass is one
review, not a second loop. Pass the model explicitly on every agent spawn; never
rely on inheritance.

If agents are organised under a lane lead, the lead runs on `sonnet` and only
orchestrates: it never writes or reviews code. It exists so the root
orchestrator's context is not spent relaying routine round traffic.

## Reporting

Agents report in a fixed shape, ten lines at most, and only on events that need
the next actor: a frozen head, a verdict, a blocker, or a decision.

```
PR | head | verdict | counts B/H/M/L/N | gates (one line) | blockers | needs
```

Rules live in this skill and in the repository's process documents; messages
cite them instead of restating them. Filter tool output before quoting it.

## The reviewer

Spawn it as an independent subagent — it must not inherit the author's context,
or it will accept the author's framing along with it.

It checks for:

- **Bugs** — correctness, edge cases, error handling, concurrency, data loss.
- **Test coverage** — is the new behaviour actually tested, and would the tests
  fail without the change?
- **DRY** — duplicated logic that should be shared.
- **SOLID** — responsibilities, coupling, substitutability.
- **YAGNI** — speculative generality, unused abstraction, config nobody sets.
- **KISS** — complexity that does not earn its place.

Every finding carries a severity:

| Severity | Meaning |
|---|---|
| **Blocker** | Must not merge. Correctness, data loss, security, breaks a contract. |
| **High** | Should fix before merge. Real bug or a significant design problem. |
| **Medium** | Fix unless there is a reason not to. |
| **Low** | Worth doing, not worth blocking on. |
| **NIT** | Taste. Author may decline freely. |

The review is posted as a **PR comment** and **must start with the header
`REVIEWER AGENT`**. Findings should name file and line, state the problem
concretely, and say what would go wrong — not just cite a principle.

If there is nothing left to raise, the reviewer says so explicitly. Silence is
not a sign-off, and neither is a review made only of NITs with no verdict.

## The author

The author does **not** simply comply. It evaluates each finding and decides:

- **Agrees** → fix it, and say so.
- **Disagrees** → reply with the reasoning, in a PR comment. A reviewer can be
  wrong about intent, miss context in code it did not write, or propose a change
  that breaks something it has not read.

Reflexive agreement defeats the point of the cycle: it turns review into a second
author. A finding declined with a real reason is a good outcome.

Author replies also go on the PR as comments, so the disagreement and its
resolution are on the record next to the code.

## Merging

Merge when the reviewer has signed off, the PR has been marked ready, and the CI
run on that head is green. Refactoring PRs additionally wait for the operator's
word when the operator has asked to review them personally; everything else
merges on reviewer approval plus green CI. A PR whose point is to carry git
history across repos (moves, subtree adds) is merged with a merge commit, never
squashed.

"Green enough" is permitted **only** for a known false-negative pipeline —
a check that is failing for reasons unrelated to the change and already known to
be broken. That is an exception, and it should be named explicitly when merging:
which check, and why it does not apply. A check nobody has looked at is not a
known false negative.

## Relationship to `pr-review`

`pr-review` is one deep pass by a single agent, delivered as a severity-ranked
artifact for a person to read. This skill is the automated loop: two agents,
findings posted to the PR itself, ending in a merge. Same lenses, different
shape. Use `pr-review` when a human wants the report; use this when the PR
should reach its target branch without one.

## Notes

- Keep rounds tight. If the same finding survives two rounds unresolved, stop
  looping and put it to the user — the two agents are not going to converge.
- The reviewer reviews the PR, not the author. Findings are about the code.
- If the author's fix in round N introduces something new, the reviewer is
  expected to catch it in round N+1; do not skip the re-review because the
  previous round was clean. On the normal and docs tiers that re-review reads the
  fix diff, not the whole PR again.
- A test the author narrows or rewrites during the cycle gets the reviewer's
  closest scrutiny: an assertion that encoded the bug being fixed is exactly how a
  defect survives a green suite. Confirm the change removes only the wrong
  assertion, not coverage.
- A check or guard with no test that fails when it is deleted is decoration.
  Reviewers should ask for that test.

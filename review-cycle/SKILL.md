---
name: review-cycle
description: Drive a PR (or a document) to done through an author/reviewer subagent loop — an independent reviewer agent posts a severity-tagged review, the author agent evaluates and responds or fixes, repeat until clean, then merge on green CI. Two independent mode switches - oversight (automatic, or human-in-the-loop where the operator checks every round before it continues) and channel (github, where reviews and replies are PR comments, or silent, where they travel only through Claude messages and nothing is posted). Use after a subagent has opened a PR, when asked to review-and-merge, run the review cycle, or take a PR or document to done in an agentic flow; args may name the modes, e.g. "human github", "auto silent".
---

# Review cycle

Two subagents, reused across rounds: one **author** (the agent that wrote the PR)
and one **reviewer** (independent). They alternate until the review is clean,
then the PR merges on green CI.

Reuse matters. Spawn each agent once and continue it with `SendMessage` for every
subsequent round, so neither rebuilds its understanding of the change from
scratch. A fresh reviewer each round re-reads the whole diff and re-litigates
settled points; a fresh author has to relearn its own PR.

## Modes

Two independent switches. Pick both when the cycle starts, state them in the first
message to each agent and in the PR body (when there is a PR), and keep them for
the whole cycle unless the operator changes them.

| Switch | Value | Meaning |
|---|---|---|
| **Oversight** | `auto` (default) | The loop runs on its own: rounds alternate until sign-off, then readiness and merge as below. The orchestrator decides findings that need a decision and reports them. |
| | `human` | **Human-in-the-loop.** After the author's first draft and after EVERY reviewer round and every author reply, stop and hand the operator what changed in that round: each finding or changed statement, quoted or linked, with the author's answer. The next round starts only on the operator's explicit go for that round; their corrections are added to the next round's brief as decisions. No `gh pr ready`, no merge, no "done" without their sign-off on the final round. Use for documents whose every statement matters (models, specs, papers) and whenever the operator asks to check each step. |
| **Channel** | `github` (default) | Reviews and replies are posted as PR comments (`REVIEWER AGENT …` / author replies), as described below, so the discussion is on the record next to the code. |
| | `silent` | Nothing is posted to GitHub by either agent: no PR comments, no review, no issue comments. The reviewer returns its review to the orchestrator in its report; the orchestrator relays it to the author with `SendMessage`; the author returns its replies the same way. The orchestrator keeps the rounds' text (findings, replies, verdicts) and gives the operator the record on request. A PR may still exist (draft) for the diff and CI, but its conversation stays empty; with no PR (a local document), the author works in its worktree and reports paths. |

How the modes change the steps below:

- **`human`:** add a checkpoint after steps 1, 2, 3 and 4 of the loop: summarise the round for the operator (in `github`, link the comment; in `silent`, include the text), then WAIT. Do not pre-emptively spawn the next round. The final step (ready, merge, or "document accepted") also waits for the operator's explicit go.
- **`silent`:** replace every "post as a PR comment" with "return in the report to the orchestrator"; the reviewer's header line `REVIEWER AGENT` still starts its review text; the orchestrator, not the agents, relays between them. Tell both agents explicitly that they must not post anything to GitHub.
- The tiers, models, gate economy and merge rules below apply in every mode.

## The loop

1. **Author** opens the PR **as a draft** (`gh pr create --draft`). (Usually already
   done by the time this skill runs; if the PR is not a draft, convert it with
   `gh pr ready --undo <n>` before the first review round.)
2. **Reviewer** reviews the diff and posts the review as a PR comment.
3. If there are findings, the **author** evaluates each one and either fixes it or
   replies saying why not — as a PR comment. Small out-of-scope fixes are just
   made. Findings labelled `OUT-OF-SCOPE` (large, unrequested growth) are not fixed
   here: the orchestrator takes them to the operator (see "Large out-of-scope
   findings go to the operator first").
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

## Risk tiers and models (operator rule, 2026-09-16; reviewers on opus since 2026-09-25)

Pick the tier when the PR opens and state it in the PR body. The orchestrator may
raise it; nobody lowers it mid-cycle.

| Tier | What it covers | Author | Reviewer | Rounds |
|---|---|---|---|---|
| **Safety-critical** | anything that can lose data, re-run completed work, bypass a lock or fence, or silently fabricate evidence | `opus` | `opus`, then **one final pass by a fresh `opus` reviewer** after sign-off | full cycle to sign-off |
| **Normal** | ordinary features and fixes | `sonnet` | `opus` | one review; the re-review checks **only the fix diff**, unless the fix introduces something new |
| **Docs** | documentation-only PRs | `sonnet` | `opus` | at most two rounds; Low and NIT are recorded, never iterated on |

Every review, including the final pass, runs on `opus` (operator, 2026-09-25:
opus 5.5 is close enough to fable that fable is no longer needed for reviews).
The final pass is a NEW agent that did not take part in the cycle, so it reads
the change without the cycle's framing. A final-pass finding of High or above
goes back through the same author and the same cycle reviewer before the PR
proceeds. The final pass is one review, not a second loop. Pass the model
explicitly on every agent spawn; never rely on inheritance.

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

Before anything else it reads the project's own review rules: the "Review rules"
section of the repo's `AGENTS.md` (or `CLAUDE.md`), plus any `AGENTS.md` next to the
changed code. Those rules add to everything below. If the repo has no such section,
the review says so in one line.

It checks for:

- **Design fidelity**, first, on frontend PRs that implement a design. See
  "Frontend PRs built from a design" below.
- **It works when used** (operator rule, 2026-12-02). On any user-facing change the
  reviewer runs the flow the PR touches, in a browser on the running app, and
  clicks every control the PR adds or changes. Each of these is at least a High
  finding: an error or a dead end; a link or redirect that lands on the wrong host
  or a 404; content that moves after a click (a notice, banner or panel inserted
  above what the user is looking at); a flow that only works in the test setup
  (one origin, mocks) but not in the real topology the project's rules describe.
  Reading the diff alone is not a sign-off for a user-facing change.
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

### Large out-of-scope findings go to the operator first (operator rule, 2026-11-04)

The point of this rule is to stop **large, long changes the operator did not ask
for**. It is not about asking the operator about every small finding. Findings that
are small to fix are simply fixed in the cycle, even when they are strictly outside
the PR's subject (a small pre-existing bug next to the change, a missing guard, a
tiny test gap). That holds even when the fix needs one more test or replay run. Do
not escalate Low/NIT-sized work.

A finding needs the operator only when it would grow the work significantly. That
is the case when either of these holds:

- **Not caused by the change, and not small.** The problem already exists on the
  base branch, the PR neither introduces it nor makes it worse, and fixing it is a
  real piece of work of its own. Examples: a pre-existing race, an untested legacy
  path, an old fallback behaviour whose redesign changes semantics.
- **The fix is much broader than the PR was meant to be.** Resolving it would mean
  new subsystems, protocols, phases, cross-repo work or a design change, well beyond
  what the PR (or its plan) set out to do.

The reviewer labels such findings **`OUT-OF-SCOPE`** next to the severity. It
states which condition applies and gives a rough size of the broader fix.
Severity still describes the risk; the label only says who decides.

An `OUT-OF-SCOPE` finding is **never fixed, designed around or turned into new
slices on the cycle's own authority**, at any severity. The orchestrator raises
it with the human operator:

- send it through the operator-question channel: a top-level orchestrator uses
  herdr-inbox `ask_operator`; an orchestrator that is itself a subagent sends it to
  its parent agent, which asks the operator or escalates further (subagents cannot
  use the inbox);
- include the finding, why it is out of scope, the rough size of the fix, and the
  options: **keep it in this work's scope** or **defer it as tech debt** (a
  follow-up issue).

Then wait for the operator's decision on that finding. The rest of the PR keeps
going meanwhile. The finding does not block sign-off while it waits, unless the
operator says it does.

- **Operator keeps it in scope:** it becomes a normal finding, or a new planned
  slice, as the operator directs.
- **Operator defers it:** file a GitHub issue describing it, link the issue in the
  PR, and the finding is closed for this cycle.

When unsure whether a fix is small, ask. Silently widening the work is the failure
this rule exists to stop. One review finding should never grow a small PR into a
multi-day redesign, or spawn new slices, protocols or phases, without the operator
choosing that.

### Frontend PRs built from a design (operator rule, 2026-10-07 / 2026-10-10)

When the change implements an existing design (a Claude Design project, `.dc.html`
pages, a mockup or a design bundle), the design is the spec. The final result must
match it.

- **Side-by-side comparison.** Run the app locally on seeded data. Render the design
  at the same viewport, in every theme the design has. Capture design-left / app-right
  screenshots of every state the design draws: data, loading skeleton, empty,
  unavailable, error, filter-open, find, pagination. Compare element by element:
  layout, spacing, typography, colours and tokens, components, chart marks, legends,
  column order, icons, and interactions (hover, tooltips, links, sort, keyboard).
- **Every visual deviation is a finding.** Exactly one kind of exception is allowed:
  differences that are **functional, not visual**. Examples: real data in place of
  sample numbers, a real date in place of a prototype placeholder, behaviour a static
  design cannot show. The review names each such exception and why it is
  functional. "Close enough" and "looks better" are not exceptions. A deviation the
  operator approved links to that approval.
- **Every width, not only the design's.** Capture the side-by-sides at the design's
  width and at the project's listed widths (wide screens included, e.g. 1920 and
  2560). Content parked on one side of a wide screen while the design is fluid is a
  finding.
- **No invented copy.** Every visible string must exist in the design. An added hint,
  caption or explanation is a High finding. Missing wording goes to the operator as a
  question; never make it up.
- **No invented UI.** A state, notice, panel, dialog or rendering the design does not
  draw is a High finding, the same as invented copy (e.g. raw stored text shown where
  the design draws a structured panel). The author asks the operator with a
  screenshot of the proposed state, never with its strings alone; approving words is
  not approving what they do on screen.
- **Evidence on the PR.** Attach the side-by-sides to the review comment as GitHub
  attachments, not scratchpad paths. A frontend review of a designed screen without
  side-by-side screenshots is not a sign-off.
- The author runs the same comparison before handing over and attaches its own
  side-by-sides. The reviewer captures its own instead of trusting the author's.

## The author

The author does **not** simply comply. It evaluates each finding and decides:

- **Agrees** → fix it, and say so.
- **Disagrees** → reply with the reasoning, in a PR comment. A reviewer can be
  wrong about intent, miss context in code it did not write, or propose a change
  that breaks something it has not read.

Reflexive agreement defeats the point of the cycle: it turns review into a second
author. A finding declined with a real reason is a good outcome.

If the author believes a finding would need a large change the PR did not set
out to make (pre-existing and substantial, or much broader than intended), it says
so instead of fixing it. Small fixes it simply makes. The
orchestrator then raises it with the operator under the out-of-scope rule. The
author never starts a broader redesign on its own to satisfy a review.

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

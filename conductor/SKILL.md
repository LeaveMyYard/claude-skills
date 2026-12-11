---
name: conductor
description: Run a multi-PR effort (a rewrite, a migration, a many-page port) in the shape it needs - solo in the main session, a flat team of implementation agents, or a tree of LANE orchestrators - chosen up front and stated with the reason. In team and lanes modes the main session only conducts. LANE orchestrators each own one slice of the work. Implementation agents each own one PR and take it to merge with /review-cycle. Shared state lives in files, operator questions go through the herdr-inbox, and CI is batched on the integration branch. Use when the user asks to "split the work into lanes", "spin up a bunch of agents", "orchestrate / conduct this", continue or resume such a build, or when the work is clearly more than one session's context can hold. Args may name the integration branch, the plan doc, or the lanes.
---

# Conductor

## Choose the shape first

Pick one of three shapes before starting, from the size and spread of the work, and
state it with a one-line reason in the first status message and the state file. The
operator can name a shape in the args; that wins.

| Shape | Fits when | How it runs |
|---|---|---|
| **Solo** | one PR, or a few small ones in one area; the whole job fits comfortably in one context | the main session does the work in its own worktree and takes each PR through `/review-cycle` (its reviewer is still a separate subagent) |
| **Team** | several PRs (roughly up to 6) in one area, few enough to track without help | the main session conducts; one implementation agent per PR, each running `/review-cycle`; no lanes |
| **Lanes** | many PRs, several kinds of work (CI, porting, gaps...), or more live agents than the main session can follow | the full tree below |

Move up a shape when the work outgrows the current one (solo -> team -> lanes), and
record the switch and its reason in the state file. Don't move down mid-effort;
running agents keep their owners. The rest of this skill describes the lanes shape;
team mode uses the same files, briefs, questions, CI and permission rules, minus
the lane layer.

The lanes shape: three layers of agents, plus a few files that every agent reads.

```
main session (conductor)   coordinates only: lanes, decisions, relays, status
 └─ lane orchestrator ×N   owns one slice: PRs, routes, a queue, CI
     └─ implementation agent ×M   owns ONE PR end to end
         └─ /review-cycle   author + reviewer subagents until sign-off, then merge
```

## The conductor's rule: coordinate, never implement (team and lanes)

In solo mode the main session does the work itself. In team and lanes modes the
main session's context is the scarcest resource in the tree, so it does not
read diffs, write code, rebase PRs or babysit CI. When the main session catches
itself doing that work, it stops and spawns an agent (in lanes mode, a lane) for it. It does:

- design and launch the lanes, and add a lane when a new class of work appears;
- answer agents' questions that fall inside policy the operator already set (most
  of them do), and forward the rest to the operator;
- relay operator answers and rule changes to every live agent;
- adopt the agents of a lane that hands back (see "Lane hand-backs");
- give short status reports (✅ / ⏳ / 🚫, one line each);
- surface permission denials to the operator.

Cheap reads (`gh pr list --json`, `git log`, the state file) are fine for status.

## Files every agent reads

Put these in a scratch dir next to the worktrees, never in /tmp. Point every brief
at them, so a prompt only has to say "read X and follow it; your slice is Y".

1. **Plan:** the effort's design and parts. Keep it in the repo, e.g.
   `docs/<effort>/PLAN.md` on the integration branch.
2. **COMMON brief:** the rules for every agent:
   - which existing building blocks to reuse;
   - the definition of done;
   - the process (worktree → draft PR → review-cycle → merge);
   - models;
   - CI and API budget;
   - gotchas;
   - how to ask questions.
3. **State file (`RESUME-<date>.md`):**
   - every operator decision so far, with its question id and the decision in one line;
   - the open PRs and which lane owns each one;
   - the lanes and their agent ids;
   - rule changes, each in a clearly titled section.

   Write it so a fresh conductor can take over from the file and `gh` alone.
   Update it whenever ownership, rules or decisions change.

## Designing lanes

Split by **kind of work, dependency, and the context each part needs**, not only by
feature. Pick the lanes the effort actually needs; for a rewrite onto an integration
branch they might be:

| Lane | Owns |
|---|---|
| CI | unblocking CI: flakes, path filters, runner load |
| Merge queue | signed-off PRs waiting on re-sync or merge |
| Reviews | PRs still in review |
| New work | parts not started; spawns one implementation agent per sub-task |
| Porting / enablement | turning finished work on (feature flags, route lists, parity gates) once it merges |
| Gaps | orphan branches and requirements nobody owns |
| Verification | targets CI doesn't cover (desktop, mobile, a second build) |
| CI integrator | batched full CI on the integration branch (see below) |

Rules:
- **Every PR has exactly ONE owning lane.** When ownership moves, tell BOTH the
  old and the new owner, and record it in the state file.
- Ownership handoffs between lanes are explicit, e.g. "page PR merges → porting
  lane takes over the route". Otherwise two agents race on one branch.
- Cap concurrency at about 20 live agents, and queue further spawns in the state
  file. The real limit is usually CI runners and the GitHub API, not agents.

## Briefs

Every brief, at every layer, states:

- **The model explicitly** for itself AND for the agents it spawns, including the
  review-cycle reviewer. All agents run on `opus`
  (operator's choice) unless the operator says otherwise. If the operator wants one
  final review on a stronger model, the conductor runs it once, at the end.
- **Its own worktree** (`<repo>-worktrees/<slug>`) and its own scratch subdir:
  - shared /tmp and a shared scratchpad are unsafe across parallel agents;
  - set work aside with WIP commits, never a bare `git stash`;
  - reuse an existing worktree only after `git -C <wt> status`.
- **The merge rule in force** (see "CI economy"), and that a merge must be gated
  on exit codes, never chained after a watch.
- **Questions go to the parent, never the operator.** Subagents cannot use the
  herdr-inbox (it refuses them). A subagent that cannot decide something sends the
  question, self-contained with options and a recommendation, to its parent (in its
  report or by `SendMessage`) and keeps working on what does not depend on it. A
  parent answers when it can, otherwise escalates to its own parent, rephrased. Only
  the top-level conductor asks the operator (`ask_operator`). The agent passes this
  rule on to its own subagents.
- **Permission denials are never worked around.** The agent reports the denial
  to "main" and continues with the rest.
- **Clean up your worktree when you're finished.** Disks fill up fast when dozens
  of agents each hold a checkout with node_modules, .venv and target dirs. Once
  your PR is merged (or closed), and nothing is left uncommitted or unpushed,
  run `git -C <main repo> worktree remove <path>` and then
  `git -C <main repo> worktree prune`. Use `--force` only when the remaining dirt
  is build or dependency dirs. Do the same for any review or screenshot worktrees
  you made. Never delete branches that PR or issue comments link to (e.g.
  `screenshots/*`). If you hand back before the merge, say which worktree you
  left and why, so the conductor can remove it later.
- **Reporting:** "Don't hand back until every PR you own is merged. If you must,
  list exactly which PRs and agent ids remain."
- **The approved design stands.** A brief never changes, narrows or reinterprets an
  approved design (a different rendering, a dropped state, "store it as X so show
  X"). If an implementation fact forces a change, escalate it (up to the conductor,
  who asks the operator) with a screenshot or sketch of what the screen would then
  look like, and brief only after the answer.

## User journeys first, and done means shown (operator rule, 2026-12-02)

Slices that each pass their own review still break at the joins between them (one
slice's link opened on another slice's host, a panel built on another slice's
storage format). So for any effort with a user-facing feature:

1. **Journeys before slices.** Before the build slices start, one agent writes the
   feature's user journeys as end-to-end tests in the project's e2e suite (from the
   ADR or plan: every screen, every button, the real topology of hosts, outside
   services mocked). They start failing. A slice's PR names the journeys it turns
   green; the feature is done only when all of them pass.
2. **One owner of the whole path.** Name one agent (or the integrator) who owns the
   journeys across slices and the joins between them: hosts, URLs, storage formats,
   contracts. Slice agents report contract changes to it.
3. **Done means shown.** After the deploy, the conductor (or a verifier it spawns)
   walks every journey on the deployed environment in a real browser as the
   operator would, and records it (GIF or screenshots). Status checks such as curl
   codes are not a walkthrough. Report "done" to the operator only with that
   recording; anything that failed is a bug PR, not a footnote.

## Questions and answers

- Questions bubble up the tree: implementation agent → lane → conductor. Each
  level answers what it can from the plan, the ADR and existing policy, and
  escalates only the rest. The conductor asks the operator via `ask_operator` in
  the operator's terms (not the subagent's jargon), keeps a note in the state file
  of which agent is waiting, and when the `[inbox] Qn answered` line arrives,
  `SendMessage`s the answer down to that agent.
- After a crash or resume, list open questions from the same db (status `open`).
  Answer those you can decide yourself, using the herdr-inbox CLI
  `inbox answer <id> "<text>"` from the plugin venv. Write each answer into the
  state file, because an asker whose pane is gone never receives it.
- Decide yourself when the answer follows from existing policy. Examples:
  - parity with existing behaviour beats an unfinished design;
  - log every deviation in the tracking issue;
  - a check that blocks every PR belongs to one dedicated PR.

  Forward only real policy changes to the operator.
- An operator answer that changes a rule (merge policy, CI, scope) goes into the
  state file's rules section AND is broadcast to every live agent. They don't
  re-read files on their own.

## Lane hand-backs and dead sessions

- Orchestrators often hand back early. A typical case: "my agents are running, I
  can't block". When a lane hands back, the conductor **adopts its agents**:
  record their ids in the state file, and resume any of them that stop short
  with `SendMessage`.
- Read each hand-back for workarounds it reports, e.g. "a single review instead
  of the cycle" or "merged with red lines". Send that item back through the
  proper process.
- If the whole session dies (rate limit, crash), its agents die with it, and
  their ids can't be resumed. Rebuild the state file from `gh pr list --json`,
  the branches, and the inbox db. Then relaunch the lanes, pointing them at the
  existing worktrees and PRs.
- A review that is not on the record did not happen. Unless the operator chose
  the `silent` channel, every reviewer round, including the final sign-off on the
  exact merged head, must be a PR comment. Before relaying "merged after
  sign-off", check that the PR has the comment (`gh pr view <n> --json comments`).
  If it is missing, schedule a post-merge review that posts one.
- A subagent's report is its own claim. Verify the key fact with one cheap read
  before relaying it: is the PR merged, did CI pass on the merged head, is the
  issue on the board?

## CI economy

Shared self-hosted runners and one GitHub account's API budget get exhausted by
about 20 agents, so:

- Poll at most every 5 min (`gh run watch <id> --interval 300 --exit-status`),
  and batch `gh pr view --json` reads. On a 403 rate limit, sleep 15 min and
  retry. A rate limit is never a reason to merge or to abandon.
- The default merge rule is green CI on the reviewed head (review-cycle).
- On an integration branch with many parallel PRs, propose to the operator and
  ask once:
  - sub-PRs merge on reviewer sign-off plus local gates on the exact head
    (lint, typecheck, unit tests, generated-file checks, plus contract tests if
    tests changed), in any order, re-syncing the base by merge;
  - a **CI integrator** agent runs the full suite on the integration branch about
    every 5 merges, fixes regressions in small PRs, and keeps a run log;
  - the final integration → main PR runs everything.

  This stops the case where every merge makes the other PRs CONFLICTING and
  each one re-queues a 25-minute run forever.
- The cheapest mode, and the operator's choice once runs piled up, is **local-only**.
  Each agent runs only the tests its change needs (targeted unit files, the
  affected e2e modules, the touching contracts) on the workstation. The full suite
  runs locally only at a milestone, triggered by the conductor. Pipelines trigger
  only on PRs and pushes to main/develop. Serialize the shared e2e stack with a
  `flock` lock file named in the COMMON brief. Make sure agents can actually build
  the local stack (private package tokens, wheelhouse) before relying on it.
- When batched CI is in force, say **"no CI on branches"** explicitly in every
  brief: no `gh workflow run`, no dispatches, no re-runs. "Don't wait for PR CI"
  is not enough, because an older definition of done ("prove it in CI") will win,
  and agents will dispatch runs on their own branches and burn the budget.
  Remove the old wording from the COMMON brief when the rule changes.
- Check which jobs run on hosted runners. A small hosted `plan` job in front of
  self-hosted shards still eats the hosted budget, and it blocks the whole
  pipeline when the budget runs out.
- List-append files (registries, id lists, barrel exports) conflict on every
  merge. Brief agents to resolve them by union, then regenerate any manifest.
- Stacked PRs: retarget the child to the integration branch BEFORE merging the
  parent with `--delete-branch`, or GitHub closes the child.

## Permissions

The auto-mode classifier may deny steps such as `gh pr ready`, `gh pr merge`
without CI, or long sleeps, even when the operator's rule allows them. The
classifier never sees a rule that reached an agent only through an agent message.
- Each subagent is judged on its own context. A rule the operator gave the
  conductor (in chat or via an inbox answer) does not reach a subagent's checks
  unless it is in that agent's brief. When the operator authorizes something
  explicitly in the main chat, record it **verbatim** in the state file and quote
  it verbatim, with its scope, in every brief that relies on it.
- Never retry the same step through another agent. That is permission laundering.
- Tell the operator exactly which command was denied and offer two ways out: an
  allow rule (via the update-config skill), or a `! <command>` they run
  themselves. A herdr-inbox answer from the operator approving the specific
  action is also on the record for the agent to cite.

## Status to the operator

Short, one line per lane or PR group, with ✅ done / ⏳ waiting (on what) /
🚫 blocked (on whom). Lead with anything the operator must do. Never paste agent
reports whole; relay what changed and what needs a decision.

## Finishing

When every lane has handed back:
1. Run one fresh final review of the whole integration branch, on the model the
   operator chose for it.
2. Have the CI integrator do a full run.
3. Mark the umbrella PR ready for the operator. After the deploy, do the recorded
   walkthrough ("Done means shown") before reporting done.
4. Sweep the worktrees agents left behind. Remove the ones that are clean,
   pushed or merged, and not in use. Never delete branches that PR or issue
   comments link to (e.g. screenshot branches). Also sweep stray containers the
   agents' tests started. During long efforts, do a sweep whenever disk space
   runs low, not only at the end.
5. Update the state file and memory with the outcome.

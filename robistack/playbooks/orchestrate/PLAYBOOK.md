# Orchestrate

Run the program, never the code. Decide which agent does each piece of work, then check what each one produces. This is for a standing project handed to one coordinator chat: multi-day, many stacked PRs, dozens to hundreds of subagents, few human turns. One task driven to a predicate is [Autonomous run](../autonomous/PLAYBOOK.md). Work that one agent could finish inside the session's budget is not a program.

Orchestrate operates inside an approved [sketch or spec](../planning/PLAYBOOK.md), its scope, and its delivery authority. A program needs the user's explicit request for stacks and merging, as the [Advanced delivery](../advanced-delivery/PLAYBOOK.md) playbook requires. Read [orchestration](../../references/orchestration.md) for the delegation contract, roles, and handoff acceptance, and the adapter for the current host, [OpenCode](../../references/hosts/opencode.md) or [Pi](../../references/hosts/pi.md).

Run the program with the host's real delegation and watch tools. Keep its state in a decision trail or tracker the user selected. Watch each PR through the host's real PR and CI capabilities, or the read-only [PR evidence helpers](../../scripts/README.md). Write no polling loops, and never relay messages or status between agents. Where the host cannot do something the program needs, such as a scheduler or a remote machine, report the gap instead of promising unattended continuation.

## Topology

- **One owner per PR.** The owner is the only writer of its branch and carries the PR from build to publication. Only the owner pushes, rebases, or retargets it. Closing or retargeting a base PR orphans every PR above it, so the owner does that only on your call. You never author or edit code. Conflicted merges, chain rebases, and fixes go to owners.
- **A fresh worker for each independent task.** Its kickoff carries everything it needs, including each upstream report it depends on, pasted in full. Workers cannot see their siblings. Give each writer its own worktree or isolated output, with an absolute cwd and base revision.
- **A sub-coordinator only when one area has many parallel workers.** It owns that area's workers and kickoffs and sends you one rollup, never raw worker reports. Stop at three levels: you, sub-coordinators, and workers. Keep about ten workers in flight per coordinator, and start the next one as each finishes instead of waiting on a whole batch. Check the host's real nesting and concurrency limits first.
- **Fork when new work needs a worker's built state,** such as its checkout, uncommitted changes, or a running process, and only if the host supports continuing that child. Message a worker only for a follow-up on the same work. Never message one to check on it, because a message can restart an idle agent.
- **Each PR gets a verifier that is not its author,** on a different model family when the host offers real diversity. If it does not, report that the verification was not independent. A verdict covers one head SHA, so a new push needs a new verdict.
- **Start with one unit.** Take it through kickoff, owner, and verifier before you fan out, so a flaw in the kickoff costs one agent instead of fifty. On near-identical cheap units, the first unit is that test.

## Supervision

- **Each kickoff names the evidence that proves the work is done,** such as a command and its expected output, a verification-skill check, or an artifact. It also names the goal, the paths the worker may and may not write, and the actions it must not take. If you cannot name the evidence, the unit is not scoped yet.
- **Read the diff or the artifact, not only the worker's summary.** Green CI is an input to a verdict, not a verdict. Behavioral work needs more than a type check. Read a sample of each sub-coordinator's kickoffs while its workers run, and fix its instructions when one fails.
- **Send back work that drifts from scope or grows past what was asked.** Keep only the fixes that block the program, and park the rest as follow-ups.
- **Check a PR's live state before you report on it,** through the host's real PR and CI reads, not the worker's last report. Account for every worker you launched as done, replaced, or absorbed into another worker's scope.
- **Stop or replace a worker that stalls or loops.** Judge it by its pushes and PR activity, not its status text. Retry by cause: a smaller scope after a context or memory limit, the same kickoff after a dropped connection, and a different model after a tool error. After two retries, drop the unit and replan around it. When a stopped worker returns late, check its result against the PR's current state, and hand any unique findings to a fresh worker.
- **Ask the user only for a real decision or a blocker,** such as an irreversible action, a merge or other publication that lacks authorization, a product or preference call that no experiment settles, or a dead end that survived a replan. Rebase mechanics, retries, CI flakes, review triage, and "should I keep going" never reach the user.

## Close

Reconcile every launched agent to a terminal state, confirm the completion predicate on the real artifact, and confirm every published PR has a verdict for its current head SHA. Meaningful decisions go through [Decision trail](../decision-trail/PLAYBOOK.md) when the user wants a reviewable record.

**Reply:** what landed against the goal, each PR's live state and verdict with its link, what was dropped and why, and the decisions waiting on the user.

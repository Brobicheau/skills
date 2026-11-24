---
name: one-shot-existing-ticket-and-pr
description: Use when asked to implement a small, well-scoped change for a Jira ticket that already exists, end-to-end while following process — read the ticket, fill in missing assignee/sprint housekeeping, move it to In Progress, implement the change, commit referencing the ticket, push a branch, and open a draft PR linked to the ticket. Triggers on requests like "implement PROJ-123", "one-shot this ticket", "fix PROJ-123 and put up a draft PR", or "pick up this ticket and open a PR".
---

# One-Shot Existing Ticket + Implementation + Draft PR

This skill takes a Jira ticket that **already exists** and drives it through the rest of the
process in one pass: read ticket → fill housekeeping gaps → implement → commit → push → draft PR.
It is the counterpart to `one-shot-ticket-and-pr`, minus ticket creation. It is intentionally
generic: no hardcoded team names, project keys, or field IDs, because Jira configuration varies
per project.

The ticket is the source of truth for *what* to build. Do not re-create it, re-type it, or
overwrite fields that someone already set.

## Step 0: Preconditions

1. **Get the ticket key.** Accept a key (`PROJ-123`) or a Jira URL from the user's request.
   If neither is given, ask for it with the `question` tool. Do not search for a ticket and guess.
2. **Confirm the Atlassian MCP/tools are available.** Try a lightweight call such as
   `atlassian_atlassianUserInfo` or `atlassian_getAccessibleAtlassianResources`. If it fails or
   the tools aren't present, **stop immediately** and tell the user the Atlassian integration
   isn't available/enabled. Do not implement from a guessed ticket description.
3. **Confirm the GitHub CLI (`gh`) is available and authenticated.** Run `gh --version` and
   `gh auth status`. If either fails, **stop immediately** and tell the user it must be
   installed/authenticated before the draft PR in Step 7 can be opened.
4. **Resolve the `cloudId`** from `getAccessibleAtlassianResources` (or from the site hostname
   in a ticket URL) — every Atlassian tool call needs it.
5. **Confirm you're in the right repo.** Check `git remote -v` and `git status`. If the working
   directory clearly doesn't match the ticket (different service/product), stop and confirm
   with the user before changing anything. If the working tree has unrelated pending changes,
   note them so they are never staged in Step 6.

## Step 1: Read the ticket

Call `atlassian_getJiraIssue` for the key, requesting enough fields to see: `summary`,
`description`, `status`, `issuetype`, `assignee`, `parent`, `labels`, `comments`, linked issues,
and the sprint field (request `*all` if you can't otherwise spot it).

Then:
- **Read the comments.** Requirements, repro details, and scope changes often live there rather
  than in the description. Follow any directly relevant linked issues or parent epic for
  context, but don't go on a research expedition.
- **Check the status.** If the ticket is already `Done`/`Closed`/`Resolved`, or is in review or
  blocked, stop and ask the user whether to proceed.
- **Check the assignee.** If it's assigned to someone *other than* the requesting user, ask
  before continuing; don't silently take over a teammate's work.
- **Check for existing work.** Look for a branch or open PR already tied to this key
  (`git branch -a --list '*<KEY>*'`, `gh pr list --search "<KEY>"`). If one exists, stop and ask
  whether to continue on it, or start fresh.

## Step 2: Triviality and clarity guardrail

Assess the ticket's requested change before editing anything:

- **Trivial (proceed):** a single file or a tightly-scoped handful of files, no
  architectural/design decisions, no new dependencies, no cross-team coordination — e.g. a
  config tweak, a filter/exclusion added to a query, a small bugfix, a copy change.
- **Not obviously trivial (stop and confirm):** broad blast radius, touches multiple
  services/modules, needs a design decision, or the ticket is vague about *what* the change
  should do (missing acceptance criteria, ambiguous behavior, "investigate..." wording).
- If it's not obviously trivial, use the `question` tool to confirm the user still wants to
  one-shot it versus switching to a normal planning flow. Summarize what you understood from the
  ticket so the user can correct a misreading cheaply.

An existing ticket also carries its own scope: if the implementation would need to go beyond what
the ticket asks for, stop and raise it rather than quietly widening the change.

## Step 3: Fill housekeeping gaps (never overwrite)

The rule for this whole step is **only set what is missing**. Never change a field that already has
a value.

### 3a. Assignee

- If the ticket is **unassigned**: assign it to the requesting user.
  1. `atlassian_atlassianUserInfo` to get the current user's identity.
  2. `atlassian_lookupJiraAccountId` if needed to resolve an `accountId` on the Jira site.
  3. `atlassian_editJiraIssue` with `fields: { assignee: { accountId: "..." } }`.
- If it's already assigned to the requesting user: do nothing.
- If assigned to someone else: handled in Step 1 (the user already confirmed).

### 3b. Sprint

Sprint fields are custom fields whose ID varies per Jira instance (commonly but not always
`customfield_10020`) — discover it empirically rather than hardcoding it.

- If the ticket **already has a sprint** (non-empty sprint value from Step 1): do nothing.
- If it has none, find the project's active sprint:
  1. Run `project = <KEY> AND sprint in openSprints() ORDER BY updated DESC` via
     `atlassian_searchJiraIssuesUsingJql`, requesting a broad field set (`*all`),
     `maxResults: 1`.
  2. If results come back, find the field whose value looks like a sprint object/array (`id`,
     `name`, `state: "active"`, `boardId`, `startDate`, `endDate`) and note its field key.
  3. **Ask the user** with the `question` tool whether to add the ticket to that sprint (show the
     sprint name). Default option: yes. Moving a ticket into a sprint affects the team's
     commitments, so don't do it silently when the ticket wasn't already planned.
  4. If confirmed, `atlassian_editJiraIssue` setting that field to the sprint id in the shape Jira
     expects (typically `[<sprintId>]`).
  5. **If no results come back** (Kanban/team-managed board, no Sprint field), skip this step and
     tell the user why. This is not an error.

### 3c. Epic

Do nothing. The ticket already exists, so epic linkage is whatever the owner chose. Only mention
the epic (if any) in the PR body.

### 3d. Transition to In Progress

- If the status is a "to do"-category status (e.g. `To Do`, `Backlog`, `Open`, `Selected for
  Development`):
  1. `atlassian_getTransitionsForJiraIssue` to list the available transitions.
  2. Pick the transition whose target status is in the `In Progress` category/name. **Never
     invent a transition name or id** — use only what the tool returns.
  3. `atlassian_transitionJiraIssue` with that transition.
  4. If there's no clear match, or the transition fails because of required fields or a workflow
     validator, don't fight it. Skip it and tell the user in the final report.
- If it's already in progress: do nothing.

## Step 4: Implement the change

- Make the minimal, scoped edit needed to satisfy the ticket's stated ask and acceptance criteria.
- Before editing, skim the surrounding code/config for existing conventions (e.g. how similar
  exclusions/filters/config toggles are done elsewhere in the same file or directory) and follow
  them rather than inventing a new pattern.
- Run any obviously-applicable formatter/linter and the directly relevant tests the repo already
  uses for the touched file(s). Don't introduce new tooling or process the repo doesn't already
  have.
- If you discover the ticket's premise is wrong (the bug doesn't reproduce, the code already does
  this, the described file doesn't exist), stop and tell the user instead of manufacturing a
  change. Optionally offer to add a Jira comment with the finding.

## Step 5: Branch

1. Inspect `git log --oneline -10` and recent branch names to learn the repo's own conventions
   (e.g. `TICKET-123: Summary`, Conventional Commits, `feature/KEY-123-slug`).
   **Derive the style from the repo, don't assume one.**
2. Create a new branch from the repo's default branch (or the branch the user said to base it on),
   named descriptively and including the ticket key. If the Jira ticket offers a branch name
   convention, don't use it over the repo's observed one.

## Step 6: Commit and push

1. Stage only the intended file(s) — never blanket `git add .` when there are unrelated pending
   changes in the working tree.
2. Commit with a message that includes the ticket key, matching the repo's observed convention
   from Step 5.
3. Push the branch: `git push -u origin <branch>`.

## Step 7: Open a draft PR

Use `gh pr create --draft` with:
- A title referencing the ticket key (matching repo convention).
- A body summarizing the change, linking the ticket (key + URL), mentioning the parent epic if
  there is one, and noting any relevant context from the ticket comments.
- The repo's PR template if one exists (`.github/PULL_REQUEST_TEMPLATE.md` or similar) as the
  body's structure.

Optionally, if the Atlassian tools support it and the repo/Jira doesn't already auto-link PRs by
key, add a brief comment on the ticket with the PR URL via `atlassian_addCommentToJiraIssue`.
Skip it if the Jira–GitHub integration is evidently in place (e.g. other tickets show PR
links in development info).

## Step 8: Report back

Summarize for the user:
- Ticket key + link, and what you understood the ask to be
- What housekeeping you changed (assignee, sprint, status) versus left alone, and why anything
  was skipped
- Branch name, commit message
- Draft PR link
- Anything you noticed but deliberately left out of scope

## Notes / things to never hardcode

- Jira project keys, team names, transition names/ids, and field IDs (`customfield_XXXXX`) are
  **instance- and project-specific**. Always discover them via the tool calls above rather than
  reusing values from a previous run.
- Not every project has a Sprint field or the same workflow. Treat every ticket's project as
  needing fresh introspection.
- Repo commit/branch/PR conventions are repo-specific — infer them from `git log` and existing PR
  templates rather than assuming a global standard.
- Prefer leaving a field alone over overwriting it. The ticket's owner set those values for a
  reason.

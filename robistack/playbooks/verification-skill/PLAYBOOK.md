# Create and maintain a verification skill

Select **Create** for a project that needs a repeatable way to drive its real app, or **Maintain** to audit an existing verification skill and feature map. For code where a bug costs the most and tests reach the least, select [Create formal verification](#create-formal-verification) or [Maintain formal verification](#maintain-formal-verification).

## Create

The deliverable is a project-local skill that another agent can read cold, use to exercise the real user path, and obtain observable proof. Use installed skill-creator and writing-for-agents for authoring mechanics when available.

### Discover and approve

Inspect existing skills first; use [Maintain](#maintain) for an existing target rather than overwriting it. Answer these from source, repository scripts, docs, and existing harnesses. Ask the user only what cannot be observed:

- **Surface:** what does the user touch: web UI, CLI/TUI, desktop app, API, mobile app, or library? Identify the primary surface and other supported entry points.
- **Run:** exact local build/start commands, readiness signals, ports, configuration, seed data, migrations, and authentication.
- **Drive:** existing browser tests, PTY helpers, control CLIs, HTTP clients, or other harnesses. Reuse them before introducing browser/CDP, terminal, or HTTP machinery. Use available agent-browser or terminal-control skills for the relevant surface.
- **Observe:** screenshots, terminal transcripts, response bodies, exit codes, logs, persisted state, and other evidence that establishes behavior.
- **Isolate:** instance ownership and whether ports, data directories, profiles, and sessions allow independent runs. Establish a disposable test target rather than driving an unrelated running instance.

Propose the skill path, harness/helper changes, initial feature coverage, proof target, evidence location, and cleanup in a sketch; use a spec when uncertainty warrants it. Obtain implementation approval before writing the skill or helpers.

If the checkout cannot build or reach a usable state, report the exact blocker. Product-code repairs require their own approved scope. Minimal missing assets or sample configuration may be created as explicitly approved verification scaffolding only when irrelevant to the behavior being proved; name them and remove them in cleanup.

### Write the skill

Default to `<project>/.agents/skills/verify-<app>/SKILL.md`, a project-local source supported by OpenCode V2 and Pi. Honor an explicit destination or established project layout and verify its discovery on the intended hosts. Keep a unique lowercase kebab-case directory/name of at most 64 characters. Include YAML `name` and a `description` naming the app, surface, and when to use it. Leave the generated skill discoverable unless the user requests explicit-only invocation; robistack itself remains explicit-only.

Keep owned helpers and the feature map beside the generated `SKILL.md`, using relative links. Show invocation as `@verify-<app>` for OpenCode or `/skill:verify-<app>` for Pi. Ground each section in observed repository behavior, with no placeholder commands:

- **Launch:** exact commands and a usable-state readiness check, including migrations, seed data, and auth from an empty data directory. A responding database or process is not necessarily ready. For short-lived CLIs/TUIs, build once and launch each drive in its own isolated session. Name teardown and instance ownership.
- **Doctor:** a read-only check of process health, expected build/version, owned port/session, data location, and valid auth. State when to rerun it after surprising behavior.
- **Drive:** real selectors and commands from this app. Prefer stable handles such as accessible names, data attributes, prompt strings, or route paths over coordinates and tab order. Link the feature-map index and applicable recipes.
- **Evidence:** name artifact locations outside disposable state. Capture the user action and resulting state, including side effects such as stored values or emitted messages. Exercise actual user paths rather than internal setters or test-only endpoints; use mocks only behind an existing isolated production boundary. Verify what a dry-run/test mode skips through observed files, network activity, or refs rather than trusting its name.
- **Cleanup:** stop only instances the run created, using recorded identities rather than process names. Remove owned scratch state and scaffolding after failed attempts as well as successful runs. Preserve proof artifacts and verify they survive teardown.
- **Helpers:** document each shipped helper's invocation and make executable scripts executable. Keep setup reproducible; do not leave the next agent to reverse-engineer the harness.

### Seed the feature map

Create `features/README.md` with baseline preconditions, driving conventions, proof/skip reporting, and an index. Seed one file per identified user-facing feature, starting with a useful bounded set such as the top three to five; disclose omitted coverage. Use the [worked feature-map example](references/feature-map-example/README.md) for the format, replacing its illustrative app and commands with evidence from the target repository.

Each feature file describes the user-visible behavior and uses four H2s: `Sub-features`, `How to get to it (user POV)`, `Driving it with <harness>`, and `Gotchas`. Record user entry points, real preconditions, exact actions/commands, and observable results. Missing seed prerequisites are failures with explanations in `Gotchas`; preserve the intended journey. A proof through one convenient route does not cover other entry points listed in the map.

### Prove and deliver

Validate the generated frontmatter, relative links, helper invocations/permissions, and actual discovery on each intended host. Then follow the generated instructions end to end: launch, doctor, drive one mapped feature, capture proof, clean up, and confirm the evidence still exists at its named location. One feature proves this initial path, not the entire map.

Fix in-scope failures and run cleanup after every failed iteration so attempts do not strand processes, ports, or state. A generated skill that has not completed this proof is a draft, not a verified deliverable. If a stand-in differs from the real target, list the setup steps it supplied and the checks still unverified on the target.

For proven, approved creation, [finish delivery](../finish-delivery/PLAYBOOK.md) within the agreed skill/helper scope. Report the skill path, host discovery, feature actually exercised, surviving evidence, and coverage gaps. Point to [Maintain](#maintain) for later upkeep; suggest a cadence only if asked.

## Maintain

Audit the verification skill and its feature map against source and live behavior. The unit of coverage is a user-facing feature. Edits are confined to the target skill directory: its `SKILL.md`, feature map, and owned harness scripts. Product regressions are findings to report, not permission to change product code or weaken expected behavior.

### Locate and inspect

1. Locate the explicitly supplied verification skill, or discover the project's skill with launch/drive instructions and a feature map. Ask if several candidates are plausible. If none exists, stop and recommend [Create](#create).
2. Reconcile the feature index with its files. Identify missing, duplicate, dead, or unindexed entries. Record proposed corrections before editing; a read-only audit remains read-only.
3. Establish source coverage for every feature file. Use bounded read-only explorers through [orchestration](../../references/orchestration.md) when separate context helps, grouping independent features sensibly. They return a feature summary, source entry points, likely drift or none, and a live recipe; they neither edit nor drive the app.
4. Reconcile the evidence and merge overlapping recipes into as few app states as practical. Spot-check cited drift and inspect recent source changes for unmapped user-facing surfaces; require concrete source paths. Propose a bounded correction sketch and obtain approval before changing docs, maps, or helpers. Reuse approved scope, and reopen it for materially different corrections discovered live.

### Drive and reconcile

The live pass is required even when source looks clean. The coordinator owns all driving. Follow the skill's launch model: a serially driven long-lived instance for a server/UI, or fresh isolated sessions for short-lived CLIs. Exercise every mapped feature with its documented entry points and required observable results; group overlapping journeys without claiming an unexercised route passed.

Maintain these invariants throughout the pass:

- Doctor before the first drive, on each fresh session, and after surprising behavior or a failed drive. When health checks cannot expose a wedged UI state, reset to a known state or relaunch. For a doctor failure caused by approved skill drift, correct it and retry once, restarting only what the correction invalidated; otherwise report the blocker.
- Keep captured evidence through every cleanup and check that it still exists at the named location.
- Clean failed-iteration residue promptly. Stop instances when their drives finish; for a shared run-owned instance, clean the failed drive's residue without destroying the instance needed by later recipes. Perform final teardown after the last drive, including re-proofs of harness corrections.

An unreachable feature needs the concrete prerequisite (auth, entitlement, OS, external state) and the route attempted. A missing prerequisite in the map is documentation drift. A `verified-unreachable` diagnosis is not a passing behavior check; report incomplete live coverage as blocked.

Triage findings with evidence:

- **Documentation drift:** wrong or missing user-facing instructions; apply approved map/skill corrections.
- **Harness gap:** working behavior that the harness cannot drive; apply approved helper corrections, document invocations, check executable permissions, and re-drive the affected journeys live before shipping.
- **Product gap:** actual broken behavior; report it without changing product code or rewriting the map to bless the regression.

### Outcome

Keep concise run notes in scratch storage, including source/live coverage, attempted routes, prerequisites, evidence locations, confirmed drift, and remaining gaps. Keep these notes out of the delivery commit; proof artifacts survive cleanup at their named location.

- **Clean:** every feature received source and live coverage, with no unresolved product gaps and nothing worth shipping. Report the evidence; create no branch or PR.
- **Changed:** complete coverage and re-proofs support approved corrections confined to the verification skill directory. Re-read every changed file, then [finish delivery](../finish-delivery/PLAYBOOK.md) as one PR. Delivery and CI repair stay within that directory; an outside-scope repair is a blocker.
- **Blocked:** coverage, proof, or safe delivery could not complete, or a product gap remains. Name the exact blocker and preserve resumable work; create no PR for an incomplete maintenance pass. If publication already succeeded before a delivery blocker appeared, report that PR and its actual state rather than claiming no publication occurred.

## Create formal verification

A test checks the cases that someone thought to write. Formal verification checks every case in a stated scope: every order of steps in a model, every input up to a bound, or every input. Find the part of the repo where that matters most, verify one property of it, and leave a project-local skill that lets the next agent check a change against that property. Write that skill for an agent who reads it cold, mid-change, and has never seen your work. The user must be able to trust the result and act on it without learning the verification language.

Creating the skill or verification files needs an approved [sketch or spec](../planning/PLAYBOOK.md). Reuse existing approval when it covers the target, tool, and scope.

### Choose the target from the code

Answer from the codebase, and ask the user only what you cannot observe. If the user named an area or a bug, start there. A good target is a promise the code makes, where a break harms users and tests rarely reach the case that breaks it. Choose the strongest such target in the repo, not the one that is easiest to verify.

### Let the question choose the tool

Pick the tool that answers the question at the lowest cost: a model checker, a proof assistant, an SMT-backed verifier, or another tool. Whether events can happen in a bad order usually suits a model checker over a small model of the design, and TLA+ is the default for that in any language. Whether the code itself behaves for every input, as with memory safety, overflow, or a data-structure invariant, usually suits a verifier that runs on the code. If no verifier runs on this language, say so, and test the real code with generated inputs, not a hand model of the function. A property that must hold at every size, where a bound is not enough, can need a proof. Prefer a tool that the repo's developers can install and run, and tell the user why you chose it.

### What makes it good

- **True to the code.** Every part of the model or proof points to code that a reviewer can open. What the verification treats as one indivisible step is one indivisible step in the code. Names come from this repo.
- **Able to fail.** A check that you have never seen fail proves nothing. Show each property failing on a broken variant of the code it guards, such as a removed check or a reordered step.
- **Findings stay findings.** When the current code breaks the property, report it with the counterexample in the code's terms. Do not weaken the property or the model until it passes, and do not change product code unless the user asks.
- **Honest about scope.** Say what is verified, under which bounds and assumptions, and what is left out. A pass covers the model or the bound, not the whole system.
- **Readable without the tool.** State the property and the harm in one plain sentence each. Tell a counterexample as a short sequence of steps in the code's words.
- **Cheap to rerun.** One command, a reproducible tool version, and a run short enough that the next agent will use it on every relevant change.
- **Kept in step with the code.** Record which files and functions each check covers, and the commit at which you last confirmed that the verification describes them. When the covered code changes after that commit, the next agent can see that the verification needs another look.

### Generate the verify skill

Write a project-local skill with frontmatter that names the area and says when to use it. Without frontmatter, the skill never registers. From the skill alone, the next agent must be able to tell whether a change touches the verified code, run the check, tell a real bug from a modeling error, and update the verification when a change is intended. Put the coverage record and the sync commit in the skill, and tell the next agent to move the sync commit forward only after it confirms that the verification describes the code at the new commit. Use this repo's real commands, paths, and nouns, and leave no placeholders.

If the check is a TLA+ model, tell the next agent to read every result with the [statechart](../statechart/PLAYBOOK.md) playbook of robistack. It shows each invariant violation the checker finds as its shortest path in plain words. When the check passes, it draws a chart of how the system moves between states. Refer to it by name. Its commands, options, and file paths change between releases and machines, so copy none of them into the generated skill or its scripts.

### Prove it before you hand off

Follow the generated skill once, as the next agent would, on a scratch change that breaks the property in the real code. It must catch the break. Then drop the scratch change and confirm that the check is back where it started: passing, or failing only on the findings you will report. A verify skill that was never run is a draft. If the skill misses the break or a step does not run, fix the skill or the verification, not the scratch change.

### Hand off

Tell the user what you verified, which tool you used and why, the bounds, what the check found in plain words, how to run it, and what it does not cover. Suggest a second target only if you found a close one. Point to [Maintain formal verification](#maintain-formal-verification) for bringing the verification back in line after changes that did not recheck it.

## Maintain formal verification

A formal check proves a property of what it describes. When the code changes and the verification does not, the check can keep passing while it describes code that no longer exists. That pass is the dangerous case, because it looks like a proof. This is the upkeep loop for a verify skill that [Create formal verification](#create-formal-verification) generated, or for any project-local skill that runs a model checker, prover, or code-level verifier against named code. The project-local skill handles a change that an agent makes while it uses that skill. This section handles the changes that skipped it: merges, edits made without the skill, and drift that builds up across many commits.

### Outcomes

Give each check one outcome, and say which:

- **in sync:** no change since the last sync alters what the check describes, and the check passes.
- **updated:** the code changed, the verification now describes the new code, and the check passes.
- **bug:** the verification describes the current code, and the code breaks the property. This is a finding about the code. It is not drift.
- **blocked:** the check could not be brought back in line or could not run. Say exactly why.

A check can be both updated and bug: the update makes the verification describe the code again, and then the property fails on it.

### Edit scope

Edit only the verification: models, harnesses, property files, and the verify skill itself. Never edit product code during a run, unless the user asks you to. When a property fails on the current code, do not weaken the property or the model to make it pass. Report the failure. Verification edits need an approved [sketch or spec](../planning/PLAYBOOK.md), and a read-only audit stays read-only until then.

### Pass

1. **Find the checks.** A verify skill has no fixed name, so find it by what it does: a project skill that runs a model checker, a prover, or another verifier against named code. Read each one you find, or the one the user named. For each check, collect the property, the code it covers, the bounds and assumptions, the command that runs it, and the commit where it was last confirmed to describe the code. If no verify skill exists, stop and point to [Create formal verification](#create-formal-verification). If the skill does not record a sync commit, use the last commit that changed the verification files, and say that you did.
2. **Run it as it is.** Run each check once before you change anything, and record the result. A pass here does not tell you that the code is correct. It tells you that the old description still holds. A failure here can be drift or a bug. Do not decide which until step 5.
3. **Read every change to covered code.** Diff the covered files from the sync commit to the current commit, and read each commit message. Also look for code that moved: a covered function that is renamed, split, or moved to another file is still covered code. Also look for new code that touches the state that a check guards, such as a new function that writes the same fields. For each change, decide which of these it is:
   - **No effect.** The change does not alter anything the verification describes, such as formatting, comments, or code paths that the verification does not cover. Check this against the model or harness, not against the commit message.
   - **The verification no longer describes the code.** A step that was one indivisible action is now two, a branch was added or removed, a check moved, a new path reaches the guarded state, or a value now has a different range. The model or harness must change.
   - **The promise changed on purpose.** The change alters what the code promises, and evidence in the change says that this is intended: the doc comment, the tests, the changelog, or the commit message. The property must change, and you must cite that evidence.
   - **The promise may be broken.** The code changed, and no evidence says that the promise changed. Treat a failure that follows as a bug candidate.
4. **Update from the code, not from the result.** Change the model or harness so that each changed part again points to code that a reviewer can open, and keep one indivisible step in the code as one step in the verification. Write the update from the code before you rerun, and do not shape it by what makes the check pass. Change a property only for a promise that changed on purpose. Write down the old wording, the new wording, and the evidence. Keep the bounds unless the change makes them wrong. If you must reduce a bound, say so in the report.
5. **Rerun and judge each result.**
   - **Pass:** the check can now pass on a description that has lost the ability to fail. Break the new code the way the property guards against, such as removing a new check or reordering a new step, and confirm that the check catches it. Then drop the break.
   - **Fail:** replay the counterexample against the real code, step by step. If a step cannot happen in the code, the verification is wrong. Fix the verification, and say what was wrong. If every step can happen, it is a bug. Name the commit that introduced it, tell the counterexample as a sequence of steps in the code's own words, and state the harm in one sentence. If a cheap test or reproduction against the real code shows the bug, add it to the report as evidence. Do not commit it to the product code.
6. **Update the verify skill.** Update the code that each check covers, the commands, the bounds, the assumptions, and the sync commit. Set the sync commit to the commit that you checked. Do not move the sync commit for a blocked check, and say so in the report. Then follow the verify skill once as the next agent would, so that you know its steps still run.

### Report

Tell the user, for each check:

- the outcome, and the commits that you read;
- what changed in the verification and why, with a short reason for each change: the code changed shape, or the promise changed on purpose (with the evidence);
- the rerun result, and the break that you used to show the updated check can still fail;
- each bug, in plain words: the counterexample as steps in the code's words, the harm, and the commit that introduced it;
- what the verification still does not cover, including new code that it should cover and does not.

Say outright which failures were drift in the verification and which were bugs in the code. For a check that passed before you updated it and fails after, say that the old pass was on a stale description. Put the verification updates in a change of their own, separate from any product fix.

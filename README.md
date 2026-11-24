# skills

A collection of reusable agent skills for coding and research workflows.

Skills live in their own directories with a `SKILL.md` entry point and supporting resources. Robistack provides one entry point, task playbooks and principles, and executable helpers for OpenCode V2 and Pi.

## Included skills

| Skill                              | Purpose                                                                                                                |
| ---------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| [`robistack`](robistack/README.md) | Personal engineering workflow bundle: approved sketches/specs, implementation, investigation, review, and PR delivery. |
| `agent-orchestrator`               | Coordinate bounded agent work, delegation, verification, and review.                                                   |
| `classify-code-review`             | Route code reviews with the OpenCode SDLC classifiers, then verify findings against source.                            |
| `conventional-commits`             | Conventional commit guidance for commit messages.                                                                      |
| `go-test-effectiveness`            | Design and review Go tests for meaningful fault detection.                                                             |
| `mise-dotfiles`                    | Update the dotfiles and machine setup managed through `~/.config/mise` (tools, packages, tracking, sync).              |
| `one-shot-existing-ticket-and-pr`  | Implement a small change for an existing Jira ticket, then push a branch and open a draft PR.                          |
| `service-design`                   | Blueprint for designing and refactoring modular Go services.                                                           |
| `show-complexity`                  | Visualize essential and accidental complexity and evaluate worthwhile simplifications.                                 |
| `spec-planner`                     | Turn vague feature ideas into implementation-ready specs.                                                              |

## Deprecated skills

The following skills have been moved to `deprecated/` and are no longer actively maintained:

| Skill              | Purpose                                                                                             |
| ------------------ | --------------------------------------------------------------------------------------------------- |
| `atlas-cli`        | Query Jira and Confluence through the `atlas` CLI.                                                  |
| `atlassian-api`    | Read-only Jira/Confluence access through bundled `curl` + `jq` helpers.                             |
| `build-skill`      | Reference kit for creating and validating new skills.                                               |
| `gradle`           | Run Gradle tasks with concise, high-signal output.                                                  |
| `index-knowledge`  | Generate hierarchical `AGENTS.md` knowledge bases for repositories.                                 |
| `librarian`        | Research open-source libraries and inspect repository internals.                                    |
| `mermaid`          | Guidance and validation tooling for Mermaid diagrams.                                               |
| `prime-flow`       | Phase-gated development workflow with domain modeling, Plannotator review, and hard approval gates. |
| `spec-planner`     | Turn vague feature ideas into implementation-ready specs.                                           |
| `visual-explainer` | Generate self-contained HTML explainers, diagrams, diff reviews, and slide decks.                   |
| `zellij-tasks`     | Manage long-running terminal tasks in Zellij.                                                       |

## Repository layout

Most skills follow this pattern:

```text
<skill-name>/
├── SKILL.md          # entry point
├── references/       # optional supporting docs
├── scripts/          # optional helper scripts
└── tools/            # optional local utilities
```

## Using a skill

Copy or symlink the skill directory you want into your agent's configured skills folder.

For robistack, install the whole runtime directory as described in [its guide](robistack/README.md). Its entry point uses supporting resources that must stay alongside it. Maintenance records live in `docs/robistack/`; validation, tests, and development dependencies live in `tooling/robistack/`. Install selected active skills rather than the entire repository, which also contains archived skills.

Common locations include:

- `~/.pi/agent/skills/`
- `~/.config/opencode/skills/`
- project-local skill directories, if your agent supports them

Then invoke the skill by name through your agent workflow.

## Authoring new skills

If you want to add more skills to this repo, check the existing skills for reference patterns. For guidance on skill structure and conventions, refer to the skill-creator skill or explore active skills like `spec-planner`.

## License

MIT — see [LICENSE](./LICENSE).

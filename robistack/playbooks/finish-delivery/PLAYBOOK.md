# Finish a coding task

This is the shared completion path for approved feature, bug-fix, refactoring, and spec-implementation work.

1. Complete relevant local [verification](../../references/verification.md).
2. Run the mandatory [cleanup passes](../cleanup/PLAYBOOK.md#before-publication), inspect accepted changes, and rerun affected checks.
3. Follow [PR publication](../pull-requests/PLAYBOOK.md#publish), including its [pre-push Plannotator review](../pull-requests/PLAYBOOK.md#pre-push-plannotator-review), requesting **no separate watcher** because this coding task owns CI repair. Preserve existing PR metadata unless creating it or an update is needed to accurately describe this task's changes; explicit metadata-preservation instructions win.
4. Confirm the published head. Inspect required CI for that exact head using [checks](../pull-requests/PLAYBOOK.md#inspect-checks) and the [helpers](../../scripts/README.md). Wait with the host's actual background/wait mechanism; track the target head and stop an obsolete watcher if work moves to a newer head.
5. Investigate completed failures, fix in-scope causes, validate locally, rerun affected cleanup, complete the pre-push Plannotator review, and push. Required CI repair is authorized within the approved design. A materially different solution returns to approval. Repeated failure under the same premise invokes [Question the premise](../../principles/question-the-premise.md), not an unbounded retry loop.
6. Finish only when required checks and acceptance are established. Missing required-check knowledge, access, external infrastructure, or an unresolvable failure is a reported blocker. Do not disable checks, bypass protections, or label skipped/pending jobs as passes.

The report includes the PR URL, published revision, behavior delivered, actual validation, material principle citations, and any unresolved work.

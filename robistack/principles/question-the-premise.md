# Question the premise

## Integrate a requirement into the whole design

When integrating a new requirement, read all affected files and understand the current design. Ask, "if we were writing this from scratch with this new requirement, what would we build?" Treat the requirement as a foundational assumption rather than adding another special case to the existing design.

Think through the whole coherent design, then deliver it incrementally. Propagate the change through every affected reference, including types, docs, examples, and rationale sections. Compare that shape with a local patch, accounting for agreed scope and migration cost.

## Test the shared premise before another fix

When two or more fixes that share one premise fail the same gate, suspect the premise rather than producing another fix that assumes it. Each failed fix is evidence against the belief it assumed, and a third fix on the same premise spends effort where the evidence already says the cause is not.

1. Write down the premise in one sentence. Name the assumption every failed fix shared.
2. Before the next fix, find an observation that would come out differently if the premise were false, and make it. Look at how the failures are distributed across actors, runs, and inputs, not only at how large they are. Retain the observation and enough method and run context to interpret it.
3. Follow the evidence. If it contradicts the premise, the cause is elsewhere, so look for what the failures have in common that the premise did not predict. If it confirms the premise, ask the next "why" in the root-cause investigation, because the earlier fixes may have treated a consequence instead of the cause.
4. Consider removing the condition rather than compensating for it. If the evidence shows one part always lands on the losing side, change what puts it there. A return path, shared pool, batched hand-off, or periodic rebalance may leave the cause in place and add work on every run. Compare the actual mechanisms before choosing.

Do not start another speculative fix until the premise is written and tested. Reuse existing tools for the observation. Make it rerunnable when that materially improves the evidence, following [Encode lessons](encode-lessons.md#make-work-rerunnable). An observation you cannot make stops speculative fixes.

A result that matches the premise's prediction rules out the alternatives you tested, not every possible cause. Keep the observation as evidence either way.

This diagnostic questions a fact the current design assumes. The requirement-driven redesign above asks what to build given a new fact.

## Fix the cause rather than concealing the symptom

The symptom is where a wrong state became visible. The root cause is the first place the system did something it should not do, or failed to handle a state it should handle. A symptom fix hides the evidence and leaves the fault free to surface somewhere else.

Reproduce the failure first. Ask why until the answer is a wrong decision in the code, not a consequence of an earlier one. When stuck, instrument the path and read the actual error and the actual state instead of guessing.

Ask whether the state that triggered the symptom is legitimate. If the system may be in that state, the code that broke on it is the root cause, and handling the state there is the fix. If the state should never exist, a check where it broke hides the bug, so find what produced the state. Guards, retries, swallowed errors, clamped values, and discarded state are the usual ways to hide a bug. Legitimate boundary guards remain necessary when they enforce the actual contract.

Search for the pattern as well as the instance. Inspect sibling modules and callers for the same mechanism. Fix equivalent instances within the approved fix scope and surface additional work.

If the deciding fact took a deep dig to find, propose the cheap, always-on signal that would have shown it at first look, such as a log line, metric, or assertion at the boundary. Adding it is a separate change that needs its own scope.

A workaround needing a paragraph-long comment is a diagnostic to investigate its design, not proof the code is wrong. Preserve useful rationale and uncertain constraints while checking them.

For a failure after restart, suspect stale persistent state before changing code. Inspect config files, caches, lock files, and serialized state. If an authorized experiment clearing owned disposable state restores behavior, prioritize state validation and reconciliation as the likely fix. Preserve the original evidence. Clearing state is not itself a durable fix.

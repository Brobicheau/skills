# Test behavior

A test is a claim about what the code does for its users: a caller, an end user, or another service. Behavior is what those users can observe through the interface they use, including return values, errors, state they can read back, and effects on systems outside the code, such as a request sent, a row written, or a message emitted. Implementation is what they cannot observe: private helpers, internal call order, intermediate data, and which internal collaborator did the work. Derive expected results from a requirement, protocol, invariant, or independent oracle instead of calling or copying the implementation to obtain its own answer.

## Judge a test against two edits

- **Break the behavior.** Make the code return a wrong value, skip an effect, or do the effect twice. If the test still passes, it proves nothing. The usual causes are an assertion looser than the contract, an expected value computed by the code under test, a restated constant, config default, table row, or prompt string that never runs the code reading it, and an assertion on data the test built without calling the subject.
- **Change the internals.** Keep every observable result the same and restructure the code underneath. If the test now fails, it is pinned to the implementation. It will need a rewrite on every refactor and still catches no bug.

Keep a test that catches the first edit and survives the second. Rewrite or delete the rest. To write one that does both, drive the code through its users' interface with a concrete input, derive the expected value from the requirement, and assert what the contract promises, no less and no more.

## Let the contract decide

The contract decides, not the shape of the assertion. Loose assertions such as `toBeDefined`, `toBeTruthy`, `not.toThrow`, and `toBeGreaterThan(0)`, and call-only assertions such as `toHaveBeenCalled`, are diagnostics to read against the rest of the test's positive coverage, not a blanket ban.

- When "an empty cart never charges" is the promise, an assertion that the payment client received no call is behavior. Pair it with a case where the charge happens, so the suite shows it can see a call.
- The payload a mocked external service receives is behavior, because that service observes it. A call to an internal helper is implementation, because no user can see it. For a mock, assert the payload rather than only that it was called.
- An empty result or `undefined` can be the exact answer when no record matches, and a hollow check when the test only needs some result.
- An exact error message pins wording no caller reads. The error type callers branch on is the contract.
- For a constant, test the mechanism that reads it with an input rather than repeating its value.
- A test can pin an invariant instead of a call, such as a key present in two tables, a parent that exists, or a `*.test-d.ts` type check. The invariant is the behavior.

## Choose a meaningful boundary

Use the smallest test boundary that protects the requirement, whether a pure function, real integration, meaningful property, concurrency scenario, or UI interaction. A property needs an independent invariant and inputs that could expose a defect. Coverage measures reachability, not fault detection. Assertions about implementation wording or structure need a real contract to justify them.

It does not require adding tests for every reversible low-impact edit. Choose verification proportional to the actual behavioral risk and the selected playbook.

---
name: test-value
description: Evaluate test value when choosing tests to write, reviewing new or changed tests, or assessing an existing test suite.
---
Evaluate test value for the requested scope: choosing tests to write, reviewing new tests, or reviewing existing tests.

Favor tests that detect consequential bugs, tolerate behavior-preserving changes, and make failures easy to diagnose at proportionate cost.

Read the relevant implementation, consumers, tests, and helpers. Establish the meaningful contract and nearby coverage before judging individual tests. Assess:

- **Fault detection:** Name a plausible production bug that would make the assertion fail. Challenge it with missing work, empty/truncated output, wrong-source values, and incorrect ordering. Fixtures must separate competing decisions. Use an independent expected result, such as a known invoice total, so a mistake in the pricing formula cannot appear on both sides of the assertion. Compatibility claims need historical fixtures.
- **Meaningful behavior:** Connect the assertion to a consequence for a current consumer. Property-copying and forwarding tests usually add little unless a mapping, protocol, or compatibility mistake has a concrete consequence.
- **Dependence on the past:** Flag tests that assert an earlier change stays made, such as a removed feature still being gone or a moved module being absent from its old path. Restoring that code would be a decision, so the test can fail with no regression for any consumer. The test has value only if a current consumer relies on the absence: checking that the old exporter source file no longer exists records a refactor, while checking that the public API rejects a retired format protects callers who depend on that rejection. Regression tests for fixed bugs and compatibility tests over old data guard behavior consumers rely on now.
- **Implementation coupling:** Flag assertions or setup that enforce a choice the contract leaves open, such as object identity, private state, helper selection, call order, or exact formatting. Name the constraint and how to relax it. For example, a cart can combine two identical items into one entry while still reporting the correct quantity to the shopper. Compilation repairs are acceptable maintenance. Setup changes required by a behavior-preserving refactor in a still-compiling test indicate coupling.
- **Boundaries:** Exercise real production behavior with inexpensive real collaborators. Prefer test implementations over mocks for expensive dependencies. Trace what supplies the observed result. A stub returning its configured discount, a native button dispatching a click, or a value satisfying its declared type can all pass with the application logic bypassed. A click test exercises application behavior when it observes the resulting application state.
- **Contribution:** When tests cover the same behavior, identify a fault one catches that the other misses, or a failure it makes easier to diagnose. Two tests checking tax on the same basket may duplicate coverage. A checkout test can add coverage if it catches the wrong tax rate being passed to an otherwise correct calculator. Use review or static checks for framework conventions.
- **Reliability:** Control time, culture, shared state, dependencies, and scheduling. Reproduce races deliberately. Intermittent tests need repair or redesign; retries do not establish reliability. Expose environmental failures clearly.
- **Diagnostics and cost:** Require an understandable discrepancy and practical reproduction. Weigh execution, feedback delay, fixture upkeep, and investigation effort. Larger integration tests can be preferable when they express intent better and justify their cost. Minimize steps and assertions; each addition must catch a distinct plausible fault.

Recommend:
- For proposed tests: **write, refine, or skip**, with decisive scenarios and assertions.
- For test code: **retain**, **repair** fixable weaknesses, **redesign** the boundary or approach, or **remove** insufficiently valuable coverage.

Distinguish a worthwhile requirement with a defective test from coverage not worth having.

Report prioritized recommendations with source locations, decisive evidence, and the smallest appropriate improvement. Account for the requested scope; disclose sampling and uncertainties. Distinguish inspected, executed, and measured evidence from hypothetical counterexamples and estimated costs. Use qualitative judgments rather than invented scores.

Apply code changes only when implementation is also requested.

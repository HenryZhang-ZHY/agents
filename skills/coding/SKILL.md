---
name: coding
description: "Guide LLM Agents to code using the user's preferred workflow: clarify the problem, define the goal, use TDD with small iterations, and commit atomic units of work."
license: MIT
---

# Coding

Use this skill whenever an LLM Agent is asked to implement, fix, refactor, or otherwise change code.

## Principles

1. **Define the problem clearly.** A problem that can be described clearly in language is already mostly solved. Start by making the current problem explicit before coding.
2. **Define the target from the problem.** State the final goal for the current coding round so the agent knows what outcome it is optimizing for.
3. **Use TDD, with the highest-ROI tests only.** Drive coding with tests, in small, fast iterations. Tests are a means to confidence and design feedback, not a goal; every test must justify its maintenance cost. See "Testing Style".
4. **Make atomic git commits.** After completing each atomic unit of the coding task, create one commit for that unit before moving on.

## Testing Style

- **Test behavior, not implementation.** Assert what callers can observe (outputs, state changes, side effects at the boundary) through the public interface. A refactor that preserves behavior must not break any test. Don't test private methods, call order, or internal structure.
- **Prefer fast, small tests.** Favor unit tests of pure logic; add an integration test only where real wiring is the risk (I/O, persistence, protocol, config); keep end-to-end tests to a few critical paths. Use a slower layer only when a faster one cannot catch the bug.
- **Spend tests where risk is.** Cover core business rules, edge cases, boundaries, error paths, and every fixed bug (regression test). Skip trivial code (getters, pass-through, simple mapping) and anything the compiler or framework already guarantees.
- **One test per behavior, not per input.** Don't enumerate every imaginable case; pick representative cases per equivalence class and boundary. Use table-driven or property-based tests for input variations. If two tests would fail for the same reason, delete one.
- **Mock only at system boundaries** (network, clock, filesystem, third-party services). Prefer real objects or simple fakes for your own code; heavy mocking couples tests to implementation.
- **Keep tests readable and deterministic.** Name them after the behavior ("rejects expired token"), follow arrange-act-assert, and avoid sleeps, shared state, and order dependence.
- **Stop when confident.** Before adding a test, ask: "What real bug would this catch that existing tests miss?" If there is no answer, don't write it.

## Workflow

1. Clarify the problem in concrete language.
2. Derive the goal for the current coding round from that problem definition.
3. Break the work into atomic units that can be tested and committed independently.
4. For each unit:
   1. Write or update one focused test for the intended behavior (not for implementation details).
   2. Implement the smallest correct change.
   3. Run the relevant test.
   4. Commit the completed unit with an atomic git commit.
5. Continue with the next unit until the coding goal is complete.

---
name: tdd
description: Test-driven development with a red-green-refactor loop, one behavior at a time. Use when the user wants to build a feature or fix a bug test-first, says "TDD" or "red-green-refactor", or wants integration-style tests through public interfaces. Also the shaping rules `create-plan` wraps to set each task's RED target.
---

# Test-Driven Development

Tests verify behavior through public interfaces, not implementation. Code can change entirely; tests shouldn't. A good test reads like a specification ("user can checkout with valid cart"), exercises real code paths, and survives refactors. A bad test mocks internal collaborators, hits private methods, or verifies through a side channel (querying the database instead of using the interface). Warning sign: a test breaks on a refactor that changed no behavior.

Examples: [tests.md](tests.md). Mocking: [mocking.md](mocking.md).

## Anti-pattern: horizontal slices

**DO NOT write all tests first, then all implementation.** Bulk tests cover imagined behavior, pin the shape of things (signatures, data structures) rather than behavior, pass when behavior breaks, and commit you to a test structure before you understand the implementation.

Work in vertical slices (tracer bullets): one test → one implementation → repeat, each test informed by what the last cycle taught you.

```
WRONG: RED test1..test5, then GREEN impl1..impl5
RIGHT: test1→impl1, test2→impl2, test3→impl3 ...
```

## Workflow

### 1. Planning

Before writing code:

- [ ] Confirm with the user which interface changes are needed and which behaviors matter most. You can't test everything: focus on critical paths and complex logic, not every edge case.
- [ ] Look for [deep modules](deep-modules.md) (small interface, deep implementation) and design for [testability](interface-design.md).
- [ ] List the behaviors to test (not implementation steps) and get the user's approval.

Ask: "What should the public interface look like? Which behaviors are most important to test?"

### 2. Tracer bullet

Write ONE test for ONE behavior, see it fail (RED), write the minimal code to pass (GREEN). This proves the path end to end.

### 3. Incremental loop

Repeat for each remaining behavior: next test fails, minimal code passes. One test at a time, only enough code for the current test, don't anticipate future tests.

### 4. Refactor

After all tests pass, look for [refactor candidates](refactoring.md), running tests after each step. **Never refactor while RED.**

## Checklist per cycle

```
[ ] Test describes behavior, not implementation
[ ] Test uses public interface only
[ ] Test would survive an internal refactor
[ ] Code is minimal for this test
[ ] No speculative features added
```

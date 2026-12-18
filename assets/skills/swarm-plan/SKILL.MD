---
name: swarm-plan
description: Creates a dependency-aware implementation plan (task ids, depends_on, validation, complexity tier, parallel waves) that several agents can execute at once, saved as `<topic>-plan.md`. Use when the user asks for a "swarm plan", a plan for parallel or multi-agent execution, or a task breakdown with explicit dependencies. It is the planner phase `create-plan` wraps; for a spec's `PLAN.md` use `create-plan` instead. Plans only, never implements.
---

# Swarm-Ready Planner

Create implementation plans with explicit task dependencies for parallel agent execution. Works inside or outside Plan Mode.

## Principles

1. **Explore the codebase**: architecture, patterns, existing implementations, frameworks in use.
2. **Fresh docs first**: use Context7 (or web search if unavailable) for ANY external library, framework, or API before planning tasks, so APIs and parameters are version-accurate.
3. **Ask, don't assume**: clarify scope, constraints, and priorities at any point. Offer a recommendation with every question. Use AskUserQuestion / request_user_input if available.
4. **Explicit dependencies**: every task declares `depends_on`, enabling maximum parallelism.
5. **Atomic tasks**: each is executable independently by a single agent.
6. **Rated complexity**: each task names the cheapest model tier that can run it safely.
7. **Review before yield**: a subagent reviews the plan for gaps before you finalize.

## Process

1. **Research** the codebase. If the architecture is unclear or missing, STOP and ask the user before moving on; otherwise continue.
2. **Fetch docs** for external dependencies (Context7).
3. **Clarify**: anything ambiguous or doable several ways gets a question now, not an assumption.
4. **Write the plan** with the task format below.
5. **Save** to `<topic>-plan.md` in the CWD.
6. **Subagent review** (below), then revise on actionable feedback.

### Task format

Every task MUST have:
- **id**: unique (`T1`, `T2.1`)
- **depends_on**: task IDs that must finish first (`[]` for root tasks)
- **description**: what it accomplishes
- **location**: file paths involved
- **validation**: how to verify completion
- **complexity**: `low` | `medium` | `high` (executor tier, below)

```
T1: [depends_on: []] Create database schema migration
T2: [depends_on: []] Install required packages
T3: [depends_on: [T1]] Create repository layer
T4: [depends_on: [T1]] Create service interfaces
T5: [depends_on: [T3, T4]] Implement business logic
T6: [depends_on: [T2, T5]] Add API endpoints
T7: [depends_on: [T6]] Write integration tests
```

Tasks with empty or satisfied dependencies run in parallel (T1, T2).

### Task complexity (executor tier)

Rate every task, as written once its scope and validation are concrete, so the executor can delegate it to the cheapest model that will get it right:

- `low`: mechanical and localized: one or two files, an existing pattern to copy, behavior fully pinned by the validation (wiring, config, copy, small utils, renames, straightforward CRUD). A fast, cheap model is enough.
- `medium`: multi-file logic, moderate coupling, async or data-fetching nuance, UI interaction states, a new pattern inside an established module. A balanced mid-tier model.
- `high`: security or permissions, schema / migrations / data integrity, concurrency, public API or contract changes, cross-domain work, a design decision left to the implementer, or anything where a missed defect is expensive. The strongest model.

When torn between two levels, pick the higher. A task that keeps landing on `high` because it is broad is usually two tasks.

### Subagent review

After saving, spawn a subagent:

```
Review this implementation plan for:
1. Missing dependencies between tasks
2. Ordering issues that would cause failures
3. Missing error handling or edge cases
4. Gaps, holes, gotchas.

Provide specific, actionable feedback. Do not ask questions.

Plan location: [file path]
Context: [brief context about the task]
```

## Plan Template

```markdown
# Plan: [Task Name]

**Generated**: [Date]

## Overview
[Summary of task and approach]

## Prerequisites
- [Tools, libraries, access needed]

## Dependency Graph

[Visual representation of task dependencies, e.g.]
T1 ──┬── T3 ──┐
     │        ├── T5 ── T6 ── T7
T2 ──┴── T4 ──┘

## Tasks

### T1: [Name]
- **depends_on**: []
- **location**: [file paths]
- **description**: [what to do]
- **validation**: [how to verify]
- **complexity**: [low | medium | high]
- **status**: Not Completed
- **log**: [leave empty, to be filled out later]
- **files edited/created**: [leave empty, to be filled out later]

[... one block per task ...]

## Parallel Execution Groups

| Wave | Tasks | Can Start When |
|------|-------|----------------|
| 1 | T1, T2 | Immediately |
| 2 | T3, T4 | Wave 1 complete |
| 3 | T5 | T3, T4 complete |

## Testing Strategy
- [How to test]
- [What to verify]

## Risks & Mitigations
- [What could go wrong + how to handle]
```

## Rules

- Every task has an explicit `depends_on` and a `complexity`.
- Do NOT implement; only create the plan.
- Use Context7 for external dependencies before finalizing tasks; ask wherever ambiguity remains.

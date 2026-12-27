---
name: create-spec
description: Write a SPEC.md in the problem space (the what, not the how) for a feature, product, or system, using Spec-Driven Development. With backlog context, one spec maps to one epic and unifies every child story. Use when the user wants to write a spec, define requirements, capture what needs to be built, or start the SDD workflow.
---

# Spec Creator

## Contract

- **Role:** higher-order spec authoring skill
- **Entrypoint type:** public entrypoint
- **Upstream:** new idea, feature request, epic/capability issue, or problem statement
- **Delegates to:** none
- **Downstream:** reviewed `SPEC.md`, then usually `create-plan` or `implement-spec`
- **Entry conditions:** brain domain can be resolved, or the user scaffolds one first under `brain/domains/<domain>/`
- **Stop conditions:** `SPEC.md`, brain index, and brain log are updated, then wait for user review

Creates `SPEC.md` files that stay in the problem space: what to build, who it is for, why it matters, what counts as done, and what is out of scope. No implementation detail.

When backlog context exists, one `SPEC.md` maps to one parent epic/capability issue and covers its full scope. If the epic has child stories, the spec explicitly incorporates and unifies the requirements of all of them.

Output: `brain/specs/<domain>/<folder-name>/SPEC.md`.

## Quick start

1. Read `brain/AGENTS.md` first. Stop if the brain is not bootstrapped. Read `brain/brain.config.json` (keys in `brain/AGENTS.md` → Project configuration). If it is absent, use the defaults listed there.
2. Read [references/discovery.md](references/discovery.md) and orient yourself in the right brain domain before asking questions.
3. If backlog context exists, read the parent epic and every child story before asking questions.
4. If the user did not provide a concrete request, ask for a rough description first.
5. Read [references/questioning.md](references/questioning.md) and ask only the clarifying questions needed to write a trustworthy spec.
6. Read [references/folder-naming.md](references/folder-naming.md) to resolve the domain and spec folder path.
7. Read `assets/SPEC-TEMPLATE.md` and write the spec: use the template structure, then remove all template scaffolding. Name the target persona(s) in Context from `<personas>`, using its segment names verbatim. When `paths.personas` is `null`, name the roles affected and add an open question asking who the users are.
8. **If the spec starts from an approved `prototype` winner** (handed over by `prototype` Phase 6 in this run, or cited by the user by path and route):
   - when the reviews' iterate loop changed the winner, check the user approved it as changed (`prototype`'s approval gate). If they did not, or `CHANGES.md` next to the saved reviews says `approved: no`, show the winner's route and each applied change with its exact values, and wait for the user's approval before writing anything; a change the user reverts goes back to its review as a decision;
   - when the state sweep ran (`STATES.md` next to the winner), check it reads `approved: yes`. If it reads `approved: no`, show the state gate (each state's screenshots, the decisions taken on the built states, the Needs you picks, the `real only` rows) and wait for the user's approval before writing anything. Then fold it per [references/flow-map.md](references/flow-map.md) → The state sweep and write the spec folder's `STATES.md` matrix;
   - cite it in `SPEC.md` by path and route;
   - inherit its exact values (easing, durations, layout, states, copy) as decisions;
   - list what the prototype faked (endpoints, permissions, real data) under open questions.

   When a **`ux-advisor` review** or a **`ui-reviewer` review** came with it (in context, or saved next to the surviving variant as `UX-REVIEW.md` and `UI-REVIEW.md`), read [references/flow-map.md](references/flow-map.md) and follow it: one acceptance criterion per decision, a UX and a UI finding on the same element merged into one criterion, the other review sections routed to Constraints, Open Questions and the Decision Log, and the `FLOW.md` map (from the UX review only; UI criteria need no row in it).

   When the user rejects a finding, offer to append it, with the reason, to its reviewer's page → Suppressed findings: `brain/chore/ux-review.md` for a UX finding, `brain/chore/ui-review.md` for a UI finding. Create the page on first use; leave the Project bar of `ui-review.md` for the user. Never spawn `ux-advisor` or `ui-reviewer` yourself: they run only from `prototype`.
9. **If the spec is user-facing and no prototype review exists** (any acceptance criterion maps to a screen, form, navigation, or interaction a user perceives), write no `FLOW.md`. Say in one line that no UX or UI review ran, and suggest the user run **`prototype`** when a visual or interaction direction is open or the flow's states have never been seen rendered. `prototype` starts only on the user's request: never trigger it unasked; resume when the user brings a winner.
10. Read [references/spec-quality-bar.md](references/spec-quality-bar.md). **Gate — `review.mode` ∈ {total}:** verify the spec against that bar **without spending orchestrator context**: delegate to the **`adversarial-verifier`** agent in quality-gate mode, briefed self-contained with the draft `SPEC.md` (and `FLOW.md` as a map, if written) and the quality bar as its rubric. Treat any BLOCKER it returns as a must-fix before saving. Skip only if the agent is absent; if your tool cannot spawn subagents, run its charter inline instead (see `brain/AGENTS.md` → Advisor subagents). — otherwise self-check the spec against the quality bar, offer the verifier pass in one line, and continue.
11. Read [references/brain-bookkeeping.md](references/brain-bookkeeping.md) to update `index.md`, `<domain>-specs.md`, `log.md`, and the feature-improvement entries the spec took up or left out. Do not skip it: bookkeeping happens in the same run.
12. Read [references/handoff.md](references/handoff.md) to choose the next-step recommendation, present the spec and stop after user review.

## Project Advisors

The shipped **`adversarial-verifier`** (spec quality gate, per `review.mode`) is already wired into the Quick start steps above. **`ux-advisor`** and **`ui-reviewer`** are not spawned here: they run only from `prototype`, and this skill consumes their reviews (step 8). List any *additional* project-specific advisors here (e.g. a domain or security expert) and init-brain will pick them up. When a trigger matches, delegate via the `Agent` tool with `subagent_type: "<agent-name>"`, briefed self-contained.

<!-- init-brain:advisors:start -->
_No project advisor agents detected beyond the shipped defaults. If this project defines more agents under `.claude/agents/` or `.agents/agents/`, list each here as: **`<name>`** — trigger — when to delegate._
<!-- init-brain:advisors:end -->

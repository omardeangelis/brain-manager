---
name: adversarial-review
description: Two-stage adversarial quality gate for a code change. The review-classifier agent writes a routing RUBRIC.md, one independent adversarial-verifier runs per concern, and their verdicts become a SHIP / DO-NOT-SHIP REPORT.md that docs-maintenance can ingest. Covers a standalone diff, branch or PR (case A) and a spec implementation under brain/specs/<domain>/<spec>/ (case B). Use on /adversarial-review, or when a change needs an independent, bias-free gate before it ships.
---

# Adversarial Review

## Contract

- **Role:** higher-order review orchestrator (public entrypoint)
- **Upstream:** a code change ready for review — a branch/PR diff (case A), or a spec implementation produced by `implement-spec` (case B)
- **Trigger:** explicit invocation (`/adversarial-review`, or the user asking for a review) works in every `review.mode`. `implement-spec` starts it on its own only under `review.mode: total` (see `brain/AGENTS.md` → Project configuration → Review modes). The mode decides who starts this skill, never what it does.
- **Required agents:** `review-classifier` (Stage 1, routing), then `adversarial-verifier` (Stage 2, fan-out) — order non-negotiable
- **Downstream:** `docs-maintenance` ingests the saved `REPORT.md` (folds confirmed durable findings into `<techDebt>/`, backlinks, marks ingested)
- **Entry conditions:** a resolvable change set (diff/files) exists; the root `AGENTS.md` (fallback: `CLAUDE.md` when no `AGENTS.md` exists) is readable so the project's gates are known; for case B the spec folder under `brain/specs/<domain>/<spec>/` exists
- **Stop conditions:** `RUBRIC.md` + `REPORT.md` are written in the output folder, brain bookkeeping is synced, and the verdict plus any human-in-the-loop checklist are surfaced — then wait

This skill is a quality gate. It never fixes code and never implements. It produces an independent, source-grounded verdict (`SHIP` / `DO NOT SHIP`) backed by per-concern adversarial verification, and persists it as a reviewable brain artifact.

## Required agents

- `review-classifier` (Stage 1) produces the routing RUBRIC, once per review. Never decide verifier count, complexity, impact or human-in-the-loop by hand.
- `adversarial-verifier` (Stage 2) runs once per `passes[]` entry of the RUBRIC, each with a clean context and a single isolated charter.

Delegate via the `Agent` tool with `subagent_type: "review-classifier"` / `"adversarial-verifier"`. If a required agent is unavailable, stop clearly and report the missing dependency.

## Procedure

1. **Read the project.** The root `AGENTS.md` (fallback: `CLAUDE.md`) for the real gates (build/test/lint commands, contract/codegen chains), then `brain/AGENTS.md` for the knowledge-base schema — stop if the brain is not bootstrapped. Read `brain/brain.config.json` (keys in `brain/AGENTS.md` → Project configuration; absent → the defaults listed there). Never assume a stack, a layout or a path.
2. **Resolve scope** — [references/scope-and-naming.md](references/scope-and-naming.md). Pick case A or B (table below) and state it in the conversation, gather the change set from git/PR state, resolve the domain and the output folder. Never run anything against an undefined change set. For case B, load the spec working set: `SPEC.md`, plus `FLOW.md`, `PLAN.md`, `IMPLEMENTATION-NOTES.md` when present.
3. **Classify** — [references/classification-phase.md](references/classification-phase.md). Run `review-classifier` on the change set, validate its RUBRIC, save `RUBRIC.md` from [assets/RUBRIC-TEMPLATE.md](assets/RUBRIC-TEMPLATE.md).
4. **Verify** — [references/verification-phase.md](references/verification-phase.md). When the RUBRIC charters a UI pass, serve its routes first (below). Spawn one `adversarial-verifier` per pass, in parallel, each with its charter, its artifact slice, the in-scope project non-negotiables and (case B) the acceptance criteria it must check; map each pass's `complexity` to a model tier. Stop a server you started once the UI pass returns.
5. **Synthesize** — [references/report-synthesis.md](references/report-synthesis.md). Consolidate the verdicts into `REPORT.md` from [assets/REPORT-TEMPLATE.md](assets/REPORT-TEMPLATE.md): every BLOCKER/MAJOR attributed to its verifier and located by `file:line`, every PASS with its evidence. `DO NOT SHIP` if any verifier holds an unresolved BLOCKER or a CONTRADICTED claim. When the RUBRIC set `reviewImpact: critical` / `humanInLoop: true`, the report MUST carry a step-by-step checklist a human is required to follow before anything proceeds.
6. **Bookkeeping** — [references/brain-bookkeeping.md](references/brain-bookkeeping.md). Frontmatter with ingest tracking, `brain/index.md` (Reviews), `brain/log.md`, and (case B) the spec backlinks.
7. **Stop** — [references/stop-conditions.md](references/stop-conditions.md). Present the verdict, the improvement candidates and the next step, then wait.

### Two cases

If the user did not say, infer it: a named or resolvable spec folder → case B; otherwise case A.

| | Case A — standalone | Case B — spec implementation |
|---|---|---|
| Target | a branch, PR, path glob or the working tree, no spec in scope (ad-hoc reviews, refactors, hotfixes) | a spec folder exists at `brain/specs/<domain>/<spec>/` and was implemented, usually by `implement-spec` |
| Output folder | `<reviews>/<slug>/` (create `<reviews>/` if missing) | the spec's review folder, per `review.location`: `brain/specs/<domain>/<spec>/` (`spec-folder`, next to `SPEC.md`) or `<reviews>/<domain>/<spec>/` (`review-tree`) |
| Acceptance contract | derived rubric (no spec) | `SPEC.md` acceptance criteria; `FLOW.md` only locates them in the flow, it is not a second contract |
| Backlinks | none to a spec | `SPEC.md`, `PLAN.md`, `FLOW.md`, `IMPLEMENTATION-NOTES.md` |
| `docs-maintenance` | ingest on request; tech debt under the best-fit domain | ingested alongside the spec; folds findings into `<techDebt>/<domain>/<spec>.md` |

### UI pass: serve the route

When `RUBRIC.md` charters a UI pass (a charter beginning `UI pass:`), the verifier judges the rendered page with the `ui-review` skill, and it stays read-only: it never starts anything. Before the verification phase, you serve the page:

1. **Start or locate the dev server** with the dev command the root `AGENTS.md` (fallback: `CLAUDE.md`) documents. If a server already answers at its URL, use it. Otherwise start the command in the background, note that you started it, and wait until the URL answers.
2. **Map each changed surface to a route,** from the spec's prototype route (case B), the `PLAN.md` task that built the surface, or the project's router (the route that renders the changed component).
3. **Pass the URLs in the verifier's brief,** one per changed surface (`references/verification-phase.md` → UI pass only).
4. **Stop the server after the UI pass returns,** only if you started it. A server you found running stays up.

- **Without a route** (no dev command documented, the command fails, or no route renders a changed surface): run the pass on the code only, labelled `DEGRADED`, and write the reason under `REPORT.md` → Coverage.
- **Without the skill** (`ui-review` not installed: no `<skillsDir>/ui-review/SKILL.md`, where `<skillsDir>` is the `skillsDir` in `brain/.brain-manifest.json`, `.agents/skills` by default): run no UI pass and start no server; `REPORT.md` → Coverage says so in one line.

## Never do

- Run verifiers before the classifier, or size the fan-out (count, complexity, human-in-the-loop) by hand instead of from the RUBRIC.
- Merge two rubric passes into one verifier — one verifier, one isolated concern.
- Hardcode a stack, gate command, model vendor or output path — read gates from the root `AGENTS.md`, conventions and risk surface from `brain/`, paths from `brain/brain.config.json`, and map complexity to a model tier rather than a fixed id.
- Pass change authorship, praise, effort spent, prior approvals or "please approve" cues to a verifier — its detachment is the signal.
- Fix, edit or implement the reviewed code — this skill is a gate, not an executor. Findings flow to the user, and to `<techDebt>/` via `docs-maintenance`.
- Mark a review `ingested: true` by hand — only `docs-maintenance` sets that.
- Report `SHIP` while any verifier holds an unresolved BLOCKER or a CONTRADICTED claim.

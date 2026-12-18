---
name: docs-maintenance
description: Ingest a reviewed or implemented spec folder into the brain domain layer (flow pages, then concept pages, then ingest metadata), ingest adversarial-review REPORT.md files into the tech-debt store, and record tech debt from code changes made outside implement-spec. Use for "ingest this spec", "ingest the review report", "record the tech debt from this change", or after implement-spec / adversarial-review finishes.
---

# Docs Maintenance

## Contract

- **Role:** higher-order ingest and repo-docs orchestrator (public entrypoint)
- **Upstream:** reviewed or implemented spec folder, or a concrete code change that may require `brain/` updates
- **Delegates to:** internal flow-writing phase, then internal concept-writing phase
- **Downstream:** synced brain indexes, ingest metadata, brain log, updates to the tech-debt store (`<techDebt>/`), and the status of the feature-improvement entries an ingested spec took up (`brain/feature-improvement/`)
- **Stop conditions:** ingest bookkeeping complete, required docs updates complete, failures reported honestly

## Overview

**Primary:** synthesize `brain/specs/<domain>/<spec>/SPEC.md` (plus optional `FLOW.md`, `STATES.md`, `IMPLEMENTATION-NOTES.md`) into the brain domain layer: flow pages first, then concept pages, then ingest bookkeeping.

**Secondary:** ingest `adversarial-review` reports (`REPORT.md`). Reviews are not synthesized into flow/concept pages: durable findings fold into the tech-debt store, the review is backlinked, marked ingested and logged. See `## Secondary: Review Ingest`.

**Tertiary:** record tech debt from a code change made outside an `implement-spec` run (hotfix, refactor, chore) that leaves code and `brain/` disagreeing. Code is not a spec: nothing is written to flow/concept pages, only to the tech-debt store. See `## Tertiary: Code-Change Tech Debt`.

Read `brain/AGENTS.md` before touching any brain content, and `brain/brain.config.json` (keys in `brain/AGENTS.md` → Project configuration; absent → the defaults there). `<techDebt>`, `<reviews>` and `review.location` below come from it.

---

## Primary: brain Ingest Orchestration

Order matters: concept writing reads the existing flow pages to cross-link, so flow pages must exist first.

### Inputs

Accept a spec folder path (`brain/specs/<domain>/<spec>/`), a domain name + spec name, or an explicit `SPEC.md` path. Resolve to a full spec folder path; if still ambiguous, ask only for the missing folder.

A review folder or `REPORT.md` path (`<reviews>/<slug>/`, `<reviews>/<domain>/<spec>/`, or a `REPORT.md` in a spec folder with no spec ingest requested) routes to `## Secondary: Review Ingest` instead.

### Step 1: Guard

If `SPEC.md` frontmatter has `ingested: true`, exit with a clear no-op message. Error if it has no `domain:`.

### Step 2: Read the source

In order:
1. `SPEC.md` — mandatory; if missing, stop and report.
2. `FLOW.md` — optional flow map `create-spec` wrote from the `ux-advisor` review of an approved prototype. When present it is the primary, pre-structured source for flow extraction; reconcile it with `IMPLEMENTATION-NOTES.md` deviations where they conflict. The spec stays the source of truth.
3. `STATES.md` — optional state matrix `create-spec` wrote from an approved state sweep. Use it with `FLOW.md` → States as the branch and recovery states for the flow page (each row cites its criterion). Leave its **Reach it** cells out: they are test plumbing, not user-observable flow.
4. `IMPLEMENTATION-NOTES.md` — optional. If present, flows and concepts become `status: implemented`; otherwise `proposed`. If it has no YAML frontmatter, add it now:
   ```yaml
   ---
   domain: <domain from SPEC.md>
   type: implementation-notes
   spec: <spec id from SPEC.md>
   links:
     - "[[specs/<domain>/<spec>/SPEC]]"
   ingested: false
   last_ingested: null
   created: <today>
   updated: <today>
   ---
   ```
5. `REPORT.md` — optional, in the spec's review folder (`brain/specs/<domain>/<spec>/` under `review.location: spec-folder`, `<reviews>/<domain>/<spec>/` under `review-tree`). When present with `ingested: false` it is a supplementary source: its durable findings go to the tech-debt store and its backlink is added to the pages written below (Step 7). Never turn review findings into flow or concept pages.

Verify `brain/domains/<domain>/` exists with a `<domain>.md` index. If missing, scaffold it first: `<domain>.md` domain map, `<domain>-contract.md` (sections **Owns**, **Does Not Own**, **Invariants**), and empty `concepts/`, `flows/`, `decisions/` subfolders.

### Step 3: Extract flows

A flow is a **sequence of user or system actions with a defined start, steps, and end outcome**. Extract it per [references/flow-pages.md](references/flow-pages.md) → Extraction (how `FLOW.md` sections map, where to look otherwise). Per flow, record a descriptive `flow_name`, the trigger, actors, ordered steps with decision points, the terminal outcome, and (with notes present) deviations, surprises or blocked steps. If no multi-step sequence is discernible (e.g. a pure data-model spec), record the absence and skip flow writing.

### Step 4: Write flow pages

Apply the contract in [references/flow-pages.md](references/flow-pages.md) to every extracted flow. Wait for all to complete. If any flow write fails, stop immediately: do not start concept writing, and report the failure so the run resumes cleanly.

### Step 5: Extract concepts

A concept is a **domain entity or term with defined attributes, invariants, or bounded scope**. Extract per [references/concept-pages.md](references/concept-pages.md) → Extraction. Group related fields under one owning entity, never one concept per field. If no distinct entity is identifiable, record the absence and skip concept writing.

### Step 6: Write concept pages

Apply the contract in [references/concept-pages.md](references/concept-pages.md) to every extracted concept. Wait for all to complete.

### Step 7: Mark sources as ingested

Set `ingested: true` and `last_ingested: YYYY-MM-DD` in the frontmatter of `SPEC.md` and, if present, `IMPLEMENTATION-NOTES.md`. For the notes, also populate `links` with every flow and concept page written in Steps 4 and 6 (alongside the SPEC link from Step 2). This is the only moment the notes' links are updated.

If Step 2 found a `REPORT.md` with `ingested: false`, process it now per [references/review-ingest.md](references/review-ingest.md): fold durable findings into `<techDebt>/<domain>/<spec>.md`, backlink `[[<folder>/REPORT]]` into the flow/concept pages it bears on and the notes' `links`, then set the report's `ingested: true` / `last_ingested`. Never set `ingested: true` on a report any other way.

**Feature improvements.** When `IMPLEMENTATION-NOTES.md` is present, set each `brain/feature-improvement/` entry whose **Spec** line links this spec from `planned` to `done` and bump its `updated`. Never add an entry here: an improvement candidate in the notes' Out of Scope Observations with no outcome yet is proposed to the user (`brain/AGENTS.md` → Relationship to the feature-improvement store) and recorded only when they accept it.

### Step 8: Log entry

Append to `brain/log.md` (cap at 50 entries; drop oldest when over):
```md
## [YYYY-MM-DD] ingest | <spec title>
- Source: [[specs/<domain>/<spec>/SPEC]]
- Flows written: <count>
- Concepts written: <count>
- Review ingested: [[<folder>/REPORT]] | none
```

### Step 9: Update brain index

If new pages were created, update the Concepts and Flows counts in the domain's row of the Domains table in `brain/index.md`.

### Resumability

Output pages are the checkpoints. On re-invocation: skip flows/concepts whose page has `ingested: true`; re-run Step 4 for any expected flow page that is missing before Step 6.

---

## Secondary: Review Ingest

A review is a point-in-time quality judgment, not durable domain knowledge, so its findings are **not** synthesized into flow/concept pages. Two triggers:

- **Alongside a spec (case B):** Step 2 finds the spec's `REPORT.md`; it is processed in the same run (Step 7).
- **Standalone (case A):** invoked on `<reviews>/<slug>/REPORT.md`; run only this path, there is no spec.

Follow [references/review-ingest.md](references/review-ingest.md) (guard on `ingested: true`, fold durable findings into the tech-debt store by appending, backlink in case B, mark ingested, log a `review-ingest` entry).

---

## Tertiary: Code-Change Tech Debt

Invoked on a commit, a commit range, a branch/PR, or the working-tree diff. `implement-spec` writes tech debt during its own run; this path covers every other code change.

Follow [references/code-change-ingest.md](references/code-change-ingest.md) (guard on an existing `From code change <ref>` section and on a still-running `implement-spec`, map the changed files to specs, keep only durable drift, workarounds, deferred cleanup and resolved entries, append a dated section to `<techDebt>/<domain>/<spec>.md`, log a `code-change` entry).

---

## Never Do

- Ingest a spec, `IMPLEMENTATION-NOTES.md` or `REPORT.md` with `ingested: true` — exit early / treat as already reflected
- Synthesize review findings into flow or concept pages — they fold into the tech-debt store and backlinks only
- Write flow, concept or spec pages from a code change — record the drift in the tech-debt store instead
- Write a `brain/feature-improvement/` entry the user has not accepted — propose it instead
- Proceed to concept writing when a flow write has failed
- Document speculative or future-state features as current truth
- Put agent task instructions inside human-facing docs pages

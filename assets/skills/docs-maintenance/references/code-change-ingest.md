# Code-Change Ingest

Use this reference for the `## Tertiary: Code-Change Tech Debt` path: a code change made outside an `implement-spec` run (a hotfix, a refactor, a chore, a dependency bump) that may leave the code and `brain/` disagreeing.

Code is not a spec, so this path never writes flow or concept pages: those change only through a spec ingest. It records the disagreement in the tech-debt store, where the next person working on that spec will find it, and closes entries the change resolved.

Read `brain/brain.config.json` first (keys in `brain/AGENTS.md` → Project configuration; absent → the defaults there): `paths.techDebt` (`<techDebt>`) decides every path below.

## Resolve the change

Accept a commit, a commit range, a branch or PR (diff against its base), or the working-tree diff. Normalize to one diff and one stable reference `<ref>`: the short SHA, `<base>..<head>`, or `PR #<n>`. Read the whole diff before judging anything.

## Step C1 — Guard

Search `<techDebt>/` for a `From code change <ref>` heading. If one exists, exit with a clear no-op message: this change is already recorded.

If a changed file belongs to a spec whose implementation is still running (its `PLAN.md` has open tasks and its `IMPLEMENTATION-NOTES.md` is not `ingested: true`), leave that spec alone and say so: `implement-spec` owns its tech-debt file during the run.

## Step C2 — Map the change to specs

For each changed file, find the spec it implements: the touched-files list in `brain/specs/<domain>/<spec>/IMPLEMENTATION-NOTES.md`, then the `links` and source references of the domain's flow and concept pages, then the domain contract's **Owns**. A file no spec claims goes to the best-fit domain; with no domain either, use `_unscoped`.

## Step C3 — Decide what is durable

Durable, so it is recorded:
- **Drift**: behavior that now differs from a flow or concept page, or from the spec's acceptance criteria.
- **Workaround**: a shortcut taken on purpose that someone will have to undo.
- **Deferred cleanup**: work the change explicitly leaves for later (a TODO with a reason, a flag left on, a duplicated path).
- **Resolved**: an existing tech-debt entry this change fixes.

Not durable, so it is skipped: a refactor that keeps behavior, a bug fix that restores documented behavior, formatting, renames, test-only changes. If nothing is durable, say so and skip to Step C5: no file is created.

Judge only what the diff shows. Never record debt you infer from code the change did not touch.

## Step C4 — Write the tech-debt store

Target file: `<techDebt>/<domain>/<spec>.md` when a spec claims the file; otherwise `<techDebt>/<domain>/<slug>.md`, with `<slug>` a short kebab-case name for the area. Create it if absent; **append**, never overwrite. Use this shape:

```md
## [YYYY-MM-DD] From code change <ref>

- **[Drift | Workaround | Deferred cleanup]** <what differs, in plain words> — `file:line`
  - Documented as: [[<flow, concept or spec page>]] (or "not documented")
  - Impact: <who or what it affects>
  - To resolve: <what would close it>
- **[Resolved]** <the entry it closes, quoted by its heading and first words> — `file:line`
```

Write for a person who has not read the diff: say what the product does now and why that matters, then point at the code. Resolving an entry never deletes it: the `[Resolved]` line under the new dated section is the record.

When drift means a flow or concept page is now wrong, the entry says so in **Documented as**, and the run summary suggests updating the spec with `create-spec` so a later ingest fixes the page.

## Step C5 — Log

Append to `brain/log.md` (cap at 50 entries; drop the oldest when over):

```md
## [YYYY-MM-DD] code-change | <ref>
- Tech-debt pages: `<techDebt>/<domain>/<file>.md` | none
- Entries: <n> added, <n> resolved
```

## Never do

- Write flow, concept or spec pages from code: record the drift instead.
- Write to a spec's tech-debt file while its `implement-spec` run is still open.
- Overwrite or delete an existing tech-debt entry: always append a dated section.
- Record debt the diff does not show, or record the same `<ref>` twice.
- Put agent instructions in a tech-debt page: it is read by people.

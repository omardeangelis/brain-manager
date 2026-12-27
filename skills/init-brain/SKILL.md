---
name: init-brain
description: Set up, migrate or upgrade the `brain/` knowledge base and its spec-driven skill suite in a project. Drives the `brain` CLI for the file mechanics and keeps the judgment — fresh scaffold vs migration, folding legacy docs/specs/tech-debt into brain, wiring project advisors, the frontend stack profile, the root AGENTS.md, verification. Use when the user says "set up brain", "init brain", "initialize the knowledge base", "migrate our docs into brain" or "upgrade brain".
---

# Init Brain

Bootstraps the `brain/` knowledge base and the spec-driven skill suite into the **current project**. The **`brain` CLI** does the mechanical work (scaffolding, installing skills, manifest bookkeeping); this skill is the judgment on top: it chooses the mode, folds legacy content in, classifies advisor agents, and verifies the result.

## What a run produces

- **`brain/`**: `AGENTS.md`, `CLAUDE.md`, `index.md`, `log.md`, the `raw/ specs/ domains/ chore/ tech-debt/ feature-improvement/ review/` layout, and `brain/.brain-manifest.json`, which keeps future `brain upgrade` runs safe.
- **`brain/brain.config.json`**: the review mode the user chose and where the project keeps its tech debt, reviews and personas. Every suite skill and agent reads it, so installed files never need editing to fit the project. Personas that lived inside an agent or the router are extracted verbatim to **`brain/personas.md`**.
- Twelve skills installed **once** into the canonical **`.agents/skills/`**, with each chosen provider symlinked into it (`.claude/skills → ../.agents/skills`, …): nine process skills — **create-spec, create-plan, grill-me, tdd, swarm-plan, implement-spec, docs-maintenance, adversarial-review, prototype** (on the user's request only) — plus **design-engineering** (motion-craft reference), **ui-review** (the static-UI bar and probes) and the **agent-browser** tool skill. `agent-browser` is the upstream discovery stub: the usage guide comes from the installed CLI via `agent-browser skills get core`; the CLI itself is a separate `npm i -g agent-browser`.
- Five shipped **advisor subagents** installed into **`.agents/agents/`** and symlinked into each capable provider (`.claude/agents → ../.agents/agents`): `ux-advisor` (UX of an approved prototype winner), `ui-reviewer` (its static UI, measured with the `ui-review` probes), `design-engineer` (motion and interaction craft), `adversarial-verifier`, and `review-classifier`.
- **`brain/chore/motion-stack.md`**: the detected frontend stack and, for anything but React on the web, a researched translation of the React APIs the `design-engineering` references use.
- A canonical root **`AGENTS.md`** (read natively by ~20 tools) with `CLAUDE.md → AGENTS.md`: the home of the project's gates, with a pointer to `brain/`.
- A **`## Project Advisors`** block in create-spec / create-plan / implement-spec listing any *additional* advisor agents found in the repo.

## Contract

- **Role:** project bootstrap / migration / upgrade orchestrator (drives the `brain` CLI)
- **Upstream:** a target repo (the CWD) that wants the brain + spec-driven workflow
- **Delegates to:** the `brain` CLI for all file mechanics; optionally one subagent to classify detected advisor agents; the installed `design-engineering` skill's stack-adaptation procedure for the stack profile
- **Stop conditions:** `brain doctor` passes, advisors wired, verification report printed. In migration mode, old sources are deleted **only after explicit user confirmation and a content-presence check**.

## Step 0 — Resolve the CLI

```bash
BRAIN=""
if command -v brain >/dev/null 2>&1; then BRAIN="brain"
else
  # Maintainer setup: this skill is symlinked out of the brain-manager repo.
  for c in "$HOME/.claude/skills/init-brain" "$HOME/.agents/skills/init-brain"; do
    [ -e "$c/SKILL.md" ] || continue
    repo="$(dirname "$(dirname "$(cd "$c" && pwd -P)")")"
    [ -f "$repo/dist/bin.js" ] && BRAIN="node $repo/dist/bin.js" && break
  done
fi
[ -z "$BRAIN" ] && BRAIN="npx -y brain-manager"
echo "BRAIN command: $BRAIN"
eval "$BRAIN --version"
```

**Remember the printed command.** Shell state does not persist between your commands, so wherever this skill or its references say `$BRAIN`, substitute the resolved command literally (e.g. `node /path/to/brain-manager/dist/bin.js scan`). If even the npx fallback fails, stop and tell the user to install the CLI (`npm i -g brain-manager`).

## Step 1 — Scan, then confirm the choices

```bash
$BRAIN scan
```

The scan reports legacy stores, loose specs, agent definitions, installed skills, the canonical-skills state, the AI providers present (`provider` lines, `skills-capable` or `router-only` — see [references/providers.md](references/providers.md)), the frontend stack (`frontend` lines plus a `frontend:` verdict), and the project context (`persona-source`, `tech-debt-store`, `review-store`, `router` lines, and `config:` notes with a suggested value and reason per key). Surface the choices below with the scan findings as evidence — **never decide silently**:

**1. Mode** (legacy content could be moved or deleted — never pick migration silently):

- **A) Skills + fresh scaffold (fresh init)** — install the suite and an empty `brain/`. Recommend when there is no `brain/` and no legacy store worth absorbing.
- **B) Reorganize existing knowledge (migration)** — fold existing docs / loose specs / tech debt into `brain/`, repoint skills, remove old sources after confirmation. Recommend when the scan surfaced legacy doc stores, loose specs, or skills pointing at non-`brain/` paths.

When the scan reports `brain/ — present, manifest v<X>` with `<X>` older than the package, neither applies: it is an **upgrade** (Step 2). Say so instead of asking for a mode, and still confirm the other choices.

**2. Providers** — which AI tools to wire into `.agents/`. With `provider` lines, recommend wiring all of them and confirm; with none, ask which tools the user uses (default `claude` if unsure). Router-only tools (Codex, Cursor, Copilot, …) get no `skills/` dir: the root `AGENTS.md` covers them. Pass the ids as a comma-separated `--providers` list.

**3. Frontend stack — only when detection falls short.** A verdict naming one stack → state it, no question. `none detected`, `several frontends`, or a stack that contradicts the root `AGENTS.md` → ask which UI stack is in scope, offering the candidates plus "no UI in this repo" (common misses: server templates such as Django, Rails, Laravel, Phoenix; a UI in another repo). The answer feeds Step 4.

**4. Review mode** — how much clean-context review the flows start on their own (`brain/AGENTS.md` → Project configuration → Review modes): **`total`** (default: spec, plan and code), **`plan`** (plan only; code review on request), **`none`** (every review on request). Recommend the scan's `config: review.mode = … — <reason>` (a policy the root router states), else `total`. Explicit `/adversarial-review` works in every mode.

## Step 1b — Project context

Read [references/project-context.md](references/project-context.md) and decide with the user where the personas, the tech-debt store and the reviews live. Nothing is written yet: the decisions become flags in Step 2 (or `$BRAIN config set` calls on an existing brain).

## Step 2 — Run the chosen scenario

- **Fresh init** → `$BRAIN init --providers <ids> --review-mode <mode>` plus the Step 1b flags (`--review-location`, `--tech-debt-dir`, `--personas`, `--delegation`). It is additive (never overwrites), stamps dates, installs the suite and agents, creates the provider symlinks and the canonical `AGENTS.md`, writes the manifest and `brain/brain.config.json` (detected values ⊕ flags, each with its reason), and reports each path. Relay the config values and anything `adopted`, `kept` or `conflict`.
- **Existing brain, older version** (`brain/ — present, manifest v<X>`, older than `$BRAIN --version`) → follow [references/upgrade.md](references/upgrade.md): a previewed `$BRAIN upgrade`, conflicts that leave old and new behavior mixed, project context, carried-over advisor blocks and legacy twins, the router, and work in flight. It sends you back to Steps 3, 5 and 6.
- **Brain present, just adding providers** → `$BRAIN link --providers <ids>` (additive). Record the Step 1/1b decisions with `$BRAIN config set <key> <value>`.
- **Pre-CLI install** (`brain/ — present, no manifest`, suite as real files under `.claude/skills`) → adopt it in place with `$BRAIN init --skills-dir .claude/skills --review-mode <mode>` (plus the Step 1b flags), then follow the legacy-layout row. A real `.claude/agents` dir: [references/migration.md](references/migration.md) → "Legacy agents dir".
- **Legacy layout** (manifest present but `canonical-skills … absent`: skills still under `.claude/skills`) → explain the move and **confirm**, then `$BRAIN upgrade`: it relocates the skills to `.agents/skills`, symlinks the old path back, promotes a root `CLAUDE.md` into `AGENTS.md`, and wires detected providers. Non-destructive, but it pulls along any non-brain skills in that dir (still reachable via the symlink).
- **Migration (mode B)** → follow [references/migration.md](references/migration.md). It runs `$BRAIN init` at the right point, then moves content with your judgment, deleting old sources only after confirmation.

Then finish the project context: write `brain/personas.md` when Step 1b chose an extraction, and set any key the flags did not cover (`$BRAIN config set …`). `$BRAIN upgrade` on an install that predates the config writes one with `review.mode` defaulted to `total`: set the chosen mode afterwards.

## Step 3 — Wire additional project advisors

The five shipped advisors (`ux-advisor`, `ui-reviewer`, `design-engineer`, `adversarial-verifier`, `review-classifier`) are already wired into the skill bodies — do not re-wire them. Follow [references/advisor-detection.md](references/advisor-detection.md): from the scan's `agent-definition` findings, ignore the shipped five; treat legacy twins (its alias table, and any project UI-review or visual-QA agent as a twin of `ui-reviewer`) by routing their project facts to the config, `brain/personas.md`, the root `AGENTS.md`, `brain/chore/ux-review.md` and `brain/chore/ui-review.md`, then replacing them — never wiring them; classify the rest and add them between the `init-brain:advisors` markers of create-spec / create-plan / implement-spec. The CLI hash-normalizes edits inside the markers, so they never block a future `brain upgrade`. With no other advisors, leave the placeholder.

## Step 4 — Adapt design-engineering to the frontend stack

`design-engineering` writes its framework-specific examples for React with Motion for React. Make it fit this project once, now, so no later motion task has to guess: with the stack from Step 1, read the installed `design-engineering/references/stack-adaptation.md` (under `.agents/skills/` by default; if missing, the install predates it — `$BRAIN upgrade`, or `$BRAIN upgrade --skill design-engineering` for that skill only) and follow it. React on the web gets a short profile with no research; any other stack, web or native, gets its checklist researched from primary sources at the installed version, each row with source and verified/unverified status; no UI gets `Framework: none`.

The result is `brain/chore/motion-stack.md`, linked from `brain/index.md` and logged in `brain/log.md`. It is project-owned (not in the manifest), so `brain upgrade` never touches it. Install nothing: libraries the stack lacks go under the profile's Open decisions. Relay the stack, any `unverified` rows, and the open decisions in the final report.

## Step 5 — Make the root AGENTS.md canonical and pertinent

Follow [references/router.md](references/router.md). The CLI already made `AGENTS.md` canonical where it could (stub when none, promoted a lone `CLAUDE.md`, linked an identical one). A `CLAUDE.md` with its own content stays a `conflict`: reconcile it into `AGENTS.md` (the user confirms the merge), then `$BRAIN link`. Then classify the router (stub / foreign / partial / complete), make sure it carries the project's **gates** and a pointer to `brain/`, and propose replacing hand-written process sections that a skill or the config now owns.

## Step 6 — Verify and report

```bash
$BRAIN doctor
```

Then follow [references/verify.md](references/verify.md) for the checks the CLI cannot judge (foreign tokens, legacy path references, the `agent-browser` CLI and its version, Appium as optional, the config against the actual project) and print the final report — next step usually `create-spec`.

## Never do

- Overwrite existing `brain/` content — `brain init` is additive by design; do not "fix" that with manual copies.
- Delete any legacy source in migration mode without explicit confirmation **and** a check that the content now exists in `brain/`.
- Hardcode *project-specific* advisor names anywhere except between the `init-brain:advisors` markers — the shipped advisors (`ux-advisor` / `ui-reviewer` / `design-engineer` / `adversarial-verifier` / `review-classifier`) are referenced in the skill bodies by design and are not project-specific.
- Edit an installed suite skill or shipped agent to fit the project (including `design-engineering` to fit the stack) — project facts go in `brain/brain.config.json` or the project-owned file it points to (`brain/personas.md`, the root `AGENTS.md`, `brain/chore/…`, `brain/chore/motion-stack.md`); an edited file turns every `brain upgrade` into a conflict.
- Discard a `CLAUDE.md` with its own content — reconcile it into `AGENTS.md` first; `--force` never does it for you. Once the holdout files are symlinks, edit **`AGENTS.md` only**.
- Bypass the CLI for scaffolding or skill installs — the manifest it writes is what keeps `brain upgrade` safe later.
- Hand-create a provider's `skills/` dir or copy skills into `.claude/skills` — let `brain init --providers` / `brain link` make the symlinks so `.agents/skills` stays the one canonical copy.

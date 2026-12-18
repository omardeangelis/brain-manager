# The approval gate

Phase 6, after the iterate loop applied at least one change: the user approves the changed winner before `create-spec` opens. The answers (approve, revert a change, adjust a change) and what each one does are in SKILL.md → Phase 6. This file is what to do before asking.

## 1. Recheck every change on screen

- Reload the winner at its prototype route (or the standalone file) and check every applied change the way its "how to check it on screen" says, at full speed and with reduced motion emulated.
- When browser tooling is available, screenshot each changed state and open each screenshot before showing it.
- When the state sweep ran, open every state a change can reach (`?state=<id>`), retake its screenshots in `states/`, update its row, description and decisions in `STATES.md`, and regenerate `STATES.html` ([STATE-SWEEP.md](../STATE-SWEEP.md) → Step 4): a copy fix in one state can re-wrap another.

## 2. Show the user, in one message

- where the winner runs (URL or file path), so they can try it themselves;
- each applied change, labelled with its reviewer: finding → what changed, with the exact values before → after → how to check it on screen;
- the screenshots of the changed states;
- the last combined verdict, and the findings that go to the spec as decisions.

Then stop and wait for the answer (SKILL.md → Phase 6 → The approval gate). After a revert or an adjustment, repeat both steps for what changed and show the gate again.

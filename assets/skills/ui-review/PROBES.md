# Probe reference

Every argument, what each probe does, and every field it returns. How to run them, and the rules that hold for all of them: SKILL.md → Running the probes. Each probe's in-page half is `probes/<probe>.js`; the runner is `scripts/probe.sh`.

## `width-sweep`

- **Args:** `targets` (required: containers whose children form rows); `min` (280); `max` (1440); `height` (800); `breakpoints` (default: read from the stylesheets' media queries); `fontScale` (1.25; `false` skips the second pass); `settle` (ms, 0).
- **What it does:** steps of at most 16 px below 480 px and 60 px above, every breakpoint ±1 px, a binary search down to 1 px wherever a row count or box signature changes, then the whole sweep again at `fontScale` × the root font size.
- **Returns:** `passes[]`, one per font scale, each with `targets[].ranges[]`: `{from, to, rows, containerWidth: [at from, at to], overflowX}`. Also `breakpoints`, `breakpointSource`, and `unreadableSheets` (cross-origin sheets: pass `breakpoints` yourself).

## `resize`

- **Args:** `trigger` (a selector, or a list clicked in order); `overlay` (required); `wide` (1440); `narrow` (280); `height` (800); `settle` (300 ms); `shots`.
- **What it does:** reloads at the wide width and opens the overlay, resizes to the narrow width, then reloads there and opens it again.
- **Returns:** `opened`, `resized` and `fresh`, each `{viewport, visible, box}`; `delta` (resized − fresh); `matchesFresh` (within 1 px); `pastViewport: {resized, fresh}`; `shots`.

## `edge`

- **Args:** `trigger` and `overlay` (required); `viewport` (`[w, h]`, default the current one); `inset` (8: the trigger's distance from the edge); `placements` (`top`, `middle`, `bottom`); `settle` (0); `reload` (true); `shots`.
- **What it does:** for each placement, reloads, scrolls the trigger to that position, clicks it and measures the overlay.
- **Returns:** `viewport`, and `placements[]`: `{placement, reached, trigger, visible, overlay, distance: {top, right, bottom, left}, coversTrigger, shot}`. A negative distance is past the edge.

## `focus-ring`

- **Args:** `controls` (a list of selectors), or `scope` (default `body`: every tabbable control inside it, in Tab order); `maxTabs` (3); `shots`.
- **What it does:** reaches each control with real `press Tab` presses, takes a screenshot, blurs it (focus moves to the body), takes a second one, and compares the two crops.
- **Returns,** per control: `reached` and `focusVisible`; `ringKind` (`outline`, `box-shadow` or `none`); `ringOwner` (the control, or the label or ancestor whose ring appears only with focus); `ring`, `ringWidth`, `ringStyle`; `clipAncestor`, `clippedPx` and `clippedFraction`; `obscuredFraction` and `obscuredBy` (fixed or sticky layers); `target` (the control and its labels) and `enclosesTarget`; `cropDiffPct`, with the kept crops under `shots`. A control not reached gives `reached: false`, with `tabbable: false` or the `active` element that took focus.

## `hit-area`

- **Args:** `control` (required: the input or button); `hover` (what looks clickable, the element that highlights; default the control); `standard` (24; pass the Project bar's); `step` (4 px); `clicks` (at most 8).
- **What it does:** samples `elementFromPoint` on a grid over the hover box, with no clicks, then confirms with real mouse clicks at the centre and at points inside and outside the responding region, clicking again wherever the state toggled.
- **Returns:** `hoverBox`, `coverage` (the share of the hover box that responds), `respondingBox`, `respondingSize`, `respondingElements`, `meetsStandard`, `clicks[]` (`{x, y, where, expected, responded, toggled, restored}`), `clicksAgree` and `stateRestored`.

## `contrast`

- **Args:** `targets` (required: text elements); `states` (default `["default"]`; `hover`, `focus` through a real Tab, or `{"name", "cli" | "js"}` for any other state); `themes` (`light` and `dark` set `prefers-color-scheme`; `{"name", "media", "cli" | "js"}` switches a class-based theme; default the current one); `maxTabs` (3).
- **What it does:** composites the background through every ancestor, per theme and state. A media theme is restored afterwards; a `cli` or `js` theme is yours to undo.
- **Returns:** `measurements[]`, one per theme × state × target: `selector`, `theme`, `state`, `text`, `color`, `background`, `backgroundFrom`, `ratio`, `fontSizePx`, `fontWeight`, `large`, `required`, `passes`, `needsReview` and its `reasons`.

## `layout-jump`

- **Args:** `watch` (selectors whose boxes are compared); `action` (required: `{"cli": "<agent-browser subcommand>"}` or `{"js": "<page expression>"}`; it must not navigate or reload, which drops the observer); `settleMs` (600).
- **What it does:** installs a layout-shift observer and a per-frame log of running animations, runs the action, waits, and reads both.
- **Returns:** `shifts[]` (`{at, value, hadRecentInput, animating, animations, sources[]}`), `instant` and `animated` counts, `boxes[]` (`{selector, before, after, delta}`), and `runningElsewhere` (unrelated animations, such as a spinner, which do not count).
- **Limit:** the layout-shift API reports nothing for `transform` or `opacity` animations. A shift during an animation proves motion; a transform-only animation shows no shift at all, so "no shift" does not prove "no motion".

## `axe.sh`

- **Args:** `scope` (default the document); `tags` (WCAG tags such as `wcag2a`, `wcag2aa`, `wcag22aa`); `rules` (rule ids: the injected axe runs exactly these, while `a11y` only filters its results by them, so widen its run with `tags`); `project` (absolute, default the working directory). The `AXE_CORE_DIR` environment variable points at a folder holding `axe.min.js`.
- **Returns:** `{source, version, scope, violations[], needsReview[]}`, each item with `id`, `impact`, `help` and `nodes[]` (`target`, an `html` excerpt, `failureSummary`, and check `data` such as the colours and ratio). With no source: `{"source": "none", "agentBrowser": "<version>", "looked": [...]}`.

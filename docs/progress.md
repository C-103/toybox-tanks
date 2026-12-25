# Toybox Tanks — current progress

Updated: 2026-12-25

This file records **current state only**. Do not append a new historical section for
completed work. When work merges or is superseded, leave one line here and move its
detailed evidence to `docs/history/<topic>-<year>-<month>.md` (index:
`docs/history/README.md`). Git retains earlier revisions:
`git log --follow -- docs/progress.md`.

Live PR, CI and deployment state is authoritative on GitHub.

## Active work

Branch `fix/pages-svg-asset-tests`, based on `main`. The main-branch GitHub
Pages deployment is enabled and restricted to main. The latest main workflow is
blocked in `verify` by SVG asset tests that assert the superseded palette and
silhouettes; this branch updates those expectations to match the checked-in
artwork. No production code or artwork changed here.

## Next action

Owner: merge the test correction, then rerun the main workflow and confirm its
`verify`, `deploy-pages`, and `pages-smoke` jobs succeed. Compare and review the
already-merged SVG artwork, then extract a screenshot baseline with
`npm run capture:visual:baseline`.

## Open items

- Local unit tests and full `verify:fast` are unavailable because project
  dependencies are not installed in this workspace.
- The production Pages deployment and live smoke are pending a successful
  workflow run after this test correction is merged.
- The published URL could not be fetched from this workspace because hostname
  resolution failed; the live site and deployment marker remain unverified.

## Verification

GitHub run on main:
[verify workflow](https://github.com/C-103/toybox-tanks/actions/runs/51848962178)
failed in `Full verification`; five assertions in `tests/unit/svg-loader.test.ts`
expected the older art palette or shared Mortar silhouettes. Direct inspection
confirmed the checked-in SVG palettes and distinct Lobber/pom artwork. The Pages
API reports the GitHub Actions source and main branch, and the github-pages
environment deployment policy allows main only. Local Vitest and Prettier could
not run because dependencies are absent (`node_modules` is not installed).

- `python3` SVG XML/palette/silhouette assertions — exit 0 for the checked-in
  assets; `git diff --check` — exit 0.
- `npm run test:unit -- tests/unit/svg-loader.test.ts` — exit 127
  (`vitest: not found`).
- `curl -sS -L https://c-103.github.io/toybox-tanks/` — exit 6
  (hostname could not be resolved).

## Environment

Workspace has Node `26.13.1` / npm `11.20.0`, rather than the pinned Node version
in `package.json`. See `docs/verification.md` and `AGENTS.md` for validation
procedures and guardrails.

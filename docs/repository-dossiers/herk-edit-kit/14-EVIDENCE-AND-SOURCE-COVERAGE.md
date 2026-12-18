# Herk Edit Kit — Evidence and Source Coverage

**Pinned source:** [`nateherkai/herk-edit-kit`](https://github.com/nateherkai/herk-edit-kit/tree/10511e5af86fc47756ea89803b397422e2d89284)
**Commit:** `10511e5af86fc47756ea89803b397422e2d89284`
**Dossier status:** 15/15 draft documents; selected source trace; independent
verification not started.

## Inspected evidence

| Area | Pinned evidence | Coverage |
|---|---|---|
| Identity and setup | `README.md`, `package.json` | Main workflow, scripts, declared runtime/dependencies |
| Agent instructions | `AGENTS.md`, `CLAUDE.md` | Skill routing, local-work and review expectations |
| Editing workflow | `docs/WORKFLOW.md`, `docs/SHORT-FORM.md`, selected skill files | Representative long-form and short-form paths |
| Processing | Transcription helper, silence helper, EDL review, transcript adapter | Representative audio upload, EDL, retiming, and review flow |
| Validation | Preflight, beat validator, short-form validators | Selected structural and timing invariants |
| Tests | `tests/editing.test.mjs`, `tests/short-form.test.mjs` | 11 focused tests executed by explicit paths |
| Distribution | `scripts/check-kit.mjs`, skill synchronizer | Check passed at pinned checkout |
| CI and provenance | `.github/workflows/check.yml`, `LICENSE`, `THIRD_PARTY_NOTICES.md`, migration and export docs | Declared checks and repository license boundaries |

## Checks and limitations

- Source checkout `HEAD` matched the register's pinned commit.
- `npm run check` passed with zero errors.
- Starter preflight passed all reported checks.
- All 11 test cases passed using explicit file paths.
- `npm test` did not run in the available Node 20.18.1 Windows environment:
  the script's wildcard path was treated literally. Project metadata requires
  Node 22 or newer.
- `node_modules` was absent. HyperFrames lint, browser preview, actual rendering,
  media smoke, and CI matrix were not repeated.
- Source review was selective. It did not cover every skill, card, example,
  optional integration, or transitive dependency.
- No independent verification has occurred. These author checks do not close
  the audit gate.

## Open questions

- Why do README and release-verification documentation report different
  canonical skill counts?
- Does the pinned Windows/Node 22 CI workflow expand the npm test wildcard as
  intended?
- Which old examples remain compatible with the pinned HyperFrames version?
- What external calls and permissions are exercised by every optional skill?
- Which card/template dependencies and rights apply to a specific deliverable?

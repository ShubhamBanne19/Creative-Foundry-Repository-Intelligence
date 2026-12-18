# Herk Edit Kit — Testing and Quality Assurance

**Evidence snapshot:** `10511e5af86fc47756ea89803b397422e2d89284`

## Test layers

- `tests/editing.test.mjs` covers silence retiming, reviewed cuts, empty-cut
  identity behavior, out-of-bounds rejection, and beat timing.
- `tests/short-form.test.mjs` covers caption/source mapping, contiguous scenes,
  duplicate IDs, footage reuse, ledger/hash behavior, and no-footage edits.
- `scripts/check-kit.mjs` checks skill mirrors, skills and links, registry/card
  consistency, syntax, media allowlisting, machine-specific paths, and
  credential-like strings.
- `scripts/preflight.mjs` checks selected HyperFrames composition invariants.
- HyperFrames lint, Studio preview, rendered inspection, and media smoke tests
  cover later validation stages.

## CI

`.github/workflows/check.yml` defines Windows, macOS, and Ubuntu jobs with
Node 22. Each runs `npm ci`, `npm run check`, `npm test`, `npm run demo`,
project preflight, and HyperFrames lint.

## Checks run for this dossier

- `npm run check`: passed; 716 distribution files, two styles, 406 cards, both
  skill trees, zero reported errors.
- `node scripts/preflight.mjs examples/starter`: passed all reported starter
  composition checks.
- Explicit test files: 11/11 passed using
  `node --test tests/editing.test.mjs tests/short-form.test.mjs`.
- Declared `npm test`: unable to run in the available Node 20.18.1 Windows
  environment because `tests/*.test.mjs` was treated as a literal path.
- HyperFrames lint, starter rendering, and media smoke checks: not run. The
  pinned checkout has no `node_modules`, and the available Node version is
  below the declared minimum.

These are dossier-author checks, not independent verification. Upstream
release documentation contains historical QA results; they are not a substitute
for reproducing those checks at this pinned revision.

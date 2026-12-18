# Auto-Editor — Testing and Quality Assurance

**Evidence snapshot:** `e73eda6614e1e3883a197fd5d8bdc131f439f5f7`
**Status:** CI/test configuration inventoried; no local tests or build executed.

## Test model evidenced in repository

`ae.nimble` declares:

```bash
nimble test
```

which runs `nim c -r tests/unit`. The pinned checkout does not contain a
`tests/` directory, so the declared command cannot be run from this source
tree as inspected.

`.github/workflows/smoke.yml` checks out `WyattBlue/auto-editor-tests` into a
`tests/` path using a secret token before invoking `nimble test`. CI also runs
Python end-to-end tests, installs `av` and NumPy, and uses a license key for
some test paths. The main repository's CI configuration therefore references
an external test suite not present in the checkout.

## CI coverage signals

The workflow includes Linux and Windows jobs, with build artifacts and
platform-specific feature flags. It builds FFmpeg dependencies, compiles the
application, runs external unit/e2e tests, and includes separate architecture
jobs. The source tree also has `nimble lint`, which runs project rule checks
and a 32-bit `nim check`.

These are configured CI intentions. No CI run was triggered or inspected for
this dossier.

## Validation performed

- Source checkout was clean at pinned SHA
  `e73eda6614e1e3883a197fd5d8bdc131f439f5f7`.
- `nim` and `nimble` are not installed/available in this environment.
- The checkout has no `tests/` path.
- No build, test, FFmpeg dependency compilation, or media render was run.
- No dependencies were installed.

## QA limits and open evidence

The external suite's exact test cases, fixtures, and pass status at this pinned
revision were not available locally. Review the pinned workflow and the
corresponding external test commit before claiming coverage. A successful CI
test run would still establish only its assertions; editor interoperability,
media quality, and platform-specific output behavior require separate
validation.

## Evidence references

- `ae.nimble`: `test`, `lint`, `make`, and FFmpeg tasks.
- `.github/workflows/smoke.yml`: platform matrix, test checkout, and test
  execution.
- `scripts/lint.nim`.
- `tests/` is absent from the pinned working tree inspected here.

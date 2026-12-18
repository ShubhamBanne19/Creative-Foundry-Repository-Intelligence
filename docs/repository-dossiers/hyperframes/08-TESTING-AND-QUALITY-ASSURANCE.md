# HyperFrames — Testing and Quality Assurance

**Evidence snapshot:** `c2c28794160d0334d085ead940a123a3c7a7db35`
**Status:** Test strategy inventoried; tests not executed.

## Test layers evidenced in repository

- **Unit tests:** package-level Vitest suites. The engine includes tests for
  configuration, capture behavior, browser handling, and resource utilities.
- **Producer integration/regression:** producer package scripts distinguish
  unit, integration, regression, distributed-simulated, transparency, and
  Lambda-local paths.
- **Golden render fixtures:** `packages/producer/tests/README.md` describes
  fixture metadata, compiled HTML snapshots, expected MP4s, PSNR thresholds,
  frame-failure limits, and audio-correlation/lag checks.
- **Environment-pinned regression:** fixture baselines are generated inside
  Docker because host browser/FFmpeg drift changes output.
- **Distributed parity:** simulated distributed rendering is compared with
  authored fixture thresholds; some combinations (e.g. unsupported FPS/HDR/
  formats) are skipped or refused according to documented gates.
- **Core runtime contract:** Core package scripts expose runtime contract,
  behavior, seek, duration-guard, parity, security, runtime-coverage, and
  linter tests.
- **Static checks:** root scripts include workspace contracts, package
  cycles/subpaths, CLI process ownership, docs/skill consistency, tracked
  artifacts, and linting.

## Recommended focused commands from upstream

After following the pinned checkout's build instructions:

```bash
bun run --filter @hyperframes/engine test
bun run --filter @hyperframes/producer test:unit
bun run --filter @hyperframes/producer test:integration
bun run --filter @hyperframes/core test:hyperframe-runtime-ci
bun run --filter @hyperframes/producer test:regression
```

Producer render regression instructions require Docker for baseline-sensitive
tests; do not update baselines casually or from host-rendered output.

## Quality evidence interpretation

Passing unit tests establishes the tested assertions only. Regression fixtures
exercise only their authored cases and thresholds. PSNR/audio-correlation do
not substitute for manual review of semantic correctness, color, typography,
caption placement, or story quality. A production acceptance test should
combine technical validation and human review.

## Execution status in this environment

No tests or builds were run. The available Node is `v20.18.1`, while package
manifests require `>=22.19.0`; Bun is unavailable and `hyperframes/node_modules`
does not exist. Installing dependencies was not necessary for this
documentation-only change and was not attempted.

## Evidence references

- Root `CONTRIBUTING.md` — build/test/lint commands and repository conventions.
- `packages/engine/package.json`, `packages/producer/package.json`,
  `packages/core/package.json` — package test scripts.
- `packages/producer/tests/README.md` — regression fixture methodology and
  constraints.
- `packages/producer/src/regression-harness.ts`,
  `packages/producer/src/services/render/capturePlan.test.ts`,
  `packages/engine/src/config.test.ts` — representative tests to inspect in
  independent verification.

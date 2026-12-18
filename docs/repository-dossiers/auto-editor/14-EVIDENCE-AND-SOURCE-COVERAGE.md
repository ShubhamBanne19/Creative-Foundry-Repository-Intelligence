# Auto-Editor — Evidence and Source Coverage

**Pinned upstream:** [WyattBlue/auto-editor](https://github.com/WyattBlue/auto-editor/tree/e73eda6614e1e3883a197fd5d8bdc131f439f5f7)
**Commit:** `e73eda6614e1e3883a197fd5d8bdc131f439f5f7`
**Local checkout status:** Clean when inspected.
**Independent dossier verification:** Not started.

## Coverage matrix

| Area | Evidence inspected | Coverage | Remaining evidence |
|---|---|---|---|
| Project/build | `README.md`, `ae.nimble`, `config.nims`, `src/about.nim` | Nim app, version, build options and targets | Reproducible build and complete dependency graph |
| CLI | `src/main.nim`, `src/cli.nim`, README and skill | Option/subcommand structure, edit and export surface | All option handlers, command-specific docs and behavior |
| Analysis | `src/edit.nim`, `editexpr.nim`, `editmethods.nim`, audio/motion modules | Expression model, method requirements, representative algorithms | Black/subtitle full trace, thresholds, all analyzer tests |
| Timeline | `src/timeline.nim`, `src/conductor.nim` | v3 structure, construction and plan/export flow | Mutation invariants, serialization edge cases, full effects model |
| Rendering | `src/render/format.nim`, selected render modules | Stream setup, codec selection, partial-lossless branch | Full encoder/mux lifecycle, platform and media matrix |
| Interchange | Import/export modules, export skill | Format list, selected dispatch and known documented limits | Per-format source/test round-trip fidelity |
| Cache | `src/cache.nim`, `src/cmds/cache.nim` | Key, typed file header, prune and clean behavior | Concurrency, collision, corruption, and disk failure tests |
| QA | `ae.nimble`, `.github/workflows/smoke.yml`, lint script | CI uses external tests; build/test commands identified | External test commit/cases and actual CI results |
| Agent operations | Five skills, root README | Skill surfaces and CLI usage | Skill discovery/versioning/permissions |
| Security/licensing | `LICENSE`, `src/license.nim`, build metadata | Root Unlicense, feature gates, dependency-build boundary | Full dependency/binary license and threat review |
| Supported media | `docs/src/docs/supported-media.md` | Documented duration/frame/sample bounds and FFmpeg dependency | Independent tests for actual packaged binaries |

## Validation record

- Pinned source checkout at `e73eda6614e1e3883a197fd5d8bdc131f439f5f7`;
  worktree was clean during inspection.
- Nim and Nimble were not available on the current Windows `PATH`.
- The pinned checkout does not contain a `tests/` directory, even though
  `ae.nimble` defines `nimble test`; CI checks out the separate
  `WyattBlue/auto-editor-tests` repository into that path using a secret token.
- No compiler/build, test suite, dependency download, media render, or
  benchmark was run.

## Evidence classes

- **Source-checked:** selected CLI, edit expression, analyzer, conductor,
  timeline, renderer, cache, licensing, and build configuration paths.
- **Upstream-documented:** install instructions, supported-media limits,
  operation, and interchange behavior described in project docs/skills.
- **Not execution-verified:** no local build or media processing was performed.
- **Not independently audited:** dossier claims still require a separate
  review at the pinned revision.

## Dossier chapter state

All 15 requested documents are drafted:

- `README.md`
- `01-TECHNICAL-OVERVIEW.md`
- `02-ARCHITECTURE-DEEP-DIVE.md`
- `03-SOURCE-CODE-WALKTHROUGH.md`
- `04-INSTALLATION-AND-SETUP.md`
- `05-USER-AND-OPERATOR-MANUAL.md`
- `06-CLI-API-AND-CONFIGURATION.md`
- `07-VIDEO-PROCESSING-AND-RENDERING.md`
- `08-TESTING-AND-QUALITY-ASSURANCE.md`
- `09-SECURITY-PERFORMANCE-AND-TROUBLESHOOTING.md`
- `10-DEVELOPER-EXTENSION-GUIDE.md`
- `11-CLAUDE-OPERATIONS.md`
- `12-LICENSING-AND-PROVENANCE.md`
- `13-IMPROVEMENT-ROADMAP.md`
- `14-EVIDENCE-AND-SOURCE-COVERAGE.md`

Presence of all chapters does not mean the source audit is complete. Source
coverage is partial and independent verification remains pending.

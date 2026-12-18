# Auto-Editor — Developer and Extension Guide

**Evidence snapshot:** `e73eda6614e1e3883a197fd5d8bdc131f439f5f7`
**Status:** Extension seams inventoried; no source modification or extension built.

## Main extension points

- **Add an edit method:** `src/editmethods.nim` defines names, aliases,
  parameter order/defaults, documentation text, and media dependency;
  `src/editexpr.nim` defines method fields; `src/edit.nim` parses and evaluates
  the expression; an analyzer module supplies the signal logic.
- **Add an action/effect:** `src/action.nim` parses and types actions;
  timeline code associates action groups with clips; render modules implement
  the operation.
- **Add an import/export format:** implement format-specific conversion under
  `src/imports/` or `src/exports/`, then wire dispatch and output planning in
  `src/conductor.nim`.
- **Add an output capability:** review FFmpeg codec/container rules, encoder
  setup, partial-lossless eligibility, audio/subtitle handling, CLI options,
  and build configuration.
- **Add documentation:** website sources are under `docs/src/`; generators in
  `docs/components/` derive edit/action references from source definitions.

## Build and contributor workflow

The pinned installation docs describe Nim/Nimble, CMake, Meson, Ninja, and
custom FFmpeg dependency builds. Run `nimble lint` and `nimble test` only in a
checkout with the required external test tree. CI and local contributor
instructions should be checked for current toolchain versions before changing
the build.

`ae.nimble` includes substantial third-party build configuration and
cross-compilation targets. A small source edit can interact with native
libraries, generated build settings, and platform conditionals; validate the
target platforms rather than assuming Nim-only behavior.

## Integration boundary

The primary supported operator interface is the CLI. Exported Nim procedures
exist, including timeline construction/planning, but no stable library package
or semver API guarantee was established. Use the CLI or documented timeline
files as integration boundaries unless maintainers confirm library support.

## Contribution pointers

Read `README.md`, `docs/src/installing.md`, `ae.nimble`, `config.nims`, the
relevant source modules, and CI workflow. Avoid treating the online editor/app,
its unique assets, or binary release packaging as part of the same licensing
surface without separate review.

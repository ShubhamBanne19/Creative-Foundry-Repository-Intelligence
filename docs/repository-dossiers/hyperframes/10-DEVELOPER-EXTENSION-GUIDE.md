# HyperFrames — Developer and Extension Guide

**Evidence snapshot:** `c2c28794160d0334d085ead940a123a3c7a7db35`
**Status:** Public extension seams inventoried; no extension implemented.

## Public extension surfaces

- **Composition authoring:** HTML/CSS/JavaScript with the HyperFrames runtime
  contract.
- **Core tooling:** `@hyperframes/core` for types, parsing, generation,
  compilation, variables, and runtime; `@hyperframes/parsers` and
  `@hyperframes/lint` for focused responsibilities.
- **Rendering:** use CLI for terminal workflows, `@hyperframes/producer` for
  render jobs/services/distributed primitives, or `@hyperframes/engine` when
  the caller needs low-level browser/capture/encoding control.
- **Studio embedding:** use `StudioApp` and `@hyperframes/studio-server` with
  an adapter for storage, project resolution, bundling, lint, and render
  startup. Lower-level components require state/context.
- **Cloud execution:** use separate AWS/GCP adapters when their infrastructure
  is appropriate; their cloud deployment and upgrade procedures are distinct.
- **Agent workflows:** skills and plugin manifests provide instructions and
  discovery. They are separate from package runtime APIs.

These are documented integration seams. Package `exports` are the authoritative
published boundary; do not import private source paths as an extension contract.

## Monorepo development

The root is a Bun workspace. The contributor guide prescribes `bun install`,
the ordered `bun run build`, package typechecks, lint, and formatting checks.
Build packages that another package imports before testing dependent packages.
Generated runtime files are build outputs and some tests check generated
artifacts for drift.

Useful focused checks are in each package manifest. The producer has dedicated
unit/integration/regression modes; Core has runtime contract and security
checks; Engine has Vitest tests. For render golden tests, use the documented
Docker image and do not update baselines casually.

## Extension safety

- Treat HTML, CSS, JavaScript, media URLs, templates, and registry content as
  inputs with explicit trust/rights classification.
- Validate composition variables and lint before rendering.
- Confine project and output paths; avoid exposing server adapters without
  authentication and host restrictions.
- Use typed configuration/API contracts and preserve render settings in
  reproducibility records.
- Keep cloud deployment packages optional rather than importing them into
  local-only tools.

## Versioning concerns

The root's internal workspace releases are built in a specific sequence. The
published CLI and core/engine/producer APIs have their own manifests and
exports. Cloud handler infrastructure may need to be updated alongside the
SDK. Establish a version matrix from package manifests/release docs before
upgrading or embedding any API.

## Contribution pointers

Read the pinned checkout's `CONTRIBUTING.md`, `CLAUDE.md`, package-specific
`AGENTS.md` files, and package docs before changing upstream code. This dossier
is external research and does not authorize modifications to the upstream
checkout.

# Herk Edit Kit

- **Upstream:** [nateherkai/herk-edit-kit](https://github.com/nateherkai/herk-edit-kit)
- **Audited snapshot:** `10511e5af86fc47756ea89803b397422e2d89284`
- **Current status:** README and top-level layout inspected; source-level audit
  not started.

## Initial technical profile

The project is a Node.js agent/editing kit. Its package manifest requires Node
`>=22` and declares `hyperframes` `0.7.109`, GSAP `3.14.2`, and Playwright
`^1.59.1` as development dependencies. It exposes scripts for transcription,
beat validation, preflight, setup, video creation, catalog generation, and
tests.

The inspected `scripts/preflight.mjs` reads a composition `index.html` and
checks HyperFrames-specific structure such as a root composition, dimensions,
timeline registrations, and sub-composition references. This is evidence of a
project-validation helper, not evidence that the kit owns an independent
rendering engine.

**Evidence checked:** upstream `package.json` and `scripts/preflight.mjs` at
the pinned revision. The README describes skills, helper scripts, motion
assets, and templates; their full dependency boundaries and test coverage
remain to be traced.

The declared HyperFrames version differs from the inspected HyperFrames
snapshot's `0.10.49` engine/producer package version. Whether that difference
is a compatibility issue is **unknown** until the kit's used APIs and supported
version range are compared.

## Questions for the source audit

- Which editing capabilities live in skills, scripts, templates, or the
  HyperFrames dependency?
- What is the runtime interface between the kit and HyperFrames?
- Which external services are optional versus required for documented paths?
- How do its editing and review workflows compare with Video Use?

See the [technical overview](01-TECHNICAL-OVERVIEW.md) for the initial
implementation trace. This is not an approved architecture decision.

See the [source register](../../AUDIT-REGISTER.md),
[audit scope](../../AUDIT-SCOPE.md), and
[audit state](../../AUDIT-STATE.md).

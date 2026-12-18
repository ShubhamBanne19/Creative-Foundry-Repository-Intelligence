# Herk Edit Kit

- **Upstream:** [nateherkai/herk-edit-kit](https://github.com/nateherkai/herk-edit-kit)
- **Audited snapshot:** `10511e5af86fc47756ea89803b397422e2d89284`
- **Current status:** 15/15 dossier drafts prepared; source coverage partial;
  independent verification not started.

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

**Evidence checked:** pinned package metadata, workspace instructions, selected
workflow skills, processing helpers, validators, tests, CI, and license/provenance
notes. The source review remains selective; not every skill, card, example, or
optional integration has been traced.

The declared HyperFrames version differs from the inspected HyperFrames
snapshot's `0.10.49` engine/producer package version. Whether that difference
is a compatibility issue is **unknown** until the kit's used APIs and supported
version range are compared.

## Dossier chapters

1. [Technical overview](01-TECHNICAL-OVERVIEW.md)
2. [Architecture deep dive](02-ARCHITECTURE-DEEP-DIVE.md)
3. [Source-code walkthrough](03-SOURCE-CODE-WALKTHROUGH.md)
4. [Installation and setup](04-INSTALLATION-AND-SETUP.md)
5. [User and operator manual](05-USER-AND-OPERATOR-MANUAL.md)
6. [CLI, API, and configuration](06-CLI-API-AND-CONFIGURATION.md)
7. [Video processing and rendering](07-VIDEO-PROCESSING-AND-RENDERING.md)
8. [Testing and quality assurance](08-TESTING-AND-QUALITY-ASSURANCE.md)
9. [Security, performance, and troubleshooting](09-SECURITY-PERFORMANCE-AND-TROUBLESHOOTING.md)
10. [Developer and extension guide](10-DEVELOPER-EXTENSION-GUIDE.md)
11. [Claude operations](11-CLAUDE-OPERATIONS.md)
12. [Licensing and provenance](12-LICENSING-AND-PROVENANCE.md)
13. [Evidence-grounded follow-up questions](13-IMPROVEMENT-ROADMAP.md)
14. [Evidence and source coverage](14-EVIDENCE-AND-SOURCE-COVERAGE.md)

## Remaining source-audit questions

- Which editing capabilities live in skills, scripts, templates, or the
  HyperFrames dependency?
- What is the runtime interface between the kit and HyperFrames?
- Which external services are optional versus required for documented paths?
- How do its editing and review workflows compare with Video Use?

See the [technical overview](01-TECHNICAL-OVERVIEW.md) for a summary of the
selected implementation trace. This is not an approved architecture decision.

See the [source register](../../AUDIT-REGISTER.md),
[audit scope](../../AUDIT-SCOPE.md), and
[audit state](../../AUDIT-STATE.md).

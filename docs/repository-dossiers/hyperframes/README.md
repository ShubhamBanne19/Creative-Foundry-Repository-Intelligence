# HyperFrames

- **Upstream:** [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes)
- **Audited snapshot:** `c2c28794160d0334d085ead940a123a3c7a7db35`
- **Current status:** 15/15 dossier documents drafted at the pinned revision;
  source coverage is partial, tests were not run, and independent verification
  is pending.

## Initial technical profile

The upstream README describes HyperFrames as an open-source framework for
turning HTML, CSS, JavaScript, media, and seekable animations into deterministic
video. The package docs expose three distinct levels:

- The CLI provides project authoring, preview, lint, and render commands.
- `@hyperframes/producer` exposes a Node render-job API and distributed-render
  functions. Its documented pipeline compiles, probes, extracts media, captures
  frames, encodes, and assembles output.
- `@hyperframes/engine` exposes lower-level browser capture and encoding
  operations. Its page contract includes `window.__hf.duration` and
  `window.__hf.seek(time)`.

The inspected engine and producer manifests declare Node.js `>=22.19.0`,
Puppeteer/Chrome, FFmpeg-related workflows, and shared workspace packages. The
repository is a multi-package workspace rather than a single renderer package.

**Evidence checked:** upstream `packages/cli/README.md`,
`packages/engine/README.md`, `packages/engine/package.json`,
`packages/producer/README.md`, and `packages/producer/package.json` at the
pinned revision. This is a partial trace, not a full runtime audit.

The APIs are documented public integration surfaces, but their behavior,
security constraints, and output parity still need tests. Treat reuse with
Herk Edit Kit and Video Use as a comparison question, not a compatibility
conclusion.

## Questions for the source audit

- Which packages own project schema, rendering, media handling, and CLI behavior?
- What are the public APIs and supported automation interfaces?
- Which render engines and external services are used, and where are their
  boundaries?
- What do tests establish about determinism, output quality, and supported
  environments?
- What is available locally versus dependent on hosted services?

## Dossier chapters

1. [Technical overview](01-TECHNICAL-OVERVIEW.md)
2. [Architecture deep dive](02-ARCHITECTURE-DEEP-DIVE.md)
3. [Source code walkthrough](03-SOURCE-CODE-WALKTHROUGH.md)
4. [Installation and setup](04-INSTALLATION-AND-SETUP.md)
5. [User and operator manual](05-USER-AND-OPERATOR-MANUAL.md)
6. [CLI, API, and configuration](06-CLI-API-AND-CONFIGURATION.md)
7. [Video processing and rendering](07-VIDEO-PROCESSING-AND-RENDERING.md)
8. [Testing and quality assurance](08-TESTING-AND-QUALITY-ASSURANCE.md)
9. [Security, performance, and troubleshooting](09-SECURITY-PERFORMANCE-AND-TROUBLESHOOTING.md)
10. [Developer and extension guide](10-DEVELOPER-EXTENSION-GUIDE.md)
11. [Claude operations](11-CLAUDE-OPERATIONS.md)
12. [Licensing and provenance](12-LICENSING-AND-PROVENANCE.md)
13. [Investigation roadmap](13-INVESTIGATION-ROADMAP.md)
14. [Evidence and source coverage](14-EVIDENCE-AND-SOURCE-COVERAGE.md)

This dossier is research, not an approved architecture or reuse decision.
Coverage and validation limits are recorded in
[evidence and source coverage](14-EVIDENCE-AND-SOURCE-COVERAGE.md).

See the [source register](../../AUDIT-REGISTER.md),
[audit scope](../../AUDIT-SCOPE.md), and
[audit state](../../AUDIT-STATE.md).

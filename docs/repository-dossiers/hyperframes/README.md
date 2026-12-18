# HyperFrames

- **Upstream:** [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes)
- **Audited snapshot:** `c2c28794160d0334d085ead940a123a3c7a7db35`
- **Current status:** README and top-level layout inspected; source-level audit
  not started.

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

See the [technical overview](01-TECHNICAL-OVERVIEW.md) for the initial
implementation trace. This is not an approved architecture decision.

See the [source register](../../AUDIT-REGISTER.md),
[audit scope](../../AUDIT-SCOPE.md), and
[audit state](../../AUDIT-STATE.md).

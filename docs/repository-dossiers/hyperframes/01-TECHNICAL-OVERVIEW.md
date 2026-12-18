# HyperFrames — Technical Overview

**Evidence snapshot:** `c2c28794160d0334d085ead940a123a3c7a7db35`
**Status:** Partial source/documentation trace; runtime behavior not independently tested.

## Purpose and shape

HyperFrames combines an HTML composition model with a CLI, a browser-based
preview/editor, and Node packages for rendering. The checkout uses a Bun
workspace over `packages/*`; the public packages separate lower-level capture
(`@hyperframes/engine`) from a higher-level render pipeline
(`@hyperframes/producer`).

## Render path evidenced in package documentation

The producer documentation describes `executeRenderJob` as the orchestration
entry point. Its stages include compile/probe/media extraction/audio, capture
planning, frame capture, encode, and assembly. It also exposes distributed
render planning/chunk/assembly functions. The engine documentation describes
opening a composition page, initializing a capture session, seeking through the
page's `window.__hf` protocol, and capturing frames for encoding.

This separation suggests a useful integration boundary:

- Use the **CLI** for user/agent terminal workflows.
- Use the **producer API** for in-process render jobs or its HTTP/distributed
  variants.
- Use the **engine API** only when an integration must own browser capture or
  encoding details.

The boundary is supported by package docs, but API stability and behavior must
be verified against tests before pinning an integration.

## Runtime and dependencies

The inspected engine and producer packages declare Node.js `>=22.19.0` and
depend on internal workspace packages. The engine manifest declares Puppeteer;
the package documentation requires FFmpeg and a pinned headless Chrome shell.
Cloud adapters are separate workspace packages, not prerequisites for a
local render.

## Evidence references

- `packages/cli/README.md` — documented CLI commands and automation output.
- `packages/engine/README.md`, `packages/engine/package.json` — seek contract,
  capture API, runtime requirements, exports.
- `packages/producer/README.md`, `packages/producer/package.json` — render API,
  stage overview, formats, distributed surface.
- Root `package.json` — workspace and test/build scripts.

Use the corresponding commit-pinned files in
[heygen-com/hyperframes](https://github.com/heygen-com/hyperframes/tree/c2c28794160d0334d085ead940a123a3c7a7db35).

## Not yet established

- Exact package-to-package contracts and semver compatibility.
- Determinism guarantees and parity limits across preview, producer, and
  distributed rendering.
- Performance, memory ceilings, security properties, and test coverage for
  deployment-specific inputs.
- Current MCP connector tool schema, auth model, and privacy behavior.

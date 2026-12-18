# HyperFrames — Architecture Deep Dive

**Evidence snapshot:** `c2c28794160d0334d085ead940a123a3c7a7db35`
**Status:** Source-informed draft; independent verification pending.

## Repository shape

The root `package.json` declares a private Bun workspace over `packages/*`.
The repository is a family of packages, not one indivisible renderer:

| Layer | Package examples | Responsibility evidenced in docs/manifests |
|---|---|---|
| Composition model | `@hyperframes/core`, `@hyperframes/parsers`, `@hyperframes/lint` | Composition types, HTML generation/compiler/runtime, parsing, static validation |
| Render engine | `@hyperframes/engine` | Browser lifecycle, frame capture, media extraction, encoding/muxing primitives |
| Render orchestration | `@hyperframes/producer` | Compile/probe/render stages, job API, render server, distributed plan/chunk/assemble |
| Authoring UI/API | `@hyperframes/studio`, `@hyperframes/studio-server` | Browser editor and the project/preview/source-mutation API |
| User/agent entry point | `@hyperframes/cli`, `skills/` | Project commands, preview/runtime wiring, automation and agent guidance |
| Deployment adapters | `@hyperframes/aws-lambda`, `@hyperframes/gcp-cloud-run` | Cloud transport/orchestration around producer distributed primitives |

This decomposition is supported by package READMEs and package exports. It does
not by itself establish which packages are stable for all external use; each
package's public exports and compatibility policy need review.

## Local render sequence

The package documentation and producer source describe this high-level path:

```text
CLI or Node caller
  -> producer render job
  -> compile and probe composition
  -> extract/prepare media and audio
  -> choose capture plan
  -> seekable page in Chrome -> capture frames
  -> encode and assemble output
  -> validate/report result and clean owned work
```

`@hyperframes/producer` names compile, probe, video-extraction, audio,
capture, encode, and assembly stages. `@hyperframes/engine` owns the browser
and capture primitives. `window.__hf` is the documented page contract:
composition duration plus `seek(time)`. Capturing a target time, rather than
recording wall-clock playback, is intended to avoid dropped frames from a slow
machine; exact pixels may still vary by browser, fonts, codecs, GPU, and host.

The producer can choose streaming, disk, segmented, or HDR-layered capture
plans. The capture-plan type is a discriminated union; fallback transitions are
represented by `replanAfterFailure` rather than mutable independent booleans.
This is a current implementation detail, not a promise that every plan applies
to every format or host.

## Preview and editing sequence

The documented Studio path loads a composition in an iframe, communicates with
the HyperFrames runtime for play/pause/seek, and sends changes through the
Studio API. The Studio server adapter connects project listing/resolution,
bundling, lint, output directories, and render startup to host-specific
services. The CLI's `preview` command supplies the local wiring for ordinary
projects.

The Studio package has React peer dependencies and exports full-editor and
lower-level UI/model surfaces. The documentation warns that lower-level
components require Studio state/context and are not independently drop-in
widgets.

## Distributed and cloud sequence

The producer's distributed surface separates planning, rendering chunks, and
assembly. The caller is responsible for moving local files unless a cloud
adapter does it. AWS Lambda uses S3 and Step Functions; GCP Cloud Run uses GCS
and Cloud Workflows. Both are deployment adapters around shared producer
primitives, but they have cloud-specific packaging, quotas, storage, and
runtime constraints. They are not required for local rendering.

## External boundaries and failure handling

- **Browser boundary:** Puppeteer/Chrome capture. Browser launch, session
  initialization, capture, and CDP orchestration throw on failure.
- **Media process boundary:** FFmpeg process wrappers generally return
  `{ success, error? }`; callers must check results.
- **Cleanup boundary:** teardown helpers intentionally avoid masking the
  original failure. The producer orchestrator documents `try/finally` ownership
  for browser, FFmpeg, file-server, and temporary resources.
- **Server boundary:** Hono app exposes render/lint/queue/output endpoints;
  token, host, path-confinement, and browser-origin behavior depend on how the
  server is constructed.
- **Cloud boundary:** storage, workflow scheduler, and cloud execution are
  isolated in separate packages.

## Evidence references

- `package.json` — Bun workspace and build ordering.
- `packages/{core,engine,producer,studio,studio-server,cli,aws-lambda,gcp-cloud-run}/package.json`
  — package exports, dependency declarations, and scripts.
- Each package `README.md` and `docs/packages/<package>.mdx` — public surface
  descriptions.
- `packages/producer/src/services/renderOrchestrator.ts` and
  `packages/producer/src/services/render/capturePlan.ts` — render coordination
  and capture-plan model.
- `packages/engine/src/index.ts`, `packages/engine/src/configRoles.ts` —
  engine exports and configuration classification.

## Boundaries still to verify

- Package dependency graph and supported semver compatibility across published
  package releases.
- Complete stage behavior and cleanup on every exception/cancellation path.
- Studio API adapter's full permissions and persistence contract.
- Cloud plan materialization, retries, artifact lifecycle, and infrastructure
  upgrade behavior.
- Whether a HyperFrames composition can be deterministically compiled by
  another engine without losing authored features.

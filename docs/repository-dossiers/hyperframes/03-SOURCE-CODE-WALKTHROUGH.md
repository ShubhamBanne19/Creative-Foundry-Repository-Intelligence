# HyperFrames — Source Code Walkthrough

**Evidence snapshot:** `c2c28794160d0334d085ead940a123a3c7a7db35`
**Status:** Representative-path walkthrough; not a line-by-line audit.

## Source map

| Concern | Primary source paths | Observed responsibility |
|---|---|---|
| Workspace/build | `package.json`, `bun.lock`, `scripts/` | Package workspace and ordered build/test tooling |
| Shared composition | `packages/core/src/`, `packages/core/schemas/` | Composition types, compiler, runtime, schemas, variables |
| Browser and capture | `packages/engine/src/index.ts`, `packages/engine/src/config.ts`, `packages/engine/src/services/` | Public capture exports, configuration, Chrome and frame lifecycle |
| Render job | `packages/producer/src/index.ts`, `packages/producer/src/services/renderOrchestrator.ts` | Producer API and stage coordination |
| Capture routing | `packages/producer/src/services/render/capturePlan.ts`, `captureCost.ts`, `stages/` | Selects a typed capture path and sizes workers |
| Producer HTTP | `packages/producer/src/server.ts` | Hono handlers, authentication, request policy, outputs |
| Preview file serving | `packages/producer/src/services/fileServer.ts` | Project asset serving and injected render runtime |
| CLI | `packages/cli/src/`, `packages/cli/bin/` | User-facing commands and process wiring |
| Studio | `packages/studio/src/`, `packages/studio-server/src/` | Browser editing UI and API |
| Cloud adapters | `packages/aws-lambda/src/`, `packages/gcp-cloud-run/src/` | Cloud-specific plan/chunk/assemble operations |

## Render call path

1. A CLI command or Node integration creates a `RenderJob` and calls
   `executeRenderJob`. The producer package documents the high-level stages:
   compile, probe, extract videos, prepare audio, capture, encode, assemble.
2. The orchestrator resolves an `EngineConfig` and executes stage modules. It
   tracks resources and diagnostics and owns cleanup around the pipeline.
3. Capture-cost estimation considers static composition hints and, when
   enabled/applicable, observed capture timings. Worker selection is passed to
   `computeWorkerSizing`; low-memory mode can avoid calibration and select one
   worker by default.
4. `createCapturePlan` returns a typed path: `sdr_streaming`, `sdr_disk`,
   `sdr_segmented`, or `hdr_layered`. This makes invalid combinations harder to
   represent and gives fallback logic one routing value to update.
5. Engine capture opens a browser page implementing `window.__hf`; producer
   docs describe seeking exact frame times and then encoding/assembling output.

The exact logic inside every stage, retry limit, output validation, and
cleanup path has not been exhaustively traced here. Use the stage source and
tests before relying on a particular failure or media guarantee.

## Browser and configuration path

`packages/engine/src/index.ts` re-exports public contracts by subsystem:
configuration, browser management, frame capture, encoders, media extraction,
system-resource probes, and diagnostics. `configRoles.ts` assigns each engine
setting a role:

- `capture`: can affect output and is serialized as the render capture plan;
- `machine`: local-machine settings that can affect output but are not sent to
  workers;
- `host`: settings that affect scheduling/runtime but neither output nor
  worker capture state.

The role map uses a type-level completeness check against `EngineConfig`.
`config.test.ts` verifies defaults, programmatic overrides, environment
variables, and invalid-value handling for selected settings.

## HTTP render service path

`packages/producer/src/server.ts` creates a Hono application. `createProducerApp`
installs middleware for optional bearer-token authentication, allowed host
checks, cross-origin browser request rejection, and handlers for health,
render, streaming render, queue, lint, and output downloads. It enables request
path confinement by default unless overridden through options. The lower-level
`createRenderHandlers` factory itself documents that callers must supply their
own authentication when mounting it.

These are multiple security modes, not one uniform default. A host should read
the package documentation and the concrete factory options for the exact mode
it deploys.

## Preview asset-serving path

`createFileServer` in `producer/src/services/fileServer.ts` creates an
origin-bound Hono file server. It rewrites/injects the runtime and render
scripts into the entry HTML, resolves requested paths under the project or
compiled directory, checks containment, filters private project paths, and
serves regular files with content types. The code explicitly rejects path
traversal outside configured roots. Optional outside-project asset behavior
has separate script/link checks.

This walkthrough does not establish that all project-provided JavaScript is
safe; the core documentation explicitly warns that raw JavaScript/CSS inputs
are executable/trust-sensitive.

## Source coverage limits

The walkthrough follows public entry points and representative control-flow
files. It does not inspect every engine service, all CLI command handlers,
every Studio mutation, cloud infrastructure module, generated runtime file, or
all tests. See `14-EVIDENCE-AND-SOURCE-COVERAGE.md`.

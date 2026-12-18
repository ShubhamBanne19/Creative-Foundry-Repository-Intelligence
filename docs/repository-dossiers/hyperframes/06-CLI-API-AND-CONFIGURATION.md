# HyperFrames — CLI, API, and Configuration

**Evidence snapshot:** `c2c28794160d0334d085ead940a123a3c7a7db35`
**Status:** Public surfaces inventoried; full command schema not reproduced.

## CLI surface

The `@hyperframes/cli` package publishes a `hyperframes` binary and a
`hyperframes-localize-fonts` binary. The CLI reference groups commands into:

- project authoring (`init`, `add`, `catalog`);
- media intake and preparation (`capture`, transcription, TTS, audio and media
  tools);
- inspect/check (`lint`, `check`, `snapshot`, `keyframes`, compare);
- timeline/history edits;
- local rendering, benchmarking, and batch/variable workflows;
- remote/cloud rendering and deployment;
- agent skills, authentication, share/review, diagnostics, and maintenance.

Most commands accept `--json`; the reference enumerates exceptions and defines
structured metadata/version behavior. Scripts should read JSON mode from the
installed version rather than parse human-readable output.

## Node package APIs

| Package | Documented use |
|---|---|
| `@hyperframes/core` | Types, parsing, generation, project compilation, runtime, variables |
| `@hyperframes/engine` | Browser/capture/encoding primitives and configuration |
| `@hyperframes/producer` | Render job API, HTTP render service, distributed render operations |
| `@hyperframes/studio` | React editor, player, timeline, UI and caption/timeline models |
| `@hyperframes/studio-server` | Hono Studio API and adapter interface |
| `@hyperframes/aws-lambda` | Lambda handler, SDK, S3 transport, optional CDK |
| `@hyperframes/gcp-cloud-run` | Cloud Run server/SDK, GCS transport and Terraform |

Use only package export paths present in the pinned package manifest; internal
source files are not automatically public APIs.

## Producer HTTP API

`createProducerApp`/`startServer` expose routes documented as render, streaming
render, queue, lint, health, and output download. The server documentation
describes bearer-token checks, origin/host checks, default loopback binding,
path confinement, debug restrictions, and render concurrency. Lower-level
`createRenderHandlers` deliberately does not authenticate callers and must be
mounted behind host authentication.

## Studio API

`createStudioApi(adapter)` exposes a Hono app mounted next to Studio. The host
implements project resolution, bundling, linting, render startup, and storage.
Writes are origin-checked; non-loopback hosts need explicit allowance. Review
the current API docs before embedding because adapter capabilities evolve.

## Configuration contract

`EngineConfig` is the typed in-process setting model; environment variables
remain backward-compatible fallbacks. `ENGINE_CONFIG_ROLES` classifies settings
for output capture, local machine, or host scheduling. The producer's
`resolveConfig` re-exports the engine config under its package alias.

Use this precedence when operating:

1. Use typed package options when the caller owns the render job.
2. Use documented CLI flags for a shell-driven workflow.
3. Use environment variables for process/deployment configuration and
   backward compatibility.
4. Check the pinned version and defaults before propagating settings to
   distributed workers.

## Versioning and compatibility

At the pinned revision, CLI, engine, and producer package versions are
`0.10.49`; internal workspace versions use workspace dependencies. This does
not prove API compatibility with other releases. Cloud adapters and workers
must be upgraded as a coordinated version set according to their deployment
documentation.

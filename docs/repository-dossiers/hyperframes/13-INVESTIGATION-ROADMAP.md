# HyperFrames — Investigation Roadmap

**Evidence snapshot:** `c2c28794160d0334d085ead940a123a3c7a7db35`
**Status:** Dossier evidence plan; not an upstream product roadmap or adoption plan.

This chapter lists evidence work required to complete the HyperFrames dossier.
It does not recommend implementation in Creative Foundry or request changes to
the upstream project.

## Priority 1 — Close source coverage

1. Trace CLI `render`, `preview`, `check`, and JSON serialization handlers to
   their package calls and subprocess lifecycle.
2. Trace producer compile, media extraction, audio, capture, encode, assemble,
   cancellation, cleanup, and validation stages through code and matching
   tests.
3. Trace engine browser acquisition, network policy, remote downloads, cache
   ownership, failure classification, and process teardown.
4. Trace Studio API write/mutation paths, source backups, path policy, and
   local binding behavior.
5. Trace the AWS and GCP request/plan/chunk/assembly handlers and infrastructure
   configuration.

## Priority 2 — Run reproducible verification

On a supported toolchain, follow the upstream build instructions and run
focused engine/producer/core tests. Capture Node/Bun/Chrome/FFmpeg versions,
OS, GPU mode, command, test output, and commit SHA. Use Docker for golden
regression tests as prescribed. Do not update golden baselines as a substitute
for review.

## Priority 3 — Test intended workstation fit

After Node >=22.19, Bun, FFmpeg, and a supported Chrome are available, benchmark
representative HyperFrames compositions on the actual Windows workstation:

- a short 1080p composition with multiple text/layer animations;
- a talking-head project with source video, captions, and audio mix;
- an effect-heavy composition using blur/shader/3D features;
- one low-memory/concurrency run and one GPU mode comparison.

Measure wall time, process-tree peak memory, CPU/GPU utilization, scratch
growth, output size, and failure/recovery behavior. Record visual/audio QA and
test each condition more than once. Do not extrapolate performance from upstream
documentation.

## Priority 4 — Close rights and integration questions

- Verify all licenses for any candidate package, catalog block, font, model,
  and media asset.
- Compare public package semver and concrete API usage across the target
  HyperFrames release and prospective adapters.
- Review remote connector terms/data handling separately from local CLI use.
- Only then provide evidence to the architecture council.

## Exit criteria

The dossier is ready for independent verification only when the evidence
coverage table reflects completed source/test review, open issues are
explicitly recorded, and its claims can be checked against the pinned source.
Independent verification remains a separate next phase.

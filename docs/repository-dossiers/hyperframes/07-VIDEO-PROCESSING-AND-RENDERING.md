# HyperFrames — Video Processing and Rendering

**Evidence snapshot:** `c2c28794160d0334d085ead940a123a3c7a7db35`
**Status:** Pipeline documentation and representative source reviewed; no renders executed.

## Processing pipeline

The producer documents a sequence of:

1. **Compile:** bundle/validate the project and resolve composition timing,
   variables, fonts, and assets.
2. **Probe:** use browser/media information to reconcile duration and media.
3. **Extract video/audio:** prepare media assets for frame capture and mix.
4. **Capture plan:** select a suitable strategy based on output, capture
   features, host, and resource constraints.
5. **Capture:** use Chrome and the page seek protocol to capture frames at
   requested times.
6. **Encode and assemble:** encode frames and audio, then assemble final output
   or image sequences.

`@hyperframes/producer` documents capture implementations for streaming,
segmented, disk, and HDR-layered routes. `capturePlan.ts` models these as a
discriminated union. `captureCost.ts` estimates complexity and selects workers;
fallback routing can change plans after specific capture failures.

## Determinism

The engine seeks exact composition times rather than sampling real-time
playback. This is intended to avoid wall-clock frame drops. It does **not**
guarantee byte-identical images across environments: Chrome, fonts, GPU
behavior, codecs, and host configuration can affect pixels. Regression fixtures
use pinned Docker baselines to reduce environment drift.

## Formats and restrictions

Producer documentation lists:

- **MP4:** H.264/AAC default delivery path; HDR is available under supported
  settings.
- **WebM:** VP9/Opus path; often slower, with transparency use cases.
- **MOV:** documented transparent ProRes 4444 path.
- **GIF:** silent output.
- **PNG sequence:** lossless frame output, with audio sidecar where needed.
- **HLS:** VOD playlist/directory output, SDR only; specific GPU/distributed
  constraints apply.

Distributed rendering is documented for a subset of formats and integer frame
rates; docs state it refuses unsupported HDR and some format combinations.
Always validate exact config against the pinned package.

## Media and assets

The engine documents remote HTTPS asset downloads with byte/time/speed/free
space limits. The producer localizes remote media/fonts and inlines eligible
remote scripts/styles during compilation, with count/time limits. These are
separate paths and their controls should not be assumed identical.

Composition variables are typed and can be validated against declarations.
Core generation can emit authored raw code; trusted-input requirements still
apply.

## Quality and output validation

Producer jobs may enforce strictness policies and expected output dimensions.
Duration alone does not prove all frames exist; some formats omit usable frame
counts, in which case the documented validator skips that specific check and
continues others. Debug mode can retain render logs. The regression harness
compares outputs with golden video/compiled-HTML fixtures using PSNR and
audio-correlation thresholds.

## Performance and rendering limits

The engine supports browser GPU modes, browser pooling, parallel capture,
streaming encode, memory-aware worker sizing, and a low-memory profile. Source
comments describe the low-memory threshold as `<= 8192 MiB`; this is a
heuristic grounded in particular laptop/container scenarios, not a benchmark
for every 8 GB or 16 GB machine.

Do not infer production render time or quality from a demo. Benchmark with
fixed inputs, software versions, settings, and output validation on target
hardware.

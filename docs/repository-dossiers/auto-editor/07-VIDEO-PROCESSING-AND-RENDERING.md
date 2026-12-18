# Auto-Editor — Video Processing and Rendering

**Evidence snapshot:** `e73eda6614e1e3883a197fd5d8bdc131f439f5f7`
**Status:** Representative processing and rendering paths inspected; no media test performed.

## Processing model

Auto-Editor analyzes audio/video/subtitle information into activity labels at
a timebase, then maps labels and explicit ranges to timeline actions. The
result can cut, preserve, speed up, alter, or layer sections. It is not limited
to silence removal.

### Audio

`src/analyze/audio.nim` resamples audio to a configured format, groups samples
into timebase chunks, and records the maximum absolute sample for selected
channel(s). SIMD implementations are present for supported architectures, with
scalar handling for remaining samples. Other audio processing is in
`src/render/audio.nim` and related FFmpeg wrappers.

### Motion and black frames

`src/analyze/motion.nim` decodes video frames, optionally crops, converts to a
grayscale analysis representation, and counts changed pixels between frames.
Blackdetect and subtitle/word methods live in other analyzer modules. Threshold
and timebase choices affect whether frames are marked active.

## Timeline and rendering

`buildTimeline` creates a timeline with source clips, effects/actions, layers,
and transitions. `makeMedia` builds output streams and chooses encoders based
on container rules and configuration. It may preserve eligible source packets
through a partial-lossless plan; otherwise, decoded video frames are
transformed and encoded. Audio may be mixed into one stream or retained in
separate timeline layers, depending on options and output.

Actions can include speed/time-stretch, volume, filters, keyframed effects,
overlays, and generated content. Transitions are represented in the timeline
and rendered through transition-specific code. This is a native timeline and
render pipeline, not merely an FFmpeg command template.

## Interchange formats

Editor export serializes a timeline into a target editor's format. Importers
reconstruct timelines from supported files, with documented limitations for
particular formats/features. The target editor and its format version matter;
successful serialization does not guarantee identical playback or editability.

## Limits evidenced in docs

The supported-media page documents limits for media duration/frame/sample
counts and states codec/container availability depends on the FFmpeg build.
Free render size and multi-source limits are enforced in the render/license
path. Feature flags can change codec and transcription availability.

## Quality caveats

- Analysis is threshold/timebase based; results depend on thresholds and media
  stream selection.
- Motion analysis uses a reduced grayscale representation, not semantic scene
  understanding.
- Container support does not guarantee every embedded stream can be decoded or
  preserved.
- Interchange export may drop unsupported constructs; verify in the target
  editor.
- No render, encode-parity, or performance benchmark ran for this dossier.

## Evidence references

- `src/analyze/audio.nim`, `src/analyze/motion.nim`,
  `src/analyze/blackdetect.nim`, `src/analyze/subtitle.nim`.
- `src/conductor.nim`: `buildTimeline`, `editMedia`.
- `src/render/format.nim`: `makeMedia`.
- `src/render/video.nim`, `src/render/audio.nim`,
  `src/render/transition.nim`, `src/render/partialplan.nim`.
- `docs/src/docs/supported-media.md`; `src/license.nim` free size constants.

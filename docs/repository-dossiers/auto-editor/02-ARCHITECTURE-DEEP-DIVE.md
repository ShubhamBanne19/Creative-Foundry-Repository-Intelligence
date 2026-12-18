# Auto-Editor — Architecture Deep Dive

**Evidence snapshot:** `e73eda6614e1e3883a197fd5d8bdc131f439f5f7`
**Status:** Selected CLI, analysis, timeline, rendering, and interchange paths inspected; independent verification pending.

## System shape

Auto-Editor is a compiled Nim command-line application that analyzes media,
builds an editable timeline, then either renders a media file or writes an
editor/timeline interchange format.

```text
CLI / subcommand
  -> input acquisition and FFmpeg-backed probing
  -> audio/video/subtitle analysis -> labels per timebase section
  -> margins, smoothing, manual ranges and actions
  -> multi-track v3 timeline
  -> render through FFmpeg libraries OR export/import timeline format
  -> output media, editor project, clips, or timeline JSON
```

`src/main.nim` owns command-line parsing and dispatch; `src/conductor.nim`
coordinates analysis-derived timeline construction and output selection;
`src/timeline.nim` defines timeline structures; `src/render/` and
`src/exports/`/`src/imports/` implement output paths. The selected paths do
not constitute a complete audit of every CLI option or render mode.

## Analysis and decision model

`--edit` expressions are parsed into a tree of methods and boolean operators.
Methods include audio loudness, video motion, black-frame detection, subtitle
regex, and whole-word matching. Analysis produces active/inactive results at a
configured timebase. Labeled edit expressions extend the model to labels
0–255; action selection maps those labels to `cut`, `nil`, speed/effects, or
other behaviors.

The conductor applies padding/smoothing to the activity mask, combines media
inputs into a linear timeline where applicable, then applies explicit actions,
layers, and transitions. Manual range operations can override the analysis
decisions. Detailed algorithm characteristics must be checked in each
`src/analyze/` module and associated CI tests.

## Timeline and render boundaries

The `v3` timeline stores a timebase, resolution, background, per-layer video,
audio, and subtitle clips, inline captions, markers, effects, and transitions.
The source explicitly prevents implicit copying of this large structure and
exposes an explicit `clone`.

The renderer opens output through FFmpeg bindings and creates video/audio/
subtitle streams from the timeline. It can select codecs according to output
container rules, mix or preserve separate audio layers, and use partial-lossless
video paths when its planner can preserve eligible source packets. Ineligible
paths use decoded frames and encoder pipelines. Specific codec/feature support
depends on the FFmpeg components built into the chosen binary.

## Build and deployment shape

`ae.nimble` describes a Nim >=2.2.2 application and tasks for native builds,
custom FFmpeg dependencies, cross-compilation, and WebAssembly. `config.nims`
and environment switches control optional components. The project is
therefore more tightly coupled to its selected FFmpeg build than a wrapper
that shells out to any system FFmpeg binary.

## Interchange boundary

`src/conductor.nim` dispatches exports for Auto-Editor timeline JSON versions,
Premiere/Resolve XML, Final Cut Pro XML, Shotcut/MLT, Kdenlive, OTIO and CMX
EDL. Import paths include Auto-Editor timelines, FCP7 XML, FCPXML and EDL.
Each format has different fidelity limits; the presence of an importer/exporter
does not prove full round-trip parity.

`planEdit` exposes an exported Nim procedure that returns a simple cut/action
plan only for linear timelines. It intentionally drops layers and placed
transitions. This is a source-level integration seam, not evidence of a stable
published library API or compatibility promise.

## Evidence references

- `src/main.nim` — CLI parsing and dispatch.
- `src/edit.nim`, `src/editexpr.nim`, `src/editmethods.nim` — edit expression
  parsing, methods, and operators.
- `src/conductor.nim`: `buildTimeline`, `planEdit`, `editMedia`.
- `src/timeline.nim`: `v3`, `Clip`, `CaptionTrack`, timeline construction.
- `src/render/format.nim`: `makeMedia`.
- `src/exports/`, `src/imports/` — format-specific interchange.
- `ae.nimble`, `config.nims` — compiler, FFmpeg and cross-build configuration.

## Not established

- Complete media-format, codec, color-management, and hardware-acceleration
  support at this pinned revision.
- Whether a third-party Nim consumer is supported as a stable API client.
- Interchange round-trip fidelity for complex layered timelines.
- Whether static binaries can be redistributed for the intended purpose
  without additional notices or license review.

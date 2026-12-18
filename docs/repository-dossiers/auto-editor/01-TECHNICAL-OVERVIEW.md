# Auto-Editor — Technical Overview

**Evidence snapshot:** `e73eda6614e1e3883a197fd5d8bdc131f439f5f7`
**Status:** Partial source trace of build metadata, CLI, conductor, and timeline.

## Purpose and shape

Auto-Editor is a standalone Nim command-line application for automatic media
editing. Its source is organized around a CLI entry point, edit orchestration,
media/analysis modules, a native timeline model, rendering, and import/export
modules. Unlike the agent workflow projects, it owns a timeline representation
and emits rendered media or editor-interchange files.

## Implementation boundaries evidenced in source

- `src/main.nim` contains command-line parsing and imports edit/conductor,
  media, rendering, and utility modules.
- `src/conductor.nim` coordinates timeline operations and imports concrete
  export modules including EDL, FCPXML, Kdenlive, Shotcut, OpenTimelineIO, and
  JSON; corresponding import modules are also present.
- `src/timeline.nim` defines a multi-track structure for video, audio,
  subtitle streams, captions, markers, effects, and transitions.
- `ae.nimble` declares Nim `>=2.2.2`, a native executable, tests, and build
  tasks. It also configures optional codec and FFmpeg-related build components.

The README documents analysis-driven editing such as audio/motion methods, but
the analysis algorithms and exact handoff into timeline generation still need
to be followed through `src/analyze/` and the edit pipeline.

## Automation and integration

The directly evidenced automation surface is the CLI. Export formats could
provide an interoperability route, but import/export syntax, metadata
preservation, and round-trip fidelity must be tested per format. The timeline
types are Nim implementation details unless a stable external API is
documented.

## Evidence references

- `ae.nimble` — toolchain and build configuration.
- `src/main.nim` — executable assembly and CLI modules.
- `src/conductor.nim` — edit orchestration and import/export dispatch.
- `src/timeline.nim` — timeline data structures.
- `src/analyze/`, `src/render/`, `src/exports/`, `src/imports/` — remaining
  implementation areas to trace.

Use the corresponding commit-pinned files in
[WyattBlue/auto-editor](https://github.com/WyattBlue/auto-editor/tree/e73eda6614e1e3883a197fd5d8bdc131f439f5f7).

## Not yet established

- Supported codecs and media edge cases at the pinned revision.
- Performance and resource constraints for analysis and rendering.
- Exact interchange fidelity and which editor formats are actively tested.
- Whether a supported library interface exists beyond CLI invocation.

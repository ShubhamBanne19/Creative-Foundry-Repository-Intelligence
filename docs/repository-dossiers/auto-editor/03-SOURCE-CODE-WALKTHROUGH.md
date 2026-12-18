# Auto-Editor — Source Code Walkthrough

**Evidence snapshot:** `e73eda6614e1e3883a197fd5d8bdc131f439f5f7`
**Status:** Representative control paths traced; not a line-by-line audit.

## CLI and command dispatch

`src/main.nim` imports the CLI, conductor, media, edit, FFmpeg, rendering,
license, and utility modules. It parses the main command and options, maps
options into `mainArgs`, then calls the edit pipeline. Subcommands such as
`info`, `levels`, `cache`, `subdump`, and `whisper` have separate modules under
`src/cmds/`.

`src/cli.nim` defines option metadata and categories; `src/main.nim` handles
the application-level argument values. `src/action.nim` parses action strings
into typed actions, including animated/keyframed values.

## Edit-analysis path

1. `src/edit.nim:parseEdit` parses `--edit` syntax into an `EditExpr`.
   `src/editexpr.nim` defines methods/operators and declares whether an
   expression needs video or audio.
2. `src/edit.nim:interpretEdit` evaluates methods against the input container.
   The audio analyzer reads/resamples FFmpeg frames into timebase-sized chunks
   and calculates levels; motion analysis decodes/scales/grayscales frames and
   compares pixels; other modules handle black frames and subtitles.
3. Boolean operators combine method masks. The conductor applies margins,
   smoothing, intro/outro margins, explicit range overrides, label actions,
   layers, and transitions.
4. `src/conductor.nim:buildTimeline` returns a `BuiltTimeline`; it handles
   media inputs and selected Auto-Editor/FCPXML/EDL timeline inputs.

The exact numeric semantics, error paths, and codec-specific decoder support
need review in the individual analyzer modules and external tests.

## Timeline and output path

`src/timeline.nim` defines older linear timeline structures (`v1`, `v2`) and
the layered `v3` structure. `buildTimeline` creates clips/actions on the v3
model. `planEdit` returns a list of linear chunks, but errors when layers or
other structure makes the timeline non-linear.

`src/conductor.nim:editMedia` resolves output path/format, protects against
overwriting an input file, applies multi-source export license checks, and
dispatches timeline exports. Media output proceeds through `src/render/format.nim:makeMedia`,
which creates FFmpeg streams, applies codecs/rules, and chooses video/audio
frame or packet iterators.

## Cache and build configuration

`src/cache.nim` stores typed analysis arrays under a temp-directory cache
tagged with input path, modification time, file size, timebase, method, and
arguments. A codec marker and array length protect decoding; the cache prunes
older entries after its configured file-count limit. Content is not directly
hashed into the key, so same-path, same-size, same-mtime replacement is a
possible stale-cache scenario.

`ae.nimble` configures static dependency downloads/builds and native or
cross-compilation tasks. `config.nims` passes optional library flags and
compiler/linker settings. Review those files before assuming a system FFmpeg
installation is sufficient.

## Source coverage limits

This walkthrough does not trace every `src/analyze/` method, render effect,
export/import format, microphone backend, transcription backend, licensing
branch, platform-specific FFmpeg build, or all CI jobs. See
[evidence and source coverage](14-EVIDENCE-AND-SOURCE-COVERAGE.md).

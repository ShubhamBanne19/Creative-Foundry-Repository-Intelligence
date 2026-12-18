# Auto-Editor — CLI, API, and Configuration

**Evidence snapshot:** `e73eda6614e1e3883a197fd5d8bdc131f439f5f7`
**Status:** CLI and selected Nim module surfaces inspected; no compatibility promise identified.

## CLI entry points

`src/main.nim` is compiled as the `auto-editor` executable. It supports the
main edit/render option set and dispatches subcommands declared in source,
including `info`, `levels`, `cache`, `desc`, `subdump`, and `whisper`.
`auto-editor --help` is the definitive option list for a particular binary.

The CLI spans:

- input files, URL inputs (with `yt-dlp`), and microphone capture;
- edit expressions and label/action selection;
- range edits, margins, smoothing, markers, transitions, and layers;
- video/audio/subtitle codecs, resolution, scale, bitrate/CRF, and sample rate;
- output format, export targets, preview/progress, and license key.

## Edit expression

`src/editexpr.nim` models methods and boolean operators as a typed AST.
`src/editmethods.nim` is the source of method names, argument order, defaults,
and media requirements; the website's edit reference is generated from it.
This is stronger internal structure than a shell wrapper, but it is not itself
a versioned public protocol.

## Timeline formats and Nim exports

The `.v1`, `.v2`, and `.v3` JSON timeline formats are documented separately;
`.v3` represents layered timelines. Import/export support and format versions
are implemented in `src/imports/` and `src/exports/`.

Nim symbols marked with `*` (for example `parseEdit`, `buildTimeline`, and
`planEdit`) are exported from their modules. The repository is configured as
an executable project; no separate stable library packaging or semver API
contract was established in this review.

## Configuration and licensing

- Build feature selection comes from `DISABLE_VPX`, `DISABLE_SVTAV1`,
  `DISABLE_HEVC`, `DISABLE_WHISPER`, `DISABLE_VPL`, `DISABLE_LIBASS`, and
  `ENABLE_WEBP` as seen in build files.
- `-k/--license-key` or `AE_PRIVATE_LK` provides a license key; `@FILE` reads
  a key file. The source validates signed key payloads and may gate features.
- The default output codec/container is selected by output format rules;
  supported codecs depend on the built binary.

## Compatibility guidance

Pin the executable version and build configuration when automating. Treat
human-readable CLI output as unstable unless documented otherwise. For
programmatic integration, prefer a subprocess with explicit arguments and
validated file contracts over linking internal Nim modules until an API
support policy is established.

## Evidence references

- `src/main.nim`, `src/cli.nim` — application CLI and option metadata.
- `src/edit.nim`, `src/editexpr.nim`, `src/editmethods.nim` — expression
  contract.
- `src/conductor.nim` — `buildTimeline`, `planEdit`, `editMedia`.
- `src/license.nim` — key source and paid-feature checks.
- `ae.nimble`, `config.nims` — build-time feature selection.
- `docs/src/docs/v1.md`, `v2.md`, `v3.md` — timeline format documentation.

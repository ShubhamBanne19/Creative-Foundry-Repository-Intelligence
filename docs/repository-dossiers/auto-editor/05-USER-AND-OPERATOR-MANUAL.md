# Auto-Editor — User and Operator Manual

**Evidence snapshot:** `e73eda6614e1e3883a197fd5d8bdc131f439f5f7`
**Status:** Operator commands summarized from pinned docs and skill; no render run.

## Basic workflow

```text
auto-editor input.mp4 --preview
auto-editor input.mp4 -o output.mp4
```

The README describes the default as audio-based dead-space editing. The
`--preview` mode reports what would be cut without creating a rendered output.
Use `info` to inspect streams and codecs, adjust the edit method and padding,
then render or export a project for a supported editor.

## Choosing active sections

`--edit` defines activity. Common methods include audio threshold (the default
is documented as `audio:threshold=0.04,stream=all`), motion, blackdetect,
subtitle regex, and whole-word matching. Methods can be composed with `or`,
`and`, `xor`, and `not`. `--edit:N` and `--when:N` assign extra labels/actions.

`--margin` adds padding around active regions; `--smooth` removes very short
cuts/clips according to its thresholds. `--cut`, `--keep`, `--set-speed`, and
`--set-action` express explicit ranges. Time values can use frames/timebase or
seconds; consult the current range-syntax docs.

## Actions, effects, and capture

Actions can cut, retain, change speed/volume, apply visual effects, create
overlays, or animate selected parameters. Some actions generate layers rather
than a simple per-frame effect. The separate `auto-editor-effects` and
`auto-editor-transitions` skills cover these advanced cases.

`:mic` records audio on supported platforms. For editor/timeline exports, the
export skill documents preserving a sibling recording source; ordinary media
renders use different temporary-capture behavior. Verify current platform and
codec support before relying on microphone capture.

## Export and import

`--export` can produce rendered media, clip sequences, Auto-Editor `.v1`/`.v2`/
`.v3` timelines, Premiere/Resolve XML, Final Cut Pro XML, Shotcut/MLT,
Kdenlive, OTIO, and CMX 3600 EDL. The export skill documents supported importer
families. Some formats omit features; e.g., CMX EDL is constrained and complex
FCPXML structures may be left out with warnings.

## Output review and operational care

- Use `--preview` before long renders and confirm input/output paths.
- Use `info`, `levels`, and `cache` subcommands to inspect media, analysis, and
  cache state.
- Do not assume audio/video tracks, subtitle tracks, or transitions survive
  every export format.
- Codec availability depends on the binary's embedded FFmpeg build.
- Multi-source high-resolution renders and some editor exports are gated by
  product licensing; the free build may restrict output dimensions.
- Preserve originals and verify exported projects in the target editor.

The shipped `auto-editor` skill describes operational use. The project does
not provide a GUI in this source checkout; separate online/app products are
referenced by the README and have their own assets/terms.

## Evidence references

- `README.md` — default workflow, edit methods, export list.
- `skills/auto-editor/SKILL.md` — editing and label workflow.
- `skills/auto-editor-effects/SKILL.md`,
  `skills/auto-editor-transitions/SKILL.md`,
  `skills/auto-editor-export/SKILL.md` — advanced operation.
- `docs/src/installing.md`, `docs/src/docs/supported-media.md`.

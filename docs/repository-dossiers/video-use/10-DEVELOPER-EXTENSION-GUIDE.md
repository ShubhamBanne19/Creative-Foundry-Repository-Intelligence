# Video Use — Developer and Extension Guide

**Evidence snapshot:** `43cfc566833548093455c9d4a46bd69913b7e552`
**Status:** Existing extension seams inventoried; no plugin or helper implemented.

## Extension surfaces

- **Transcript processing:** modify or add scripts around Scribe JSON and the
  packer. Preserve original word timestamps and distinguish word, spacing, and
  audio-event entries.
- **EDL consumers:** `render.py` is the primary consumer. The EDL is ordinary
  JSON, not a published schema; integrations should validate their own inputs
  and pin the expected repository revision.
- **Media operations:** FFmpeg/ffprobe filters and subprocess calls implement
  extraction, color, subtitles, overlays, and audio normalization.
- **Timeline inspection:** `timeline_view.py` is a range-based PNG inspection
  helper with optional transcript labels; whole-EDL mode is not implemented.
- **Animation slots:** the skill describes separate directories per animation
  and permits HyperFrames, Remotion, Manim, or PIL/PNG sequences.
- **Agent workflow:** `SKILL.md` is the central extension point for prompts,
  editing process, and quality expectations. Updating instructions does not
  create a technical enforcement boundary.

## Local development

The project is intentionally not packaged as a Python API. Install metadata
supports editable installation for dependencies, but declares no importable
modules or console scripts. Helpers rely on sibling imports and are executed
as scripts. Avoid treating internal functions as stable external contracts.

The focused test command is:

```bash
python -m unittest discover -s tests -v
```

On Windows, use UTF-8 console output when exercising code paths that print
Unicode progress characters, or verify terminal encoding first.

## Extension quality criteria

For a new helper or integration:

- Define input/output shape and failure behavior explicitly.
- Keep media paths and outputs scoped to the user's chosen project directory.
- Make upload, overwrite, and render side effects visible to the operator.
- Add tests for malformed inputs, timestamps, repeated sources, mixed frame
  rates, and Windows path/encoding behavior as appropriate.
- Preserve `SKILL.md` approval and review gates; do not make silent edits or
  third-party uploads.
- Record tool versions and rights for external libraries, fonts, media, and
  templates.

## Potential extension gaps to investigate

- Formal EDL and transcript schemas with validation.
- Stable cache identity derived from source content plus audio track.
- Test coverage for transcription, packing, timeline extraction, and complete
  FFmpeg command generation.
- Cross-platform setup, font selection, console output, and end-to-end test
  fixtures.

These are research candidates, not an approved implementation plan.

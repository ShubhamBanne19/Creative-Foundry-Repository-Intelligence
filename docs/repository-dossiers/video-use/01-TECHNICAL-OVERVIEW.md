# Video Use — Technical Overview

**Evidence snapshot:** `43cfc566833548093455c9d4a46bd69913b7e552`
**Status:** Partial source trace of skill and helpers; focused render tests were
run, but independent verification is pending.

## Purpose and shape

Video Use is an agent-driven editing workflow implemented as a skill plus
Python helpers. It does not expose a conventional Python package API in the
inspected `pyproject.toml` (`py-modules = []`). The workflow's intermediate
artifacts—transcript JSON, packed transcript Markdown, and EDL JSON—are
potential automation boundaries.

## Workflow evidenced in source

1. `transcribe.py` probes audio tracks, extracts mono 16 kHz PCM with FFmpeg,
   calls ElevenLabs Scribe for word-level timestamps/diarization/audio events,
   and caches the JSON by source and audio track.
2. The skill describes packing transcripts, then using an agent to reason over
   the transcript and inspect selected timeline visuals.
3. `render.py` reads EDL ranges, extracts segments, applies optional grading
   and short audio fades, concatenates segments, and can add overlays/subtitles.
   The helper constructs FFmpeg subprocess commands; output paths are designed
   to live under the user's edit directory.
4. The skill's hard rules and approval steps specify workflow behavior that is
   not enforced solely by the helper API; agent instructions are part of the
   system.

## Runtime and boundaries

The project requires Python `>=3.10` and declares `requests`, `librosa`,
`matplotlib`, `Pillow`, and `numpy`; Manim is optional. FFmpeg/ffprobe and an
ElevenLabs API key are described in setup/workflow instructions. Node and
additional rendering packages are only needed for selected animation paths.

This architecture is best treated as an orchestration layer over media tools
and external services. It is not directly interchangeable with a composition
renderer such as HyperFrames or Remotion.

## Evidence references

- `pyproject.toml` — Python requirement and dependencies.
- `SKILL.md` — approval, workflow, artifact and helper contracts.
- `helpers/transcribe.py` — Scribe request, audio preparation, caching.
- `helpers/render.py` — EDL processing and FFmpeg render stages.
- `helpers/pack_transcripts.py`, `helpers/timeline_view.py` — intermediate
  representation and visual-inspection path (not yet fully traced).

Use the corresponding commit-pinned files in
[browser-use/video-use](https://github.com/browser-use/video-use/tree/43cfc566833548093455c9d4a46bd69913b7e552).

## Not yet established

- Full EDL schema, validation guarantees, and compatibility/versioning policy.
- Upload limits, retries, cost controls, and transcript-data retention.
- Correctness across codecs, frame rates, HDR media, subtitle edge cases, and
  failure recovery.
- How much skill behavior can be made deterministic or safely exposed as tools.

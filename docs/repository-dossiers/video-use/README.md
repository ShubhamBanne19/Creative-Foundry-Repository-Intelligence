# Video Use

- **Upstream:** [browser-use/video-use](https://github.com/browser-use/video-use)
- **Audited snapshot:** `43cfc566833548093455c9d4a46bd69913b7e552`
- **Current status:** README and top-level layout inspected; source-level audit
  not started.

## Initial technical profile

The Python project declares Python `>=3.10`, with `requests`, `librosa`,
`matplotlib`, `Pillow`, and `numpy`; Manim is an optional dependency. The skill
defines an agent workflow, while helpers perform discrete media operations:
word-level transcription through ElevenLabs Scribe, transcript packing,
timeline visualization, grading, and EDL-driven rendering with FFmpeg.

In the inspected transcription helper, audio is extracted as mono 16 kHz PCM,
transcripts are cached per source/track, and the Scribe request asks for
word-level timestamps, diarization, and audio-event tags. The render helper
implements segment extraction, a lossless concat stage, optional overlays, and
subtitle generation. The skill documents HyperFrames, Remotion, Manim, and PIL
as animation options, but their detailed invocation contracts remain to be
checked.

**Evidence checked:** upstream `pyproject.toml`, `SKILL.md`,
`helpers/transcribe.py`, and `helpers/render.py` at the pinned revision. This is
a partial trace, not a full workflow or quality audit.

## Questions for the source audit

- What data contract connects transcript, EDL, helper scripts, and renderer?
- Which processing steps require external APIs, and what local alternatives
  exist?
- How are approvals, retries, and output validation implemented and tested?
- How does this workflow overlap with Auto-Editor and Herk Edit Kit?

See the [technical overview](01-TECHNICAL-OVERVIEW.md) for the initial
implementation trace. This is not an approved architecture decision.

See the [source register](../../AUDIT-REGISTER.md),
[audit scope](../../AUDIT-SCOPE.md), and
[audit state](../../AUDIT-STATE.md).

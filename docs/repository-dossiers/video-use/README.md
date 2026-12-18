# Video Use

- **Upstream:** [browser-use/video-use](https://github.com/browser-use/video-use)
- **Audited snapshot:** `43cfc566833548093455c9d4a46bd69913b7e552`
- **Current status:** 15/15 dossier documents drafted at the pinned revision;
  source coverage is partial, focused tests ran, and independent verification
  is pending.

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

**Evidence checked:** upstream `pyproject.toml`, `SKILL.md`, `install.md`,
helper implementations, and focused render tests at the pinned revision. This
is a partial trace, not a full workflow or quality audit. See
[evidence and source coverage](14-EVIDENCE-AND-SOURCE-COVERAGE.md) for what was
and was not verified.

## Questions for the source audit

- What data contract connects transcript, EDL, helper scripts, and renderer?
- Which processing steps require external APIs, and what local alternatives
  exist?
- How are approvals, retries, and output validation implemented and tested?
- How does this workflow overlap with Auto-Editor and Herk Edit Kit?

## Dossier chapters

1. [Technical overview](01-TECHNICAL-OVERVIEW.md)
2. [Architecture deep dive](02-ARCHITECTURE-DEEP-DIVE.md)
3. [Source code walkthrough](03-SOURCE-CODE-WALKTHROUGH.md)
4. [Installation and setup](04-INSTALLATION-AND-SETUP.md)
5. [User and operator manual](05-USER-AND-OPERATOR-MANUAL.md)
6. [CLI, API, and configuration](06-CLI-API-AND-CONFIGURATION.md)
7. [Video processing and rendering](07-VIDEO-PROCESSING-AND-RENDERING.md)
8. [Testing and quality assurance](08-TESTING-AND-QUALITY-ASSURANCE.md)
9. [Security, performance, and troubleshooting](09-SECURITY-PERFORMANCE-AND-TROUBLESHOOTING.md)
10. [Developer and extension guide](10-DEVELOPER-EXTENSION-GUIDE.md)
11. [Claude operations](11-CLAUDE-OPERATIONS.md)
12. [Licensing and provenance](12-LICENSING-AND-PROVENANCE.md)
13. [Improvement roadmap](13-IMPROVEMENT-ROADMAP.md)
14. [Evidence and source coverage](14-EVIDENCE-AND-SOURCE-COVERAGE.md)

This dossier is research, not an approved architecture or reuse decision.

See the [source register](../../AUDIT-REGISTER.md),
[audit scope](../../AUDIT-SCOPE.md), and
[audit state](../../AUDIT-STATE.md).

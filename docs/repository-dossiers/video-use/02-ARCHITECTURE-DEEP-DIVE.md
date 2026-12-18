# Video Use — Architecture Deep Dive

**Evidence snapshot:** `43cfc566833548093455c9d4a46bd69913b7e552`
**Status:** Selected helper source and the skill workflow inspected; architecture is not independently verified.

## System shape

Video Use is an agent skill and a collection of directly invoked Python
scripts, not a conventional application service or reusable Python package.
The installed `pyproject.toml` declares `py-modules = []` and no console
scripts. The agent reads `SKILL.md`, interprets the user's footage and intent,
and coordinates helpers and optional animation tools.

```text
User footage
  -> ffprobe inventory + transcribe_batch.py
  -> ffmpeg audio extraction -> ElevenLabs Scribe
  -> transcripts/*.json -> pack_transcripts.py -> takes_packed.md
  -> agent/editor decides + user approves strategy
  -> edl.json
  -> render.py -> per-range clips -> concat -> overlays/subtitles -> loudnorm
  -> timeline_view.py + ffprobe self-evaluation -> preview/final
  -> project.md session memory
```

The arrows describe the documented workflow. Only the helper operations are
implemented in Python; editorial analysis, approval semantics, animation-agent
coordination, and the self-evaluation loop are instructions in the skill, not
enforced by a central controller.

## Components and ownership

| Component | Implementation | Responsibility / boundary |
|---|---|---|
| Agent guidance | `SKILL.md`, `install.md` | Workflow, hard rules, EDL example, approval and operator practices |
| Speech transcription | `helpers/transcribe.py`, `transcribe_batch.py` | FFmpeg audio extraction, Scribe API request, JSON transcript cache |
| Transcript reduction | `helpers/pack_transcripts.py` | Word/audio-event entries to phrase-level Markdown |
| Visual inspection | `helpers/timeline_view.py` | Selected frames, audio envelope, optional transcript labels and silence shading |
| Color correction | `helpers/grade.py` | FFmpeg preset or frame-sampled automatic correction |
| EDL render | `helpers/render.py` | Segment extraction, concat, subtitles, overlays, loudness normalization |
| Optional motion graphics | HyperFrames, Remotion, Manim, PIL | Separate per-slot projects/tools, invoked by the agent as needed |

## Data contracts

- **Transcript:** raw JSON returned by Scribe, expected to contain a `words`
  array with `word`, `spacing`, or `audio_event` entries and timestamps.
- **Packed transcript:** Markdown grouped on a silence threshold or speaker
  change; intended as an agent reading surface, not a round-trippable edit
  format.
- **EDL:** JSON object with `sources`, ordered `ranges`, optional `grade`,
  `overlays`, `subtitles`, and runtime metadata. `render.py` directly indexes
  required fields and does not provide a schema-validation layer.
- **Rendered output:** segment files and intermediate/final media under the
  EDL directory by convention. The helper accepts explicit paths and does not
  enforce the skill's `<videos_dir>/edit/` policy.

## Key architectural consequences

- **External transcription boundary:** every uncached source is uploaded to
  ElevenLabs. API availability, terms, latency, limits, and data retention are
  outside the local helper's control.
- **Agent is the workflow engine:** approval and editorial reasoning depend on
  the host agent following instructions; direct helper invocation bypasses
  those steps.
- **Filesystem is the state store:** transcripts, EDL, generated assets,
  outputs, and `project.md` are ordinary files, with no central database or
  versioned schema.
- **FFmpeg is the media engine:** Python constructs argument lists and invokes
  local FFmpeg/ffprobe subprocesses. Optional animation engines have separate
  runtime and file-format contracts.
- **No renderer interchangeability is established:** the animation options
  are per-overlay tools, not evidence that their composition formats or
  outputs are interchangeable with the editing pipeline.

## Evidence references

- `pyproject.toml` — package metadata and empty module list.
- `SKILL.md`, sections “The process”, “Hard Rules”, “EDL format” — prescribed
  agent flow and human approval.
- `helpers/transcribe.py`: `transcribe_one`, `call_scribe`,
  `transcript_path`.
- `helpers/pack_transcripts.py`: `group_into_phrases`, `render_markdown`.
- `helpers/render.py`: `extract_all_segments`, `build_master_srt`,
  `build_final_composite`, `main`.
- `helpers/timeline_view.py`: `render_timeline`, `main`.

## Not established

- A stable public Python API or versioned transcript/EDL schema.
- Whether a host agent reliably enforces approval, output-directory, or
  parallel-agent instructions.
- Scribe service retention, request quotas, supported media limits, or a local
  transcription alternative.
- Cross-platform render parity, full media compatibility, or production
  reliability.

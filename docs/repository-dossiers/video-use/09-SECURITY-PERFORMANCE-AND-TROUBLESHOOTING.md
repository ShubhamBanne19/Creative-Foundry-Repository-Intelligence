# Video Use — Security, Performance, and Troubleshooting

**Evidence snapshot:** `43cfc566833548093455c9d4a46bd69913b7e552`
**Status:** Selected trust boundaries inspected; no security audit or performance benchmark performed.

## Trust boundaries and sensitive data

- **Transcription service:** uncached audio is uploaded to ElevenLabs with an
  API key. The helper specifies an HTTP timeout but no application-level retry,
  consent record, retention policy, or request-size guard. Confirm user
  authorization and service terms before processing sensitive footage.
- **Credentials:** `.env` is ignored by Git, but is a plaintext secret file.
  Restrict local access and do not include it in support bundles. In
  `load_api_key`, an empty key entry in a discovered `.env` is returned rather
  than falling through to the environment.
- **Media and transcripts:** source video, transcript text, diarization,
  generated captions, and edit notes can contain personal or confidential
  information. Protect the entire `edit/` directory and any backups.
- **Filesystem paths:** helpers accept source, EDL, output, transcript, and
  overlay paths directly. The skill's `edit/` containment convention is not
  enforced in code. Use only trusted EDLs and review paths before rendering.
- **FFmpeg inputs:** subprocesses are passed argument lists rather than through
  a shell, but EDL-provided paths and raw filter strings still reach FFmpeg.
  Do not treat arbitrary EDLs, filter strings, or media as trusted.
- **Agent authority:** the setup prompt assumes shell access. Skill text is
  guidance, not a sandbox or permission system; isolate the agent and grant
  only the filesystem/network access needed for the task.

## Resource and cost behavior

- Batch transcription defaults to four concurrent workers and Scribe API
  usage. The worker count is configurable, but source code does not impose a
  cost budget or backoff policy.
- Audio extraction creates temporary WAV data; the transcriber scans it in
  chunks for peak level, then uploads it.
- Timeline inspection extracts each frame in a separate FFmpeg process and
  reads a decoded audio window into memory for the envelope.
- Render jobs create per-segment clips, a concat intermediate, composite, and
  final media. Disk capacity and cleanup after interruption are operator
  responsibilities.
- Auto grading samples frames; it is a heuristic adjustment, not color
  matching across cameras.

## Troubleshooting checklist

1. Record pinned repository SHA, Python, FFmpeg/ffprobe, OS/console encoding,
   source codec/rate/orientation, selected audio track, and helper arguments.
2. Check `ffprobe` streams before transcription; select the intended
   zero-based track and ensure it is not silent.
3. Verify `ELEVENLABS_API_KEY` is nonempty in the actual file/environment
   selected by `load_api_key`; test API authorization separately without
   exposing the key in logs.
4. Check whether a transcript cache exists for the source stem/track. If the
   source changed, stale cache is possible because no content hash is stored.
5. Validate EDL JSON and all file paths manually; check positive range lengths
   and source identifiers before render.
6. If Windows console output fails on arrows, run Python with
   `PYTHONIOENCODING=utf-8`; this works around the observed console encoding
   error but does not replace a code-level portability fix.
7. Separate failures by FFmpeg extraction, concat, subtitles, overlay,
   loudnorm, and filesystem stages; retain stderr for diagnosis while removing
   sensitive paths/content before sharing it.
8. Use a short representative clip to test output before committing to a long
   upload or render.

## Open questions

- Scribe retention, training use, geographic processing, limits, and
  contractual terms for the intended account.
- Maximum supported input size/duration and safe parallelism under API quotas.
- Content-hash cache invalidation and collision handling.
- Path confinement, EDL schema validation, and handling of untrusted filters.
- Process/resource cleanup and reproducibility under interruption.
- Windows console and font availability across all helper commands.

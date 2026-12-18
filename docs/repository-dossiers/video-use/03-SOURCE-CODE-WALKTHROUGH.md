# Video Use — Source Code Walkthrough

**Evidence snapshot:** `43cfc566833548093455c9d4a46bd69913b7e552`
**Status:** Helper paths and selected tests traced; not a line-by-line audit.

## Transcription path

1. `transcribe.py:main` resolves the input and edit directory, loads a key,
   then calls `transcribe_one`.
2. `transcript_path` names the cache `<edit>/transcripts/<stem>.json`; only
   nonzero audio-track indices add a `.trackN` suffix.
3. `count_audio_tracks` calls ffprobe. `extract_audio` maps the requested
   audio stream to mono 16 kHz signed 16-bit PCM using FFmpeg.
4. `peak_dbfs` rejects a track below -60 dBFS before upload. `call_scribe`
   sends multipart audio to `/v1/speech-to-text` with `scribe_v1`, word-level
   timestamps, diarization, and audio-event tagging; request timeout is 1800
   seconds.
5. The JSON response is written to the cache path. Existing cache files are
   returned without checking source content, size, or modification time.

`transcribe_batch.py` scans only immediate files in the requested directory,
uses a fixed extension set, and submits pending files to a
`ThreadPoolExecutor` (default four workers). It reports per-file failures and
exits nonzero if any fail. A transcript filename collision is possible for
different source filenames sharing a stem.

## Transcript packing and visual inspection

- `pack_transcripts.py:group_into_phrases` retains words and audio events,
  drops spacing records after using their gap timing, and flushes on long gaps
  or a speaker change. The default gap is 0.5 seconds.
- `timeline_view.py:extract_frames` invokes FFmpeg once per selected sample.
  `compute_envelope` decodes mono PCM and computes a normalized RMS ribbon.
  Optional transcript JSON supplies word labels and silence shading.
- The `--edl` switch in `timeline_view.py:main` is explicitly unimplemented;
  range mode requires a video and `start < end`.
- PIL font selection tries a few macOS/Linux paths then the built-in default;
  there are no Windows font candidates in the inspected list.

## Rendering path

1. `render.py:main` reads JSON with no separate EDL schema validator.
2. `extract_all_segments` resolves one output rate for all segments: explicit
   `--fps`, else the first source's probed rate, else 24 fps. Each EDL range is
   extracted to an individual H.264/AAC MP4 with portrait-aware scaling,
   optional HDR-to-SDR conversion, grade filter, and 30 ms audio fades.
3. `concat_segments` writes a concat-demuxer list and uses `-c copy`.
4. `build_master_srt` optionally maps transcript word times into output
   timeline offsets and groups caption cues. Missing transcript files skip
   captions for those ranges with a console message.
5. `build_final_composite` applies overlays with PTS offsets, then subtitles
   last. Composite video is encoded again; audio is copied.
6. Unless `--no-loudnorm` is set, the composite passes through loudness
   normalization before becoming the requested output.

`grade.py:auto_grade_for_clip` samples FFmpeg `signalstats` and derives bounded
EQ adjustments. `grade.py:apply_grade` writes a copied or re-encoded file.

## Source-level caveats observed

- Transcript cache validity is existence-only, not tied to source content.
- The `render.py` EDL parser directly indexes values such as `sources`, `ranges`,
  range names, times, and overlay fields. Invalid/incomplete EDLs can fail
  during processing rather than at an explicit validation boundary.
- `timeline_view.py` currently offers range inspection only, despite an
  `--edl` option placeholder.
- `render.py` catches any exception importing `grade` and silently supplies a
  fallback grade helper; this can conceal a broken import in standalone use.
- Some helpers use broad fallback behavior (for example ffprobe failures in
  image/grade analysis). A neutral fallback is not proof the input was
  inspected successfully.

## Evidence references

- `helpers/transcribe.py`: `load_api_key`, `extract_audio`, `call_scribe`,
  `transcript_path`, `transcribe_one`.
- `helpers/transcribe_batch.py`: `find_videos`, `main`.
- `helpers/pack_transcripts.py`: `group_into_phrases`, `pack_one_file`.
- `helpers/timeline_view.py`: `extract_frames`, `compute_envelope`,
  `render_timeline`, `main`.
- `helpers/render.py`: `parse_fps`, `probe_source_fps`,
  `extract_segment`, `extract_all_segments`, `build_master_srt`,
  `build_final_composite`, `main`.
- `helpers/grade.py`: `_sample_frame_stats`, `auto_grade_for_clip`,
  `apply_grade`.

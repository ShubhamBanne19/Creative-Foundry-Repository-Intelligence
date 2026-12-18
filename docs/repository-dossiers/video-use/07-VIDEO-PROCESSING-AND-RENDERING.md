# Video Use — Video Processing and Rendering

**Evidence snapshot:** `43cfc566833548093455c9d4a46bd69913b7e552`
**Status:** Render stages and focused tests inspected; no media render was run.

## Processing stages

1. **Audio preparation:** FFmpeg selects one audio stream, converts to mono
   16 kHz PCM, and `peak_dbfs` guards against uploading near-silent tracks.
2. **Transcription:** Scribe returns word-level timestamps, diarization, and
   audio-event tags; output JSON is cached.
3. **Editorial decision:** the agent reads phrase-level packed Markdown and
   optional filmstrip/waveform views, then creates the EDL after strategy
   approval.
4. **Per-range extraction:** `render.py` extracts every EDL range independently,
   scales to 1080p (or 720p draft), optionally tone-maps PQ/HLG sources,
   applies a grade, normalizes to a common frame rate, and encodes H.264/AAC.
   The extraction applies 30 ms fades at each audio boundary.
5. **Concatenation:** FFmpeg's concat demuxer joins the segment files with
   `-c copy`, avoiding another encode at this stage.
6. **Compositing:** optional overlays are time-shifted and overlaid; subtitles
   are added last. This pass re-encodes video when there are overlays or
   subtitles, and copies audio.
7. **Loudness:** final mode measures and applies two-pass FFmpeg `loudnorm`
   targeting -14 LUFS integrated, -1 dBTP, and LRA 11; preview/draft uses the
   one-pass approximation. If measurement parsing fails, code falls back to
   one-pass normalization.

## Rate, orientation, and color handling

- `parse_fps` accepts positive rational/integer/decimal input, with bounds to
  FFmpeg's rational components.
- The render resolves one frame rate for the whole edit: explicit `--fps`,
  otherwise the first range's source average rate (nominal rate fallback),
  otherwise 24 fps. That single rate is passed to every segment, including
  ranges from other sources.
- Portrait detection uses dimensions plus display-matrix rotation side data;
  a plain `rotate` tag is intentionally not used.
- HDR detection recognizes PQ and HLG transfer identifiers and prepends a
  zscale/tonemap chain to the segment filter.
- Grades can be named presets, raw FFmpeg filters, or `auto`. The auto grade
  samples frame statistics and applies bounded EQ adjustments; it does not
  establish an aesthetic or color-accuracy guarantee.

## Subtitle timing and overlay behavior

The SRT builder selects word entries intersecting each EDL range, groups them
into short cues using punctuation, pause, and duration rules, uppercases the
text, and offsets times by accumulated output segment duration. Missing
transcripts skip that range's captions. The composite adds overlays before
burning in subtitles, matching the documented ordering rule.

## Quality interpretation and constraints

The hard rules in `SKILL.md` are operational guidance, not all enforced by
render-time validation. Tests cover selected SRT mapping/chunking, FPS parsing
and rate selection, and portrait detection. They do not prove output quality
across codecs, VFR sources, HDR, audio layouts, subtitle font availability,
overlay alpha, or crash recovery.

The renderer's single-rate policy can change the timing cadence of mixed-rate
source segments. The output uses H.264/AAC and `yuv420p` for extracted clips;
other delivery formats, alpha preservation, and frame-accurate results require
separate verification. No representative media was rendered in this audit.

## Evidence references

- `helpers/transcribe.py`: `extract_audio`, `peak_dbfs`, `call_scribe`.
- `helpers/render.py`: `HDR_TRANSFERS`, `TONEMAP_CHAIN`, `parse_fps`,
  `probe_source_fps`, `extract_segment`, `extract_all_segments`,
  `concat_segments`, `chunk_words`, `build_master_srt`,
  `apply_loudnorm_two_pass`, `build_final_composite`.
- `helpers/grade.py`: `_sample_frame_stats`, `auto_grade_for_clip`.
- `SKILL.md`, “Hard Rules”, “Self-eval”, “Output spec”.
- `tests/test_render_captions.py`, `tests/test_render_fps.py`,
  `tests/test_render_orientation.py`.

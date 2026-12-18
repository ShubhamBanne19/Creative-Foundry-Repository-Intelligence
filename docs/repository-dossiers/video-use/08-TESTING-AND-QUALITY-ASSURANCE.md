# Video Use — Testing and Quality Assurance

**Evidence snapshot:** `43cfc566833548093455c9d4a46bd69913b7e552`
**Status:** Three test modules executed; functional media/API pipeline not exercised.

## Test inventory

The checkout contains three `unittest` modules, all focused on `render.py`:

- `test_render_captions.py`: chunk boundaries, pauses, punctuation, word caps,
  output-timeline SRT mapping, and subtitle-path resolution.
- `test_render_fps.py`: FPS parsing/canonicalization, ffprobe result handling,
  and choosing one rate for multiple segments.
- `test_render_orientation.py`: portrait/landscape dimensions and rotation
  side-data handling.

There are no tests in this checkout for transcription requests, API-key
loading, audio extraction, batching, cache invalidation, transcript packing,
timeline image generation, grade analysis, full FFmpeg rendering, or agent
approval/self-evaluation.

## Validation performed for this dossier

- `python -m py_compile` on helpers and test modules: passed on Python 3.13.7.
- `python -m unittest discover -s tests -v` under the default Windows
  `cp1252` console encoding: 26 tests ran, with one error. The SRT test reaches
  a `print()` containing a Unicode right-arrow in `render.py`, which
  `cp1252` cannot encode.
- Rerun with `PYTHONIOENCODING=utf-8`: all 26 tests passed.
- No dependencies were installed; no Scribe request, media render, benchmark,
  or end-to-end session was performed.

The encoding-dependent test result is a portability observation for this
checkout, not a code change. Several render progress messages also contain
non-ASCII arrows, so Windows console behavior should be checked beyond this
single test.

## QA model described by the skill

The skill prescribes visual checks around every rendered cut, selected start,
middle, and end frames, ffprobe duration comparison, waveform boundary review,
and loudness measurement. For publishable work it also recommends an
independent critic agent and caps self-evaluation at three passes.

These checks are a manual/agent process. No automated acceptance harness
currently enforces completion or stores pass/fail evidence.

## Evidence references

- `tests/test_render_captions.py`
- `tests/test_render_fps.py`
- `tests/test_render_orientation.py`
- `helpers/render.py`: `build_master_srt`, `probe_source_fps`,
  `is_portrait_source`.
- `SKILL.md`, “The process” — preview and self-evaluation checklist.

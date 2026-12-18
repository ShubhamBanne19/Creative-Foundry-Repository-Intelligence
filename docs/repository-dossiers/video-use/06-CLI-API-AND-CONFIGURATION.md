# Video Use — CLI, API, and Configuration

**Evidence snapshot:** `43cfc566833548093455c9d4a46bd69913b7e552`
**Status:** Helper command surfaces inspected; no stable package API identified.

## Command surfaces

The project has no declared console entry points. Helpers are run as Python
files from the checkout (or through the skill's helper-path instructions):

| Helper | Inputs and options evidenced in source |
|---|---|
| `transcribe.py` | Video path; `--edit-dir`, `--language`, `--num-speakers`, `--audio-track` |
| `transcribe_batch.py` | Directory; `--edit-dir`, `--workers`, `--language`, `--num-speakers`, `--audio-track` |
| `pack_transcripts.py` | Required `--edit-dir`; `--silence-threshold`; optional `-o/--output` |
| `timeline_view.py` | Video, start, end; `-o/--output`, `--n-frames`, `--transcript`; `--edl` currently exits as unimplemented |
| `grade.py` | Input/output; `--preset`, `--filter`, `--analyze`, `--print-preset`, `--list-presets` |
| `render.py` | EDL, required `-o/--output`; `--preview`, `--draft`, `--build-subtitles`, `--no-subtitles`, `--no-loudnorm`, `--fps` |

## Transcript contract

The transcriber expects a video with a selectable audio stream and stores the
Scribe response as JSON under `transcripts/`. The packer expects a top-level
`words` list with timestamps and optional `type`, `text`, and `speaker_id`
fields. These shapes are implicit in code; no formal JSON Schema is published.

The cache uses source stem and audio track in its filename. It does not record
or compare a source checksum, so replacing footage under the same name can
reuse stale transcript data.

## EDL contract

The skill's EDL example uses:

```json
{
  "version": 1,
  "sources": {"take-id": "/absolute/path/take.mp4"},
  "ranges": [{"source": "take-id", "start": 2.4, "end": 6.8}],
  "grade": "none",
  "overlays": [{"file": "animations/slot_1/render.mp4",
                "start_in_output": 0.0, "duration": 5.0}],
  "subtitles": "master.srt"
}
```

`render.py` uses `sources`, `ranges`, each range's `source`/`start`/`end`,
and overlay `file`/`start_in_output`/`duration`. `grade`, subtitles, overlays,
and metadata are optional in practice. The script does not check the declared
version or validate types, range bounds, file confinement, or that
`total_duration_s` agrees with the ranges.

## Configuration and credentials

- `ELEVENLABS_API_KEY` is read by `load_api_key` from a repository `.env`,
  current-directory `.env`, or environment variable. A found `.env` entry is
  returned even when empty, so an empty earlier file can prevent the
  environment fallback from being used.
- `--audio-track` is zero-based; track 0 keeps the unsuffixed cache name.
- `--fps` accepts a positive integer, decimal, or rational and canonicalizes
  it for FFmpeg.
- Grade presets and raw FFmpeg filters can be specified in the EDL or via
  `grade.py`; arbitrary filter strings are not a versioned API.
- Animation runtimes are selected per slot and configured in their own
  project directories.

## Compatibility

There is no declared API compatibility policy, package version scheme for
helper contracts, or formal migration path for EDL/transcript artifacts. Pin
the repository revision and keep test EDLs and representative transcript JSON
with any integration work.

## Evidence references

- `pyproject.toml` — no scripts or importable project modules.
- `helpers/transcribe.py`: argument parser in `main`, `load_api_key`,
  `transcript_path`.
- `helpers/transcribe_batch.py:main`.
- `helpers/pack_transcripts.py:main`, `group_into_phrases`.
- `helpers/timeline_view.py:main`.
- `helpers/grade.py:main`, `PRESETS`.
- `helpers/render.py:main`, `parse_fps`, `extract_all_segments`.
- `SKILL.md`, “EDL format”.

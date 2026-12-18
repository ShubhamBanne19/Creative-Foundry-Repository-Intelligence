# Video Use — User and Operator Manual

**Evidence snapshot:** `43cfc566833548093455c9d4a46bd69913b7e552`
**Status:** Documented operator workflow; no complete user editing session executed.

## Typical session

1. Put source footage in a project folder and start the configured agent there.
2. Read `<videos_dir>/edit/project.md` if present; the skill says to summarize
   the last session and ask whether to continue.
3. Inventory media and transcribe uncached sources; explain that transcription
   uploads audio to ElevenLabs Scribe.
4. Pack transcripts and inspect selected timeline ranges rather than dumping
   every frame.
5. Ask material-specific questions, propose a 4–8 sentence editing strategy,
   and wait for the user's confirmation before producing the EDL or changing
   the cut.
6. Render a preview; inspect cut boundaries, visual continuity, subtitle and
   overlay timing, output duration, loudness, and sample frames.
7. Fix and rerender when necessary (the skill caps self-evaluation at three
   passes), then obtain confirmation before a final render and append session
   notes to `project.md`.

These are skill-level agent instructions, not a state machine enforced by the
helpers. An operator invoking scripts directly can bypass the conversation and
approval steps.

## Expected working directory

The skill's example layout puts all generated data under `<videos_dir>/edit/`:
`project.md`, `takes_packed.md`, `edl.json`, transcript cache, animation slots,
graded clips, subtitles, verification images, and renders. Keep original
footage untouched and the `video-use` skill checkout clean.

The helper defaults vary: single-file transcription uses the video's parent
`edit/`; batch transcription uses the selected directory's `edit/`; render
intermediates are relative to the EDL's directory; timeline images go to the
source's `edit/verify/` by default. Pass explicit paths when these defaults
would diverge.

## Review expectations

- Transcript words and timestamps guide candidate cut points; the skill
  requires word-boundary cuts with a 30–200 ms working pad.
- Visuals are inspected at ambiguous decision points and around each rendered
  cut, not as a full-frame inventory.
- Check subtitles, overlays, transitions, crop/orientation, and captions in
  the rendered output, not merely in source footage.
- Measure loudness and peaks rather than claiming subjective listening
  quality. The skill notes that the agent cannot listen.
- Treat preview/draft as review artifacts, not final quality proof.

## Common operating commands

```text
python helpers/transcribe_batch.py <videos_dir>
python helpers/pack_transcripts.py --edit-dir <videos_dir>/edit
python helpers/timeline_view.py <video> <start> <end>
python helpers/render.py <videos_dir>/edit/edl.json -o <videos_dir>/edit/preview.mp4 --preview
python helpers/render.py <videos_dir>/edit/edl.json -o <videos_dir>/edit/final.mp4
```

Use each helper's `--help` and inspect the exact EDL and output paths before
running. These commands can process and overwrite local media; transcript
commands can incur third-party API usage.

## Recovery and continuity

Transcripts and `project.md` are ordinary files. Back them up with the edit
project if continuity matters, and protect them as potentially sensitive
content. The renderer creates intermediate files in the edit directory; the
source does not document a general crash-recovery or cleanup manager.

## Evidence references

- `SKILL.md`, “The process”, “Self-eval”, “Memory — `project.md`”.
- `SKILL.md`, “Directory layout”, “Hard Rules”, “Output spec”.
- `helpers/transcribe.py:main`, `helpers/transcribe_batch.py:main`.
- `helpers/render.py:main`, `helpers/timeline_view.py:main`.

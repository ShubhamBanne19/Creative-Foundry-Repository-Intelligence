# Video Use — Installation and Setup

**Evidence snapshot:** `43cfc566833548093455c9d4a46bd69913b7e552`
**Status:** Upstream installation instructions reviewed; no installation performed.

## Requirements documented upstream

- Python `>=3.10` and the `requests`, `librosa`, `matplotlib`, Pillow, and
  NumPy dependencies from `pyproject.toml`.
- FFmpeg and ffprobe for media processing.
- An ElevenLabs API key for Scribe transcription.
- A host agent capable of loading the skill, such as Claude Code or Codex.
- Optional `yt-dlp` for URL downloads; optional Node-based animation tools or
  Manim when a chosen animation slot needs them.

The project manifest declares Manim under the `animations` optional extra.
`install.md` describes animation engines as lazy, per-project tools. No
Windows-specific setup sequence is documented in that file.

## Upstream setup flow

The documented install flow is to clone the repository to a stable location,
install Python dependencies with `uv sync` or `pip install -e .`, install
FFmpeg, register the entire repository directory in the agent's skills
directory, and configure `ELEVENLABS_API_KEY` through the environment or a
repository-root `.env`.

The instructions emphasize symlinking the whole repository, not just
`SKILL.md`, because the skill expects adjacent `helpers/`. `.env` is ignored by
Git. Never put the key into a project source file, output folder, or committed
change.

## First use and verification

The install guide says to verify the tools and helper availability, and
explicitly warns against spending Scribe credits during install. It also says
to verify with a real command on a real file, but the listed lightweight check
is `timeline_view.py --help` plus `ffprobe -version`; this checks command
availability, not a full transcription/render pipeline.

For a real transcription, confirm the source and selected audio track, explain
that audio is sent to ElevenLabs, then invoke a helper only with user
authorization and an available key. A render smoke test needs an actual
sample, a valid EDL, FFmpeg codecs/filters, and review of the produced output.

## Agent and project separation

Keep the skill checkout and user's footage directory separate. The skill says
all work products belong under `<videos_dir>/edit/`, including transcript
cache, EDL, overlays, temporary clips, and renders. This is a documented
workflow convention; the Python helpers accept paths and do not enforce it.

## Platform and reproducibility notes

- Installation examples focus on macOS and Linux package managers; Windows
  behavior needs its own setup verification.
- Record Python, FFmpeg/ffprobe, agent, and optional animation-tool versions
  with each reproducible render.
- Python dependencies are not lock-pinned in the project manifest; `uv.lock`
  was not present in the inspected checkout.
- Do not install every animation engine globally. The skill recommends
  isolating dependencies inside an animation slot when one is needed.

## Evidence references

- `install.md` — setup and verification instructions.
- `README.md` — manual install examples and first project overview.
- `pyproject.toml` — Python floor, dependency list, optional Manim extra.
- `.env.example`, `.gitignore` — key placeholder and ignored secrets.
- `SKILL.md`, “Setup” — per-session checks and optional tool behavior.

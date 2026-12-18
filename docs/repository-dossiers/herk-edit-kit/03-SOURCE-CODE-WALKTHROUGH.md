# Herk Edit Kit — Source Code Walkthrough

**Evidence snapshot:** `10511e5af86fc47756ea89803b397422e2d89284`
**Status:** Representative paths inspected; remaining inventory is open.

## Entry points

- `package.json` exposes setup, project creation, transcription, catalog,
  preflight, validation, and test commands.
- `AGENTS.md` and `CLAUDE.md` route agent requests to the matching local skill
  and document the expected project and review workflow.
- `.claude/skills/edit-video/SKILL.md` coordinates transcription, silence
  removal, mistake review, story planning, composition, and final inspection.

## Representative processing paths

- `.claude/skills/cut-silences/scripts/cut-silences.mjs` accepts word-level
  transcript JSON, computes pause/head/tail delete ranges, writes an EDL and
  retimed transcript, and optionally invokes FFmpeg.
- `.claude/skills/cut-mistakes/` separates candidate generation from approval
  and application. The operator reviews contextual candidates before writing
  approved ranges.
- `scripts/transcribe-elevenlabs.mjs` extracts mono 16 kHz audio from video
  using FFmpeg, posts it to ElevenLabs Scribe, and writes the returned JSON.
- `scripts/preflight.mjs` statically checks composition structure and inline
  timeline registration. It complements, rather than replaces, HyperFrames
  lint.
- `scripts/validate-beat-sync.mjs` resolves beat start references and compares
  them with word timestamps in the project transcript.
- `.claude/skills/short-form-edit/scripts/validate-plan.mjs` checks caption
  timing, scene coverage, word-to-source mapping, frame alignment, and event
  spacing. `validate-footage.mjs` validates a local footage ledger and hashes.

## Distribution and checks

`scripts/sync-codex-skills.mjs` mirrors canonical skill files and rewrites
`.claude/skills/` resource paths to `.agents/skills/`. In check mode it reports
missing, changed, and extra mirror files.

`scripts/check-kit.mjs` checks the instruction-file parity, skill mirror,
registry/card consistency, local card dependencies, JS syntax, skill metadata
and links, credentials patterns, machine-specific paths, and media allowlist.
The workflow in `.github/workflows/check.yml` runs this check and the test suite
on Windows, macOS, and Ubuntu, then exercises the demo and HyperFrames lint.

## Not traced exhaustively

This pass did not inspect every skill helper, style card, legacy teaching
project, or optional service example. Sources above are selective anchors, not
an exhaustive inventory of all runtime behavior.

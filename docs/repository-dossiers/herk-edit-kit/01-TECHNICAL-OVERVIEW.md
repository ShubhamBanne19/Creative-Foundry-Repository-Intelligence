# Herk Edit Kit — Technical Overview

**Evidence snapshot:** `10511e5af86fc47756ea89803b397422e2d89284`
**Status:** Selected source paths and focused checks inspected; independent
verification pending.

## Purpose and shape

Herk Edit Kit is an agent-guided video-editing workspace for Codex and Claude
Code. It combines editing instructions and skills, local Node.js utilities,
HyperFrames compositions, GSAP-based motion graphics, templates, a card
catalogue, examples, and verification tools. It is not a standalone video
editing engine or a hosted application.

The documented workflow turns source footage and a word-timed transcript into
reviewed cuts, a retimed transcript, a story and visual plan, a HyperFrames
composition, and a reviewed render. Editorial judgment remains necessary:
mistake candidates are review-gated, and automated checks do not prove visual
or audio quality.

## Main implementation areas

- `AGENTS.md` and `CLAUDE.md` provide the shared workspace operating guide.
- `.claude/skills/` is the canonical skill tree; `.agents/skills/` is generated
  for Codex. The pinned checkout contains 15 directories in each tree.
- `scripts/` contains setup, project scaffolding, transcription, preflight,
  transcript conversion, registry, and review utilities.
- Skill-local scripts implement transcript-driven silence/mistake edits and
  short-form plan/footage validation.
- `style-library/` contains two styles and 406 draft cards; `style-templates/`
  contains two whole-scene starting points.
- `examples/` contains synthetic fixtures and starter material; `video-projects/`
  retains published teaching examples.

## Runtime and dependency boundary

The root `package.json` declares Node.js `>=22`, HyperFrames `0.7.109`, GSAP
`3.14.2`, and Playwright `^1.59.1` as development dependencies. The package is
CommonJS by default; new tools use `.mjs` modules. FFmpeg/ffprobe and Chrome or
Chromium are external runtime requirements for media processing and rendering.

HyperFrames supplies composition linting, preview, and rendering. The kit adds
editing workflow and validation around that engine; it does not replace it.
External services such as ElevenLabs and Kie.ai are optional, user-configured
providers, not local package services.

## Evidence and limits

The source trace covers representative transcription, silence and mistake
editing, preflight, beat timing, short-form planning, distribution checks, and
CI. The local distribution check passed. All 11 test cases passed when the two
test files were passed explicitly to Node. The declared `npm test` command did
not run in this environment: Node 20.18.1 is below the project's Node 22
minimum, and its Windows shell did not expand the script's `tests/*.test.mjs`
argument. The pinned project has no installed `node_modules`; render and
HyperFrames CLI checks were not repeated.

The root README advertises 15 skills; `docs/VERIFICATION.md` describes 14
canonical skills in a release record. The pinned tree currently has 15
directories in each skill tree. Treat the release-document count as a
documentation discrepancy pending independent verification.

## Pinned evidence

- [`package.json`](https://github.com/nateherkai/herk-edit-kit/blob/10511e5af86fc47756ea89803b397422e2d89284/package.json)
- [`scripts/`](https://github.com/nateherkai/herk-edit-kit/tree/10511e5af86fc47756ea89803b397422e2d89284/scripts)
- [`.claude/skills/`](https://github.com/nateherkai/herk-edit-kit/tree/10511e5af86fc47756ea89803b397422e2d89284/.claude/skills)
- [`docs/WORKFLOW.md`](https://github.com/nateherkai/herk-edit-kit/blob/10511e5af86fc47756ea89803b397422e2d89284/docs/WORKFLOW.md)

# Herk Edit Kit — Architecture Deep Dive

**Evidence snapshot:** `10511e5af86fc47756ea89803b397422e2d89284`
**Status:** Partial source trace; no architecture approval implied.

## Layers

1. **Agent instructions and skills.** `AGENTS.md`/`CLAUDE.md` describe how the
   workspace is used. `.claude/skills/` is canonical; a synchronizer writes
   path-adjusted copies into `.agents/skills/`.
2. **Local editing tools.** Node scripts and skill-local tools handle project
   creation, transcription requests, transcript/EDL transformations, review,
   and structural validation.
3. **Project workspace.** New projects are created under
   `video-projects/<slug>/`; they hold source assets, transcripts, EDLs,
   compositions, renders, and verification notes. New private projects are
   intended to remain ignored by Git.
4. **Composition and rendering.** HyperFrames interprets HTML compositions and
   timing metadata; GSAP supplies animation timelines. FFmpeg is used directly
   for transcript-guided cut renders and is also required by the render setup.
5. **Reusable resources.** `style-library/`, `style-templates/`, and examples
   provide draft motion assets, starter content, and reference projects.

## Editing data flow

The long-form flow begins with a source and word-timed transcript. The silence
tool derives keep/delete ranges and retimes words; the mistake tool proposes
cuts for review, then applies only the approved ranges. The resulting video,
EDL, and transcript feed story planning and composition work. The composition
is preflighted and linted, previewed, rendered, and manually checked.

Short-form planning adds a frame rate, contiguous scenes, retained-word
captions, source-time mappings, visual events, and optional footage provenance.
Its validators check consistency among plan, transcript, EDL, and local media;
they do not judge story quality or render appearance.

## Boundaries and dependencies

- The agent runtime is the orchestration interface; local scripts are
  independently invokable Node CLIs.
- HyperFrames is a pinned npm dependency, not code owned by this kit.
- FFmpeg/ffprobe and Chrome/Chromium are external tools.
- ElevenLabs Scribe is the only provider called by the included transcription
  script. Other providers described in documentation require a separately
  configured integration.
- Kie.ai workflows are optional and model-dependent; adding a key alone does
  not install a universal asset-generation client.
- The repo does not document a hosted service, daemon, or public HTTP API.

## Architectural unknowns

The dossier has not exhaustively followed all 15 skill flows, all 406 card
implementations, or the retained teaching projects. HyperFrames compatibility
for older compositions, the true provider boundary for every optional skill,
and full short-form render behavior require additional tests.

## Evidence

See the pinned [`AGENTS.md`](https://github.com/nateherkai/herk-edit-kit/blob/10511e5af86fc47756ea89803b397422e2d89284/AGENTS.md),
[`scripts/sync-codex-skills.mjs`](https://github.com/nateherkai/herk-edit-kit/blob/10511e5af86fc47756ea89803b397422e2d89284/scripts/sync-codex-skills.mjs),
[`scripts/new-video.mjs`](https://github.com/nateherkai/herk-edit-kit/blob/10511e5af86fc47756ea89803b397422e2d89284/scripts/new-video.mjs),
and [short-form validators](https://github.com/nateherkai/herk-edit-kit/tree/10511e5af86fc47756ea89803b397422e2d89284/.claude/skills/short-form-edit/scripts).

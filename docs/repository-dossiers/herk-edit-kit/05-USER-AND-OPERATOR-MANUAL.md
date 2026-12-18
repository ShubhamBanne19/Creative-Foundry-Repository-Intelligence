# Herk Edit Kit — User and Operator Manual

**Evidence snapshot:** `10511e5af86fc47756ea89803b397422e2d89284`

## Long-form editing workflow

1. Create a project and preserve the original source.
2. Probe media streams and duration; supply or create word-level timestamps.
3. Remove only long pauses with the silence tool and retain its EDL and
   retimed transcript.
4. Inspect mistake candidates in context. Record user-approved cuts; empty
   cuts are valid. Apply the approved ranges to the silence-edited video.
5. Keep each transcript aligned to the corresponding cut video.
6. Plan the story, beats, style, and composition; use the relevant local skills
   for HyperFrames, GSAP, and the style library.
7. Run preflight, HyperFrames lint, and beat validation where applicable.
   Preview and render a draft, inspect frames and transitions, and listen to
   audio joins before producing a final export.

## Short-form workflow

The `short-form-edit` skill defaults to a separately composed 1080x1920 reel.
It calls for a story/beat plan, reviewed source-time cuts, source-mapped
captions, explicit scene coverage, and a footage ledger when moving B-roll is
used. A landscape version requires its own framing and text layout.

Structural validators and hash checks do not determine whether a hook is
truthful, footage rights are sufficient, an edit is compelling, or audio is
well mixed. Watch and listen to the rendered output.

## Operator responsibilities

- Select the transcription/generation provider and authorize external uploads
  or paid work.
- Review mistake cuts and confirm that edits preserve meaning.
- Verify that source footage, music, fonts, generated assets, and brand
  materials can be used.
- Keep personal footage, credentials, transcripts, and renders in the intended
  private project area; do not turn public examples into permission to reuse
  their underlying third-party materials.
- Publish or upload only when explicitly authorized.

## Useful references

- [Workflow](https://github.com/nateherkai/herk-edit-kit/blob/10511e5af86fc47756ea89803b397422e2d89284/docs/WORKFLOW.md)
- [Short-form workflow](https://github.com/nateherkai/herk-edit-kit/blob/10511e5af86fc47756ea89803b397422e2d89284/docs/SHORT-FORM.md)
- [Verification guidance](https://github.com/nateherkai/herk-edit-kit/blob/10511e5af86fc47756ea89803b397422e2d89284/docs/VERIFICATION.md)

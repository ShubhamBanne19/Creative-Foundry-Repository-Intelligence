# Video Shotcraft — Source Code Walkthrough

**Evidence snapshot:** `94b137823f3ecc727b72b15bab47877f99f4d2b2`
**Status:** Representative paths inspected; inventory remains selective.

## Creative workflow and composition

- `SKILL.md` defines full-film modes, single-shot use, and sound-only tasks,
  then routes work to template/pipeline references.
- `references/pipeline.md` specifies a staged production workflow and evidence
  artifacts. `references/final-review.md` lists review inputs and criteria.
- `template/src/index.ts` registers the Remotion root. `template/src/Root.tsx`
  registers the `AiflPromo` composition with `ThemedFilm`.
- `template/src/aifl/Main.tsx` is the template's composition/timing source;
  `template/src/workbench.ts` imports the scene timing tables and exports the
  editable manifest.
- `assets/lib/PageCam.tsx` implements a frame-driven screenshot camera with
  interpolated position/zoom and optional 3D transforms.

## Capture and helper tools

- `assets/scripts/capture-template.mjs` navigates configured routes with
  Puppeteer, waits for fonts/page settling, and writes full-page images,
  selected element cutouts, layout boxes, and optional post-interaction/empty
  views.
- `assets/scripts/render-stills-fast.mjs` parses frame jobs/props, selects a
  Remotion browser executable, builds to a separate bundle directory, then
  renders stills using the renderer API.
- `assets/scripts/sfx-source.py` parses Freesound pages, filters license and
  duration locally, rechecks individual licenses before download, validates
  downloaded audio, and writes provenance/credit records.

## Workbench

- `workbench/src/types.ts` defines the frame-based `Project → Track → Clip`
  model and project end/duration calculations.
- `workbench/src/projectImport.ts` converts a film manifest to shots,
  transitions, captions, overlays, and packed audio tracks.
- `workbench/src/cutTransitions.ts` identifies eligible same-track visual
  cuts and computes bounded fade/wipe phases.
- `workbench/src/preview/Composition.tsx` composes clips as Remotion
  sequences, applying speed/offset remapping and layer transforms.
- `workbench/src/remotion/Root.tsx` registers the editable project, imported
  project, original composition, and card previews.
- `workbench/scripts/open.mjs` links project source/assets, generates the
  index, starts the local Vite server, and opens the Workbench.
- `workbench/vite.config.ts` provides a local export endpoint that validates
  JSON presence, stages a props file, synchronizes public assets, and launches
  the Remotion CLI.

## Other interfaces

- `jianying-export/mac_draft.py` adapts and installs drafts into the Mac
  JianYing library; `windows_draft.py` implements the Windows route but is
  documented as not device-verified.
- `publish/upload_post.py` is a Python standard-library client for an optional
  third-party posting API. Its guide requires confirmation and dry-run before
  public posting.

## Not exhaustively traced

The 124 shot recipes, 150 current gallery previews, 216 historical demo
iterations, all components, all integration scripts, and every platform
branch were not individually reviewed. File references above identify
representative evidence, not a complete implementation audit.

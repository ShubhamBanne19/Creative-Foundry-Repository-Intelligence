# Video Shotcraft — Architecture Deep Dive

**Evidence snapshot:** `94b137823f3ecc727b72b15bab47877f99f4d2b2`
**Status:** Partial source trace; no architecture approval implied.

## Production and runtime layers

1. **Agent workflow.** `SKILL.md` selects a production mode and points to
   detailed references. The pipeline separates product understanding, visual
   direction, shot mapping, storyboard, capture, implementation, sound, and
   final review.
2. **Capture and source assets.** A configurable Puppeteer script visits
   product pages and writes full-page screenshots, element cutouts, and
   layout coordinates for use as video textures. The skill requires safe,
   fictionalized or redacted data before capture where information is
   sensitive.
3. **Shot library and components.** Markdown recipes describe motion
   vocabulary; `demos/` holds tuned Remotion implementations; `assets/lib/`
   contains shared camera, card, text, and motion components.
4. **Film composition.** `template/` registers Remotion compositions and
   assembles scene components, captions, transitions, and sound cues on a
   frame-based timeline.
5. **Post-delivery editing.** The Workbench imports a manifest from the film
   project and maps its clips into editable tracks. It previews and exports
   through Remotion using its own Vite server and project-linking mechanism.
6. **Optional output routes.** Python utilities can construct JianYing drafts
   or submit videos to a third-party publishing service when explicitly
   requested and configured.

## Boundaries and contracts

- Remotion is the rendering runtime; the Workbench uses Remotion Player for
  preview and the Remotion CLI for export.
- A film's `src/workbench.ts` manifest is a data/React-component contract:
  shots, transitions, captions, overlays, audio cues, frame rate, dimensions,
  and optionally editable schemas and original composition.
- The Workbench project model stores tracks and clips in integer frames.
  Clip-level props, speed, trim offsets, transforms, and transitions are
  separate from a card's pure frame-based animation.
- JianYing export constructs a platform-specific editable draft from a
  rendered plate and extracted timeline data. Programmatic motion inside a
  shot is baked into the video; subtitles and audio can remain native tracks.
- Social publishing is a separate optional Python CLI and Upload-Post service
  integration, not part of local rendering.

## Determinism and review

The source workflow asks for frame-pure animation and seeded randomness so
individual frames can be reproduced. Aesthetic and final-review references
require visual, timing, data-safety, and audio checks. Workbench parity renders
the imported and original compositions and compares selected pixels; this
tests a specific project integration rather than all possible Workbench
projects.

## Unknowns

This pass did not establish comprehensive compatibility across operating
systems, Remotion releases, JianYing versions, all shot demos, or every
optional publishing platform. The Workbench and Remotion template are
separately packaged despite sharing the Remotion version; their complete
deployment and security models need independent verification.

## Evidence

Pinned sources include [`references/pipeline.md`](https://github.com/Vincentwei1021/video-shotcraft/blob/94b137823f3ecc727b72b15bab47877f99f4d2b2/references/pipeline.md),
[`template/src/workbench.ts`](https://github.com/Vincentwei1021/video-shotcraft/blob/94b137823f3ecc727b72b15bab47877f99f4d2b2/template/src/workbench.ts),
[`workbench/src/types.ts`](https://github.com/Vincentwei1021/video-shotcraft/blob/94b137823f3ecc727b72b15bab47877f99f4d2b2/workbench/src/types.ts),
and [`workbench/src/preview/Composition.tsx`](https://github.com/Vincentwei1021/video-shotcraft/blob/94b137823f3ecc727b72b15bab47877f99f4d2b2/workbench/src/preview/Composition.tsx).

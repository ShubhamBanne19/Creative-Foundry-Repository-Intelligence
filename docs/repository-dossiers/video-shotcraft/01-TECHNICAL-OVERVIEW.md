# Video Shotcraft — Technical Overview

**Evidence snapshot:** `94b137823f3ecc727b72b15bab47877f99f4d2b2`
**Status:** Selected source paths and offline tests inspected; independent
verification pending.

## Purpose and shape

Video Shotcraft is an agent-oriented toolkit for producing product-promotion
videos. Its source combines a production skill and shot recipes, reference
implementations, a runnable Remotion template, reusable components and capture
tools, a browser-based Motion Workbench, and optional JianYing export and
social-publishing utilities. It is not a single application with one root
runtime: the repository root, Remotion template, Workbench, Python helpers, and
optional platform tools have separate dependencies and responsibilities.

The primary path collects product-page material, plans and implements
frame-timed scenes, renders through Remotion, performs frame/audio checks, and
can hand the result to the Workbench for further editing. The agent makes
creative decisions; many quality gates are procedural, while final visual and
audio quality still require review.

## Main implementation areas

- `SKILL.md` routes template, autonomous, collaborative, sound-only, and
  single-shot tasks.
- `references/` contains production stages, shot recipes, sequence patterns,
  sound rules, final-review criteria, and integration contracts.
- `demos/` contains reference Remotion implementations; `assets/lib/` contains
  reusable components and `assets/scripts/` contains capture, SFX, and still
  rendering tools.
- `template/` is a private React/Remotion example project pinned to Remotion
  `4.0.484`.
- `workbench/` is a separate Vite/React/Remotion editing application; it imports
  a project's optional `src/workbench.ts` manifest.
- `jianying-export/` contains Python draft-generation/install helpers;
  `publish/` contains an optional Upload-Post API client.

## Runtime boundaries

The root `package.json` is a Vitest test package, not the template runtime
manifest. The template pins React 19 and Remotion 4.0.484. The Workbench has
its own dependency manifest, also pinning Remotion 4.0.484 and adding Vite,
Zustand, Zod, Three.js, and React Three Fiber. Other tools have their own
requirements: Puppeteer for capture, FFmpeg/ffprobe for media work, Python for
audio/export tools, and pyJianYingDraft for JianYing integration.

No hosted rendering service or general-purpose video API was found in the
selected source trace. The principal rendering interface is Remotion; the
Workbench provides a local browser UI and local dev-server render endpoint.

## Evidence and limits

The pinned checkout's HEAD matched the register. Twelve offline SFX-tool tests
and 22 offline social-publisher tests passed. No Node dependencies were
installed, so Vitest, TypeScript, Workbench, template, Remotion, and demo render
checks were not run here. JianYing installation and social publishing were not
attempted. The source walkthrough is selective and is not an independent
security or license audit.

## Pinned evidence

- [`SKILL.md`](https://github.com/Vincentwei1021/video-shotcraft/blob/94b137823f3ecc727b72b15bab47877f99f4d2b2/SKILL.md)
- [Root `package.json`](https://github.com/Vincentwei1021/video-shotcraft/blob/94b137823f3ecc727b72b15bab47877f99f4d2b2/package.json)
- [`template/package.json`](https://github.com/Vincentwei1021/video-shotcraft/blob/94b137823f3ecc727b72b15bab47877f99f4d2b2/template/package.json)
- [`workbench/package.json`](https://github.com/Vincentwei1021/video-shotcraft/blob/94b137823f3ecc727b72b15bab47877f99f4d2b2/workbench/package.json)

# Video Shotcraft — CLI, API, and Configuration

**Evidence snapshot:** `94b137823f3ecc727b72b15bab47877f99f4d2b2`

## Separate package interfaces

The repository root exposes Vitest scripts (`npm test`, `npm run test:watch`);
it is not the Remotion template package.

The template's `package.json` exposes:

- `npm run dev` — Remotion Studio
- `npm run render` — render `AiflPromo` to `out/promo.mp4`
- `npm run still` — generate a still for `AiflPromo`

The Workbench package has its own Vite, test, build, Remotion Studio, index
generation, parity, and `open` scripts. See its `package.json` for names and
the Workbench guide for expected paths.

## Helper CLIs

- `capture-template.mjs` is a configurable template: edit its `CONFIG` for
  base URL, routes, selectors, viewport, output paths, and interactions.
- `render-stills-fast.mjs` accepts a Remotion entry/build, composition ID,
  output directory, optional bundle directory/props/browser executable, and
  `frame:file.png` jobs.
- `sfx-source.py` provides search, get, and analyze commands; download/analyze
  require FFmpeg/ffprobe. Search filters supported CC0 or CC BY audio.
- `workbench/scripts/open.mjs <project>` links a film project, optionally
  synchronizes public assets, indexes cards, starts Vite, and opens the local
  editor.
- `python jianying-export/smoke_test.py` is a device-facing JianYing test and
  can install/uninstall a local smoke-test draft; it was not run here.
- `publish/upload_post.py` supports dry-run, publication, status lookup, and
  scheduling. It uses Upload-Post only when configured.

## Data contracts

The film's optional `src/workbench.ts` exports a `WORKBENCH` manifest using
absolute frames. It groups shots, transitions, captions, overlays, SFX, and
BGM; unit schemas make selected content/style props editable. The Workbench
JSON model stores project dimensions/fps, tracks, and clips in timeline frames.

These are repository-local integration contracts, not claimed as versioned
public APIs. The root test package, film template, Workbench, capture script,
and Python tools do not share one universal configuration file.

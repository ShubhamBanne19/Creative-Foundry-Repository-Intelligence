# Video Shotcraft — Evidence and Source Coverage

**Pinned source:** [`Vincentwei1021/video-shotcraft`](https://github.com/Vincentwei1021/video-shotcraft/tree/94b137823f3ecc727b72b15bab47877f99f4d2b2)
**Commit:** `94b137823f3ecc727b72b15bab47877f99f4d2b2`
**Dossier status:** 15/15 draft documents; selected source trace; independent
verification not started.

## Inspected evidence

| Area | Pinned evidence | Coverage |
|---|---|---|
| Identity and entry point | `README.md`, `SKILL.md` | Project modes, outputs, requirements, integration map |
| Production workflow | `references/pipeline.md`, `references/final-review.md`, `references/aesthetic-rules.md` | Representative stages and QA criteria |
| Template | `template/package.json`, `template/src/index.ts`, `Root.tsx`, `ThemedFilm.tsx`, `workbench.ts`, `PageCam.tsx` | Runtime boundary, composition registration, frame/manifest path |
| Capture/audio helpers | `capture-template.mjs`, `render-stills-fast.mjs`, `sfx-source.py` | Capture, still rendering, license-aware SFX source workflow |
| Workbench | Package, README, `types.ts`, `store.ts`, import, preview, transitions, Vite, open/parity scripts | Representative local editor model and export path |
| Other integrations | JianYing guide/macOS/Windows helper and smoke test; publisher guide/client | Documented optional outputs; not run |
| Tests | SFX and publisher Python unit tests | 34 offline tests executed |
| CI/provenance | `pr-checks.yml`, root `LICENSE`, audio and shot attribution | Declared checks and selected asset boundaries |

## Checks run

- Source checkout HEAD matched the audit register.
- Freesound offline tests: 12 passed.
- Social publishing offline tests: 22 passed using mocked network responses.
- No media capture, upload, social post, or JianYing app operation occurred.

## Limitations

- Root Vitest tests require the missing Vitest dependency.
- Workbench, template, strict TypeScript, and demo render jobs were not run;
  root/template/Workbench `node_modules` directories were absent.
- No real render, output parity check, visual/audio review, or cross-platform
  application test was performed.
- Review of recipes, demos, themes, optional services, dependencies, and
  assets was selective, not exhaustive.
- No independent verification has occurred; author checks do not close the
  project audit gate.

## Open questions

- Which current count is authoritative for shot cards, demos, and categories
  across docs and generated gallery data?
- Does the pinned CI matrix pass end-to-end from a clean checkout on all
  intended host environments?
- What compatibility guarantees apply to individual demo cards and the
  third-party JianYing draft format?
- Which asset-level rights apply to any selected card, font, screenshot,
  BGM/SFX, or example media?

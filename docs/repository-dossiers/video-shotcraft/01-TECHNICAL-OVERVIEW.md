# Video Shotcraft — Technical Overview

**Evidence snapshot:** `94b137823f3ecc727b72b15bab47877f99f4d2b2`
**Status:** Partial source/documentation trace; renderer/workbench internals not traced.

## Purpose and shape

Video Shotcraft provides agent instructions, motion-shot recipes, capture
helpers, and a product-promo template. Its documented production path uses
real page captures and a Remotion composition; a separate Motion Workbench
supports continued editing. The skill defines template, autonomous creative,
collaborative creative, and single-shot use cases.

## Template implementation boundary

The inspected `template/package.json` is a private React/Remotion project:
`remotion` and `@remotion/cli` are pinned to `4.0.484`; scripts launch the
Remotion Studio, render the `AiflPromo` composition, or generate a still. The
template guide documents a frame-timed sequence of scenes, overlays, captions,
and sound effects, plus a workbench schema that imports shared defaults.

The checkout's root `package.json` is a Vitest test package rather than the
template's application manifest. Template, workbench, tests, and helper scripts
must be treated as distinct subprojects until their dependency graph is
verified.

## Automation and reuse

The agent skill and documented Remotion commands provide automation entry
points. Shot cards and the template are candidate reusable assets, not a
general-purpose renderer. Keep media capture, composition, workbench editing,
and JianYing export as separate capabilities until their source-level contracts
and license/provenance are checked.

## Evidence references

- `SKILL.md` — agent workflow modes and decision rules.
- `template/package.json` — Remotion/React runtime manifest.
- `template/TEMPLATE.md` — composition structure and replacement workflow.
- Root `package.json` — Vitest test harness manifest.
- `workbench/`, `assets/`, `references/`, `jianying-export/` — further
  implementation and provenance areas to trace.

Use the corresponding commit-pinned files in
[Vincentwei1021/video-shotcraft](https://github.com/Vincentwei1021/video-shotcraft/tree/94b137823f3ecc727b72b15bab47877f99f4d2b2).

## Not yet established

- Page capture implementation, browser permissions, and sensitive-data
  handling.
- Workbench edit model, serialization, and render parity.
- JianYing export limits and validation coverage.
- Asset-level licenses/attributions and conditions for reuse.

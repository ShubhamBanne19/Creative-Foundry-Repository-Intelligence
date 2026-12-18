# Video Shotcraft — Developer and Extension Guide

**Evidence snapshot:** `94b137823f3ecc727b72b15bab47877f99f4d2b2`

## Add or adapt a shot

The shot-card process is documentation-led: select the exact card and style
from the gallery index, read its recipe, then inspect the named demo
implementation before adapting it. Demo components export a React component
and duration constant for Remotion registration. Shared fixtures and required
textures must be copied with the component, and their import paths adjusted.
Some demos need `@remotion/motion-blur`; the documented CI installs it at the
template's Remotion version.

The skill requires deterministic frame behavior and advises exposing
context-level props while keeping motion timing parameters fixed unless there
is a reason to change the tuned recipe.

## Add a film or expose it to Workbench

The template is a complete example project. Its optional
`src/workbench.ts` exports a manifest whose frame values and components map
directly to the composition. Include a unit schema to make selected props
editable. The Workbench guide requires the manifest to share timing data with
the film rather than maintaining a second hand-copied timeline.

## Extend the Workbench

`workbench/src/` contains the data model, store, cards, preview, timeline,
panels, and Remotion bridge. `workbench/scripts/gen-index.mjs` generates
indexes from the demo/gallery sources. `npm run build` type-checks and bundles;
the package also exposes regression commands for themes, cut transitions,
platform handling, and legacy data.

## Extend tools and keep evidence

The SFX utility includes offline tests and records source/license/hash data.
The still renderer includes CLI/helper tests. CI scripts validate compiled
demos and first-frame rendering. Changes to sound, visual recipes, integration
schemas, or platform exports should include representative tests and update
their related operating/provenance documentation.

## Compatibility cautions

The template and Workbench pin Remotion 4.0.484 independently. Shot demos
may import dependencies beyond the template baseline. JianYing and OS-specific
install behavior have their own compatibility limits; do not infer support
from a successful TypeScript compile.

# Video Shotcraft

- **Upstream:** [Vincentwei1021/video-shotcraft](https://github.com/Vincentwei1021/video-shotcraft)
- **Audited snapshot:** `94b137823f3ecc727b72b15bab47877f99f4d2b2`
- **Current status:** 15/15 dossier drafts prepared; selected source coverage;
  independent verification not started.

## Initial technical profile

The agent skill defines multiple promotional-video modes and points to a
Remotion template, shot recipes, capture tools, audio assets, and a Motion
Workbench. The inspected `template/package.json` declares a React/Remotion
application with `remotion` and `@remotion/cli` pinned to `4.0.484`; its scripts
run the Remotion Studio, render a named composition, or create a still. The
template guide documents a frame-based, multi-scene composition and a separate
workbench schema.

The root `package.json` inspected in this snapshot is a Vitest test package
(`video-shotcraft-tests`), not the Remotion template's runtime manifest. Runtime
requirements should therefore be documented from the template/workbench
manifests rather than inferred from the root test package.

**Evidence checked:** pinned skill/workflow, Remotion template, capture and
audio helpers, Workbench model/import/preview/export paths, optional JianYing
and publisher integrations, CI, and selected tests/licensing notes. The trace
is partial; many cards, demos, and platform branches remain unreviewed.

Compatibility with other rendering engines or editors should not be inferred
from the README or template manifest alone.

## Dossier chapters

1. [Technical overview](01-TECHNICAL-OVERVIEW.md)
2. [Architecture deep dive](02-ARCHITECTURE-DEEP-DIVE.md)
3. [Source-code walkthrough](03-SOURCE-CODE-WALKTHROUGH.md)
4. [Installation and setup](04-INSTALLATION-AND-SETUP.md)
5. [User and operator manual](05-USER-AND-OPERATOR-MANUAL.md)
6. [CLI, API, and configuration](06-CLI-API-AND-CONFIGURATION.md)
7. [Video processing and rendering](07-VIDEO-PROCESSING-AND-RENDERING.md)
8. [Testing and quality assurance](08-TESTING-AND-QUALITY-ASSURANCE.md)
9. [Security, performance, and troubleshooting](09-SECURITY-PERFORMANCE-AND-TROUBLESHOOTING.md)
10. [Developer and extension guide](10-DEVELOPER-EXTENSION-GUIDE.md)
11. [Claude operations](11-CLAUDE-OPERATIONS.md)
12. [Licensing and provenance](12-LICENSING-AND-PROVENANCE.md)
13. [Evidence-grounded follow-up questions](13-IMPROVEMENT-ROADMAP.md)
14. [Evidence and source coverage](14-EVIDENCE-AND-SOURCE-COVERAGE.md)

## Remaining source-audit questions

- Which current count is authoritative for shot cards, demos, and categories
  across docs and generated gallery data?
- Does the pinned CI matrix pass end-to-end from a clean checkout on all
  intended host environments?
- What compatibility guarantees apply to individual demo cards and the
  third-party JianYing draft format?
- Which asset-level rights apply to any selected card, font, screenshot,
  BGM/SFX, or example media?

See the [technical overview](01-TECHNICAL-OVERVIEW.md) for the selected
implementation trace. This is not an approved architecture decision.

See the [source register](../../AUDIT-REGISTER.md),
[audit scope](../../AUDIT-SCOPE.md), and
[audit state](../../AUDIT-STATE.md).

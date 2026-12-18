# Video Shotcraft

- **Upstream:** [Vincentwei1021/video-shotcraft](https://github.com/Vincentwei1021/video-shotcraft)
- **Audited snapshot:** `94b137823f3ecc727b72b15bab47877f99f4d2b2`
- **Current status:** skill, template manifest, and top-level layout inspected;
  source-level audit in progress.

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

**Evidence checked:** upstream `SKILL.md`, `template/package.json`,
`template/TEMPLATE.md`, and root `package.json` at the pinned revision. The
render and workbench implementations still need source-level tracing.

Compatibility with other rendering engines or editors should not be inferred
from the README or template manifest alone.

## Questions for the source audit

- How are page captures, shot recipes, and Remotion compositions represented?
- Which stages are deterministic and which rely on agent/model decisions?
- What does frame QA measure, and what tests support the claims?
- What formats and limits apply to JianYing export and the Motion Workbench?

See the [technical overview](01-TECHNICAL-OVERVIEW.md) for the initial
implementation trace. This is not an approved architecture decision.

See the [source register](../../AUDIT-REGISTER.md),
[audit scope](../../AUDIT-SCOPE.md), and
[audit state](../../AUDIT-STATE.md).

# Auto-Editor

- **Upstream:** [WyattBlue/auto-editor](https://github.com/WyattBlue/auto-editor)
- **Audited snapshot:** `e73eda6614e1e3883a197fd5d8bdc131f439f5f7`
- **Current status:** README and top-level layout inspected; source-level audit
  not started.

## Initial technical profile

The project is a Nim CLI (`ae.nimble` requires Nim `>=2.2.2`). The inspected
source separates command parsing (`src/main.nim`), edit orchestration
(`src/conductor.nim`), and timeline data (`src/timeline.nim`). Its timeline
types represent video, audio, subtitle tracks, clips, effects, captions,
markers, and transitions. The conductor includes import/export dispatch for
formats such as FCPXML, EDL, Kdenlive, Shotcut, and OpenTimelineIO.

Build metadata also declares configurable FFmpeg-related components and
several native/cross-compilation tasks. The README documents audio- and
motion-based analysis, labels/actions, and editor exports; actual analysis
algorithms, media edge cases, and export fidelity still need targeted tracing
and test verification.

**Evidence checked:** upstream `ae.nimble`, `src/main.nim`,
`src/conductor.nim`, and `src/timeline.nim` at the pinned revision. This is a
partial trace, not a full media-format or test audit.

## Questions for the source audit

- How are media probed, analyzed, and transformed into timeline edits?
- What are the CLI and internal extension boundaries?
- Which formats and editors are covered by implementation and tests?
- Could any analysis or export functionality be reused independently?

See the [technical overview](01-TECHNICAL-OVERVIEW.md) for the initial
implementation trace. This is not an approved architecture decision.

See the [source register](../../AUDIT-REGISTER.md),
[audit scope](../../AUDIT-SCOPE.md), and
[audit state](../../AUDIT-STATE.md).

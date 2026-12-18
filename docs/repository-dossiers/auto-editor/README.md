# Auto-Editor

- **Upstream:** [WyattBlue/auto-editor](https://github.com/WyattBlue/auto-editor)
- **Audited snapshot:** `e73eda6614e1e3883a197fd5d8bdc131f439f5f7`
- **Current status:** 15/15 dossier documents drafted at the pinned revision;
  source coverage is partial, tests/build were not run, and independent
  verification is pending.

## Initial technical profile

The project is a Nim CLI (`ae.nimble` requires Nim `>=2.2.2`). The inspected
source separates command parsing (`src/main.nim`), edit orchestration
(`src/conductor.nim`), and timeline data (`src/timeline.nim`). Its timeline
types represent video, audio, subtitle tracks, clips, effects, captions,
markers, and transitions. The conductor includes import/export dispatch for
formats such as FCPXML, EDL, Kdenlive, Shotcut, and OpenTimelineIO.

Build metadata also declares configurable FFmpeg-related components and
several native/cross-compilation tasks. Representative audio/motion analysis
and timeline/render paths have been traced. Full algorithm coverage, media
edge cases, and export fidelity still need targeted verification.

**Evidence checked:** upstream build metadata, CLI, edit-expression and
analysis paths, timeline/conductor/render code, import/export modules,
documentation, skills, and CI configuration at the pinned revision. This is a
partial trace, not a full media-format or test audit. See
[evidence and source coverage](14-EVIDENCE-AND-SOURCE-COVERAGE.md).

## Questions for the source audit

- How are media probed, analyzed, and transformed into timeline edits?
- What are the CLI and internal extension boundaries?
- Which formats and editors are covered by implementation and tests?
- Could any analysis or export functionality be reused independently?

## Dossier chapters

1. [Technical overview](01-TECHNICAL-OVERVIEW.md)
2. [Architecture deep dive](02-ARCHITECTURE-DEEP-DIVE.md)
3. [Source code walkthrough](03-SOURCE-CODE-WALKTHROUGH.md)
4. [Installation and setup](04-INSTALLATION-AND-SETUP.md)
5. [User and operator manual](05-USER-AND-OPERATOR-MANUAL.md)
6. [CLI, API, and configuration](06-CLI-API-AND-CONFIGURATION.md)
7. [Video processing and rendering](07-VIDEO-PROCESSING-AND-RENDERING.md)
8. [Testing and quality assurance](08-TESTING-AND-QUALITY-ASSURANCE.md)
9. [Security, performance, and troubleshooting](09-SECURITY-PERFORMANCE-AND-TROUBLESHOOTING.md)
10. [Developer and extension guide](10-DEVELOPER-EXTENSION-GUIDE.md)
11. [Claude operations](11-CLAUDE-OPERATIONS.md)
12. [Licensing and provenance](12-LICENSING-AND-PROVENANCE.md)
13. [Improvement roadmap](13-IMPROVEMENT-ROADMAP.md)
14. [Evidence and source coverage](14-EVIDENCE-AND-SOURCE-COVERAGE.md)

This dossier is research, not an approved architecture or reuse decision.

See the [source register](../../AUDIT-REGISTER.md),
[audit scope](../../AUDIT-SCOPE.md), and
[audit state](../../AUDIT-STATE.md).

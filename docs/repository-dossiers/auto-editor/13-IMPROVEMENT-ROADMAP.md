# Auto-Editor — Improvement Roadmap

**Evidence snapshot:** `e73eda6614e1e3883a197fd5d8bdc131f439f5f7`
**Status:** Research follow-up only; not an upstream plan or architecture recommendation.

This chapter records evidence gaps to close before a reuse or compatibility
decision. It does not propose changes to the upstream repository.

## Priority 1 — Reproduce the build and tests

1. Obtain the exact Nim/Nimble version and supported native toolchain.
2. Reproduce the pinned build with its FFmpeg feature flags and record
   dependency revisions/checksums.
3. Identify the exact `WyattBlue/auto-editor-tests` commit used by CI, inspect
   its coverage, and execute tests on at least Windows and Linux.
4. Record CI status and artifact provenance at the target SHA.

## Priority 2 — Verify algorithm and output behavior

- Trace audio/motion/black/subtitle analyses and test edge conditions,
  multi-stream inputs, VFR, channel layouts, and differing timebases.
- Compare render output against a reference for cuts, speed ramps, overlays,
  transitions, captions, and multi-track audio.
- Round-trip representative layered timelines through each prospective editor
  import/export format and document dropped properties.
- Measure partial-lossless and full re-encode paths separately on target
  hardware.

## Priority 3 — Close operational and rights questions

- Inspect the binary's FFmpeg build manifest and component license notices.
- Confirm license-key feature terms and the intended internal-use path.
- Assess model/URL-input provenance, cache behavior, output cleanup, and
  resource ceilings.
- Establish whether a supported library API exists or whether subprocess
  integration is the only stable boundary.

## Exit criteria

Do not use the CLI, timeline formats, or native modules as an approved
architecture component until the build/test evidence, format round-trips,
operational limits, and licensing have been independently reviewed.

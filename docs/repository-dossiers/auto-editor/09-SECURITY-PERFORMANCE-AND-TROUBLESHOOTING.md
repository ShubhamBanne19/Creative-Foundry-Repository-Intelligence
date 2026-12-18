# Auto-Editor — Security, Performance, and Troubleshooting

**Evidence snapshot:** `e73eda6614e1e3883a197fd5d8bdc131f439f5f7`
**Status:** Selected trust, cache, build, and licensing boundaries inspected; no security audit or benchmark performed.

## Security and trust boundaries

- **Media parsing:** the application decodes user-supplied media through
  FFmpeg libraries. Treat untrusted media as parser input and keep the
  executable and FFmpeg components patched.
- **URL inputs:** URL downloading requires optional `yt-dlp`; downloads can
  consume bandwidth, disk, and time. Only process URLs the operator is
  authorized to access.
- **Output paths:** `editMedia` checks whether the resolved output would
  overwrite an input, but review all input/output paths and generated sidecars
  before running batch automation.
- **Analysis cache:** stored under a versioned temp-directory path. Cache
  entries include source path, modification time, size, timebase and analysis
  arguments; avoid sharing a user temp directory across trust boundaries.
- **Licensing:** `-k/--license-key` and `AE_PRIVATE_LK` carry license material.
  Treat keys as secrets and avoid placing them in shell history or CI logs.
- **Build dependencies:** `nimble makeff` downloads and compiles third-party
  components. Review sources, checksums, and each component's license before
  using or redistributing built binaries.
- **Online/app products:** README distinguishes this source repository from
  separate app assets/terms; do not assume the source license covers them.

This is a boundary inventory, not a vulnerability assessment.

## Performance and resource behavior

- Audio analysis works at a selected timebase and includes SIMD paths on
  supported CPU targets.
- Motion analysis decodes frames and computes differences on reduced image
  data; video decode cost can dominate.
- Rendering may use partial-lossless packets when eligible, otherwise it
  decodes/transforms/encodes frames.
- Multi-source rendering, resolution, codec, effects, transitions, audio
  mixing, and enabled FFmpeg components all affect CPU, memory, and disk usage.
- The analysis cache can reduce repeated work, but it is capped by a file
  count, not a documented disk-size budget.

No performance claims for the target workstation were measured.

## Troubleshooting approach

1. Capture `auto-editor --version`, `auto-editor info <file>`, OS, binary build,
   and codec/decoder availability.
2. Use `--preview` to inspect the proposed active/inactive edit before render.
3. Check `--edit`, channel/stream selection, timebase, margins, and smoothing
   when cuts are unexpected.
4. Inspect the cache with `auto-editor cache`; clear it only when needed and
   understand it is analysis data.
5. If export fails, check whether the target format supports every timeline
   feature; use warnings as evidence and test the project in its target editor.
6. If a render is slow or large, inspect codec, resolution, CRF/bitrate,
   effects, partial-lossless eligibility, and FFmpeg build features.
7. For source builds, verify Nim version, native toolchain, FFmpeg dependencies,
   and enabled build flags before diagnosing application code.

## Open questions

- Full FFmpeg security/configuration defaults and update process for official
  binaries.
- Cache behavior under concurrent processes and same-path metadata collisions.
- Cleanup and disk quotas for interrupted renders and downloaded media.
- License-key storage and distribution policy for an internal integration.
- Measured performance across target codecs, hardware, and complex timelines.

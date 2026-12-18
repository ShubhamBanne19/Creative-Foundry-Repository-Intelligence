# Video Shotcraft — Security, Performance, and Troubleshooting

**Evidence snapshot:** `94b137823f3ecc727b72b15bab47877f99f4d2b2`
**Status:** Operational boundaries recorded; not a security audit.

## Data and external-service boundaries

- Page capture visits the configured product URL and saves screenshots and
  element crops locally. The skill requires replacing, redacting, or freezing
  sensitive customer/personal/internal/live data before capture. The default
  example points at localhost, but the configurable capture script can target
  other hosts; operators must verify access and data handling before running
  it.
- The Freesound client sends HTTP requests to Freesound and its audio CDN.
  Before saving a preview, it re-reads the sound page, validates supported
  license URLs, checks the response host/type, decodes the audio, and records
  a hash and attribution data.
- The social-publishing client uploads video and metadata to Upload-Post.
  The guide requires explicit authorization, confirmed copy/platforms, a
  dry-run, and status polling rather than resubmitting an ambiguous request.
- JianYing's Mac draft module records that platform metadata can contain
  device identifiers. Its documentation warns not to distribute the
  self-contained draft directory directly.
- The Workbench stores project edits in browser localStorage and runs a local
  dev server. Treat project JSON, local media, and browser profiles as user
  data; the cited sources do not describe an authenticated multi-user service.

## Performance constraints

- Remotion rendering depends on browser/runtime availability, resolution,
  scene complexity, and worker count. Linux notes call out concurrency and
  headless-shell constraints.
- `render-stills-fast.mjs` reuses a browser for multiple stills to avoid
  repeated browser startups. Its bundle-refresh implementation is separate
  from normal Remotion render commands.
- The demo smoke check renders first frames only; it is not a full-duration
  performance or visual-quality benchmark.
- Freesound audio analysis decodes to 48 kHz float PCM and processes 10 ms
  windows. These levels are described as measurements, not loudness standards
  or subjective listening.

No comprehensive abuse, network-exposure, dependency, or data-retention
assessment was carried out for this dossier.

## Troubleshooting surfaced by project docs

- For render failures, check Remotion's installed browser, use the local
  `chrome-headless-shell` option where needed, and lower concurrency on
  constrained machines.
- If Workbench assets fail to appear, relink the project and rerun its
  generated index; copied Windows public assets do not track later source
  changes automatically.
- Workbench parity requires a project manifest, Remotion dependencies, and
  Python with Pillow. An unavailable comparison is not a passing comparison.
- Freesound download/analysis requires FFmpeg/ffprobe. Search markup or
  license ambiguity causes an explicit error; the documented fallback is
  manual review, not bypassing license checks.
- Windows JianYing behavior is documented as unverified on an actual Windows
  device; run its smoke-test procedure before relying on export.

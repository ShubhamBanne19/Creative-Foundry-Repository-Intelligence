# Video Shotcraft — Testing and Quality Assurance

**Evidence snapshot:** `94b137823f3ecc727b72b15bab47877f99f4d2b2`

## Test layers

- Root Vitest tests cover pure helpers and the fast still-render CLI.
- Freesound offline tests cover parsing, license policy, provenance, downloads,
  failure behavior, and audio analysis.
- Workbench scripts exercise platform/public-asset handling, themes,
  transitions, and legacy compatibility; TypeScript and Vite builds provide
  separate compile/bundle checks.
- The demo smoke script registers eligible demos and renders their first
  frames. A separate gallery workflow checks generated assets and preview
  references.
- Film QA references call for shot stills, full renders, frame inspection,
  audio checks, and independent final review.
- JianYing has an application-level smoke test; the publisher has offline
  mocked tests for request/status handling.

## CI

`.github/workflows/pr-checks.yml` runs:

- Freesound offline tests on Python 3.11.
- Root Vitest tests on Node 22.
- Gallery consistency and preview-asset checks.
- Strict compilation of selected demos/components against the template
  dependency set.
- Workbench TypeScript/Vite builds, theme/transition/platform/legacy tests,
  template compilation, and demo smoke rendering.

This pull-request workflow does not itself execute a real JianYing app import
or publish a video to social media.

## Checks run for this dossier

- `python -m unittest discover -s assets/scripts -p test_sfx_source.py -v`:
  12/12 passed, including the FFmpeg-backed analysis test.
- `python -m unittest publish/test_upload_post.py -v`: 22/22 passed using
  mocked requests; no network submission occurred.
- Root Vitest, Workbench build/tests, template typecheck/render, and demo
  smoke render: not run. The root, template, and Workbench dependency
  directories were absent, and no dependencies were installed.
- JianYing smoke test, live capture, and real video review: not run.

These are author-run focused checks, not independent dossier verification.

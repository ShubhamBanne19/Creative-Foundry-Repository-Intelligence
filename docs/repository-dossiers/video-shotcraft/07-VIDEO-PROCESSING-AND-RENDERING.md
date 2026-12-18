# Video Shotcraft — Video Processing and Rendering

**Evidence snapshot:** `94b137823f3ecc727b72b15bab47877f99f4d2b2`

## Page capture and frame composition

The capture helper visits configured routes using Puppeteer, waits for fonts
and settling delays, then writes a 2× full-page screenshot, selected element
cutouts, layout-coordinate JSON, and optional interaction/empty-state
captures. This is a material-preparation tool; it does not itself produce
video. The skill says to use fictionalized, redacted, or frozen data where
necessary before capture.

The Remotion template composes frame-timed scenes and overlays. `PageCam`
interpolates camera center and zoom over a screenshot texture and can apply
3D rotations and a depth-of-field approximation. The shot library includes
DOM/SVG/page-based motion and some video-footage card use cases. A bundled
still renderer reuses a headless browser for multiple frame outputs.

## Sound and beat alignment

The pipeline separates SFX sourcing, beat analysis, timing, and mix. The
Freesound helper records metadata, license URL, hashes, and audio measurements
for MP3 previews. Its measurements include peak, RMS, and activity windows;
the reference explicitly says these are not LUFS/true-peak values or a
substitute for listening.

## Workbench rendering and editability

The Workbench imports a manifest into a multi-track project, renders each clip
through Remotion, supports frame-based trims/speed/layer changes, and can
export a new MP4. Selected project manifests allow a parity command to compare
rendered frames of the original and imported timeline. This assertion is
project- and sample-frame-specific, not proof of universal edit parity.

## JianYing output

The export guide distinguishes baked per-shot motion from native editable
captions and audio tracks. The Mac module is documented as tested with
JianYing Pro 11.2; the Windows module is documented as unverified on a Windows
device. The Smoke test creates and installs a local draft and asks the user to
inspect it in the application.

## Limits

No composition render, real-product capture, audio audition, Workbench parity
render, or JianYing import was performed for this dossier. CI's first-frame
demo smoke test only establishes that selected components render a nonempty
first frame; it does not validate whole-scene quality.

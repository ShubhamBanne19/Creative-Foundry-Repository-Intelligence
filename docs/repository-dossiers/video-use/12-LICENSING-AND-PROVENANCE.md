# Video Use — Licensing and Provenance

**Evidence snapshot:** `43cfc566833548093455c9d4a46bd69913b7e552`
**Status:** Root MIT license inspected; dependency, bundled-skill, and asset rights not exhaustively audited.

## Main project license

The root `LICENSE` is the MIT License and identifies Browser Use copyright
2026. Preserve the copyright and permission notice when redistributing
substantial portions of the project.

This root license does not establish the terms of every external service,
dependency, sample asset, generated animation, font, or user-provided media
file.

## Dependencies and bundled content

`pyproject.toml` declares requests, librosa, matplotlib, Pillow, and NumPy,
with Manim as an optional extra. The repository vendors
`skills/manim-video/` with its own references and setup script. This review did
not exhaustively inspect each dependency license or establish whether all
third-party assets/fonts referenced by the skill are redistributable.

The repository also contains a static banner and timeline illustration.
Their provenance and license metadata were not separately verified in this
pass. Check those files before copying them into another project.

## Media and service provenance

- User footage, music, sound effects, fonts, animation templates, and rendered
  outputs require their own rights/provenance records.
- ElevenLabs Scribe is an external service dependency. Its service terms,
  account plan, retention, and processing rights are separate from the
  repository's MIT code license.
- Optional HyperFrames, Remotion, Manim, yt-dlp, FFmpeg, and their plugins or
  assets have separate licenses and distribution requirements.

Do not treat “100% open source” in the README or the root MIT license as
blanket clearance for source media, generated assets, external services, or
third-party runtime components.

## Preliminary disposition

Classify the Python helper/skill source as **REFERENCE ONLY pending
component-level review** for architecture research. This is not a rejection
or an adoption approval. No source code or media assets were copied into
Creative Foundry.

## Evidence references

- `LICENSE` — root project license.
- `pyproject.toml` — declared Python dependencies and optional Manim extra.
- `skills/manim-video/` — vendored skill and references.
- `static/` — banner and timeline illustration requiring separate provenance
  confirmation before reuse.
- Current lockfiles and complete third-party notices were not present or
  exhaustively audited at the pinned revision.

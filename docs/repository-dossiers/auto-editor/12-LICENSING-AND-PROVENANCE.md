# Auto-Editor — Licensing and Provenance

**Evidence snapshot:** `e73eda6614e1e3883a197fd5d8bdc131f439f5f7`
**Status:** Root Unlicense and selected build/license controls inspected; component-level review remains necessary.

## Root source license

The root `LICENSE` is the Unlicense, dedicating the covered software to the
public domain to the extent recognized by law and permitting broad use,
modification, and distribution. `ae.nimble` also declares `Unlicense`.

The README separately warns that binary release artifacts may be under
different open-source licenses and that the online/application products have
their own proprietary assets. Do not infer the terms of binaries, services, or
third-party components solely from the root source license.

## Build dependencies and bundled components

`ae.nimble` downloads/builds a configured FFmpeg distribution and native
dependencies such as codec, subtitle, and transcription components. The build
script pins source URLs and SHA-256 values for multiple packages. Their
individual licenses and codec patent implications require a component-specific
review before redistribution or commercial use. Feature flags change the
compiled component set.

This dossier has not exhaustively audited every dependency's license,
attribution, patent position, or binary distribution notice.

## Product licensing boundary

`src/license.nim` defines free resolution and multi-source limits and validates
signed license keys for gated features. `src/conductor.nim` and rendering code
invoke these checks for certain multi-source exports and render dimensions.
The source remains Unlicense, but the availability of certain product
capabilities is separately controlled by the key system. Review the current
terms for any actual use; this dossier does not interpret a purchase
agreement.

## Media, models, and generated outputs

User media, downloaded URLs, transcription models, fonts, plugins, and
rendered outputs carry separate provenance and rights considerations. Whisper/
Parakeet model licenses and training/data terms are not established by the
Auto-Editor root license. Verify sources for every asset or model used.

## Preliminary disposition

Classify the codebase as **REFERENCE ONLY pending component/build/license
review** for architecture research. This is neither a rejection nor approval
to reuse the full binary/dependency stack. No upstream code or assets were
copied into Creative Foundry.

## Evidence references

- Root `LICENSE`, `ae.nimble`, `README.md`.
- `src/license.nim` — license-key validation and size limits.
- `src/conductor.nim`, `src/render/format.nim` — feature gate call sites.
- Third-party source licenses and binary release notices must be checked
  independently for the exact build configuration.

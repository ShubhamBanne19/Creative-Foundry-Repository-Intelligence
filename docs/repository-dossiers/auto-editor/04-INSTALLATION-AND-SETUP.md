# Auto-Editor — Installation and Setup

**Evidence snapshot:** `e73eda6614e1e3883a197fd5d8bdc131f439f5f7`
**Status:** Pinned source installation documentation reviewed; local build not attempted.

## Installation options documented upstream

The upstream installation guide recommends downloading an official binary for
Windows, macOS, or Linux, placing it on `PATH`, and checking `auto-editor
--help`. It also documents Homebrew and the Arch User Repository. The docs say
the CLI is no longer published on PyPI and caution that distro `apt` packages
may be old.

## Building from source

The Unix-like instructions list Nim, Nimble, CMake, Meson, and Ninja, then use:

```bash
nimble makeff
nimble make
```

`makeff` builds the configured FFmpeg dependencies before `make` compiles the
static application. `nimble brewmake` is the documented alternative for
dynamically linked builds, requiring FFmpeg libraries to be installed.

For Windows, the docs require WSL and document the `makeffwin`/`makewin` tasks;
Windows ARM has separate tasks. Cross-build configuration includes toolchain-
specific constraints. Follow the pinned instructions rather than assuming
native Windows compilation is supported by this workflow.

## Optional dependencies and features

- `yt-dlp` enables URL inputs.
- Whisper/Parakeet transcription components are conditionally built through
  FFmpeg/native dependency configuration.
- `ENABLE_*`/`DISABLE_*` environment flags in `ae.nimble` and `config.nims`
  can alter codecs, Whisper, libass, VPL, and related features.
- WebAssembly targets use separate Emscripten/WABT and FFmpeg tasks.
- Optional platform microphone capture uses platform-specific APIs.

An official binary's available components may differ from a custom build.
Check `auto-editor info` and its codec/decoder options on the installed binary
instead of extrapolating from source configuration.

## Source-tree and test setup

`nimble test` is declared in `ae.nimble` as `nim c -r tests/unit`. The pinned
source checkout inspected here does not contain a `tests/` tree. CI checks out
`WyattBlue/auto-editor-tests` separately using a repository secret before
running tests, and CI also runs a Python end-to-end harness against a licensed
binary.

## Environment limitation observed

The available Windows environment did not have `nim` or `nimble` on `PATH`.
No build, installation, dependency download, or source test was attempted.
Build/test status is therefore **not run**, not a pass/fail result.

## Evidence references

- `docs/src/installing.md` — official binary, package-manager, source, and
  Windows/WSL instructions.
- `ae.nimble` — required Nim version and build/test tasks.
- `config.nims` — build feature flags and linkage.
- `.github/workflows/smoke.yml` — CI build matrix and external test checkout.
- `docs/src/docs/supported-media.md` — documented media limits and caveats.

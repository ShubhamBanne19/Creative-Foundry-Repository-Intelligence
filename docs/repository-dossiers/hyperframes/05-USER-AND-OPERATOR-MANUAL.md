# HyperFrames — User and Operator Manual

**Evidence snapshot:** `c2c28794160d0334d085ead940a123a3c7a7db35`
**Status:** Documentation-derived operating guide; application behavior not executed.

## Local project loop

1. Create a composition project with `npx hyperframes init <name>`, or work in
   an existing project directory.
2. Start the preview with `npx hyperframes preview`. The CLI starts Studio and
   its local API/file-serving path.
3. Validate authored markup with `npx hyperframes lint`; use `npx hyperframes
   check` for the broader documented checks.
4. Capture review frames with `npx hyperframes snapshot --at ...` where needed.
5. Render with `npx hyperframes render --output <file>`.
6. Review video and audio output, and preserve the source project and render
   configuration.

The command list is documented in `docs/developers/cli.mdx`. Exact syntax
varies by installed version, so inspect `npx hyperframes <command> --help`.

## Composition model

HyperFrames compositions are HTML/CSS/JavaScript projects driven by the
HyperFrames browser runtime. The core package exposes composition/timeline
types, parsers, HTML generation, a compiler, variables, and runtime helpers.
External libraries such as GSAP, Lottie, Three.js, and CSS animations can
participate when the composition exposes the seek protocol and any required
browser features.

The core documentation warns that code-bearing inputs—raw animation JavaScript,
CSS, or generated script blocks—must be authored or trusted. Attribute encoding
is not a sandbox.

## Preview and edit

Studio supports preview, timeline editing, source editing, and property
inspection. The documented connection is: Studio loads a composition in an
iframe; player controls talk to the runtime; editor changes go through the
Studio API; the server writes edits to source files; filesystem changes refresh
the preview where possible.

Source mutation operations create backups under `.hyperframes/backup/` before
successful writes/deletes. If a backup operation fails, the documented server
stops that operation.

## Render operations

The producer API and CLI accept job options such as FPS, quality, output
format, entry file, and optional output-dimension requirements. The documented
formats include MP4, WebM, MOV, GIF, PNG sequence, and HLS, with format-specific
audio/HDR/alpha limitations. Review the
[video processing chapter](07-VIDEO-PROCESSING-AND-RENDERING.md) before choosing
delivery settings.

The CLI offers batch and variable-based rendering, JSON output for many
commands, cloud/deployment commands, and audio/media utilities. Not all commands
support JSON; unsupported commands explicitly reject the flag per the CLI
reference.

## Outputs and review

Use local render output for review. The CLI's `share`/`publish` paths can
involve remote services and account authentication; these are not required for
local rendering. Confirm intended audience before sharing and do not upload
diagnostics or project/media content without the operator's consent.

## Operating constraints

- Preview is real-time and can stutter even when an offline render completes
  correctly.
- GPU mode, browser version, fonts, codecs, external media, and source
  composition affect pixels and timing.
- Large or complex compositions may require lower concurrency, reduced browser
  work, or longer rendering time.
- Cloud paths add external storage, orchestration, quota, and deployment
  requirements.

These details are documented behavior, not an operator acceptance test for
Creative Foundry. Test on the intended workstation before adopting a workflow.

# Comparative Technical Overview

This is an initial implementation-based comparison, not a final integration
design. Evidence is pinned in the [source register](AUDIT-REGISTER.md); the
project dossiers identify the files checked. A matching concept or output
format does not by itself establish interchangeable engines or compatible
modules.

## What each project is

| Project | Primary role | Implementation shape and interfaces | Initial reuse candidate |
|---|---|---|---|
| [HyperFrames](repository-dossiers/hyperframes/README.md) | Author, preview, lint, and render seekable HTML compositions | Node workspace; CLI, `@hyperframes/producer` render-job API, lower-level `@hyperframes/engine` capture API. The engine's page contract exposes `window.__hf.duration` and `window.__hf.seek(time)`. | Keep as an external rendering platform when compositions are HTML/CSS/JS and its browser/FFmpeg runtime fits. |
| [Video Use](repository-dossiers/video-use/README.md) | Agent-guided editing of user footage | Python helpers for transcription, transcript packing, EDL rendering, grading, and timeline views; FFmpeg plus an agent skill define the workflow. | Reuse workflow ideas and evaluate individual helper/data contracts; do not assume its orchestration layer is a general rendering SDK. |
| [Auto-Editor](repository-dossiers/auto-editor/README.md) | Analyze media and create/edit timeline output | Nim CLI with a native timeline model and import/export modules for multiple editor formats. `ae.nimble` describes native builds and FFmpeg-related build options. | Keep as an independent media-analysis/timeline/export tool if its native timeline and supported formats meet the product need. |
| [Herk Edit Kit](repository-dossiers/herk-edit-kit/README.md) | Agent workflow and authoring kit built around HyperFrames | Node scripts, skills, templates, validation helpers, and video-project assets; preview preflight inspects HyperFrames-style composition HTML. | Reuse workflow patterns or assets only after licensing/provenance review; it is not shown to provide an independent renderer. |
| [Video Shotcraft](repository-dossiers/video-shotcraft/README.md) | Agent workflow and shot/template library for product videos | A Remotion/React template, shot recipes, capture assets, and a separate workbench; template uses frame-based compositions. | Reuse a template or shot recipe as a separate Remotion project after validating asset licenses and operational requirements. |

## Capabilities are not the same kind of thing

The strongest overlap is in *workflow outcomes*—cuts, captions, overlays,
motion, and rendered video—not in a common internal API:

- **Media analysis and timeline editing:** Auto-Editor exposes a native
  multi-track timeline model and editor interchange exports. Video Use instead
  documents a conversation-driven EDL workflow around word-level transcripts.
  Their shared goal does not make their timeline formats interchangeable.
- **Composition rendering:** HyperFrames renders seekable web compositions
  through Chrome/FFmpeg. Video Shotcraft declares Remotion for its template.
  These are distinct authoring/runtime contracts; no common adapter was found
  in the inspected evidence.
- **Editing-agent workflows:** Video Use, Herk Edit Kit, and Video Shotcraft
  provide agent-oriented skills/workflows. Herk specifically depends on
  HyperFrames; Video Use and Shotcraft document alternative animation/render
  paths. These layers may be composed around an engine, but their skill
  instructions, asset layouts, and data contracts need explicit adapters.
- **Reusable work units:** small operations (transcription, timeline imagery,
  preflight validation, rendering jobs) are better candidates for reuse than
  wholesale project merges. Their input/output contracts, error behavior, and
  licenses must be checked before extraction.

## Dependency and runtime compatibility

The projects are polyglot and should not be flattened into one dependency
environment:

| Runtime/dependency evidence | Consequence |
|---|---|
| HyperFrames engine/producer manifests require Node `>=22.19.0`, and the documented renderer needs Chrome and FFmpeg. | Treat the browser and FFmpeg as explicit runtime dependencies; pin and validate the browser/runtime per deployment. |
| Herk Edit Kit requires Node `>=22` and declares `hyperframes` `0.7.109`. The inspected HyperFrames engine/producer packages are `0.10.49`. | This version skew is a compatibility risk to test, not proof of failure. Identify the APIs Herk uses and run its supported workflow against a deliberate version matrix before upgrading. |
| Video Shotcraft's template declares React/Remotion `4.0.484`; its root package is a Vitest test package. | Install/test the template and workbench from their own manifests; do not treat root test dependencies as production dependencies. |
| Video Use requires Python `>=3.10`, Python packages, FFmpeg/ffprobe, and documents ElevenLabs Scribe; Manim is optional. | Keep Python and any external transcription credentials/services behind an explicit adapter/configuration boundary. |
| Auto-Editor requires Nim `>=2.2.2`; its build metadata configures native codec and FFmpeg-related options. | Treat its build/deployment as a separate native toolchain, not as a Node/Python library without a supported interface. |

FFmpeg is a common *tool/runtime dependency* across several workflows, but that
does not imply shared command-line flags, media defaults, or identical output
behavior. Compare the exact input/output and licensing requirements before
replacing one path with another.

## Automation surfaces for an agent

- **HyperFrames:** CLI commands plus Node APIs. Its upstream README also
  advertises an MCP connector; inspect its current auth, tool schema, and data
  handling before adopting it. A useful first integration is its CLI JSON mode
  for lint/preview lifecycle and its producer API for renders.
- **Video Use:** agent skill and shell-invoked helpers; EDL and transcript
  artifacts form likely automation boundaries. The reviewed files do not
  establish an MCP server.
- **Auto-Editor:** CLI is the directly evidenced automation surface; inspect
  machine-readable outputs and exit/error behavior before wrapping it as a
  tool.
- **Herk Edit Kit:** agent skills and Node scripts, including project
  preflight/validation; no MCP server was identified in the reviewed manifest
  and script.
- **Video Shotcraft:** agent skill and Remotion project commands; the reviewed
  template does not establish an MCP server.

For Claude or another agent, prefer narrow tools with typed inputs, bounded
paths, explicit consent for upload/share operations, and structured outputs.
Do not expose a generic shell or remote service as a shortcut for an
unverified integration.

## Initial decisions and open questions

1. **Do not merge the five engines into one runtime.** Keep upstream tools as
   separate dependencies or processes unless an audited, stable public API
   justifies embedding one.
2. **Evaluate HyperFrames as a renderer, Auto-Editor as a media/timeline tool,
   and the other three primarily as workflow/template layers.** This reflects
   the inspected artifacts, not a final product architecture.
3. **Keep transcription/model services external and configurable.** Video Use
   explicitly integrates Scribe; service alternatives and data-handling
   controls need further review.
4. **Do not copy source, templates, motion assets, or media into this reference
   repository.** Assess each project's license and notices first.
5. **Compatibility is unresolved** for Herk's HyperFrames version, direct
   interchange between EDL/native timelines, alternate render engines, and
   Windows support. Prove these with focused tests rather than assumptions.

The [audit state](AUDIT-STATE.md) tracks the work still required before these
initial decisions can be treated as final recommendations.

# Preliminary Comparative Technical Overview

**Status: preliminary research only; not council-reviewed or approved.**

This is an initial implementation-based comparison, not a final integration
design. Evidence is pinned in the
[source register](../docs/AUDIT-REGISTER.md); the project dossiers identify
the files checked. A matching concept or output format does not by itself
establish interchangeable engines or compatible modules.

## What each project is

| Project | Primary role | Implementation shape and interfaces | Candidate to investigate |
|---|---|---|---|
| [HyperFrames](../docs/repository-dossiers/hyperframes/README.md) | Author, preview, lint, and render seekable HTML compositions | Node workspace; CLI, `@hyperframes/producer` render-job API, lower-level `@hyperframes/engine` capture API. The engine's page contract exposes `window.__hf.duration` and `window.__hf.seek(time)`. | Evaluate as a possible external rendering platform when composition needs and runtime fit; no adoption decision. |
| [Video Use](../docs/repository-dossiers/video-use/README.md) | Agent-guided editing of user footage | Python helpers for transcription, transcript packing, EDL rendering, grading, and timeline views; FFmpeg plus an agent skill define the workflow. | Investigate workflow/helper contracts; no reuse decision. |
| [Auto-Editor](../docs/repository-dossiers/auto-editor/README.md) | Analyze media and create/edit timeline output | Nim CLI with a native timeline model and import/export modules for multiple editor formats. `ae.nimble` describes native builds and FFmpeg-related build options. | Investigate media-analysis/timeline capabilities; no engine-role decision. |
| [Herk Edit Kit](../docs/repository-dossiers/herk-edit-kit/README.md) | Agent workflow and authoring kit built around HyperFrames | Node scripts, skills, templates, validation helpers, and video-project assets; preview preflight inspects HyperFrames-style composition HTML. | Investigate workflow and asset provenance; no reuse decision. |
| [Video Shotcraft](../docs/repository-dossiers/video-shotcraft/README.md) | Agent workflow and shot/template library for product videos | A Remotion/React template, shot recipes, capture assets, and a separate workbench; template uses frame-based compositions. | Investigate template and license/asset requirements; no reuse decision. |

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

| Runtime/dependency evidence | Research implication |
|---|---|
| HyperFrames engine/producer manifests require Node `>=22.19.0`, and the documented renderer needs Chrome and FFmpeg. | Determine whether the target runtime can support these requirements and what browser pinning is needed. |
| Herk Edit Kit requires Node `>=22` and declares `hyperframes` `0.7.109`. The inspected HyperFrames engine/producer packages are `0.10.49`. | Test the exact APIs Herk uses against a deliberate version matrix; version skew is a question, not proof of failure. |
| Video Shotcraft's template declares React/Remotion `4.0.484`; its root package is a Vitest test package. | Confirm each template/workbench install path and dependency boundary from its own manifest. |
| Video Use requires Python `>=3.10`, Python packages, FFmpeg/ffprobe, and documents ElevenLabs Scribe; Manim is optional. | Assess local/remote service options, credential handling, and whether an adapter is justified. |
| Auto-Editor requires Nim `>=2.2.2`; its build metadata configures native codec and FFmpeg-related options. | Investigate build/deployment costs and whether its CLI is the appropriate integration boundary. |

FFmpeg is a common *tool/runtime dependency* across several workflows, but that
does not imply shared command-line flags, media defaults, or identical output
behavior. Compare the exact input/output and licensing requirements before
replacing one path with another.

## Automation surfaces for an agent

- **HyperFrames:** CLI commands plus Node APIs. Its upstream README also
  advertises an MCP connector; inspect its current auth, tool schema, and data
  handling before considering it. CLI JSON mode and the producer API are
  possible integration surfaces to evaluate.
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

Whether to use narrow typed tools, bounded paths, explicit consent for
upload/share operations, and structured outputs is an architecture decision
for the council. These are candidate controls to evaluate, not an approved
agent design.

## Hypotheses and open questions

1. The tools may be better integrated as separate processes/packages than
   combined into one runtime; compare against an embedded/library alternative.
2. HyperFrames may fit composition rendering, Auto-Editor may fit media/timeline
   operations, and the other projects may be more useful as workflow/template
   references. These categories need full source audits and benchmark evidence.
3. External transcription/model services may need configurable adapters; test
   data handling, local alternatives, and operational requirements.
4. No code, template, motion asset, or media should be adopted before its
   license and provenance have been individually assessed.
5. Compatibility remains unknown for Herk's HyperFrames version, direct
   interchange between EDL/native timelines, alternate render engines, and
   Windows support. Test rather than infer.

The [audit state](../docs/AUDIT-STATE.md) tracks the work required. These
observations must not be treated as final recommendations before independent
dossier verification and the architecture council.

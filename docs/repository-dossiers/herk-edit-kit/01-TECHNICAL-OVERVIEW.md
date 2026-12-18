# Herk Edit Kit — Technical Overview

**Evidence snapshot:** `10511e5af86fc47756ea89803b397422e2d89284`
**Status:** Partial source trace of manifest and preview preflight.

## Purpose and shape

Herk Edit Kit is an agent-oriented editing kit built around HyperFrames. Its
Node scripts, agent skills, helper tooling, style assets, and project templates
form a workflow layer. The inspected package manifest exposes setup, new-video,
preflight, transcription, beat validation, catalog, and test commands.

## Implementation boundaries evidenced in source

The manifest requires Node `>=22` and declares `hyperframes` `0.7.109`,
GSAP `3.14.2`, and Playwright `^1.59.1` as development dependencies. The
inspected `scripts/preflight.mjs` accepts a project directory, reads its
`index.html`, and checks composition structure and timeline registrations
associated with HyperFrames preview. This is a validation script, not a render
engine.

The kit README describes a broader collection of workflows and scripts. Its
full runtime path—especially which steps run through HyperFrames, FFmpeg,
browser automation, or external services—still needs to be mapped.

## Compatibility signal

At this pinned revision, the kit's declared HyperFrames package version is
`0.7.109`, while the inspected HyperFrames engine and producer manifests are
`0.10.49`. This is a version-skew signal only. Check the exact CLI/package APIs
used by the kit and run its workflows against candidate versions before
calling this a break or proposing an upgrade.

## Evidence references

- `package.json` — runtime requirement, dependencies, and scripts.
- `scripts/preflight.mjs` — HTML preflight checks.
- `scripts/`, `.claude/skills/`, `.agents/skills/`, `docs/` — workflows and
  implementation to trace.

Use the corresponding commit-pinned files in
[nateherkai/herk-edit-kit](https://github.com/nateherkai/herk-edit-kit/tree/10511e5af86fc47756ea89803b397422e2d89284).

## Not yet established

- The exact relationship between every skill, helper script, and HyperFrames
  package/API.
- Whether all documented workflows function with the declared package versions.
- Required versus optional paid services and credential handling.
- Test coverage for generated edits and output quality.

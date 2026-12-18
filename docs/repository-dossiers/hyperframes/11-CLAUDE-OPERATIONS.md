# HyperFrames — Claude Operations

**Evidence snapshot:** `c2c28794160d0334d085ead940a123a3c7a7db35`
**Status:** Agent surfaces documented; no connector/skill was installed or invoked here.

## Agent-facing surfaces

HyperFrames provides:

1. **Agent skills/plugin** — instructions for authoring, rendering, CLI use,
   registry assets, media, and related workflows.
2. **Local CLI** — user-facing project commands, often with machine-readable
   `--json` outputs.
3. **Node APIs** — producer render jobs and lower-level engine/core APIs for
   application integrations.
4. **Studio** — human visual preview/edit/review surface.
5. **Remote connector/MCP** — upstream docs describe an AI-chat connector for
   hosted account rendering. It is not the same surface as the local CLI;
   current tool schema, permissions, availability, and data-processing terms
   need a separate review.

Do not treat a skill as a permission boundary. Skills guide an agent but do not
replace authorization, input validation, sandboxing, or process controls.

## Local Claude workflow

The quickstart and plugin docs describe installing the HyperFrames plugin or
standalone skills, opening the target project in the agent, using the
HyperFrames skill to create/edit a composition, then opening the local preview
and rendering via CLI. Standalone skill installation can be refreshed with
`npx hyperframes skills update`. Plugin installation is agent-specific and
should follow the current plugin docs.

The HyperFrames source checkout warns not to run a particular `skills add
--all` flow from inside the HyperFrames checkout, because the skill destination
can overlap tracked source. If installing skills, run the command from a
separate project directory and follow the pinned instructions.

## Safer orchestration pattern to evaluate

For a future Creative Foundry integration, compare a narrow, typed tool
registry against CLI orchestration. Candidate operations might include
project validation, render submission, status retrieval, and local preview
opening. For each operation, define:

- allowed project/output roots and access mode;
- schema and validation for options;
- whether the action is planning, writing, rendering, or external upload;
- timeout, cancellation, CPU/memory/disk budget;
- structured result/error contract;
- audit/log policy and user approval requirement.

These are evaluation criteria, not an approved architecture decision. The
current dossier does not justify unrestricted shell access or a custom MCP
server.

## What remains unknown

- Exact connector tools, auth scopes, remote data retention, and project-file
  access model.
- How skills behave across agent versions and whether plugin versions are
  pinned reproducibly.
- Whether any local API can be safely exposed to a second operator without
  weakening file isolation.

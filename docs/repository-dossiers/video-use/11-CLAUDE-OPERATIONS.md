# Video Use — Claude Operations

**Evidence snapshot:** `43cfc566833548093455c9d4a46bd69913b7e552`
**Status:** Claude Code is the README's primary example; no agent integration was executed.

## Agent interface

The repository is distributed as a skill folder containing `SKILL.md`,
`install.md`, helpers, and a vendored Manim skill. The install instructions
show registering the whole repository through a symlink under agent-specific
skills directories. The README also names Codex, Hermes, Openclaw, or another
agent that can load a skill and use shell access.

No MCP server, hosted API, or dedicated agent tool protocol is declared in
the inspected project manifest. Helpers are shell/Python entry points that an
agent can invoke; their existence does not imply a permission-safe interface.

## Workflow controls

The skill tells the agent to:

- inventory footage and obtain user context;
- describe a strategy and wait for plain-English approval before editing;
- keep outputs under the footage project's `edit/` directory;
- inspect the rendered result and iterate before sharing;
- preserve session memory in `project.md`;
- use one parallel agent per animation when multiple animations are needed.

These controls depend on host-agent compliance. The helper scripts do not
verify that approval happened or that an output path is inside the expected
folder.

## Safer integration criteria

If exposing this workflow through tools in a future application, treat each
action separately: read-only media inventory, transcript upload, EDL proposal,
render, and share/publish should have distinct permissions and confirmation
points. Define allowed project roots, resource budgets, API-key handling,
network access, cancellation, and a structured result/error contract. Do not
give an agent unrestricted shell access merely because the source README
assumes a shell-capable agent.

## Unknowns

- Exact skill-discovery precedence and update semantics across Claude Code,
  Codex, and other listed agents.
- How delegated animation agents inherit filesystem and network permissions.
- Whether host-agent logs persist transcripts, prompts, media excerpts, or
  credentials.
- Any remote Video Use hosting service or its data boundaries; the README only
  describes it as planned.

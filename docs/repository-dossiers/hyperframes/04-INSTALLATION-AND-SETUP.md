# HyperFrames — Installation and Setup

**Evidence snapshot:** `c2c28794160d0334d085ead940a123a3c7a7db35`
**Status:** Documentation-derived setup guide; not executed in this environment.

## Choose an installation mode

### Use the published CLI

The upstream CLI documentation supports ephemeral use:

```bash
npx hyperframes <command>
```

or a global install:

```bash
npm install -g hyperframes
```

For local rendering, the CLI docs require Node.js `>=22.19` and FFmpeg. The
engine documentation additionally requires the pinned `chrome-headless-shell`;
the documented `npx hyperframes browser ensure` command installs it for the
engine/producer render path.

### Develop from the monorepo

The upstream contributor guide specifies:

```bash
bun install
bun run build
bun run --filter '*' typecheck
bun run lint
bun run format:check
```

The repository's agent instructions say to build once in a fresh worktree
before package tests/typechecks because workspace packages resolve one another
through package exports and some packages require generated build outputs.
Follow the pinned checkout's `CLAUDE.md` and each package's own instructions
before running a narrower test command.

### Install agent skills/plugin

The repository documents an agent plugin/skills distribution. For standalone
skills, its documented update path is:

```bash
npx hyperframes skills update
```

Plugin/skill installation is separate from installing the local rendering
runtime and does not install browsers or model weights. Follow the
agent-specific instructions in `docs/guides/plugins.mdx` or
`docs/guides/skills.mdx`.

## First local project

The CLI package README documents a basic local project flow:

```bash
npx hyperframes init my-video
cd my-video
npx hyperframes doctor
npx hyperframes preview
npx hyperframes lint
npx hyperframes render --output output.mp4
```

Use the installed CLI's `--help` output as authoritative for flags and the
exact command contract. Set up any required external assets/fonts separately.
Review the output in a media player and retain the composition source.

## Runtime configuration

Important environment/configuration surfaces include:

- `PRODUCER_*` settings for render configuration and service behavior;
- `HYPERFRAMES_*` settings for page/network/asset behavior;
- programmatic `EngineConfig`/render-job overrides for in-process callers;
- deployment-specific environment for AWS Lambda or Cloud Run adapters.

The configuration surface is large and evolving. Read
`packages/engine/src/config.ts`, package docs, and the installed version's CLI
help before relying on any variable. Avoid copying settings from another
release without checking their current names/defaults.

## Environment limitation observed during this dossier

The available workstation reports Node.js `v20.18.1`, below the documented
`>=22.19` requirement; Bun is not installed and the upstream checkout has no
`node_modules`. Therefore no HyperFrames build, test suite, or render command
was run. No dependency installation was attempted.

## Troubleshooting sources

Use `npx hyperframes doctor`, `npx hyperframes browser`, and the CLI package
reference for local toolchain issues. For slow render investigations, start
with the upstream performance guide; for browser-specific issues, capture the
diagnostic output and preserve the exact CLI/package/browser versions.

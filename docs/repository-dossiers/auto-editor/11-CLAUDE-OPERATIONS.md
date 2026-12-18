# Auto-Editor — Claude Operations

**Evidence snapshot:** `e73eda6614e1e3883a197fd5d8bdc131f439f5f7`
**Status:** Agent skills inventoried; no skill installation or agent workflow executed.

## Agent-facing surfaces

The repository includes skills under `skills/auto-editor*/`:

- `auto-editor` — editing, analysis methods, labels, ranges, and rendering;
- `auto-editor-effects` — actions, overlays, and animated effects;
- `auto-editor-transitions` — transition usage;
- `auto-editor-export` — editor/timeline import and export;
- `auto-editor-transcribe` — Whisper/Parakeet/Apple transcription and subtitle-
  driven edits.

The root README documents registering skills with `npx skills add
WyattBlue/auto-editor`. The executable CLI remains the operational engine;
skill text explains usage but does not impose permissions or verify actions.

## Suggested agent workflow

For an editing request, an agent can use `info` and `--preview` to inspect the
input and proposed cuts, present the strategy/output format, then execute only
after the user's authorization. After rendering, verify duration, streams,
warnings, and editor-project imports. Do not equate generated skill content
with tested behavior.

For an Auto-Editor integration, define separate tools for read-only inspection,
preview planning, rendering, and editor export. Restrict paths and resource
use; make license-key access and URL downloads explicit; preserve a review
gate before writing or overwriting media.

## Boundaries and unknowns

- The skill package itself is guidance; arbitrary shell access can bypass it.
- The repository does not declare an MCP service in the inspected manifest.
- Agent discovery/versioning and `npx skills` installation behavior were not
  tested.
- The CLI may expose features requiring paid license keys; agent workflows
  must not assume they are available.

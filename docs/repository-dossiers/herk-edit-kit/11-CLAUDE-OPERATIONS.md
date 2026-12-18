# Herk Edit Kit — Claude Operations

**Evidence snapshot:** `10511e5af86fc47756ea89803b397422e2d89284`

## Claude Code surface

Claude Code reads the root `CLAUDE.md` and discovers skills from
`.claude/skills/`. The matching root `AGENTS.md` provides the shared project
guide; the source says these two files should remain synchronized.

The guide routes a full edit to `/edit-video`, with specialist skills such as
`/cut-silences`, `/cut-mistakes`, `/short-form-edit`, `/motion-showreel`, and
`/style-library` for narrower work. Natural-language requests are also
documented. Skill behavior is described in local `SKILL.md` files, not in a
separate server.

## Operating constraints recorded in the workspace guide

- Keep work local unless subagents are requested.
- Preserve original footage and keep project artifacts in a new
  `video-projects/<slug>/` folder.
- Check the provider/API-key guide before choosing services; the bundled
  transcriber is ElevenLabs-specific.
- Review proposed mistake cuts and use the exact transcript for the current
  edit timeline.
- Inspect the draft visually and audibly; lint alone is insufficient.
- Do not publish or upload without authorization.

## Synchronization and limits

Claude's `.claude/skills/` tree is canonical. Codex's `.agents/skills/` tree
is generated and should not be edited independently. `npm run sync:skills`
regenerates it, and `npm run check:skills` checks parity.

These are repository-authored operating instructions. This dossier does not
assert that every runtime version interprets every skill feature identically,
or that the skills have been independently audited.

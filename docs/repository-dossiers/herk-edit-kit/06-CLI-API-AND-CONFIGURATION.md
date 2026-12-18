# Herk Edit Kit — CLI, API, and Configuration

**Evidence snapshot:** `10511e5af86fc47756ea89803b397422e2d89284`

## Package commands

`package.json` defines:

| Command | Purpose |
|---|---|
| `npm run setup` | Check local runtime tools and create `.env` if absent |
| `npm run new-video -- <slug>` / `npm run demo` | Create a starter project |
| `npm run transcribe -- <media>` | Call the bundled ElevenLabs transcription helper |
| `npm run preflight -- <project>` | Check composition preview prerequisites |
| `npm run preflight:all` | Run preflight on project folders containing `index.html` |
| `node scripts/validate-beat-sync.mjs <project>` | Check anchored beat timing against a transcript |
| `npm run validate:short-form -- <project>` | Validate short-form plan and transcript |
| `npm run validate:footage -- <project>` | Validate short-form footage ledger and hashes |
| `npm run check` / `npm test` | Distribution checks and Node test suite |
| `npm run check:skills` / `npm run sync:skills` | Check or regenerate Codex skill mirrors |
| `npm run catalog` | Build the style-library registry |
| `npm run test:media` | Run the documented media smoke workflow |

Use the scripts' `--help` output or their skill documentation for options.

## HyperFrames CLI

Projects use the pinned `hyperframes` package. Documented operations include
`npx hyperframes lint`, `preview`, `render`, and `doctor`. These are CLI
interfaces supplied by the dependency, not APIs implemented by this kit.

## Configuration and integrations

The ElevenLabs helper supports environment variables or root `.env`, accepts
input media, output/model/language/diarization options, and returns
word-timestamp data. It does not become a Whisper client if a different key is
configured. Whisper and other providers require separate setup/normalization.

The repository does not document a stable public HTTP or library API. Its
primary interfaces are agent skills, local command-line scripts, project
files, JSON transcripts/EDLs/plans, and HyperFrames compositions.

## Transcript and plan contracts

Editing tools require word-level times in seconds on the exact source timeline.
Short-form validation ties retained words and captions to an EDL source map and
requires contiguous, frame-aligned scenes. The beat validator expects project
composition references plus a transcript under `assets/`.

The formats are evidenced by the scripts and fixtures but are not presented
here as a versioned external API. Compatibility across future revisions
requires rechecking.

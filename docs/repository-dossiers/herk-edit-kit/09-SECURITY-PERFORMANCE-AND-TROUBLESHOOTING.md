# Herk Edit Kit — Security, Performance, and Troubleshooting

**Evidence snapshot:** `10511e5af86fc47756ea89803b397422e2d89284`
**Status:** Operational observations only; not a security review.

## Data and service boundaries

The workspace handles source recordings, transcripts, edit decisions, generated
assets, credentials, and renders. The workspace guide and ignore policy direct
new private project material out of Git. The distribution check has a media
allowlist and reports credential-like content and machine-specific paths.
These safeguards do not replace checking the staged diff or protecting local
backups.

The included transcription script uploads audio to the ElevenLabs speech-to-text
endpoint. For video input it extracts mono 16 kHz MP3 first; audio inputs are
uploaded as-is. The script requires the user's own API key. Other described
providers and generated assets require separate integrations and authorization.
Review the service, data, and cost before sending media or making paid calls.

## Operational and performance constraints

- Node 22+, FFmpeg/ffprobe, and Chrome/Chromium are external requirements.
- HyperFrames render time and memory depend on composition complexity,
  resolution, worker count, and browser/runtime environment; no benchmark was
  run here.
- Numerous shader blocks can make a master preview stall on software-WebGL
  machines; preflight emits a warning for its recognized shader block names.
- First render may fetch/cache font substitutions. Some library templates use
  public font/CDN resources; localize selected dependencies for offline or
  controlled delivery.
- A transcription request incurs provider usage and sends media-derived audio
  outside the local workspace.

## Troubleshooting surfaced by project docs

- Use `npm run setup` and `npx hyperframes doctor` to check runtime tools.
- Reopen the terminal after FFmpeg installation on Windows so PATH refreshes.
- Scribe 401/403 errors may indicate authentication or speech-to-text access.
- Speech-free video may need an audio track for cutting renderers.
- Use preflight followed by HyperFrames lint; preflight alone does not prove a
  composition is correct.
- Diagnose timing against the exact retimed transcript for the video being
  edited, never against timestamps from an earlier cut.

No exploitability assessment or comprehensive security audit was performed.

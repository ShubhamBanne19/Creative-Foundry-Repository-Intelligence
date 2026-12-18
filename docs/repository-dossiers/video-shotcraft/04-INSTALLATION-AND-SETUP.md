# Video Shotcraft — Installation and Setup

**Evidence snapshot:** `94b137823f3ecc727b72b15bab47877f99f4d2b2`

## Install the skill

The README documents installation through a skills CLI or by cloning the
repository and linking its root as a Claude Code or Codex skill. The agent
instructions and shot recipes are usable independently of installing the
Remotion projects, though media creation requires the relevant runtime.

## Render the template

`template/package.json` defines the private React/Remotion project and pins
`remotion` and `@remotion/cli` to `4.0.484`. The template guide documents
`npm install`, Remotion Studio, `remotion render`, and `remotion still`.
Remotion downloads its headless browser on first render; offline/restricted
environments may need a locally supplied browser executable.

## Motion Workbench

`workbench/package.json` is a separate Vite/React/Remotion application. Its
guide documents `npm install` and `npm run dev`. The post-delivery command
`node workbench/scripts/open.mjs <film-project>` links a project and starts
the local Workbench; the script installs Workbench dependencies if its
`node_modules` directory is missing. Projects that provide `src/workbench.ts`
can be decomposed into editable clips; without a manifest, the Workbench can
open with limited import functionality.

## Optional tools

- Puppeteer is needed for the provided configurable page-capture script.
- FFmpeg/ffprobe are used for audio measurement and media QA.
- Python 3 and FFmpeg/ffprobe are required for Freesound download/analysis;
  search itself uses Python standard-library facilities.
- BGM beat analysis uses the documented `uv` workflow.
- JianYing export uses a Python virtual environment and `pyJianYingDraft`.
- Social publishing needs user-owned Upload-Post API credentials and linked
  platform accounts.

No dependencies were installed during this dossier. The root, template, and
Workbench test/build paths were not run because their `node_modules` directories
were absent.

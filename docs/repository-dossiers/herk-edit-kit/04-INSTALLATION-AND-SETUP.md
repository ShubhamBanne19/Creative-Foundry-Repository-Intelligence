# Herk Edit Kit — Installation and Setup

**Evidence snapshot:** `10511e5af86fc47756ea89803b397422e2d89284`

## Documented prerequisites

- Node.js 22 or newer and npm
- Git
- FFmpeg with `ffprobe`
- Chrome or Chromium for HyperFrames preview/render
- Optional API accounts/keys only for selected services

## Documented setup

From a checkout, the README prescribes:

```sh
npm ci
npm run setup
npm test
```

`npm run setup` checks for Node, FFmpeg, and ffprobe, checks the Node major
version, and creates `.env` from `.env.example` only when `.env` is absent.
It preserves an existing environment file. `npx hyperframes doctor` provides
additional browser/render diagnostics.

Create a new project with `npm run new-video -- <lowercase-kebab-case-slug>`.
The helper rejects path-like slugs and existing destinations, copies the
synthetic starter, creates project subdirectories, copies GSAP locally, and
updates the starter metadata. `npm run demo` creates the demo project.

## Environment notes

The included ElevenLabs helper reads the named API key from the process
environment or root `.env`. Other documented providers need their own client
or integration. Avoid configuring or copying keys that the chosen workflow
does not need.

The repository pins HyperFrames and GSAP versions in `package.json` and the
lockfile. The upstream setup guide recommends keeping them in sync and
revalidating after deliberate upgrades.

## Validation performed for this dossier

At the pinned checkout, `npm run check` passed with 716 distribution files,
two styles, 406 cards, and both skill trees checked. All 11 test cases passed
when run as `node --test tests/editing.test.mjs tests/short-form.test.mjs`.
The declared `npm test` command did not run under the available Node
20.18.1/Windows environment because the wildcard argument was not expanded;
Node 22+ is required by the project. HyperFrames rendering and demo checks were
not repeated because this checkout has no `node_modules`.

No dependency installation or paid service call was made for this dossier.

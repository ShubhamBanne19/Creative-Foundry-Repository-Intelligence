# Herk Edit Kit — Developer and Extension Guide

**Evidence snapshot:** `10511e5af86fc47756ea89803b397422e2d89284`

## Extending skills

Canonical skills live in `.claude/skills/<name>/`. Edit there, then run
`npm run sync:skills`; `npm run check:skills` verifies the generated
`.agents/skills/` mirror. The synchronizer rewrites skill resource paths and
expects no extra mirror files. Keep `AGENTS.md` and `CLAUDE.md` synchronized.

Skills include frontmatter metadata and can reference helper scripts and
resources. The distribution check validates frontmatter shape, local skill
links, JavaScript syntax, and mirror parity.

## Extending visual assets

The style-library skill directs contributors to read its guide, registry,
style design/tokens, and card manifests before adapting a card. Cards should be
copied with their local dependencies into the project composition. The
registry builder and `npm run check` verify metadata, IDs, slot declarations,
and local references; they do not prove visual correctness.

Whole-scene templates are distinct from overlay cards. The left-glass template
requires the user's own video/audio source and timing changes; templates that
reference GSAP via a public CDN should be localized for self-contained output.

## Extending scripts and tests

Root helpers use Node `.mjs`; the package remains CommonJS for older `.js`
helpers. Add behavior tests with Node's test runner. Update package scripts and
CI together when adding a new required check. Any integration that uploads
media, spends credits, or accesses a user's credentials should be documented
with its data flow and explicit setup.

## Compatibility cautions

The package pins HyperFrames `0.7.109`. Migration documentation warns that
retained older examples were not all rerendered against that version.
Revalidate a changed skill, card, template, or engine dependency with lint,
preview, render, and representative media rather than relying only on static
checks.

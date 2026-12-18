# Video Shotcraft — Claude Operations

**Evidence snapshot:** `94b137823f3ecc727b72b15bab47877f99f4d2b2`

## Skill surface

The repository root is installable as a Claude Code skill. `SKILL.md` is its
entry point and dispatches to specific references for template mode,
autonomous or collaborative creation, sound, shot recipes, review,
Workbench integration, JianYing, and requested social publishing. Codex is
also documented as a supported agent runtime.

The skill explicitly distinguishes:

- choosing the production mode for a complete film;
- choosing a single shot/card;
- sound-only tasks that do not require reopening the whole-film workflow;
- optional publishing that only runs when the user asks.

For unresolved full-film mode, it directs a minimal read-only product check
before asking the user to select among template, autonomous, and collaborative
routes. User authorization or explicit constraints override defaults.

## Operational principles recorded in the skill

- Protect private and sensitive product data before page capture.
- Preserve the target product's design system instead of blindly applying a
  stock look.
- Inspect the specific shot card, demo source, and gallery variant.
- Keep timing deterministic and render from frame-based compositions.
- Perform technical and visual review; delegate final creative QA to a clean
  context as described by upstream workflow.
- Do not publish without a direct request and confirmed post details.

## Scope and limits

These instructions describe the upstream skill's intended operation. This
dossier does not assert consistent behavior across all Claude Code/Codex
versions, nor does it validate that every instruction is enforceable by the
runtime.

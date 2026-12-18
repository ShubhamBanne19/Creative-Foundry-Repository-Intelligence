# Video Shotcraft — User and Operator Manual

**Evidence snapshot:** `94b137823f3ecc727b72b15bab47877f99f4d2b2`

## Choose a creation mode

For a complete product film, the skill distinguishes:

1. **Ink Press template:** replace product assets and copy while retaining the
   existing scene structure.
2. **Autonomous creative:** agent derives and records creative/technical
   decisions, then proceeds through the pipeline without intermediate
   approval stops.
3. **Collaborative creative:** user confirms key creative artifacts before
   final capture and production.

Single-shot and sound-only tasks have separate routes. If the user has not
selected a full-film mode, the skill directs a minimal read-only product check
before asking which mode to use. This document describes the upstream workflow;
it does not authorize applying it to another project.

## Production sequence

The documented autonomous pipeline covers product understanding, visual
direction/styleframe, feature-to-shot mapping, storyboard, final asset capture,
shot implementation, sound design, and independent final review. Template
mode follows its own replacement guide. Collaborative mode confirms the
specified creative decisions before final asset capture.

The workflow emphasizes real captures for existing product pages, masking or
fictionalizing sensitive data, and using product-derived design tokens. Scenes
are frame-timed Remotion components. A workbench manifest can expose film
units as editable clips after the initial render.

## Delivery and optional routes

The README describes a final MP4, editable Remotion project, optional Motion
Workbench, optional JianYing draft, and optional social publishing. The
Workbench is opened after delivery according to the skill's instructions.
JianYing export and social publishing are separate, explicitly requested
operations; social publishing requires confirmation of copy/platforms and a
dry-run before submission.

## Operator responsibilities

- Use authorized footage, product access, audio, fonts, and brand assets.
- Freeze or replace sensitive product data before browser capture.
- Review every creative claim and cut; motion recipes are not proof that a
  product has a feature.
- Preserve SFX source/license records and provide attribution where required.
- Inspect the rendered video and sound rather than relying on compilation or
  frame smoke tests.
- Obtain explicit authorization before uploads, paid API calls, or public
  posts.

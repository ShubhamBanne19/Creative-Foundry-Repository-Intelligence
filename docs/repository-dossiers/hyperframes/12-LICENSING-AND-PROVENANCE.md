# HyperFrames — Licensing and Provenance

**Evidence snapshot:** `c2c28794160d0334d085ead940a123a3c7a7db35`
**Status:** Root license and credits reviewed; component/asset-specific review remains necessary.

## Main project license

The root `LICENSE` is Apache License 2.0. The CLI package manifest also
declares `Apache-2.0`. `CREDITS.md` states that HyperFrames code is independently
implemented and distributed under Apache 2.0, and acknowledges Remotion as
prior art while stating the projects are not affiliated.

The Apache-2.0 notice is a starting point for the main codebase, not blanket
permission for every dependency, font, model, template asset, sound, or
catalog item.

## Third-party and catalog provenance signals

`CREDITS.md` identifies third-party packages and catalog resources with
separate terms, including MPL-2.0, CC-BY-4.0, Apache-2.0, MIT, GSAP Standard
License, Boost Software License, ISC, SIL Open Font License, CC0, ODbL-1.0,
and CC-BY-4.0. It also names certain catalog texture/image origins whose
origin is still marked for confirmation.

Consequences for a reuse decision:

- Record source code packages and media/assets in separate provenance records.
- Review the license and notices shipped with the exact component being used.
- Check whether a catalog item vendors or fetches a separately licensed
  runtime dependency.
- Preserve attribution and map-data notices with the exact asset/output.
- Do not infer the commercial-use status of a font/model/SFX from the
  repository's top-level license.

This chapter is an inventory of license evidence, not legal advice or a
conclusion that a particular asset may be incorporated into a commercial
production.

## Creative and generated materials

The source registry, templates, generated examples, model weights, downloaded
fonts, and output media may have rights distinct from application code. For
each candidate asset, verify origin, license/version, required attribution,
modification/redistribution terms, and whether the term applies to source,
binary, rendered output, or all of them.

## Preliminary disposition

For this dossier, classify HyperFrames' main repository as **REFERENCE ONLY
pending independent license review**. This does not reject the code or
recommend adoption; it avoids recording a reuse approval before the other
required provenance work. Review package dependencies and any selected
catalog/font/media asset individually before a future REUSE/WRAP/FORK/ADAPT
decision.

## Evidence references

- Root `LICENSE`.
- Root `CREDITS.md`.
- `packages/cli/package.json` and individual package manifests.
- Catalog-item `README.md`, asset licenses, and third-party notices for any
  specific candidate block.
- Current lockfile and package license metadata must be checked at the time of
  adoption; they have not been exhaustively audited here.

# Creative Foundry — Repository Intelligence

An engineering reference library for comparing five video-editing and video-
creation projects. This repository is for research notes and evidence-backed
documentation; it is not a merger of the upstream products.

## Repository dossiers

- [HyperFrames](docs/repository-dossiers/hyperframes/README.md)
- [Video Use](docs/repository-dossiers/video-use/README.md)
- [Auto-Editor](docs/repository-dossiers/auto-editor/README.md)
- [Herk Edit Kit](docs/repository-dossiers/herk-edit-kit/README.md)
- [Video Shotcraft](docs/repository-dossiers/video-shotcraft/README.md)

The order above is the initial research priority. See the [audit scope](docs/AUDIT-SCOPE.md),
[source register](docs/AUDIT-REGISTER.md), and [audit state](docs/AUDIT-STATE.md)
for the intended depth, pinned upstream revisions, and remaining work. The
[comparative technical overview](docs/COMPARATIVE-TECHNICAL-OVERVIEW.md) records
the first source-checked comparison and marks unresolved compatibility questions.

## Project boundaries

Only this reference library is intended to be tracked and pushed to this
repository. The five upstream checkouts currently present beside this README
are kept locally as research material and excluded by `.gitignore`; they are
not copied into this GitHub project. Their upstream URLs and exact local
revisions are recorded in the source register.

## Evidence standard

Each claim should identify its source and the upstream revision it describes.
README-level descriptions are discovery evidence, not proof of implementation.
Architecture, APIs, dependency compatibility, execution paths, and security
claims must be checked against the relevant source files and tests before they
are treated as verified conclusions. Unknowns should remain explicit rather
than being guessed.

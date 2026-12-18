# Repository Documentation Workstream

This directory contains source-derived dossiers for five external repositories.
Treat each dossier as evidence, not as approved architecture or permission to
reuse code/assets.

## Required order

1. [HyperFrames](hyperframes/README.md)
2. [Video Use](video-use/README.md)
3. [Auto-Editor](auto-editor/README.md)
4. [Herk Edit Kit](herk-edit-kit/README.md)
5. [Video Shotcraft](video-shotcraft/README.md)

Each dossier should contain the 14 technical chapters in
[`../AUDIT-SCOPE.md`](../AUDIT-SCOPE.md), along with an evidence/source-coverage
record. A dossier is not complete until source inspection and relevant tests
are recorded; a README summary alone is insufficient.

## Keep evidence and review distinct

Maintain initial source findings in the dossier. Record the independent audit
as a separate verification result, with file/line citations, unsupported
claims, missing coverage, corrections, and pass/block status. Do not silently
rewrite disputed claims to appear verified.

The cross-project comparison and architecture proposals live separately in
[`../../architecture-research/`](../../architecture-research/). The
application is a third, gated workstream in
[`../../application/`](../../application/).

Current progress: [`../AUDIT-STATE.md`](../AUDIT-STATE.md). Scope and evidence
rules: [`../AUDIT-SCOPE.md`](../AUDIT-SCOPE.md).

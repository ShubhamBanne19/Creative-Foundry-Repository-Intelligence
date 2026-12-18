# Audit State

**Overall status: initial comparison in progress.** Root documentation and
layouts were inspected for all five projects. A first pass also checked selected
manifests, entry points, and workflow helpers; detailed code walkthroughs,
runtime validation, dependency compatibility, security, and performance audits
remain incomplete.

| Priority | Project | Inventory | Source walkthrough | Setup/tests | Cross-project comparison |
|---:|---|---|---|---|---|
| 1 | HyperFrames | Complete | Partial: CLI, engine, producer manifests/docs | Not started | Initial |
| 2 | Video Use | Complete | Partial: skill, transcription and rendering helpers | Not started | Initial |
| 3 | Auto-Editor | Complete | Partial: build metadata, CLI and timeline types | Not started | Initial |
| 4 | Herk Edit Kit | Complete | Partial: package manifest and preview preflight | Not started | Initial |
| 5 | Video Shotcraft | Complete | Partial: skill, Remotion template and test manifest | Not started | Initial |

## Next steps

1. Complete the source walkthroughs and cite implementation/test evidence in
   the 14 planned documents for each project.
2. Verify dependency and interface compatibility with focused tests or
   reproducible examples; current version differences are signals to test, not
   proof of incompatibility.
3. Complete licensing/provenance checks before proposing code or asset reuse.
4. Update this register when any upstream snapshot changes.

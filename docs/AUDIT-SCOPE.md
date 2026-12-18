# Audit Scope

This is the repository-documentation workstream for five upstream projects
listed in the [source register](AUDIT-REGISTER.md). The dossiers must describe
actual implementations, cite evidence at pinned revisions, and distinguish
verified facts from assumptions or open questions. They are not intended to
be five feature-list summaries or approved application architecture.

## Questions the completed audit must answer

- Which capabilities are genuinely reusable, and where are they implemented?
- Which projects duplicate functionality, and are their approaches equivalent?
- Which dependency or runtime constraints conflict?
- Can modules operate independently, and what are their boundaries?
- Which interfaces support automation (CLI, API, MCP, agent skills, or other)?
- Which execution engines are interchangeable, and what limits that choice?
- What would be expensive to reproduce, and what should remain external?
- What is worth developing independently?
- Which capabilities should an agent be able to invoke as tools or MCP?
- What licensing and provenance obligations apply to reuse?

## Dossier structure

Create these documents under each project directory in
`docs/repository-dossiers/<project>/`:

1. `README.md` — dossier index, project identity, evidence revision, and status.
2. `01-TECHNICAL-OVERVIEW.md`
3. `02-ARCHITECTURE-DEEP-DIVE.md`
4. `03-SOURCE-CODE-WALKTHROUGH.md`
5. `04-INSTALLATION-AND-SETUP.md`
6. `05-USER-AND-OPERATOR-MANUAL.md`
7. `06-CLI-API-AND-CONFIGURATION.md`
8. `07-VIDEO-PROCESSING-AND-RENDERING.md`
9. `08-TESTING-AND-QUALITY-ASSURANCE.md`
10. `09-SECURITY-PERFORMANCE-AND-TROUBLESHOOTING.md`
11. `10-DEVELOPER-EXTENSION-GUIDE.md`
12. `11-CLAUDE-OPERATIONS.md`
13. `12-LICENSING-AND-PROVENANCE.md`
14. `13-IMPROVEMENT-ROADMAP.md`
15. `14-EVIDENCE-AND-SOURCE-COVERAGE.md`

The cross-project comparison belongs in
`architecture-research/COMPARATIVE-TECHNICAL-OVERVIEW.md` and should link to
the relevant evidence in each dossier. Mark it preliminary until all dossiers
are complete and independently verified. Do not claim compatibility or
recommend a merge until the corresponding implementations and constraints
have been checked.

## Evidence and status conventions

- **Verified**: directly supported by source, tests, configuration, or official
  project documentation at the pinned revision; cite file paths and symbols or
  sections.
- **Documented, not implementation-verified**: stated by upstream documentation
  but not yet traced through source.
- **Hypothesis**: a possible comparison or reuse candidate that still needs
  evidence.
- **Unknown**: insufficient evidence; state what needs to be inspected.

The [audit state](AUDIT-STATE.md) is the source of truth for dossier progress.
The independent verification result must be recorded separately from author
findings. Update status when evidence is added; do not mark a dossier complete
based on a README review alone.

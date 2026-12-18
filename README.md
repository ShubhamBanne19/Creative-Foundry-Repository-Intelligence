# Creative Foundry

One GitHub project with three explicitly separate workstreams: upstream
repository research, architecture research, and (only after approval)
application development. Research findings are not approved implementation
decisions, and no application code should be started before the decision gates
in [PROJECT-WORKFLOW.md](PROJECT-WORKFLOW.md) are met.

## Workstreams

1. **Repository documentation** — evidence about upstream source, kept separate
   from our design choices:
   [five dossiers](docs/repository-dossiers/README.md),
   [source register](docs/AUDIT-REGISTER.md), and
   [audit state](docs/AUDIT-STATE.md).
2. **Architecture research** — proposed alternatives and council decisions,
   gated on completed and independently verified dossiers:
   [architecture research](architecture-research/README.md).
3. **Application development** — future implementation only after the
   architecture approval gate:
   [application workspace](application/README.md).

## Upstream source boundaries

The five upstream checkouts beside this README are local research material and
are excluded by `.gitignore`. Their code is not merged into this project.
Record exact revisions and evidence in the dossier/source register before
making reuse recommendations.

## Evidence standard

Every repository claim identifies the source and pinned revision. Keep
documented claims, verified implementation facts, hypotheses, and approved
decisions clearly distinguished. Unknowns remain open questions, not guesses.

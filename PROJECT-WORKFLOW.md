# Project Workflow and Approval Gates

Creative Foundry is one GitHub project with three separate activities. Their
outputs must not be conflated.

## Workstreams

### 1. Repository documentation

Location: [`docs/repository-dossiers/`](docs/repository-dossiers/).

Purpose: understand five upstream repositories from pinned source revisions.
This material is evidence and research, not a decision to adopt the upstream
design or code.

### 2. Architecture research

Location: [`architecture-research/`](architecture-research/).

Purpose: compare architecture alternatives, record the approved planning
baseline, conduct the independent council review, resolve disagreements, and
document decisions. Architecture documents must cite dossier evidence and mark
recommendations as proposed until approval.

### 3. Application development

Location: [`application/`](application/).

Purpose: implement the approved architecture. This workstream is blocked until
the dossier, verification, council, and decision gates below are satisfied.
No application implementation is authorized by the current planning baseline.

## Required sequence

1. Complete all five source dossiers using the agreed dossier scope and record
   evidence at the pinned upstream SHAs.
2. Independently audit each dossier against its source and evidence citations;
   record findings, corrections, and reviewer status separately.
3. Bring the five verified/approved dossiers into the Creative Foundry
   repository documentation workstream.
4. Run the architecture council using the approved D1-D4 planning baseline and
   the dossiers as its evidence base. Preserve independent specialist
   assessments, dissent, alternatives, and unresolved questions.
5. Resolve architectural disagreements and explicitly approve decisions.
   Record reversibility, risks, proof needed, and acceptance criteria.
6. Only after the architecture approval gate, begin application development.

Do not skip ahead or turn a preliminary comparison into an implementation
decision. A changed upstream revision invalidates affected evidence until it
has been rechecked.

## Current gate

**Blocked before application development.** The dossiers are partial, their
independent verification has not happened, and the council has not been run.
See [`docs/AUDIT-STATE.md`](docs/AUDIT-STATE.md) and
[`architecture-research/README.md`](architecture-research/README.md).

# Approved Planning Baseline

This records the user's approved planning decisions. These are constraints for
architecture research, not a final system architecture and not authorization
to start implementation.

## D1. Hybrid upstream technology strategy

- Reuse upstream code only where its applicable license permits; preserve
  notices and attribution.
- Pin dependencies and record exact versions/commits.
- Independently develop components where reuse is unsuitable or an original
  implementation is meaningfully better; avoid unnecessary rewrites.
- Maintain source and implementation provenance.
- Evaluate each repository/component independently; GitHub availability alone
  is not commercial-use permission.
- Classify each disposition as **REUSE**, **WRAP**, **FORK**, **ADAPT**,
  **REIMPLEMENT**, **REFERENCE ONLY**, or **REJECT**, with evidence and rationale.

## D2. Initial application purpose

Plan for an internally operated professional production tool supporting
cinematic product advertisements, educational Reels, talking-head videos,
patent/technical explainers, documentary-style films, technology showcases,
and other commercial video formats.

Do not design public SaaS, subscriptions, customer onboarding, or pricing.
Focus on production technology, operator workflows, architecture, and quality.

## D3. Initial operators

Plan for two authorized operators:

- **Technical operator:** architecture, engineering, configuration, workflows,
  rendering infrastructure, technical QA.
- **Business/production coordinator:** client requirements, intake, briefs,
  creative coordination, progress, client review, delivery coordination.

Use lightweight roles and permissions. Avoid unnecessary enterprise
multitenancy while supporting project isolation, access controls, audit logs,
and future extension.

## D4. Hybrid creative knowledge strategy

Knowledge may originate in permitted upstream material, independent research,
original experiments, independently authored methods, and tested outcomes.
Record provenance, license/rights, authorship, adaptation history,
implementation references, test evidence, version, review/approval, and
deprecation. Claude may discover, propose, explain, and draft; unverified
knowledge must not silently become trusted production knowledge. Human approval
is required before a recipe enters the trusted library.

Keep software-code licenses separate from rights for media assets.

## Status

These are accepted planning constraints. No decisions about a canonical
production specification, engine selection, framework, process architecture,
storage, or deployment have been approved.

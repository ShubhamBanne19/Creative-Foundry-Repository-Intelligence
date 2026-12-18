# HyperFrames — Evidence and Source Coverage

**Pinned upstream:** [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes/tree/c2c28794160d0334d085ead940a123a3c7a7db35)
**Commit:** `c2c28794160d0334d085ead940a123a3c7a7db35`
**Local checkout status:** Clean when inspected.
**Independent dossier verification:** Not started.

## Coverage matrix

| Area | Evidence inspected | Coverage | Remaining evidence |
|---|---|---|---|
| Project identity and workspace | Root `README.md`, `package.json`, `bun.lock` presence | Root workspace and package intent | Full lockfile/dependency/license audit |
| Composition model | `packages/core/README.md`, `docs/packages/core.mdx`, Core manifest | Public model/compiler/runtime surfaces and trusted-code warning | Deep type/schema/compiler/runtime walkthrough |
| Engine | `packages/engine/README.md`, engine manifest, `src/index.ts`, `src/config.ts`, `src/configRoles.ts`, `services/systemMemory.ts`, selected config tests | Public exports, selected config/resource behavior, documented seek protocol | Full browser, capture, network, encoder, and lifecycle source/test audit |
| Producer | Producer README/manifest, `src/index.ts`, `src/services/renderOrchestrator.ts`, `render/capturePlan.ts`, `render/captureCost.ts`, `src/server.ts`, `services/fileServer.ts` | API shape, stage names, capture plans, selected service controls | Full stage trace and all render/server failure paths |
| CLI | CLI README, CLI manifest, `docs/developers/cli.mdx`, `docs/packages/cli.mdx` | Command groups, JSON contract exists and has exceptions, runtime floor | Each command handler, JSON schema, process ownership tests |
| Studio | `packages/studio/README.md`, `docs/packages/studio.mdx` | Public UI/export intent and integration model | UI internals, persistence, browser state, manual acceptance tests |
| Studio server | README and `docs/packages/studio-server.mdx` | Adapter, origin behavior, backups, large file delivery docs | Full route/mutation implementation and security tests |
| Cloud adapters | `docs/packages/aws-lambda.mdx`, `docs/packages/gcp-cloud-run.mdx` | High-level plan/chunk/assemble deployment model | Handler source, IAM, infrastructure, retry and cost behavior |
| QA | Root `CONTRIBUTING.md`, producer test README, package scripts, selected tests | Test commands and golden regression methodology | Test execution, full fixture inventory, coverage and flake data |
| Security | Root `SECURITY.md`, Core docs, producer server/docs, credits | Selected trust boundaries and policy guidance | Independent threat model, code audit, adversarial tests |
| Licensing/provenance | Root `LICENSE`, `CREDITS.md`, CLI manifest | Main license and selected known asset/dependency terms | Full per-package/dependency/catalog/media rights review |
| Agent integration | Root `CLAUDE.md`, plugin docs, quickstart and CLI docs | Skill/plugin/CLI paths and local-vs-remote distinction | MCP schema/auth/data terms and per-agent execution tests |

## Evidence classes

- **Source-checked:** package manifests, selected public entry points,
  configuration, capture-plan type, server middleware, file-server containment
  logic, and representative config tests.
- **Upstream-documented:** many runtime, format, deployment, test, and
  operational claims are drawn from package/docs prose and are explicitly
  identified as such in this dossier.
- **Not verified by execution:** no build, unit/integration test, render, or
  benchmark ran.
- **Not independently audited:** this dossier authoring pass has not been
  adversarially checked against source by a separate reviewer.

## Local validation context

The source checkout was at the pinned SHA and reported clean. On the available
machine, Node.js was `v20.18.1`; Bun was not installed; no
`hyperframes/node_modules` existed. Upstream manifests/docs require Node
`>=22.19.0` and the monorepo workflow uses Bun. Consequently, no upstream tests
were executed and no dependencies were installed.

The Creative Foundry documentation has Markdown link validation, but that is
not validation of HyperFrames itself.

## Dossier chapter state

All 15 requested dossier documents are now present, including the index:

- `README.md`
- `01-TECHNICAL-OVERVIEW.md`
- `02-ARCHITECTURE-DEEP-DIVE.md`
- `03-SOURCE-CODE-WALKTHROUGH.md`
- `04-INSTALLATION-AND-SETUP.md`
- `05-USER-AND-OPERATOR-MANUAL.md`
- `06-CLI-API-AND-CONFIGURATION.md`
- `07-VIDEO-PROCESSING-AND-RENDERING.md`
- `08-TESTING-AND-QUALITY-ASSURANCE.md`
- `09-SECURITY-PERFORMANCE-AND-TROUBLESHOOTING.md`
- `10-DEVELOPER-EXTENSION-GUIDE.md`
- `11-CLAUDE-OPERATIONS.md`
- `12-LICENSING-AND-PROVENANCE.md`
- `13-INVESTIGATION-ROADMAP.md`
- `14-EVIDENCE-AND-SOURCE-COVERAGE.md`

**Important:** document presence is not equivalent to a completed technical
audit. Coverage remains partial. This draft must pass its independent
verification before being called an approved dossier or used as council-ready
evidence.

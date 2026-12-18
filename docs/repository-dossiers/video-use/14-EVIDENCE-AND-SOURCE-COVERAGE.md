# Video Use — Evidence and Source Coverage

**Pinned upstream:** [browser-use/video-use](https://github.com/browser-use/video-use/tree/43cfc566833548093455c9d4a46bd69913b7e552)
**Commit:** `43cfc566833548093455c9d4a46bd69913b7e552`
**Local checkout status:** Clean when inspected.
**Independent dossier verification:** Not started.

## Coverage matrix

| Area | Evidence inspected | Coverage | Remaining evidence |
|---|---|---|---|
| Project identity | Root README, `pyproject.toml`, repository tree | Skill-plus-helper structure and dependencies | Release/version history and maintenance status |
| Agent workflow | `SKILL.md`, `install.md` | Setup, approval instructions, editing steps, output conventions | Host-agent behavior, permission enforcement, delegated-agent context |
| Transcription | `helpers/transcribe.py`, `transcribe_batch.py` | Track selection, audio conversion, Scribe payload, cache naming, batching | API tests, upload limits, retry/cost/retention, cache invalidation |
| Transcript packing | `helpers/pack_transcripts.py` | Phrase grouping and Markdown output logic | Edge-case tests and formal JSON contract |
| Visual inspection | `helpers/timeline_view.py` | Sample frame/audio envelope and transcript labels | Windows fonts, broad media compatibility, end-to-end image tests |
| Grading | `helpers/grade.py` | Presets, sampled auto-grade, output operation | Test coverage, quality evaluation, HDR/color science validation |
| Rendering | `helpers/render.py` | EDL consumption, FPS, segment, concat, subtitle/overlay, loudness flow | Full EDL validation, end-to-end codecs/media tests, recovery and path policy |
| QA | Three `tests/test_render_*.py` modules | 26 focused render tests executed | Transcription, packer, timeline, grading, complete media render, agent workflow |
| Security/privacy | `.env.example`, `.gitignore`, helper source, install/skill docs | Secret storage convention and external upload boundary | Threat model, service terms, path confinement, data retention and isolation |
| Licensing/provenance | Root `LICENSE`, `pyproject.toml`, repository tree | Root MIT license and direct dependencies | Full transitive licenses, static art, font/template/media rights |
| Runtime/setup | `install.md`, `README.md`, Python/FFmpeg availability | Upstream install paths and local tool availability | Windows-specific install and supported platform matrix |

## Validation record

- Pinned source checkout at `43cfc566833548093455c9d4a46bd69913b7e552`;
  worktree was clean during inspection.
- Local Python: 3.13.7. `py_compile` passed for helpers and tests.
- All 26 unit tests pass with `PYTHONIOENCODING=utf-8`.
- Under the default Windows `cp1252` output encoding, one subtitle test errors
  when a Unicode arrow is printed. This is a reproducible platform issue,
  not an upstream change made here.
- FFmpeg and ffprobe were available. No transcription request, real media
  render, or benchmark was run; no dependencies were installed.

## Evidence classes

- **Source-checked:** selected helper implementations, manifests, tests, and
  skill/install instructions listed above.
- **Upstream-documented:** artistic workflow, approval, self-evaluation, and
  quality rules in `SKILL.md`; these are instructions, not automatically
  enforced runtime behavior.
- **Tested locally:** focused render tests and syntax compilation only.
- **Not independently audited:** dossier author claims still require a
  separate reviewer against the pinned source.

## Dossier chapter state

All 15 requested documents are drafted:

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
- `13-IMPROVEMENT-ROADMAP.md`
- `14-EVIDENCE-AND-SOURCE-COVERAGE.md`

Document completeness does not mean source-audit completeness. Coverage is
partial, and this dossier must pass independent verification before it is
considered approved evidence for the architecture council.

# Herk Edit Kit — Video Processing and Rendering

**Evidence snapshot:** `10511e5af86fc47756ea89803b397422e2d89284`

## Transcript-driven editing

The silence tool accepts word-level transcripts and derives delete ranges for
head/tail dead air and pauses exceeding its configured gap threshold. It keeps
a context-sensitive breath around trimmed pauses, writes keep/delete ranges
and a retimed transcript, and can render a cut with an FFmpeg trim/concat
filtergraph.

The mistake workflow is intentionally separate. A candidate finder proposes
stutters, repeats, false starts, and retakes; an operator reviews context and
records approved ranges before the apply tool renders. This reduces the risk
of treating rhetorical repetition as an automatic error.

The EDL review helper can render an HTML page with kept/cut regions and
original/edited players for review. The video-use adapter converts per-source
transcripts through EDL ranges to an output-timeline transcript for
HyperFrames beat checks.

## Composition and rendering

The kit delegates composition playback and rendering to HyperFrames. HTML
composition metadata and registered GSAP timelines provide scene layout and
animation. HyperFrames CLI lint, preview, and render are described as the
primary composition pipeline. The kit's static preflight catches selected
preview-blocking conditions but is not a full HTML parser or renderer.

The motion catalogue includes 406 draft cards across two styles and two scene
templates. Each selected card/template needs project-specific content,
dependencies, timing, and visual inspection. A resource existing in the
catalogue is not evidence that it is render-ready for every use.

## Short-form timing and footage provenance

The short-form plan validator compares captions to retained word timestamps,
checks source-time mapping through EDL keep ranges, checks scene continuity and
frame alignment, and validates visual-event references. The footage validator
requires ledger entries, unique source-scene IDs, content hashes, local assets,
and non-overlapping source intervals for repeated media.

## Limits

No render, A/V sync test on real footage, full card-by-card visual review, or
performance benchmark was run for this dossier. Structural checks cannot
establish creative quality, rights, visible crop quality, or audible join
quality.

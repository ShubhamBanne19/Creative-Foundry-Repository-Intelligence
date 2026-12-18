# Video Use — Improvement Roadmap

**Evidence snapshot:** `43cfc566833548093455c9d4a46bd69913b7e552`
**Status:** Research follow-up list only; not an upstream plan or Creative Foundry design decision.

This list identifies evidence gaps and observed risks in the pinned checkout.
It does not propose modifying the upstream repository or authorize application
implementation.

## Priority 1 — Improve input/state integrity

1. Define and validate a versioned transcript/EDL contract before invoking
   media subprocesses.
2. Bind transcript cache entries to source identity/content and selected audio
   stream; handle duplicate file stems deterministically.
3. Validate source ranges, overlay paths/times, subtitle files, output
   locations, and filter values; report errors before rendering.
4. Clarify API-key precedence and reject empty credentials rather than
   returning an empty key from a discovered `.env`.

## Priority 2 — Cross-platform reliability

1. Make console output safe for Windows encodings or emit ASCII progress text.
2. Add Windows font discovery/fallback and document supported setup.
3. Test path quoting, FFmpeg availability, optional tools, and full render
   behavior across supported operating systems.
4. Add end-to-end tests that create small synthetic media locally and do not
   call paid transcription services.

## Priority 3 — Test pipeline boundaries

- Test transcriber argument construction, timeout/error handling, cache
  behavior, audio-track selection, and redaction of API-key/response data.
- Test transcript packing on empty, malformed, speaker-change, punctuation,
  and silence edge cases.
- Test grading fallbacks, timeline frame extraction, audio-less input, and
  FFmpeg failures.
- Exercise the complete render with mixed-rate, rotated, HDR, missing subtitle,
  transparent overlay, and interruption cases.
- Capture benchmark profiles for large input, batch concurrency, and
  scratch-disk use.

## Priority 4 — Governance and operability

- Document Scribe data handling, user consent, limits, costs, and retention.
- Make confirmation gates and output-root policy enforceable where the skill
  is embedded in a product.
- Record reproducibility metadata and provide cleanup/recovery instructions.
- Complete component and asset license review before selecting reuse targets.

## Exit criteria

Any future adoption decision should be based on verified source, tests, service
terms, and per-asset rights. The independent dossier audit should confirm these
observations before they are treated as accepted findings.

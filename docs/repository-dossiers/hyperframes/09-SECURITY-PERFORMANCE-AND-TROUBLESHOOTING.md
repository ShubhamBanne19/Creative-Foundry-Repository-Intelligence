# HyperFrames — Security, Performance, and Troubleshooting

**Evidence snapshot:** `c2c28794160d0334d085ead940a123a3c7a7db35`
**Status:** Selected controls and resource design inspected; no penetration/security audit or benchmark performed.

## Trust boundaries and security-relevant behavior

### Authored composition code

Core documentation explicitly treats generated styles and raw animation/script
inputs as trusted code. HTML escaping is not a sandbox. Untrusted compositions
need an appropriately isolated execution environment and must not run on a
privileged origin.

### Render service

The producer server documents:

- bearer-token authentication for `createProducerApp`/`startServer` routes
  except health; `startServer` creates a token if none is supplied and uses
  loopback by default;
- refusal to bind a non-loopback address without an explicit token;
- browser host/origin checks;
- project, entry-file, render-output, and debug-path confinement in the public
  app by default;
- a lower-level `createRenderHandlers` factory that checks no caller and must
  be mounted behind host authentication.

These are source/documentation controls, not evidence that every host
integration configures them correctly. Review the actual deployment settings.

### Project file server and paths

The producer file server checks path containment under project/compiled roots,
rejects traversal outside them, filters private project paths, and applies
content-type protections. Studio API writes use same-origin/allowed-host
checks; the server documents backups before source mutation. The precise
exposure depends on how an operator binds and proxies local services.

### Network access and downloads

Local render pages are not automatically restricted to public internet
addresses. The producer docs recommend enabling
`PRODUCER_RESTRICT_PAGE_NETWORK=true` when rendering projects from other people.
The cloud adapters enable restrictions by default, refusing private,
loopback, link-local, and IPv6 destinations for page-loaded resources; exceptions
must be configured deliberately. Egress proxies must enforce their own
private-network policy.

The engine documents explicit maximum bytes, time, minimum transfer rate, and
free disk space for remote media downloads. Producer compilation also bounds
remote script/style download counts and time. These controls do not replace
validation of all possible media parsers, codecs, redirect chains, archives,
or caller-supplied URLs.

### Secrets and project data

Producer auth tokens may be supplied through environment/options or generated
to a local token file. Treat tokens, signed URLs, project files, media, logs,
and debug work directories as sensitive. The CLI docs caution that uploading
render diagnostics requires existing consent/privacy checks. A full secrets
handling and retention review remains open.

## Performance and resource behavior

- The engine probes CPU/RAM/cgroup limits where supported and sizes workers.
- Capture calibration can sample representative frames and use p95 capture
  time as a cost signal.
- Low-memory mode is triggered at an effective memory ceiling of `<= 8192
  MiB`; by default it reduces work such as calibration and concurrent capture.
- Browser GPU mode can be software, hardware, or automatic; WebGPU compositions
  have separate requirements.
- Worker concurrency, frame caching, Chrome pools, streaming encode, disk
  capture, and segmented rendering trade time, memory, and scratch storage.
- Remote downloads enforce disk headroom based on in-process active downloads.
  Separate processes require operational disk monitoring as well.

These mechanisms do not establish the performance of this user's Windows
workstation. No render was benchmarked in this investigation. In particular,
the source's 8 GiB low-memory threshold should not be treated as a measured
configuration for a 16 GiB integrated-GPU machine.

## Troubleshooting approach

1. Record pinned CLI/producer/engine versions, Node, Chrome, FFmpeg, GPU mode,
   OS, composition ID, output settings, and whether it is local or distributed.
2. Run `npx hyperframes doctor`; confirm the bundled browser with
   `npx hyperframes browser`.
3. Use `hyperframes lint`/`check` before rendering.
4. Separate compile/probe, asset fetch, browser capture, audio, encoding, and
   assembly failures using stage/error codes and diagnostics.
5. For slow renders, compare preview and render symptoms, profile the page, then
   change one composition cost at a time.
6. Preserve debug artifacts only when needed and treat them as sensitive.
7. For suspected security issues, follow `SECURITY.md` and report privately
   through the stated GitHub Security Advisory process rather than opening a
   public issue.

## Open security/performance questions

- Hostile media/HTML sandboxing guarantees and process/container isolation.
- Full request-limit, output-token lifecycle, proxy, and SSRF test coverage for
  each server factory and cloud adapter.
- Disk quota and cleanup behavior after abrupt process/host termination.
- Benchmarks for this machine, including CPU, memory, GPU, scratch disk, and
  failure recovery.
- Telemetry/log retention and whether sensitive project data can enter them.

# Release readiness progress — 2026-10-10

This is a progress checkpoint, not a release or deployment qualification. Work continues on the registered queue; no release tag has been published.

## Implemented and verified scope

The native service, Spindle custody path and packaged Leptos/WASM console provide scoped queries, local WebAuthn passkeys, scoped human/workload/delegated access and bounded controls. Console build 09 corrects the hosted 200% zoom pagination overflow. Debian build 04 and RPM build 03 have matching 637 common payload files; their native binaries and qualification helpers are byte-identical to build 03. Exact package identities are recorded in the [installation checkpoint](Experiment-formal-installation-release-run-01).

The bounded native metadata cache repair preserves independent query answers; its measurements and earlier failures are in the [cache investigation](Experiment-benchmarks-scoped-evidence-cache-run-01). Against exact Debian04/UI09 and RPM03, production million-row Segment seed1 (`release-query-segment-seed1-successor-02`) exited 0 in 573.940 seconds: all 200 independent oracle verdicts and all eight gates passed. Maximum p99 was 504.340 ms before restart and 447.509 ms after; native high-water memory was 82,428 KiB. Actual UI body completions advanced in both phases with zero status/transport failures, immutable identities held, and owned cleanup completed. Seed2 is still grading at this publication; seed3 and the Journal cell have not run on this pair. These results are specific to this candidate and are not inherited by its successor.

New enrollment now requests resident credentials while retaining required user verification. Commit `829babe` passed its two targeted native option regressions (exit 0); actual resident-key browser acceptance and the successor Debian05/RPM04 pair remain pending. Existing nonresident credentials remain usable through principal-ID sign-in. Virtual authenticator capability alone does not establish resident enrollment. The [Firefox causal diagnostics](Firefox-virtual-passkey-diagnostics-2026-10-10) retain two failed login diagnostics and a passing 127-check finite CTAP2.1 run; standalone, physical-device and resident coverage remain separate.

## Current campaigns and CI

`production-soak-full-03` remains active on exact Debian04/UI09 and RPM03, under its frozen inputs, 6 GiB cap and original 7,200-second invocation deadline. A read-only browser witness crossed a real passkey refresh and observed visible, connected polling with increasing body completions and zero failures. No full-soak result is available yet. The final resident-auth candidate has a fresh soak and three serial 30-minute outage seeds queued; earlier interrupted attempts remain preserved in the [production campaign checkpoint](Experiment-benchmarks-production-access-campaign-run-01).

[Hosted CI run 38072930139](https://github.com/kmosoti/FabricO11y/actions/runs/38072930139) at `8597c42` completed successfully: all 20 enabled fast receipts, dependency policy, WASM/build, packaging and actual Chrome checks passed. Firefox shell checks passed; they do not establish its full authenticated workflow. Bun CI/hooks remain disabled. The newer CI invocation at `414fb29` is in progress as reported by the release coordinator; no result is claimed for it. Hosted CI does not replace the longer exact-package browser, installed-system or service campaigns.

## Remaining work and evidence boundary

The queue retains final-candidate resident browser acceptance, full R2, all three outage seeds, all four fresh query cells, remaining main/pressure cells, installed/cross-family checks and final source/CI consolidation. Each cell must satisfy its original registered gates and resource admission; a smoke, interruption or historical pass is not a substitute. Raw telemetry, credentials and private keys stay in controlled local evidence. Wiki reports publish bounded results and provenance, not private artifacts.

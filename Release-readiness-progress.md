# Release readiness progress

## Integration checkpoint — 2026-10-11

Console #29 and security specification #30 were merged into main `225b165`.
Historical qualification #26 is closed with its unique evidence and branch
preserved. Security implementation #31 is now merged into main `6a3b9c9`;
no open PR remains at this checkpoint.
[Issue 32](https://github.com/kmosoti/FabricO11y/issues/32) owns the finite
B1–B13 release queue. The [integration review](Release-integration-review)
records the native-browser 429, mutation timeouts, Cargo artifact-path failure,
prospective fixes and the passing 144-assertion finite browser trial.

Historical head `1777e66` passed fast/focused workflows, but extended mutation
testing timed out and the remaining workflow was canceled after that failure.
Successor `ed4b95c` completed local checks and all three matching hosted workflows.
Downloaded artifacts passed independent validation: 20 fast checks, ten extended
checks and 26 focused security regressions. Actual merge `6a3b9c9` has the tested
tree `61f2d7a059633e145f011b1c62c1871811b5730d`, preserving separate policy commits.
Issue 32 B9 is complete; the exact-package/deployment acceptance queue remains.
The [agent execution review](Agent-execution-review)
records repeated repair causes and a proposed Codex CLI optimization comparison.
No new release or deployment qualification is claimed. Older sections below
retain their original candidate identities and are historical checkpoints.

This is a progress checkpoint, not a release or deployment qualification. Work continues on the registered queue; no release tag has been published.

## Historical console and package candidate

The native service, Spindle custody path and packaged Leptos/WASM console provide scoped queries, local WebAuthn passkeys, scoped human/workload/delegated access and bounded controls. Console build 09 corrects the hosted 200% zoom pagination overflow. Debian build 04 and RPM build 03 have matching 637 common payload files; their native binaries and qualification helpers are byte-identical to build 03. Exact package identities are recorded in the [installation checkpoint](Experiment-formal-installation-release-run-01).

The bounded native metadata cache repair preserves independent query answers; its measurements and earlier failures are in the [cache investigation](Experiment-benchmarks-scoped-evidence-cache-run-01). Against exact Debian04/UI09 and RPM03, production million-row Segment seed1 (`release-query-segment-seed1-successor-02`) exited 0 in 573.940 seconds: all 200 independent oracle verdicts and all eight gates passed. Maximum p99 was 504.340 ms before restart and 447.509 ms after; native high-water memory was 82,428 KiB. Actual UI body completions advanced in both phases with zero status/transport failures, immutable identities held, and owned cleanup completed. Segment seed2 (`release-query-segment-seed2-successor-02`) subsequently exited 0 in 614.656 seconds: all 200 independent oracle verdicts and all eight gates passed. Maximum p99 was 422.441 ms before restart and 507.557 ms after; native high-water memory was 84,444 KiB. Actual UI body completions advanced 1→5 and 6→10 with zero failures, immutable identities held, and cleanup completed. Seed3 and the Journal cell have not run on this pair. These results are specific to this candidate and are not inherited by its successor.

New enrollment now requests resident credentials while retaining required user verification. Commit `829babe` passed its two targeted native option regressions (exit 0); actual resident-key browser acceptance and the successor Debian05/RPM04 pair remain pending. Existing nonresident credentials remain usable through principal-ID sign-in. Virtual authenticator capability alone does not establish resident enrollment. The [Firefox causal diagnostics](Firefox-virtual-passkey-diagnostics-2026-10-10) retain two failed login diagnostics and a passing 127-check finite CTAP2.1 run; standalone, physical-device and resident coverage remain separate.

## Historical campaigns and CI

`production-soak-full-03` subsequently failed after 1,587.618 seconds, before full-soak completion, on exact Debian04/UI09 and RPM03. Its aggregate allocated-byte disk probe failed closed when two concurrent rootless package-builder directories denied traversal. The UI polling prerequisite passed; inputs and harness remained immutable, pre/post freeze checks exited 0, and all owned cleanup completed. The trial is failed, not qualified; its original ledgers and failure state remain preserved. A read-only browser witness crossed a real passkey refresh and observed visible, connected polling with increasing body completions and zero failures. No full-soak result is available yet. The final resident-auth candidate has a fresh soak and three serial 30-minute outage seeds queued; earlier interrupted attempts remain preserved in the [production campaign checkpoint](Experiment-benchmarks-production-access-campaign-run-01).

[Hosted CI run 38072930139](https://github.com/kmosoti/FabricO11y/actions/runs/38072930139) at `8597c42` completed successfully: all 20 enabled fast receipts, dependency policy, WASM/build, packaging and actual Chrome checks passed. Firefox shell checks passed; they do not establish its full authenticated workflow. Bun CI/hooks remain disabled. The newer CI invocation at `414fb29` is in progress as reported by the release coordinator; no result is claimed for it. Hosted CI does not replace the longer exact-package browser, installed-system or service campaigns.

## Acceptance evidence boundary

The queue retains final-candidate resident browser acceptance, full R2, all three outage seeds, all four fresh query cells, remaining main/pressure cells, installed/cross-family checks and final source/CI consolidation. Each cell must satisfy its original registered gates and resource admission; a smoke, interruption or historical pass is not a substitute. Raw telemetry, credentials and private keys stay in controlled local evidence. Wiki reports publish bounded results and provenance, not private artifacts.

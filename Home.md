# FabricO11y research

Research, experiment results and engineering observations for FabricO11y, a Rust
telemetry system that collects, durably forwards, retains and queries Linux logs,
metrics and traces.

For versioned product documentation, executable checks, and roadmap links, see
[Features and verification](Features-and-verification).

- [Release effort and hallucination safeguards](Release-engineering-retrospective): published alpha outcome, retained product/harness failures, evidence boundaries and proposed improvements for the next release.

- [Rust engineering integration — run 01](Experiment-formal-rust-engineering-integration-results-01): combined custody/tooling verification, failure correction, preserved histories and remaining Python work.
- [Rust CI tooling migration](Experiment-formal-rust-ci-tooling-migration-results-01): Cargo installation, receipt validation and browser defect grading, with preserved contracts and deliberate defect controls.
- [Coordination prompt screen](Experiment-formal-coordination-prompt-screen-01): an inconclusive two-generation screen, retained instruction failure and generated defect.
- [Custody and coordination continuation](Experiment-formal-primitive-composition-results-01#coordination-and-rust-continuation-2026-10-20): pinned native caller, original evidence joins, named-agent work and limits.

- [Console models and interface](Console-model-and-interface-run-01): bounded UI algorithms, art direction, browser checks and dependency findings.
- [Research overview](Research-overview): what the experiments have yielded.
- [Release integration review](Release-integration-review): merged progress, archived qualification evidence and current release blockers.
- [Agent execution review](Agent-execution-review): observed churn, Codex CLI preparation and a proposed comparison with unchanged verification gates.
- [Research and experiment index](Index): individual investigations and results.
- [Evidence policy](Evidence-policy): provenance, interpretation and raw archives.
- [Migration inventory](Migration-inventory): source-to-wiki mapping and exclusions.
- [Product and source repository](https://github.com/kmosoti/FabricO11y): operator
  instructions, architecture, release plan and executable verification.

Reports retain their historical workload, revision and outcome. No release tag
or new deployment qualification is implied by moving a report to this wiki.

[Supplemental historical research inventory](Supplemental-research-migration-2026-10-10) records 21 additional reviewed historical bodies and the controlled raw-archive boundary.

## Finite release checkpoints — 2026-10-10

- [Experiment-formal-installation-release-run-01](Experiment-formal-installation-release-run-01)
- [Experiment-benchmarks-scoped-evidence-cache-run-01](Experiment-benchmarks-scoped-evidence-cache-run-01)
- [Experiment-benchmarks-production-access-campaign-run-01](Experiment-benchmarks-production-access-campaign-run-01)

- [October 2026 release readiness progress](Release-readiness-progress): exact candidate checks, active campaigns and remaining work.
- [Firefox virtual passkey diagnostics](Firefox-virtual-passkey-diagnostics-2026-10-10): retained failures and finite CTAP2.1 discrimination.

## Frozen candidate checkpoint — 2026-10-12

- [Installation campaign run 02](Experiment-formal-installation-release-run-02): failed Debian candidate upgrade, isolated hardening/log-opening conflict, retained reproduction and owner decision pending. Epic #33 supersedes #32; no release acceptance is claimed.

## Service-opening repair — 2026-10-12

- [Service-compatible log opening run 01](Experiment-formal-service-log-opening-run-01): owner-authorized repair, deterministic before/after syscall regression, 20 passing fast checks and retained failures; new exact-package acceptance remains pending.

## Replacement package acceptance — 2026-10-12

- [Installation run 03](Experiment-formal-installation-release-run-03): exact replacement baseline/lifecycle cells and all six package controls completed; #42 and later acceptance remains open. Previous failure checkpoints retain their original outcomes.

## Console command prerequisite — 2026-10-12

- [Command admission run 01](Experiment-formal-console-command-admission-run-01): preserved native HTTP 429, independent schedule regression and passing repaired smoke on unchanged exact packages; full #42 remains open.

- [Fixed-query caller prerequisites](Experiment-formal-query-caller-run-01): retained admission/corpus failures, independent controls and fresh disposable smoke on unchanged packages.

## Superseded candidate service shakedown — 2026-10-12

- [Service and fixed-query run 03](Experiment-formal-release-service-query-run-03): six main and four full query cells completed on historical `a5dbda7a` packages. Owner requires a new candidate for reproducible console icons; these results do not count in its release ledger and #42 stays open.

- [Fresh candidate artifact build plan](Experiment-formal-candidate-artifact-build-plan-01): prospective commands for frozen `8fb6f41`, independent console builds and dist diff exit 0; remaining guarded cleanup, DEB and canonical-receipt RPM commands are prospective.

## Fresh artifact and harness checkpoint — 2026-10-13

[October 2026 readiness progress](Release-readiness-progress) records completed reproducible8fb6f41 artifacts, bounded harness source evidence and the still-open native acceptance queue. [Custody source results](Experiment-formal-custody-reader-source-results-03), [browser oracle source results](Experiment-formal-browser-session-source-results-01), and [transition source results](Experiment-formal-soak-transition-source-results-03) retain exact commands, failures and cleanup. None is native release qualification; no tag or publication occurred.

- [Delegated browser source counterexamples](Experiment-formal-browser-delegated-registration-source-results-01): thirteen registered methods, real finite child cleanup, mocked cgroups and preserved failures; production and native acceptance remain pending.

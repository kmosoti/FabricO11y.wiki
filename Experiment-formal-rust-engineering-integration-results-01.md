# Rust engineering integration — run 01

[PR105](https://github.com/kmosoti/FabricO11y/pull/105) merged the combined engineering changes into main at `4da3cb711a4ec4e1f25cc422a948ea9bb309fde1` after final-head verification. The tested branch head was `876ceb0c5e2878ee2cba58b1da34bfd24f0d6845`, based on main `f001175ff4006e2f95294458ce36f4f089d3be7d`. GitHub test-merge `4126a333bf02321d8233010eb74344495078e5e0` and the merged main tree were read back. Alpha/package acceptance remains owner-paused in #59; this is engineering evidence only.

## Scope and preserved history

The integration branch `milestone/rust-engineering-integration` combines PR #102 at `d3b23881ed61f9298c20f54c6eca344598159f51`, PR #103 at `220849fe0d08fc37c9f4386af7a795c028b6ecbf`, and PR #104 at `1ac7efd1b475661ae88156b63c0ccb024409c109`. Merge commits preserve their published histories and keep oracle, protocol and verification-policy changes separate.

The custody capture path passes pinned original capture bytes through the Rust bounded artifact reader and reuses the existing projection and cutoff checks. Three distinct Rust commands replace Python CI entrypoints: `install-tool` for pinned Cargo tools, `verify-receipts` for verification receipts, and `check-browser-defect` for registered browser-defect evidence. Resource containment and independent Python product oracles remain.

## Coverage failure and correction

Hosted extended `coverage-report` for PR head `a2b39fc13c2bdd5887a5d09dd706e4b1126a5a7c`, executed at GitHub test-merge `3809615653899e39cbbca8bdb303b350df953b8d`, failed with exit 101. A process-wide `RLIMIT_FSIZE=65536` intended to bound helper output also limited LLVM `.profraw` files; instrumented custody helpers received `SIGXFSZ` (exit -25), and three capture attempts failed. The local failure observation is retained in `results/rust-engineering-integration-01/coverage-red-observation.json`; hosted logs and receipts are under `hosted-failure/` in that record directory. An independent local red reproduction is retained.

The correction drains stdout and stderr concurrently through bounded pipes, terminates the process group before reaping its leader, preserves exit status, and leaves file-size limits off LLVM's profile output. The first focused run failed at setup because the fixture helper variable was absent; that failure is retained. The corrected run `rust-integration-coverage-fix-03` passed 155 instrumented adapter tests and LLVM profile merge exited 0. Eight boundary controls cover exact-limit output, stdout/stderr overflow, concurrent stream growth, nonzero exit, timeout, quiet descendants and an independent side file. Negative controls observed the former transport failing the side-file and quiet-child cases. Counterexamples were registered in the separate trust-boundary commit `876ceb0`.

## Final executable evidence

The contained local command `cargo xtask checks --profile fast --light-workers 2` completed at `876ceb0c5e2878ee2cba58b1da34bfd24f0d6845` with exit 0; same-source receipt verification and documentation checks also completed. The full profile includes 20 registered checks. Raw result: `rust-integration-fast-02`; receipts: `results/rust-engineering-integration-01/fast-receipts-02`; helper and source bundle: `results/rust-engineering-integration-01/artifacts-876ceb0`. Containment stopped successfully. These results establish engineering checks, not product acceptance.

Final-head hosted checks:

- [shards (semantic)](https://github.com/kmosoti/FabricO11y/actions/runs/39466716222/job/118779897887): success.
- [security-regressions](https://github.com/kmosoti/FabricO11y/actions/runs/39466716132/job/118779896412): success.
- [fast-checks](https://github.com/kmosoti/FabricO11y/actions/runs/39466716106/job/118779895749): success.
- [shards (remaining)](https://github.com/kmosoti/FabricO11y/actions/runs/39466716222/job/118779897359): success.
- [extended](https://github.com/kmosoti/FabricO11y/actions/runs/39466716222/job/118794921391): success.

The final `cargo llvm-cov --workspace --locked --summary-only` receipt binds
test-merge `4126a333bf02321d8233010eb74344495078e5e0` and records exit 0.
The earlier `346b4d1` hosted run was superseded by a documentation update:
its canceled shards remain canceled, and its collector correctly refused them.
The retained log is `superseded-extended-failure.log`; it is not passing evidence.

## Resource cleanup and remaining Python

The final cleanup receipt records `completed`; test/coverage scratch and failure evidence were archived and compared, then the listed owned caches, dependencies and scratch were removed. All local checks used the DATA containment launcher with 16 GiB memory high, 20 GiB maximum, no swap and a 30-minute deadline. The final run observed 6589403136 bytes peak memory and 597.954 seconds elapsed. Its log SHA-256 is `401a2a7005a6814c5d7c9b9388eac41f2d012d20b2be9c3fd2c1a6583534a2b2` and resource receipt SHA-256 is `e14e73096ab8bf9be1ed0f94c92abd7dc30257a83f3eb8070000c3920f0c0236`. Raw driver receipts retain historical X212 scope boilerplate; these runs earn no X212 acceptance credit. The final Python inventory is revision-bound: `f001175ff4006e2f95294458ce36f4f089d3be7d` has 240 tracked Python files / 44140 lines; `876ceb0c5e2878ee2cba58b1da34bfd24f0d6845` has 239 files / 45044 lines. This is not full Python removal. The containment bootstrap, independent product oracles and other harness consumers remain outside this migration.

## Coordination and limits

Named Luna low workers were Iris (bounded transport), Theo (independent boundary controls), Mira (documentation/evidence) and Leo (remaining-tool inventory). Vera used GPT-6.1 Sol high for separate source-review batches. Review caught successful-parent descendant leakage, an incorrect test return-type assumption and unsafe numeric-PID fixture cleanup; the coordinator corrected and verified them before publication. Earlier documentation drafts also contained compressed commit-ID and command-description mistakes. These are observed coordination corrections, not a measured comparison of model effectiveness. Keep narrow file ownership, explicit return contracts, exact PR-to-commit mappings and final-source receipt bindings. Static review does not replace executable gates. The earlier emotion prompt screen remains inconclusive and adds no causal evidence.

No native package capture, deployment qualification, release or tag was run. The owner's Alpha/package acceptance pause and existing admission requirements remain in force.

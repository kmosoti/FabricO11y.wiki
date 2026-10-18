# Console product-source provenance: finite engineering results

Recorded 2026-10-18. **Alpha acceptance remains owner-paused.** These are bounded engineering controls and registered measurements, not browser acceptance, release qualification or an optimality certificate. The final local fast profile, both receipt validators and documentation checks subsequently passed at `1f6a33215429b9ee3d7a9479f9abb2ea3462fc59`; current-head required hosted checks remain pending (see final integration below). No product package was rebuilt or refrozen; independent Python delivery, query and rate oracles are unchanged.

## Problem and retained source authorities

Chrome baseline-02 at harness `e08caaaa5d48106030b03bb08b6ec2d03f585f5d` stopped before browser launch: the console stager compared a frozen product receipt against the newer harness checkout's Cargo.lock. The receipt pin is `5fd251faa4c5145a4813bdb8e3c8a56812d5e52887c8e040101440aa891d0c13`; product checkout `e078ba23b543126011a2136dd1f7e98ca65370eb` retains Cargo.lock `1bec3939e821e84d60dd4a5b532e6f2acabaee309ee46aee68c5f16532c2496e`. Harness Cargo.lock was `cf5160aab5c004c5b98c1f9bd8a7d28699ad01b89790fb7c3f2ebe830a61efcd`. The failed browser attempt and its stop/failure evidence remain intact; no browser result is credited.

The [prospective protocol](https://github.com/kmosoti/FabricO11y/blob/709fdaf5713108cf6f19648db1f202170e35c370/docs/experiments/formal/console-provenance-protocol.md) preceded implementation and registers the controls and measurement boundaries. The [Rust primitive](https://github.com/kmosoti/FabricO11y/blob/76d9f2bcbaec6d0248ed74b58fb1641eb435a55f/xtask/src/console_source.rs) takes independently pinned product root, exact commit, build root and receipt digest. It retains bounded full-byte hashing, descriptor-relative no-follow file admission, tracked-source checks, bounded Git subprocesses and before/after source identities. The receipt's `source` field is not authority. Default development staging still checks its current checkout and refuses stale builds.

The [legacy adapter](https://github.com/kmosoti/FabricO11y/blob/76d9f2bcbaec6d0248ed74b58fb1641eb435a55f/tools/packaging/stage_console.py) requires a caller-pinned native helper snapshot and owned effects callback for explicit packaged mode. It retains asset inventory, PNG and 8MiB budget checks, bounds the receipt before parsing/helper invocation and each asset before verification, and writes the retained verified bytes without reopening input assets. The browser uses its existing owned process boundary; no new Python process supervisor was introduced.

## Observed progression and failures retained

All paths below are relative to the mounted DATA root `/run/media/kmosoti/data/FabricO11y`. Commands, raw logs, per-run resource receipts, source/driver hashes and actual stop states are archived under `results/console-source-controls-01`. Passing subsets retain their own revision attribution.

| Record | Source | Actual outcome | Final whole-stop UTC |
|---|---|---|---|
| X310 existing stager RED | `dae9270001613cdb883be8c6413db4d590bed341` | exit1; exact different source: Cargo.lock; destination absent | 2026-10-18T05:59:36.092072+00:00 |
| X311 primitive controls | `b30430e5436614de55e5685a75baab5236294b39` | exit0;9 passed | 2026-10-18T06:02:30.117221+00:00 |
| X312 skipped-source-hash mutant | `ab7fef00237eb9a1cacc8a20e2c14ebcc599b922` | exit101; exactly1 named corruption assertion failed,8 filtered | 2026-10-18T06:03:42.750820+00:00 |
| X313 diagnostic debug measurement | `607e041de2b4b93ebeae3dcad72ee413375084c7` | exit0;35 observations0; not optimized comparison | 2026-10-18T06:05:53.270989+00:00 |
| X314 optimized repeat | `709fdaf5713108cf6f19648db1f202170e35c370` | exit0;35 observations0 | 2026-10-18T06:07:42.368669+00:00 |
| X315 adapter fixture failures | `87a60a7d6650f423a4ba9bf9fdc0c41e7555348b` | exit101; primitive9 passed; adapter3 passed2 failed; subsequent gates not run | 2026-10-18T06:13:52.355020+00:00 |
| X316 focused subset | `babd209245980b9bd41016cb5958ec2a4c2b804b` | all focused commands0;9 primitive+6 adapter+1 health;18 packaging+18 bridge+74 UI | 2026-10-18T06:18:08.615763+00:00 |
| X317 two defect regressions | `d27005875005e107829899307c2a1620a8eb9f51` | exit101; exactly6 passed2 named failures | 2026-10-18T06:21:40.056650+00:00 |
| X318 corrected focused controls | `76d9f2bcbaec6d0248ed74b58fb1641eb435a55f` | all focused commands0;9 primitive+8 adapter+1 health;18 packaging+18 bridge+74 UI;Clippy0 | 2026-10-18T06:24:44.592400+00:00 |

X312 changes exactly one source-hash read to a no-op. The existing control commits corrupt product source and pins that new clean commit, so the clean-source guard cannot mask the omitted receipt digest comparison. Compilation succeeded; `committed_source_corruption_is_rejected_by_the_receipt_hash_control` failed at `assert!(!rejected.status.success())`, detecting acceptance of corrupted source. Its isolated worktree, private target and failure fixture `scratch/console-source-979603-0` remain retained. An ordinary failed exit101 remains a failed test run; only this named outcome supports defect-detection credit.

X315 preserved two fixture problems: missing browser-module import path and an obsolete expected diagnostic string. They were corrected in a separate test-only commit; no rejection outcome was weakened. The original failed fixture and log remain archived.

X317 then independently exposed two production defects: actual browser identity AST raised `KeyError: console_source_helper`; actual staging copied bytes changed after verification rather than the verified body. Both named regressions failed, other6 passed, and compilation succeeded. Fixtures `scratch/console-source-adapter-988884-12` and `-13` remain retained. Two small production corrections changed final identity roles to the recorded immutable snapshot map and staged only retained verified asset bytes. The unchanged regressions pass in X318.

The executed adapter tests require the named wrong root/commit/helper and receipt pin, forged helper-report identity, receipt race, oversized receipt, missing/unlisted/modified/symlinked asset, PNG metadata, boolean size, declared aggregate budget and sparse oversized-asset refusals. They also verify default stale-source refusal and successful explicitly pinned staging. Child diagnostic assertions execute inside the Rust tests; successful child outputs are not individually published as independent acceptance receipts. The callback process-ownership control is source/AST coverage only; fixture adapters execute an injected callback and actual native CLI. No actual packaged browser or real owned callback lifecycle was exercised by these controls.

## Registered measurement

X313's debug result is preserved as diagnostic: median Python/Rust wall milliseconds were25.410781/16.283152 for17 sources and32.801081/72.524082 for512 sources. It is not adoption performance evidence against optimized hashlib.

Before X314, a separate prospective protocol amendment required optimized Rust, changing only build profile and fresh output. Source implementation, corpus construction, host, seven alternating pairs and measurement method stayed fixed. `git diff` confirms the measured Rust verifier, shared file reader and measurement example bytes at709fdaf equal those at current76d9f2b; later adapter fixes are outside this hash-loop comparison.

| Warm corpus | Files / source bytes | Python median wall ms | Release Rust median wall ms | Python / Rust maximum RSS KiB |
|---|---:|---:|---:|---:|
| Canonical product |17 /268836|23.466608|3.247566|15980 /3528|
| Deterministic synthetic |512 /1048576|32.792373|20.129424|16164 /4720|

Seven additional complete native canonical CLI observations include Git/provenance work: median19.855039ms, maximum7492KiB RSS. These are reported separately, not compared to a Python hash-only loop. GNU time median CPU seconds were canonical Python0.01/Rust0.00, synthetic0.02/0.01, complete CLI0.01; its coarse resolution cannot establish zero CPU cost. All35 subprocess observations exited0 with matching counts/digests. Process startup is included; corpus construction, compilation and driver aggregation are excluded from paired durations. Filesystem metadata is warm and these are small fixtures; Rust also applies stricter file-admission semantics. No whole-browser, full-profile, GPU or universal performance conclusion follows. No further provider/backend/parameter tuning was run.

Hardware/tool/version observations are archived in `results/console-source-controls-01/x313-machine-input-pins-01.json`. Both debug and release ELFs were copied to immutable mode0500 archives with SHA-256 manifests before any overwrite. X314 records all17 actual product file hashes, which matched the same original receipt before and after execution. Raw35 argv/stdout/stderr/GNU-time/exit observations are in the measurement JSON; each pair alternates Python/Rust order.

## Actual commands and custody

Common contained source-driver invocations preserve exact inner argv in their JSON. Every project command ran under `python3 tools/resource_group.py -- ...`, default16GiB high/20GiB max, no swap,1800s deadline, with strict whole-DATA namespace census and full reservations. Formatter1GiB; targeted tests/build/Clippy2GiB; measurement1GiB. Rust used the retained1.99 toolchain explicitly and private inner DATA targets; mutant and production targets are separate. No uncapped or shared mutant-target fallback occurred.

Actual command families:

```text
python3 tools/resource_group.py -- python3 -B tools/packaging/stage_console.py DATA/results/console-replacement-tls-01-a DATA/results/console-source-controls-01/red-console-stage
cargo test -p xtask --test console_source -- --test-threads=1
cargo test -p xtask --test console_source committed_source_corruption_is_rejected_by_the_receipt_hash_control -- --exact --test-threads=1
cargo build --offline --release -p xtask --bin xtask --example console_source_measure
TARGET/release/examples/console_source_measure PRODUCT_ROOT BUILD_RECEIPT e078ba23b543126011a2136dd1f7e98ca65370eb TARGET/release/xtask NEW_OUTPUT
cargo test --offline -p xtask --test console_source_adapter -- --test-threads=1
cargo test --offline -p xtask --test console_source --test console_source_adapter --test live_browser_health -- --test-threads=1
python3 -B tools/packaging/test_packaging.py
env PYTHONPATH=tools/qualification:tools/ci:tools/ui python3 -B -m unittest -v test_console_bridge test_console_bridge_smoke test_release_runtime
env PYTHONPATH=tools/ui:tools/qualification:tools python3 -B -m unittest discover -v -s tools/ui -p test_*.py
cargo clippy --offline -p xtask --all-targets --all-features -- -D warnings
```

`DATA` expands to the mounted root above; `TARGET` is `DATA/scratch/console-source-measure-target-01`, `PRODUCT_ROOT` is `DATA/scratch/candidate-build-replacement-tls-01-a`, `BUILD_RECEIPT` is `DATA/results/console-replacement-tls-01-a/build.json`, and optimized `NEW_OUTPUT` is `DATA/results/console-source-measurements-01/run-release-01`. Exact absolute argv and environment pins are in each plan/outer record, including the debug-profile command. Format mutations were separately recorded, reviewed and committed before clean-source tests; they are not test passes. The first X311 source guard refused an earlier source pin before workload after a protocol commit crossed setup; that refusal is retained without workload credit.

Successful fixture scratch was removed by existing cleanup paths. Failed fixtures, failed outer evidence, original source trees and isolated mutant target remain intentionally preserved. Every launched run above has a confirmed whole-service stop; no project unit remains active. Full fast, current-head required hosted checks and alpha acceptance remain pending. This page closes only this finite reporting checkpoint.

Primary aggregate hashes (DATA-local evidence archive):

| Record | SHA-256 |
|---|---|
| `results/console-source-controls-01/red-stager-actual-01.json` | `c450363b289e0448bdba332245feb3f4b46a70ee760f9cde14db566c65ba504a` |
| `results/console-source-controls-01/x311-actual-results-01.json` | `b734403cd6ac2c05bebb20d8fb8677ca9160e4f157f34629d4ea3a4489682edf` |
| `results/console-source-controls-01/x312-actual-results-01.json` | `8702ca23daa4c59e89889629734d9a71f79236563470a193fa9e94ea6fe5e975` |
| `results/console-source-controls-01/x313-actual-results-01.json` | `fe07f998305bc118900454af5856168105e7d005f7b84d2977fff4db38f33298` |
| `results/console-source-controls-01/x314-actual-results-01.json` | `62be7d654c009847e0b2937cbb29ddabde342458f9e3bc0490330228c5d4fe6b` |
| `results/console-source-controls-01/x315-actual-results-01.json` | `dcc4009ce6b1b707694f7a5545502cb4744b94b9bcbbfe575f7d91c376a852f0` |
| `results/console-source-controls-01/x316-actual-results-01.json` | `71bfc2beb4ad758ab63eb22802b7ec356888bb90397dcdaead66a5b66586f239` |
| `results/console-source-controls-01/x317-actual-results-01.json` | `68ab05d7ec544d5857d1cbcf551be2672488e2f3938d104284a6615a900c30b3` |
| `results/console-source-controls-01/x318-actual-results-01.json` | `59990d4b0b4146fc69d8c55daaca1b266eb3a12cc9444410c030fdc55fad0e45` |
| `results/console-source-measurements-01/run-01/measurement.json` | `82653559a9975398fb03a5a97c5a53cbd09198c167bdf462d7af5304a75381c2` |
| `results/console-source-measurements-01/run-release-01/measurement.json` | `ab08591396d5946e1f92181e768bbee3929a7b266a9820b87c3f2f96ee1ee2bc` |

## Final local integration: interruption, custody and bounded build

The initial X319 full-fast attempt at `c5295a65a020195b4eb867747a98f938aac81e30` was **interrupted2**, not passed. Its strict periodic census reached96,394,987,761 bytes during WASM compilation after18 stdout-reported passing gates. The original12GiB reservation had been admitted from81,445,731,031 bytes; it did not guarantee the actual footprint. The existing guard stopped its exact owned service, whole-stop confirmed at2026-10-18T06:36:48.824534Z. The incomplete canonical marker and79 staged raw files (218328 bytes) remain archived and readback-hashed. Validators/docs were not run on that interrupted prefix, and no prefix was credited as a complete profile.

Root reviewed exact cache-only cleanup plans before deletion. Nine completed private targets were removed only after86 unique linked ELF bodies had been archived and each decompressed blob readback-hashed. Then the interrupted private production target's232 linked paths/164 unique executable/shared-object ELF bodies were archived and readback-verified; checker and all console regression binaries are included. The checked c529 source archive matched Git objects on readback. Raw receipts/logs, meaningful failed fixtures, all frozen0500 artifacts, frozen product/package sources, shared DATA/cargo and acceptance evidence were excluded. Relocatable object files, rlib/rmeta and incremental compiler state were disposable cache. Phase1 cleanup exited0/whole-stop2026-10-18T06:45:13.156027Z; phase2 exited0/whole-stop2026-10-18T06:51:12.929665Z. The post-cleanup strict namespace census was79,627,378,033 bytes, UID/GID0; no storage relocation or threshold relaxation occurred.

A [separate prospective policy commit](https://github.com/kmosoti/FabricO11y/commit/1f6a33215429b9ee3d7a9479f9abb2ea3462fc59) preceded the X320 retry. A fresh private `DATA/scratch/console-source-bounded-target-01` used local dev/test line-table debug information and no incremental storage, explicitly retaining codegen256, opt0, debug assertions and overflow checks. Release/product settings and every registry command/CI configuration remained unchanged. The purpose was a bounded resource correction, not another algorithm/backend experiment or a speedup claim. Cargo's documented line-table mode keeps filename/line backtraces but omits variable/parameter debug info. Raw compiler invocations show `codegen-units=256`, `debuginfo=line-tables-only` and no incremental flag; Cargo omits rustc flags for retained default opt0/assertions-on/overflow-on, while the explicit profile environment is archived. Build-script/dependency overrides remain separately visible in the raw logs.

The exact new environment, inside the launcher, was:

```text
RUSTUP_TOOLCHAIN=1.99.0
CARGO_TARGET_DIR=DATA/scratch/console-source-bounded-target-01
CARGO_PROFILE_DEV_DEBUG=line-tables-only
CARGO_PROFILE_TEST_DEBUG=line-tables-only
CARGO_INCREMENTAL=0
CARGO_PROFILE_DEV_CODEGEN_UNITS=256
CARGO_PROFILE_TEST_CODEGEN_UNITS=256
CARGO_PROFILE_DEV_OPT_LEVEL=0
CARGO_PROFILE_TEST_OPT_LEVEL=0
CARGO_PROFILE_DEV_DEBUG_ASSERTIONS=true
CARGO_PROFILE_TEST_DEBUG_ASSERTIONS=true
CARGO_PROFILE_DEV_OVERFLOW_CHECKS=true
CARGO_PROFILE_TEST_OVERFLOW_CHECKS=true
CARGO_TERM_VERBOSE=true
cargo xtask checks --profile fast --light-workers 2 --receipts DATA/results/console-source-full-gates-01/fast-receipts-02
```

Retained direct Rust1.99 PATH,2 build jobs, default resource limits/noSwap/1800s, full12GiB logical reserve and strict95GB periodic census remained enforced. X320 admitted79,627,402,908+12,884,901,888 bytes. All20 original fast checks actually ran and passed at clean `1f6a33215429b9ee3d7a9479f9abb2ea3462fc59`; light cohort maximum2 workers, heavy checks serial. Maximum scheduled fast DATA was86,404,172,134 bytes. The private target was observed at5,835,373,093 apparent bytes after fast; this is an operational observation, not a controlled cache-footprint or runtime speed comparison with the differently accumulated X319 target.

| Current local gate | Actual exit | Whole-stop UTC |
|---|---:|---|
| `console-source-bounded-fast-01` |0|2026-10-18T07:00:49.028778+00:00|
| `console-source-bounded-native-verify-01` |0|2026-10-18T07:00:58.974045+00:00|
| `console-source-bounded-python-verify-01` |0|2026-10-18T07:01:03.978673+00:00|
| `console-source-bounded-docs-deps-01` |0|2026-10-18T07:01:08.953722+00:00|
| `console-source-bounded-docs-links-01` |0|2026-10-18T07:01:14.866009+00:00|
| `console-source-bounded-docs-checker-01` |0|2026-10-18T07:01:38.741181+00:00|
| `console-source-bounded-docs-hooks-01` |0|2026-10-18T07:01:44.758083+00:00|

After fast0, the native command was `cargo run --locked -p xtask --features verification-sha-openssl -- verify-receipts --profile fast --receipts DATA/results/console-source-full-gates-01/fast-receipts-02` under the same local build environment. The unchanged independent Python command was `python3 -B tools/ci/verify_receipts.py --profile fast --receipts DATA/results/console-source-full-gates-01/fast-receipts-02`. Both completed0 on the same20 current-source receipt/log identities. No running marker remained.

Documentation then ran the frozen Bun install with DATA cache followed by `bun tools/docs/check.mjs`, `bun tools/docs/check.test.mjs` (55/55) and `python3 -B tools/docs/test_hooks.py` (10/10); all0/stopped. Existing wrappers set the pinned Bun path/cache; exact absolute argv appear in the local plan/outer records. Source remained clean before and after every gate; all temporary launcher directories were removed and no project unit remained active at local closeout.

[PR82](https://github.com/kmosoti/FabricO11y/pull/82) publishes exact head1f6a332. All current-head required hosted checks and tested-checkout/merge receipt custody remain pending. These local results are not browser acceptance or full-soak qualification; alpha remains explicitly owner-paused with no automatic restart after CI/merge. No further optional tuning or 200-program rewrite is a prerequisite.

Additional immutable DATA-local records:

| Record | SHA-256 |
|---|---|
| `results/console-source-full-gates-01/x319-interrupted-actual-01.json` | `d1c3e193ea2349ad7d73d55ca4ae92e145bf798d31e3dbef6d7ea46d6e401079` |
| `results/console-source-full-gates-01/interrupted-stage-archive-manifest-01.json` | `2693cdcd6797eea4fe43b90f9187e6158f8cf5b7c2c7b1327bccc1d5f20015d1` |
| `results/console-source-full-gates-01/owned-cache-cleanup-plan-01.json` | `1f4dbee7a94659df513416e0b4faa368ec8dc40491c51d9294a8554b90981549` |
| `results/console-source-full-gates-01/owned-cache-custody-01/completed-private-targets-custody-manifest-01.json` | `f636521613a060a418e416baace57c475f5490946d89695ac154d4a66fc6c2e7` |
| `results/console-source-full-gates-01/owned-cache-custody-01/x319-private-target-custody-manifest-01.json` | `4c6c6535ed08d38d2b91da2e3443502504700c611dbd6418186a5671e20f2200` |
| `results/console-source-full-gates-01/phase1-cleanup-outer-01.json` | `11b434c1dbb8c8ddf3dd468e82e897a818754405c861704c47c269e4ae47a765` |
| `results/console-source-full-gates-01/phase2-cleanup-outer-01.json` | `f911ee189add3e1d60bcb19a6e3c5ba57e3d002adc38e6a097131f477a4d9c4e` |
| `results/console-source-full-gates-01/phase2-post-strict-census-01.json` | `4896b1186104101397dedab14e594649b1664808848815f26db1c95d866c00fa` |
| `results/console-source-full-gates-01/plan-bounded-01.json` | `d21da37f187640b91d118b18808fd440105c066e450a331dcd7b6d40c1cca70d` |
| `results/console-source-full-gates-01/effective-compiler-samples-02.json` | `af9d02bdbd8097aac1d86ca1bebfe9ebbb06eab1491063297bfa66f6ca156c7e` |
| `results/console-source-full-gates-01/x320-actual-terminal-01.json` | `e35264eb71162b46acfda5e2f32f13accfef86ef723f60ef4603a618def7c814` |

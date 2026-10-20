# Rust CI tooling migration — run 01

The owner requested Rust implementations and Python removal wherever behavior
can be preserved. This batch replaces the Cargo tool installer and adopts the
existing Rust receipt verifier in three workflows. It does not migrate the
independent delivery/query/rate/custody oracles or remove the containment
bootstrap. The code branches from live `origin/main`
`f001175ff4006e2f95294458ce36f4f089d3be7d`.
The implementation is published as [draft PR103](https://github.com/kmosoti/FabricO11y/pull/103)
at `220849fe0d08fc37c9f4386af7a795c028b6ecbf`.

The installer retains exact workflow package/version arguments, inherited
`CARGO_HOME`, private DATA scratch, the 2 GiB headroom floor, actual cgroup
admission, a fixed 1500-second timeout, process-group cleanup and retained
per-tool log/JSON output. Tests use a fake Cargo executable; no real package
installation or network registry behavior was tested.

Receipt verification retains all registered fast/extended check IDs and
commands, producer-status checks, a separate final-profile verification step,
current clean source identity, receipt/log binding and strict bounded JSON.
The expected-outcome fixture is authored from the contract. The original
Python verifier and differential benchmark remain reproducible from immutable
source `f001175`; the maintained tree no longer runs them. Four previously
registered stricter representations remain deliberate Rust refusals, not
claims of exact legacy equivalence. The collector's Rust validation is labeled
a composition check, not a separate independent oracle.

The installer protocol, expected-outcome fixture and adoption policy changes
are separate reasoned commits from the implementation. An unpublished local
adoption commit was split to separate four registered-protocol amendments;
the resulting source tree is byte-identical to its preserved local predecessor.
No published history was rewritten.

## Focused evidence and counterexamples

At `61441479a618c352bd5274e7a3c3ff300876564a`,
`rust-tooling-migration-controls-01` exited0 with:

- `cargo test --offline --locked -p xtask --lib --test tool_install --test receipt_cli`:
  48 library, 9 installer and 3 receipt CLI tests. The CLI tests exercise a
  corpus of positive and negative fixtures; three test functions are not three
  fixture cases.
- `cargo test --offline --locked -p xtask --example merge_verification_receipts`:
  5 collector composition tests.
- `python3 -B tools/ci/test_ci_contracts.py`: 14 retained CI checks.
- Two deliberate mutant runs, each reaching the intended assertion with
  exit101, followed by restored-source installer/receipt controls, exit0.
- `cargo clippy --offline --locked -p xtask --all-targets -- -D warnings`:
  exit0; `cargo fmt --all --check` and final source-diff check also exited0.

The first mutant removes the registry duplicate-ID guard. The test must report
that it reached the wrong refusal rather than accepting any later missing-file
error. It does not establish acceptance of a complete duplicate-ID receipt set.
The second ignores target device/inode identity, allowing a fake Cargo process
to replace its target and exposing deletion of the synthetic replacement.
The test requires refusal and preservation of that target. Both mutants were
type-correct; their logs contain the named semantic assertion, not a compiler
failure. Original and mutant source bytes, test-source hashes, clean baseline
HEAD, stdout/stderr and restoration status are retained under
`results/coordination-custody-integration-01/migration-canaries/`.

Independent batch review found the first empty-profile fixture used an
unsupported profile and stopped too early. Its protected expectation was
corrected to supported `extended` with no matching checks. Registry negatives
now require the intended refusal. The positive checks retain duration totals;
temporary Git fixtures disable signing and hooks. Review also restored Kani's
separate `cargo kani setup` instruction.

Earlier runs are preserved under `results/service-query-query-gap-01/`:
`rust-tool-installer-controls-01` exited101 on undefined type/missing trait
imports; controls02 and controls03 passed their tests but exited101 at Clippy.
`custody-installer-format-lint-01` subsequently exited0. One worker's early
standalone timeout probe was run outside the required containment; it is
recorded as a process mistake and receives no validation credit. All result
commands listed above used the verified resource launcher.

## Full profile and resource boundary

The full profile at `ba7d2265b8359cf06b601e6392d777b7e213ac55`
(`rust-tooling-migration-fast-01`) exited 1: nineteen checks passed, but the
counterexample registry still pointed to the retired Python live-input test.
Protected commit `c764a1c` changes that reproducer pointer to the passing Rust
CLI regression while retaining the original counterexample's origin, trace,
contract and fix commit. At that revision, `rust-tooling-migration-fast-02`
passed all 20 fast checks and same-source Rust receipt validation, then exited 1
because a registered protocol's fixture link was one directory level short.
Protocol-only commit `220849f` fixes that link. The final sequence now runs the
cheap documentation checks before the full profile.
At `220849fe0d08fc37c9f4386af7a795c028b6ecbf`,
`rust-tooling-migration-fast-03` exited 0: all 20 fast checks, same-source
Rust receipt validation, the three documentation commands and the final
custody documentation check passed.
The registered command is `cargo xtask checks --profile fast --light-workers 2`
with receipts in
`results/coordination-custody-integration-01/migration-fast-receipts-03`.
The subsequent `cargo xtask verify-receipts --profile fast --receipts …`
validated that same clean source. The three documentation commands were
`bun tools/docs/check.mjs`, `bun tools/docs/check.test.mjs`, and
`python3 -B tools/docs/test_hooks.py`.

Commands use the immutable `f001175` resource launcher, serialized DATA95GB
admission, Rust1.99.0, offline Cargo, two build jobs, no incremental compilation
and the shared owned DATA target. The focused unit reported 26.130s and 415.9M
peak memory, swap 0, with confirmed stop. The final full-profile unit reported
5min38.375s and 260.7M peak memory, swap 0, with confirmed stop.
These are resource observations, not a timing comparison.
The reused driver's X212 scope string is historical boilerplate; this batch is
engineering only and supplies no product acceptance or qualification credit.

Final run log SHA-256:
`9761c0ce2b4cf482de617d4a404e6920827d8644cbad9b7fe06f263bc78cd19e`.
Resource receipt SHA-256:
`0991e03f2bcfef1abfcdcaad79278e19932d67975e6ff043c9640bc2870e085a`.
The verified helper, source bundle and `SHA256SUMS` are retained privately under
`results/coordination-custody-integration-01/artifacts-220849f/`.

## Remaining migration

This branch removes two production Python files (47 and129 lines) and replaces
the receipt-specific Python tests. It removes a net276 Python lines relative
to its base; this is not a repository-wide reduction claim for other branches.
No assertion that all Python is gone is supported.

The containment launcher is a current bootstrap dependency: CI invokes it before
explicit Rust toolchain setup, Cargo needs containment to build xtask, and host
setup imports its policy helpers. This is not an inherent Python requirement;
it needs a verified contained bootstrap or a revision-bound prebuilt launcher.
Historical probes cannot be removed selectively: retained scripts import their
shared modules, and versioned documents promise complete reproduction
directories. The corrected inventory marks that deletion batch `NOT_ADMITTED`.
Native custody capture separately awaits the ordinary merged-source ancestry
gate. No merge, release tag, real install, product package rebuild or resumed
alpha acceptance occurs in this batch.

After verifying both custody and tooling archives,
`coordination-rust-cleanup-01` exited 0 with confirmed stop. The owned test
scratch was archived and compared before removal. The exact owned shared
compiler target, test scratch and temporary documentation dependencies were
removed; source worktrees, archived binaries/bundles and failed-run evidence
were retained on DATA.

## Browser defect grader continuation

The next isolated branch, `milestone/browser-defect-grading`, starts at tooling
head `220849f`. Protected commit `5bc127d` registers the strict input contract;
implementation `1d9b6335011dffa17ee4bc5a606c9e79a1651c88` removes the Python
browser defect grader and its dedicated test file. The hosted invocation and
remaining CI source contract now call `cargo xtask check-browser-defect`.
The final documentation head `1ac7efd` is published as
[draft PR104](https://github.com/kmosoti/FabricO11y/pull/104), stacked on PR103.
The existing workspace-test registry entry already runs its nonignored Rust
CLI controls; adding a redundant twenty-first gate was rejected.

Both original observed receipt files retain their bytes. Both exact cleanup
dispositions, registered defects, prerequisites and process-stop observations
remain required. Missing/null cleanup errors and negative integer process
exits remain valid. Duplicate process identities use a `BTreeSet`; the existing
descriptor reader bounds JSON to 4 MiB and depth 32. Boolean/float integer
aliases, false-residency numeric aliases, malformed `checks` containers and
duplicate JSON keys are explicitly registered stricter refusals.

`browser-grader-legacy-probes-01` exited 0 after fourteen decision-function
probes of the immutable Python source. Thirteen returned true and the missing
cleanup-proof case returned false as expected. These were neither browser runs
nor fourteen successful Python grader CLI invocations.

`browser-grader-controls-01` exited 101: five test functions passed, but the
test expected a finite-number diagnostic for literal `NaN`, which the JSON
lexer correctly refused earlier as an invalid value. The test was corrected,
and exponent overflow was tested separately. Review also found that a symlink
test pointed at invalid JSON and could pass for the wrong refusal; it now points
at a valid receipt and requires the link refusal, with a directory refusal
alongside it. Controls02 passed all six CLI test functions and ten remaining
Python CI tests, then exited 101 at Clippy's test type-complexity warning.
A named test mutation type fixed that warning without suppressing it.

`browser-grader-controls-03` exited 0: six actual Rust CLI test functions,
ten remaining Python CI tests, Clippy, the documentation checker, its 55 probes
and ten hook tests. The six functions contain both observed positives, all
sixteen old cleanup corruptions for each disposition, enrollment witnesses,
status/prerequisite refusals and registered strict input cases.
`browser-grader-canaries-01` then exited 0 after the deliberate removal of only
the own-child proof guard produced cargo exit 101 at the exact missing-proof
case, original source was restored, and all six CLI functions passed again.
Original/mutant/test bytes and hashes, stderr/stdout and restoration status
are private DATA artifacts under `browser-grader-canaries/`.

`browser-grader-fast-01` at `1d9b633` exited 0: all twenty fast checks,
same-source Rust receipt verification and all three documentation commands.
The unit reported 9min32.381s, 5.9G peak memory and zero swap, with confirmed
stop. It used the same immutable launcher/DATA95GB boundary, Rust 1.99.0,
offline Cargo, two build jobs, no incremental compilation and the new owned
`scratch/browser-defect-target-01` target. These are resource observations,
not a performance comparison. The inherited X212 scope label remains
historical boilerplate and supplies no acceptance credit.

The final run log SHA-256 is
`714a2d1ea4571cfab63545fbf8c662fe3ab639a4bb59bc50024327ecb89d4452`;
the raw resource receipt SHA-256 is
`9c09b5a47c261673ae8610cdf3c50dba3623dec617f05038d8b1712a212f7979`.
Verified helper and source bundle artifacts are under
`results/coordination-custody-integration-01/artifacts-1d9b633/`; the bundle
requires base `220849f`. Documentation-only commit `1ac7efd` records the result.

The [PR103 hosted fast job](https://github.com/kmosoti/FabricO11y/actions/runs/39445673802/job/118706796555)
completed successfully on its earlier tooling revision, including the existing
browser checks and Python grader. This does not validate the new Rust browser
grader's hosted invocation. Hosted Chrome end-to-end behavior remains a
separate observation. The [prompt framing screen](Experiment-formal-coordination-prompt-screen-01)
used a temporary generated function and did not alter the production source.

`browser-grader-cleanup-01` exited 0 and confirmed stop after checking the
final documentation-only head, verifying archived helper/bundle hashes,
archiving and comparing the owned test scratch, then removing the exact owned
compiler target, test scratch and documentation dependencies. The cleanup log
SHA-256 is
`e2f9b82988f515801e365ba6a033c97ce7f33409e75e69e049dcb93474e881ec`.
Source worktrees, failed cases, generated candidates and raw receipts remain
on DATA. Repository-wide Python removal remains incomplete.

## Combined engineering integration — 2026-10-20

These historical drafts are included in [PR105](https://github.com/kmosoti/FabricO11y/pull/105), merged at `4da3cb711a4ec4e1f25cc422a948ea9bb309fde1` after combined verification. The [integration record](Experiment-formal-rust-engineering-integration-results-01) retains final source-specific checks, the coverage failure and correction, cleanup and remaining Python migration. Alpha/package acceptance remains paused.

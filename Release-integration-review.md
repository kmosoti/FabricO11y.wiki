# Release integration review

Reviewed 2026-10-11 against main `225b165ea9b2fcc644fb1f3660d9e7ebd6e2d4a0`.
Console integration #29 and security specification #30 are merged. A specification
does not establish runtime verification. The finite Option B release queue is
tracked in [issue 32](https://github.com/kmosoti/FabricO11y/issues/32), separately
from the broader FO01–FO14 roadmap. No release tag is published by this review.

## Historical qualification branch

[PR 26](https://github.com/kmosoti/FabricO11y/pull/26) is closed as an archived
historical study rather than merged over current state. Its six unique commits,
protocol, harness, reports and compact evidence remain on the preserved
`milestone/target-qualification` branch at
`c7d343846a3e3175b4dc4af1708071240e218489`. No branch or history is deleted.

- [Registered comparison and harness](https://github.com/kmosoti/FabricO11y/commit/c520a2bea4a3ef7af2100123b9c41d9597ee9259), [harness implementation](https://github.com/kmosoti/FabricO11y/commit/baf90b8cb48fb98014832b62a7a11ddf3121b479).
- [Target-profile raw results](https://github.com/kmosoti/FabricO11y/tree/c7d343846a3e3175b4dc4af1708071240e218489/docs/experiments/benchmarks/data/target-qualification) belong to frozen binary source `e68d6ce1364ad02f2dfaa86e27922d3b8627155b`. The retained soak runner reports exit 1 after 5,498.678 seconds; its RSS-growth gate failed. The other recorded profile runs retain their own outcomes.
- [Comparison report](https://github.com/kmosoti/FabricO11y/blob/c7d343846a3e3175b4dc4af1708071240e218489/docs/experiments/benchmarks/baseline-comparison-run-01.md) and [compact summaries](https://github.com/kmosoti/FabricO11y/tree/c7d343846a3e3175b4dc4af1708071240e218489/docs/experiments/benchmarks/data/baseline-comparison) preserve both the initial commercial-adapter tie-order failure and the corrected rerun. Single-host defaults, client placement and unequal durability/loading limit comparisons.

These historical results were inspected, not rerun. They do not qualify the
current console, access, dedicated-companion or package candidate. Merging the
old ledger/CURRENT edits would conflate candidates; archiving avoids that churn
without losing the research.

## Security integration and concrete failures

[PR 31](https://github.com/kmosoti/FabricO11y/pull/31) remains the sole integration
PR. Head `2c1ceb2` passed focused security tests and the fast registry, but its
[full browser workflow](https://github.com/kmosoti/FabricO11y/actions/runs/38096279743)
failed at scoped Spindle enrollment with actual `HTTP 429`. The fixture's
10 probes/s exceeded the new 8 requests/s private peer budget before UI work.
The [extended run](https://github.com/kmosoti/FabricO11y/actions/runs/38096279740)
interrupted both mutation audits at 30 minutes and failed delivery startup because
it looked under repository `target/release` while Cargo built on the data drive.
Missing completion receipts correctly failed the final completeness check.

Prospective protocol revision 5 spaces explicit benign fixture probes/actions by
550 ms without replaying writes or retrying responses. A separate sixteen-read
concurrent burst must produce native 429/no-store/Retry-After and then recover
after refill. Server limits and every existing authorization assertion remain.
The delivery harness resolves `CARGO_TARGET_DIR` and owns disk-backed scratch;
mutation subprocesses reuse incremental compiler work in isolated copies. Full
audit completion must be measured; no timeout is relabeled as passed.

Local finite browser trial `release-triage-browser-01` exited 0 with 144 assertions
on the security implementation plus these fixture changes: real resident owner
and additional keys, scoped workflows, explicit overload/refill, exact data,
no-store and cleanup. Console build 09 was unchanged; native binaries were fresh
Rust 1.99 debug builds. Runtime was 90.470 seconds; cgroup peak 551.9 MiB under
4,000,000,000 bytes with no swap. This is finite integration evidence, not exact
package, physical-passkey, mobile or release qualification.

Raw CI logs/artifacts, local logs and containment receipts are retained under
`/run/media/kmosoti/data/FabricO11y/evidence/release-triage-2026-10-11` and its
linked data-drive results. Full verification and the current-candidate package,
service, recovery and device cells remain in issue 32.

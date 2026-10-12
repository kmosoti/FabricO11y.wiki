# Candidate artifact build plan

Prospective #40 build preflight for frozen candidate `8fb6f413179b094288316e25845c137440ba23fa`. UI-tool preparation, Cargo fetch, both independent console builds and the complete dist comparison (steps 1–5) ran with exit 0 and confirmed containment cleanup. The console diff produced no output. Package builds, cleanup controls/deletion, DEB input controls/comparison and final artifact inspection below have **not run**. The [green frozen record](https://github.com/kmosoti/FabricO11y/issues/40#issuecomment-6133313107) is bound in `/run/media/kmosoti/data/FabricO11y/results/candidate-build-fresh-8fb6f413179b-01/candidate-admission.json`; this is CI admission only. Public preflight review and each command's fresh storage admission remain prerequisites.

Frozen inputs: tree `e77f61ee6b3ea3e9f22283c3496dd945293cf8b5`; parents `af2d9804fc281aeca29eaf2ce99bb2ce4c5b86b0` and `7eac20973829aae03104efc781338e281e47783e`; `SOURCE_DATE_EPOCH=1791841113`; `Cargo.lock` SHA-256 `b8c9010b1a694b809ac35c4b3eaf1e6882eda83278db0ae0906797f8126f2a8c`. The prepared A/B worktrees are detached clean checkouts; `/run/media/kmosoti/data/FabricO11y/results/candidate-build-fresh-8fb6f413179b-01/frozen-inputs-preparation.json` records their exact identities. No prior candidate's build or acceptance evidence will be reused.

Pinned Rust `1.99.0`, repository-pinned UI tools, default features and frozen packaging workflow remain unchanged. Console A/B use separate clean worktrees, output directories and fresh Cargo compilation targets. They share pinned compiler/tool binaries and the dependency source/download registry; they do not share compiled dependency artifacts. DEB A/B each compile in a separate isolated Debian build with separate registry/target directories. The builder records the actual resolved Debian image digest and tool inputs; `debian:12-slim` is a tag, not an immutable digest pin.

Containment: serial cells only; every driver invokes `python3 -B tools/resource_group.py -- COMMAND...`, verifies unchanged 16/20 GiB outer memory high/max, zero swap and 1,800-second deadline, checks exact clean source and no active project unit, and preserves command exits/log hashes/cgroup stop receipts. The isolated DEB builder additionally verifies 7/8 GiB memory high/max, zero swap and its 1,500-second inner build deadline. No changed limits or new deadline scope are proposed.

Latest **measured** strict namespace storage census: **84,393,391,759 logical bytes**, UID/GID 0, exit 0, at `2026-10-12T21:57:09.248559+00:00`, recorded in `/run/media/kmosoti/data/FabricO11y/results/candidate-build-fresh-8fb6f413179b-01/post-reclaim-storage-census.json`. This is an observation after the guarded administrative reclaim, not a forecast of remaining capacity. Each cell performs a new strict census, requires census + its reservation ≤ **95,000,000,000 bytes**, checks every 30 seconds, and stops its exact owned unit on the stop threshold or census failure. The policy ceiling remains 100,000,000,000 bytes. Unreadable paths fail closed.

| Cells | Reservation bytes | Maximum admission census bytes |
| --- | ---: | ---: |
| UI tools, Cargo fetch, each console | 2,147,483,648 | 92,852,516,352 |
| Each isolated DEB | 8,589,934,592 | 86,410,065,408 |
| Comparisons, each RPM, inspection | 1,073,741,824 | 93,926,258,176 |

The later #41 VM cell reserves 9,663,676,416 bytes and must independently admit at ≤85,336,323,584 bytes; today's census does not admit that future run after package outputs appear.

Prepared-file SHA-256 bindings (absolute directory `/run/media/kmosoti/data/FabricO11y/results/candidate-build-fresh-8fb6f413179b-01`):

| File | SHA-256 |
| --- | --- |
| `build-command-plan.json` | `7f57aa903d30a57f08a2dae87730fff9f9412345c0b28a30669d6b2bba97d861` |
| `run-step-a.py` | `22e11438447b1822ea090fb716016ebfd3f391012cca089d873b880dfa624e57` |
| `run-step-b.py` | `1d52dfa32fd68f95229a5dd12a378cf24cd7ba05246474f8d94477d8ccd0ccd0` |
| `census.py` | `399bc25f8c5c4f2bc5c386f286369815db7ee432b02d5be9301f13833eb0a495` |
| `negative-console-binding.py` | `685bd98ac703d0bacb96c1fb6d70cd9a1517d30a9ff61dfac91bd414f45bc306` |
| `inspect-candidate.py` | `b74b83f657e4700b5fe4b0c1f524a8f73b4fade7cccd1505005a6c274ea91f0d` |
| `candidate-admission.json` | `fc37ad5c5d39b7ce1b6f2825ad1812c6240c90edd38813b9e69e6005eb83b4a6` |
| `post-reclaim-storage-census.json` | `3e38e0fc1a8526288153f546099fa27d8176123337dcc8eec472450134503200` |

Exact serial order follows. Each code block is the full argument vector rendered with shell quoting; execute in the stated working directory. Continue only after the previous cell succeeds, its cleanup/stop receipt is complete, and new #59 requests have been read and addressed. A failed or interrupted cell preserves its evidence and stops this sequence.

1. `fresh-8fb6f413179b-01-ui-tools` — Verify/install repository-pinned UI tools once.

Working directory: `/run/media/kmosoti/data/FabricO11y/scratch/candidate-build-fresh-8fb6f413179b-01-a`

```sh
python3 -B /run/media/kmosoti/data/FabricO11y/results/candidate-build-fresh-8fb6f413179b-01/run-step-a.py fresh-8fb6f413179b-01-ui-tools 2147483648 python3 -B tools/ci/install-ui-tools.py
```

2. `fresh-8fb6f413179b-01-cargo-fetch` — Prepare pinned offline Cargo inputs once.

Working directory: `/run/media/kmosoti/data/FabricO11y/scratch/candidate-build-fresh-8fb6f413179b-01-a`

```sh
python3 -B /run/media/kmosoti/data/FabricO11y/results/candidate-build-fresh-8fb6f413179b-01/run-step-a.py fresh-8fb6f413179b-01-cargo-fetch 2147483648 cargo +1.99.0 fetch --locked
```

3. `fresh-8fb6f413179b-01-console-a` — Independent console distribution from fresh clean checkout A.

Working directory: `/run/media/kmosoti/data/FabricO11y/scratch/candidate-build-fresh-8fb6f413179b-01-a`

```sh
python3 -B /run/media/kmosoti/data/FabricO11y/results/candidate-build-fresh-8fb6f413179b-01/run-step-a.py fresh-8fb6f413179b-01-console-a 2147483648 env SOURCE_DATE_EPOCH=1791841113 CARGO_TARGET_DIR=/run/media/kmosoti/data/FabricO11y/scratch/console-target-fresh-8fb6f413179b-01-a python3 -B tools/ui/build.py --out /run/media/kmosoti/data/FabricO11y/results/console-fresh-8fb6f413179b-01-a
```

4. `fresh-8fb6f413179b-01-console-b` — Independent console distribution from fresh clean checkout B.

Working directory: `/run/media/kmosoti/data/FabricO11y/scratch/candidate-build-fresh-8fb6f413179b-01-b`

```sh
python3 -B /run/media/kmosoti/data/FabricO11y/results/candidate-build-fresh-8fb6f413179b-01/run-step-b.py fresh-8fb6f413179b-01-console-b 2147483648 env SOURCE_DATE_EPOCH=1791841113 CARGO_TARGET_DIR=/run/media/kmosoti/data/FabricO11y/scratch/console-target-fresh-8fb6f413179b-01-b python3 -B tools/ui/build.py --out /run/media/kmosoti/data/FabricO11y/results/console-fresh-8fb6f413179b-01-b
```

5. `fresh-8fb6f413179b-01-console-diff` — Compare every dist file; do not compare path-bearing receipts for byte equality.

Working directory: `/run/media/kmosoti/data/FabricO11y/scratch/candidate-build-fresh-8fb6f413179b-01-a`

```sh
python3 -B /run/media/kmosoti/data/FabricO11y/results/candidate-build-fresh-8fb6f413179b-01/run-step-a.py fresh-8fb6f413179b-01-console-diff 1073741824 diff -ru /run/media/kmosoti/data/FabricO11y/results/console-fresh-8fb6f413179b-01-a/dist /run/media/kmosoti/data/FabricO11y/results/console-fresh-8fb6f413179b-01-b/dist
```

6. `fresh-8fb6f413179b-01-deb-a` — Clean isolated DEB build A with corresponding independent console output.

Working directory: `/run/media/kmosoti/data/FabricO11y/scratch/candidate-build-fresh-8fb6f413179b-01-a`

```sh
python3 -B /run/media/kmosoti/data/FabricO11y/results/candidate-build-fresh-8fb6f413179b-01/run-step-a.py fresh-8fb6f413179b-01-deb-a 8589934592 env SOURCE_DATE_EPOCH=1791841113 python3 -B tools/qualification/install/build-isolated.py --family debian --run-id fresh-8fb6f413179b-01-deb-a --console-build /run/media/kmosoti/data/FabricO11y/results/console-fresh-8fb6f413179b-01-a
```

7. `fresh-8fb6f413179b-01-deb-b` — Clean isolated DEB build B with corresponding independent console output.

Working directory: `/run/media/kmosoti/data/FabricO11y/scratch/candidate-build-fresh-8fb6f413179b-01-b`

```sh
python3 -B /run/media/kmosoti/data/FabricO11y/results/candidate-build-fresh-8fb6f413179b-01/run-step-b.py fresh-8fb6f413179b-01-deb-b 8589934592 env SOURCE_DATE_EPOCH=1791841113 python3 -B tools/qualification/install/build-isolated.py --family debian --run-id fresh-8fb6f413179b-01-deb-b --console-build /run/media/kmosoti/data/FabricO11y/results/console-fresh-8fb6f413179b-01-b
```

8. The DEB build-input guard checks matching actual resolved Debian image digests **before invoking cmp**, followed by all recorded toolchain, registry, build and minimized-source bindings. Different recorded images yield no reproducibility verdict. Script SHA-256 `b78af0abaab4eb58263478540f988bd2dd006c96040d0035021b8c4c982fffa1`.

First run a literal forged-image control, in memory only. Expected wrapper exit 0 means the exact `ValueError: image_digest mismatch; no reproducibility verdict` was detected before cmp, with unchanged original receipt/package hashes. This function-level control records the observed exception; it does not invent an inner subprocess exit. No actual receipt is edited.

Working directory for both commands: `/run/media/kmosoti/data/FabricO11y/scratch/candidate-build-fresh-8fb6f413179b-01-a`.

```sh
python3 -B /run/media/kmosoti/data/FabricO11y/results/candidate-build-fresh-8fb6f413179b-01/run-step-a.py fresh-8fb6f413179b-01-deb-image-negative-01 1073741824 python3 -B /run/media/kmosoti/data/FabricO11y/results/candidate-build-fresh-8fb6f413179b-01/guard-deb-reproducibility.py --negative-control
```

Then normal mode requires that successful control's exact script and original-receipt bindings, guards the actual A/B inputs again, and invokes/records the complete cmp command and raw exit/stdout/stderr. A reproducibility verdict requires this guard and cmp exit 0.

```sh
python3 -B /run/media/kmosoti/data/FabricO11y/results/candidate-build-fresh-8fb6f413179b-01/run-step-a.py fresh-8fb6f413179b-01-deb-compare-01 1073741824 python3 -B /run/media/kmosoti/data/FabricO11y/results/candidate-build-fresh-8fb6f413179b-01/guard-deb-reproducibility.py
```

Reports: `/run/media/kmosoti/data/FabricO11y/results/candidate-build-fresh-8fb6f413179b-01/deb-reproducibility-negative-control-01.json` and `deb-reproducibility-01.json`. The original prospective raw-cmp step is replaced by this guarded comparison, never run before the guard.

9. `fresh-8fb6f413179b-01-rpm-a` — RPM metadata execution A from the same canonical validated DEB A receipt.

Working directory: `/run/media/kmosoti/data/FabricO11y/scratch/candidate-build-fresh-8fb6f413179b-01-a`

```sh
python3 -B /run/media/kmosoti/data/FabricO11y/results/candidate-build-fresh-8fb6f413179b-01/run-step-a.py fresh-8fb6f413179b-01-rpm-a 1073741824 python3 -B tools/packaging/build_candidate_rpm.py --deb-receipt /run/media/kmosoti/data/FabricO11y/results/installation-package-build/fresh-8fb6f413179b-01-deb-a/receipt.json --out /run/media/kmosoti/data/FabricO11y/results/packages/fresh-8fb6f413179b-01-rpm-a
```

10. `fresh-8fb6f413179b-01-rpm-b` — RPM metadata execution B from the same canonical validated DEB A receipt.

Working directory: `/run/media/kmosoti/data/FabricO11y/scratch/candidate-build-fresh-8fb6f413179b-01-b`

```sh
python3 -B /run/media/kmosoti/data/FabricO11y/results/candidate-build-fresh-8fb6f413179b-01/run-step-b.py fresh-8fb6f413179b-01-rpm-b 1073741824 python3 -B tools/packaging/build_candidate_rpm.py --deb-receipt /run/media/kmosoti/data/FabricO11y/results/installation-package-build/fresh-8fb6f413179b-01-deb-a/receipt.json --out /run/media/kmosoti/data/FabricO11y/results/packages/fresh-8fb6f413179b-01-rpm-b
```

11. `fresh-8fb6f413179b-01-rpm-diff` — Require equal RPM bytes for two executions from receipt A.

Working directory: `/run/media/kmosoti/data/FabricO11y/scratch/candidate-build-fresh-8fb6f413179b-01-a`

```sh
python3 -B /run/media/kmosoti/data/FabricO11y/results/candidate-build-fresh-8fb6f413179b-01/run-step-a.py fresh-8fb6f413179b-01-rpm-diff 1073741824 cmp /run/media/kmosoti/data/FabricO11y/results/packages/fresh-8fb6f413179b-01-rpm-a/fabrico11y-0.1.0-0.alpha.1.x86_64.rpm /run/media/kmosoti/data/FabricO11y/results/packages/fresh-8fb6f413179b-01-rpm-b/fabrico11y-0.1.0-0.alpha.1.x86_64.rpm
```

12. `fresh-8fb6f413179b-01-negative-console-binding` — inject a false DEB B console-receipt binding only in memory. The inspector must exit 2 with exact `ValueError: b-matching-console-receipt mismatch`, after A binding succeeds. The control exits 0 only when this rejection is observed and all six original build receipts retain their original hashes. Preserve the failed inner report and complete outer receipt.

Working directory: `/run/media/kmosoti/data/FabricO11y/scratch/candidate-build-fresh-8fb6f413179b-01-a`

```sh
python3 -B /run/media/kmosoti/data/FabricO11y/results/candidate-build-fresh-8fb6f413179b-01/run-step-a.py fresh-8fb6f413179b-01-negative-console-binding 1073741824 python3 -B /run/media/kmosoti/data/FabricO11y/results/candidate-build-fresh-8fb6f413179b-01/negative-console-binding.py
```

13. `fresh-8fb6f413179b-01-package-inspect` — contained artifact/source/provenance inspection and recording of package/binary hashes, dependency floors and console/payload comparisons.

Working directory: `/run/media/kmosoti/data/FabricO11y/scratch/candidate-build-fresh-8fb6f413179b-01-a`

```sh
python3 -B /run/media/kmosoti/data/FabricO11y/results/candidate-build-fresh-8fb6f413179b-01/run-step-a.py fresh-8fb6f413179b-01-package-inspect 1073741824 python3 -B /run/media/kmosoti/data/FabricO11y/results/candidate-build-fresh-8fb6f413179b-01/inspect-candidate.py package-inspection.json
```

Input and evidence locations:

| Evidence | Absolute path |
| --- | --- |
| Console A/B receipts and distributions | `/run/media/kmosoti/data/FabricO11y/results/console-fresh-8fb6f413179b-01-a/build.json`, `/run/media/kmosoti/data/FabricO11y/results/console-fresh-8fb6f413179b-01-b/build.json`; corresponding `dist/` |
| Independent DEB A/B receipts | `/run/media/kmosoti/data/FabricO11y/results/installation-package-build/fresh-8fb6f413179b-01-deb-a/receipt.json`, `/run/media/kmosoti/data/FabricO11y/results/installation-package-build/fresh-8fb6f413179b-01-deb-b/receipt.json` |
| Independent DEB source evidence | Each DEB output's `provenance/source-manifest.json`, `provenance/source-diff.patch` (must be empty), and `provenance/<receipt.source.source_bundle_file>` |
| RPM A/B receipts | `/run/media/kmosoti/data/FabricO11y/results/packages/fresh-8fb6f413179b-01-rpm-a/receipt.json`, `/run/media/kmosoti/data/FabricO11y/results/packages/fresh-8fb6f413179b-01-rpm-b/receipt.json` |
| Canonical complete DEB receipt used by both RPMs | `/run/media/kmosoti/data/FabricO11y/results/installation-package-build/fresh-8fb6f413179b-01-deb-a/receipt.json` |
| Artifact inspection | `/run/media/kmosoti/data/FabricO11y/results/candidate-build-fresh-8fb6f413179b-01/package-inspection.json` |
| Exact provenance bytes | `/run/media/kmosoti/data/FabricO11y/results/candidate-build-fresh-8fb6f413179b-01/CANDIDATE-PROVENANCE.json` |
| Console payload inventories | `/run/media/kmosoti/data/FabricO11y/results/candidate-build-fresh-8fb6f413179b-01/console-deb-a.txt`, `console-deb-b.txt`, `console-rpm-a.txt`, `console-rpm-b.txt` |
| Cell receipts/logs and containment receipts | `/run/media/kmosoti/data/FabricO11y/results/candidate-build-fresh-8fb6f413179b-01/<cell-label>.json`, `<cell-label>.log`, `resource-containment/` |

The full frozen Git commit is the original source identity. The isolated builder also creates a minimized source snapshot: its `.source.source_commit`, manifest and bundle hashes are pending build outputs and will be taken from the new validated receipts. No snapshot identity is guessed or borrowed from historical packages.

Both RPM executions deliberately consume the **same validated DEB(A) receipt**. `CANDIDATE-PROVENANCE.json` hashes that complete receipt; independently generated A/B receipts include differing paths/times. Equality here establishes two RPM executions from one canonical receipt, not RPM reproduction from independently generated receipts or an independent Fedora compilation. This limitation remains part of #47.

Completion requires successful exact commands and recorded evidence: byte-identical console `dist/` trees; rejected PNG metadata (`tIME`, `tEXt`, `zTXt`, `iTXt`); byte-identical independent DEBs; byte-identical canonical-receipt RPMs; payload/static-file parity; actual A/B tool/image/registry bindings; package and binary SHA-256 hashes; unchanged dependency/ELF floors; exact provenance receipt binding; source cleanliness and cleanup receipts. Package bytes remain private until #48. The resulting report goes to the wiki, with a pointer on #40; this page records only the completed console/tool steps above; package and acceptance outcomes remain pending.

Amendment A1, accepted under [C-024](https://github.com/kmosoti/FabricO11y/issues/59#issuecomment-6133464622): both fresh targets were created empty, outside the source worktrees, with owner-UID mode-0600 `.fabric-console-target-owned.json` markers binding schema, frozen commit, run, side and exact absolute target. Marker hashes are `d0006b9f933cb63a8e94ea3b5a398a815260c7948ee0836931c77156d1f6e129` (A) and `4b10e6bd2949d6ade3faec9bde46e2c4a39a9995cafe311f15403e040f85e60c` (B). Exact target paths are in steps 3 and 4 and their outer command receipts. Both targets will be inventoried and removed through guarded contained dry-run/execute after the successful dist comparison, before DEB admission. A cleanup refusal control and full commands/script hash will be published before cleanup executes. Full reservations stay unchanged.

Amendment A2: before step 8 invokes `cmp`, an input guard must verify both actual DEB receipts used the same resolved image digest; differing images produce no reproducibility verdict. The guard/control commands and hash will be published before that comparison executes. Final inspection retains its own pair checks.

Amendment A3: both launch drivers explicitly set `CARGO_HOME=/run/media/kmosoti/data/FabricO11y/toolchain-cache/cargo` and `RUSTUP_HOME=/run/media/kmosoti/data/FabricO11y/toolchain-cache/rustup`, so step 2 populates the registry copied by both isolated builds.


Guarded console-target cleanup amendment, after completed step 5 and before step 6:

Prospective console-target cleanup; NOT RUN. No package, console output, source checkout, raw failure or receipt is deleted. The full inventory archives path/type/ownership/size/hash metadata, not duplicate bulk cache bytes. Logical per-path sizes do not imply allocated-byte recovery.

Script SHA-256 `0d982e1e5b5da3d5d1cef1887bef47a5c815323c18d10558def8c2022c26f61c`; forged marker SHA-256 `ce3149990ceca17e8193a6d9ecbc546954087490620cba668679190350319c40`.

Marker `.fabric-console-target-owned.json` must be owner UID 1000, mode0600, regular single-link/non-symlink; exact schema `fabric-console-target-v1`, frozen `8fb6f413179b094288316e25845c137440ba23fa`, run `fresh-8fb6f413179b-01`, side `a`/`b`, uid 1000 and exact target path `/run/media/kmosoti/data/FabricO11y/scratch/console-target-fresh-8fb6f413179b-01-<side>`. No symlink ancestors admitted.

Both console outer receipts require exact inner `env SOURCE_DATE_EPOCH=1791841113 CARGO_TARGET_DIR=<side-target> python3 -B tools/ui/build.py --out <side-output>`, 2GiB reservation, frozen/clean source, exit0, full matching resource receipt and stop_confirmed true. Console build/source/output identities and all asset bytes/hashes are checked. The dist diff must have its own successful, stopped outer receipt. Cleanup refuses active compilers, project servers/VMs or any other fabric-work unit.

Working directory for all commands: `/run/media/kmosoti/data/FabricO11y/scratch/candidate-build-fresh-8fb6f413179b-01-a`. Serial, default1800s deadline and unchanged containment; each launch re-admits against strict95GB census with1GiB reservation.

Run first; expected raw exit1 and named CONSOLE-TARGET-MARKER-BINDING. The forged file changes only frozen, and neither inventory nor target removal is reached.

```sh
python3 -B /run/media/kmosoti/data/FabricO11y/results/candidate-build-fresh-8fb6f413179b-01/run-step-a.py fresh-8fb6f413179b-01-console-target-marker-control-01 1073741824 python3 -B /run/media/kmosoti/data/FabricO11y/results/candidate-build-fresh-8fb6f413179b-01/cleanup-fresh-console-targets.py --marker-control /run/media/kmosoti/data/FabricO11y/results/candidate-build-fresh-8fb6f413179b-01/console-target-forged-marker.json --control-side a
```

After console A/B and diff success, create the exact immutable inventory and dry-run result. Then retain its stopped outer receipt and read the actual inventory SHA-256.

```sh
python3 -B /run/media/kmosoti/data/FabricO11y/results/candidate-build-fresh-8fb6f413179b-01/run-step-a.py fresh-8fb6f413179b-01-console-target-dry-run-01 1073741824 python3 -B /run/media/kmosoti/data/FabricO11y/results/candidate-build-fresh-8fb6f413179b-01/cleanup-fresh-console-targets.py --inventory /run/media/kmosoti/data/FabricO11y/results/candidate-build-fresh-8fb6f413179b-01/fresh-console-targets-inventory.json
```

Replace ACTUAL_DRY_RUN_SHA256 only with the dry-run inventory digest. Matching inventory, script, input receipts and dry-run stopped outer receipt are required. Rehash and validate every member before FD-relative no-follow unlink/rmdir, retaining each target marker until all other members are gone.

```sh
python3 -B /run/media/kmosoti/data/FabricO11y/results/candidate-build-fresh-8fb6f413179b-01/run-step-a.py fresh-8fb6f413179b-01-console-target-cleanup-01 1073741824 python3 -B /run/media/kmosoti/data/FabricO11y/results/candidate-build-fresh-8fb6f413179b-01/cleanup-fresh-console-targets.py --inventory /run/media/kmosoti/data/FabricO11y/results/candidate-build-fresh-8fb6f413179b-01/fresh-console-targets-inventory.json --execute --expected-inventory-sha256 ACTUAL_DRY_RUN_SHA256
```

Inventory: `/run/media/kmosoti/data/FabricO11y/results/candidate-build-fresh-8fb6f413179b-01/fresh-console-targets-inventory.json`. Internal results: `fresh-console-target-cleanup-dry-run.json` and `fresh-console-target-cleanup-execute.json`. The result records exact removed paths and logical path bytes. Preserve partial failures and require a fresh strict namespace census after successful removal before DEB A admission. No future census or run outcome is inferred.

Hardlink correction and exact additional preflight control are documented in `/run/media/kmosoti/data/FabricO11y/results/candidate-build-fresh-8fb6f413179b-01/console-target-hardlink-fix-notes.md`; no actual target deletion before its contained controls.

Independent read-only Fenn review found root/marker guard ordering. The final correction checks the opened root FD against its inventoried identity before ANY unlink and verifies the canonical held root before marker unlink. Additional literal moved-root/replacement control must reject with both markers retained, no removed paths/bytes, and original hardlinked fixture files present. Prior source/notes and static finding are preserved. Controls remain NOT RUN by helper.

Prospective hardlink correction; NOT RUN. Original script/version and static finding are preserved in cleanup-fresh-console-targets-original.py and console-target-hardlink-static-finding.json. Root observed the hardlink topology; helper has not scanned or modified actual target trees.

Updated script SHA-256 `0d982e1e5b5da3d5d1cef1887bef47a5c815323c18d10558def8c2022c26f61c`.

Before any actual deletion, group every regular inode across BOTH complete target inventories and require its nlink equals the number of owned inventoried paths; all identity fields and hashes must agree. Any outside link fails closed. The complete immutable inventory retains all original inode/link-count/ctime/path bindings. During each unlink retain its open file descriptor, require every current field and hash equal the exact expected inode identity, capture kernel-observed nlink decrement and ctime, require every other identity field unchanged, and update only this inode’s remaining siblings. Each transition is recorded. Future unrelated metadata drift is rejected rather than ignored. No-follow dirfd deletion and success/stop/input guards remain.

Literal controls create only three tiny marked synthetic trees under the launcher-owned data-drive scratch: two owned hardlinks remove successfully with every tracked inode reaching zero links; an outside third link is rejected before deletion and the fixture remains unchanged; changed inode bytes are rejected before deletion and the changed fixture remains unchanged. Synthetic trees are then safely removed using fresh admitted inventories. Unexpected failures retain their scratch path and report.

Working directory: `/run/media/kmosoti/data/FabricO11y/scratch/candidate-build-fresh-8fb6f413179b-01-a`. Full new control command, unchanged1GiB reservation/default deadline:

```sh
python3 -B /run/media/kmosoti/data/FabricO11y/results/candidate-build-fresh-8fb6f413179b-01/run-step-a.py fresh-8fb6f413179b-01-console-target-hardlink-controls-01 1073741824 python3 -B /run/media/kmosoti/data/FabricO11y/results/candidate-build-fresh-8fb6f413179b-01/cleanup-fresh-console-targets.py --hardlink-controls
```

Expected exit0 with all three independent topology/identity control observations true; actual outcomes pending root’s contained run. The forged-marker control still expects raw exit1 CONSOLE-TARGET-MARKER-BINDING. Dry-run and execute command interface is unchanged, and execute still requires actual dry-run inventory SHA and its stopped outer receipt. No workload/test/validator/cleanup has run by Miso.

Independent read-only Fenn review found root/marker guard ordering. The final correction checks the opened root FD against its inventoried identity before ANY unlink and verifies the canonical held root before marker unlink. Additional literal moved-root/replacement control must reject with both markers retained, no removed paths/bytes, and original hardlinked fixture files present. Prior source/notes and static finding are preserved. Controls remain NOT RUN by helper.

The corrected cleanup source is SHA-256 `0d982e1e5b5da3d5d1cef1887bef47a5c815323c18d10558def8c2022c26f61c`. The hardlink/root refusal controls run before marker refusal, inventory dry run and actual execute. Fenn independently reviews the root/marker correction before these commands execute. Prior scripts/static findings remain archived; no actual cleanup has yet run.

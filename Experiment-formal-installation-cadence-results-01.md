# Cadence candidate: native installation and stopped custody

Recorded 2026-10-23. This is the finite B8 installation checkpoint for the exact packages below. It is not completion of B1–B13, deployment qualification, a physical power-loss test or a publication decision. Browser/owner, service/recovery and sustained-operation acceptance remain separate.

## Immutable identities

| Role | Exact identity |
| --- | --- |
| Product source | `108945d298b37a4871a91f3d7e3f06eff84eb7dd` |
| Packaged minimized snapshot | `1cb0c18570b0a5895a97732aafebb93f16fe4d90` |
| Native harness | `dca07d10a82f2afa33ea9e71f97f9dbf732edee8` (merged by PR110) |
| Native cutoff helper SHA-256 | `083a4219c77efdcf78abe897814e7823bceeed1b610135973ab31fc8f1eb1aeb` |
| Ten-cell terminal SHA-256 | `aaaee3fa53e5047dab80f4ccc3f590fd3099f874ebe0c3c8ebc6f42f8c23b871` |
| Frozen grading-plan SHA-256 | `3b81f6e8c3a59a244fdfbc669d2ba8b1993a73181f4df9a9d6241c6cd7463e14` |

The product head and packaged snapshot are distinct registered identities. The admission joins their source manifests, actual package bytes and construction receipts; it does not substitute one Git identity for the other. All product binaries and console assets remain the selected candidate. Mutation packages are intentionally defective private fixtures and must never be published.

## Tested environments

| Guest | Exact product package | systemd observation | Package SHA-256 |
| --- | --- | --- | --- |
| debian:13 | `0.1.0~alpha.1 amd64 (.deb)` | `systemd 257 (257.13-1~deb13u1)` | `2f2c93b6b237fff491c2b048fd3fa592991aed274c0431fdd9c4f12490651a9c` |
| fedora:44 | `0.1.0-0.alpha.1 x86_64 (.rpm)` | `systemd 259 (259.5-1.fc44)` | `22529d95ed1e84053f7aa5841fa1b6643a83324c457321b7ee7405ee09561877` |

Both disposable guests ran on Blade using TCG, two virtual CPUs, 6,144 MiB guest memory and an 8 GiB virtual disk. The independently checked outer maximum was 8 GiB, high 7 GiB, no swap and 1,800 seconds. The registered parallel memory stressor was retained. Whole-project storage census included Blade and G15, with 9,663,676,416 bytes reserved before each cell under the 95,000,000,000-byte admission/stop threshold. G15 hosted no installation guest; Fedora 45 on G15 receives no product-environment credit from this checkpoint.

- debian official image: [debian-13-genericcloud-amd64-20261001-2618.qcow2](https://cloud.debian.org/images/cloud/trixie/20261001-2618/debian-13-genericcloud-amd64-20261001-2618.qcow2); sha512 `f46f0671a6e5bdec5291ab8972bae2f10e5408c2f64a74078f11efc2f06a436a9d0313ed50e0472542eeabf780e9f7c792ac0a314c6c20507fcd9fd81b468c3d`.
- fedora official image: [Fedora-Cloud-Base-Generic-44-1.7.x86_64.qcow2](https://dl.fedoraproject.org/pub/fedora/linux/releases/44/Cloud/x86_64/images/Fedora-Cloud-Base-Generic-44-1.7.x86_64.qcow2); sha256 `28680fe5b371a5a82ebf43a31926e086a168e59949d03969c5093e7071f90b7f`.

OS names describe these tested environments, not a general compatibility claim. Fedora acceptance retained the registered enforcing-SELinux and standalone-edge/server-companion checks. The raw guest/environment observations are retained with each case.

## Original ten fresh cells

| Case | Family | Kind | Guest acceptance exit | Controller / independent grade | Native receipt SHA-256 |
| --- | --- | --- | --- | --- | --- |
| `spindle-cadence-deb-life-03-fresh-05-credential-05` | debian | positive | 0 | 0 / 0 | `7e1bca8c00e4f514a5e5743fa2fd7884c685c6a5b63078fe1b0ed3986303cdba` |
| `spindle-cadence-rpm-life-04-credential-05` | fedora | positive | 0 | 0 / 0 | `52fe2e8e7d04da8b1d28cad872f769255eefaa3c695d3889646cd27b1a465fec` |
| `spindle-cadence-deb-pending-refusal-04-credential-05` | debian | producer-refusal | 0 | 0 / 0 | `233c4e07157bec3eef0be952c106e6d51955423c2ee8bab71d9c9bf79a405e28` |
| `spindle-cadence-deb-writer-refusal-04-credential-05` | debian | producer-refusal | 0 | 0 / 0 | `be054e90f824e97d6b28d6c9aee0e8ac190d48e79599bda31e3c2a7b1dfeea4d` |
| `spindle-cadence-deb-mut-root-user-01-credential-05` | debian | package-mutation | 1 | 0 / 0 | `15cc0b7c390dbe19f2da63b4ecf69bc8799af5c8694bda17722f8e2188924eae` |
| `spindle-cadence-rpm-mut-root-user-01-credential-05` | fedora | package-mutation | 1 | 0 / 0 | `e68cc756908427dd74bb882af1f729e7a09f1cff074541d52f164eb0f40f9e5f` |
| `spindle-cadence-deb-mut-no-collision-check-02-credential-05` | debian | package-mutation | 1 | 0 / 0 | `468f095be65deecba2af3a6f8779a3ce38a6f8662d9b710a9710a953d171290e` |
| `spindle-cadence-rpm-mut-no-collision-check-01-credential-05` | fedora | package-mutation | 1 | 0 / 0 | `98ccd49a166e052ba425e4d186a4e385bad0b17fc32d84c4a0687ab2a2e70b46` |
| `spindle-cadence-deb-mut-no-memory-max-01-credential-05` | debian | package-mutation | 1 | 0 / 0 | `5b08fc2d3a5aae329a5f2ca426659259bdac8f351acbb5c43a2dbeead2e16f39` |
| `spindle-cadence-rpm-mut-no-memory-max-01-credential-05` | fedora | package-mutation | 1 | 0 / 0 | `5be0f89ab91e68bb377a7dedb788e2543f04ed14e7f759e3e434bb56597aadfb` |

Both positive cells completed all 17 installation checks and the registered upgrade, original-root pause/stable-ACK capture, distinct reboot, removal/data-preservation and reset observations. The two producer controls refused missing committed pending input and a live writer at their exact registered boundaries. The six mutation controls required A6 for root-user, A2a/A2b for collision admission and A8 for missing memory maximum, in each package family. Negative guest exit 1 is the expected mutation result, preserved separately from controller/grade exit 0.

Every case retained original command/resource receipts, source/package/guest bindings, raw output hashes and confirmed QEMU shutdown. The original closeout revalidated all ten per-cell grades. Its separate read-only cleanup counterexample changed only a reader view to `cleanup_confirmed=false`, received the original grader refusal and verified canonical receipt bytes unchanged.

## Commands and evidence custody

The controlled grading plan contains the literal per-cell `driver_argv`, selected owners, input hashes and expected outcomes. Drivers invoke the existing QEMU harness through `tools/resource_group.py`; the grader also runs through the registered source-profile resource guard. No alternate guest runner or new product oracle was introduced. The first two positives were graded individually; the existing thin serial dispatcher resumed the other eight only after those real grades existed.

Recorded Debian controller invocation (the plan retains each exact expanded path):

```sh
python3 -B "$DATA/results/release-execution/native-acceptance-credential-05/native-driver-postrepair-03-02.py" \
  "$DATA/results/release-execution/native-acceptance-credential-05/owner-debian.json" \
  custody-spindle-cadence-deb-life-03-fresh-05-credential-05 9663676416 \
  python3 -B tools/qualification/install/run-qemu.py \
  --package "$DATA/results/installation-package-build/spindle-cadence-01-deb-a/fabrico11y_0.1.0~alpha.1_amd64.deb" \
  --source-commit 1cb0c18570b0a5895a97732aafebb93f16fe4d90 \
  --run-id spindle-cadence-deb-life-03-fresh-05-credential-05 \
  --family debian --upgrade-from "$DATA/results/packages/predecessor/fabrico11y_0.1.0~alpha.0_amd64.deb" \
  --memory-stressor parallel \
  --native-custody-owner "$DATA/results/release-execution/native-acceptance-credential-05/owner-debian.json"
```

`DATA` was `/run/media/kmosoti/data/FabricO11y`. These variables expand to the literal argv retained in the grading plan. The driver launches the payload through `tools/resource_group.py`; original exits and containment/cleanup observations are in the hashed controller and resource receipts.

| Controlled evidence under `DATA/results/release-execution` | SHA-256 |
| --- | --- |
| `native-acceptance-credential-05/actual-ten-terminal-01.json` | `aaaee3fa53e5047dab80f4ccc3f590fd3099f874ebe0c3c8ebc6f42f8c23b871` |
| `native-acceptance-credential-05/grading-plan.json` | `3b81f6e8c3a59a244fdfbc669d2ba8b1993a73181f4df9a9d6241c6cd7463e14` |
| `native-acceptance-credential-05/native-credential-original-ten-closeout-05.json` | `b71c66864dcef6b8d2de03d72feabf59afa6386fb858627107adbacfdb4692fa` |
| `native-acceptance-credential-05/native-grader-cleanup-counterexample-01.json` | `e684764ec6702e7470e660a89d5d293a5fd2cdcb27e3f84e26b67085b6928005` |
| `native-credential-source-prerequisites-02.json` | `35a5c8c47018434955e1dbc5a948bfdfd19932f69db9b27df3758b205a57c5e8` |
| `native-credential-replay-01/verdict.json` | `e92e8d8231f2888f800e522bc4264830869fdc340180f4bf63eb8c8d6323998c` |
| `hosted-fast-dca-ci-merge-verdict-01.json` | `3ce467984d48ed6d8b989ef2fda4688e1804c92e652372491b3c2b9ea871448b` |
| `hosted-dca-extended-verdict-01.json` | `11abc01a9021a666c24434278813da43ca0cc1064a6d658d05cd9e3a7c6ff8a1` |

Raw original guest archives and failure overlays remain in controlled storage. They are not public downloads; some fixture material is private. Only this reviewed, bounded summary is public. The canonical terminal joins each native receipt, outer resource receipt, raw artifact digest and closeout proof.

## Retained failures and corrections

| Failed live run suffix | Original overall exit | Cause | Prospective correction |
| --- | --- | --- | --- |
| `deb-life-03-fresh-01` | 2 | Intentional pause sidecar rejected as unexpected Spool input | Validate original marker bytes, private metadata, exact paused profile, boot and original bounded pause/application commands |
| `deb-life-03-fresh-02-pause-02` | 2 | One-shot resume saw connection refused after service-start | Reuse the bounded read-only readiness query before issuing resume once |
| `deb-life-03-fresh-03-restart-03` | 2 | Active stream never had adjacent equal high waters despite new commits and ACKs | Latch one new observed pre-pause target; retain unchanged stable paused-prefix drain |
| `deb-life-03-fresh-04-active-04` | 2 | Whole credential record equality included expected enrollment state changes | Require exact 1/active,1/active,2/paused,4/paused states; normalize only those two fields in comparison copies |

All four failures retain their original outcomes and separately verified failure archives. No stopped replay or passing subset converted them into accepted live runs. The fourth full stopped bundle failed on the previous reader and passed repaired host admission plus both unchanged pinned Rust cutoff invocations; it remained diagnostic, followed by the fresh accepted fifth run. The first restart-source test run also retained its clock-origin assertion failure before correction.

## Verification and limits

At the final native harness revision, 135 native controls, 74 cross-family source controls and the three manual documentation checks exited0 with confirmed outer stops. The advancing active-prefix, restarted-listener and genuine paused-sidecar counterexamples reached the prior semantic refusals rather than missing APIs. Credential-state mutations preserve immutable credential identity checks. The independent delivery/query/rate Python oracles are unchanged.

[Current fast workflow](https://github.com/kmosoti/FabricO11y/actions/runs/39957557339) and [extended workflow](https://github.com/kmosoti/FabricO11y/actions/runs/39957557555) succeeded. Their original receipt archives were hashed and verified using the unchanged Rust receipt verifier at real CI checkout `30360d8dd2729052fabc19641eba44f28006c68a`; its complete tree matches harness `dca07d10a82f2afa33ea9e71f97f9dbf732edee8` and merge `98be5a1c390446c6777268f29d7b322be83f592d`. The focused security workflow was not triggered by these native/docs-only changes; prior exact-product security evidence is retained separately, not relabelled as a new security run.

The pause timestamp join assumes no guest wall-clock step within its existing 30-second application interval; original realtime intervals and monotonic command durations are retained. Kernel versions were not separately enumerated in these guest receipt summaries; the pinned official image identities and captured package/systemd observations are the environment evidence here. No numerical speedup, physical/mobile passkey compatibility or physical power-loss result follows from these installation cells.

Registered contracts: [native custody](https://github.com/kmosoti/FabricO11y/blob/dca07d10a82f2afa33ea9e71f97f9dbf732edee8/docs/experiments/formal/installation-native-custody-protocol.md), [native cutoff](https://github.com/kmosoti/FabricO11y/blob/dca07d10a82f2afa33ea9e71f97f9dbf732edee8/docs/experiments/formal/native-cutoff-adapter-protocol.md), [release gates](https://github.com/kmosoti/FabricO11y/blob/dca07d10a82f2afa33ea9e71f97f9dbf732edee8/docs/milestones/release-readiness.md#release-gates).

# Replacement native installation custody: first failure and repair

Status: source correction verified; native installation acceptance incomplete.
All records below belong to the exact replacement packages, not historical8fb.
DATA means `/run/media/kmosoti/data/FabricO11y`.

## Actual first guest attempt

[Failure record](https://github.com/kmosoti/FabricO11y/issues/41#issuecomment-6208009152),
[actual merged ancestor binding](https://github.com/kmosoti/FabricO11y/issues/59#issuecomment-6207942235).
Clean harness `da250b7ab135374d1231ab66f2a454e367884fec` was verified ancestor of
actual main `76d3da6fc91ebe155009a17acefe48077cfe9073` before launch. Product freeze
e078ba23/source28bcdf7, exact DEB SHA256
`2a555bec6334fde6774d21c414d7d42e041c39ca170e3a30fd3676e134b9f593`.

Exact command, through registered e492bff0 native driver/ac372c38 owner and
required resource launcher:

```
python3 -B tools/qualification/install/run-qemu.py --package DATA/results/installation-package-build/replacement-tls-01-deb-a/fabrico11y_0.1.0~alpha.1_amd64.deb --source-commit 28bcdf7ac833ab634d3b130b85cb2a0aa47eb7a8 --run-id replacement-deb-life-01 --family debian --upgrade-from DATA/results/packages/predecessor/fabrico11y_0.1.0~alpha.0_amd64.deb --memory-stressor parallel --native-custody-owner DATA/results/installation-native-custody/native-pipeline-replacement-01/native-owner-debian.json
```

Started04:15:35Z, stopped04:19:30Z on2026-10-16. Guest acceptance A1–A12 exited0,
`fails=0 not_run=0`; lifecycle upgrade failed before first native snapshot with
`ValueError: unexpected or failed Spool input`. Native transfer admission was
incomplete. Actual outerexit2, stop_confirmed=true, QEMU cleanup=true. No second
cell started. Failed original disk remains at
`DATA/scratch/installation-native-custody-replacement-deb-life-01/guest.qcow2`;
raw export/logs/receipts remain in
`DATA/results/installation-native-custody/replacement-deb-life-01`.

Outer3d97d9c8 receiptSHA256
e5e6f75d9d4af52de50ecb8685d2d9a02d942bc35413921a75f90f5021cb5e3f;
logSHA256 f2a81fb0afd4b2222e95ca4d711150393bb77856dfa4e4f9522702f8920d0924.
Whole-DATA census admitted9GiB beneath95GB; host7/8GiB, no swap,
VM2vCPU/6144MiB/8GiB, lifecycle180s, resource deadline1800s.

## Retained stopped-disk diagnostics

Both diagnostics used read-only qemu-img conversion and owned sparse partition
copies, original-hash before/after and strict18GiB reservation. No original
writes or journal replay. Disposable copies removed in finally.

Diagnostic01 stopped04:27:41Z, outerexit0/stoptrue, **inconclusive**:
debugfs returned0 despite a block-bitmap-checksum failure and filesystem not open.
Its empty inventory/export is not evidence of input availability.
Outer45465970 receiptSHA256
2d1c2beca23c0229df1ab0e5a147652d141d85f7ef91cbbf47caa3b05a31cdc2.

Diagnostic02 stopped04:32:28Z, outerexit0/stoptrue; debugfs1.47.3 `-n` bypassed
metadata checksums on disposable copies only. It required actual nonempty
inventory/export; retained sfdisk sector units512, root offset134217728,
original ext superblock, versions/features and export hashes. The ext4 image
needed journal recovery and exported ACK inode was stale. Therefore these are
**diagnostic bytes only, not a valid stopped snapshot or filesystem integrity**.
Private guest UID/GID987 mode0600 `applied-config.json` contained134bytes:

```
{"revision":1,"paused":false,"logs":["/var/log/fabric-accept/allowed.log","/var/log/fabric-accept/denied.log"],"metric_interval_s":15}
```

Source RemoteView independently defines those typed fields and synced rename.
Both inspections verified original qcowSHA256 unchanged:
7d87a7288baa941cfe030eae9a00f87154c57e2f1aabc7bea084e0bcd014fc12.
Diagnostic02 outera16f7786 receiptSHA256
e022ddbece8d6e855469c719ec482fe91577aef05452a91c3d0ff9245c8e712d;
logSHA2560cf78fd146945bb7ac64ad567861f68b66ef3c7ff016761becbb91aac32a3d03.
Original paths `stopped-inspection-01` and `stopped-inspection-02` retain every
command/exit/stdout/stderr, semantic limitation and cleanup receipt.

## Separate source correction and verification

[Prospective commands](https://github.com/kmosoti/FabricO11y/issues/59#issuecomment-6208191829).
Protocol/control commit3fa2d77 precedes implementation8bda65e. Unknown/temp/failure
markers still refuse. The reader validates exact typed, duplicate-safe/private
bounded configuration metadata and retains original bytes. The finite #41
lifecycle has no configuration mutation; unchanged metadata joins remain required.
Raw root export now precedes semantic parsing. Package bytes/oracles unchanged.
Measured reader545/ceiling550; producer236/ceiling240; caller355/ceiling355.

Actual red command at clean3fa2d77:

```
env PYTHONPATH=tools/qualification/install:tools/qualification python3 -B -m unittest -v test_custody_native.AppliedConfigurationControls.test_original_applied_configuration_is_preserved test_custody_capture.CaptureAdmissionControls.test_original_raw_tree_survives_semantic_reader_refusal
```

Two methods exited1/stoptrue04:38:24Z: one actual sidecar-shape assertionfailure,
one FileNotFoundError from absent pre-parser raw export. Neither is a detected
invalid-custody negative. LogSHA256
eee78241a6a0a66272cb92b614b825b71e96e5f2ff8819286a2506dd1a1944b1;
outere9f61cc5 receiptSHA256
da3c37ba04d35f2591847ef191a221f7f96cced9d7013fc1b5faf705b77f1d1f.

Actual green command at clean8bda65e44f428d3f6c99404f164a32cc6951b416:

```
env PYTHONPATH=tools/qualification/install:tools/qualification python3 -B -m unittest -v test_custody_witness test_custody_native test_custody_capture
```

62methods exited0, no skips, stoptrue04:38:39Z, allfive new methods plus historical
methods in those modules retained. Required resource launcher,1GiB fresh reserve,
whole-DATA census/no swap and clean source before/after; launcher scratch removed.
LogSHA2563eb43037b3325b112b07f7c8142ea328f692671534ac6a1fb160d0b60eb7a72a;
outer20d5f512 receiptSHA256
d79bc849b962b6c022d31541baa1dd880f5fe18521726562ebce024c2c20717d.

Fresh [X224-repair-02 conditional pipeline](https://github.com/kmosoti/FabricO11y/issues/59#issuecomment-6208224580)
retains the same four cases/resources with unique02runIDs. Actual merged runtime,
fresh source/owner/driver bindings and exclusive scheduler clearance remain
required before any restart. No source result supplies native acceptance.

## Independent host configuration join

[Prospective control](https://github.com/kmosoti/FabricO11y/issues/59#issuecomment-6208330909),
[actual result](https://github.com/kmosoti/FabricO11y/issues/59#issuecomment-6208353778).
Only install/run-qemu.py and synthetic tests call admit_transfer; owner-guide
configuration revisions are unaffected. Prospective28228da updates complete
literal bundles to include original configuration and registers coherently
rehashed absent/paused=true copies across every phase. On28228da the positive
baseline passed, but both invalid copies were accepted: two actual assertion
failures/no errors, exit1/stoptrue04:50:54Z. This independently exposed a missing
host join; no arbitrary API/setup failure counted as negative detection.
Redouter433b3f4b receiptSHA256
0cd3e97c731881395242d0b833db72aec9c626efe6660786b781dc2644224a79;
logSHA256e01cc385619442e90cccabb25cdae7d9afe5a84e8c9789ad0aa47cc0022052b7.

Implementationad49505/115e4a4 adds explicit host presence, original byte/metadata
and shared exact profile validation. Actual final pin
3b485bee022198086c0a70175751391a71f6f060 ran the same three custody modules:
**63methods, exit0, no skips, stoptrue04:51:15Z**. The preceding62-method result
remains attributed to8bda. Greenouterfa74e644 receiptSHA256
9309f15235dcd46bdab0d393abb87f2ebd86c7e519eacc5bfb30dad2d81b69eb;
logSHA256da43ad26f9650094d75b25a5e90f961a7bed2a74a7e8cdfbae7b2cab09902db2.
Required launcher/strictcensus/fresh1GiB/no swap, clean source before/after and
stopped launcher temporary cleanup remain recorded. Actual line counts:
reader547(max550), producer238(max240), caller360(max365), combined598(max605),
prospectively registered in the separate control commit. No package bytes,
oracles, resource/deadline or historical controls changed.

The exact02cases/commands remain; only expected repaired runtime hashes changed
in preserved conditional-plan-host-join.json SHA256
859f738ee431027fa5fc3efeeb65bca01ff2c5f206b2bc46ba86fc54daf82169.
Merged-runtime/fresh-owner/driver binding and actual native execution remain
pending; source success is not package acceptance.

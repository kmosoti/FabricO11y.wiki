# Installation checker prerequisite results

These are source-only checker results, not guest/package acceptance. #41 native lifecycle and custody remain pending. Results belong to the exact revision and are not reused as a qualification claim for another revision.

At8b5d3329cb03d6c470f24b5dba46fba03121804e, the five-method red selection had seven intended failures across two failing methods: incomplete/failed service-removal observations and unreadable lifecycle audit evidence. It exited1 with confirmed stop. Atce387f75610bc4bac82955fbb722c9d61e4fcbc1, all nine checker tests and shellsyntax exited0 with confirmed stop. BaselineFedoraF3 unreadable-audit coverage was subsequently found incomplete by C-aud-10; its new42e45f5 control and correction are not run here.

Atfcd57f62581a243fad34c61a258acb760cbdfce8, final documentation checks used pinned Bun1.4.0, explicit childPATH and DATA-only installed dependencies/cache. check.mjs,55documentation tests and10hook tests all exited0/stopped. Earlier bareBun/unpropagated childPATH/missing node_modules attempts are retained setup failures, not documentation passes. After these checks the same node_modules inode was moved into a shared DATA dependency directory with per-worktree directory views; the post-move view has not yet been executed. Shared dependencies must remain immutable.

All project checks ran inside resource_group default16/20GiB/noSwap/1800s, serial full1GiB reserve/fresh95GB census. Exact commands and receipts:

## installation-prerequisite-checker-red-03

OuterreceiptSHA `6a44d6c49c924f5eabc9ac7b062c9a0947a7cae2502547138a1f01ac0d1fa4b4`

```json
{
  "label": "installation-prerequisite-checker-red-03",
  "command": [
    "python3",
    "-B",
    "tools/qualification/install/test_run_qemu.py",
    "InstallationShellControls",
    "MutationGradingTests.test_expected_rpm_mutation_cleans_only_confirmed_stopped_scratch"
  ],
  "delegated": false,
  "frozen": null,
  "scope": "harness controls only; no candidate acceptance evidence",
  "harness_revision": "8b5d3329cb03d6c470f24b5dba46fba03121804e",
  "source_status_before": "",
  "storage_root": "/run/media/kmosoti/data/FabricO11y",
  "admission_bytes": 89180821589,
  "admission_observation": {
    "data_bytes": 89180821589,
    "regular_path_bytes": 89180786332,
    "path_count": 446828,
    "uid": 0,
    "gid": 0,
    "attempt": 1
  },
  "reserved_bytes": 1073741824,
  "observations": [],
  "started_utc": "2026-10-13T01:02:10.566720+00:00",
  "state": "completed",
  "log": "/run/media/kmosoti/data/FabricO11y/results/service-opening-candidate/installation-prerequisite-checker-red-03.log",
  "launcher_exit": 1,
  "exit": 1,
  "source_status_after": "",
  "finished_utc": "2026-10-13T01:02:11.573900+00:00",
  "log_sha256": "accc6c250b667e9a8b86664e4e8d6c354118a730430c7b36fed85ababb93c397",
  "resource_receipts": [
    {
      "path": "/run/media/kmosoti/data/FabricO11y/results/service-opening-candidate/resource-containment/fabric-work-2695a6ced7364e81b8b03fca7342346e.json",
      "sha256": "550590c2825722814c48e6a019a744b2a02de54b7bb284dba2ce3ad7dd24f65d",
      "exit": 1,
      "stop_confirmed": true,
      "retained_failure_evidence": "/run/media/kmosoti/data/FabricO11y/evidence/fabric-work-2695a6ced7364e81b8b03fca7342346e"
    }
  ]
}
```

## installation-prerequisite-checker-green-03

OuterreceiptSHA `9515b313abe738cb6a500bea6fa265cd5a9fae3899444cc5ad0e5875b29f6795`

```json
{
  "label": "installation-prerequisite-checker-green-03",
  "command": [
    "python3",
    "-B",
    "tools/qualification/install/test_run_qemu.py"
  ],
  "delegated": false,
  "frozen": null,
  "scope": "harness controls only; no candidate acceptance evidence",
  "harness_revision": "ce387f75610bc4bac82955fbb722c9d61e4fcbc1",
  "source_status_before": "",
  "storage_root": "/run/media/kmosoti/data/FabricO11y",
  "admission_bytes": 89225649997,
  "admission_observation": {
    "data_bytes": 89225649997,
    "regular_path_bytes": 89225614740,
    "path_count": 447644,
    "uid": 0,
    "gid": 0,
    "attempt": 1
  },
  "reserved_bytes": 1073741824,
  "observations": [],
  "started_utc": "2026-10-13T01:13:16.460093+00:00",
  "state": "completed",
  "log": "/run/media/kmosoti/data/FabricO11y/results/service-opening-candidate/installation-prerequisite-checker-green-03.log",
  "launcher_exit": 0,
  "exit": 0,
  "source_status_after": "",
  "finished_utc": "2026-10-13T01:13:17.465926+00:00",
  "log_sha256": "a77f13b9a487d5a928e54cb437e007c20e7a2ec8255b3fdb3bfd1ff37598d6d9",
  "resource_receipts": [
    {
      "path": "/run/media/kmosoti/data/FabricO11y/results/service-opening-candidate/resource-containment/fabric-work-8614087400604c0baf3054add47e4840.json",
      "sha256": "5a29865387ea8ff2778e38900b5c27f8db3411b3873306227e1ddbe3d629fc40",
      "exit": 0,
      "stop_confirmed": true,
      "retained_failure_evidence": null
    }
  ]
}
```

## installation-prerequisite-shell-syntax-01

OuterreceiptSHA `f40f596dbff9c378f4bf5b164782780c5de5ec664316a2ec9cbc3e1d7f2cf6bc`

```json
{
  "label": "installation-prerequisite-shell-syntax-01",
  "command": [
    "bash",
    "-n",
    "tools/qualification/install/acceptance.sh",
    "tools/qualification/install/lifecycle.sh"
  ],
  "delegated": false,
  "frozen": null,
  "scope": "harness controls only; no candidate acceptance evidence",
  "harness_revision": "ce387f75610bc4bac82955fbb722c9d61e4fcbc1",
  "source_status_before": "",
  "storage_root": "/run/media/kmosoti/data/FabricO11y",
  "admission_bytes": 89226223432,
  "admission_observation": {
    "data_bytes": 89226223432,
    "regular_path_bytes": 89226188175,
    "path_count": 447651,
    "uid": 0,
    "gid": 0,
    "attempt": 1
  },
  "reserved_bytes": 1073741824,
  "observations": [],
  "started_utc": "2026-10-13T01:17:04.149288+00:00",
  "state": "completed",
  "log": "/run/media/kmosoti/data/FabricO11y/results/service-opening-candidate/installation-prerequisite-shell-syntax-01.log",
  "launcher_exit": 0,
  "exit": 0,
  "source_status_after": "",
  "finished_utc": "2026-10-13T01:17:05.155474+00:00",
  "log_sha256": "8f3a26079a047c0a5ccf41a490872765cd4d56955803959597c76905a506e4d2",
  "resource_receipts": [
    {
      "path": "/run/media/kmosoti/data/FabricO11y/results/service-opening-candidate/resource-containment/fabric-work-2128df1b5ffd4e76ab0447a9231971ad.json",
      "sha256": "1261c1813bd4721045f7dd6ea5984cb6f7baba5881578cb855a806ca5bb1c5b5",
      "exit": 0,
      "stop_confirmed": true,
      "retained_failure_evidence": null
    }
  ]
}
```

## installation-prerequisite-docs-data-drive-final-01

OuterreceiptSHA `60236f8649f84cfa6064b93076f9abd3bd17cecbe07b6d89f98549662c49c058`

```json
{
  "label": "installation-prerequisite-docs-data-drive-final-01",
  "command": [
    "env",
    "PATH=/run/media/kmosoti/data/FabricO11y/tools/bun-1.4.0:/usr/local/bin:/usr/bin:/bin",
    "BUN_INSTALL_CACHE_DIR=/run/media/kmosoti/data/FabricO11y/tools/docs-bun-cache",
    "/run/media/kmosoti/data/FabricO11y/tools/bun-1.4.0/bun",
    "tools/docs/check.mjs"
  ],
  "delegated": false,
  "frozen": null,
  "scope": "harness controls only; no candidate acceptance evidence",
  "harness_revision": "fcd57f62581a243fad34c61a258acb760cbdfce8",
  "source_status_before": "",
  "storage_root": "/run/media/kmosoti/data/FabricO11y",
  "admission_bytes": 89530907679,
  "admission_observation": {
    "data_bytes": 89530907679,
    "regular_path_bytes": 89530860422,
    "path_count": 472261,
    "uid": 0,
    "gid": 0,
    "attempt": 1
  },
  "reserved_bytes": 1073741824,
  "observations": [],
  "started_utc": "2026-10-13T01:41:06.758570+00:00",
  "state": "completed",
  "log": "/run/media/kmosoti/data/FabricO11y/results/service-opening-candidate/installation-prerequisite-docs-data-drive-final-01.log",
  "launcher_exit": 0,
  "exit": 0,
  "source_status_after": "",
  "finished_utc": "2026-10-13T01:41:08.765048+00:00",
  "log_sha256": "8c33a13b82d511eb35766d53fa7c81d1b39f895b819dcfc439accfbf09bb82f7",
  "resource_receipts": [
    {
      "path": "/run/media/kmosoti/data/FabricO11y/results/service-opening-candidate/resource-containment/fabric-work-8c5340839f6242a386399ef50bc69b1a.json",
      "sha256": "23d80d34f34d5f3e85801049014f557d7f4b179dd8b6b4481394fbfe5dcaffcc",
      "exit": 0,
      "stop_confirmed": true,
      "retained_failure_evidence": null
    }
  ]
}
```

## installation-prerequisite-docs-tests-data-drive-final-01

OuterreceiptSHA `7ba1f86d22afb78fb0bc565a2abe901715f65bab03b2f0a2d98931fe3ff625a5`

```json
{
  "label": "installation-prerequisite-docs-tests-data-drive-final-01",
  "command": [
    "env",
    "PATH=/run/media/kmosoti/data/FabricO11y/tools/bun-1.4.0:/usr/local/bin:/usr/bin:/bin",
    "BUN_INSTALL_CACHE_DIR=/run/media/kmosoti/data/FabricO11y/tools/docs-bun-cache",
    "/run/media/kmosoti/data/FabricO11y/tools/bun-1.4.0/bun",
    "tools/docs/check.test.mjs"
  ],
  "delegated": false,
  "frozen": null,
  "scope": "harness controls only; no candidate acceptance evidence",
  "harness_revision": "fcd57f62581a243fad34c61a258acb760cbdfce8",
  "source_status_before": "",
  "storage_root": "/run/media/kmosoti/data/FabricO11y",
  "admission_bytes": 89530913633,
  "admission_observation": {
    "data_bytes": 89530913633,
    "regular_path_bytes": 89530866376,
    "path_count": 472265,
    "uid": 0,
    "gid": 0,
    "attempt": 1
  },
  "reserved_bytes": 1073741824,
  "observations": [],
  "started_utc": "2026-10-13T01:41:39.301442+00:00",
  "state": "completed",
  "log": "/run/media/kmosoti/data/FabricO11y/results/service-opening-candidate/installation-prerequisite-docs-tests-data-drive-final-01.log",
  "launcher_exit": 0,
  "exit": 0,
  "source_status_after": "",
  "finished_utc": "2026-10-13T01:41:59.308974+00:00",
  "log_sha256": "e026b0ed1ddd11bb508cfb3e6dca7e287a4e76ed0aa042148d59ecde55c50269",
  "resource_receipts": [
    {
      "path": "/run/media/kmosoti/data/FabricO11y/results/service-opening-candidate/resource-containment/fabric-work-0d688ba161c14f43bf47f51ea8ccde01.json",
      "sha256": "241c60623850a21264cd98610bae5ae02f9605afd90ab160c0b98f76855a2a92",
      "exit": 0,
      "stop_confirmed": true,
      "retained_failure_evidence": null
    }
  ]
}
```

## installation-prerequisite-hooks-data-drive-final-01

OuterreceiptSHA `b7d5b438311a5ec26bbf160d7bbb7aefc5d1bcb663414826fac6351bf47ffba0`

```json
{
  "label": "installation-prerequisite-hooks-data-drive-final-01",
  "command": [
    "env",
    "PATH=/run/media/kmosoti/data/FabricO11y/tools/bun-1.4.0:/usr/local/bin:/usr/bin:/bin",
    "BUN_INSTALL_CACHE_DIR=/run/media/kmosoti/data/FabricO11y/tools/docs-bun-cache",
    "python3",
    "-B",
    "tools/docs/test_hooks.py"
  ],
  "delegated": false,
  "frozen": null,
  "scope": "harness controls only; no candidate acceptance evidence",
  "harness_revision": "fcd57f62581a243fad34c61a258acb760cbdfce8",
  "source_status_before": "",
  "storage_root": "/run/media/kmosoti/data/FabricO11y",
  "admission_bytes": 89530929849,
  "admission_observation": {
    "data_bytes": 89530929849,
    "regular_path_bytes": 89530882592,
    "path_count": 472269,
    "uid": 0,
    "gid": 0,
    "attempt": 1
  },
  "reserved_bytes": 1073741824,
  "observations": [],
  "started_utc": "2026-10-13T01:42:44.400068+00:00",
  "state": "completed",
  "log": "/run/media/kmosoti/data/FabricO11y/results/service-opening-candidate/installation-prerequisite-hooks-data-drive-final-01.log",
  "launcher_exit": 0,
  "exit": 0,
  "source_status_after": "",
  "finished_utc": "2026-10-13T01:42:46.405829+00:00",
  "log_sha256": "4a5bcd65c0579d1516414129b9cbb34694176ba1a91e1a04529b909eb80ee746",
  "resource_receipts": [
    {
      "path": "/run/media/kmosoti/data/FabricO11y/results/service-opening-candidate/resource-containment/fabric-work-2f214fe9839f456490236696b704750c.json",
      "sha256": "cedfa14fe0c32b248d9b52cfa548e5871c3a1f98e086bc62ad4c51984f783d9d",
      "exit": 0,
      "stop_confirmed": true,
      "retained_failure_evidence": null
    }
  ]
}
```

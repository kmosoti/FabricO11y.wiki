# Source prerequisite verification: current revisions

Exact pre-flight X-099/C-055 and corrected hook environment X-101/X-102/C-057/C-058. No guest/browser/native clock admission or candidate acceptance is implied.

Clockd33 lifecycle-red03 reproduced four methods/eight assertion failures, exit1/stopped. Earlier red01/red02 are import setup failures; red02 outerPYTHONPATH was not forwarded by the launcher. Production nowa74ab66bae81197d8f7a22f61ccba1a686b7a79e (net+67within85) passed all9 source controls, exit0/stopped. Frozen SHA/dev/inode/map witnesses and process ownership/diagnostics are tested; the actual native compiled binding remains NOT RUN.

Installer baseline F3 at42e45f5: one method, only grep_error=True failed, exit1/stopped. Codef437f0e now rejects grep-read errors. Final clean PR66head db5b9d86ff70795a4b7ecec046b60d07d8e4bb1a: all10checker methods, bash-n on acceptance/run/lifecycle, DATA Bun1.4.0 docs checker,55/55docsprobes,10/10hookmethods each exit0/stopped. Locked DATA dependency entry view works after move; no dependency install was requested.

Hook attempt02 failed before tests because DATA Bun was absent from that command's PATH, exit1/stopped with failed scratch preserved. Corrected03 puts the same DATA PATH/cache environment inside the capped command; same source/driver/limits, unique label, explicit pre-flight ACK. No setup failure is relabelled passed.

Historical remote fcd57f6 fast38333544753 and extended38333544797 both succeeded only on that head. Final-head hosted CI/delta remain pending after one final push; merge belongs to owner and must preserve commits. No new VM/package result and no deployment qualification.

## console-clock-lifecycle-red-01

Command `["python3", "-B", "-m", "unittest", "discover", "-s", "tools/ui", "-p", "test_session_clock.py", "-v", "-k", "SessionClockLifecycleTests"]`; exit1; revision `d33fb339db7a78af774e7a33911b2ec6dca22a8b`; actual log SHA256 `543c73c3146136e9c4847b52ab02a45604e24702f853942cc0cfc2ea5f3f35e3`.

### console-clock-lifecycle-red-01.json

SHA256 `0472bd01c4b9d9469c0848b1d9f493a17717118793228fe0eceb6baa7ddf6dbf`.

```json
{
  "label": "console-clock-lifecycle-red-01",
  "command": [
    "python3",
    "-B",
    "-m",
    "unittest",
    "discover",
    "-s",
    "tools/ui",
    "-p",
    "test_session_clock.py",
    "-v",
    "-k",
    "SessionClockLifecycleTests"
  ],
  "delegated": false,
  "frozen": null,
  "scope": "harness controls only; no candidate acceptance evidence",
  "harness_revision": "d33fb339db7a78af774e7a33911b2ec6dca22a8b",
  "source_status_before": "",
  "storage_root": "/run/media/kmosoti/data/FabricO11y",
  "admission_bytes": 89533488160,
  "admission_observation": {
    "data_bytes": 89533488160,
    "regular_path_bytes": 89533431152,
    "path_count": 472317,
    "uid": 0,
    "gid": 0,
    "attempt": 1
  },
  "reserved_bytes": 1073741824,
  "observations": [],
  "started_utc": "2026-10-13T02:12:23.819446+00:00",
  "state": "completed",
  "log": "/run/media/kmosoti/data/FabricO11y/results/service-opening-candidate/console-clock-lifecycle-red-01.log",
  "launcher_exit": 1,
  "exit": 1,
  "source_status_after": "",
  "finished_utc": "2026-10-13T02:12:24.826115+00:00",
  "log_sha256": "543c73c3146136e9c4847b52ab02a45604e24702f853942cc0cfc2ea5f3f35e3",
  "resource_receipts": [
    {
      "path": "/run/media/kmosoti/data/FabricO11y/results/service-opening-candidate/resource-containment/fabric-work-77d72b94c6584adca9875707e284f6d5.json",
      "sha256": "6d570433b50cd883739d59ab175975bfa386cfc187583ee7e64c7ac8d5fe7429",
      "exit": 1,
      "stop_confirmed": true,
      "retained_failure_evidence": "/run/media/kmosoti/data/FabricO11y/evidence/fabric-work-77d72b94c6584adca9875707e284f6d5"
    }
  ]
}

```

### fabric-work-77d72b94c6584adca9875707e284f6d5.json

SHA256 `6d570433b50cd883739d59ab175975bfa386cfc187583ee7e64c7ac8d5fe7429`.

```json
{
  "unit": "fabric-work-77d72b94c6584adca9875707e284f6d5",
  "command": [
    "python3",
    "-B",
    "-m",
    "unittest",
    "discover",
    "-s",
    "tools/ui",
    "-p",
    "test_session_clock.py",
    "-v",
    "-k",
    "SessionClockLifecycleTests"
  ],
  "exit": 1,
  "wrapper_exit": 1,
  "command_receipt": {
    "unit": "fabric-work-77d72b94c6584adca9875707e284f6d5",
    "command": [
      "python3",
      "-B",
      "-m",
      "unittest",
      "discover",
      "-s",
      "tools/ui",
      "-p",
      "test_session_clock.py",
      "-v",
      "-k",
      "SessionClockLifecycleTests"
    ],
    "cgroup": "/sys/fs/cgroup/user.slice/user-1000.slice/user@1000.service/app.slice/fabric-work-77d72b94c6584adca9875707e284f6d5.service",
    "state": "completed",
    "exit": 1,
    "resource_observation": "command_return_before_service_stop",
    "resources": {
      "memory.peak": "26181632",
      "memory.events": "low 0\nhigh 0\nmax 0\noom 0\noom_kill 0\noom_group_kill 0\nsock_throttled 0",
      "cpu.stat": "usage_usec 126565\nuser_usec 105483\nsystem_usec 21082\nnice_usec 0\ncore_sched.force_idle_usec 0\nnr_periods 0\nnr_throttled 0\nthrottled_usec 0\nnr_bursts 0\nburst_usec 0"
    }
  },
  "stop_confirmed": true,
  "stop_error": null,
  "started_unix": 1791857543.857425,
  "elapsed_s": 0.21291232109069824,
  "storage_root": "/run/media/kmosoti/data/FabricO11y",
  "temporary": "/run/media/kmosoti/data/FabricO11y/scratch/work-hddod7xk",
  "temporary_removed": true,
  "retained_failure_evidence": "/run/media/kmosoti/data/FabricO11y/evidence/fabric-work-77d72b94c6584adca9875707e284f6d5",
  "memory_high_bytes": 17179869184,
  "memory_max_bytes": 21474836480,
  "swap_max_bytes": 0,
  "runtime_max_seconds": 1800,
  "delegated": false
}

```

## console-clock-lifecycle-red-02

Command `["python3", "-B", "-m", "unittest", "discover", "-s", "tools/ui", "-p", "test_session_clock.py", "-v", "-k", "SessionClockLifecycleTests"]`; exit1; revision `d33fb339db7a78af774e7a33911b2ec6dca22a8b`; actual log SHA256 `9e671cf990d1f406cf3a1cf156ddec6c33a6439542fd38a3f5c634564a9cd12e`.

### console-clock-lifecycle-red-02.json

SHA256 `564fd92c45e2d4d18772cdd05ec198e2745c4e078740b698d929c8eb53ef5422`.

```json
{
  "label": "console-clock-lifecycle-red-02",
  "command": [
    "python3",
    "-B",
    "-m",
    "unittest",
    "discover",
    "-s",
    "tools/ui",
    "-p",
    "test_session_clock.py",
    "-v",
    "-k",
    "SessionClockLifecycleTests"
  ],
  "delegated": false,
  "frozen": null,
  "scope": "harness controls only; no candidate acceptance evidence",
  "harness_revision": "d33fb339db7a78af774e7a33911b2ec6dca22a8b",
  "source_status_before": "",
  "storage_root": "/run/media/kmosoti/data/FabricO11y",
  "admission_bytes": 89557153875,
  "admission_observation": {
    "data_bytes": 89557153875,
    "regular_path_bytes": 89557096867,
    "path_count": 472334,
    "uid": 0,
    "gid": 0,
    "attempt": 1
  },
  "reserved_bytes": 1073741824,
  "observations": [],
  "started_utc": "2026-10-13T02:16:14.850605+00:00",
  "state": "completed",
  "log": "/run/media/kmosoti/data/FabricO11y/results/service-opening-candidate/console-clock-lifecycle-red-02.log",
  "launcher_exit": 1,
  "exit": 1,
  "source_status_after": "",
  "finished_utc": "2026-10-13T02:16:15.856456+00:00",
  "log_sha256": "9e671cf990d1f406cf3a1cf156ddec6c33a6439542fd38a3f5c634564a9cd12e",
  "resource_receipts": [
    {
      "path": "/run/media/kmosoti/data/FabricO11y/results/service-opening-candidate/resource-containment/fabric-work-561c1602a1c1475ca1c27254feb1e9aa.json",
      "sha256": "68df7c3d9179b19adf5f4d459ca92942865d65a3e861a12df72cd178bdc78a91",
      "exit": 1,
      "stop_confirmed": true,
      "retained_failure_evidence": "/run/media/kmosoti/data/FabricO11y/evidence/fabric-work-561c1602a1c1475ca1c27254feb1e9aa"
    }
  ]
}

```

### fabric-work-561c1602a1c1475ca1c27254feb1e9aa.json

SHA256 `68df7c3d9179b19adf5f4d459ca92942865d65a3e861a12df72cd178bdc78a91`.

```json
{
  "unit": "fabric-work-561c1602a1c1475ca1c27254feb1e9aa",
  "command": [
    "python3",
    "-B",
    "-m",
    "unittest",
    "discover",
    "-s",
    "tools/ui",
    "-p",
    "test_session_clock.py",
    "-v",
    "-k",
    "SessionClockLifecycleTests"
  ],
  "exit": 1,
  "wrapper_exit": 1,
  "command_receipt": {
    "unit": "fabric-work-561c1602a1c1475ca1c27254feb1e9aa",
    "command": [
      "python3",
      "-B",
      "-m",
      "unittest",
      "discover",
      "-s",
      "tools/ui",
      "-p",
      "test_session_clock.py",
      "-v",
      "-k",
      "SessionClockLifecycleTests"
    ],
    "cgroup": "/sys/fs/cgroup/user.slice/user-1000.slice/user@1000.service/app.slice/fabric-work-561c1602a1c1475ca1c27254feb1e9aa.service",
    "state": "completed",
    "exit": 1,
    "resource_observation": "command_return_before_service_stop",
    "resources": {
      "memory.peak": "25255936",
      "memory.events": "low 0\nhigh 0\nmax 0\noom 0\noom_kill 0\noom_group_kill 0\nsock_throttled 0",
      "cpu.stat": "usage_usec 129976\nuser_usec 108999\nsystem_usec 20977\nnice_usec 0\ncore_sched.force_idle_usec 0\nnr_periods 0\nnr_throttled 0\nthrottled_usec 0\nnr_bursts 0\nburst_usec 0"
    }
  },
  "stop_confirmed": true,
  "stop_error": null,
  "started_unix": 1791857774.880653,
  "elapsed_s": 0.16773533821105957,
  "storage_root": "/run/media/kmosoti/data/FabricO11y",
  "temporary": "/run/media/kmosoti/data/FabricO11y/scratch/work-3dl3ldcm",
  "temporary_removed": true,
  "retained_failure_evidence": "/run/media/kmosoti/data/FabricO11y/evidence/fabric-work-561c1602a1c1475ca1c27254feb1e9aa",
  "memory_high_bytes": 17179869184,
  "memory_max_bytes": 21474836480,
  "swap_max_bytes": 0,
  "runtime_max_seconds": 1800,
  "delegated": false
}

```

## console-clock-lifecycle-red-03

Command `["env", "PYTHONPATH=tools", "python3", "-B", "-m", "unittest", "discover", "-s", "tools/ui", "-p", "test_session_clock.py", "-v", "-k", "SessionClockLifecycleTests"]`; exit1; revision `d33fb339db7a78af774e7a33911b2ec6dca22a8b`; actual log SHA256 `a707ea6f78984cb93ea42624e94ee7b6dd174905d5472f45bedb3886681529bc`.

### console-clock-lifecycle-red-03.json

SHA256 `57b6b055dd296ef0c209b3d3bf8c8cf99954d79062b6dd3e677ee2ec71b67ca2`.

```json
{
  "label": "console-clock-lifecycle-red-03",
  "command": [
    "env",
    "PYTHONPATH=tools",
    "python3",
    "-B",
    "-m",
    "unittest",
    "discover",
    "-s",
    "tools/ui",
    "-p",
    "test_session_clock.py",
    "-v",
    "-k",
    "SessionClockLifecycleTests"
  ],
  "delegated": false,
  "frozen": null,
  "scope": "harness controls only; no candidate acceptance evidence",
  "harness_revision": "d33fb339db7a78af774e7a33911b2ec6dca22a8b",
  "source_status_before": "",
  "storage_root": "/run/media/kmosoti/data/FabricO11y",
  "admission_bytes": 89591586202,
  "admission_observation": {
    "data_bytes": 89591586202,
    "regular_path_bytes": 89591529194,
    "path_count": 472347,
    "uid": 0,
    "gid": 0,
    "attempt": 1
  },
  "reserved_bytes": 1073741824,
  "observations": [],
  "started_utc": "2026-10-13T02:19:29.581345+00:00",
  "state": "completed",
  "log": "/run/media/kmosoti/data/FabricO11y/results/service-opening-candidate/console-clock-lifecycle-red-03.log",
  "launcher_exit": 1,
  "exit": 1,
  "source_status_after": "",
  "finished_utc": "2026-10-13T02:19:33.588766+00:00",
  "log_sha256": "a707ea6f78984cb93ea42624e94ee7b6dd174905d5472f45bedb3886681529bc",
  "resource_receipts": [
    {
      "path": "/run/media/kmosoti/data/FabricO11y/results/service-opening-candidate/resource-containment/fabric-work-3cc3f7945dcc46d0b35aa73080ff89ff.json",
      "sha256": "feada5bf7f72412ef0ae1951fb94d070c4aecdd70d0d73dc8768d0fe39da11e2",
      "exit": 1,
      "stop_confirmed": true,
      "retained_failure_evidence": "/run/media/kmosoti/data/FabricO11y/evidence/fabric-work-3cc3f7945dcc46d0b35aa73080ff89ff"
    }
  ]
}

```

### fabric-work-3cc3f7945dcc46d0b35aa73080ff89ff.json

SHA256 `feada5bf7f72412ef0ae1951fb94d070c4aecdd70d0d73dc8768d0fe39da11e2`.

```json
{
  "unit": "fabric-work-3cc3f7945dcc46d0b35aa73080ff89ff",
  "command": [
    "env",
    "PYTHONPATH=tools",
    "python3",
    "-B",
    "-m",
    "unittest",
    "discover",
    "-s",
    "tools/ui",
    "-p",
    "test_session_clock.py",
    "-v",
    "-k",
    "SessionClockLifecycleTests"
  ],
  "exit": 1,
  "wrapper_exit": 1,
  "command_receipt": {
    "unit": "fabric-work-3cc3f7945dcc46d0b35aa73080ff89ff",
    "command": [
      "env",
      "PYTHONPATH=tools",
      "python3",
      "-B",
      "-m",
      "unittest",
      "discover",
      "-s",
      "tools/ui",
      "-p",
      "test_session_clock.py",
      "-v",
      "-k",
      "SessionClockLifecycleTests"
    ],
    "cgroup": "/sys/fs/cgroup/user.slice/user-1000.slice/user@1000.service/app.slice/fabric-work-3cc3f7945dcc46d0b35aa73080ff89ff.service",
    "state": "completed",
    "exit": 1,
    "resource_observation": "command_return_before_service_stop",
    "resources": {
      "memory.peak": "32821248",
      "memory.events": "low 0\nhigh 0\nmax 0\noom 0\noom_kill 0\noom_group_kill 0\nsock_throttled 0",
      "cpu.stat": "usage_usec 221947\nuser_usec 183706\nsystem_usec 38241\nnice_usec 0\ncore_sched.force_idle_usec 0\nnr_periods 0\nnr_throttled 0\nthrottled_usec 0\nnr_bursts 0\nburst_usec 0"
    }
  },
  "stop_confirmed": true,
  "stop_error": null,
  "started_unix": 1791857969.610477,
  "elapsed_s": 3.0113909244537354,
  "storage_root": "/run/media/kmosoti/data/FabricO11y",
  "temporary": "/run/media/kmosoti/data/FabricO11y/scratch/work-0pruz74y",
  "temporary_removed": true,
  "retained_failure_evidence": "/run/media/kmosoti/data/FabricO11y/evidence/fabric-work-3cc3f7945dcc46d0b35aa73080ff89ff",
  "memory_high_bytes": 17179869184,
  "memory_max_bytes": 21474836480,
  "swap_max_bytes": 0,
  "runtime_max_seconds": 1800,
  "delegated": false
}

```

## console-clock-controls-green-01

Command `["env", "PYTHONPATH=tools", "python3", "-B", "-m", "unittest", "discover", "-s", "tools/ui", "-p", "test_session_clock.py", "-v"]`; exit0; revision `a74ab66bae81197d8f7a22f61ccba1a686b7a79e`; actual log SHA256 `e54b47c69c43c2de4b3c5417418212b415b82695d9499633cebe4f1a9d8fb66a`.

### console-clock-controls-green-01.json

SHA256 `cab5a96d68bf9b436afeb4861f4838f4a5193d26f42424d5bbdf57748d596d6e`.

```json
{
  "label": "console-clock-controls-green-01",
  "command": [
    "env",
    "PYTHONPATH=tools",
    "python3",
    "-B",
    "-m",
    "unittest",
    "discover",
    "-s",
    "tools/ui",
    "-p",
    "test_session_clock.py",
    "-v"
  ],
  "delegated": false,
  "frozen": null,
  "scope": "harness controls only; no candidate acceptance evidence",
  "harness_revision": "a74ab66bae81197d8f7a22f61ccba1a686b7a79e",
  "source_status_before": "",
  "storage_root": "/run/media/kmosoti/data/FabricO11y",
  "admission_bytes": 32236548291,
  "admission_observation": {
    "data_bytes": 32236548291,
    "regular_path_bytes": 32236491283,
    "path_count": 378393,
    "uid": 0,
    "gid": 0,
    "attempt": 1
  },
  "reserved_bytes": 1073741824,
  "observations": [],
  "started_utc": "2026-10-13T02:52:17.845118+00:00",
  "state": "completed",
  "log": "/run/media/kmosoti/data/FabricO11y/results/service-opening-candidate/console-clock-controls-green-01.log",
  "launcher_exit": 0,
  "exit": 0,
  "source_status_after": "",
  "finished_utc": "2026-10-13T02:52:19.851402+00:00",
  "log_sha256": "e54b47c69c43c2de4b3c5417418212b415b82695d9499633cebe4f1a9d8fb66a",
  "resource_receipts": [
    {
      "path": "/run/media/kmosoti/data/FabricO11y/results/service-opening-candidate/resource-containment/fabric-work-c470010155584b4caf71912d61304a9c.json",
      "sha256": "efce556ab1161ee20dd559667c73c1c74ae658680165978e93b3c2e706c1b752",
      "exit": 0,
      "stop_confirmed": true,
      "retained_failure_evidence": null
    }
  ]
}

```

### fabric-work-c470010155584b4caf71912d61304a9c.json

SHA256 `efce556ab1161ee20dd559667c73c1c74ae658680165978e93b3c2e706c1b752`.

```json
{
  "unit": "fabric-work-c470010155584b4caf71912d61304a9c",
  "command": [
    "env",
    "PYTHONPATH=tools",
    "python3",
    "-B",
    "-m",
    "unittest",
    "discover",
    "-s",
    "tools/ui",
    "-p",
    "test_session_clock.py",
    "-v"
  ],
  "exit": 0,
  "wrapper_exit": 0,
  "command_receipt": {
    "unit": "fabric-work-c470010155584b4caf71912d61304a9c",
    "command": [
      "env",
      "PYTHONPATH=tools",
      "python3",
      "-B",
      "-m",
      "unittest",
      "discover",
      "-s",
      "tools/ui",
      "-p",
      "test_session_clock.py",
      "-v"
    ],
    "cgroup": "/sys/fs/cgroup/user.slice/user-1000.slice/user@1000.service/app.slice/fabric-work-c470010155584b4caf71912d61304a9c.service",
    "state": "completed",
    "exit": 0,
    "resource_observation": "command_return_before_service_stop",
    "resources": {
      "memory.peak": "32260096",
      "memory.events": "low 0\nhigh 0\nmax 0\noom 0\noom_kill 0\noom_group_kill 0\nsock_throttled 0",
      "cpu.stat": "usage_usec 219696\nuser_usec 180878\nsystem_usec 38817\nnice_usec 0\ncore_sched.force_idle_usec 0\nnr_periods 0\nnr_throttled 0\nthrottled_usec 0\nnr_bursts 0\nburst_usec 0"
    }
  },
  "stop_confirmed": true,
  "stop_error": null,
  "started_unix": 1791859937.873732,
  "elapsed_s": 0.988339900970459,
  "storage_root": "/run/media/kmosoti/data/FabricO11y",
  "temporary": "/run/media/kmosoti/data/FabricO11y/scratch/work-20mtskkr",
  "temporary_removed": true,
  "retained_failure_evidence": null,
  "memory_high_bytes": 17179869184,
  "memory_max_bytes": 21474836480,
  "swap_max_bytes": 0,
  "runtime_max_seconds": 1800,
  "delegated": false
}

```

## installation-prerequisite-audit-red-01

Command `["python3", "-B", "tools/qualification/install/test_run_qemu.py", "InstallationShellControls.test_acceptance_fedora_rejects_unreadable_audit"]`; exit1; revision `42e45f5d7ce75fbb5494e898467c75a721c4cd09`; actual log SHA256 `ab5e80c3cace15c704088cebd2bc1f9ea89d733ca350029f35fbe00611f4e591`.

### installation-prerequisite-audit-red-01.json

SHA256 `34b3a04038a28de0dae434eabb24825d49fd313df9008a5401e05ec4dcd3b102`.

```json
{
  "label": "installation-prerequisite-audit-red-01",
  "command": [
    "python3",
    "-B",
    "tools/qualification/install/test_run_qemu.py",
    "InstallationShellControls.test_acceptance_fedora_rejects_unreadable_audit"
  ],
  "delegated": false,
  "frozen": null,
  "scope": "harness controls only; no candidate acceptance evidence",
  "harness_revision": "42e45f5d7ce75fbb5494e898467c75a721c4cd09",
  "source_status_before": "",
  "storage_root": "/run/media/kmosoti/data/FabricO11y",
  "admission_bytes": 89656417859,
  "admission_observation": {
    "data_bytes": 89656417859,
    "regular_path_bytes": 89656360851,
    "path_count": 472373,
    "uid": 0,
    "gid": 0,
    "attempt": 1
  },
  "reserved_bytes": 1073741824,
  "observations": [],
  "started_utc": "2026-10-13T02:23:12.881878+00:00",
  "state": "completed",
  "log": "/run/media/kmosoti/data/FabricO11y/results/service-opening-candidate/installation-prerequisite-audit-red-01.log",
  "launcher_exit": 1,
  "exit": 1,
  "source_status_after": "",
  "finished_utc": "2026-10-13T02:23:13.921658+00:00",
  "log_sha256": "ab5e80c3cace15c704088cebd2bc1f9ea89d733ca350029f35fbe00611f4e591",
  "resource_receipts": [
    {
      "path": "/run/media/kmosoti/data/FabricO11y/results/service-opening-candidate/resource-containment/fabric-work-88b81a7a2476452c8635cc7471b712f1.json",
      "sha256": "14ec587fa0a5f1719e7f0120e8c7729f537a258441fbbe90da96bbea086b6351",
      "exit": 1,
      "stop_confirmed": true,
      "retained_failure_evidence": "/run/media/kmosoti/data/FabricO11y/evidence/fabric-work-88b81a7a2476452c8635cc7471b712f1"
    }
  ]
}

```

### fabric-work-88b81a7a2476452c8635cc7471b712f1.json

SHA256 `14ec587fa0a5f1719e7f0120e8c7729f537a258441fbbe90da96bbea086b6351`.

```json
{
  "unit": "fabric-work-88b81a7a2476452c8635cc7471b712f1",
  "command": [
    "python3",
    "-B",
    "tools/qualification/install/test_run_qemu.py",
    "InstallationShellControls.test_acceptance_fedora_rejects_unreadable_audit"
  ],
  "exit": 1,
  "wrapper_exit": 1,
  "command_receipt": {
    "unit": "fabric-work-88b81a7a2476452c8635cc7471b712f1",
    "command": [
      "python3",
      "-B",
      "tools/qualification/install/test_run_qemu.py",
      "InstallationShellControls.test_acceptance_fedora_rejects_unreadable_audit"
    ],
    "cgroup": "/sys/fs/cgroup/user.slice/user-1000.slice/user@1000.service/app.slice/fabric-work-88b81a7a2476452c8635cc7471b712f1.service",
    "state": "completed",
    "exit": 1,
    "resource_observation": "command_return_before_service_stop",
    "resources": {
      "memory.peak": "28131328",
      "memory.events": "low 0\nhigh 0\nmax 0\noom 0\noom_kill 0\noom_group_kill 0\nsock_throttled 0",
      "cpu.stat": "usage_usec 119106\nuser_usec 100082\nsystem_usec 19024\nnice_usec 0\ncore_sched.force_idle_usec 0\nnr_periods 0\nnr_throttled 0\nthrottled_usec 0\nnr_bursts 0\nburst_usec 0"
    }
  },
  "stop_confirmed": true,
  "stop_error": null,
  "started_unix": 1791858192.9441297,
  "elapsed_s": 0.14970731735229492,
  "storage_root": "/run/media/kmosoti/data/FabricO11y",
  "temporary": "/run/media/kmosoti/data/FabricO11y/scratch/work-676vqz8q",
  "temporary_removed": true,
  "retained_failure_evidence": "/run/media/kmosoti/data/FabricO11y/evidence/fabric-work-88b81a7a2476452c8635cc7471b712f1",
  "memory_high_bytes": 17179869184,
  "memory_max_bytes": 21474836480,
  "swap_max_bytes": 0,
  "runtime_max_seconds": 1800,
  "delegated": false
}

```

## installation-checker-final-controls-02

Command `["python3", "-B", "tools/qualification/install/test_run_qemu.py"]`; exit0; revision `db5b9d86ff70795a4b7ecec046b60d07d8e4bb1a`; actual log SHA256 `85512814a4d741adaf4dd4de9d1c90a3f440af938d9547a4c21eaf25dfd4c161`.

### installation-checker-final-controls-02.json

SHA256 `469a622aea6abbd65dbbfdacfe33eb0e5a2ea530965df42fca175f45aa6b8934`.

```json
{
  "label": "installation-checker-final-controls-02",
  "command": [
    "python3",
    "-B",
    "tools/qualification/install/test_run_qemu.py"
  ],
  "delegated": false,
  "frozen": null,
  "scope": "harness controls only; no candidate acceptance evidence",
  "harness_revision": "db5b9d86ff70795a4b7ecec046b60d07d8e4bb1a",
  "source_status_before": "",
  "storage_root": "/run/media/kmosoti/data/FabricO11y",
  "admission_bytes": 32236571375,
  "admission_observation": {
    "data_bytes": 32236571375,
    "regular_path_bytes": 32236514367,
    "path_count": 378398,
    "uid": 0,
    "gid": 0,
    "attempt": 1
  },
  "reserved_bytes": 1073741824,
  "observations": [],
  "started_utc": "2026-10-13T02:53:41.412143+00:00",
  "state": "completed",
  "log": "/run/media/kmosoti/data/FabricO11y/results/service-opening-candidate/installation-checker-final-controls-02.log",
  "launcher_exit": 0,
  "exit": 0,
  "source_status_after": "",
  "finished_utc": "2026-10-13T02:53:42.418260+00:00",
  "log_sha256": "85512814a4d741adaf4dd4de9d1c90a3f440af938d9547a4c21eaf25dfd4c161",
  "resource_receipts": [
    {
      "path": "/run/media/kmosoti/data/FabricO11y/results/service-opening-candidate/resource-containment/fabric-work-fc831562eb6e43b4bc516e47d03eec6f.json",
      "sha256": "0b8a1d50447bb9b2d46d993a15bf76be1c8d877395d5105668f812a3ed9509ad",
      "exit": 0,
      "stop_confirmed": true,
      "retained_failure_evidence": null
    }
  ]
}

```

### fabric-work-fc831562eb6e43b4bc516e47d03eec6f.json

SHA256 `0b8a1d50447bb9b2d46d993a15bf76be1c8d877395d5105668f812a3ed9509ad`.

```json
{
  "unit": "fabric-work-fc831562eb6e43b4bc516e47d03eec6f",
  "command": [
    "python3",
    "-B",
    "tools/qualification/install/test_run_qemu.py"
  ],
  "exit": 0,
  "wrapper_exit": 0,
  "command_receipt": {
    "unit": "fabric-work-fc831562eb6e43b4bc516e47d03eec6f",
    "command": [
      "python3",
      "-B",
      "tools/qualification/install/test_run_qemu.py"
    ],
    "cgroup": "/sys/fs/cgroup/user.slice/user-1000.slice/user@1000.service/app.slice/fabric-work-fc831562eb6e43b4bc516e47d03eec6f.service",
    "state": "completed",
    "exit": 0,
    "resource_observation": "command_return_before_service_stop",
    "resources": {
      "memory.peak": "30990336",
      "memory.events": "low 0\nhigh 0\nmax 0\noom 0\noom_kill 0\noom_group_kill 0\nsock_throttled 0",
      "cpu.stat": "usage_usec 263347\nuser_usec 145386\nsystem_usec 117960\nnice_usec 0\ncore_sched.force_idle_usec 0\nnr_periods 0\nnr_throttled 0\nthrottled_usec 0\nnr_bursts 0\nburst_usec 0"
    }
  },
  "stop_confirmed": true,
  "stop_error": null,
  "started_unix": 1791860021.4408884,
  "elapsed_s": 0.3119020462036133,
  "storage_root": "/run/media/kmosoti/data/FabricO11y",
  "temporary": "/run/media/kmosoti/data/FabricO11y/scratch/work-7jtf5pkh",
  "temporary_removed": true,
  "retained_failure_evidence": null,
  "memory_high_bytes": 17179869184,
  "memory_max_bytes": 21474836480,
  "swap_max_bytes": 0,
  "runtime_max_seconds": 1800,
  "delegated": false
}

```

## installation-checker-final-shell-syntax-02

Command `["bash", "-n", "tools/qualification/install/acceptance.sh", "tools/qualification/install/run.sh", "tools/qualification/install/lifecycle.sh"]`; exit0; revision `db5b9d86ff70795a4b7ecec046b60d07d8e4bb1a`; actual log SHA256 `41cf7ee1fd2de846f150207c1247677facd3d9e2a799c1b7e08305797bf436a2`.

### installation-checker-final-shell-syntax-02.json

SHA256 `2217c579d26bd3bf722d83fcffe2fe1be73a4e513e30d2fd897a314529e7c87a`.

```json
{
  "label": "installation-checker-final-shell-syntax-02",
  "command": [
    "bash",
    "-n",
    "tools/qualification/install/acceptance.sh",
    "tools/qualification/install/run.sh",
    "tools/qualification/install/lifecycle.sh"
  ],
  "delegated": false,
  "frozen": null,
  "scope": "harness controls only; no candidate acceptance evidence",
  "harness_revision": "db5b9d86ff70795a4b7ecec046b60d07d8e4bb1a",
  "source_status_before": "",
  "storage_root": "/run/media/kmosoti/data/FabricO11y",
  "admission_bytes": 32236576294,
  "admission_observation": {
    "data_bytes": 32236576294,
    "regular_path_bytes": 32236519286,
    "path_count": 378402,
    "uid": 0,
    "gid": 0,
    "attempt": 1
  },
  "reserved_bytes": 1073741824,
  "observations": [],
  "started_utc": "2026-10-13T02:54:09.630272+00:00",
  "state": "completed",
  "log": "/run/media/kmosoti/data/FabricO11y/results/service-opening-candidate/installation-checker-final-shell-syntax-02.log",
  "launcher_exit": 0,
  "exit": 0,
  "source_status_after": "",
  "finished_utc": "2026-10-13T02:54:10.636402+00:00",
  "log_sha256": "41cf7ee1fd2de846f150207c1247677facd3d9e2a799c1b7e08305797bf436a2",
  "resource_receipts": [
    {
      "path": "/run/media/kmosoti/data/FabricO11y/results/service-opening-candidate/resource-containment/fabric-work-0b1831e68c2945389697cc4d439fbc2e.json",
      "sha256": "bfac3b610bab2fcfba9835f934433503cc11d0f1667ebad1c414286378907e0e",
      "exit": 0,
      "stop_confirmed": true,
      "retained_failure_evidence": null
    }
  ]
}

```

### fabric-work-0b1831e68c2945389697cc4d439fbc2e.json

SHA256 `bfac3b610bab2fcfba9835f934433503cc11d0f1667ebad1c414286378907e0e`.

```json
{
  "unit": "fabric-work-0b1831e68c2945389697cc4d439fbc2e",
  "command": [
    "bash",
    "-n",
    "tools/qualification/install/acceptance.sh",
    "tools/qualification/install/run.sh",
    "tools/qualification/install/lifecycle.sh"
  ],
  "exit": 0,
  "wrapper_exit": 0,
  "command_receipt": {
    "unit": "fabric-work-0b1831e68c2945389697cc4d439fbc2e",
    "command": [
      "bash",
      "-n",
      "tools/qualification/install/acceptance.sh",
      "tools/qualification/install/run.sh",
      "tools/qualification/install/lifecycle.sh"
    ],
    "cgroup": "/sys/fs/cgroup/user.slice/user-1000.slice/user@1000.service/app.slice/fabric-work-0b1831e68c2945389697cc4d439fbc2e.service",
    "state": "completed",
    "exit": 0,
    "resource_observation": "command_return_before_service_stop",
    "resources": {
      "memory.peak": "8388608",
      "memory.events": "low 0\nhigh 0\nmax 0\noom 0\noom_kill 0\noom_group_kill 0\nsock_throttled 0",
      "cpu.stat": "usage_usec 33655\nuser_usec 21788\nsystem_usec 11867\nnice_usec 0\ncore_sched.force_idle_usec 0\nnr_periods 0\nnr_throttled 0\nthrottled_usec 0\nnr_bursts 0\nburst_usec 0"
    }
  },
  "stop_confirmed": true,
  "stop_error": null,
  "started_unix": 1791860049.6605768,
  "elapsed_s": 0.07625603675842285,
  "storage_root": "/run/media/kmosoti/data/FabricO11y",
  "temporary": "/run/media/kmosoti/data/FabricO11y/scratch/work-m5cvkrek",
  "temporary_removed": true,
  "retained_failure_evidence": null,
  "memory_high_bytes": 17179869184,
  "memory_max_bytes": 21474836480,
  "swap_max_bytes": 0,
  "runtime_max_seconds": 1800,
  "delegated": false
}

```

## installation-checker-final-docs-check-02

Command `["env", "PATH=/run/media/kmosoti/data/FabricO11y/tools/bun-1.4.0:/usr/local/bin:/usr/bin:/bin", "BUN_INSTALL_CACHE_DIR=/run/media/kmosoti/data/FabricO11y/tools/docs-bun-cache", "/run/media/kmosoti/data/FabricO11y/tools/bun-1.4.0/bun", "tools/docs/check.mjs"]`; exit0; revision `db5b9d86ff70795a4b7ecec046b60d07d8e4bb1a`; actual log SHA256 `c97a49b1dc37705dbf41f290cec6baa3b115f6effcbed136d025afb79e9fe622`.

### installation-checker-final-docs-check-02.json

SHA256 `6bc1e0c55e69ad88a6f13e0cf5fa326e51a9a64860adae403d88d792c8e0b602`.

```json
{
  "label": "installation-checker-final-docs-check-02",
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
  "harness_revision": "db5b9d86ff70795a4b7ecec046b60d07d8e4bb1a",
  "source_status_before": "",
  "storage_root": "/run/media/kmosoti/data/FabricO11y",
  "admission_bytes": 32236581529,
  "admission_observation": {
    "data_bytes": 32236581529,
    "regular_path_bytes": 32236524521,
    "path_count": 378406,
    "uid": 0,
    "gid": 0,
    "attempt": 1
  },
  "reserved_bytes": 1073741824,
  "observations": [],
  "started_utc": "2026-10-13T02:54:28.489689+00:00",
  "state": "completed",
  "log": "/run/media/kmosoti/data/FabricO11y/results/service-opening-candidate/installation-checker-final-docs-check-02.log",
  "launcher_exit": 0,
  "exit": 0,
  "source_status_after": "",
  "finished_utc": "2026-10-13T02:54:30.496381+00:00",
  "log_sha256": "c97a49b1dc37705dbf41f290cec6baa3b115f6effcbed136d025afb79e9fe622",
  "resource_receipts": [
    {
      "path": "/run/media/kmosoti/data/FabricO11y/results/service-opening-candidate/resource-containment/fabric-work-b34ca242998b405ea3c110602e25da23.json",
      "sha256": "4bfb12a162f4535a5c91b2ad7ba019bbe35d9b40b9bd254aae04cf3322ce90d7",
      "exit": 0,
      "stop_confirmed": true,
      "retained_failure_evidence": null
    }
  ]
}

```

### fabric-work-b34ca242998b405ea3c110602e25da23.json

SHA256 `4bfb12a162f4535a5c91b2ad7ba019bbe35d9b40b9bd254aae04cf3322ce90d7`.

```json
{
  "unit": "fabric-work-b34ca242998b405ea3c110602e25da23",
  "command": [
    "env",
    "PATH=/run/media/kmosoti/data/FabricO11y/tools/bun-1.4.0:/usr/local/bin:/usr/bin:/bin",
    "BUN_INSTALL_CACHE_DIR=/run/media/kmosoti/data/FabricO11y/tools/docs-bun-cache",
    "/run/media/kmosoti/data/FabricO11y/tools/bun-1.4.0/bun",
    "tools/docs/check.mjs"
  ],
  "exit": 0,
  "wrapper_exit": 0,
  "command_receipt": {
    "unit": "fabric-work-b34ca242998b405ea3c110602e25da23",
    "command": [
      "env",
      "PATH=/run/media/kmosoti/data/FabricO11y/tools/bun-1.4.0:/usr/local/bin:/usr/bin:/bin",
      "BUN_INSTALL_CACHE_DIR=/run/media/kmosoti/data/FabricO11y/tools/docs-bun-cache",
      "/run/media/kmosoti/data/FabricO11y/tools/bun-1.4.0/bun",
      "tools/docs/check.mjs"
    ],
    "cgroup": "/sys/fs/cgroup/user.slice/user-1000.slice/user@1000.service/app.slice/fabric-work-b34ca242998b405ea3c110602e25da23.service",
    "state": "completed",
    "exit": 0,
    "resource_observation": "command_return_before_service_stop",
    "resources": {
      "memory.peak": "253124608",
      "memory.events": "low 0\nhigh 0\nmax 0\noom 0\noom_kill 0\noom_group_kill 0\nsock_throttled 0",
      "cpu.stat": "usage_usec 1466789\nuser_usec 1301398\nsystem_usec 165391\nnice_usec 0\ncore_sched.force_idle_usec 0\nnr_periods 0\nnr_throttled 0\nthrottled_usec 0\nnr_bursts 0\nburst_usec 0"
    }
  },
  "stop_confirmed": true,
  "stop_error": null,
  "started_unix": 1791860068.5193787,
  "elapsed_s": 1.2552618980407715,
  "storage_root": "/run/media/kmosoti/data/FabricO11y",
  "temporary": "/run/media/kmosoti/data/FabricO11y/scratch/work-7hph2l0a",
  "temporary_removed": true,
  "retained_failure_evidence": null,
  "memory_high_bytes": 17179869184,
  "memory_max_bytes": 21474836480,
  "swap_max_bytes": 0,
  "runtime_max_seconds": 1800,
  "delegated": false
}

```

## installation-checker-final-docs-tests-02

Command `["env", "PATH=/run/media/kmosoti/data/FabricO11y/tools/bun-1.4.0:/usr/local/bin:/usr/bin:/bin", "BUN_INSTALL_CACHE_DIR=/run/media/kmosoti/data/FabricO11y/tools/docs-bun-cache", "/run/media/kmosoti/data/FabricO11y/tools/bun-1.4.0/bun", "tools/docs/check.test.mjs"]`; exit0; revision `db5b9d86ff70795a4b7ecec046b60d07d8e4bb1a`; actual log SHA256 `35487940c80f9f1714a1e39751a7af3ac58f1941384361dc16c36ebcf38f12c3`.

### installation-checker-final-docs-tests-02.json

SHA256 `c8355d9e7ea3e9a7289254d1306e9660e866e940a5bdab375dbef0a43d1c9f66`.

```json
{
  "label": "installation-checker-final-docs-tests-02",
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
  "harness_revision": "db5b9d86ff70795a4b7ecec046b60d07d8e4bb1a",
  "source_status_before": "",
  "storage_root": "/run/media/kmosoti/data/FabricO11y",
  "admission_bytes": 32236587469,
  "admission_observation": {
    "data_bytes": 32236587469,
    "regular_path_bytes": 32236530461,
    "path_count": 378410,
    "uid": 0,
    "gid": 0,
    "attempt": 1
  },
  "reserved_bytes": 1073741824,
  "observations": [],
  "started_utc": "2026-10-13T02:54:48.814670+00:00",
  "state": "completed",
  "log": "/run/media/kmosoti/data/FabricO11y/results/service-opening-candidate/installation-checker-final-docs-tests-02.log",
  "launcher_exit": 0,
  "exit": 0,
  "source_status_after": "",
  "finished_utc": "2026-10-13T02:55:08.822370+00:00",
  "log_sha256": "35487940c80f9f1714a1e39751a7af3ac58f1941384361dc16c36ebcf38f12c3",
  "resource_receipts": [
    {
      "path": "/run/media/kmosoti/data/FabricO11y/results/service-opening-candidate/resource-containment/fabric-work-c9aa1aeb88cf4b60a823a0ec8668daac.json",
      "sha256": "6896eb3c3f0723824b5f22948d274bd0db3b24911969d878b921f25835ddc508",
      "exit": 0,
      "stop_confirmed": true,
      "retained_failure_evidence": null
    }
  ]
}

```

### fabric-work-c9aa1aeb88cf4b60a823a0ec8668daac.json

SHA256 `6896eb3c3f0723824b5f22948d274bd0db3b24911969d878b921f25835ddc508`.

```json
{
  "unit": "fabric-work-c9aa1aeb88cf4b60a823a0ec8668daac",
  "command": [
    "env",
    "PATH=/run/media/kmosoti/data/FabricO11y/tools/bun-1.4.0:/usr/local/bin:/usr/bin:/bin",
    "BUN_INSTALL_CACHE_DIR=/run/media/kmosoti/data/FabricO11y/tools/docs-bun-cache",
    "/run/media/kmosoti/data/FabricO11y/tools/bun-1.4.0/bun",
    "tools/docs/check.test.mjs"
  ],
  "exit": 0,
  "wrapper_exit": 0,
  "command_receipt": {
    "unit": "fabric-work-c9aa1aeb88cf4b60a823a0ec8668daac",
    "command": [
      "env",
      "PATH=/run/media/kmosoti/data/FabricO11y/tools/bun-1.4.0:/usr/local/bin:/usr/bin:/bin",
      "BUN_INSTALL_CACHE_DIR=/run/media/kmosoti/data/FabricO11y/tools/docs-bun-cache",
      "/run/media/kmosoti/data/FabricO11y/tools/bun-1.4.0/bun",
      "tools/docs/check.test.mjs"
    ],
    "cgroup": "/sys/fs/cgroup/user.slice/user-1000.slice/user@1000.service/app.slice/fabric-work-c9aa1aeb88cf4b60a823a0ec8668daac.service",
    "state": "completed",
    "exit": 0,
    "resource_observation": "command_return_before_service_stop",
    "resources": {
      "memory.peak": "97632256",
      "memory.events": "low 0\nhigh 0\nmax 0\noom 0\noom_kill 0\noom_group_kill 0\nsock_throttled 0",
      "cpu.stat": "usage_usec 27905830\nuser_usec 23861943\nsystem_usec 4043886\nnice_usec 0\ncore_sched.force_idle_usec 0\nnr_periods 0\nnr_throttled 0\nthrottled_usec 0\nnr_bursts 0\nburst_usec 0"
    }
  },
  "stop_confirmed": true,
  "stop_error": null,
  "started_unix": 1791860088.8456788,
  "elapsed_s": 19.04971933364868,
  "storage_root": "/run/media/kmosoti/data/FabricO11y",
  "temporary": "/run/media/kmosoti/data/FabricO11y/scratch/work-2bye330w",
  "temporary_removed": true,
  "retained_failure_evidence": null,
  "memory_high_bytes": 17179869184,
  "memory_max_bytes": 21474836480,
  "swap_max_bytes": 0,
  "runtime_max_seconds": 1800,
  "delegated": false
}

```

## installation-checker-final-docs-hooks-02

Command `["python3", "-B", "tools/docs/test_hooks.py"]`; exit1; revision `db5b9d86ff70795a4b7ecec046b60d07d8e4bb1a`; actual log SHA256 `da251418a9d4028a59b7180a0e89ac91a4b1fe605d0f9a92083b1ec62c47d05a`.

### installation-checker-final-docs-hooks-02.json

SHA256 `35103f2df8f4b60c6007eb36856bbeb9aaa38e9a35c6f53e190529876b8d99db`.

```json
{
  "label": "installation-checker-final-docs-hooks-02",
  "command": [
    "python3",
    "-B",
    "tools/docs/test_hooks.py"
  ],
  "delegated": false,
  "frozen": null,
  "scope": "harness controls only; no candidate acceptance evidence",
  "harness_revision": "db5b9d86ff70795a4b7ecec046b60d07d8e4bb1a",
  "source_status_before": "",
  "storage_root": "/run/media/kmosoti/data/FabricO11y",
  "admission_bytes": 32236685138,
  "admission_observation": {
    "data_bytes": 32236685138,
    "regular_path_bytes": 32236628130,
    "path_count": 378418,
    "uid": 0,
    "gid": 0,
    "attempt": 1
  },
  "reserved_bytes": 1073741824,
  "observations": [],
  "started_utc": "2026-10-13T02:55:34.520459+00:00",
  "state": "completed",
  "log": "/run/media/kmosoti/data/FabricO11y/results/service-opening-candidate/installation-checker-final-docs-hooks-02.log",
  "launcher_exit": 1,
  "exit": 1,
  "source_status_after": "",
  "finished_utc": "2026-10-13T02:55:35.526750+00:00",
  "log_sha256": "da251418a9d4028a59b7180a0e89ac91a4b1fe605d0f9a92083b1ec62c47d05a",
  "resource_receipts": [
    {
      "path": "/run/media/kmosoti/data/FabricO11y/results/service-opening-candidate/resource-containment/fabric-work-ef6a2720e1894a858ae6948e713866ad.json",
      "sha256": "08c3cb0b8a77a4a4c14eee946439e8ca12c1d998786a9223e4542c364c70f1f7",
      "exit": 1,
      "stop_confirmed": true,
      "retained_failure_evidence": "/run/media/kmosoti/data/FabricO11y/evidence/fabric-work-ef6a2720e1894a858ae6948e713866ad"
    }
  ]
}

```

### fabric-work-ef6a2720e1894a858ae6948e713866ad.json

SHA256 `08c3cb0b8a77a4a4c14eee946439e8ca12c1d998786a9223e4542c364c70f1f7`.

```json
{
  "unit": "fabric-work-ef6a2720e1894a858ae6948e713866ad",
  "command": [
    "python3",
    "-B",
    "tools/docs/test_hooks.py"
  ],
  "exit": 1,
  "wrapper_exit": 1,
  "command_receipt": {
    "unit": "fabric-work-ef6a2720e1894a858ae6948e713866ad",
    "command": [
      "python3",
      "-B",
      "tools/docs/test_hooks.py"
    ],
    "cgroup": "/sys/fs/cgroup/user.slice/user-1000.slice/user@1000.service/app.slice/fabric-work-ef6a2720e1894a858ae6948e713866ad.service",
    "state": "completed",
    "exit": 1,
    "resource_observation": "command_return_before_service_stop",
    "resources": {
      "memory.peak": "18309120",
      "memory.events": "low 0\nhigh 0\nmax 0\noom 0\noom_kill 0\noom_group_kill 0\nsock_throttled 0",
      "cpu.stat": "usage_usec 76455\nuser_usec 67529\nsystem_usec 8925\nnice_usec 0\ncore_sched.force_idle_usec 0\nnr_periods 0\nnr_throttled 0\nthrottled_usec 0\nnr_bursts 0\nburst_usec 0"
    }
  },
  "stop_confirmed": true,
  "stop_error": null,
  "started_unix": 1791860134.550529,
  "elapsed_s": 0.11543965339660645,
  "storage_root": "/run/media/kmosoti/data/FabricO11y",
  "temporary": "/run/media/kmosoti/data/FabricO11y/scratch/work-vjttskiv",
  "temporary_removed": true,
  "retained_failure_evidence": "/run/media/kmosoti/data/FabricO11y/evidence/fabric-work-ef6a2720e1894a858ae6948e713866ad",
  "memory_high_bytes": 17179869184,
  "memory_max_bytes": 21474836480,
  "swap_max_bytes": 0,
  "runtime_max_seconds": 1800,
  "delegated": false
}

```

## installation-checker-final-docs-hooks-03

Command `["env", "PATH=/run/media/kmosoti/data/FabricO11y/tools/bun-1.4.0:/usr/local/bin:/usr/bin:/bin", "BUN_INSTALL_CACHE_DIR=/run/media/kmosoti/data/FabricO11y/tools/docs-bun-cache", "python3", "-B", "tools/docs/test_hooks.py"]`; exit0; revision `db5b9d86ff70795a4b7ecec046b60d07d8e4bb1a`; actual log SHA256 `e04b8093d5b5d2ba3f077d962a8bbe26908d89a142d0cae46da7d91d2c1c9542`.

### installation-checker-final-docs-hooks-03.json

SHA256 `2e68c5f0ae7d1f3a13ddc1a2a647990d6eedac444fa9cd2324b7a17ca4f443c7`.

```json
{
  "label": "installation-checker-final-docs-hooks-03",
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
  "harness_revision": "db5b9d86ff70795a4b7ecec046b60d07d8e4bb1a",
  "source_status_before": "",
  "storage_root": "/run/media/kmosoti/data/FabricO11y",
  "admission_bytes": 32236721681,
  "admission_observation": {
    "data_bytes": 32236721681,
    "regular_path_bytes": 32236664673,
    "path_count": 378429,
    "uid": 0,
    "gid": 0,
    "attempt": 1
  },
  "reserved_bytes": 1073741824,
  "observations": [],
  "started_utc": "2026-10-13T02:57:37.775693+00:00",
  "state": "completed",
  "log": "/run/media/kmosoti/data/FabricO11y/results/service-opening-candidate/installation-checker-final-docs-hooks-03.log",
  "launcher_exit": 0,
  "exit": 0,
  "source_status_after": "",
  "finished_utc": "2026-10-13T02:57:39.781424+00:00",
  "log_sha256": "e04b8093d5b5d2ba3f077d962a8bbe26908d89a142d0cae46da7d91d2c1c9542",
  "resource_receipts": [
    {
      "path": "/run/media/kmosoti/data/FabricO11y/results/service-opening-candidate/resource-containment/fabric-work-c2b466970e2440e1806f3f1bcab58374.json",
      "sha256": "c5bf475e391b21d3576069fbdb75bbaac50359ae91c9d30d7739b2d1401497f8",
      "exit": 0,
      "stop_confirmed": true,
      "retained_failure_evidence": null
    }
  ]
}

```

### fabric-work-c2b466970e2440e1806f3f1bcab58374.json

SHA256 `c5bf475e391b21d3576069fbdb75bbaac50359ae91c9d30d7739b2d1401497f8`.

```json
{
  "unit": "fabric-work-c2b466970e2440e1806f3f1bcab58374",
  "command": [
    "env",
    "PATH=/run/media/kmosoti/data/FabricO11y/tools/bun-1.4.0:/usr/local/bin:/usr/bin:/bin",
    "BUN_INSTALL_CACHE_DIR=/run/media/kmosoti/data/FabricO11y/tools/docs-bun-cache",
    "python3",
    "-B",
    "tools/docs/test_hooks.py"
  ],
  "exit": 0,
  "wrapper_exit": 0,
  "command_receipt": {
    "unit": "fabric-work-c2b466970e2440e1806f3f1bcab58374",
    "command": [
      "env",
      "PATH=/run/media/kmosoti/data/FabricO11y/tools/bun-1.4.0:/usr/local/bin:/usr/bin:/bin",
      "BUN_INSTALL_CACHE_DIR=/run/media/kmosoti/data/FabricO11y/tools/docs-bun-cache",
      "python3",
      "-B",
      "tools/docs/test_hooks.py"
    ],
    "cgroup": "/sys/fs/cgroup/user.slice/user-1000.slice/user@1000.service/app.slice/fabric-work-c2b466970e2440e1806f3f1bcab58374.service",
    "state": "completed",
    "exit": 0,
    "resource_observation": "command_return_before_service_stop",
    "resources": {
      "memory.peak": "100028416",
      "memory.events": "low 0\nhigh 0\nmax 0\noom 0\noom_kill 0\noom_group_kill 0\nsock_throttled 0",
      "cpu.stat": "usage_usec 1853287\nuser_usec 1570797\nsystem_usec 282490\nnice_usec 0\ncore_sched.force_idle_usec 0\nnr_periods 0\nnr_throttled 0\nthrottled_usec 0\nnr_bursts 0\nburst_usec 0"
    }
  },
  "stop_confirmed": true,
  "stop_error": null,
  "started_unix": 1791860257.804949,
  "elapsed_s": 1.4114997386932373,
  "storage_root": "/run/media/kmosoti/data/FabricO11y",
  "temporary": "/run/media/kmosoti/data/FabricO11y/scratch/work-mufvp369",
  "temporary_removed": true,
  "retained_failure_evidence": null,
  "memory_high_bytes": 17179869184,
  "memory_max_bytes": 21474836480,
  "swap_max_bytes": 0,
  "runtime_max_seconds": 1800,
  "delegated": false
}

```

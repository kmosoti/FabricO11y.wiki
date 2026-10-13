# R3 measured transition: actual source correction results 03

At clean `005a04008888fa3c6106d0d9591580c825eba953`, all four serial C-090/C-091 source commands exited 0 with confirmed resource-service stop: 26 controls (20 selected exposure/phase controls plus six preserve importer tests), documentation checker, 55 documentation probes and 10 hooks. No unittest failures or skips occurred. The original two named failures remain preserved at [trust-only 7ff16db](https://github.com/kmosoti/FabricO11y/wiki/Experiment-formal-soak-transition-registration-red-results-01); only the untested/unpublished last production commit message was corrected before source execution.

Production source delta +5/-3 changes pure setup/exposure170/7210 and requires six real stopped S1 samples with25% headroom, including transition≤8 seconds/setup≤136 seconds. Source SHA256 `a6c645ee` prefix is independently confirmed by C-090; the full current source hash is recorded below. The total7500 deadline and exact7200 offered exposure/cohorts remain unchanged. Historical C08280 affected tests stay bound to ff3c182; they were not repeated because their functions/files are unchanged. The six direct preserve importer tests were included in the new cell.

These are finite source-harness observations, not native S1 timing, authenticated receipts, kernel containment or R3 acceptance. The known5460 default and runtime integration remain pending. For FULL, the caller must require transition evidence from the separately admitted witness-simulator full-rate smoke; historical native-r2 lacks begin/hold and is ineligible for that transition. No Cargo, simulator, smoke/FULL, guest or browser ran.

Candidate context only: frozen product `8fb6f413179b094288316e25845c137440ba23fa`; canonical DEB `8edfc7709f4b5dc3da01c00a1d8c442470298e96f8c8e502cfb14e8c9e713e92`; RPM `a54f55e7bf1b2230e026b49d6b86023778a9648ae49b11c6bcb0d558db34a840`. These package bytes were not executed by these source cells. Canonical helper/source authority and independent product oracles are unchanged.


## results/service-opening-candidate/soak-transition-source-controls-03.json

SHA-256 `43fb4e0f08b15174cc0ec96f91fd435e9d41559fb36f8ec2fcdee76a84c6e409`, 2200 bytes.

```json
{
  "label": "soak-transition-source-controls-03",
  "command": [
    "env",
    "PYTHONPATH=tools/qualification:tools/ui:tools/bench/labs/completion:tools",
    "python3",
    "-B",
    "-m",
    "unittest",
    "-v",
    "test_soak_exposure.LiteralExposureControls",
    "test_soak_exposure.PhaseTransitionControls",
    "test_soak_exposure.ExposureMechanismAvailability",
    "test_soak_exposure.ExposureMechanismControls",
    "test_soak_exposure.ExistingSoakSourceControls.test_original_ten_gate_names_remain_exact",
    "test_soak_exposure.ExistingSoakSourceControls.test_kernel_snapshot_includes_actual_parent_and_population",
    "test_soak_exposure.ExistingSoakSourceControls.test_same_device_mount_refuses_before_inventory_without_deletion",
    "test_soak_exposure.ExistingSoakSourceControls.test_new_same_device_mount_refuses_immediately_before_first_unlink",
    "test_preserve_soak_r2"
  ],
  "delegated": false,
  "frozen": null,
  "scope": "harness controls only; no candidate acceptance evidence",
  "harness_revision": "005a04008888fa3c6106d0d9591580c825eba953",
  "source_status_before": "",
  "storage_root": "/run/media/kmosoti/data/FabricO11y",
  "admission_bytes": 32286325238,
  "admission_observation": {
    "data_bytes": 32286325238,
    "regular_path_bytes": 32286229226,
    "path_count": 383055,
    "uid": 0,
    "gid": 0,
    "attempt": 1
  },
  "reserved_bytes": 1073741824,
  "observations": [],
  "started_utc": "2026-10-13T05:34:55.020867+00:00",
  "state": "completed",
  "log": "/run/media/kmosoti/data/FabricO11y/results/service-opening-candidate/soak-transition-source-controls-03.log",
  "launcher_exit": 0,
  "exit": 0,
  "source_status_after": "",
  "finished_utc": "2026-10-13T05:34:56.026923+00:00",
  "log_sha256": "e3c87f55afe7a4af2ac76677c2951617faf76dcbe061c1d6e4e666ef6b5c9a81",
  "resource_receipts": [
    {
      "path": "/run/media/kmosoti/data/FabricO11y/results/service-opening-candidate/resource-containment/fabric-work-d1a34882ea324b9cbc1142fd7b49e47a.json",
      "sha256": "3e689df19712544e2913c07deaf7e7dff898271c76a3f9bf8fe9e3be39b89deb",
      "exit": 0,
      "stop_confirmed": true,
      "retained_failure_evidence": null
    }
  ]
}

```

## results/service-opening-candidate/soak-transition-source-controls-03.log

SHA-256 `e3c87f55afe7a4af2ac76677c2951617faf76dcbe061c1d6e4e666ef6b5c9a81`, 4779 bytes.

```text
Running as unit: fabric-work-d1a34882ea324b9cbc1142fd7b49e47a.service
resource group: /user.slice/user-1000.slice/user@1000.service/app.slice/fabric-work-d1a34882ea324b9cbc1142fd7b49e47a.service; memory.max=21474836480; swap.max=0
test_actual_parent_limits_and_stopped_population_are_required (test_soak_exposure.LiteralExposureControls.test_actual_parent_limits_and_stopped_population_are_required) ... ok
test_each_phase_ceiling_and_global_remainder_are_hard (test_soak_exposure.LiteralExposureControls.test_each_phase_ceiling_and_global_remainder_are_hard) ... ok
test_each_real_phase_requires_25_percent_headroom (test_soak_exposure.LiteralExposureControls.test_each_real_phase_requires_25_percent_headroom) ... ok
test_literal_half_open_edges_plus_minus_one_ns (test_soak_exposure.LiteralExposureControls.test_literal_half_open_edges_plus_minus_one_ns) ... ok
test_old_profile_mislabeled_and_early_exposure_are_refused (test_soak_exposure.LiteralExposureControls.test_old_profile_mislabeled_and_early_exposure_are_refused) ... ok
test_pending_runtime_and_exact_stopped_bindings_are_immutable (test_soak_exposure.LiteralExposureControls.test_pending_runtime_and_exact_stopped_bindings_are_immutable) ... ok
test_missing_real_transition_sample_is_refused (test_soak_exposure.PhaseTransitionControls.test_missing_real_transition_sample_is_refused) ... ok
test_registered_phase_transition_allocation_is_available (test_soak_exposure.PhaseTransitionControls.test_registered_phase_transition_allocation_is_available) ... ok
test_registered_mechanism_is_available (test_soak_exposure.ExposureMechanismAvailability.test_registered_mechanism_is_available) ... ok
test_actual_parent_limits_and_stopped_population_are_required (test_soak_exposure.ExposureMechanismControls.test_actual_parent_limits_and_stopped_population_are_required) ... ok
test_each_phase_ceiling_and_global_remainder_are_hard (test_soak_exposure.ExposureMechanismControls.test_each_phase_ceiling_and_global_remainder_are_hard) ... ok
test_each_real_phase_requires_25_percent_headroom (test_soak_exposure.ExposureMechanismControls.test_each_real_phase_requires_25_percent_headroom) ... ok
test_literal_half_open_edges_plus_minus_one_ns (test_soak_exposure.ExposureMechanismControls.test_literal_half_open_edges_plus_minus_one_ns) ... ok
test_old_profile_mislabeled_and_early_exposure_are_refused (test_soak_exposure.ExposureMechanismControls.test_old_profile_mislabeled_and_early_exposure_are_refused) ... ok
test_pending_runtime_and_exact_stopped_bindings_are_immutable (test_soak_exposure.ExposureMechanismControls.test_pending_runtime_and_exact_stopped_bindings_are_immutable) ... ok
test_stopped_checkpoint_renames_without_copy_and_refuses_live_or_cross_device (test_soak_exposure.ExposureMechanismControls.test_stopped_checkpoint_renames_without_copy_and_refuses_live_or_cross_device) ... ok
test_original_ten_gate_names_remain_exact (test_soak_exposure.ExistingSoakSourceControls.test_original_ten_gate_names_remain_exact) ... ok
test_kernel_snapshot_includes_actual_parent_and_population (test_soak_exposure.ExistingSoakSourceControls.test_kernel_snapshot_includes_actual_parent_and_population) ... ok
test_same_device_mount_refuses_before_inventory_without_deletion (test_soak_exposure.ExistingSoakSourceControls.test_same_device_mount_refuses_before_inventory_without_deletion) ... ok
test_new_same_device_mount_refuses_immediately_before_first_unlink (test_soak_exposure.ExistingSoakSourceControls.test_new_same_device_mount_refuses_immediately_before_first_unlink) ... ok
test_archive_verifier_accepts_exact_members_and_hashes (test_preserve_soak_r2.PreserveSoakR2Tests.test_archive_verifier_accepts_exact_members_and_hashes) ... ok
test_archive_verifier_rejects_missing_member (test_preserve_soak_r2.PreserveSoakR2Tests.test_archive_verifier_rejects_missing_member) ... ok
test_archive_verifier_rejects_tampered_member (test_preserve_soak_r2.PreserveSoakR2Tests.test_archive_verifier_rejects_tampered_member) ... ok
test_cleanup_refuses_missing_or_changed_preservation_receipt (test_preserve_soak_r2.PreserveSoakR2Tests.test_cleanup_refuses_missing_or_changed_preservation_receipt) ... ok
test_launcher_receipt_requires_confirmed_stop (test_preserve_soak_r2.PreserveSoakR2Tests.test_launcher_receipt_requires_confirmed_stop) ... ok
test_postcheck_requires_exact_current_manifest (test_preserve_soak_r2.PreserveSoakR2Tests.test_postcheck_requires_exact_current_manifest) ... ok

----------------------------------------------------------------------
Ran 26 tests in 0.055s

OK
          Finished with result: success
Main processes terminated with: code=exited, status=0/SUCCESS
               Service runtime: 205ms
             CPU time consumed: 184ms
                   Memory peak: 26.8M (swap: 0B)

```

## results/service-opening-candidate/resource-containment/fabric-work-d1a34882ea324b9cbc1142fd7b49e47a.json

SHA-256 `3e689df19712544e2913c07deaf7e7dff898271c76a3f9bf8fe9e3be39b89deb`, 2992 bytes.

```json
{
  "unit": "fabric-work-d1a34882ea324b9cbc1142fd7b49e47a",
  "command": [
    "env",
    "PYTHONPATH=tools/qualification:tools/ui:tools/bench/labs/completion:tools",
    "python3",
    "-B",
    "-m",
    "unittest",
    "-v",
    "test_soak_exposure.LiteralExposureControls",
    "test_soak_exposure.PhaseTransitionControls",
    "test_soak_exposure.ExposureMechanismAvailability",
    "test_soak_exposure.ExposureMechanismControls",
    "test_soak_exposure.ExistingSoakSourceControls.test_original_ten_gate_names_remain_exact",
    "test_soak_exposure.ExistingSoakSourceControls.test_kernel_snapshot_includes_actual_parent_and_population",
    "test_soak_exposure.ExistingSoakSourceControls.test_same_device_mount_refuses_before_inventory_without_deletion",
    "test_soak_exposure.ExistingSoakSourceControls.test_new_same_device_mount_refuses_immediately_before_first_unlink",
    "test_preserve_soak_r2"
  ],
  "exit": 0,
  "wrapper_exit": 0,
  "command_receipt": {
    "unit": "fabric-work-d1a34882ea324b9cbc1142fd7b49e47a",
    "command": [
      "env",
      "PYTHONPATH=tools/qualification:tools/ui:tools/bench/labs/completion:tools",
      "python3",
      "-B",
      "-m",
      "unittest",
      "-v",
      "test_soak_exposure.LiteralExposureControls",
      "test_soak_exposure.PhaseTransitionControls",
      "test_soak_exposure.ExposureMechanismAvailability",
      "test_soak_exposure.ExposureMechanismControls",
      "test_soak_exposure.ExistingSoakSourceControls.test_original_ten_gate_names_remain_exact",
      "test_soak_exposure.ExistingSoakSourceControls.test_kernel_snapshot_includes_actual_parent_and_population",
      "test_soak_exposure.ExistingSoakSourceControls.test_same_device_mount_refuses_before_inventory_without_deletion",
      "test_soak_exposure.ExistingSoakSourceControls.test_new_same_device_mount_refuses_immediately_before_first_unlink",
      "test_preserve_soak_r2"
    ],
    "cgroup": "/sys/fs/cgroup/user.slice/user-1000.slice/user@1000.service/app.slice/fabric-work-d1a34882ea324b9cbc1142fd7b49e47a.service",
    "state": "completed",
    "exit": 0,
    "resource_observation": "command_return_before_service_stop",
    "resources": {
      "memory.peak": "28164096",
      "memory.events": "low 0\nhigh 0\nmax 0\noom 0\noom_kill 0\noom_group_kill 0\nsock_throttled 0",
      "cpu.stat": "usage_usec 179079\nuser_usec 144498\nsystem_usec 34581\nnice_usec 0\ncore_sched.force_idle_usec 0\nnr_periods 0\nnr_throttled 0\nthrottled_usec 0\nnr_bursts 0\nburst_usec 0"
    }
  },
  "stop_confirmed": true,
  "stop_error": null,
  "started_unix": 1791869695.054734,
  "elapsed_s": 0.22011852264404297,
  "storage_root": "/run/media/kmosoti/data/FabricO11y",
  "temporary": "/run/media/kmosoti/data/FabricO11y/scratch/work-p0ber3ra",
  "temporary_removed": true,
  "retained_failure_evidence": null,
  "memory_high_bytes": 17179869184,
  "memory_max_bytes": 21474836480,
  "swap_max_bytes": 0,
  "runtime_max_seconds": 1800,
  "delegated": false
}

```

## results/service-opening-candidate/soak-transition-docs-check-03.json

SHA-256 `516d1fc70414489d528f58e17721fc735019d212e6d22e0a8401b638981e6864`, 1633 bytes.

```json
{
  "label": "soak-transition-docs-check-03",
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
  "harness_revision": "005a04008888fa3c6106d0d9591580c825eba953",
  "source_status_before": "",
  "storage_root": "/run/media/kmosoti/data/FabricO11y",
  "admission_bytes": 32286339202,
  "admission_observation": {
    "data_bytes": 32286339202,
    "regular_path_bytes": 32286243190,
    "path_count": 383059,
    "uid": 0,
    "gid": 0,
    "attempt": 1
  },
  "reserved_bytes": 1073741824,
  "observations": [],
  "started_utc": "2026-10-13T05:35:30.938661+00:00",
  "state": "completed",
  "log": "/run/media/kmosoti/data/FabricO11y/results/service-opening-candidate/soak-transition-docs-check-03.log",
  "launcher_exit": 0,
  "exit": 0,
  "source_status_after": "",
  "finished_utc": "2026-10-13T05:35:32.945078+00:00",
  "log_sha256": "11fdd1e79667c32c31a345a4e70da6b275036c51e5516e97241f7a575afe943e",
  "resource_receipts": [
    {
      "path": "/run/media/kmosoti/data/FabricO11y/results/service-opening-candidate/resource-containment/fabric-work-2184bd91241c4168ad9734ccb3b33f1f.json",
      "sha256": "96c6940682d3f82ed844f4e59e68fb42aa5d63820d43849ea0bba5f79277e16d",
      "exit": 0,
      "stop_confirmed": true,
      "retained_failure_evidence": null
    }
  ]
}

```

## results/service-opening-candidate/soak-transition-docs-check-03.log

SHA-256 `11fdd1e79667c32c31a345a4e70da6b275036c51e5516e97241f7a575afe943e`, 565 bytes.

```text
Running as unit: fabric-work-2184bd91241c4168ad9734ccb3b33f1f.service
resource group: /user.slice/user-1000.slice/user@1000.service/app.slice/fabric-work-2184bd91241c4168ad9734ccb3b33f1f.service; memory.max=21474836480; swap.max=0
Declared private/unavailable evidence references: 36; not validated links.
Documentation checks passed.
          Finished with result: success
Main processes terminated with: code=exited, status=0/SUCCESS
               Service runtime: 1.023s
             CPU time consumed: 1.408s
                   Memory peak: 154.7M (swap: 0B)

```

## results/service-opening-candidate/resource-containment/fabric-work-2184bd91241c4168ad9734ccb3b33f1f.json

SHA-256 `96c6940682d3f82ed844f4e59e68fb42aa5d63820d43849ea0bba5f79277e16d`, 1859 bytes.

```json
{
  "unit": "fabric-work-2184bd91241c4168ad9734ccb3b33f1f",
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
    "unit": "fabric-work-2184bd91241c4168ad9734ccb3b33f1f",
    "command": [
      "env",
      "PATH=/run/media/kmosoti/data/FabricO11y/tools/bun-1.4.0:/usr/local/bin:/usr/bin:/bin",
      "BUN_INSTALL_CACHE_DIR=/run/media/kmosoti/data/FabricO11y/tools/docs-bun-cache",
      "/run/media/kmosoti/data/FabricO11y/tools/bun-1.4.0/bun",
      "tools/docs/check.mjs"
    ],
    "cgroup": "/sys/fs/cgroup/user.slice/user-1000.slice/user@1000.service/app.slice/fabric-work-2184bd91241c4168ad9734ccb3b33f1f.service",
    "state": "completed",
    "exit": 0,
    "resource_observation": "command_return_before_service_stop",
    "resources": {
      "memory.peak": "162308096",
      "memory.events": "low 0\nhigh 0\nmax 0\noom 0\noom_kill 0\noom_group_kill 0\nsock_throttled 0",
      "cpu.stat": "usage_usec 1403421\nuser_usec 1261862\nsystem_usec 141558\nnice_usec 0\ncore_sched.force_idle_usec 0\nnr_periods 0\nnr_throttled 0\nthrottled_usec 0\nnr_bursts 0\nburst_usec 0"
    }
  },
  "stop_confirmed": true,
  "stop_error": null,
  "started_unix": 1791869730.9688413,
  "elapsed_s": 1.036794662475586,
  "storage_root": "/run/media/kmosoti/data/FabricO11y",
  "temporary": "/run/media/kmosoti/data/FabricO11y/scratch/work-7ayp9btq",
  "temporary_removed": true,
  "retained_failure_evidence": null,
  "memory_high_bytes": 17179869184,
  "memory_max_bytes": 21474836480,
  "swap_max_bytes": 0,
  "runtime_max_seconds": 1800,
  "delegated": false
}

```

## results/service-opening-candidate/soak-transition-docs-tests-03.json

SHA-256 `1ad73af2be10b155f9bae094e0d306654e3e75476b47b99189c0ffde86a8ae3b`, 1638 bytes.

```json
{
  "label": "soak-transition-docs-tests-03",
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
  "harness_revision": "005a04008888fa3c6106d0d9591580c825eba953",
  "source_status_before": "",
  "storage_root": "/run/media/kmosoti/data/FabricO11y",
  "admission_bytes": 32286345118,
  "admission_observation": {
    "data_bytes": 32286345118,
    "regular_path_bytes": 32286249106,
    "path_count": 383063,
    "uid": 0,
    "gid": 0,
    "attempt": 1
  },
  "reserved_bytes": 1073741824,
  "observations": [],
  "started_utc": "2026-10-13T05:35:56.721254+00:00",
  "state": "completed",
  "log": "/run/media/kmosoti/data/FabricO11y/results/service-opening-candidate/soak-transition-docs-tests-03.log",
  "launcher_exit": 0,
  "exit": 0,
  "source_status_after": "",
  "finished_utc": "2026-10-13T05:36:16.729701+00:00",
  "log_sha256": "df0abd6337a77e3800d9b9215f1981cedf73e48eef3443ea7cf620033abb79ea",
  "resource_receipts": [
    {
      "path": "/run/media/kmosoti/data/FabricO11y/results/service-opening-candidate/resource-containment/fabric-work-4438006cae014ed7a5deb1834a680d3a.json",
      "sha256": "855f7b64dcf5475e26110e14d0873224d359f0ac16d049827ff281879a2f5d28",
      "exit": 0,
      "stop_confirmed": true,
      "retained_failure_evidence": null
    }
  ]
}

```

## results/service-opening-candidate/soak-transition-docs-tests-03.log

SHA-256 `df0abd6337a77e3800d9b9215f1981cedf73e48eef3443ea7cf620033abb79ea`, 5654 bytes.

```text
Running as unit: fabric-work-4438006cae014ed7a5deb1834a680d3a.service
resource group: /user.slice/user-1000.slice/user@1000.service/app.slice/fabric-work-4438006cae014ed7a5deb1834a680d3a.service; memory.max=21474836480; swap.max=0
PASS exact private reference is declared unavailable in a fresh checkout: expected exit 0, got exit 0
PASS private reference source hash drift is rejected: expected nonzero exit with diagnostic, got exit 1
PASS declared private archive symlink is not traversed or validated: expected exit 0, got exit 0
PASS private reference wildcard target is rejected: expected nonzero exit with diagnostic, got exit 1
PASS forged private reference source hash is rejected: expected nonzero exit with diagnostic, got exit 1
PASS private reference outside experiment data is rejected: expected nonzero exit with diagnostic, got exit 1
PASS private reference traversal target is rejected: expected nonzero exit with diagnostic, got exit 1
PASS private reference absolute target is rejected: expected nonzero exit with diagnostic, got exit 1
PASS private reference bound is enforced: expected nonzero exit with diagnostic, got exit 1
PASS unregistered missing evidence link is rejected: expected nonzero exit with diagnostic, got exit 1
PASS unregistered experiment data symlink outside root is rejected: expected nonzero exit with diagnostic, got exit 1
PASS listed archived target is accepted from a historical record: expected exit 0, got exit 0
PASS missing target absent from the archived list is rejected: expected nonzero exit with diagnostic, got exit 1
PASS listed archived target is rejected from a current document: expected nonzero exit with diagnostic, got exit 1
PASS wildcard archived list entry is rejected: expected nonzero exit with diagnostic, got exit 1
PASS absolute file URI is rejected: expected nonzero exit with diagnostic, got exit 1
PASS relative file URI is rejected: expected nonzero exit with diagnostic, got exit 1
PASS Windows drive link is rejected: expected nonzero exit with diagnostic, got exit 1
PASS Windows drive link with encoded slash is rejected: expected nonzero exit with diagnostic, got exit 1
PASS Windows drive link with encoded backslash is rejected: expected nonzero exit with diagnostic, got exit 1
PASS Windows drive link with encoded colon is rejected: expected nonzero exit with diagnostic, got exit 1
PASS baseline repository documents: expected exit 0, got exit 0
PASS external, mailto, and protocol-relative URLs require no network: expected exit 0, got exit 0
PASS broken relative Markdown link: expected nonzero exit with diagnostic, got exit 1
PASS missing heading fragment: expected nonzero exit with diagnostic, got exit 1
PASS inline image destination is checked: expected nonzero exit with diagnostic, got exit 1
PASS reference-style link destination is checked: expected nonzero exit with diagnostic, got exit 1
PASS reference-style image destination is checked: expected nonzero exit with diagnostic, got exit 1
PASS valid inline link in a GFM table cell: expected exit 0, got exit 0
PASS missing inline link in a GFM table cell: expected nonzero exit with diagnostic, got exit 1
PASS valid image and reference-style destinations: expected exit 0, got exit 0
PASS percent-decoded local path, query, and heading fragment: expected exit 0, got exit 0
PASS second duplicate GitHub heading slug: expected exit 0, got exit 0
PASS nonexistent third duplicate heading slug: expected nonzero exit with diagnostic, got exit 1
PASS root-absolute local link is rejected: expected nonzero exit with diagnostic, got exit 1
PASS inline code and ordinary fenced code do not contain links: expected exit 0, got exit 0
PASS quadruple example fence hides nested Mermaid and links: expected exit 0, got exit 0
PASS valid unmarked Mermaid flowchart fence: expected exit 0, got exit 0
PASS valid standalone Mermaid state diagram: expected exit 0, got exit 0
PASS malformed standalone Mermaid flowchart: expected nonzero exit with diagnostic, got exit 1
PASS malformed real Mermaid fence: expected nonzero exit with diagnostic, got exit 1
PASS malformed Mermaid fence in a blockquote: expected nonzero exit with diagnostic, got exit 1
PASS canonical Mermaid marker with blank line and normalized endings: expected exit 0, got exit 0
PASS root README canonical marker and inline-code marker literal: expected exit 0, got exit 0
PASS canonical Mermaid copy drift: expected nonzero exit with diagnostic, got exit 1
PASS canonical Mermaid marker points to missing file: expected nonzero exit with diagnostic, got exit 1
PASS orphan canonical Mermaid marker: expected nonzero exit with diagnostic, got exit 1
PASS malformed VS Code extensions JSON: expected nonzero exit with diagnostic, got exit 1
PASS malformed Codex hooks JSON: expected nonzero exit with diagnostic, got exit 1
PASS malformed optional architecture graph JSON: expected nonzero exit with diagnostic, got exit 1
PASS duplicate four-digit ADR number: expected nonzero exit with diagnostic, got exit 1
PASS hidden agent skill Markdown is scanned: expected nonzero exit with diagnostic, got exit 1
PASS .git, target, and node_modules trees are skipped: expected exit 0, got exit 0
PASS symlinked directory outside root is not traversed: expected exit 0, got exit 0
PASS link through symlinked file outside root is rejected: expected nonzero exit with diagnostic, got exit 1
55/55 acceptance probes passed
          Finished with result: success
Main processes terminated with: code=exited, status=0/SUCCESS
               Service runtime: 19.000s
             CPU time consumed: 27.943s
                   Memory peak: 93.6M (swap: 0B)

```

## results/service-opening-candidate/resource-containment/fabric-work-4438006cae014ed7a5deb1834a680d3a.json

SHA-256 `855f7b64dcf5475e26110e14d0873224d359f0ac16d049827ff281879a2f5d28`, 1872 bytes.

```json
{
  "unit": "fabric-work-4438006cae014ed7a5deb1834a680d3a",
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
    "unit": "fabric-work-4438006cae014ed7a5deb1834a680d3a",
    "command": [
      "env",
      "PATH=/run/media/kmosoti/data/FabricO11y/tools/bun-1.4.0:/usr/local/bin:/usr/bin:/bin",
      "BUN_INSTALL_CACHE_DIR=/run/media/kmosoti/data/FabricO11y/tools/docs-bun-cache",
      "/run/media/kmosoti/data/FabricO11y/tools/bun-1.4.0/bun",
      "tools/docs/check.test.mjs"
    ],
    "cgroup": "/sys/fs/cgroup/user.slice/user-1000.slice/user@1000.service/app.slice/fabric-work-4438006cae014ed7a5deb1834a680d3a.service",
    "state": "completed",
    "exit": 0,
    "resource_observation": "command_return_before_service_stop",
    "resources": {
      "memory.peak": "98250752",
      "memory.events": "low 0\nhigh 0\nmax 0\noom 0\noom_kill 0\noom_group_kill 0\nsock_throttled 0",
      "cpu.stat": "usage_usec 27938641\nuser_usec 23893028\nsystem_usec 4045613\nnice_usec 0\ncore_sched.force_idle_usec 0\nnr_periods 0\nnr_throttled 0\nthrottled_usec 0\nnr_bursts 0\nburst_usec 0"
    }
  },
  "stop_confirmed": true,
  "stop_error": null,
  "started_unix": 1791869756.7506032,
  "elapsed_s": 19.014098405838013,
  "storage_root": "/run/media/kmosoti/data/FabricO11y",
  "temporary": "/run/media/kmosoti/data/FabricO11y/scratch/work-ahmurq0h",
  "temporary_removed": true,
  "retained_failure_evidence": null,
  "memory_high_bytes": 17179869184,
  "memory_max_bytes": 21474836480,
  "swap_max_bytes": 0,
  "runtime_max_seconds": 1800,
  "delegated": false
}

```

## results/service-opening-candidate/soak-transition-docs-hooks-03.json

SHA-256 `929b9462ba5fbf9bba3f823f453033e806832fde972819b4c51732cca4cb69ce`, 1600 bytes.

```json
{
  "label": "soak-transition-docs-hooks-03",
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
  "harness_revision": "005a04008888fa3c6106d0d9591580c825eba953",
  "source_status_before": "",
  "storage_root": "/run/media/kmosoti/data/FabricO11y",
  "admission_bytes": 32286377516,
  "admission_observation": {
    "data_bytes": 32286377516,
    "regular_path_bytes": 32286281504,
    "path_count": 383068,
    "uid": 0,
    "gid": 0,
    "attempt": 1
  },
  "reserved_bytes": 1073741824,
  "observations": [],
  "started_utc": "2026-10-13T05:37:41.541465+00:00",
  "state": "completed",
  "log": "/run/media/kmosoti/data/FabricO11y/results/service-opening-candidate/soak-transition-docs-hooks-03.log",
  "launcher_exit": 0,
  "exit": 0,
  "source_status_after": "",
  "finished_utc": "2026-10-13T05:37:43.548226+00:00",
  "log_sha256": "5e23447d144a1e30323fa5f3d2c7ed0969b3f9914c004730155175754edd31bd",
  "resource_receipts": [
    {
      "path": "/run/media/kmosoti/data/FabricO11y/results/service-opening-candidate/resource-containment/fabric-work-112ca3cf381a48789d22387e33baa121.json",
      "sha256": "865cef2a913a03ffa0e34ad9976cda2c5e7095f280567dd5597ef4ff51bb62e4",
      "exit": 0,
      "stop_confirmed": true,
      "retained_failure_evidence": null
    }
  ]
}

```

## results/service-opening-candidate/soak-transition-docs-hooks-03.log

SHA-256 `5e23447d144a1e30323fa5f3d2c7ed0969b3f9914c004730155175754edd31bd`, 1599 bytes.

```text
Running as unit: fabric-work-112ca3cf381a48789d22387e33baa121.service
resource group: /user.slice/user-1000.slice/user@1000.service/app.slice/fabric-work-112ca3cf381a48789d22387e33baa121.service; memory.max=21474836480; swap.max=0
test_broken_link_requests_one_continuation (__main__.HookContract.test_broken_link_requests_one_continuation) ... ok
test_context_is_bounded (__main__.HookContract.test_context_is_bounded) ... ok
test_continuation_guard_reports_remaining_failure (__main__.HookContract.test_continuation_guard_reports_remaining_failure) ... ok
test_malformed_input_fails_explicitly (__main__.HookContract.test_malformed_input_fails_explicitly) ... ok
test_missing_dependencies_are_reported (__main__.HookContract.test_missing_dependencies_are_reported) ... ok
test_missing_runtime_is_not_reported_as_success (__main__.HookContract.test_missing_runtime_is_not_reported_as_success) ... ok
test_missing_state_is_reported (__main__.HookContract.test_missing_state_is_reported) ... ok
test_other_event_is_ignored (__main__.HookContract.test_other_event_is_ignored) ... ok
test_session_start_from_subdirectory (__main__.HookContract.test_session_start_from_subdirectory) ... ok
test_valid_docs_allow_stop (__main__.HookContract.test_valid_docs_allow_stop) ... ok

----------------------------------------------------------------------
Ran 10 tests in 1.285s

OK
          Finished with result: success
Main processes terminated with: code=exited, status=0/SUCCESS
               Service runtime: 1.400s
             CPU time consumed: 1.854s
                   Memory peak: 96.3M (swap: 0B)

```

## results/service-opening-candidate/resource-containment/fabric-work-112ca3cf381a48789d22387e33baa121.json

SHA-256 `865cef2a913a03ffa0e34ad9976cda2c5e7095f280567dd5597ef4ff51bb62e4`, 1795 bytes.

```json
{
  "unit": "fabric-work-112ca3cf381a48789d22387e33baa121",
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
    "unit": "fabric-work-112ca3cf381a48789d22387e33baa121",
    "command": [
      "env",
      "PATH=/run/media/kmosoti/data/FabricO11y/tools/bun-1.4.0:/usr/local/bin:/usr/bin:/bin",
      "BUN_INSTALL_CACHE_DIR=/run/media/kmosoti/data/FabricO11y/tools/docs-bun-cache",
      "python3",
      "-B",
      "tools/docs/test_hooks.py"
    ],
    "cgroup": "/sys/fs/cgroup/user.slice/user-1000.slice/user@1000.service/app.slice/fabric-work-112ca3cf381a48789d22387e33baa121.service",
    "state": "completed",
    "exit": 0,
    "resource_observation": "command_return_before_service_stop",
    "resources": {
      "memory.peak": "101031936",
      "memory.events": "low 0\nhigh 0\nmax 0\noom 0\noom_kill 0\noom_group_kill 0\nsock_throttled 0",
      "cpu.stat": "usage_usec 1849212\nuser_usec 1562383\nsystem_usec 286829\nnice_usec 0\ncore_sched.force_idle_usec 0\nnr_periods 0\nnr_throttled 0\nthrottled_usec 0\nnr_bursts 0\nburst_usec 0"
    }
  },
  "stop_confirmed": true,
  "stop_error": null,
  "started_unix": 1791869861.5710695,
  "elapsed_s": 1.413834810256958,
  "storage_root": "/run/media/kmosoti/data/FabricO11y",
  "temporary": "/run/media/kmosoti/data/FabricO11y/scratch/work-vrc0mrk1",
  "temporary_removed": true,
  "retained_failure_evidence": null,
  "memory_high_bytes": 17179869184,
  "memory_max_bytes": 21474836480,
  "swap_max_bytes": 0,
  "runtime_max_seconds": 1800,
  "delegated": false
}

```

Current pure source SHA-256 `a6c645eec407c60aa29c644729a474a6774466074ffbf01ccd68fda102fcc894`.

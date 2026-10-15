# R3 runtime finite source controls, run 01

Observed2026-10-15, X-188. The exact pinned initial runtime source completed **57 tests, zero failures, zero skips**, command/launcher/wrapper exit0, with confirmed stop and launcher-owned temporary cleanup. This is finite Python source-control evidence only. It establishes no native publication, browser continuity, S1 headroom,7200-second offered interval or candidate soak acceptance. Historical R2 meaning is unchanged.

## Source and admission

- Clean source: `049508a109c33e8eb9f5953b31789ae550e80108`, branch `milestone/soak-exposure`. Source status before and after was empty.
- Candidate packages remain frozen at `8fb6f413179b094288316e25845c137440ba23fa`; no product build/refreeze or publication occurred.
- [X-188 preflight](https://github.com/kmosoti/FabricO11y/issues/59#issuecomment-6198684295) posted17:54:32UTC;60-minute silence elapsed18:54:32UTC. Scheduler explicitly cleared sole slot18:54:45UTC, reconfirmed immediately before the run. Fresh board read/clean source/driver checks were recorded by the scheduler.
- Plan: `DATA/results/soak-r3-source-controls-01/plan.json`, SHA256 `e2ddb79478142a53592d7e4c83523aed2971f3a50659e8cb87ce05992373c2db`.
- Driver: same directory `driver.py`, SHA256 `0fd076057a9729d85cb1291525b20d5d8f49e000e71aeb9950581f269e843d80`.

## Exact command and observed result

From `/run/media/kmosoti/data/FabricO11y/scratch/soak-exposure`:

```sh
python3 -B /run/media/kmosoti/data/FabricO11y/results/soak-r3-source-controls-01/driver.py soak-r3-source-controls-01 1073741824 env PYTHONPATH=tools/qualification:tools python3 -B -m unittest -v test_soak_r3 test_soak_exposure test_soak_tier test_console_bridge test_production_access
```

The driver invokes the required `python3 -B tools/resource_group.py --` around the posted `env PYTHONPATH=tools/qualification:tools python3 -B -m unittest -v test_soak_r3 test_soak_exposure test_soak_tier test_console_bridge test_production_access` command. This cell starts no real Fabric server, simulator, browser or VM. New launch/controller operations are mocked.

Raw unittest output: `Ran 57 tests in 0.048s`, `OK`. The exact new finite controls cover phase ordering/deadlines, changed admission, unavailable prerequisites, narrow normal-control session policy, stopped outer identity, native UI timer/request/body ledgers and adverse mutations. Existing exposure/gate/bridge/production controls remain additional checks. These tests are not independent native observations.

| Observation | Actual value |
| --- | --- |
| Driver start/finish | `2026-10-15T18:57:37.725768+00:00` / `2026-10-15T18:57:38.732205+00:00` |
| Command / wrapper / launcher exit |0 /0 /0 |
| Service | `fabric-work-2f6202884e0e40a9b882e30e52bb96d3` |
| Outer runtime maximum |1800s |
| Kernel-requested high/max/swap maximum |17179869184 /21474836480 /0 bytes |
| Recorded memory peak |29237248 bytes |
| Parent OOM / OOM-kill |0 /0 |
| Reported swap |0B |
| Strict namespace DATA census |33103652960 bytes,397317 paths; no census permission failures |
| Fresh reservation |1073741824 bytes |
| Stop / temporary removal |confirmed /true |
| Post-run owned running services |none |

The parent here uses the ordinary default containment. This cell does **not** exercise or certify the new R3-only5/6GiB final-empty-parent observation mode.

## Immutable retained receipts

DATA is `/run/media/kmosoti/data/FabricO11y`. Private raw paths are provenance references, not public downloads.

| Artifact | SHA256 |
| --- | --- |
| `results/service-opening-candidate/soak-r3-source-controls-01.json` | `c2bb6572b1d1b9688633613c76e11407fe96237d4e69bb57bd3bd8a9f7cd5947` |
| `results/service-opening-candidate/soak-r3-source-controls-01.log` | `f66a448b1b048580e4f0c8266b7ad2ca6c2d8d8f5fd32bd8f44601bce2615c22` |
| `results/service-opening-candidate/resource-containment/fabric-work-2f6202884e0e40a9b882e30e52bb96d3.json` | `d3c3a835b44088d9c33ee4fac0798f6a3ccdb465dcb03015106ff2efd95408e2` |

The resource receipt records actual completed inside command exit0, matching wrapper0, `stop_confirmed=true`, `temporary_removed=true`, no retained failure scratch, memory events all0 and actual CPU accounting. Original raw logs/receipts remain retained. No failure evidence was deleted.

## Pending continuation

- X-191: separately pinned follow-up `a3badb4749a2139ac74d032cd73fd734b10ddbd2`, phase/cross-job/S1/final-parent controls. **Not run** in X-188.
- X-192: four finite real retained-parent cases on that follow-up. **Not run**; the native positive must establish actual host RemainAfterExit/cgroup retention before S1 or FULL.
- X-194: narrow live adapters `a9b92f753c4b34974eb59ecfd38e89a4ebbbbd33`, supervised browser and NativeTrace call-site bindings. **Not run**.
- NativeTrace implementation/controls, actual supervised-browser continuity, real full-rate S1 with25% phase margins, complete source/package/helper/console freeze and exact candidate gates remain prerequisites. A passing source subset does not close #44.

Later admitted results append separate revision-bound sections; they do not reinterpret this initial cell.

## X-191 actual follow-up source result

At clean `a3badb4749a2139ac74d032cd73fd734b10ddbd2`, the exact admitted command below completed **97 tests, zero failures, zero skips**, all command/wrapper/launcher exits0, stop confirmed and temporary scratch removed. Started `2026-10-15T19:39:21.382938+00:00`, finished `2026-10-15T19:39:22.388966+00:00`; source status before/after empty. No running owned service remained. This is source-control evidence only, including finite mocked retained-unit controller joins and the existing lightweight Python subprocess inheritance/exit controls.

```sh
python3 -B /run/media/kmosoti/data/FabricO11y/results/soak-r3-followup-source-01/driver.py soak-r3-followup-source-01 1073741824 env PYTHONPATH=tools/qualification:tools python3 -B -m unittest -v test_soak_r3 test_soak_runtime_bindings test_resource_final_group test_resource_group test_soak_exposure test_soak_tier test_console_bridge test_production_access test_prepare_soak
```

| Retained artifact | SHA256 |
| --- | --- |
| `results/service-opening-candidate/soak-r3-followup-source-01.json` | `99ef54e9445e69b51507c331a599f5aedc83ee9221988176754ae12e37620a44` |
| `results/service-opening-candidate/soak-r3-followup-source-01.log` | `5df1c3d5e1b49b27e2a3f5359232ac3c118136f4d778196d828be07627a81286` |
| `results/service-opening-candidate/resource-containment/fabric-work-0005ed2812c94fdb89753b1d8d8a8011.json` | `5a0fcd40e3089482d8492c8859751dac74c78b2fad3df0df0445affbf8818229` |

The source cell used ordinary default1800s/16–20GiB/noSwap containment, fresh1GiB reservation and strict DATA census33103903805 bytes. Actual service runtime377ms, reported peak33.1M/swap0B. It does not substitute for the native result below.

## X-192 initial native positive: refused, preserved

The first actual finite positive ran on that same clean source, `2026-10-15T19:39:43.464628+00:00`–`2026-10-15T19:39:44.471180+00:00`. It **failed acceptance with launcher exit2** despite actual inside/wrapper exits0 and confirmed stop. No dependent orphan/early/missing case ran after the unexpected refusal. Native child read back5/6GiB high/max, tasks1536 and zero swap, wrote its actual PID/start/boot/cgroup and parent device/inode, then exited0.

```sh
python3 -B /run/media/kmosoti/data/FabricO11y/results/soak-r3-parent-native-01/driver.py soak-r3-parent-positive-01 1073741824 --observe-final-group --delegate --runtime-seconds 7500 env PYTHONPATH=tools/qualification:tools python3 -B tools/qualification/soak_parent_control.py --case positive --out /run/media/kmosoti/data/FabricO11y/results/soak-r3-parent-positive-01
```

The outer receipt reports `final_kernel_observation.state=failed`, `forced_cleanup=true`, `ValueError('different unit/cgroup child receipt')`. Raw systemd show fields were not retained before the original predicate, so neither cgroup disappearance nor a path/suffix mismatch was established by this failed run. The identity predicate was not weakened. Stop was confirmed; no running owned service remained; automatic temporary state moved intact to private `DATA/evidence/fabric-work-dbf12949d2da4702bde2043bc83bd322`. Native output stays in `DATA/results/soak-r3-parent-positive-01/native.json`. This is a harness counterexample, not a product defect or S1/FULL result.

| Retained artifact | SHA256 |
| --- | --- |
| `results/service-opening-candidate/soak-r3-parent-positive-01.json` | `34f2c375c7ba87b12ef6c229f9dc358ae55a8273402e587db026083ad40a6474` |
| `results/service-opening-candidate/soak-r3-parent-positive-01.log` | `713f6a40bb7fb8528d40820ba550b8510c6873d07f79b8f3f79c8e7cbfeb4ca5` |
| `results/service-opening-candidate/resource-containment/fabric-work-dbf12949d2da4702bde2043bc83bd322.json` | `8aabd10739cada4ba5c1e3ea1fdf17c6955c8959225da95ab4ba2157b5b1a7fc` |

The [corrective amendment](https://github.com/kmosoti/FabricO11y/issues/59#issuecomment-6200776772) pins clean `6aaddbdb7d8dee14656ff797499c1fd5dcbe2cd1`: retain raw unit/MainPID/cgroup/existence fields before the unchanged check, then run narrow source controls and a fresh positive02 after scheduler clearance. Empty ControlGroup remains a refusal. Those corrective commands are **not run at this checkpoint**.

## X-192 corrective raw observation: logical unit retained, kernel group removed

On clean `6aaddbdb7d8dee14656ff797499c1fd5dcbe2cd1`, the narrowly instrumented source cell completed **31 tests, zero failures/skips**, all exits0 and confirmed stop. Source driver/run started `2026-10-15T19:43:09.844192+00:00`, ended `2026-10-15T19:43:10.850082+00:00`. It adds an actual-shaped empty-ControlGroup regression which still requires refusal.

```sh
python3 -B /run/media/kmosoti/data/FabricO11y/results/soak-r3-parent-corrective-02/source-driver.py soak-r3-parent-observation-source-02 1073741824 env PYTHONPATH=tools/qualification:tools python3 -B -m unittest -v test_resource_final_group test_resource_group
python3 -B /run/media/kmosoti/data/FabricO11y/results/soak-r3-parent-corrective-02/native-driver.py soak-r3-parent-positive-02 1073741824 --observe-final-group --delegate --runtime-seconds 7500 env PYTHONPATH=tools/qualification:tools python3 -B tools/qualification/soak_parent_control.py --case positive --out /run/media/kmosoti/data/FabricO11y/results/soak-r3-parent-positive-02
```

The fresh native positive02 then again returned **launcher2, inside/wrapper0**, with confirmed stop and preserved failure evidence. Started `2026-10-15T19:43:17.881061+00:00`, ended `2026-10-15T19:43:18.887290+00:00`. The raw pre-predicate observation now establishes the distinction:

```json
{
  "monotonic_ns": 174212117584413,
  "systemd": {
    "ActiveState": "active",
    "SubState": "exited",
    "ActiveEnterTimestampMonotonic": "174211965610",
    "MainPID": "0",
    "Result": "success",
    "ExecMainStatus": "0",
    "ControlGroup": ""
  },
  "child_cgroup": "/sys/fs/cgroup/user.slice/user-1000.slice/user@1000.service/app.slice/fabric-work-f876ed5855084457972cd84e2898bea3.service",
  "child_cgroup_exists": false
}
```

Thus this host retained only the logical unit: MainPID0/exited/success coexisted with an empty `ControlGroup` and an absent actual cgroup path. The unchanged identity check refused that state. `RemainAfterExit=yes` alone does **not** establish retained final kernel accounting here. This is not an acceptable R3 final-parent witness. No orphan/early/missing dependent case ran. Both positive failures remain failed; no raw state was rewritten. No owned running service remained.

| Retained artifact | SHA256 |
| --- | --- |
| `results/service-opening-candidate/soak-r3-parent-observation-source-02.json` | `6637d4be32ca195dffa652ec862aaaf1614f9520bf799c4f737d33f6cc6cacef` |
| its actual outer resource receipt | `6a91099ebaaf923a60396ad43013f9c8ac55a4be0b4582af512f994d81c934db` |
| `results/service-opening-candidate/soak-r3-parent-positive-02.json` | `aed485610c8d6062eefb7a67f4605d058a3d7ea52f44392bd093119f272a00b3` |
| its actual outer resource receipt `fabric-work-f876ed5855084457972cd84e2898bea3.json` | `aa852610f3e31f3d117f1af66615092c7bde84a5505ab35e7ca126f76b7ab217` |
| `results/service-opening-candidate/soak-r3-parent-positive-02.log` | `5a194799b9789ad834e416417f348654dda23ac76dd12bb030f91a367e122466` |

Failure scratch is preserved under `DATA/evidence/fabric-work-f876ed5855084457972cd84e2898bea3`; actual native identity remains under `DATA/results/soak-r3-parent-positive-02`. A different, explicitly reviewed and actually verified kernel-retention/observation mapping is required before native positive acceptance, S1 or FULL. Independently admitted source-only adapter work may continue; it cannot supply the missing final kernel witness.

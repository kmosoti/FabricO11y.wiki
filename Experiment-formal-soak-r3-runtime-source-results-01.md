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

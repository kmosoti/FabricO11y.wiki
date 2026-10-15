# Native custody reader source results, 2026-10-15

These are synthetic source controls, not guest custody, installation acceptance, or release qualification. Frozen product candidate `8fb6f413179b094288316e25845c137440ba23fa` and independent query/delivery/rate oracles are unchanged.

The registered 60-method source run at `df13db3e975879b96d24c75fc2dffb70d00afd29` reproduced 15 failure entries across eight methods with 17 dependent skips (exit 1). Correction `30ef2188e5eb1b9b86d401707a34dd14b5022386` executed all 60 methods with no skips or failures (exit 0). The reader is 485 lines, +68 net, within the registered +80 ceiling.

The correction inventories required private diagnostics without filtering the raw Spool; checks common Resource/Scope protobuf fields and UTF-8; retains collection gaps; validates diagnostic archive identity and append/rotation preservation; checks predecessor label/Strand and complete pending-row/query conservation. Native producer, raw guest stop and service-identity authentication remain pending.

Both runs used the registered guarded driver with a fresh whole-DATA namespace census, 1 GiB reservation, 16/20 GiB memory high/max, no swap and 1800-second deadline. They had no concurrent project workload. The first attempt did not launch tests because the census-only Podman runtime remembered the previous boot (driver exit 1, Podman 125); its 40 KiB runtime directories were archived, not deleted, under `results/service-opening-candidate/census-pre-reboot-runtime-20261015`. Recovery ran through the resource launcher and exited 0.

## Commands and receipts

### custody-native-registration-red-02

Inside the resource launcher:

```sh
env PYTHONPATH=tools/qualification/install:tools/qualification:tools python3 -B -m unittest discover -v -s tools/qualification/install -p 'test_*.py'
```

- Source: `df13db3e975879b96d24c75fc2dffb70d00afd29`; command exit `1`; stop confirmed `True`.
- DATA census: 32301376883 bytes; memory peak: 35262464 bytes; OOM events: 0.
- Outer record: `results/service-opening-candidate/custody-native-registration-red-02.json`, SHA-256 `6a2ad614fc004d9f14f6a214456f1ccc8cbee89c62c067857e3bb0b80de66da2`.
- Log SHA-256: `3bb7684f02df87b3f0caccd1b4857142a07faf5685ac52fc0d563463061c3b09`.
- Resource receipt: `fabric-work-68045e4d93d64867a53e6af2abcc7227.json`, SHA-256 `e9080d1b5773aaacb7c15dcc865c7c918f3a987a48eb85b14fdbbef599ed0dd2`.
- Temporary directory removed: `True`; retained failure evidence: `/run/media/kmosoti/data/FabricO11y/evidence/fabric-work-68045e4d93d64867a53e6af2abcc7227`.

### custody-native-reader-controls-01

Inside the resource launcher:

```sh
env PYTHONPATH=tools/qualification/install:tools/qualification:tools python3 -B -m unittest discover -v -s tools/qualification/install -p 'test_*.py'
```

- Source: `30ef2188e5eb1b9b86d401707a34dd14b5022386`; command exit `0`; stop confirmed `True`.
- DATA census: 32301421386 bytes; memory peak: 36806656 bytes; OOM events: 0.
- Outer record: `results/service-opening-candidate/custody-native-reader-controls-01.json`, SHA-256 `0aebb36084c35a401080145273d825107bc3da5afea718b8ae8ea666e75d7142`.
- Log SHA-256: `fdc8b6ee086a18575ae37c6293d2437eef3327c797eb4aff4d2ae88e26033d9a`.
- Resource receipt: `fabric-work-24d05b3f3cdb4d5ca2a775eaa9bb222a.json`, SHA-256 `998bbfc154e5d8b784b5f298c718a52a2eca53559057e8ed66297bcc24f0ec35`.
- Temporary directory removed: `True`; retained failure evidence: `None`.

No package lifecycle, native VM, browser, soak or compiled fast-profile result is claimed. The registration fixtures remain unchanged; every native gate still requires the exact frozen artifacts and its own observations.

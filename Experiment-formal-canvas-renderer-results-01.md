# Finite metric renderer comparison

The registered two-block comparison selected **uPlot 1.6.32**. Canvas used about
5.7% less mean browser CPU in these four trials, below the required 20% in both
blocks. Both candidates met the latency, correctness, resource and cleanup
guards; the registered close-result rule therefore chose uPlot. This is a finite
engineering choice, with no two-hour stability, leak-freedom, package acceptance
or deployment qualification claim.

## Identity and workload

- Protocol: [finite renderer contract](https://github.com/kmosoti/FabricO11y/blob/0df1f22cf78711ebf897e506a251848b0e4d9251/docs/experiments/formal/canvas-renderer-protocol.md).
- Measured source: `0df1f22cf78711ebf897e506a251848b0e4d9251`, clean Git tree
  `73cce4b8182dedf23c2824412606532cd5331c94`.
- Original ZIP SHA-256:
  `21075e222062bc19817a6b3caf8c0e089b25593009b76b4922960b531f4876a4`.
  The original archive and ten imported members remain unchanged. Its Python
  programs were retained as reference bytes and were never executed.
- Logical fixture SHA-256:
  `738b9a0da636fbb738904a358e864e4f40ef0929fc37a9cf5071730187fc6bcc`.
  Complete logical replay covered 28,800 frames, 72,000 sample positions per
  panel, 20 panels, 1,440,000 positions and 1,395 null gaps. Nulls consume ring
  positions. Final retention was 200,000 positions with 1,240,000 evictions.
- Rust 1.99.0, Leptos 0.8.22, Trunk 0.21.14, Bun 1.4.0, Chrome for Testing
  155.0.8059.39. Chrome binary SHA-256:
  `ed05e73a2cdf875326fcfa438b31c71a6a885a353610731dd52090dfc476f778`.
- Host: Intel Core i7-10750H, six physical cores/twelve logical CPUs, approximately
  31.2 GiB RAM, mounted ext4 data storage. Browser descendants were separately
  limited to 4,000,000,000 bytes rounded down to a page, zero swap, two CPU
  equivalents and 512 tasks, beneath the admitted outer bounded ancestor.
- Each fresh browser session used 20 panels, 512 buckets, 2560×1440 viewport and
  DPR 1. Ordinary ingestion preloaded 10,000 positions per panel before timing.
  Replay then delivered new batches at 4 Hz: 120 seconds warmup followed by
  180 seconds measurement. Preload was separate from measurement.
- Each trial observed 5,200 batches, 1,201 projection commits, final sequence
  5,199/sample 12,999, 200,000 retained positions and 60,000 evictions. All 60
  scheduled input cycles and 120 callbacks were present; dispatch lateness stayed
  within the registered 50 ms bound.

The independent Rust oracle uses direct integer bucket arithmetic and stable
earliest extrema ties. It does not invoke production projection. Original
numeric timestamps are parsed exactly; browser timestamps are decimal strings.
All 29 original checkpoints were checked at their actual batch-end sample
indices, and all 29 corrected sample-exact checkpoints were checked separately.
The original golden file SHA-256 is
`137fd6274207c6e8d48c37bf8ef4db49a27f6b0ed815e9f7ade4bc15fec34619`.
The original mislabeled startup/ring-boundary snapshots were preserved rather
than silently treated as the corrected contract.

## Individual trials

CPU is browser-cgroup core-seconds during the measured phase. PSS is median
browser proportional-set size, distinct from parent cgroup peak memory and
JavaScript heap. Latencies are nearest-rank p95 observations in milliseconds.

| Block/order | Renderer and run identity | CPU core-s | Median PSS bytes | Input p95 ms | Receive-to-draw p95 ms |
| --- | --- | ---: | ---: | ---: | ---: |
| 1/1 | uPlot `2095413-643488744144259-0` | 76.137648 | 627377152 | 16.90 | 59.9703 |
| 1/2 | Canvas `2098301-643819989424350-0` | 71.879621 | 567027712 | 17.20 | 55.5645 |
| 2/1 | Canvas `2099685-644151781804130-0` | 71.912186 | 567759872 | 16.70 | 53.1267 |
| 2/2 | uPlot `2102066-644483035677104-0` | 76.313684 | 596535296 | 16.60 | 60.5676 |

Each run independently passed projection/oracle equality, recorded actual paint
calls, finite raster probes, exact retention/eviction/batch counts, interaction
timing and cleanup checks. Both implementations paint independent extrema and
explicit gaps. Default connected-line behavior was disabled. Cleanup confirmed
empty browser descendants and removal of the owned profile; renderer teardown
reported zero canvas, chart-map, listener, timer and chart-object counts.

Actual defective painters ignoring gaps, retaining evicted data and corrupting
timestamps were exercised in the preceding candidate diagnostics and rejected.
The verifier also rejects recorded calls with a cleared raster. Pointer/keyboard,
resize, DPR changes and repeated mount/unmount were checked separately from CPU
timing. These observations sample finite output; they are not exhaustive pixel
proofs or evidence about future runtime duration.

Mean browser CPU was 71.8959035 core-s for Canvas and 76.225666 for uPlot. Mean
median PSS was 567,393,792 and 611,956,224 bytes respectively. The lower Canvas CPU
did not meet the registered win threshold; no new time was purchased to seek a
different outcome. Current product-scale SVG observations were not mixed into
this 20-panel comparison.

## Commands, failures and controlled evidence

All workloads ran serially beneath the existing resource-group launcher, using
the frozen admission driver at
`/run/media/kmosoti/data/FabricO11y/results/service-query-query-gap-01/bootstrap-driver.py`.
Its legacy scope text is not acceptance credit: this campaign is engineering only.

The native operation chain was `ui-research import`, `verify`, `build`, four
`run IMPORT DIST OUT BUDGET ARM 120 180` invocations, `verify-run` for each raw
receipt, and `compare`. The complete successful campaign launcher command was:

```sh
python3 /run/media/kmosoti/data/FabricO11y/results/service-query-query-gap-01/bootstrap-driver.py \
  canvas-paired-campaign-02 1073741824 --delegate \
  bash /run/media/kmosoti/data/FabricO11y/results/canvas-renderer-01/paired-campaign-02.sh
```

The campaign exited 0, with a
22m14.512s service runtime, 10m36.006s parent CPU, 917.5 MB parent memory peak,
zero swap and a confirmed stop. Browser resources were measured separately.

Controlled data root: `/run/media/kmosoti/data/FabricO11y/results/canvas-renderer-01`.
The original ZIP, `import/`, full-fixture verification `fixture-frozen-01/`, final
prototype `build-08/`, and `paired-campaign-02/` preserve source, asset, browser,
oracle, raw/context/verified, screenshot, log, CPU/PSS/heap and cleanup identities.
This private data-drive inventory is not a publicly downloadable evidence archive.
No credentials, browser profiles or collected customer payloads are published here.

- Outer log SHA-256:
  `d9ba9e70655dd72237a7144790eeeb9fa071d45ebbe0888716d4d4f7d81568f6`.
- Resource receipt `fabric-work-a12fdba886b843879619e5f0a212c90a.json` SHA-256:
  `7cb0248a9a6ab90c18e6175a1358e43aea6d0d220ae5a368156b9764e49d26dc`.

Earlier attempts remain separate failed or interrupted evidence: replay startup
race, overlapping controls, stale DPR backing, clipped-boundary raster probes,
and missing/late interaction coverage. The first paired campaign was deliberately
interrupted during warmup when the input-coverage review found the defect; it
was not reused as a measured pair. The corresponding regression contracts and
controls are [retained in code](https://github.com/kmosoti/FabricO11y/blob/0df1f22cf78711ebf897e506a251848b0e4d9251/docs/experiments/formal/canvas-renderer-counterexamples.md).

At comparison completion the one cumulative budget recorded
**1,610.783532757 elapsed browser seconds**, including failed and interrupted
attempts, with **189.216467243 seconds remaining** and no active reservation.
The focused production rollout check uses that same ledger. Short trials support
this selection only; a two-hour stability investigation requires a later explicit
admission. Package/native acceptance remains owner-paused.

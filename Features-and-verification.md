# Features and verification

Development snapshot [`0d14f2c517ed1a0a49d2445be77cda9c9e3bf796`](https://github.com/kmosoti/FabricO11y/commit/0d14f2c517ed1a0a49d2445be77cda9c9e3bf796). It may describe unreleased functionality. Use `fabric guide <topic>` for offline instructions. Test and proof entries describe the scope of checks available at this revision.

## Single-host observability

Inspect current Linux host and agent observations from the local collector without connecting to a receiver.

Run `fabric guide local`.

- Read a locally collected metric
  `fabric query metrics --since 1h --json`
  The JSON envelope identifies the metrics domain and reports rows within the lookback window, subject to local retention.

Documentation

- [`docs/collection.md`](https://github.com/kmosoti/FabricO11y/blob/0d14f2c517ed1a0a49d2445be77cda9c9e3bf796/docs/collection.md)

- [`docs/architecture.md`](https://github.com/kmosoti/FabricO11y/blob/0d14f2c517ed1a0a49d2445be77cda9c9e3bf796/docs/architecture.md)

Scoped proof references

- [`admission_kernel.watermark_advance_contract`](https://github.com/kmosoti/FabricO11y/blob/0d14f2c517ed1a0a49d2445be77cda9c9e3bf796/proofs/ExtractedAdmission.lean) — The extracted watermark helper is monotone and preserves the committed value when the caller reports a failed flush. The caller supplies a truthful flush result. Filesystem durability and the daemon's observation of flush outcomes require runtime evidence.

- [`Telemetry.watermark_trace_monotone`](https://github.com/kmosoti/FabricO11y/blob/0d14f2c517ed1a0a49d2445be77cda9c9e3bf796/proofs/Telemetry.lean) — The independent natural-number watermark model is monotone over a trace of candidate flushes. The model takes abstract flush outcomes as inputs and does not model Parquet publication.

## Spindle and canonical custody

Inspect durable local Spindle and optional receiver custody. Each contiguous receiver frontier belongs to one configured origin.

Run `fabric guide custody`.

- Compare the Spindle, receiver, and collector frontiers
  `fabric custody --json`
  The response reports which stores can be reached and their known progress. A custody acknowledgment does not establish query visibility.

Documentation

- [`docs/collection.md`](https://github.com/kmosoti/FabricO11y/blob/0d14f2c517ed1a0a49d2445be77cda9c9e3bf796/docs/collection.md)

- [`docs/canonical-custody.md`](https://github.com/kmosoti/FabricO11y/blob/0d14f2c517ed1a0a49d2445be77cda9c9e3bf796/docs/canonical-custody.md)

Scoped proof references

- [`Custody.publication_requires_full_readback`](https://github.com/kmosoti/FabricO11y/blob/0d14f2c517ed1a0a49d2445be77cda9c9e3bf796/proofs/Custody.lean) — Publication in the independent custody model requires successful full byte readback. The model uses abstract storage and message operations. Receiver durability and actual retry behavior require integration tests.

## Distributed observability

Follow multiple Spindle origins forwarding to one authenticated canonical receiver and compare their separate progress.

Run `fabric guide fleet`.

- Inspect known origin frontiers at the configured authority
  `fabric-query progress`
  The receiver returns its authority and a prefix per authorized origin. Configure FABRIC_ENDPOINT and FABRIC_CREDENTIAL_FILE first.

Documentation

- [`docs/canonical-custody.md`](https://github.com/kmosoti/FabricO11y/blob/0d14f2c517ed1a0a49d2445be77cda9c9e3bf796/docs/canonical-custody.md)

- [`docs/investigation.md`](https://github.com/kmosoti/FabricO11y/blob/0d14f2c517ed1a0a49d2445be77cda9c9e3bf796/docs/investigation.md)

Scoped proof references

- [`Custody.arbitrary_trace_preserves_source_prefix`](https://github.com/kmosoti/FabricO11y/blob/0d14f2c517ed1a0a49d2445be77cda9c9e3bf796/proofs/Custody.lean) — The independent custody model preserves a contiguous source prefix over arbitrary modeled event traces. The result covers modeled events. It does not establish deployment availability or bound network delay.

## Source-fenced receiver queries

Use the typed receiver API for source-scoped queries with a bounded snapshot, budget, and coverage report.

Run `fabric guide query`.

- Read original evidence for a known authorized canonical record
  `fabric-query evidence <canonical-id>`
  A configured receiver returns the original JSON for an authorized record or an explicit error.

Documentation

- [`docs/investigation.md`](https://github.com/kmosoti/FabricO11y/blob/0d14f2c517ed1a0a49d2445be77cda9c9e3bf796/docs/investigation.md)

- [`docs/fabric-server-evaluation.md`](https://github.com/kmosoti/FabricO11y/blob/0d14f2c517ed1a0a49d2445be77cda9c9e3bf796/docs/fabric-server-evaluation.md)

## Receipt projection readiness

Check whether the exact observation in a local Spindle receipt is queryable at the selected projection target.

Run `fabric guide receipts`.

- Wait for a locally committed row
  `fabric projection-ready --origin <origin> --receipt receipt.json --wait 30s --json`
  The command returns visible only for exact committed evidence, pending at a lagging frontier, or unavailable when evidence cannot be established.

- Check the authorized canonical projection
  `fabric projection-ready --origin <origin> --receipt receipt.json --target canonical --authority <authority> --json`
  The receiver reports distinct custody and projection frontiers when it can establish the scope and the requested receipt.

Documentation

- [`docs/collection.md`](https://github.com/kmosoti/FabricO11y/blob/0d14f2c517ed1a0a49d2445be77cda9c9e3bf796/docs/collection.md)

- [`docs/canonical-custody.md`](https://github.com/kmosoti/FabricO11y/blob/0d14f2c517ed1a0a49d2445be77cda9c9e3bf796/docs/canonical-custody.md)

- [`docs/deployment-verification.md`](https://github.com/kmosoti/FabricO11y/blob/0d14f2c517ed1a0a49d2445be77cda9c9e3bf796/docs/deployment-verification.md)

Scoped proof references

- [`admission_kernel.projection_frontier_contract`](https://github.com/kmosoti/FabricO11y/blob/0d14f2c517ed1a0a49d2445be77cda9c9e3bf796/proofs/ExtractedAdmission.lean) — The frontier decision advances only through a contiguous, origin-qualified completed range. The caller supplies authenticated origin and completed publication evidence. Transport, Parquet and redb durability require runtime checks.

## Effective settings and headroom

Inspect versioned settings, overrides, receiver budget inputs, and the Linux limit behind the automatic hot ring budget.

Run `fabric guide settings`.

- Inspect the effective collector configuration
  `fabric --config /data/fabrico11y/fabric.toml settings --json`
  The report gives resolved fields, each value’s source, and the automatic hot ring budget inputs. When a receiver profile exists, it also previews the receiver resource policy using the settings process limits.

Documentation

- [`docs/settings.md`](https://github.com/kmosoti/FabricO11y/blob/0d14f2c517ed1a0a49d2445be77cda9c9e3bf796/docs/settings.md)

- [`docs/collection.md`](https://github.com/kmosoti/FabricO11y/blob/0d14f2c517ed1a0a49d2445be77cda9c9e3bf796/docs/collection.md)

Scoped proof references

- [`admission_kernel.elastic_spendable_contract`](https://github.com/kmosoti/FabricO11y/blob/0d14f2c517ed1a0a49d2445be77cda9c9e3bf796/proofs/ExtractedAdmission.lean) — The extracted implementation reserves a quarter of a known capacity, rounded up. The caller supplies an accurate finite capacity. Linux limit discovery and memory behavior require runtime checks.

- [`admission_kernel.elastic_can_admit_contract`](https://github.com/kmosoti/FabricO11y/blob/0d14f2c517ed1a0a49d2445be77cda9c9e3bf796/proofs/ExtractedAdmission.lean) — One more owner fits exactly when the current owner count is strictly below capacity. The caller serializes new admissions and accounts for live ownership through cleanup.

- [`admission_kernel.elastic_lease_return_contract`](https://github.com/kmosoti/FabricO11y/blob/0d14f2c517ed1a0a49d2445be77cda9c9e3bf796/proofs/ExtractedAdmission.lean) — The extracted implementation returns idle capacity while preserving live charges. The caller accounts for ownership, including work still in flight, and applies the decision only to an elastic resource.

## Verification and release history

Published packages and release notes are available on the [GitHub releases page](https://github.com/kmosoti/FabricO11y/releases). The [coverage manifest](https://github.com/kmosoti/FabricO11y/blob/0d14f2c517ed1a0a49d2445be77cda9c9e3bf796/verification/coverage.toml) lists the declared executable checks. [Candidate verification](https://github.com/kmosoti/FabricO11y/blob/0d14f2c517ed1a0a49d2445be77cda9c9e3bf796/CONTRIBUTING.md#candidate-verification) explains how to record the checks run at a source revision.

The [earlier development snapshot](https://github.com/kmosoti/FabricO11y/tree/ce2a2ab75fc8efc8eabb2cfd88ecdd95f71b994c), [research and experiment index](Index), and [evidence policy](Evidence-policy) preserve historical context. [Observability epic](https://github.com/kmosoti/FabricO11y/issues/166) tracks delivery and qualification. The [previous generated index](https://github.com/kmosoti/FabricO11y/wiki/Features-and-verification/619161f5861aa60efba3a8b0553103dfd239a15c) records the earlier candidate.

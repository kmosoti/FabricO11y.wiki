# Features and verification

Use the documentation for the version you run. Published packages and their
release notes are listed on the [GitHub releases page](https://github.com/kmosoti/FabricO11y/releases).

## Development workflows

These references describe `develop` at `ce2a2ab75fc8efc8eabb2cfd88ecdd95f71b994c`.
Use the [source revision](https://github.com/kmosoti/FabricO11y/tree/ce2a2ab75fc8efc8eabb2cfd88ecdd95f71b994c)
to reproduce the corresponding development workflows.

| Topic | Workflow | Documentation |
| --- | --- | --- |
| Single-host observability | Inspect retained metrics with `fabric query metrics --since 1h --json`. Local queries can run while the receiver is disconnected. | [Collection](https://github.com/kmosoti/FabricO11y/blob/ce2a2ab75fc8efc8eabb2cfd88ecdd95f71b994c/docs/collection.md) |
| Spindle and canonical custody | Use `fabric custody --json` to inspect store availability and known frontiers. Custody and query visibility are separate observations. | [Canonical custody](https://github.com/kmosoti/FabricO11y/blob/ce2a2ab75fc8efc8eabb2cfd88ecdd95f71b994c/docs/canonical-custody.md) |
| Distributed observability | Inspect the authority and its per-origin frontiers with `fabric-query progress` against a configured receiver. | [Receiver configuration](https://github.com/kmosoti/FabricO11y/blob/ce2a2ab75fc8efc8eabb2cfd88ecdd95f71b994c/docs/canonical-custody.md) |
| Source-fenced receiver queries | Request authorized original evidence with `fabric-query evidence <canonical-id>`. Read query coverage by origin and snapshot. | [Typed investigations](https://github.com/kmosoti/FabricO11y/blob/ce2a2ab75fc8efc8eabb2cfd88ecdd95f71b994c/docs/investigation.md) |

## Verification evidence

- The coverage manifest lists declared executable checks, their scope, and
  their assumptions. A candidate receipt records the checks run for one source
  revision. [Coverage manifest](https://github.com/kmosoti/FabricO11y/blob/ce2a2ab75fc8efc8eabb2cfd88ecdd95f71b994c/verification/coverage.toml) · [Candidate verification](https://github.com/kmosoti/FabricO11y/blob/ce2a2ab75fc8efc8eabb2cfd88ecdd95f71b994c/CONTRIBUTING.md#candidate-verification)
- Extracted Lean theorems establish properties of the translated Rust kernel
  within their assumptions. Independent models establish properties of their
  abstract transitions. See the proof documentation for each boundary.
  [Proofs and scope](https://github.com/kmosoti/FabricO11y/blob/ce2a2ab75fc8efc8eabb2cfd88ecdd95f71b994c/proofs/README.md)
- Historical reports retain the revision, workload, and outcome of each
  experiment. [Research and experiment index](Index) · [Evidence policy](Evidence-policy)

## Planned work

The observability epic tracks single-host and distributed qualification and
the services' own metrics, events, logs, and traces. Receipt-specific readiness
and the offline `fabric guide` each have a separate issue.
[Observability epic](https://github.com/kmosoti/FabricO11y/issues/166) · [Local receipt readiness](https://github.com/kmosoti/FabricO11y/issues/165) · [Offline guide](https://github.com/kmosoti/FabricO11y/issues/178)

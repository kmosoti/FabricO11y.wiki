# Exact-candidate bounded release acceptance

These are finite acceptance results for the proposed `v0.1.0-alpha.1` bundle.
No release tag or artifact publication is authorized by this report. The owner
retains the final publication decision. No deployment profile is qualified.

Product source: `84a585d35cced26de170c4b34c0a05aab79fae3b`.
Packaged snapshot: `34591b7b1390852ad9984339a9fa102c8259d743`.
DEB SHA256: `5c40a5171ed2dffb6e6d6d7f387210d34997a651c15bbfb661b037f1b1ec84b3`.
RPM SHA256: `a042e92eafd4d6126858e75d46e8a67fd0da7a843b35ceb4544058b8122897c0`.
Production inputs remain unchanged at the later harness revisions below.

## Full bounded pressure cells

Harness: `ff0eb909783f5da1f3052d91ce2297710812d7ad`.
The [owner-reviewed preflight](https://github.com/kmosoti/FabricO11y/issues/59#issuecomment-6391331349)
contains the three exact commands, package/helper identities and resource limits.
The [registered protocol](https://github.com/kmosoti/FabricO11y/blob/ff0eb909783f5da1f3052d91ce2297710812d7ad/docs/experiments/formal/service-pressure-protocol.md)
and its one-second management amendment define the decision rule. Each cell used
100 identities, 180 seconds of actual offered work, fixed metric offers and
fivefold log offers during seconds 60–79. Setup was unmeasured and paced.

| Cell | Original exit / independent grade | ACKed / created Batches | Rejection rounds | Burst creation-to-ACK p99 | Sampled server peak RSS |
| --- | --- | --- | --- | --- | --- |
| `alert-pressure-a11fa001-02` | 0 / 0 | 18,000 / 18,000 | 200 | 0.153928 s | 74.398 MiB |
| `alert-pressure-a11fa002-02` | 0 / 0 | 18,000 / 18,000 | 200 | 0.145272 s | 77.094 MiB |
| `alert-pressure-a11fa003-02` | 0 / 0 | 18,000 / 18,000 | 200 | 0.146396 s | 73.859 MiB |

All 13 original gates were true in each cell. Every one-second measured
management slot was covered. Each full cell retained 200 revoked 401 responses,
200 unknown-credential 401 responses and 200 malformed-body 400 responses;
40 rounds occurred during the burst. Final backlog was zero. Original resource
and shutdown receipts were joined independently; no swap or OOM kill occurred.
All owned cell scratch was removed after original evidence capture.

The unchanged Python delivery oracle independently regraded the original source,
recovery and native companion custody ledgers. An injected missing ACKed recovery
record was rejected under ACKED-DURABLE in each cell. Receipt controls also
rejected unconfirmed cleanup, uncapped CPU and incorrect memory. This report
does not replace those oracles or assign full-cell credit to a smoke.

The outer envelope was 6 GiB maximum, 5 GiB high, four CPU equivalents,
1,536 tasks, zero swap and a 1,800-second deadline, applied and kernel-verified
before payload. Server CPUs were 4–5; workers were 2–3. The server and companion
shared the original 4 GB subgroup and the browser had its separate 1 GiB group.
Complete storage census included Blade and G15, with the unchanged 95 GB stop.
G15 ran no project workload during these cells. Campaigns ran serially.

The earlier `alert-pressure-a11fa001-01` remains failed (original exit 1):
six malformed probes returned 503. Their start times clustered with whole-second
producer submissions. An exact-package native control independently returned
503 with all 16 intake permits held, then 400 after release; unknown credentials
remained 401. This supports an admission-collision explanation but does not
prove the exact cause of every original response. The replacement harness
places all 200 rounds at half-second deadlines with a quarter-second phase,
inside the registered spacing bound. No refused probe was retried, omitted or
accepted; every negative outcome and the full offered workload stayed unchanged.

## Other candidate evidence

Ten fresh installation/lifecycle/refusal/mutation cells, the 70-row packaged
Chrome/Firefox matrix and supplements, six main service cells, four million-record
query cells with a separate trace fixture, and the named storage/fault controls
retain their exact original command identities and independent grades.
The release evidence index contains their private receipt identities and hashes.

Both fresh owner directions completed: `alert-owner-debian-fedora-16` on harness
`7feab643ade8efaa67c41ec97952d4084898c9c6` and
`alert-owner-fedora-debian-04` on harness
`25d66069d63f2ab0e2057e40cfedd5e8d4fed566`. Both used guide
`78b939ff540f71c361f292ad1b12d4c1f0339cce`, fresh Blade server/G15 edge guests,
four stages, twelve independent query verdicts per direction and native custody
joins. Original commands and independent grades exited 0; both hosts stopped
their owned processes and successful guest scratch was cleaned.

Fast run `40141551209` supplied 20 checks and extended run `40141551202`
supplied 10 checks, with original command/shutdown receipts and independent
native grading exit 0 at actual CI merge
`482b0d6b86dbd5c8b13623bc1b27832ffe5e3d25`, tree-equal to harness `ff0eb90`.
The 32 focused security executions retain source `07c35b6`; all named Rust,
resource and security inputs match the current harness. Compatibility is not
a new execution. Later documentation edits retain separate checks.

## Scope and retained evidence

All twelve required alpha gate groups now have acceptance evidence. B7 is
explicitly deferred, not passed. Four full cross-family forwarding campaigns,
three 30-minute outages and the full 7,200-second R3 soak are deferred under the
owner-approved release policy. No short run or earlier candidate substitutes
for that exposure. Final bundle/cleanup verification and owner publication
authorization remain separate closure steps.

Debian 13 genericcloud `20261001-2618` and Fedora 44 Cloud `1.7` are tested
guest environments, with exact package/kernel/tool versions in the release
ledger. G15 Fedora 45 is the execution host only, with no Fedora 45 product
acceptance credit. Blade hosts the installation matrix and main/query/pressure
work. G15 owner edges use KVM, 2 vCPUs and 1,536 MiB RAM inside a 2 GiB outer
cap; Blade's owner outer cap is 6 GiB, preserving the combined 8 GiB envelope.
Owned SSH forwarding over Tailscale preserves native Fabric TLS and per-node
authentication; original placement receipts record the private endpoints,
guest identities and clock uncertainty. No synchronized-clock latency claim
is inferred from those owner walkthroughs.

Raw journals, Spools, browser profiles, fixture credentials and access backups
remain controlled private evidence. This page contains reviewed summaries only.
The release has one owner; readers see all telemetry until expiry or revocation.
Physical/mobile passkeys and physical power loss are untested. Historical
failures retain their real exits and private byte-verified archives.

## Pressure evidence identities

Aggregate `pressure-campaign-alert-02/all-three-terminal-01.json`, SHA256 `5924ac94947d7e7cfae6e0d0984f5a06f45d131c7766cd6de3035dcc7254ce92`; original aggregate command exited 0 under resource containment.

- `alert-pressure-a11fa001-02` independent grade SHA256 `0b59924f84416ec957e796385ee594de7b14dc328e9a1ccd6a2819160e6400f4`; original command receipt `dac369952d1c444d99ca0ce78ee99bd77082718919487c6fcf1fd22ecdf4078e`; independent grading command receipt `9e30e6ab1d425c5437750eea9d585274e876d2942cf054bb690ad0639934622f`.
- `alert-pressure-a11fa002-02` independent grade SHA256 `20224e66a3ccf31e42d594e2e5f9b772a951e44ec7ac4aa7870fab4f911dcf81`; original command receipt `f3c51b052277aa5478a93e7f19291b08b2b58e45835d0db3c35b2bccb63c5412`; independent grading command receipt `92675a712a7b69c2b3b80383466df951a7ecfd0f86213fa82cc4c531c049a6c2`.
- `alert-pressure-a11fa003-02` independent grade SHA256 `b9257acee9465732e7723f4fbfe687573d4d5cb20508fbb910c87e014e25ba2a`; original command receipt `19d48ffe840b0d96ca60639f715876fffd7befe3c1529ba230cfb94ac793a357`; independent grading command receipt `a06d6a3f96a49ff59beef4a27f43e03d74966b26955b3e5ca0ebc08559500377`.

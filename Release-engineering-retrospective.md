# FabricO11y release effort and hallucination safeguards

Recorded 2026-10-25 UTC, after publication of
[v0.1.0-alpha.1](https://github.com/kmosoti/FabricO11y/releases/tag/v0.1.0-alpha.1).
The release required product repairs, test-harness repairs, independent acceptance,
resource containment, evidence reconciliation and publication verification. Much of
the repeated work came from discovering that the execution and evidence machinery
had assumptions of its own. More generated code or more confident review would
not have removed those assumptions.

The engineering conclusion is to make unsupported completion claims difficult to
express and impossible to admit without evidence. Here, “hallucination” means an
unsupported assertion about implementation, identity, execution or completion.
The failures below do not establish a model's internal cause or a hallucination
rate. Some were ordinary programming errors, legitimate product defects,
incorrect fixture assumptions or hosting behavior. Their common danger was that
a plausible explanation or partial success could have been promoted into a false
release claim.

## What shipped

Product source `84a585d35cced26de170c4b34c0a05aab79fae3b` and packaged snapshot
`34591b7b1390852ad9984339a9fa102c8259d743` produced the accepted packages. The
release tag targets `202f8f5c23d04fdad1215b9e59646a4fae5b4c88`, a later source
revision carrying tooling and acceptance documentation. These are distinct
identities, not interchangeable names for the package source.

| Artifact | Tested version | SHA256 |
| --- | --- | --- |
| Debian amd64 | `0.1.0~alpha.1` | `5c40a5171ed2dffb6e6d6d7f387210d34997a651c15bbfb661b037f1b1ec84b3` |
| RPM x86_64 | `0.1.0-0.alpha.1` | `a042e92eafd4d6126858e75d46e8a67fd0da7a843b35ceb4544058b8122897c0` |

Eight approved asset contents were published and independently downloaded without
credentials; all eight hashes matched the frozen bundle. `sha256sum -c
SHA256SUMS` exited 0. GitHub normalized the Debian download filename from `~` to
`.`; the release page records the transport-to-canonical filename mapping, with
unchanged bytes and installed package version. The first publication attempt
failed while looking up its newly created draft by tag; that exit 1 remains
retained. The successful continuation addressed the existing draft by ID and
verified its assets before publishing. It created no second release.

Twelve required gate groups completed under the owner-approved alpha boundary.
B7 was deferred; specified B6 deployment campaigns were also deferred. Four full
cross-family campaigns, three 30-minute outages and the full 7,200-second R3 soak
were not passed. No deployment profile is qualified. See the
[exact acceptance ledger](https://github.com/kmosoti/FabricO11y/blob/202f8f5c23d04fdad1215b9e59646a4fae5b4c88/docs/milestones/service-release-evidence.md)
and [revision-pinned acceptance report](https://github.com/kmosoti/FabricO11y/wiki/Experiment-formal-service-release-acceptance-results-01/888e1ac55f4ae56ef43ae9d0b158ca29cec8f8e3).

## The work that got the release out

This is a workstream account of the retained engineering record. Earlier reports
keep their own revisions, commands and outcomes; they supply history, not
acceptance credit for the final packages.

| Workstream | Effort and result | Evidence anchor |
| --- | --- | --- |
| Product foundation | Pure semantic core, effect boundaries, durable Spool/TLS/ACK delivery, bounded sealing, retained query semantics, self-observation, console/access and packaging. Earlier research informed these mechanisms without qualifying every deployment. | [Product contract](https://github.com/kmosoti/FabricO11y/blob/202f8f5/docs/PRODUCT-CONTRACT.md), [architecture](https://github.com/kmosoti/FabricO11y/blob/202f8f5/docs/architecture/system.md), [research overview](Research-overview) |
| Executable acceptance | Independent Python delivery/query/rate oracles, source/property/model/fuzz checks, mutation controls, resource receipts and independent native receipt grading. Model approval was removed as a gate. | [ADR-0018](https://github.com/kmosoti/FabricO11y/blob/202f8f5/docs/decisions/ADR-0018-accept-work-on-executable-evidence.md), [verification matrix](https://github.com/kmosoti/FabricO11y/blob/202f8f5/docs/formal/verification-matrix.md) |
| Early integration and CI | Reconciled fixture request rates with admission limits, actual Cargo targets, isolated mutation builds, production mutation selectors, fuzz lockfiles, compiler paths and partial audit output. Six earlier heads each launched three workflows; failures and cancellations were retained. | [Integration review](Release-integration-review), [agent execution review](Agent-execution-review) |
| Native packaging and reproducibility | Repaired service-compatible log opening, established reproducible console/package inputs and preserved superseded package results. Later native custody capture had to distinguish pause, stable ACK prefix, stopped capture, credential transitions and actual reboot identity. | [Log-opening investigation](Experiment-formal-service-log-opening-run-01), [installation continuation](Experiment-formal-installation-release-run-03), final ledger B1/B2/B8 |
| Necessary successor candidates | The initial Blade/G15 source `b1e5874` / package snapshot `43150db` was blocked by the certificate-distrust dependency advisory. Subsequent blockers involved opt-in timing capture overflow, cadence/visibility observations, the Tokio I/O-safety advisory and validation-alert presentation. Successor construction, provenance, admission and affected fresh acceptance were repeated. | Private `queue.json` successor history and candidate-build plans; [committed history](https://github.com/kmosoti/FabricO11y/compare/b1e5874...84a585d) |
| G15 placement and isolation | Staged hash-verified inputs in an owned disk workspace, added remote placement to the existing lifecycle, preserved live Olo/Spindle, kept the server on Blade and used one KVM edge guest on G15. Verified wrong hashes/identity, startup failure, disconnect, timeout and partial evidence. | `remote-effect-controls-terminal-08.json`; owner placement receipts and ledger |
| Network and time | Owned SSH forwarding over Tailscale retained native Fabric TLS and per-node authentication. Guest routing, SELinux interaction, listener readiness, response timing and clock uncertainty required explicit observation. Management remained separate from fixture data-path controls. | `clock_channel_repair`, `owner-forward-selinux-cause-01.json`, per-run `edge-placement.json` |
| Native installation | Ten fresh compatible cells covered Debian/Fedora lifecycle, upgrade, removal/reset, SELinux and producer refusal/mutation controls. Faulty custody witness/input assumptions were corrected before fresh trials received credit. | `native-compatible-alert-03/actual-ten-terminal-01.json` |
| Browser and owner experience | Completed the 70-row packaged Chrome/Firefox matrix and supplements. Investigated actual synthesized accessibility output, session clocks, resident-key denials, readable CA instructions, effective guest memory and restored-file gaps. Both complete fresh owner directions then ran on Blade/G15. | `browser-compatible-alert-04/all-70-terminal-01.json`; owner runs `alert-owner-debian-fedora-16` and `alert-owner-fedora-debian-04` |
| Service, query and fault acceptance | Six main cells, four million-record query cells plus a trace fixture, exact-product fault controls and three full bounded pressure cells. Each pressure cell offered 180 seconds of work for 100 identities and ACKed all 18,000 Batches. Independent oracles and negative controls remained required. | `service-campaign-alert-01`, `query-campaign-alert-01`, `service-fault-controls-compatible-alert-01.json`, `pressure-campaign-alert-02/all-three-terminal-01.json` |
| Scope and decision control | Maintained a persistent queue, preserved failures and issued escalating stress reports. Owner-approved separate policy changes corrected specific verifier assumptions. The alpha boundary was narrowed explicitly; publication remained a separate owner decision. | [Scope amendment](https://github.com/kmosoti/FabricO11y/pull/125), policy PRs [132](https://github.com/kmosoti/FabricO11y/pull/132), [134](https://github.com/kmosoti/FabricO11y/pull/134), [136](https://github.com/kmosoti/FabricO11y/pull/136) |
| Final closure | Joined exact-candidate receipts, recorded tested environments/limitations, verified fast/extended/security evidence, checked the bundle and corruption control, archived owned source/guest scratch, preserved live services, obtained publication approval and verified public downloads and tag CI. | `release-completion-audit-01.json`, `public-download-verification-01.json`, `hosted-tag-fast-ci-01/verdict-01.json` |

The accepted owner directions each retained four stages and twelve independent
query verdicts. The required edge guest stayed at two vCPUs and 1,536 MiB; split
outer maxima were 6 GiB on Blade and 2 GiB on G15. Source checks had a separate
4 GiB/four-CPU profile. Limits, zero swap, task caps and deadlines had to be
kernel-verified before the payload. Heavy measured campaigns remained serial.

## Hallucinations and mistaken assumptions to engineer against

These are observed mechanisms or concrete risks exposed by the record. The
rejection checks in the last column are existing protections or proposed
regressions; a proposal is not evidence that it has already been implemented.

| Unsupported claim or assumption | What the record exposed | Engineering safeguard and discriminating check |
| --- | --- | --- |
| “This is the tested candidate.” | Product source, packaged snapshot, helper, harness, guide, CI merge and tag target had different identities. Successors invalidated affected old acceptance. | Bind every verdict to artifact hashes and its actual input identities. Reject a stale candidate/helper or a changed production input. Existing provenance/compatibility checks cover this boundary. |
| “The command passed, so the gate passed.” | Earlier extended checks all exited 0 while fuzzing changed the lockfile; final receipt validation correctly failed. A negative-control wrapper can exit 0 because its child failed as expected. | Require command, original exit, source state, oracle verdict and cleanup together. Preserve expected child failures explicitly. Reject dirty inputs, a missing receipt and a failed positive child. |
| “SSH success proves remote completion.” | Transfer/transport status did not establish guest identity, original worker exit, complete evidence or shutdown on both hosts. | Use a two-host completion join. Keep correct-transfer and wrong-hash/identity/startup/disconnect/timeout/partial controls. Reject partial evidence even when transport succeeds. |
| “The service inherited our resource limits.” | A user-systemd service can occupy a different cgroup. Configured memory and effective guest memory also differ because physical/ancestor ceilings apply. | Inspect the payload's actual cgroup and ancestor controls before launch. Verify exact configured limits, effective ceiling, no swap, tasks and deadline. Test missing or uncapped controls; retain the separately approved physical-memory correction. |
| “A successful source check proves the package works.” | Native lifecycle, real packaged browsers and fresh-owner workflows found issues beyond source controls. G15's Fedora 45 host was not a Fedora 45 product trial. | Keep source, package, browser and guest evidence distinct. Label exact tested environments and roles. Refuse host-to-guest and source-to-package acceptance substitution. |
| “The harness is neutral.” | Early probes exceeded a console rate budget. Later pressure malformed probes collided with intake admission: six returned 503 in a failed full cell. | Test real fixture cadence against product limits before full runs. Preserve the failing result. Prospectively register a valid replacement; retain every required offer and denial. The pressure replacement changed phase, not accepted status codes or counts. |
| “We know why it failed.” | The pressure permit-holding control supported an admission-collision explanation but did not prove the cause of every original 503. One owner readiness failure remained causally unconfirmed. | Separate observation, hypothesis and demonstrated mechanism. Choose a small counterfactual control before another expensive run. Do not turn a useful repair into proof of the original cause. |
| “The screen shows it, so the user received it.” | A validation alert existed in the DOM/accessibility tree without the required synthesized speech/PCM growth in the registered window. | Check the actual user-facing output and retain its evidence, with a missing-output control. DOM existence alone cannot satisfy an audio assertion. |
| “The browser is logged in, so its next mutation is valid.” | Native restart login updated the browser cookie while the PWA retained old CSRF state. A later revoked-edge probe did not yield its required 401. | Synchronize through the real Check session control and wait for completion. Paired stale/synchronized tests distinguish session state from product authorization. Fresh full directions remained required. |
| “Restoration should produce zero gaps.” | Restoring the diagnostic file preserved bytes while changing its inode. Reporting a rotation gap was truthful; the old blanket zero-gap adapter rejected it. | Admit only the approved native identity/preserved-prefix case and independently check every returned gap. Keep unchanged signal query oracles. Gap dropping, duplication, wrong identity/time/sequence and answer mutations must fail. |
| “Any denial proves the security control.” | A legacy admin route required exact 401 plus `use a console credential`; genuine retained old-key denial required exact 403 plus `access denied`. Wrong credential types can make an invalid test look secure. | Construct the actual credential/assertion, check exact route/status/body and preserve unrelated denial expectations. Separate policy approval from implementation and fresh acceptance. Never broaden to “any 4xx.” |
| “A safe filename or version is obvious.” | The G15 guard rejected `~` in a Debian staging filename. GitHub independently normalized `~` in the public asset name. Neither changed package bytes. | Treat transport filename, canonical checksum filename and installed version separately. Keep safe staging guards; verify hashes after transfer/download and document only the explicit mapping. |
| “Mutation tests are independent.” | Earlier shared build targets ran another source tree's executable. A generated cleanup predicate read `groups` instead of `group_stops`; rejecting ordinary positives still passed several rejection tests. | Isolate build targets, prove the intended production edit and executable identity, and run positive controls alongside defect rejection. A low pass count or many rejected negatives alone is not a verifier quality metric. |
| “The required compiler is installed somewhere.” | Earlier fuzz attempts used the wrong Cargo path or discovered a missing C++ compiler only after substantial compilation. A separate fuzz lockfile was omitted from the freeze. | Resolve actual executable paths, toolchain and all lockfiles; run a small compile and locked metadata preflight before full compilation. Do not substitute G15's host compiler for the expected toolchain. |
| “The latest context is authoritative.” | The original dirty checkout and isolated release source differed; the hook read stale/truncated CURRENT text. The frozen tag's source still describes prepublication closure. | Resume from the verified active queue, exact source identities and terminal receipts. Detect checkout/revision mismatch. Preserve historical snapshots and use actual publication evidence for the later release state. |
| “The soak/outages passed because alpha shipped.” | The owner explicitly deferred them. Short smokes, earlier-candidate soaks and bounded pressure cells do not supply that exposure. | Represent deferred, failed, interrupted, unavailable and passed separately. Keep qualification absent until its own admitted workload completes. Never convert a scope decision into a result. |
| “Better prompts, stress or reviewers establish correctness.” | The two-arm prompt screen was inconclusive; one arm had no eligible implementation and the other produced a schema error. Stress reports prompted approach review but establish no causal accuracy or speed benefit. | Keep calm coordination, explicit contracts, independent positive/negative checks and executable acceptance. Evaluate prompt/model changes prospectively if needed; no model-consensus gate. |
| “We cleaned everything.” | Shutdown, evidence retention, owned scratch removal, unrelated user work and live services were different obligations on two hosts. | Verify ownership and process identities, preserve failure bytes before removal and compare original live service identities. A stopped launcher alone is insufficient. Final cleanup deliberately retained counted immutable inputs and private history. |

## What was necessary and what should change next time

Exact-byte provenance, independent delivery/query checks, native installation,
fresh-owner recovery, critical security refusals, real resource boundaries and
download verification earned their place. They protected against plausible but
wrong completion claims. Real product blockers justified successor candidates
and affected reruns.

The initial scope also combined an alpha release with broader deployment
qualification. The full cross-family/outage/soak campaigns can be valuable for
that later question; the owner decided they were not prerequisites for this
bounded alpha. The correction was an explicit prospective policy decision,
with deferrals disclosed, rather than lowering thresholds after a failure.

The avoidable pattern was a long acceptance run discovering the next small
execution prerequisite. Native capture, routing, browser/session readiness,
memory observations and filename staging each had cheaper discriminating
checks. Source tests alone were insufficient: one real, disposable path through
the installed packages was often the decisive prerequisite. Better preflight
should exercise these boundaries before another full owner direction or CI
family, while retaining full acceptance after a relevant change.

For the next release, the proposed improvements are:

1. Freeze the alpha decision boundary and one admitted candidate early. Keep
   deployment qualification and new research in separate queues; replace the
   candidate only for a demonstrated blocker.
2. Make one compact resume record authoritative: active checkout, candidate
   hashes, applicable policy/guide/helper identities, remaining gates, active
   jobs and the next permitted action. Reject stale-context mismatch.
3. Run a cost-ordered preflight: locks/toolchains/paths, actual cgroup, transfer
   and TLS identity, one installed-package lifecycle/browser/session interaction,
   original command/receipt join and owned cleanup. Then run the full cell.
4. Classify each failure as product, harness, verifier, environment, evidence or
   publication. Preserve it, demonstrate the mechanism where possible, and rerun
   only the affected acceptance after the appropriate separate change.
5. Generate status from terminal evidence. Report gates and workload exposure
   separately from prerequisite activity. After repeated stalls, change the
   diagnostic approach before scheduling another expensive retry.
6. Keep publication a small transaction: reviewed immutable bundle, owner
   decision, tag/draft identity, exact asset set, public state, unauthenticated
   downloaded hashes and final owned cleanup. Test hosting filename behavior
   before making checksum instructions public.

These are follow-up engineering proposals, not new release gates or claims that
all the automation exists. The release itself is already complete.

## Effort accounting and limits

The completed final goal reports **12,163 active seconds (3 h 22 m 43 s)** and
**1,188,028 tokens used** in its own accounting domain. These figures are not
the total cost of developing FabricO11y or of the entire release effort.
Owner-wait gaps and earlier goals must not be silently included as active work.
The [earlier execution review](Agent-execution-review#recorded-inference-usage)
contains a separate October 4–11 cumulative usage observation, dominated by
cached input. The two records cannot be added into a trustworthy project total.
No project-wide person-hour, dollar, hallucination-rate or measured G15 speedup
estimate is established by this retrospective.

The private evidence index snapshots the completed queue, final goal counters,
named terminal receipts, successor build manifests, policy proposals, retained
stress signals and the release-execution file inventory. Raw guest state,
journals, Spools, credentials, browser profiles, command logs and archives remain
in controlled DATA storage. Public summaries do not recursively expose them.
This is an evidence-backed workstream account; it is not a transcript of every
conversation or an invented timesheet.

The tested product environments remain Debian 13 and Fedora 44 with the exact
images/package versions in the ledger. Blade, G15 Fedora 45 and hosted CI are
separate execution environments. The release retains one owner and unrestricted
telemetry visibility for readers until expiry/revocation. Physical/mobile
passkeys and physical power loss remain untested.

## Evidence identities for the final result

The following original private receipts support the published result; their
SHA256 values are retained in the private retrospective index. The released
evidence/provenance bundle retains the earlier frozen acceptance snapshot;
postpublication receipts do not retroactively become part of that bundle:

- `release-completion-audit-01.json`: exit 0, objective complete, no remaining
  required work or release blocker, all eight public hashes matching.
- `public-download-verification-01.json`: eight unauthenticated downloads,
  explicit Debian filename mapping, checksum command 0 and download scratch
  removed.
- `publish-reviewed-bundle-step-01.json`: original failed publication exit 1,
  retained separately from successful continuation step 02, exit 0.
- `hosted-tag-fast-ci-01/verdict-01.json`: native grading 0 for the published
  tag's actual target; GitHub run
  [40152920775](https://github.com/kmosoti/FabricO11y/actions/runs/40152920775).
- `owner-split-host-preflight-46.json`: postpublication original live-service
  identities preserved and G15 owned scratch empty.
- `release-source-worktrees-archive-05.json`: final owned source scratch
  archival/removal, preserving the original dirty user checkout.

The strongest safeguard is the conjunction of exact identities, executable
checks, independent oracles, preserved counterexamples and honest scope. Prose
explains that evidence; it does not replace it.

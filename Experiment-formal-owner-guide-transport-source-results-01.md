# Owner guide extraction and command transport source controls

This is finite harness evidence, not #46 native owner-walkthrough acceptance.

The `milestone/owner-walkthrough` worktree preserves the exact bytes and source
spans of the two operator guides. It rejects changed admitted guide bytes,
ambiguous section anchors, unterminated fences and archive overwrite. The SSH
transport records the fresh-shell boundary explicitly, passes pasted secrets
only through stdin, retains raw output in mode0600 files, and refuses further
phases after a command failure. Actual guest boot/package/semantic joins and the
complete walkthrough driver remain incomplete.

| Clean source | Actual command (inside resource launcher) | Result |
| --- | --- | --- |
| `3139fad2d1b033c1cd9c1d331c3329d4af43ba40` | `env PYTHONPATH=tools/qualification python3 -B -m unittest -v test_owner_guide` | 8 tests, exit0 |
| `0bb47787be628d8f89fe986e831adce7f0d7cd2d` | `env PYTHONPATH=tools/qualification python3 -B -m unittest -v test_owner_guide test_owner_commands` | 13 tests, exit0 |

Both commands were launched with `FABRIC_STORAGE_ROOT=/run/media/kmosoti/data/FabricO11y`
and `python3 tools/resource_group.py --` from the data-drive worktree. Both outer
commands exited0, confirmed service stop and removed their owned temporary
scratch. The default16GiB high/20GiB maximum and no-swap limits were enforced.
The respective memory peaks were18.2MiB and24.9MiB. No VM or product service ran.
The literal transport failure control really exited7 and verified its captured
stderr and refusal to continue; this is not a native guest fault result.

Evidence directories:

- `results/owner-guide-source-01`: `run.log`, `resource.json`; resource SHA256 `a19f7693fe103d355f826b1b6145618a300ec2c998ef9b43cea37da70e2b6081`.
- `results/owner-guide-source-02`: `run.log`, `resource.json`; resource SHA256 `2158cd66147f51c45d65d59f568b58757acc068db7331d8046feb4a33e142ea2`.

These generated source controls supplement the registered protocol; they are not
independent delivery/query oracles. No product package was changed, and neither
an extracted command nor an exit0 establishes the required native semantic
observations. Documentation/integration checks and the genuine walkthrough
remain pending. The replacement candidate required by the newly failing rustls
dependency gate must be frozen before package acceptance resumes.

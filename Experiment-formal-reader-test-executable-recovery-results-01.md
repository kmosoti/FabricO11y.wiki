# Test-executable recovery results

All three literal commands from [the pinned plan](https://github.com/kmosoti/FabricO11y/wiki/Experiment-formal-reader-test-executable-recovery-plan/5d839de) ran separately through the default resource launcher. Control, dry and execute each exited 0 and have stop_confirmed=true. Control observed five specific refusals, including actual lock contention; dry removed zero bytes.

Execute confirmed removal of all 65 selected expected inodes, totaling 6,546,273,144 logical bytes; zero failed, skipped, unprocessed or unverified removals. Source, packages, libraries, directories, incremental members, locks and all prior receipts/failure evidence remain outside this removal selection.

| Observation | Before execute | After stopped execute |
| --- | ---: | ---: |
| Full logical DATA census | 95726940522 | 89180770008 |
| statvfs available bytes | 395217375232 | 401753972736 |
| statvfs free bytes | 400233979904 | 406770577408 |

Observed logical decrease was 6,546,170,514 bytes after reports/archive growth; available disk increased 6,536,597,504 bytes. This is observed capacity, not a projection. No project unit remains running; MemAvailable snapshot 22623117312 bytes. No system cache flushing or owner application termination occurred.

The actual #41 incremental-cache goal at this census is 4918188248 bytes, below the unchanged 5,368,709,120-byte cap; eligibility is still unknown until the separate controlled inventory. No VM workload is admitted by this record.

control: outer SHA256 `de8deff6597990936ecec45447e6c3afb5a7ab375d192245032984ad767539f2`; inner SHA256 `af9548283e97805d9e028253cbfc3d546b4fffbcadb395fd45120c70f118f5a5`; log SHA256 `96a2c9983b5a3fe2b8c1d73ec9ffc6616fb902860d92685050156638bb826701`; resource SHA256 `c5c3593aa39ab274812b81e88505c787474db96463d7c3cee1a404ee9d9ac3dc`.

dry: outer SHA256 `b78f2556c098a5a325e5ce79888f3076383f8e583ff4aeb1d3bd89ba2d192c3f`; inner SHA256 `b01e6170ce21ef024465c702753efdfa44f8507d6b453c0c70baf28cb2e665ee`; log SHA256 `86347ace2563a55e454b2c6c9d12338ae3164c22c653e58c525c8d32f8678890`; resource SHA256 `22dc89e1bc624c6474125bff706ba8c1ebaa38976ff71462f64f4faf6f868617`.

execute: outer SHA256 `30bc13ced8ba717463e3418fe9b641f4641e03d1f96191a27c38bf5fa59ab050`; inner SHA256 `b3e9822b4fa1118779c51ce3507da51d2c52eeeb7d4260c9e766aeeb4c09161e`; log SHA256 `3cbea2b9ba3f8fa6e83aab7671b60c3de12bee1dfddd2de2e75bdf4b4131022c`; resource SHA256 `3a500a2cb235f3a3dbfc8fa88bf4f489de222318592f70bdd3b132573bb43a9b`.

Raw structured local record `/run/media/kmosoti/data/FabricO11y/results/service-opening-candidate/reader-test-executable-recovery-results-01.json` SHA256 `1bd270a80ce43409128f19597ce47e33a4b9da625cb24d816a86f0e102b53579`. Advisory coordination and inaccessible protected consumers remain limits; independent disk free-space observations support actual released capacity. Pip C044 records a separate scoped pinned-Cargo lock observation, not root release evidence.

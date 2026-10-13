# Same-code native upgrade fixtures, run 01

Actual constructor at clean harness `902b1ecbc0d4baaa554659b8c4083d7db0e03554`, frozen package source `8fb6f413179b094288316e25845c137440ba23fa`, admitted by C-073. This produces lower native metadata fixtures from the same implementation. It does not establish historical migration or complete VM/browser/owner acceptance.

Exit0/stopped; fixture receipt `built`, all three native builder commands exit0. Debian older comparison exit0/empty output; RPM vercmp exit0/output -1. Both regular payload inventories equal their respective canonical native inputs (626 Debian files, 627 RPM files including unchanged provenance). All Debian tar headers match, control/scripts change only Version; 8 RPM raw script/interpreter records and 23 stable file/dependency metadata records match. Source/input/tool hashes remain unchanged.

| Fixture | Native version | Bytes | SHA256 |
| --- | --- | ---: | --- |
| Debian | 0.1.0~alpha.0 | 7,398,312 | `640d412f8a2dc9020b96ac9425c35906b592192bf3e20e15ff5ce9d66bd0b7b3` |
| RPM | 0.1.0-0.alpha.0 | 8,020,537 | `c30b3835c764dbfe81ffd8bb59f4a5380ab579d0282c3ea717ccf06dc47dbf58` |

The embedded RPM candidate provenance remains `97fb6cee881033db7e4bacb15e43358d330126eaa9731ba3e685e8d24778eeb4`. Canonical DEB A/RPM A receipts remain `b10a4e4c2d83d8dbed7c1d6e74673fd377a83123fc1bce31fffc97e034beb9af` / `eadbbd217804efdeae217fe04d4800c9482cc23650942860df4d756e45ac8434`.

Resource peak480,866,304 bytes, no OOM/swap; successful constructor staging and launcher temporary both absent after cleanup. Native output packages/logs/receipts remain for prospective guest lifecycle tests. Post-run complete DATA census32,269,189,718 bytes, filesystem available454,328,090,624 bytes, MemAvailable22,140,895,232 bytes, running project units zero. This preserves the roughly53GB shared-cache recovery without rebuilding Rust.

[Raw run log](https://github.com/kmosoti/FabricO11y/wiki/Experiment-formal-owner-fixture-native-raw-log-01) is separate to keep this result navigable. The full raw receipt below includes all payload/tar/native identities.

## Constructor fixture receipt

Path `/run/media/kmosoti/data/FabricO11y/results/owner-fixture-constructor-01/fixture-receipt.json`, SHA256 `9e25b0371914c595ff7b2d522714a41f77d0b6f81db043eea29160234dc9a039`, 978591 bytes.

```json
{
  "state": "built",
  "exit": 0,
  "role": "same implementation, lower native metadata only; not historical migration",
  "source": {
    "allowlisted_worktree_status": "",
    "deleted_allowlisted_paths": [],
    "manifest_sha256": "534b601f904ce80f50cc545be8b8b40f47f8940975fd4cbf2e2e8c8cb54f2cff",
    "original_branch": "",
    "original_head": "8fb6f413179b094288316e25845c137440ba23fa",
    "source_bundle_file": "frozen-source.bundle",
    "source_bundle_sha256": "fc83ed1435b6ef8afadade2b7978c433d47d6cbdb9ad4a95c9ff57b25a07f1d0",
    "source_bytes": 4515185,
    "source_commit": "73ff77867d10ef521ca985b094e1d177f7786b77",
    "source_date_epoch": 1791841113,
    "source_diff_file": "source-diff.patch",
    "source_diff_sha256": "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855",
    "source_files": {
      ".cargo/config.toml": {
        "bytes": 118,
        "sha256": "58b2c3cd92c2c211cf90f36af3c5fca8ede4df3cddb60cd66b59aa30505f908d"
      },
      "Cargo.lock": {
        "bytes": 87403,
        "sha256": "b8c9010b1a694b809ac35c4b3eaf1e6882eda83278db0ae0906797f8126f2a8c"
      },
      "Cargo.toml": {
        "bytes": 1674,
        "sha256": "15de00efe915bc46b29ed0fe9c114f9bd17816416bcdff39eebdd5e600eb72a2"
      },
      "LICENSE": {
        "bytes": 11358,
        "sha256": "cfc7749b96f63bd31c3c42b5c471bf756814053e847c10f3eb003417bc523d30"
      },
      "NOTICE": {
        "bytes": 99,
        "sha256": "87ca51615695458238812b8f83d40e3e32708af779da3a075c6bce28686dbd06"
      },
      "crates/fabric-adapter-linux/Cargo.toml": {
        "bytes": 369,
        "sha256": "8316c30547f28485bacc6bd009fdccfac1fd235930e6a3ba163a4e36ea640fdd"
      },
      "crates/fabric-adapter-linux/src/btrfs_identity.rs": {
        "bytes": 2785,
        "sha256": "19c3bf884076762ea3e67e9aef42b2ebbb801100eda41f52196ec253a06b2c99"
      },
      "crates/fabric-adapter-linux/src/host.rs": {
        "bytes": 8820,
        "sha256": "d1b1cb1cf4f9571086a44f79324d057a764233e555ee73c91a5020eb6e04e354"
      },
      "crates/fabric-adapter-linux/src/lib.rs": {
        "bytes": 334,
        "sha256": "604b35197bfccd47e1739c80123b7b89af42cf60ea17a37c38aa831e43ce0d1d"
      },
      "crates/fabric-adapter-linux/src/log_source.rs": {
        "bytes": 14244,
        "sha256": "a32829d3d092df93b794e09472bcc6ba1be7f5af53cfa041246129218ea8cc01"
      },
      "crates/fabric-adapter-linux/src/log_source/secure_open.rs": {
        "bytes": 18451,
        "sha256": "7cb2acbb247aebca5727505b7db0fbb65061897f19d48a3928aa43749595a1cb"
      },
      "crates/fabric-adapter-linux/src/operational_log.rs": {
        "bytes": 14772,
        "sha256": "42419f6b6681869448d71d9b4a26741a3170dc43f2baa87c081362f310b6422c"
      },
      "crates/fabric-app/Cargo.toml": {
        "bytes": 295,
        "sha256": "a61cf2155614659a5cf935a09311a2c76da826ebe18bcc6496cead0a6e8126a7"
      },
      "crates/fabric-app/src/delivery.rs": {
        "bytes": 3111,
        "sha256": "663968dd9fa089cc1dc432f3eaa39658daa6f1856a3b6d3e7fc4e8b722a1757b"
      },
      "crates/fabric-app/src/lib.rs": {
        "bytes": 242,
        "sha256": "ed766cbbc07dda4def143a03cfa743f95c7607dda99dfbbe1f5d0d9326d8380d"
      },
      "crates/fabric-app/src/retention.rs": {
        "bytes": 970,
        "sha256": "6a85a4ffde10e05fb313c7f16c38298cfbf687bf33b6f7d72e5701d2c7b46c59"
      },
      "crates/fabric-app/tests/delivery.rs": {
        "bytes": 12697,
        "sha256": "d5d1902ba18166b0da8d1c563b47c79c7226d38b60aea733c03ef4a972e09caa"
      },
      "crates/fabric-app/tests/retention.rs": {
        "bytes": 2160,
        "sha256": "edf77ea59946392cea34f29046989eb59fc8e304e84d970cff2a13f77b0fbb86"
      },
      "crates/fabric-core/Cargo.toml": {
        "bytes": 506,
        "sha256": "013ca5bd76656d746bb9fb13c969c048ccbb70a6f6200b3dea6476c42009d016"
      },
      "crates/fabric-core/src/collection.rs": {
        "bytes": 5185,
        "sha256": "18131c76b724bb655d921df0d0f07739379ea801de98d0918baf191971c0bd90"
      },
      "crates/fabric-core/src/control.rs": {
        "bytes": 6066,
        "sha256": "cce5f410784419f77c48a96c3a783d624e3b47703f2f5b8f1349e5bc07687515"
      },
      "crates/fabric-core/src/delivery.rs": {
        "bytes": 28118,
        "sha256": "3867ba91711d29228f877a3c519350703af7d0dd0e0371740ff18688e6f269d0"
      },
      "crates/fabric-core/src/lib.rs": {
        "bytes": 1109,
        "sha256": "878d1058fb42f053f219142474f1ede3af5aa37b6d2ce7c0d11c3b3459ad0a6f"
      },
      "crates/fabric-core/src/proofs.rs": {
        "bytes": 9952,
        "sha256": "35224a58e7bda6fe2958d923236d1dc78f218cc6867978852242dab39c8c35d1"
      },
      "crates/fabric-core/src/query.rs": {
        "bytes": 12471,
        "sha256": "1e356ac54df4fe0b145ebc4e68254b0780a6a6d4541f7304acef749d08a3cf73"
      },
      "crates/fabric-core/src/query/spec.rs": {
        "bytes": 15740,
        "sha256": "124cdd1baf39ca7579334a8b3aedc51bd57eb524ade3b58621a532f71729199e"
      },
      "crates/fabric-core/src/retention.rs": {
        "bytes": 5135,
        "sha256": "81d8920cb32cd6bd9258fc2238ac49fc28df07e7d3f76459e603d5e2a6faf241"
      },
      "crates/fabric-core/src/strand.rs": {
        "bytes": 2991,
        "sha256": "4cbaecfe3378a2b74d4ce18b10123a94d73cf264dd986c6e89b23100d466b96d"
      },
      "crates/fabric-core/tests/legacy_kernels.rs": {
        "bytes": 12478,
        "sha256": "00d81b0b003ada6a9410b2bf5d9f83507e0aaef5d211fe9d343cb9eed08bf4f1"
      },
      "crates/fabric-core/tests/mutation_regressions.rs": {
        "bytes": 3281,
        "sha256": "ecf4c7343a38284228d4caee9dbce6ab180d04a117773c000bb45014677d72b8"
      },
      "crates/fabric-core/tests/query_mutation_regressions.rs": {
        "bytes": 7689,
        "sha256": "69e50a14accec7ac5e904191efcb32a9090f25a5567861be655f433523817636"
      },
      "crates/fabric-frame/Cargo.toml": {
        "bytes": 398,
        "sha256": "8b2d0bbe290c70940a9b6a7e38bea989dbc2a22b606584bbe317529a9b994130"
      },
      "crates/fabric-frame/src/envelope.rs": {
        "bytes": 5139,
        "sha256": "c3eefda93bdcbd5380234a7c8ea67383e0343b45243700c9dd87f41420d05cd8"
      },
      "crates/fabric-frame/src/frame.rs": {
        "bytes": 30595,
        "sha256": "ddeff38d27982f988e35eb48b26ebaa0e857c82e9d49a68e9d0950bd45071e99"
      },
      "crates/fabric-frame/src/lib.rs": {
        "bytes": 335,
        "sha256": "302ce0b92c011e94bd5188bd178949c62c41fc99c2b096cb887235d9207acfa8"
      },
      "crates/fabric-frame/tests/envelope.rs": {
        "bytes": 2947,
        "sha256": "224f4f609aefd81ebbca6cc20f2f14c5786e70e47c5edfa801e3ec374d647c45"
      },
      "crates/fabric-fuzz-targets/Cargo.toml": {
        "bytes": 452,
        "sha256": "48995e16a9c75945ee752836f5751135ed854d2ff31a5247cf59af8e4e23039f"
      },
      "crates/fabric-fuzz-targets/src/lib.rs": {
        "bytes": 3914,
        "sha256": "d4c05157ce711d79138b687bc59cffa7704be5dcd1629827ccf9a606fd3d2520"
      },
      "crates/fabric-fuzz-targets/tests/corpus.rs": {
        "bytes": 1135,
        "sha256": "c4e2851e666c9b327ccab502a6c953cc64258c663f64f8c3fd9ea7292c4c5246"
      },
      "crates/fabric-fuzz-targets/tests/seeds.rs": {
        "bytes": 2871,
        "sha256": "79413e33a18e1aa918702194512e108ed54c48749164179267addcf0414b7d31"
      },
      "crates/fabric-observation/Cargo.toml": {
        "bytes": 602,
        "sha256": "e51aa534f6dc72237b33bbfa0301f4dbbb8987b34250d44c7d61f4c52918dd3e"
      },
      "crates/fabric-observation/src/bits.rs": {
        "bytes": 2724,
        "sha256": "fd7aeaf2316be69840bb4bc34e4ba1a7a99cd563627111bc5a6dc214b4276617"
      },
      "crates/fabric-observation/src/block.rs": {
        "bytes": 16709,
        "sha256": "4f9bd44eb784892df558212c2a1f9426d5abe9d28b5f94c10dc86482dec6f65a"
      },
      "crates/fabric-observation/src/bytes.rs": {
        "bytes": 4636,
        "sha256": "255725e64b0bf111a2d81c35fcd114ac1c0951701496d5ceda2611b79ef7dc77"
      },
      "crates/fabric-observation/src/cells.rs": {
        "bytes": 9358,
        "sha256": "bfa0f19a958b95d5a5e1d6fcbe4f0dd5e1db6940008e70d37feb740d74fb28f5"
      },
      "crates/fabric-observation/src/crc32.rs": {
        "bytes": 4479,
        "sha256": "629253fa07e9487e751130d102df6469c7ef84b2863dbb498db770ca16bce38d"
      },
      "crates/fabric-observation/src/delta.rs": {
        "bytes": 3703,
        "sha256": "7bcb13256572c80ada39991cab4ff5953ec3f20a9a86c2b8f4653e654957b2d7"
      },
      "crates/fabric-observation/src/dictionary.rs": {
        "bytes": 7362,
        "sha256": "92d920f565d8189add8a70abc84299c842c30a39718e957e52aed56c1f0904ca"
      },
      "crates/fabric-observation/src/lib.rs": {
        "bytes": 2817,
        "sha256": "132e5439673274e225540c73ba44571fe2d3cbe710b4b8378469e7657d9fccee"
      },
      "crates/fabric-observation/src/proofs.rs": {
        "bytes": 1817,
        "sha256": "4fe012ae37d3c8f934186d5bdba543fb01d45bce91a97e24cc4d04e99885ab19"
      },
      "crates/fabric-observation/src/record.rs": {
        "bytes": 5797,
        "sha256": "4214f04e61aef2b2ee7b8b8bc0d4c0ca707be868b317d210ff5c9cf758d93e22"
      },
      "crates/fabric-observation/src/tests.rs": {
        "bytes": 9463,
        "sha256": "d0a208eefbdcf07ac74258d2e891de756d5f30c72b829bf14feea4b1b47ae166"
      },
      "crates/fabric-observation/src/varint.rs": {
        "bytes": 6109,
        "sha256": "efa564e9322311d62e3ef0121dd5b54354802635901582f878620495580261bc"
      },
      "crates/fabric-observation/src/zigzag.rs": {
        "bytes": 1367,
        "sha256": "a8daae734db98bafb088ce5fa2395fb6794e8b17a56f202ffbe950ae8ed5971e"
      },
      "crates/fabric-ports/Cargo.toml": {
        "bytes": 240,
        "sha256": "4eca1564515f97c0a5256aff5b576343b2789cf62b56066952395d3a79b285df"
      },
      "crates/fabric-ports/src/lib.rs": {
        "bytes": 2127,
        "sha256": "f735efbddd46f0c1a948ea4568ad6d819916bc1879edd9fd1160737e24f52f5c"
      },
      "crates/fabric-properties/Cargo.toml": {
        "bytes": 381,
        "sha256": "7bbdd29500622350ca68eb36ae3283fd114104ca6b02e6b6dc9550ae95b4865f"
      },
      "crates/fabric-properties/src/lib.rs": {
        "bytes": 513,
        "sha256": "851bb64a0e287c7be4e047a88ef88d115e861b1a5cb78a5ba1d5db305628b1f2"
      },
      "crates/fabric-properties/tests/delivery.rs": {
        "bytes": 8056,
        "sha256": "755030edb32b9b402636ba969a4e57e7dfd3f9b59d53b3ebf5bf7a280505e30e"
      },
      "crates/fabric-properties/tests/kernels.rs": {
        "bytes": 9287,
        "sha256": "cc57fc443b430d9630c9ddce58e80708e979c95ec757038ff9be7dbf2e55a081"
      },
      "crates/fabric-properties/tests/observation.rs": {
        "bytes": 6829,
        "sha256": "7d6d7a5bcd3e945f13bb5f7f03617095543eb3124f2b849c8ff096c0d4a8a6de"
      },
      "crates/fabric-properties/tests/observation_levels.rs": {
        "bytes": 5921,
        "sha256": "6d96cc54d0c0f0fd2ec14366289f3b1ffb103a3c6a19ae0cc11d2c4753959b55"
      },
      "crates/fabric-properties/tests/query_spec.rs": {
        "bytes": 9003,
        "sha256": "385b2d16dc76b1fcdfa11211f48c3deea17f7d3c9111eaceac95e9542bee65de"
      },
      "crates/fabric-server/Cargo.toml": {
        "bytes": 1675,
        "sha256": "388d5a475edfeaf979bf9d9e9159f01a8e38fac8c1184694ce9c4ea6da65f396"
      },
      "crates/fabric-server/examples/completion_builder.rs": {
        "bytes": 27890,
        "sha256": "12bdc61a7b35e0483e1000f9965db079b281dc6c6d7f60e72e73c0368a8d00b8"
      },
      "crates/fabric-server/examples/responsibility_probe.rs": {
        "bytes": 49481,
        "sha256": "d050cab6dde20bc92fe8864bb0176fcf484e637130495be3ec15a7aa28b2a394"
      },
      "crates/fabric-server/examples/server_dump.rs": {
        "bytes": 2367,
        "sha256": "9331993b3d456845efdd461f0e2f145be3521f0e4cbcc093a7561fe7382ef7b1"
      },
      "crates/fabric-server/examples/server_mode.rs": {
        "bytes": 1794,
        "sha256": "60105566b1e0d223539166cfcd96b4bc08c59e3f69865201db5684cc3d3fb859"
      },
      "crates/fabric-server/src/access.rs": {
        "bytes": 75826,
        "sha256": "ae658a45463e38f406d043df57ba1a34325e62e037ef5d3782bbd7dfbf8a0f3b"
      },
      "crates/fabric-server/src/catalog_lifetime_tests.rs": {
        "bytes": 9323,
        "sha256": "8ebc5a1ee2bc15b0739ec63d5b0d73446d37110dfb8e15e3f36989cad0226312"
      },
      "crates/fabric-server/src/companion.rs": {
        "bytes": 10550,
        "sha256": "4df31224749b52b7024f043a63b9aae4ad7e4c4b564c09fad21ecd8d41f53893"
      },
      "crates/fabric-server/src/config.rs": {
        "bytes": 11134,
        "sha256": "43d583fb7f8912a61b7606dd9b162e15a2a064e94cec6f3703f7c87a48d6a46a"
      },
      "crates/fabric-server/src/console.rs": {
        "bytes": 32635,
        "sha256": "845b9915b3c2074c2e6c8a03d84a0b0cf80af1bd95b34b1bf5b6c65cb7322b98"
      },
      "crates/fabric-server/src/console_tests.rs": {
        "bytes": 26003,
        "sha256": "3fc74d3e8cfb7e2f387309e03ab8068f92a3ef95c1e174dd2781eb742ba91a46"
      },
      "crates/fabric-server/src/control.rs": {
        "bytes": 17980,
        "sha256": "d2743b3bde73023676ccec4bda2cded86d1c5324dd9d8262d1c681fb66cf40b0"
      },
      "crates/fabric-server/src/coupled_catalog.rs": {
        "bytes": 8910,
        "sha256": "c058d6f90054496093b7e37963765be8c2b308a9e4964c4fcf9cdb71a53a3cd8"
      },
      "crates/fabric-server/src/coupled_catalog_lifetime_tests.rs": {
        "bytes": 5818,
        "sha256": "61b2c9f329999f2836375ef726be15421dc04cd93f7dc2697c83b0466b07ae66"
      },
      "crates/fabric-server/src/coupled_catalog_tests.rs": {
        "bytes": 5515,
        "sha256": "a2f35a4facf27bd6e9de87b2d8847ea16ff4632b991a74961c585cf23cd769dc"
      },
      "crates/fabric-server/src/http.rs": {
        "bytes": 12787,
        "sha256": "623336d3ce844772c6e0654b17df999c134450e09b19e404d69bbfd78c021c54"
      },
      "crates/fabric-server/src/http/admission_tests.rs": {
        "bytes": 4049,
        "sha256": "e24ad56b65df7fcc34903a08083b1b9fec939b51195108eb6b5b5606bc47e5d5"
      },
      "crates/fabric-server/src/lib.rs": {
        "bytes": 5738,
        "sha256": "d59b2aaf0eaa15465f71e73fe538ee44dd763af1e2c1a8d9c300624d52813ac5"
      },
      "crates/fabric-server/src/lifecycle_workers.rs": {
        "bytes": 6305,
        "sha256": "058388d429bc8720af452616ed4ab6164f566dce3f4fd80b8b67d1a28b61d311"
      },
      "crates/fabric-server/src/main.rs": {
        "bytes": 19486,
        "sha256": "a7fa469fea1ef954d6a550e03b6109dd571e4aa13ff66439a206660a36a09180"
      },
      "crates/fabric-server/src/peer_admission.rs": {
        "bytes": 16644,
        "sha256": "60eaa53764946d99f1534cbfcf3aa732407a43c5e6e3055608d08fd6c2d431c5"
      },
      "crates/fabric-server/src/query.rs": {
        "bytes": 61825,
        "sha256": "8d678458c28c8227540069f55a8298cf22cfe1c4bf2d2b7f94bd5a62bc64b2f4"
      },
      "crates/fabric-server/src/query/selection.rs": {
        "bytes": 16460,
        "sha256": "f9534fd07a2ca0f7a0d6ca3fccc8e5a91ce6220635513c217403ff06d8fc09fd"
      },
      "crates/fabric-server/src/query/snapshot_evidence_tests.rs": {
        "bytes": 1812,
        "sha256": "57cbfdbbd23ef07ca8fde9b92884401bd40a0c29b7f1034f3411de7362789360"
      },
      "crates/fabric-server/src/query_discovery_race_test.rs": {
        "bytes": 18482,
        "sha256": "7d41cc56f0078170bae992b85ee9f06b9669e9fecfdc1686c4ba12a0b42146a4"
      },
      "crates/fabric-server/src/read_catalog.rs": {
        "bytes": 15064,
        "sha256": "5e76b2aba0f01943ed6b3effca0d0dc24cc89006afa632b9d5d2d2fcde5775ba"
      },
      "crates/fabric-server/src/read_catalog/evidence.rs": {
        "bytes": 7204,
        "sha256": "25c9402659cc111d6820d01fd40827c0451933c78a77d4833010029353b5954a"
      },
      "crates/fabric-server/src/read_catalog/evidence/tests.rs": {
        "bytes": 8912,
        "sha256": "b50e62643d390f9b234d9be99ecfcd7db0f8626af4fe1c373921d69fa4968327"
      },
      "crates/fabric-server/src/read_catalog_race_test.rs": {
        "bytes": 22740,
        "sha256": "802b4f92b9a25a7d8e07a54ee88850742dce37504266b7089c75a386f2a6d1c1"
      },
      "crates/fabric-server/src/rows.rs": {
        "bytes": 14561,
        "sha256": "5ca498294db1afd20f09376561da3ab0e25e85ec476646e66626fc89cfdd1fa6"
      },
      "crates/fabric-server/src/rows_freshness_tests.rs": {
        "bytes": 8572,
        "sha256": "6300802fa135b30fdd1b9a308195183b45af640578705f91ffcb77bbda46b999"
      },
      "crates/fabric-server/src/rows_ownership_tests.rs": {
        "bytes": 25630,
        "sha256": "a519369b0a3f143b3391f82798df7e83bb0037baf0830183cc17382b0d84f59a"
      },
      "crates/fabric-server/src/sealer.rs": {
        "bytes": 23084,
        "sha256": "8be651260a1eb701aecd6e713dc9c56e91ed61519a9be30e0875a54ca8059c06"
      },
      "crates/fabric-server/src/segment.rs": {
        "bytes": 41182,
        "sha256": "95daecc3eeba99b04b4e709c68701288435bfca841b499ffbc57abc7d48ec54f"
      },
      "crates/fabric-server/src/segment/bounded.rs": {
        "bytes": 37532,
        "sha256": "e4da0bc2d78ff1a89faeba7d3fa3a94f12cb2f60dc2ec0175f1322b10116ea3f"
      },
      "crates/fabric-server/src/segment/bounded/chunk_groups_tests.rs": {
        "bytes": 7913,
        "sha256": "cca4254099d4ad2730b4fe60b2e8afa6c85e318452495d1239795fadd239ef7e"
      },
      "crates/fabric-server/src/segment/bounded/merge_properties.rs": {
        "bytes": 4958,
        "sha256": "882b5921e8ba3951c4f460005d36265354b128a8ae563ed209cc72f9186c8821"
      },
      "crates/fabric-server/src/segment/bounded/page_store.rs": {
        "bytes": 10716,
        "sha256": "ddcfd43fbd7390665f76be0bf0b501a5f8161ebec0aab732fc05ccd3f09a74a4"
      },
      "crates/fabric-server/src/segment/bounded/spill.rs": {
        "bytes": 9098,
        "sha256": "270197aac065733431631fed03a02ffeb6c949098a864fd32273083fee28ce6e"
      },
      "crates/fabric-server/src/store.rs": {
        "bytes": 26701,
        "sha256": "9551551b8827bdec08c0d1fb26e0f774f915703f80593f029c8b603a585683fa"
      },
      "crates/fabric-server/src/tail.rs": {
        "bytes": 31266,
        "sha256": "f340c5fa38683e2aaadc1b5669c9e728d225a553a514485ebfe495f0ee037b8a"
      },
      "crates/fabric-server/src/tail_identity_tests.rs": {
        "bytes": 10422,
        "sha256": "d75153deffdbd55d9366795edd84091d8ab2068ab0920dcccc1e0e50101f672a"
      },
      "crates/fabric-server/src/text_filter.rs": {
        "bytes": 10315,
        "sha256": "d2408e1b9c2e2a4df64ee6c51e1423402196444c33992cae6a6c635880705ed0"
      },
      "crates/fabric-server/tests/admission.rs": {
        "bytes": 11440,
        "sha256": "99d5b113f7f3e317b95684e099e28ac4c53e9bd0af2dd827e5c0ad4c950eacf5"
      },
      "crates/fabric-server/tests/cancellation.rs": {
        "bytes": 8324,
        "sha256": "cd65b3dc386c292ca5bf3b606ba0ed2400c9e4ff26b73967a6c4e54dc2d4d461"
      },
      "crates/fabric-server/tests/catalog_coverage.rs": {
        "bytes": 28255,
        "sha256": "a7f406372edc1bac99b3d043e826ec9305a385d34cae4735070c23495672b2f6"
      },
      "crates/fabric-server/tests/catalog_interleavings.rs": {
        "bytes": 20790,
        "sha256": "8ee27deac78e4876437006a496a4bfc5eca3362bf7f7314e9923da0cd1938a80"
      },
      "crates/fabric-server/tests/common/mod.rs": {
        "bytes": 453,
        "sha256": "e1d3d91ef17ac419d2dfd30d25860eaebc82acb3986e7dbeb82eaf54d70e25be"
      },
      "crates/fabric-server/tests/completion_storage.rs": {
        "bytes": 46695,
        "sha256": "8bd2e622dd5dda9ce9b48933f2c9f40c993b278bff806a0b7f1936506940221f"
      },
      "crates/fabric-server/tests/control.rs": {
        "bytes": 13540,
        "sha256": "952aec2e669b65bdbaa8054982c854d1ad088fe7e1816f8ec957ef4f87168c5a"
      },
      "crates/fabric-server/tests/control_persistence.rs": {
        "bytes": 4031,
        "sha256": "c4949481ba43ebb6880fe749ef1148f73b06d4dd7debdbee3bb6d5396d725a25"
      },
      "crates/fabric-server/tests/delivery.rs": {
        "bytes": 24568,
        "sha256": "7d1fa566113a786960d661ab31ae005629ae1f64ed2e2b7bf92d75bd5248e903"
      },
      "crates/fabric-server/tests/history.rs": {
        "bytes": 48947,
        "sha256": "ca8255547ab0ec14b6e3d7af790212b64a6024041f9f189ed4fd56d3cbb33389"
      },
      "crates/fabric-server/tests/key_first.rs": {
        "bytes": 5484,
        "sha256": "d1726367c4ce0c41fdd0ef6190ae20b078f335792a838a3ee5be4445376b3e95"
      },
      "crates/fabric-server/tests/native_lifecycle.rs": {
        "bytes": 29644,
        "sha256": "1c6d104f5e627afa6951c7d8ac2c924abf990cf4bb4abcbdfeed5fdaed95d429"
      },
      "crates/fabric-server/tests/query_snapshot_transition.rs": {
        "bytes": 11398,
        "sha256": "e3bfd6fafcae7af1bdbd02ccca52c68a710328af76d65c0529f1fd5b9491d46b"
      },
      "crates/fabric-server/tests/scoped_evidence.rs": {
        "bytes": 11952,
        "sha256": "9d8ae2728fa1a98d6da2d8dfb858c915870edcdc5f9ed50643956e5a4cd62d33"
      },
      "crates/fabric-server/tests/self_identity.rs": {
        "bytes": 9431,
        "sha256": "e49c1caabc81f26495e5550c7b27407a322a93c5773638e5803e2871d87b76c1"
      },
      "crates/fabric-server/tests/startup.rs": {
        "bytes": 8814,
        "sha256": "b280cc05807bdd7024180e4e019fc113aa0a63ff210cf12fbaaf5a31d182c46a"
      },
      "crates/fabric-sim/Cargo.toml": {
        "bytes": 752,
        "sha256": "374f8380928484482d98d056b044cd6dd3ff766abba6a253c5ae21f3ff954d62"
      },
      "crates/fabric-sim/src/lib.rs": {
        "bytes": 63,
        "sha256": "f5841fba6204fd323878a4c32c90361cbe7206eb7676ac50fb75a3347b3a948a"
      },
      "crates/fabric-sim/tests/delivery.rs": {
        "bytes": 10740,
        "sha256": "bfe0381c9109d7d5bd828071a909cccaa0737cc1a115e7bc77452d080dde2a17"
      },
      "crates/fabric-ui/Cargo.toml": {
        "bytes": 860,
        "sha256": "e4db8bb8d15995f1178cc419d2b50f4e313003201b146b0ea74715585fbfe2f1"
      },
      "crates/fabric-ui/README.md": {
        "bytes": 6773,
        "sha256": "b194d46c6445f3902330f1e67ad0d805b36492d9c7a33f5007827c1b3ff3c56a"
      },
      "crates/fabric-ui/bootstrap.js": {
        "bytes": 2977,
        "sha256": "0a1fdef47eaf62e60eb4633f41d996057276a5b58ca765004c189e7754e622dc"
      },
      "crates/fabric-ui/examples/model_probe.rs": {
        "bytes": 5499,
        "sha256": "87af8571efc0e493db4f03a70c008a49db45461d105bde2538a5e4baaddfe835"
      },
      "crates/fabric-ui/icon.svg": {
        "bytes": 555,
        "sha256": "755d6fb11d4b47df84b6c9e99b5e3cb9c3f51813e89bb9b749143d15e4fef31f"
      },
      "crates/fabric-ui/index.html": {
        "bytes": 947,
        "sha256": "a3109f8683b16a9ac911e2313f72317211034169982ec0e0602f308f49386e0e"
      },
      "crates/fabric-ui/manifest.webmanifest": {
        "bytes": 493,
        "sha256": "916b510de6b87a351cdc6f13961028c9079e9f140366def969fa820bd7ecd34d"
      },
      "crates/fabric-ui/src/app.rs": {
        "bytes": 24549,
        "sha256": "8ce830aac98213968663e68b5cba24e18e3b5024955acf1f72a76ad25bb5fd1d"
      },
      "crates/fabric-ui/src/lib.rs": {
        "bytes": 181,
        "sha256": "879ead0a00c9100bf693e581cf8ccb7aa5530086c0fe3730ee63abd632653662"
      },
      "crates/fabric-ui/src/live.rs": {
        "bytes": 76664,
        "sha256": "b219e6991fdc31813d028e448d848b15ce08805db5de89d441ea52f3296a2f44"
      },
      "crates/fabric-ui/src/main.rs": {
        "bytes": 272,
        "sha256": "4f90ff7673303f94f58939289b6e64f33a01a68fb835ec941a9dea6e6129501a"
      },
      "crates/fabric-ui/src/model.rs": {
        "bytes": 12855,
        "sha256": "988dadba7c58dc984f961131df6b007425093f637dc5c90e8d9fc956b41d0cd2"
      },
      "crates/fabric-ui/style.css": {
        "bytes": 20305,
        "sha256": "3b906a97f5866191aa73a1ee5d71fae207bf0a80bca5cc21e94bf80ce2fb2a16"
      },
      "crates/fabric-ui/tests/live.rs": {
        "bytes": 4537,
        "sha256": "78c43288e6e4b2a5722b13eacf9e387cb249bfa01d870f7dae45265933be251a"
      },
      "crates/fabric-ui/tests/model.rs": {
        "bytes": 16909,
        "sha256": "05509f91fa57108d0e8b93cc6601e7858e61ff8ec4b0e403def0678b15a0d23f"
      },
      "examples/native_dump.rs": {
        "bytes": 1819,
        "sha256": "7a12f7fab2d31328ceaf9ee9ca1ba6b0e81090fbaf470e3358de24e7e246abea"
      },
      "examples/spindle_sim.rs": {
        "bytes": 22837,
        "sha256": "2b2828fed73cfe654fadc6739e31c51b9004a42a5174f51be2cb08b161385264"
      },
      "examples/spool_dump.rs": {
        "bytes": 2509,
        "sha256": "cfb3ea29cef1b8731f2df94a9252b29d33b6928a64f73ba717d3b443e3f7a3c9"
      },
      "packaging/README.md": {
        "bytes": 6680,
        "sha256": "c42ef1769337e80860013e7ef144e46c4a1fc041d2d996dceb8dfdadf5fe877f"
      },
      "packaging/build-deb.sh": {
        "bytes": 2776,
        "sha256": "f9bdd7a263821afa77c5950096aac04cb8020708c787e785f1fc7c29ef289e27"
      },
      "packaging/build-rpm.sh": {
        "bytes": 6587,
        "sha256": "5c2967078e358976d4bd5951d7e32408b2dd52ef2c8e9d717f9ef05cbc1a27b1"
      },
      "packaging/build-stage.sh": {
        "bytes": 1652,
        "sha256": "d82a42c0cf1da2430e0dbeb1425ae1b814a6694c9e335ef22558aed716d7e56f"
      },
      "packaging/check-glibc.sh": {
        "bytes": 714,
        "sha256": "976abae71a41abb167fe92e68b55bc1566c0e3a4012e0ad00b9397e0bd35bdb7"
      },
      "packaging/debian/postinst": {
        "bytes": 383,
        "sha256": "1209e0bd1e3639a9671db970649f3b541fcc9b855f2a617e026edf1db362d7a2"
      },
      "packaging/debian/postrm": {
        "bytes": 296,
        "sha256": "4bde85526aaf874cfa996ad5b3347719fb6b5b62ee2aefeac263d702b8bbe34c"
      },
      "packaging/debian/preinst": {
        "bytes": 944,
        "sha256": "f861abe9b0bd40be67236c15c56b01840172438dfe3d73035038183b374dbf76"
      },
      "packaging/debian/prerm": {
        "bytes": 145,
        "sha256": "f5fdd114edcd31e58980a438d3070359efd89d47019cfc45d09eea0c2e26989f"
      },
      "packaging/etc/access.conf.example": {
        "bytes": 502,
        "sha256": "648fb80a3e69ff25e2b62f7c6af40a15d278ebb4f77358b8cdd70c84ff1077c5"
      },
      "packaging/etc/node.conf.example": {
        "bytes": 1480,
        "sha256": "4fe30d59582bd7027b19fd11a6ef64d54dda12c0f1a2d36c9dd579b6b6ec41a6"
      },
      "packaging/etc/server.conf.example": {
        "bytes": 1475,
        "sha256": "1216111f4dc0ba597aa65a895d8cecc46aba1572fc80c4acb17c56afca589434"
      },
      "packaging/licenses/any_spawner-0.3.0/LICENSE": {
        "bytes": 1070,
        "sha256": "76356e713a0d1ea0bde549f4236b01c750100ab31790019843faa5aec449310f"
      },
      "packaging/licenses/asn1-rs-impl-0.2.0/LICENSE-APACHE": {
        "bytes": 10847,
        "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
      },
      "packaging/licenses/asn1-rs-impl-0.2.0/LICENSE-MIT": {
        "bytes": 1060,
        "sha256": "a5c61b93b6ee1d104af9920cf020ff3c7efe818e31fe562c72261847a728f513"
      },
      "packaging/licenses/base64urlsafedata-0.5.5/LICENSE.md": {
        "bytes": 16727,
        "sha256": "32ee9dbf6196874fc9d406c54a888a6c4cbb9aa4a7f35b46befeaff43a78fe85"
      },
      "packaging/licenses/const_str_slice_concat-0.1.0/LICENSE": {
        "bytes": 1070,
        "sha256": "76356e713a0d1ea0bde549f4236b01c750100ab31790019843faa5aec449310f"
      },
      "packaging/licenses/convert_case_extras-0.2.0/STANDARD-TERMS-MIT": {
        "bytes": 1023,
        "sha256": "f9c4c77baa3828004ee54b8a4f2db2e88ed44a6237a493965bf551fac0fcb62d"
      },
      "packaging/licenses/drain_filter_polyfill-0.1.3/STANDARD-TERMS-Apache-2.0": {
        "bytes": 11358,
        "sha256": "cfc7749b96f63bd31c3c42b5c471bf756814053e847c10f3eb003417bc523d30"
      },
      "packaging/licenses/either_of-0.1.9/LICENSE": {
        "bytes": 1070,
        "sha256": "76356e713a0d1ea0bde549f4236b01c750100ab31790019843faa5aec449310f"
      },
      "packaging/licenses/erased-0.1.2/STANDARD-TERMS-MIT": {
        "bytes": 1023,
        "sha256": "f9c4c77baa3828004ee54b8a4f2db2e88ed44a6237a493965bf551fac0fcb62d"
      },
      "packaging/licenses/flatbuffers-25.12.19/LICENSE": {
        "bytes": 11358,
        "sha256": "cfc7749b96f63bd31c3c42b5c471bf756814053e847c10f3eb003417bc523d30"
      },
      "packaging/licenses/gloo-net-0.6.0/LICENSE-APACHE": {
        "bytes": 10847,
        "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
      },
      "packaging/licenses/gloo-net-0.6.0/LICENSE-MIT": {
        "bytes": 1078,
        "sha256": "5a6f5443ea473f130adbdcf84254761d1292bc79759b5253915d4b5e7afbef66"
      },
      "packaging/licenses/gloo-utils-0.2.0/LICENSE-APACHE": {
        "bytes": 10847,
        "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
      },
      "packaging/licenses/gloo-utils-0.2.0/LICENSE-MIT": {
        "bytes": 1078,
        "sha256": "5a6f5443ea473f130adbdcf84254761d1292bc79759b5253915d4b5e7afbef66"
      },
      "packaging/licenses/hydration_context-0.3.2/LICENSE.leptos-repository": {
        "bytes": 1070,
        "sha256": "76356e713a0d1ea0bde549f4236b01c750100ab31790019843faa5aec449310f"
      },
      "packaging/licenses/leptos-0.8.22/LICENSE.leptos-repository": {
        "bytes": 1070,
        "sha256": "76356e713a0d1ea0bde549f4236b01c750100ab31790019843faa5aec449310f"
      },
      "packaging/licenses/leptos_config-0.8.10/LICENSE": {
        "bytes": 1070,
        "sha256": "76356e713a0d1ea0bde549f4236b01c750100ab31790019843faa5aec449310f"
      },
      "packaging/licenses/leptos_dom-0.8.8/LICENSE": {
        "bytes": 1070,
        "sha256": "76356e713a0d1ea0bde549f4236b01c750100ab31790019843faa5aec449310f"
      },
      "packaging/licenses/leptos_hot_reload-0.8.7/LICENSE.leptos-repository": {
        "bytes": 1070,
        "sha256": "76356e713a0d1ea0bde549f4236b01c750100ab31790019843faa5aec449310f"
      },
      "packaging/licenses/leptos_macro-0.8.19/LICENSE.leptos-repository": {
        "bytes": 1070,
        "sha256": "76356e713a0d1ea0bde549f4236b01c750100ab31790019843faa5aec449310f"
      },
      "packaging/licenses/leptos_server-0.8.8/LICENSE": {
        "bytes": 1070,
        "sha256": "76356e713a0d1ea0bde549f4236b01c750100ab31790019843faa5aec449310f"
      },
      "packaging/licenses/next_tuple-0.1.0/LICENSE": {
        "bytes": 1070,
        "sha256": "76356e713a0d1ea0bde549f4236b01c750100ab31790019843faa5aec449310f"
      },
      "packaging/licenses/oco_ref-0.2.1/LICENSE": {
        "bytes": 1070,
        "sha256": "76356e713a0d1ea0bde549f4236b01c750100ab31790019843faa5aec449310f"
      },
      "packaging/licenses/opentelemetry-0.33.0/LICENSE": {
        "bytes": 11357,
        "sha256": "c71d239df91726fc519c6eb72d318ec65820627232b2f796219e87dcf35d0ab4"
      },
      "packaging/licenses/opentelemetry-proto-0.33.0/LICENSE": {
        "bytes": 11357,
        "sha256": "c71d239df91726fc519c6eb72d318ec65820627232b2f796219e87dcf35d0ab4"
      },
      "packaging/licenses/opentelemetry_sdk-0.33.0/LICENSE": {
        "bytes": 11357,
        "sha256": "c71d239df91726fc519c6eb72d318ec65820627232b2f796219e87dcf35d0ab4"
      },
      "packaging/licenses/or_poisoned-0.1.0/LICENSE": {
        "bytes": 1070,
        "sha256": "76356e713a0d1ea0bde549f4236b01c750100ab31790019843faa5aec449310f"
      },
      "packaging/licenses/reactive_graph-0.2.15/LICENSE": {
        "bytes": 1070,
        "sha256": "76356e713a0d1ea0bde549f4236b01c750100ab31790019843faa5aec449310f"
      },
      "packaging/licenses/reactive_stores-0.4.4/LICENSE": {
        "bytes": 1070,
        "sha256": "76356e713a0d1ea0bde549f4236b01c750100ab31790019843faa5aec449310f"
      },
      "packaging/licenses/reactive_stores_macro-0.4.4/LICENSE": {
        "bytes": 1070,
        "sha256": "76356e713a0d1ea0bde549f4236b01c750100ab31790019843faa5aec449310f"
      },
      "packaging/licenses/rstml-0.13.1/LICENSE": {
        "bytes": 1097,
        "sha256": "f99321bd5b3678fae12d43f1ae77064b2a0f6db3646c36d5171a38ecd01e744c"
      },
      "packaging/licenses/server_fn-0.8.13/LICENSE": {
        "bytes": 1070,
        "sha256": "76356e713a0d1ea0bde549f4236b01c750100ab31790019843faa5aec449310f"
      },
      "packaging/licenses/server_fn_macro-0.8.12/LICENSE.leptos-repository": {
        "bytes": 1070,
        "sha256": "76356e713a0d1ea0bde549f4236b01c750100ab31790019843faa5aec449310f"
      },
      "packaging/licenses/server_fn_macro_default-0.8.6/LICENSE.leptos-repository": {
        "bytes": 1070,
        "sha256": "76356e713a0d1ea0bde549f4236b01c750100ab31790019843faa5aec449310f"
      },
      "packaging/licenses/tachys-0.2.19/LICENSE": {
        "bytes": 1070,
        "sha256": "76356e713a0d1ea0bde549f4236b01c750100ab31790019843faa5aec449310f"
      },
      "packaging/licenses/throw_error-0.3.1/LICENSE": {
        "bytes": 1070,
        "sha256": "76356e713a0d1ea0bde549f4236b01c750100ab31790019843faa5aec449310f"
      },
      "packaging/licenses/upstream-manifest.json": {
        "bytes": 23608,
        "sha256": "3650d9e0597a3ddcb8038cb908501f077c76985471b8acfad60e842b2d590a81"
      },
      "packaging/licenses/wasm_split_helpers-0.2.3/LICENSE": {
        "bytes": 10847,
        "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
      },
      "packaging/licenses/wasm_split_macros-0.2.2/LICENSE": {
        "bytes": 10847,
        "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
      },
      "packaging/licenses/webauthn-attestation-ca-0.5.5/LICENSE.md": {
        "bytes": 16727,
        "sha256": "32ee9dbf6196874fc9d406c54a888a6c4cbb9aa4a7f35b46befeaff43a78fe85"
      },
      "packaging/licenses/webauthn-rs-0.5.5/LICENSE.md": {
        "bytes": 16727,
        "sha256": "32ee9dbf6196874fc9d406c54a888a6c4cbb9aa4a7f35b46befeaff43a78fe85"
      },
      "packaging/licenses/webauthn-rs-core-0.5.5/LICENSE.md": {
        "bytes": 16727,
        "sha256": "32ee9dbf6196874fc9d406c54a888a6c4cbb9aa4a7f35b46befeaff43a78fe85"
      },
      "packaging/licenses/webauthn-rs-proto-0.5.5/LICENSE.md": {
        "bytes": 16727,
        "sha256": "32ee9dbf6196874fc9d406c54a888a6c4cbb9aa4a7f35b46befeaff43a78fe85"
      },
      "packaging/reversion-predecessor-deb.sh": {
        "bytes": 1303,
        "sha256": "350aebc469c60ca401e9a3458b69be5ca0701cf2b73f1c6f70737935e54affce"
      },
      "packaging/systemd/fabrico11y-node.service": {
        "bytes": 1199,
        "sha256": "d07ba8ea1b7e848a6e93a00b55e213d7a8f61b8a1febd3c8364fa695efa3ac9a"
      },
      "packaging/systemd/fabrico11y-server.service": {
        "bytes": 1453,
        "sha256": "0e9b9279721f951767d10d59212e2b55908a566e88e6a37399f28a8b3be6499d"
      },
      "packaging/systemd/system-fabrico11y.slice": {
        "bytes": 317,
        "sha256": "2099e562c5a5a4d8141f6ace7c92c9ccd8ec85d06267e080bb01bf3d23646f1a"
      },
      "packaging/sysusers.d/fabrico11y.conf": {
        "bytes": 262,
        "sha256": "0c1e1749f08758bf219c8ff228d285aaf9365e4b600e28abab193dc245c9a490"
      },
      "src/bin/fabric-node.rs": {
        "bytes": 16075,
        "sha256": "66d4ae47744e095f22abf2c28f5104836daa775a1e07e6e428b2d236f8a961e1"
      },
      "src/bin/fabricctl.rs": {
        "bytes": 11967,
        "sha256": "1c508b9e4ed100bdab472f8bc3a74eabdb5bdb9a6816c4d3e3b74b2973e27d6f"
      },
      "src/lib.rs": {
        "bytes": 152,
        "sha256": "fca933c09c492d87b057095da11039f739a732f616ca88935a28eb130bb8338d"
      },
      "src/spindle/local_logs_tests.rs": {
        "bytes": 4880,
        "sha256": "654b79f94d01c688ecbf6a3d55166e30f34cb83d412523f0732018f70e31acd2"
      },
      "src/spindle/meter.rs": {
        "bytes": 8966,
        "sha256": "ed333271354df43ca61cb40064cbecf9db8a95a92aeb5bc4a8ad6a41974244a3"
      },
      "src/spindle/mod.rs": {
        "bytes": 297,
        "sha256": "3c5ba64471f7770c18af1db2bbd0560f72b7ea1bade701af839f072982992479"
      },
      "src/spindle/otlp.rs": {
        "bytes": 17752,
        "sha256": "b7bcfbee6131c9a5f875b60f1f06d8749653cea56c56a4c7a670d98d4b53f54b"
      },
      "src/spindle/otlp/deadline_io.rs": {
        "bytes": 3828,
        "sha256": "d994871970799e6192891b6ecfc55ec1d143858cf74142530a1f903c2d8749ee"
      },
      "src/spindle/otlp/security_tests.rs": {
        "bytes": 6565,
        "sha256": "1fe57d326b4a0e3e6fde1b422079a0ff1dc5dbec3e44b561b8a5f40321dfc2c3"
      },
      "src/spindle/overlap_tests.rs": {
        "bytes": 10716,
        "sha256": "27b079e644b638d8292e2f51871667ec27783097fec8ad3d40bd8d3a414c7e53"
      },
      "src/spindle/runtime.rs": {
        "bytes": 60297,
        "sha256": "1dec77f764cf0d13a28448756f7247a16dc58ddfd1d35d6a0fa3640e20b49518"
      },
      "src/spindle/runtime_ownership_tests.rs": {
        "bytes": 12582,
        "sha256": "632141d82e1e7ee05466d8c0bb42a2d755538c7c2e7857ea693ce524438bc4fe"
      },
      "src/spindle/sender.rs": {
        "bytes": 8948,
        "sha256": "0e655874625063f7a1b8ec8179c09c8285a0914f520d044e820358cef03d8b00"
      },
      "src/spindle/skip_progress_tests.rs": {
        "bytes": 22006,
        "sha256": "12e87a6a67029e628a1bc8dc517dd202f12e5a6c1717d74a393f1e5a45697d34"
      },
      "src/spindle/spool.rs": {
        "bytes": 39916,
        "sha256": "474b4ff1a82ad6722ce21f7e2739dd2dd1fe9f50722f7cdbffab774ba12d7bdb"
      },
      "tests/log_source.rs": {
        "bytes": 5151,
        "sha256": "4246feb5ba97aefad8609b862c45b6d949c57921a200b46c3e7ef2bf21e7f321"
      },
      "tests/spindle.rs": {
        "bytes": 49026,
        "sha256": "cf4024b77c6895f13a1e9e55a7a47ec160003304cf52b06669a5a23528a0bb18"
      },
      "tests/spool.rs": {
        "bytes": 5041,
        "sha256": "64777954a5a031ab23e0276314a9f916947806a0fd22a33e387036153ba376aa"
      },
      "tests/spool_enospc.rs": {
        "bytes": 9156,
        "sha256": "ab322e9d33eb3e9320c57644fffa2c69e9d211898a43bccb3d99c4d2a8821b52"
      },
      "tools/packaging/build_candidate_rpm.py": {
        "bytes": 3865,
        "sha256": "0b7ede2e6ada75edae2b023649942315f6da10bea9c165ad663c8412b535db77"
      },
      "tools/packaging/dependency_notices.py": {
        "bytes": 7548,
        "sha256": "0dd08075037ea1434475e3d85491a2747e1fbaf62ef58b190427fc2f48da481b"
      },
      "tools/packaging/payload.py": {
        "bytes": 4086,
        "sha256": "efd00542b946dbcf498bb1165ffde70939ca17bc22a9440cd1135772b10c290d"
      },
      "tools/packaging/stage_candidate.py": {
        "bytes": 5227,
        "sha256": "3db66a2ab25365e35b82011552658464ba2dc5916f0807da06f18d9b1184f8e3"
      },
      "tools/packaging/stage_console.py": {
        "bytes": 3605,
        "sha256": "1b646f56039c78be348060235cdfcdd7964f71f4c2e5ed45930f04a14b6ae426"
      },
      "tools/packaging/stage_predecessor.py": {
        "bytes": 2935,
        "sha256": "88499695c7d1a2c75e8f84c979c426a5d0bb384b80ca8a057afc72f732a51d96"
      },
      "tools/packaging/test_packaging.py": {
        "bytes": 12309,
        "sha256": "337124eb65d27dc70df677a64d69a0c47c5bb8f759f84d5d0a381c9e518cd959"
      },
      "tools/packaging/test_payload.py": {
        "bytes": 1785,
        "sha256": "910c4414ad1eb9879d844cc73dcd25b263554faf17b4b5a421b4296de41f5de1"
      },
      "tools/resource_group.py": {
        "bytes": 10723,
        "sha256": "454acd27fdd5a87a35c697d6a89d2fc807c5c2757a98676dba2745efece7667e"
      },
      "tools/ui/build.py": {
        "bytes": 7057,
        "sha256": "e815ed459d238cbc90b94bed3743133b1921b0b7d429e50b0e5b5ab1e39a8b0f"
      },
      "vendor/README.md": {
        "bytes": 2316,
        "sha256": "4a3009f31989ab549ae2800418e067e4875cb422d8ee26f859991307c9b369b5"
      },
      "vendor/either_of/.cargo_vcs_info.json": {
        "bytes": 103,
        "sha256": "71a4dba70643047ff7ed970abc7704465aff46234dd0b21e9a5456c1f79b7444"
      },
      "vendor/either_of/Cargo.lock": {
        "bytes": 594,
        "sha256": "a9594101dfcc472b2b758d3455f8de6d23a336637eaf05a97c3777b5ee9225c4"
      },
      "vendor/either_of/Cargo.toml": {
        "bytes": 1121,
        "sha256": "08b250ba51a9825a0b0e9ae5eb60dab9b69ebc83d8fe86e5a7c4900455cc6e3d"
      },
      "vendor/either_of/Cargo.toml.orig": {
        "bytes": 499,
        "sha256": "1c90c9da41ac2cb350a7d29a1b2ae6a814726f1bcb0632b1d9428466915bb757"
      },
      "vendor/either_of/FABRIC-PATCH.md": {
        "bytes": 309,
        "sha256": "2f0bf9b8cc5c9dd30fa9a2485177eeb260af6295b9dc5ac5fc06fdbaeeefdaff"
      },
      "vendor/either_of/Makefile.toml": {
        "bytes": 46,
        "sha256": "0463b040e467a067848ad0b88b05b30d89b66e7238641f301312bdd3ed51862c"
      },
      "vendor/either_of/README.md": {
        "bytes": 84,
        "sha256": "ba88e4345d731e1b889fc09b33fca25affa94bfde89ea398e00b64d8e3c7db62"
      },
      "vendor/either_of/src/lib.rs": {
        "bytes": 54952,
        "sha256": "2e5dface1c4b059e3240d033a256aca794d4ebd5e7b80cef4d5357e4f6171dfc"
      },
      "vendor/leptos/.cargo_vcs_info.json": {
        "bytes": 100,
        "sha256": "ddd3d9b256de7aad6ef05285141b8821948421ab2e3fea3a7a2ddcab828d09f1"
      },
      "vendor/leptos/Cargo.lock": {
        "bytes": 88750,
        "sha256": "09d742d6492912af64c2b00f895e0b0da52d4f4dbadc68153b7104d619ebebce"
      },
      "vendor/leptos/Cargo.toml": {
        "bytes": 7027,
        "sha256": "4aadf87650fa132f166f4e8770742ee1fb40373090f6b50e82ec2a6ad68d21b5"
      },
      "vendor/leptos/Cargo.toml.orig": {
        "bytes": 6495,
        "sha256": "440aa5a07a74124149cef2da963c001a1393628ece38128a3f0f1ed0c62bacc7"
      },
      "vendor/leptos/FABRIC-PATCH.md": {
        "bytes": 309,
        "sha256": "2f0bf9b8cc5c9dd30fa9a2485177eeb260af6295b9dc5ac5fc06fdbaeeefdaff"
      },
      "vendor/leptos/Makefile.toml": {
        "bytes": 1064,
        "sha256": "fdf0124f2b4d568fba61e5c40aab78f067f9ada5bcc9281446f87449c3ff2fae"
      },
      "vendor/leptos/README.md": {
        "bytes": 13263,
        "sha256": "dfc971183cb86e19ac99f0e327fdd23f18614b4941e536be68de7af334d0179c"
      },
      "vendor/leptos/build.rs": {
        "bytes": 506,
        "sha256": "e212d639297796bd51e905411d3d9c77bf99de7e187769e420118df5d01f7cd4"
      },
      "vendor/leptos/src/animated_show.rs": {
        "bytes": 3169,
        "sha256": "fd008bfb13a8193427b78dc8e33dfaf1b2a17db3d29b3918e9daf20b0bcd98c3"
      },
      "vendor/leptos/src/attribute_interceptor.rs": {
        "bytes": 5087,
        "sha256": "0cef62a8ce7fc3c20d62354798b464e094792e753f8cdfe17443cdea135862ee"
      },
      "vendor/leptos/src/await_.rs": {
        "bytes": 3065,
        "sha256": "4b03542dff5ddc39efc13ddd10bd560122a79afd718340676955e0ecd19d246b"
      },
      "vendor/leptos/src/children.rs": {
        "bytes": 11919,
        "sha256": "060bbb5570704672df2125160c3190a3375f53e19905e9cdfb2a9e1a8be6daf6"
      },
      "vendor/leptos/src/component.rs": {
        "bytes": 1739,
        "sha256": "4b2ca289417e0075ad8ea42486daca256505125f6d8a73455ac663fd6f84cec4"
      },
      "vendor/leptos/src/error_boundary.rs": {
        "bytes": 25311,
        "sha256": "4c3d2e1aea0866d26b593e9603874f4f6a2dc78ccdfa0e39515c0a6853bc0a28"
      },
      "vendor/leptos/src/for_loop.rs": {
        "bytes": 9068,
        "sha256": "06be3281089fc8a330c99cf25f091ef3904dedfc1ca245e3d9d28b915ee3ac71"
      },
      "vendor/leptos/src/form.rs": {
        "bytes": 10779,
        "sha256": "59c178682647381bcbb0da6948b7dee7234ebedd1291a38adce673c0787ee43f"
      },
      "vendor/leptos/src/from_form_data.rs": {
        "bytes": 1,
        "sha256": "01ba4719c80b6fe911b091a7c05124b64eeece964e09c058ef8f9805daca546b"
      },
      "vendor/leptos/src/hydration/hydration_script.js": {
        "bytes": 254,
        "sha256": "7f942d162a0ceb39dd354f6a46a3113a342ff5e4e7525451782a765ef8567409"
      },
      "vendor/leptos/src/hydration/island_script.js": {
        "bytes": 1755,
        "sha256": "ceb71195c4a8aad1f390f5798aa7163f8e976c49b6fc8414458f265b31e9293d"
      },
      "vendor/leptos/src/hydration/islands_routing.js": {
        "bytes": 11033,
        "sha256": "edececb3dd8f46c2a325ee08281ac41082ee22bdc9f5748d626ab55fa661a90b"
      },
      "vendor/leptos/src/hydration/mod.rs": {
        "bytes": 7627,
        "sha256": "932a0e99088b63a5adb26b75fc5990037c30fb595916e42468013a857305744f"
      },
      "vendor/leptos/src/hydration/reload_script.js": {
        "bytes": 928,
        "sha256": "fff584aebadcaa0cb164b1e814dcda5ecd844a72f50eb65c6b50c17a6cf1a165"
      },
      "vendor/leptos/src/into_view.rs": {
        "bytes": 6152,
        "sha256": "8ea18ae6c6c4a065163d91c45e761bec390a9345df0d756245d7ab0a31f23b55"
      },
      "vendor/leptos/src/lib.rs": {
        "bytes": 17130,
        "sha256": "966622ac83e2da70b41aa0621f91d84d59f13e1dbb7df135b448b70bdfbcfca9"
      },
      "vendor/leptos/src/logging.rs": {
        "bytes": 2771,
        "sha256": "691a4243f0c89f8a9aabc053b3e116841447742282936d47ee59879e9cc2bbe8"
      },
      "vendor/leptos/src/mount.rs": {
        "bytes": 10056,
        "sha256": "e2dee4e0346dcd3088e4169a4e121e2440ce010012fd88dacd800e1a2a1b2327"
      },
      "vendor/leptos/src/nonce.rs": {
        "bytes": 6469,
        "sha256": "fe6edecf99caf272c3318aec87e37e608b699134b9728565e131d05c77f52a20"
      },
      "vendor/leptos/src/portal.rs": {
        "bytes": 3052,
        "sha256": "b85217fc72055b601bae7bef820a9d4d9965fe137b1bfe0bb1cc6fa80de9ddaa"
      },
      "vendor/leptos/src/provider.rs": {
        "bytes": 1526,
        "sha256": "646aa92dd262172a844875bc94032ea10ace6a78b5ffda71efd8f4660960f95e"
      },
      "vendor/leptos/src/show.rs": {
        "bytes": 951,
        "sha256": "5b7d4a40fd07e1bd97d325f19fb516bd950dc92805b133d54fabec201b5410ee"
      },
      "vendor/leptos/src/show_let.rs": {
        "bytes": 5134,
        "sha256": "a36e901a3bca3091986e75a7da49223d6682f724c29508cdb904622e3899e9f6"
      },
      "vendor/leptos/src/subsecond.rs": {
        "bytes": 2522,
        "sha256": "3b8c681841f2cf9d565a7ec07dc2ce37cd521daff1f71047a61eca9d3dcf9097"
      },
      "vendor/leptos/src/suspense_component.rs": {
        "bytes": 25914,
        "sha256": "22a0d88dd68bbffbb125dc224c24653ca2009b52e87d058671806cffc82ea2e1"
      },
      "vendor/leptos/src/text_prop.rs": {
        "bytes": 4615,
        "sha256": "1669d2085262467e3b30a1aa6302c9e18b8243b81443a5e3bfa5b0b76f5c6c30"
      },
      "vendor/leptos/src/transition.rs": {
        "bytes": 4648,
        "sha256": "0cafa7d6535945957a2c84abc2c6ad3842d790f0b3a11940f0f60df63821a6fc"
      },
      "vendor/leptos/tests/pr_4061.rs": {
        "bytes": 1850,
        "sha256": "7ef2e9f3cac08a09716aab67d056b01c5a6bb5d1edd49a91d2baf396e5f12e09"
      },
      "vendor/leptos/tests/ssr.rs": {
        "bytes": 7627,
        "sha256": "f428eddd46a0c55c902ff1968373c172f7e991fc51f2e949f081975905b9f9f3"
      },
      "vendor/leptos/tests/test_examples/suspense-tests/Cargo.lock": {
        "bytes": 68887,
        "sha256": "b9a56b7c5dbecdd3684cf8acdc28a8717d710ffa6c830d7a7d92378cd1839e8b"
      },
      "vendor/provenance.json": {
        "bytes": 3332,
        "sha256": "bb9a5ad89a91bfbca3b87088cc0199e66da20a120f49107e7388c5f151c3c8e3"
      },
      "vendor/reactive_graph/.cargo_vcs_info.json": {
        "bytes": 108,
        "sha256": "687a3f341c6a1d58493588e2da4c5ba6e309531495a8d103fff791871f77c24b"
      },
      "vendor/reactive_graph/Cargo.lock": {
        "bytes": 19272,
        "sha256": "6d2dd780ebc17833868d7eafdb99aaf5e9a638c0c727e696fa04bbf264c096f4"
      },
      "vendor/reactive_graph/Cargo.toml": {
        "bytes": 3513,
        "sha256": "1575dc2464988945a84b3ed83066e2aafa29d14756032e7fa42ca0fca7ce352e"
      },
      "vendor/reactive_graph/Cargo.toml.orig": {
        "bytes": 2362,
        "sha256": "8320a0f41bda536c5782b72f27843f876368e7a70a65d5edc1fcc0449875e692"
      },
      "vendor/reactive_graph/FABRIC-PATCH.md": {
        "bytes": 309,
        "sha256": "2f0bf9b8cc5c9dd30fa9a2485177eeb260af6295b9dc5ac5fc06fdbaeeefdaff"
      },
      "vendor/reactive_graph/Makefile.toml": {
        "bytes": 46,
        "sha256": "0463b040e467a067848ad0b88b05b30d89b66e7238641f301312bdd3ed51862c"
      },
      "vendor/reactive_graph/README.md": {
        "bytes": 3307,
        "sha256": "ba0d704f037336cbb79359a30c7da946c86ade806309b99093b5897f2fc813fa"
      },
      "vendor/reactive_graph/build.rs": {
        "bytes": 235,
        "sha256": "11ccc42a6266f3bb42677ff796dd8f456a72460f0a20a83cce22bb29dfec534e"
      },
      "vendor/reactive_graph/src/actions/action.rs": {
        "bytes": 41756,
        "sha256": "20bea4b8f3fdf31ab27663eeb3970ffcdb611c2aa938c4889170e8c0c2344a3f"
      },
      "vendor/reactive_graph/src/actions/mod.rs": {
        "bytes": 136,
        "sha256": "d17fbc1f77c4a2ff4f28a73de5979525509be75f96e8e38738c3fd3979d0717d"
      },
      "vendor/reactive_graph/src/actions/multi_action.rs": {
        "bytes": 28043,
        "sha256": "a76b25c858ea5281ed60406d3308f9e62fb5ff40dd1bd77c886599ddce92483c"
      },
      "vendor/reactive_graph/src/callback.rs": {
        "bytes": 12351,
        "sha256": "711fbecd50e69e9622f055da8662b15eda3711d78040a3fdbee7ae72ba988ea0"
      },
      "vendor/reactive_graph/src/channel.rs": {
        "bytes": 2852,
        "sha256": "70c7d2de63ad0a74faeb89510ad900c0596c05a30c7d0a6b091c18fef7d70dbd"
      },
      "vendor/reactive_graph/src/computed.rs": {
        "bytes": 6006,
        "sha256": "c87a98ec8bf3e80e3303ebc1b8f1aaed4dd52618a72e6ebb9748af3ebc4998d0"
      },
      "vendor/reactive_graph/src/computed/arc_memo.rs": {
        "bytes": 11039,
        "sha256": "85c531c475d4e4c176afdb9aaf79d32c4270a059e5321f5b97c09d7e1321b39c"
      },
      "vendor/reactive_graph/src/computed/async_derived/arc_async_derived.rs": {
        "bytes": 27855,
        "sha256": "ead3fb514b963482fcec0d73ee1143964f5267cfff0feceb5c4051725980fe69"
      },
      "vendor/reactive_graph/src/computed/async_derived/async_derived.rs": {
        "bytes": 14953,
        "sha256": "1120451da29592639fc83d5ba4c71d3aef4f418ed81cf455f218d32d9e7de750"
      },
      "vendor/reactive_graph/src/computed/async_derived/future_impls.rs": {
        "bytes": 6807,
        "sha256": "865ac1fe9d098ac5b75e911a97a0379af84a0b3f39aa4d205a0718fe8215468f"
      },
      "vendor/reactive_graph/src/computed/async_derived/inner.rs": {
        "bytes": 3000,
        "sha256": "cb2d5dabad3866f37d63d70e62a00a995a4aaabcbd752a53a7601e0bfb197173"
      },
      "vendor/reactive_graph/src/computed/async_derived/mod.rs": {
        "bytes": 5458,
        "sha256": "97e561a5f564291424312b5d04c3105873914a4cbea154ddb5756df38a893229"
      },
      "vendor/reactive_graph/src/computed/inner.rs": {
        "bytes": 7121,
        "sha256": "43ec7d1f7c1ee1ffca70c6cd2d8a2faacf9bc283b953ce70352e9d1fe25cc028"
      },
      "vendor/reactive_graph/src/computed/memo.rs": {
        "bytes": 11023,
        "sha256": "3a12b23cd0d275e3f2f054c58a564174af1fc5668728c904ddb7b16758f961b5"
      },
      "vendor/reactive_graph/src/computed/selector.rs": {
        "bytes": 5166,
        "sha256": "d102cf47f26750b1aaa7c7d94fd8be5d4ccb8e5e14337d3dc096b15833706018"
      },
      "vendor/reactive_graph/src/diagnostics.rs": {
        "bytes": 2565,
        "sha256": "a082399955de0fadeec80cb856d5c1503f58ec47b90477b6645d0c467b421aa6"
      },
      "vendor/reactive_graph/src/effect.rs": {
        "bytes": 685,
        "sha256": "79695c0054cc31c15c93d6ec591ff052cdcc91315c54a0d3b69bac1e414e2c4f"
      },
      "vendor/reactive_graph/src/effect/effect.rs": {
        "bytes": 19780,
        "sha256": "eeac140cc2639b2a2524406195d2d1bac3cbe55c9acc2460f48fd4a13f93b433"
      },
      "vendor/reactive_graph/src/effect/effect_function.rs": {
        "bytes": 757,
        "sha256": "301207462962dad1e241e8e45e3bbd1064654aaa348e311f922f18eddd9a8346"
      },
      "vendor/reactive_graph/src/effect/immediate.rs": {
        "bytes": 16800,
        "sha256": "65d4d61ffb51e679bc83c1c03a38e40586421eac75b162490069ade945974aec"
      },
      "vendor/reactive_graph/src/effect/inner.rs": {
        "bytes": 1640,
        "sha256": "22afaca570d46734180ae86301844df61746404d271bfec5dd68be6a7c9eaa6a"
      },
      "vendor/reactive_graph/src/effect/render_effect.rs": {
        "bytes": 14032,
        "sha256": "2fee429d22faf645fec73d88708954bbac6276a347508dad58eb9bd422cb35fe"
      },
      "vendor/reactive_graph/src/graph.rs": {
        "bytes": 267,
        "sha256": "7aa98d6f91b532db8669851cc43a2253ff0f6b34a30e49c7b924b4d39782ee5b"
      },
      "vendor/reactive_graph/src/graph/node.rs": {
        "bytes": 1041,
        "sha256": "a9de4be297d6fcbc2f9b5c3344132b1f85f01d9870ef5adb7ce7ca1ebe46cc6e"
      },
      "vendor/reactive_graph/src/graph/sets.rs": {
        "bytes": 3308,
        "sha256": "b8c466fef5e198f5dea967276f0bc0de916b802d228cd76effdfc5ecf2dfcc16"
      },
      "vendor/reactive_graph/src/graph/source.rs": {
        "bytes": 3172,
        "sha256": "e061cc0bc58e1f88cc39eaef8ac3b9d9b992f843635f37ef65d2941e8d02ef99"
      },
      "vendor/reactive_graph/src/graph/subscriber.rs": {
        "bytes": 7683,
        "sha256": "7dae792f5ed7d2d9cce338fc84dc391a2073c48992f396047dadd518cf5e986b"
      },
      "vendor/reactive_graph/src/into_reactive_value.rs": {
        "bytes": 2080,
        "sha256": "fe18a84a56d0183c204951980388b635235142b806ada1fcf12ab10d76ded171"
      },
      "vendor/reactive_graph/src/lib.rs": {
        "bytes": 7242,
        "sha256": "8aaef45f11f4b68d2663c98754ee4bd12d8f3f41178440a96ceafb5fe111e70c"
      },
      "vendor/reactive_graph/src/nightly.rs": {
        "bytes": 5368,
        "sha256": "dd5364a38f1c7119bd89ae0a297a7895332e7a21e6c59b158591119f817fc8dd"
      },
      "vendor/reactive_graph/src/owner.rs": {
        "bytes": 20516,
        "sha256": "d4404e35acc49decd165106a09a111ec5fe534950731544a5a36813a9e4fe7c6"
      },
      "vendor/reactive_graph/src/owner/arc_stored_value.rs": {
        "bytes": 3637,
        "sha256": "a28d0b59a7336c714cffdcde66fbb18dcf174e9ad0600ab901efc2b190f8f625"
      },
      "vendor/reactive_graph/src/owner/arena.rs": {
        "bytes": 5647,
        "sha256": "cf95724fb376d9a6df8717d4176af94887f7db2d7be55250c5499a627f480200"
      },
      "vendor/reactive_graph/src/owner/arena_item.rs": {
        "bytes": 3659,
        "sha256": "905677a8df70ae1db6fd7ad69d27efe04e1a0db354ae41e51f6bba29368ef26a"
      },
      "vendor/reactive_graph/src/owner/context.rs": {
        "bytes": 16854,
        "sha256": "9574fcb3227d20f46b01651badb924eb89f144997d4d9a6fd9f305691efde616"
      },
      "vendor/reactive_graph/src/owner/storage.rs": {
        "bytes": 5032,
        "sha256": "99c232d05a44e4c985bb56f298f3038f833f45d1cc002736fd5ccb8119794e17"
      },
      "vendor/reactive_graph/src/owner/stored_value.rs": {
        "bytes": 5698,
        "sha256": "b82e9e4fcf53c3d75143daed0376230f5ebb6d78e53584cb9e128cf3d70ea657"
      },
      "vendor/reactive_graph/src/send_wrapper_ext.rs": {
        "bytes": 6196,
        "sha256": "2d7bf0fde79a02cbe0a51a15a8d1668eff6ac5742ec54259b97cfc268994e057"
      },
      "vendor/reactive_graph/src/serde.rs": {
        "bytes": 4283,
        "sha256": "4885320f67f4e2b5b10248a38105dd5b742f619df0265c734357c6d98c996bba"
      },
      "vendor/reactive_graph/src/signal.rs": {
        "bytes": 7079,
        "sha256": "6cdcf3fd2656309884dea991eb920b4a44f309aec716b7db90a7b26fa38edeff"
      },
      "vendor/reactive_graph/src/signal/arc_read.rs": {
        "bytes": 5000,
        "sha256": "216aa0d39c7aac7204b45fcdb1f35e0c6f14105b07bc4f3aa1ffe0d665e293c4"
      },
      "vendor/reactive_graph/src/signal/arc_rw.rs": {
        "bytes": 8990,
        "sha256": "f1dee545d61e3a6534de273167bc91fa00d498d369d537f0baa62994bafe4844"
      },
      "vendor/reactive_graph/src/signal/arc_trigger.rs": {
        "bytes": 2411,
        "sha256": "1d0809d015d0377c19dedc68a2601ace7531cfd288d023ea74ff29b8f016bba2"
      },
      "vendor/reactive_graph/src/signal/arc_write.rs": {
        "bytes": 4528,
        "sha256": "e4e949296ad22fb7ab41cc2cf2d3da3e886071258965296703716d8dd831b13e"
      },
      "vendor/reactive_graph/src/signal/guards.rs": {
        "bytes": 14429,
        "sha256": "f30681912c779960fd5f2c719677587b7387ea712ad35e1897167bc4e4ba50aa"
      },
      "vendor/reactive_graph/src/signal/mapped.rs": {
        "bytes": 9992,
        "sha256": "289846474e8f49acfa85dd8a79b44688e4c116e9b2d00f9107936cad3562a9a7"
      },
      "vendor/reactive_graph/src/signal/read.rs": {
        "bytes": 5967,
        "sha256": "890a8e47aa9f96ce2d25f89e56d4f770e237de5f532a5f594ef947412da30ede"
      },
      "vendor/reactive_graph/src/signal/rw.rs": {
        "bytes": 12809,
        "sha256": "10bf8edbfc7af4c8b62b2c476aaafc749c787e921a63e1a49a4f874ce2b6220b"
      },
      "vendor/reactive_graph/src/signal/subscriber_traits.rs": {
        "bytes": 4736,
        "sha256": "ab6751a22085867e2240a5fb71166cffd098caeab154265cf1890732cf45f102"
      },
      "vendor/reactive_graph/src/signal/trigger.rs": {
        "bytes": 2529,
        "sha256": "f3a17dffd3c4738d066de684b77776ca3ac5aaa21cd86bc68a8e79e0c07f0754"
      },
      "vendor/reactive_graph/src/signal/write.rs": {
        "bytes": 5581,
        "sha256": "a50fe0dc5e616a21fcd6ad0eb74c5547f231bb2905e2ed2d5f56c1486a521b24"
      },
      "vendor/reactive_graph/src/trait_options.rs": {
        "bytes": 6221,
        "sha256": "001fd4f145f312d50752abf6789396a56092741a323fda57c432614c08c078b8"
      },
      "vendor/reactive_graph/src/traits.rs": {
        "bytes": 30284,
        "sha256": "6b3e0c2f819f804532fabd9dc3e835fccffa392926f0ed5876e8c08cce70f8be"
      },
      "vendor/reactive_graph/src/transition.rs": {
        "bytes": 2323,
        "sha256": "00bddd1d6f60ace08cdc3ac54c7c58eadd58ef42f5cf69ae1c14c7a7201eb9b2"
      },
      "vendor/reactive_graph/src/wrappers.rs": {
        "bytes": 72694,
        "sha256": "0d007cfca17b0248b4bbf26a64b4cd55abadf3f15751eaca84225b5bbabd55fa"
      },
      "vendor/reactive_graph/tests/async_derived.rs": {
        "bytes": 3708,
        "sha256": "c92e073098b021bdfd391675b6dd823790bf8f3718e1d071dbf66fb6b76d0e62"
      },
      "vendor/reactive_graph/tests/cleanup.rs": {
        "bytes": 2225,
        "sha256": "e4528181f0901b2fe05f52ca5c301e9ba2c993970221acb4d4d4986a4f49a8fb"
      },
      "vendor/reactive_graph/tests/effect.rs": {
        "bytes": 7089,
        "sha256": "d11725d4adf7d4aed7a2a7e596d9f9a372d9fccade9ac034eb1b1602d182794f"
      },
      "vendor/reactive_graph/tests/effect_immediate.rs": {
        "bytes": 6103,
        "sha256": "746004607843136c4e06fd57747d64190017036cd2377abd4e6696a7067f7332"
      },
      "vendor/reactive_graph/tests/memo.rs": {
        "bytes": 15727,
        "sha256": "69246086007061e4f84773e8170cac98f2f3d97ede65d4f57e309573af3cdae3"
      },
      "vendor/reactive_graph/tests/signal.rs": {
        "bytes": 3148,
        "sha256": "9db9229286bc90afa1cd851b324d0ddc647f7f07a5fb764e19ead1a62081f81e"
      },
      "vendor/reactive_graph/tests/watch.rs": {
        "bytes": 6510,
        "sha256": "00e0761b13de3126d369a97bacb5aa6f994e899400e1b8adde0d736456c6038c"
      },
      "vendor/reactive_stores/.cargo_vcs_info.json": {
        "bytes": 109,
        "sha256": "6944f330bee844a49513bd38840db5f162f743b12f87cb54c61f3ff8db73cacf"
      },
      "vendor/reactive_stores/Cargo.lock": {
        "bytes": 16020,
        "sha256": "bd33bbaf083f7bcb4d41791e1e1d008905e0ef0bc0924c6013d183afc16c5fe9"
      },
      "vendor/reactive_stores/Cargo.toml": {
        "bytes": 2215,
        "sha256": "bc34007e74f48723e31ce54732a997b12fc4aa51007736edc6485ca913fadb22"
      },
      "vendor/reactive_stores/Cargo.toml.orig": {
        "bytes": 1449,
        "sha256": "4b0ccee7d21cbffbb39f156533d6bd4eccf03a3202e0846b75ddbe5327745be2"
      },
      "vendor/reactive_stores/FABRIC-PATCH.md": {
        "bytes": 309,
        "sha256": "2f0bf9b8cc5c9dd30fa9a2485177eeb260af6295b9dc5ac5fc06fdbaeeefdaff"
      },
      "vendor/reactive_stores/Makefile.toml": {
        "bytes": 46,
        "sha256": "0463b040e467a067848ad0b88b05b30d89b66e7238641f301312bdd3ed51862c"
      },
      "vendor/reactive_stores/README.md": {
        "bytes": 867,
        "sha256": "9e779adf048228e77a7b12ded8ff44f17283831b097571151f20635881366b8a"
      },
      "vendor/reactive_stores/src/arc_field.rs": {
        "bytes": 15163,
        "sha256": "a3a2224d21a1aefe4d6f7d22f770cd954bf0bffbe6906b5c4d7433518837ea65"
      },
      "vendor/reactive_stores/src/deref.rs": {
        "bytes": 4636,
        "sha256": "00acdbba6f11e929167c8758ef310f1f1488d08da1d3ce9aa769f4b84d544ce7"
      },
      "vendor/reactive_stores/src/field.rs": {
        "bytes": 7903,
        "sha256": "9eb91776cb8d218d5e00f28b9b7891e8f07bff66d68c2cae99a8743893dfdf1c"
      },
      "vendor/reactive_stores/src/iter.rs": {
        "bytes": 8292,
        "sha256": "b725fd724340859db45644f93474946a103803ff5ae683b4d49205ecee9bda3a"
      },
      "vendor/reactive_stores/src/keyed.rs": {
        "bytes": 46212,
        "sha256": "edd4a963c83eafbf57551db264bd8d71d66122bc97a1a6dd29b7dddfac668a5e"
      },
      "vendor/reactive_stores/src/len.rs": {
        "bytes": 4140,
        "sha256": "3c09410e1e65656ea86495af59bcc15ad6687a0b24cb29f5d73daa8bdcca6cf4"
      },
      "vendor/reactive_stores/src/lib.rs": {
        "bytes": 43558,
        "sha256": "f6c7de7cb26229d0213c9f3cc1d155901575f1cb0661caabffa5dbdf5bb3794c"
      },
      "vendor/reactive_stores/src/option.rs": {
        "bytes": 11662,
        "sha256": "40792e8379efacfbd1fffd8804cb2911ffd40d0aa65c947ee298a86bd1ec06c8"
      },
      "vendor/reactive_stores/src/patch.rs": {
        "bytes": 20961,
        "sha256": "9bb5312f4c42d9ef8ba481ae2a8e3e19526e139e2509d7bf2a1187b62514412b"
      },
      "vendor/reactive_stores/src/path.rs": {
        "bytes": 2260,
        "sha256": "6695604b181cb3b592f7ae5a795d7d3879a85aa3dd573dbf0b93ad8a112f8b1a"
      },
      "vendor/reactive_stores/src/serde.rs": {
        "bytes": 992,
        "sha256": "86abcc41189516c09eb5b968343ca617e869b22f15e46417733c9621d1ecb7ff"
      },
      "vendor/reactive_stores/src/slotmap.rs": {
        "bytes": 6440,
        "sha256": "ba3a8e57dc921338d7d71b6e2254a789c1d561ca8741231e68e74c30efb8c5e9"
      },
      "vendor/reactive_stores/src/store_field.rs": {
        "bytes": 8296,
        "sha256": "c3fcf4fcb31d62e4dfea9e2f4341f7cb7f66ab97fb3aa6729367986030a010f5"
      },
      "vendor/reactive_stores/src/subfield.rs": {
        "bytes": 7162,
        "sha256": "d3e33518e0287d450f9dec960e2ff4809a8d616d424f4d85fa17240f6c5a627f"
      },
      "vendor/tachys/.cargo_vcs_info.json": {
        "bytes": 100,
        "sha256": "6721ecc1af0859fef4476055505264fda4d3762e8d5c08ce05bc34ce8b12d419"
      },
      "vendor/tachys/Cargo.lock": {
        "bytes": 20565,
        "sha256": "ff5fa26a10cefd61ff20896e0784b98abb435c094281d8cdaa5baf7c60239894"
      },
      "vendor/tachys/Cargo.toml": {
        "bytes": 6710,
        "sha256": "8c6ac77b9e882353fd21568177bd3323822b03394cb4ad17bd0d495d3f7733bb"
      },
      "vendor/tachys/Cargo.toml.orig": {
        "bytes": 5772,
        "sha256": "454c5631e605d822f72bff5616b67093c86daaa7864e2f30c05f0c05af57d80e"
      },
      "vendor/tachys/FABRIC-PATCH.md": {
        "bytes": 309,
        "sha256": "2f0bf9b8cc5c9dd30fa9a2485177eeb260af6295b9dc5ac5fc06fdbaeeefdaff"
      },
      "vendor/tachys/Makefile.toml": {
        "bytes": 46,
        "sha256": "0463b040e467a067848ad0b88b05b30d89b66e7238641f301312bdd3ed51862c"
      },
      "vendor/tachys/README.md": {
        "bytes": 13263,
        "sha256": "dfc971183cb86e19ac99f0e327fdd23f18614b4941e536be68de7af334d0179c"
      },
      "vendor/tachys/build.rs": {
        "bytes": 235,
        "sha256": "11ccc42a6266f3bb42677ff796dd8f456a72460f0a20a83cce22bb29dfec534e"
      },
      "vendor/tachys/src/dom.rs": {
        "bytes": 2121,
        "sha256": "581b3fc173e231c53b7d34ac47598aae0b821d05c339438b3479f5e76ff65c7b"
      },
      "vendor/tachys/src/erased.rs": {
        "bytes": 2720,
        "sha256": "89974a6b9d6711534ff5fec3ac1e12045b7353678927c659091f45dcc93827d6"
      },
      "vendor/tachys/src/html/attribute/any_attribute.rs": {
        "bytes": 12658,
        "sha256": "cdc791ede6282c1bdd641606704ba36e6a414599e68622572cebed1867e87e35"
      },
      "vendor/tachys/src/html/attribute/aria.rs": {
        "bytes": 13438,
        "sha256": "26d0c3851eebc34bbdf2c1a135389161fb6b3cc0c71e5b60e40d3d474a8f8186"
      },
      "vendor/tachys/src/html/attribute/custom.rs": {
        "bytes": 4843,
        "sha256": "6e321b2b4ccf8a4a6c478a9994c83bec91897e1aa72667aac666341d38144fe1"
      },
      "vendor/tachys/src/html/attribute/global.rs": {
        "bytes": 21280,
        "sha256": "a9754c0c0a2579535d5d73a80d543d75583140e25ede8e011f607701c5db5045"
      },
      "vendor/tachys/src/html/attribute/key.rs": {
        "bytes": 39416,
        "sha256": "f55ac32e3de52feecbfcd5b62f8a3450f4868eb9a8ca8b6fa149280bcc127db9"
      },
      "vendor/tachys/src/html/attribute/maybe_next_attr_erasure_macros.rs": {
        "bytes": 767,
        "sha256": "d8bf8965500dcdf3c832faa843ede714495f3c8f2b3632bdb65e38f51cbea262"
      },
      "vendor/tachys/src/html/attribute/mod.rs": {
        "bytes": 19754,
        "sha256": "e4c6ee44ff4b309cf9823f30465e948327d4e7f84bbae78d225037ae2fdc7f8d"
      },
      "vendor/tachys/src/html/attribute/value.rs": {
        "bytes": 19870,
        "sha256": "63ef671fa4e98cfc14ca97bd2aeca39e2eed6d9165a566e88d58943d59ff3a97"
      },
      "vendor/tachys/src/html/class.rs": {
        "bytes": 17784,
        "sha256": "12debe4412efdd81f6bb9ce2718061fe91614d3e16df11d6dadaea1b6df6101f"
      },
      "vendor/tachys/src/html/directive.rs": {
        "bytes": 8014,
        "sha256": "96b85b1fe55018aa451ebff36af1baf6c4c265bd79744c04bcf7f0b05cd50612"
      },
      "vendor/tachys/src/html/element/custom.rs": {
        "bytes": 932,
        "sha256": "fd3cf5f9cec5d7029d26cee541eccceef3dcd9b6a9a8f7448a06d33d8ba60c5d"
      },
      "vendor/tachys/src/html/element/element_ext.rs": {
        "bytes": 2391,
        "sha256": "cbc3f7af1e1c2f94c6437c504aba64ea9ce3612ab28b7f934837e31f3fc0da4e"
      },
      "vendor/tachys/src/html/element/elements.rs": {
        "bytes": 36139,
        "sha256": "85d5611bbe287694184fbb6b20a6c0997ac327a2f4348b19fda73e5419bbf9a5"
      },
      "vendor/tachys/src/html/element/inner_html.rs": {
        "bytes": 10942,
        "sha256": "57735aeb316ae39c4c9ae50fd9d9079774581fe56291af264b6ecda1e5a06aef"
      },
      "vendor/tachys/src/html/element/mod.rs": {
        "bytes": 26875,
        "sha256": "cb9b6ea0732cd3a48b6248438d04de457c6fb1e9e6ddfae030378274b00241f7"
      },
      "vendor/tachys/src/html/event.rs": {
        "bytes": 22125,
        "sha256": "787c58dcec6f84254e03d2f8cb099d4305858ed0b22f9adae1c06f34bd166205"
      },
      "vendor/tachys/src/html/islands.rs": {
        "bytes": 11144,
        "sha256": "5ed9fb688ae05069747c3f10369dacc05523dc789e6ad4e073ece1c6830e66e9"
      },
      "vendor/tachys/src/html/mod.rs": {
        "bytes": 6101,
        "sha256": "3cca389427953c02c077c6d2666db0fb3596be62836009073f49b4207862d000"
      },
      "vendor/tachys/src/html/node_ref.rs": {
        "bytes": 3756,
        "sha256": "02bd9a567b2758c5ed7418974a37f61aada8f35ea5d6338e1dfadd2aedc9cf68"
      },
      "vendor/tachys/src/html/property.rs": {
        "bytes": 13744,
        "sha256": "cb875b00fdec4baee37d3e584ca0e2508fd69a53a965be919f0a072d8ab26085"
      },
      "vendor/tachys/src/html/style.rs": {
        "bytes": 23201,
        "sha256": "66a7194a21df6e30328b7a807551b1b4498d2bcbe9235c0c527e4309cc2f1c38"
      },
      "vendor/tachys/src/hydration.rs": {
        "bytes": 8449,
        "sha256": "69297b523d3c6d8c183bda6013a4d752490a61d829d667735cfd7c4d92bdc42e"
      },
      "vendor/tachys/src/lib.rs": {
        "bytes": 4832,
        "sha256": "5057effd8a812044a9eb423c5e0d10e0dc83c7419ded19d1f775f410ab390815"
      },
      "vendor/tachys/src/mathml/mod.rs": {
        "bytes": 5257,
        "sha256": "2c41a09b6b601c04f3e8d63b18ca2164e416810dbc848986af89296db1d76311"
      },
      "vendor/tachys/src/oco.rs": {
        "bytes": 9680,
        "sha256": "a97ceb2cb31f08350afad6f5953dfdf02be4ad2ca1f5d3ab41c63995117c838f"
      },
      "vendor/tachys/src/reactive_graph/bind.rs": {
        "bytes": 17447,
        "sha256": "491aced263b5361ac73c38ff5f0be25601762290f0d2362c740d80671f6a3c3d"
      },
      "vendor/tachys/src/reactive_graph/class.rs": {
        "bytes": 30262,
        "sha256": "22bdbe51c236530ba89b9f3d010e978be7c8ed70d0696738daa9296a82001e58"
      },
      "vendor/tachys/src/reactive_graph/inner_html.rs": {
        "bytes": 8408,
        "sha256": "fabbd517682ad7d32d329098b37a3a1dad011e7ccbb2cf38856b604a667d5f4b"
      },
      "vendor/tachys/src/reactive_graph/mod.rs": {
        "bytes": 28353,
        "sha256": "7a554761eea16aaede31c5c4dd7de999907551d541988c100e78f1f5b101bf97"
      },
      "vendor/tachys/src/reactive_graph/node_ref.rs": {
        "bytes": 3948,
        "sha256": "4a4506ec573f07831af53320767169a625b2a0176de7e8d50eda05552ac5d643"
      },
      "vendor/tachys/src/reactive_graph/owned.rs": {
        "bytes": 6207,
        "sha256": "d37a0b75f7f9c18a349c34a8cc3e9742a56821548b68dbd04b411aa589e40565"
      },
      "vendor/tachys/src/reactive_graph/property.rs": {
        "bytes": 7625,
        "sha256": "fece1682687cdd58f4db9d3a5c77bba0f5d62e930b181fcfaf95f4e482391c58"
      },
      "vendor/tachys/src/reactive_graph/style.rs": {
        "bytes": 16212,
        "sha256": "78f46b2b89e3a869d78d61616f1c32c2252f4ccc67162cf0b9c4c46488ee82d6"
      },
      "vendor/tachys/src/reactive_graph/suspense.rs": {
        "bytes": 16193,
        "sha256": "2cbbde7f57d7bd95ba8597cd56f2cf63108a5bebfd24181da647cf033a42596c"
      },
      "vendor/tachys/src/renderer/dom.rs": {
        "bytes": 23925,
        "sha256": "b008f934a062d9f79f66750cfd1301c5a1e24ea561412e0e91aaeee68a23b6b2"
      },
      "vendor/tachys/src/renderer/mock_dom.rs": {
        "bytes": 21017,
        "sha256": "92f4be9605fc4fa16199a1f2d7a678131251996f41034c46dd3bc7730c7bffcd"
      },
      "vendor/tachys/src/renderer/mod.rs": {
        "bytes": 8219,
        "sha256": "c26f5358538c4d8a97fad12efc00802e2baf34c497cc75c84d8269f76007a589"
      },
      "vendor/tachys/src/renderer/sledgehammer.rs": {
        "bytes": 16650,
        "sha256": "6cc2cd4827179afed1bd32f1be22d276f54f3ee34671f291cc5a1cf98b4570a9"
      },
      "vendor/tachys/src/ssr/mod.rs": {
        "bytes": 26025,
        "sha256": "ba75667214a373cd29d634e4497e9c614cbb203355531192a7e60a5f365d8cfb"
      },
      "vendor/tachys/src/svg/mod.rs": {
        "bytes": 8168,
        "sha256": "bbc73701dd8937e77144c981dc55c56ccabada52cdf5af6229fef72b60b43223"
      },
      "vendor/tachys/src/view/add_attr.rs": {
        "bytes": 1370,
        "sha256": "1709ecc464a41b53c162a714b333e7cd123c4a9601641d4f238940bf7734657c"
      },
      "vendor/tachys/src/view/any_view.rs": {
        "bytes": 25596,
        "sha256": "b134485ccaeab618dfc1f529a7b43472e9deb8da991a117d680da176fe008b87"
      },
      "vendor/tachys/src/view/either.rs": {
        "bytes": 30720,
        "sha256": "8e819861ceba6936c78902110a244d0ec50246898e695f4f60a149d951b3c9fe"
      },
      "vendor/tachys/src/view/error_boundary.rs": {
        "bytes": 7188,
        "sha256": "b972d8ec6d2298c29c0f330ff41c05a9cb1a37b03c211ffd4fbe6a3f98f1c8c6"
      },
      "vendor/tachys/src/view/fragment.rs": {
        "bytes": 3562,
        "sha256": "b81b0183c5626d2a4b27b35215f7017f9c1cb5d6220de0dad2ae0e0eff28c09b"
      },
      "vendor/tachys/src/view/iterators.rs": {
        "bytes": 22542,
        "sha256": "4be4ef1cc4a280e93dc1c8971ea98be03d5c84dd81b4eef59fa1a50b22687119"
      },
      "vendor/tachys/src/view/keyed.rs": {
        "bytes": 28614,
        "sha256": "61b747ed56686ddd2d74f309cb7635ff9394bb994d090a8650516a0bfb76ff0a"
      },
      "vendor/tachys/src/view/mod.rs": {
        "bytes": 16722,
        "sha256": "a34c57998dec7797159e2f921e7bbbe714ab964f06344954b056bc793adb6bca"
      },
      "vendor/tachys/src/view/primitives.rs": {
        "bytes": 5985,
        "sha256": "c1f8b8536f3622c9ec60b501b65a8e5d0ec3c6de997a26dc20b626df6505a9dd"
      },
      "vendor/tachys/src/view/static_types.rs": {
        "bytes": 7321,
        "sha256": "ee195065be138dcdba443bc10d22e89f10b9ee016bcd843302a17e00ab21adae"
      },
      "vendor/tachys/src/view/strings.rs": {
        "bytes": 13516,
        "sha256": "ae161a0f354d2efe22ef3530735749e13c23e8d4640fb179a137e766c5b967dd"
      },
      "vendor/tachys/src/view/template.rs": {
        "bytes": 3213,
        "sha256": "5f9f82979a2e2d0c70ea2db69645dfeb3d8963e19e916f6ddeed07abf7c2684b"
      },
      "vendor/tachys/src/view/tuples.rs": {
        "bytes": 13790,
        "sha256": "736d97ac455f6af972086ab351bdc6bfdd9d448422c93bce532c42fb6bdd9511"
      },
      "xtask/Cargo.toml": {
        "bytes": 240,
        "sha256": "e9b510609cd0582e905a81307f8fe057fa0ce3ad24bae8802d4faa043f867992"
      },
      "xtask/fixtures/workspace/Cargo.toml": {
        "bytes": 259,
        "sha256": "b9527505dd3c7186f630828f0887c9b1588adfd090a004c1e3756d5288b055cb"
      },
      "xtask/fixtures/workspace/adapter/Cargo.toml": {
        "bytes": 161,
        "sha256": "e34992e95807234061a31103b90f16b8f2a3bff2a6f4f6db23ccf2f6da0e1aac"
      },
      "xtask/fixtures/workspace/adapter/src/lib.rs": {
        "bytes": 0,
        "sha256": "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855"
      },
      "xtask/fixtures/workspace/app/Cargo.toml": {
        "bytes": 157,
        "sha256": "999594ccda018eda02109db98ba87d6a7e9b461a559643c0ee57eb008652e0db"
      },
      "xtask/fixtures/workspace/app/src/lib.rs": {
        "bytes": 0,
        "sha256": "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855"
      },
      "xtask/fixtures/workspace/core/Cargo.toml": {
        "bytes": 94,
        "sha256": "8b04821919c68b705ce44ec0186c7b8ff5cc57fd01eb2a2e63b08166dc82e1ce"
      },
      "xtask/fixtures/workspace/core/src/lib.rs": {
        "bytes": 73,
        "sha256": "e82e4072dfe49fbf49a556a3ce2bc827651b09e5e75eacf564db3b687f2d6892"
      },
      "xtask/fixtures/workspace/fake-tokio/Cargo.toml": {
        "bytes": 89,
        "sha256": "0ff1a898e9b7140f9ec06b3266304d760cb21d687ae98b2c6f49eb4ff5e8476a"
      },
      "xtask/fixtures/workspace/fake-tokio/src/lib.rs": {
        "bytes": 0,
        "sha256": "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855"
      },
      "xtask/fixtures/workspace/helper/Cargo.toml": {
        "bytes": 146,
        "sha256": "a6108698a3e82efd857b8c228b863e7848b5591a7153b1f2d2c944b9925ab074"
      },
      "xtask/fixtures/workspace/helper/src/lib.rs": {
        "bytes": 0,
        "sha256": "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855"
      },
      "xtask/fixtures/workspace/ports/Cargo.toml": {
        "bytes": 126,
        "sha256": "2b73d7eb92bcebe48ce5f357546d2451fe598302fd56045529ebd67f2ebb1b04"
      },
      "xtask/fixtures/workspace/ports/src/lib.rs": {
        "bytes": 50,
        "sha256": "809f3dd6b5d643893179f622b211f9d652988b332365f4411b8271ceda1e0537"
      },
      "xtask/fixtures/workspace/root/Cargo.toml": {
        "bytes": 224,
        "sha256": "4468d496cb708b72378ac79c97bbaac13ca4fffb48993c1622aae97f3fabd592"
      },
      "xtask/fixtures/workspace/root/src/lib.rs": {
        "bytes": 0,
        "sha256": "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855"
      },
      "xtask/fixtures/workspace/wrapper/Cargo.toml": {
        "bytes": 145,
        "sha256": "80b3cf35d4d7e00458901267187d1158f1e9af8e2c9cc913fc1ae4d527288bdc"
      },
      "xtask/fixtures/workspace/wrapper/src/lib.rs": {
        "bytes": 0,
        "sha256": "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855"
      },
      "xtask/src/checks.rs": {
        "bytes": 12943,
        "sha256": "730384f4f8cf2f14dd811ae57a074089c2eab918649fc86c4e1f9f1c7150102c"
      },
      "xtask/src/evidence.rs": {
        "bytes": 8054,
        "sha256": "d9de3f40c13e56662a9cf7cf0209bc9be4a477591130c82e3547deb9995e6227"
      },
      "xtask/src/layers.rs": {
        "bytes": 10016,
        "sha256": "6efe5ced001d3bdcf4ded78ed0b08dbcfc7358d62cdd6396f1bd5aca7cd2e1d5"
      },
      "xtask/src/lib.rs": {
        "bytes": 2340,
        "sha256": "4ed86c6454ea55ee8a61dd97478fb3cc213f90ede0b1c3e48eef2e1208853ddb"
      },
      "xtask/src/main.rs": {
        "bytes": 6517,
        "sha256": "b4cb3820e15c5c9371ae19e0c47f1cebbed6e502e68f3bc0a38c1706312d64f9"
      },
      "xtask/src/metadata.rs": {
        "bytes": 7957,
        "sha256": "5b7ee93616be4dd67ff7a0dffd1e10cd6b339fe8df71e5ebc9b545a59dd32505"
      },
      "xtask/src/mutants.rs": {
        "bytes": 7616,
        "sha256": "1e4117a0d3c91ebd5cf85d0474de1d4fe4baf7ec0ba3bd0a0a4cc2d1d1d6d582"
      },
      "xtask/src/purity.rs": {
        "bytes": 11008,
        "sha256": "7735288b18f57aa012696d3e4cf33f2fb91da370ab43ad6e72cbec9c47e0749c"
      },
      "xtask/tests/check_logs.rs": {
        "bytes": 5068,
        "sha256": "67c878352369592b7d812fb83300fb83fb9ec5f52a644e8d2c9dea23c512c431"
      },
      "xtask/tests/evidence.rs": {
        "bytes": 1571,
        "sha256": "bd6440c002d55e2d3b518ff04c190d638c1d8d6467fdde763f69a30ae3f6bdba"
      },
      "xtask/tests/gates.rs": {
        "bytes": 16303,
        "sha256": "249b1f9ef1a2c8d12bf0a9a57373a70bbe5b7bbb2abb8ac2f983464152c9c0b1"
      }
    },
    "source_tree": "9248c7bc174592566bc55360e73576f01f9a85ef"
  },
  "harness_commit": "902b1ecbc0d4baaa554659b8c4083d7db0e03554",
  "inputs": {
    "/run/media/kmosoti/data/FabricO11y/results/installation-package-build/fresh-8fb6f413179b-01-deb-a/receipt.json": "b10a4e4c2d83d8dbed7c1d6e74673fd377a83123fc1bce31fffc97e034beb9af",
    "/run/media/kmosoti/data/FabricO11y/results/packages/fresh-8fb6f413179b-01-rpm-a/receipt.json": "eadbbd217804efdeae217fe04d4800c9482cc23650942860df4d756e45ac8434",
    "/run/media/kmosoti/data/FabricO11y/results/installation-package-build/fresh-8fb6f413179b-01-deb-a/fabrico11y_0.1.0~alpha.1_amd64.deb": "8edfc7709f4b5dc3da01c00a1d8c442470298e96f8c8e502cfb14e8c9e713e92",
    "/run/media/kmosoti/data/FabricO11y/results/packages/fresh-8fb6f413179b-01-rpm-a/fabrico11y-0.1.0-0.alpha.1.x86_64.rpm": "a54f55e7bf1b2230e026b49d6b86023778a9648ae49b11c6bcb0d558db34a840"
  },
  "constructor_sha256": "6d76b3de9c688e420fb1b27f28cc52d6a384e9c63472ce66b2c09289c59e12dd",
  "payload_parser_sha256": "6bad694d2b56d7ae22967d6ddf87278dc490498098a5704c40b4ba4b8ab1e028",
  "input_validator_sha256": "3dfd336bd132fa7d904aea783c81db94f6832bea304474d86250cb2329dbec44",
  "rpm_builder_sha256": "f245284304eac4dcc0d7b585ce5446a7d921eb687602cc62c395e87d0ff4e8c5",
  "commands": [
    {
      "command": [
        "dpkg-deb",
        "-R",
        "/run/media/kmosoti/data/FabricO11y/results/installation-package-build/fresh-8fb6f413179b-01-deb-a/fabrico11y_0.1.0~alpha.1_amd64.deb",
        "/run/media/kmosoti/data/FabricO11y/scratch/owner-fixture-9546t_wk/deb"
      ],
      "exit": 0
    },
    {
      "command": [
        "dpkg-deb",
        "--root-owner-group",
        "-Zxz",
        "--build",
        "/run/media/kmosoti/data/FabricO11y/scratch/owner-fixture-9546t_wk/deb",
        "/run/media/kmosoti/data/FabricO11y/results/owner-fixture-constructor-01/fabrico11y_0.1.0~alpha.0_amd64.deb"
      ],
      "exit": 0
    },
    {
      "command": [
        "bash",
        "/run/media/kmosoti/data/FabricO11y/scratch/owner-walkthrough-harness/packaging/build-rpm.sh",
        "/run/media/kmosoti/data/FabricO11y/results/owner-fixture-constructor-01",
        "/run/media/kmosoti/data/FabricO11y/scratch/owner-fixture-9546t_wk/rpm-stage",
        "--same-code-fixture-stage"
      ],
      "exit": 0
    }
  ],
  "packages": {
    "debian": {
      "package": "/run/media/kmosoti/data/FabricO11y/results/owner-fixture-constructor-01/fabrico11y_0.1.0~alpha.0_amd64.deb",
      "sha256": "640d412f8a2dc9020b96ac9425c35906b592192bf3e20e15ff5ce9d66bd0b7b3",
      "version": "0.1.0~alpha.0",
      "payload_identity": {
        "usr/bin/fabric-node": {
          "bytes": 4247384,
          "sha256": "1352786787cc7cf353b93994e80e8f3b35b621b73afa637b51b75c8288608809"
        },
        "usr/bin/fabric-server": {
          "bytes": 21084896,
          "sha256": "a0c2adb6ecc87926cb73e3504c9056d5348c01ee49f564bd53bc2ff41a142fad"
        },
        "usr/bin/fabricctl": {
          "bytes": 3867016,
          "sha256": "1eb5894744e0fbaf20f01a9dfb6549bb3f3bdcd22b4c535fd81ea217e2b3d3f3"
        },
        "usr/lib/systemd/system/fabrico11y-node.service": {
          "bytes": 1199,
          "sha256": "d07ba8ea1b7e848a6e93a00b55e213d7a8f61b8a1febd3c8364fa695efa3ac9a"
        },
        "usr/lib/systemd/system/fabrico11y-server.service": {
          "bytes": 1453,
          "sha256": "0e9b9279721f951767d10d59212e2b55908a566e88e6a37399f28a8b3be6499d"
        },
        "usr/lib/systemd/system/system-fabrico11y.slice": {
          "bytes": 317,
          "sha256": "2099e562c5a5a4d8141f6ace7c92c9ccd8ec85d06267e080bb01bf3d23646f1a"
        },
        "usr/lib/sysusers.d/fabrico11y.conf": {
          "bytes": 262,
          "sha256": "0c1e1749f08758bf219c8ff228d285aaf9365e4b600e28abab193dc245c9a490"
        },
        "usr/share/doc/fabrico11y/LICENSE": {
          "bytes": 11358,
          "sha256": "cfc7749b96f63bd31c3c42b5c471bf756814053e847c10f3eb003417bc523d30"
        },
        "usr/share/doc/fabrico11y/NOTICE": {
          "bytes": 99,
          "sha256": "87ca51615695458238812b8f83d40e3e32708af779da3a075c6bce28686dbd06"
        },
        "usr/share/doc/fabrico11y/THIRD-PARTY-NOTICES.json": {
          "bytes": 128216,
          "sha256": "7b913d51a4388a637a664fe25d77c9ec6c8b37c1d77becf19f69d678fad44a51"
        },
        "usr/share/doc/fabrico11y/examples/access.conf.example": {
          "bytes": 502,
          "sha256": "648fb80a3e69ff25e2b62f7c6af40a15d278ebb4f77358b8cdd70c84ff1077c5"
        },
        "usr/share/doc/fabrico11y/examples/node.conf.example": {
          "bytes": 1480,
          "sha256": "4fe30d59582bd7027b19fd11a6ef64d54dda12c0f1a2d36c9dd579b6b6ec41a6"
        },
        "usr/share/doc/fabrico11y/examples/server.conf.example": {
          "bytes": 1475,
          "sha256": "1216111f4dc0ba597aa65a895d8cecc46aba1572fc80c4acb17c56afca589434"
        },
        "usr/share/doc/fabrico11y/licenses/ahash-0.8.12/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/ahash-0.8.12/LICENSE-MIT": {
          "bytes": 1057,
          "sha256": "0444c6991eead6822f7b9102e654448d51624431119546492e8b231db42c48bb"
        },
        "usr/share/doc/fabrico11y/licenses/aho-corasick-1.1.5/COPYING": {
          "bytes": 126,
          "sha256": "01c266bced4a434da0051174d6bee16a4c82cf634e2679b6155d40d75012390f"
        },
        "usr/share/doc/fabrico11y/licenses/aho-corasick-1.1.5/LICENSE-MIT": {
          "bytes": 1081,
          "sha256": "0f96a83840e146e43c0ec96a22ec1f392e0680e6c1226e6f3ba87e0740af850f"
        },
        "usr/share/doc/fabrico11y/licenses/android_system_properties-0.1.6/LICENSE-APACHE": {
          "bytes": 554,
          "sha256": "216486f29671a4262efe32af6d84a75bef398127f8c5f369b5c8305983887a06"
        },
        "usr/share/doc/fabrico11y/licenses/android_system_properties-0.1.6/LICENSE-MIT": {
          "bytes": 1080,
          "sha256": "80f275e90d799911ed3830a7f242a2ef5a4ade2092fe0aa07bfb2d2cf2f2b95e"
        },
        "usr/share/doc/fabrico11y/licenses/any_spawner-0.3.0/LICENSE": {
          "bytes": 1070,
          "sha256": "76356e713a0d1ea0bde549f4236b01c750100ab31790019843faa5aec449310f"
        },
        "usr/share/doc/fabrico11y/licenses/anyhow-1.0.104/LICENSE-APACHE": {
          "bytes": 9723,
          "sha256": "62c7a1e35f56406896d7aa7ca52d0cc0d272ac022b5d2796e7d6905db8a3636a"
        },
        "usr/share/doc/fabrico11y/licenses/anyhow-1.0.104/LICENSE-MIT": {
          "bytes": 1023,
          "sha256": "23f18e03dc49df91622fe2a76176497404e46ced8a715d9d2b67a7446571cca3"
        },
        "usr/share/doc/fabrico11y/licenses/arc-swap-1.9.2/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/arc-swap-1.9.2/LICENSE-MIT": {
          "bytes": 1063,
          "sha256": "ff3f1cd12af8866d9bde961d6cc40df774cd131d484de31d3170c4b02b21a7b5"
        },
        "usr/share/doc/fabrico11y/licenses/arrow-array-60.0.0/LICENSE-MIT": {
          "bytes": 1077,
          "sha256": "a01a418b6ffb1de8f4c3814e386b35e1a93a14529b68f17d286550f355b298e1"
        },
        "usr/share/doc/fabrico11y/licenses/arrow-array-60.0.0/LICENSE.txt": {
          "bytes": 11358,
          "sha256": "cfc7749b96f63bd31c3c42b5c471bf756814053e847c10f3eb003417bc523d30"
        },
        "usr/share/doc/fabrico11y/licenses/arrow-array-60.0.0/NOTICE.txt": {
          "bytes": 470,
          "sha256": "e5b198d7f809311723889814d99a92f808c69e89a847efa7a7b65270f5fdeae6"
        },
        "usr/share/doc/fabrico11y/licenses/arrow-buffer-60.0.0/LICENSE.txt": {
          "bytes": 11358,
          "sha256": "cfc7749b96f63bd31c3c42b5c471bf756814053e847c10f3eb003417bc523d30"
        },
        "usr/share/doc/fabrico11y/licenses/arrow-buffer-60.0.0/NOTICE.txt": {
          "bytes": 470,
          "sha256": "e5b198d7f809311723889814d99a92f808c69e89a847efa7a7b65270f5fdeae6"
        },
        "usr/share/doc/fabrico11y/licenses/arrow-cmp-60.0.0/LICENSE.txt": {
          "bytes": 11358,
          "sha256": "cfc7749b96f63bd31c3c42b5c471bf756814053e847c10f3eb003417bc523d30"
        },
        "usr/share/doc/fabrico11y/licenses/arrow-cmp-60.0.0/NOTICE.txt": {
          "bytes": 470,
          "sha256": "e5b198d7f809311723889814d99a92f808c69e89a847efa7a7b65270f5fdeae6"
        },
        "usr/share/doc/fabrico11y/licenses/arrow-data-60.0.0/LICENSE.txt": {
          "bytes": 11358,
          "sha256": "cfc7749b96f63bd31c3c42b5c471bf756814053e847c10f3eb003417bc523d30"
        },
        "usr/share/doc/fabrico11y/licenses/arrow-data-60.0.0/NOTICE.txt": {
          "bytes": 470,
          "sha256": "e5b198d7f809311723889814d99a92f808c69e89a847efa7a7b65270f5fdeae6"
        },
        "usr/share/doc/fabrico11y/licenses/arrow-ipc-60.0.0/LICENSE.txt": {
          "bytes": 11358,
          "sha256": "cfc7749b96f63bd31c3c42b5c471bf756814053e847c10f3eb003417bc523d30"
        },
        "usr/share/doc/fabrico11y/licenses/arrow-ipc-60.0.0/NOTICE.txt": {
          "bytes": 470,
          "sha256": "e5b198d7f809311723889814d99a92f808c69e89a847efa7a7b65270f5fdeae6"
        },
        "usr/share/doc/fabrico11y/licenses/arrow-schema-60.0.0/LICENSE.txt": {
          "bytes": 11358,
          "sha256": "cfc7749b96f63bd31c3c42b5c471bf756814053e847c10f3eb003417bc523d30"
        },
        "usr/share/doc/fabrico11y/licenses/arrow-schema-60.0.0/NOTICE.txt": {
          "bytes": 470,
          "sha256": "e5b198d7f809311723889814d99a92f808c69e89a847efa7a7b65270f5fdeae6"
        },
        "usr/share/doc/fabrico11y/licenses/arrow-select-60.0.0/LICENSE.txt": {
          "bytes": 11358,
          "sha256": "cfc7749b96f63bd31c3c42b5c471bf756814053e847c10f3eb003417bc523d30"
        },
        "usr/share/doc/fabrico11y/licenses/arrow-select-60.0.0/NOTICE.txt": {
          "bytes": 470,
          "sha256": "e5b198d7f809311723889814d99a92f808c69e89a847efa7a7b65270f5fdeae6"
        },
        "usr/share/doc/fabrico11y/licenses/asn1-rs-0.6.2/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/asn1-rs-0.6.2/LICENSE-MIT": {
          "bytes": 1060,
          "sha256": "a5c61b93b6ee1d104af9920cf020ff3c7efe818e31fe562c72261847a728f513"
        },
        "usr/share/doc/fabrico11y/licenses/asn1-rs-derive-0.5.1/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/asn1-rs-derive-0.5.1/LICENSE-MIT": {
          "bytes": 1060,
          "sha256": "a5c61b93b6ee1d104af9920cf020ff3c7efe818e31fe562c72261847a728f513"
        },
        "usr/share/doc/fabrico11y/licenses/asn1-rs-impl-0.2.0/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/asn1-rs-impl-0.2.0/LICENSE-MIT": {
          "bytes": 1060,
          "sha256": "a5c61b93b6ee1d104af9920cf020ff3c7efe818e31fe562c72261847a728f513"
        },
        "usr/share/doc/fabrico11y/licenses/async-lock-3.4.2/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/async-lock-3.4.2/LICENSE-MIT": {
          "bytes": 1023,
          "sha256": "23f18e03dc49df91622fe2a76176497404e46ced8a715d9d2b67a7446571cca3"
        },
        "usr/share/doc/fabrico11y/licenses/async-once-cell-0.5.4/LICENSE-APACHE": {
          "bytes": 11346,
          "sha256": "a3d8a0b4ea35032bd797f720a6517f3e474907bf3b61d8ab4c6c0cc032fcca22"
        },
        "usr/share/doc/fabrico11y/licenses/async-once-cell-0.5.4/LICENSE-MIT": {
          "bytes": 1059,
          "sha256": "7363f4dac3b0210638c3b327027e2e30cb87a51d3cf8dd296b4b6bf7a0d34673"
        },
        "usr/share/doc/fabrico11y/licenses/async-trait-0.1.92/LICENSE-APACHE": {
          "bytes": 9723,
          "sha256": "62c7a1e35f56406896d7aa7ca52d0cc0d272ac022b5d2796e7d6905db8a3636a"
        },
        "usr/share/doc/fabrico11y/licenses/async-trait-0.1.92/LICENSE-MIT": {
          "bytes": 1023,
          "sha256": "23f18e03dc49df91622fe2a76176497404e46ced8a715d9d2b67a7446571cca3"
        },
        "usr/share/doc/fabrico11y/licenses/atomic-waker-1.1.2/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/atomic-waker-1.1.2/LICENSE-MIT": {
          "bytes": 1023,
          "sha256": "23f18e03dc49df91622fe2a76176497404e46ced8a715d9d2b67a7446571cca3"
        },
        "usr/share/doc/fabrico11y/licenses/atomic-waker-1.1.2/LICENSE-THIRD-PARTY": {
          "bytes": 1849,
          "sha256": "6226d0632e2e1a80c23597e964da9812ae193c535fe058154afb034e94167aa5"
        },
        "usr/share/doc/fabrico11y/licenses/attribute-derive-0.11.0/LICENSE-APACHE": {
          "bytes": 11357,
          "sha256": "abf8f3253498c07abb340315b01c73c2151f9f2a5622ea0b44bd8cadfa34072a"
        },
        "usr/share/doc/fabrico11y/licenses/attribute-derive-0.11.0/LICENSE-MIT": {
          "bytes": 1075,
          "sha256": "562c625100a5ee635f35de5908c206b7d8783e4dcd10ede1c90e4c0e7dddfe5f"
        },
        "usr/share/doc/fabrico11y/licenses/attribute-derive-macro-0.11.0/LICENSE": {
          "bytes": 1075,
          "sha256": "7b273685779bddaafd4c83040dc25fe8c747b73d21f894741df9065609abdff9"
        },
        "usr/share/doc/fabrico11y/licenses/autocfg-1.5.1/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/autocfg-1.5.1/LICENSE-MIT": {
          "bytes": 1054,
          "sha256": "27995d58ad5c1145c1a8cd86244ce844886958a35eb2b78c6b772748669999ac"
        },
        "usr/share/doc/fabrico11y/licenses/axum-0.8.9/LICENSE": {
          "bytes": 1061,
          "sha256": "6a13bc24a100a6812f053879ec51b126b103af7cda6dbf48c4188722da44da9f"
        },
        "usr/share/doc/fabrico11y/licenses/axum-core-0.5.6/LICENSE": {
          "bytes": 1080,
          "sha256": "008c87afcd2e626eaf564093250bed06dd7efb5732113264bba3dda8f1c556a1"
        },
        "usr/share/doc/fabrico11y/licenses/axum-server-0.8.0/LICENSE": {
          "bytes": 1064,
          "sha256": "ab743bd126625ce52db59a09cc55931a68f0fd57fb1cf3355743cb5199f6cb8d"
        },
        "usr/share/doc/fabrico11y/licenses/base16-0.2.1/LICENSE-CC0": {
          "bytes": 7048,
          "sha256": "a2010f343487d3f7618affe54f789f5487602331c0a8d03f49e9a7c547cf0499"
        },
        "usr/share/doc/fabrico11y/licenses/base64-0.21.7/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/base64-0.21.7/LICENSE-MIT": {
          "bytes": 1076,
          "sha256": "0dd882e53de11566d50f8e8e2d5a651bcf3fabee4987d70f306233cf39094ba7"
        },
        "usr/share/doc/fabrico11y/licenses/base64-0.22.1/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/base64-0.22.1/LICENSE-MIT": {
          "bytes": 1076,
          "sha256": "0dd882e53de11566d50f8e8e2d5a651bcf3fabee4987d70f306233cf39094ba7"
        },
        "usr/share/doc/fabrico11y/licenses/base64-0.23.1/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/base64-0.23.1/LICENSE-MIT": {
          "bytes": 1093,
          "sha256": "ab499c75a0f0da8e0fe83bf9ba3a27e5c39705310f07107c6c66b69958d2401c"
        },
        "usr/share/doc/fabrico11y/licenses/base64urlsafedata-0.5.5/LICENSE.md": {
          "bytes": 16727,
          "sha256": "32ee9dbf6196874fc9d406c54a888a6c4cbb9aa4a7f35b46befeaff43a78fe85"
        },
        "usr/share/doc/fabrico11y/licenses/bit-set-0.8.0/LICENSE-APACHE": {
          "bytes": 10850,
          "sha256": "8173d5c29b4f956d532781d2b86e4e30f83e6b7878dce18c919451d6ba707c90"
        },
        "usr/share/doc/fabrico11y/licenses/bit-set-0.8.0/LICENSE-MIT": {
          "bytes": 1071,
          "sha256": "f51ac2c59a222f7476ce507ca879960e2b64ea64bb2786eefdbeb7b0b538d1b7"
        },
        "usr/share/doc/fabrico11y/licenses/bit-vec-0.8.0/LICENSE-APACHE": {
          "bytes": 10850,
          "sha256": "8173d5c29b4f956d532781d2b86e4e30f83e6b7878dce18c919451d6ba707c90"
        },
        "usr/share/doc/fabrico11y/licenses/bit-vec-0.8.0/LICENSE-MIT": {
          "bytes": 1071,
          "sha256": "f51ac2c59a222f7476ce507ca879960e2b64ea64bb2786eefdbeb7b0b538d1b7"
        },
        "usr/share/doc/fabrico11y/licenses/bitflags-2.13.2/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/bitflags-2.13.2/LICENSE-MIT": {
          "bytes": 1071,
          "sha256": "6485b8ed310d3f0340bf1ad1f47645069ce4069dcc6bb46c7d5c6faf41de1fdb"
        },
        "usr/share/doc/fabrico11y/licenses/block-buffer-0.10.4/LICENSE-APACHE": {
          "bytes": 10849,
          "sha256": "a9040321c3712d8fd0b09cf52b17445de04a23a10165049ae187cd39e5c86be5"
        },
        "usr/share/doc/fabrico11y/licenses/block-buffer-0.10.4/LICENSE-MIT": {
          "bytes": 1082,
          "sha256": "d5c22aa3118d240e877ad41c5d9fa232f9c77d757d4aac0c2f943afc0a95e0ef"
        },
        "usr/share/doc/fabrico11y/licenses/bumpalo-3.20.3/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/bumpalo-3.20.3/LICENSE-MIT": {
          "bytes": 1059,
          "sha256": "65f94e99ddaf4f5d1782a6dae23f35d4293a9a01444a13135a6887017d353cee"
        },
        "usr/share/doc/fabrico11y/licenses/bytes-1.11.1/LICENSE": {
          "bytes": 1055,
          "sha256": "45f522cacecb1023856e46df79ca625dfc550c94910078bd8aec6e02880b3d42"
        },
        "usr/share/doc/fabrico11y/licenses/camino-1.2.6/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/camino-1.2.6/LICENSE-MIT": {
          "bytes": 1023,
          "sha256": "23f18e03dc49df91622fe2a76176497404e46ced8a715d9d2b67a7446571cca3"
        },
        "usr/share/doc/fabrico11y/licenses/cc-1.5.1/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/cc-1.5.1/LICENSE-MIT": {
          "bytes": 1057,
          "sha256": "378f5840b258e2779c39418f3f2d7b2ba96f1c7917dd6be0713f88305dbda397"
        },
        "usr/share/doc/fabrico11y/licenses/cfg-if-1.0.5/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/cfg-if-1.0.5/LICENSE-MIT": {
          "bytes": 1057,
          "sha256": "378f5840b258e2779c39418f3f2d7b2ba96f1c7917dd6be0713f88305dbda397"
        },
        "usr/share/doc/fabrico11y/licenses/chrono-0.4.45/LICENSE.txt": {
          "bytes": 12307,
          "sha256": "946c9835d8034d24404f8cfec5f4654cee5dad17e944afc3d06d742cf2882831"
        },
        "usr/share/doc/fabrico11y/licenses/codee-0.3.5/LICENSE-APACHE": {
          "bytes": 10173,
          "sha256": "a6cba85bc92e0cff7a450b1d873c0eaa2e9fc96bf472df0247a26bec77bf3ff9"
        },
        "usr/share/doc/fabrico11y/licenses/codee-0.3.5/LICENSE-MIT": {
          "bytes": 1067,
          "sha256": "a0e276c5bf7951963b7cced39f579d07c2c03d7a88681ca42bdaaa9c9bd5e2dd"
        },
        "usr/share/doc/fabrico11y/licenses/collection_literals-1.0.3/LICENSE": {
          "bytes": 1075,
          "sha256": "4db045835f216d50e0ac5bc3742ddd91756257a8c96578f9f98545d58a1237df"
        },
        "usr/share/doc/fabrico11y/licenses/config-0.15.27/LICENSE-APACHE": {
          "bytes": 11349,
          "sha256": "249fdb6694467dd615b259f7ddde07be3f8ae5a72cecebb0e24f6629af4215fe"
        },
        "usr/share/doc/fabrico11y/licenses/config-0.15.27/LICENSE-MIT": {
          "bytes": 1062,
          "sha256": "6efb0476a1cc085077ed49357026d8c173bf33017278ef440f222fb9cbcb66e6"
        },
        "usr/share/doc/fabrico11y/licenses/const-random-0.1.18/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/const-random-0.1.18/LICENSE-MIT": {
          "bytes": 1060,
          "sha256": "ff8f68cb076caf8cefe7a6430d4ac086ce6af2ca8ce2c4e5a2004d4552ef52a2"
        },
        "usr/share/doc/fabrico11y/licenses/const-random-macro-0.1.16/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/const-random-macro-0.1.16/LICENSE-MIT": {
          "bytes": 1060,
          "sha256": "ff8f68cb076caf8cefe7a6430d4ac086ce6af2ca8ce2c4e5a2004d4552ef52a2"
        },
        "usr/share/doc/fabrico11y/licenses/const-str-1.1.0/LICENSE": {
          "bytes": 1068,
          "sha256": "be6088202447fafda206eda287b58482084aed50d19d6fb4af3b76ee610dd09a"
        },
        "usr/share/doc/fabrico11y/licenses/const_format-0.2.36/LICENSE-ZLIB.md": {
          "bytes": 855,
          "sha256": "c1e018d60dd011b335b5280b919bd3a75dbba81c6fbe24e2fc90cb235bdb6883"
        },
        "usr/share/doc/fabrico11y/licenses/const_format_proc_macros-0.2.34/LICENSE-ZLIB.md": {
          "bytes": 855,
          "sha256": "c1e018d60dd011b335b5280b919bd3a75dbba81c6fbe24e2fc90cb235bdb6883"
        },
        "usr/share/doc/fabrico11y/licenses/const_str_slice_concat-0.1.0/LICENSE": {
          "bytes": 1070,
          "sha256": "76356e713a0d1ea0bde549f4236b01c750100ab31790019843faa5aec449310f"
        },
        "usr/share/doc/fabrico11y/licenses/convert_case-0.11.0/LICENSE": {
          "bytes": 1062,
          "sha256": "aed7b1758e35afa0cd0fde059d61950747ca11cd0e5e169cb21c11608daed772"
        },
        "usr/share/doc/fabrico11y/licenses/convert_case-0.6.0/LICENSE": {
          "bytes": 1069,
          "sha256": "797087750c4103075e96bb7a60202a040812f8679ae2f7263148a1cc0b298d28"
        },
        "usr/share/doc/fabrico11y/licenses/convert_case_extras-0.2.0/STANDARD-TERMS-MIT": {
          "bytes": 1023,
          "sha256": "f9c4c77baa3828004ee54b8a4f2db2e88ed44a6237a493965bf551fac0fcb62d"
        },
        "usr/share/doc/fabrico11y/licenses/core-foundation-sys-0.8.7/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/core-foundation-sys-0.8.7/LICENSE-MIT": {
          "bytes": 1067,
          "sha256": "62065228e42caebca7e7d7db1204cbb867033de5982ca4009928915e4095f3a3"
        },
        "usr/share/doc/fabrico11y/licenses/cpufeatures-0.2.17/LICENSE-APACHE": {
          "bytes": 10849,
          "sha256": "a9040321c3712d8fd0b09cf52b17445de04a23a10165049ae187cd39e5c86be5"
        },
        "usr/share/doc/fabrico11y/licenses/cpufeatures-0.2.17/LICENSE-MIT": {
          "bytes": 1082,
          "sha256": "ae9baa7beea910273c2f384c2a6b721fb7bd02bda3436074a1072e4ee689f985"
        },
        "usr/share/doc/fabrico11y/licenses/crc32fast-1.5.2/LICENSE-APACHE": {
          "bytes": 11358,
          "sha256": "c6596eb7be8581c18be736c846fb9173b69eccf6ef94c5135893ec56bd92ba08"
        },
        "usr/share/doc/fabrico11y/licenses/crc32fast-1.5.2/LICENSE-MIT": {
          "bytes": 1097,
          "sha256": "61d383b05b87d78f94d2937e2580cce47226d17823c0430fbcad09596537efcf"
        },
        "usr/share/doc/fabrico11y/licenses/crunchy-0.2.4/LICENSE": {
          "bytes": 1082,
          "sha256": "3eab77734a181b2a2e8418af9004f960f715f04aac4d76a26cf774f63a7b13d1"
        },
        "usr/share/doc/fabrico11y/licenses/crypto-common-0.1.7/LICENSE-APACHE": {
          "bytes": 10849,
          "sha256": "a9040321c3712d8fd0b09cf52b17445de04a23a10165049ae187cd39e5c86be5"
        },
        "usr/share/doc/fabrico11y/licenses/crypto-common-0.1.7/LICENSE-MIT": {
          "bytes": 1065,
          "sha256": "3521672491a3479422d5fe1aca6645dd2984090f85da6e5205abfb18fb7a6897"
        },
        "usr/share/doc/fabrico11y/licenses/data-encoding-2.11.1/LICENSE": {
          "bytes": 1121,
          "sha256": "b68ad1a3367b825447089e1f8d6829b97f47a89eb78d2f4ebaef4672f5606186"
        },
        "usr/share/doc/fabrico11y/licenses/der-parser-9.0.0/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/der-parser-9.0.0/LICENSE-MIT": {
          "bytes": 1060,
          "sha256": "a5c61b93b6ee1d104af9920cf020ff3c7efe818e31fe562c72261847a728f513"
        },
        "usr/share/doc/fabrico11y/licenses/deranged-0.5.8/LICENSE-Apache": {
          "bytes": 11349,
          "sha256": "edd65bdd88957a205c47d53fa499eed8865a70320f0f03f6391668cb304ea376"
        },
        "usr/share/doc/fabrico11y/licenses/deranged-0.5.8/LICENSE-MIT": {
          "bytes": 1062,
          "sha256": "231c837c45eb53f108fb48929e488965bc4fcc14e9ea21d35f50e6b99d98685b"
        },
        "usr/share/doc/fabrico11y/licenses/derive-where-1.7.0/LICENSE-APACHE": {
          "bytes": 11358,
          "sha256": "cfc7749b96f63bd31c3c42b5c471bf756814053e847c10f3eb003417bc523d30"
        },
        "usr/share/doc/fabrico11y/licenses/derive-where-1.7.0/LICENSE-MIT": {
          "bytes": 1075,
          "sha256": "937230c05b5673fe216dda49dfc7c96591c63d0ea4c029e3e1b84aef3a45cbfd"
        },
        "usr/share/doc/fabrico11y/licenses/digest-0.10.7/LICENSE-APACHE": {
          "bytes": 10849,
          "sha256": "a9040321c3712d8fd0b09cf52b17445de04a23a10165049ae187cd39e5c86be5"
        },
        "usr/share/doc/fabrico11y/licenses/digest-0.10.7/LICENSE-MIT": {
          "bytes": 1057,
          "sha256": "9e0dfd2dd4173a530e238cb6adb37aa78c34c6bc7444e0e10c1ab5d8881f63ba"
        },
        "usr/share/doc/fabrico11y/licenses/displaydoc-0.2.7/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/displaydoc-0.2.7/LICENSE-MIT": {
          "bytes": 1023,
          "sha256": "23f18e03dc49df91622fe2a76176497404e46ced8a715d9d2b67a7446571cca3"
        },
        "usr/share/doc/fabrico11y/licenses/drain_filter_polyfill-0.1.3/STANDARD-TERMS-Apache-2.0": {
          "bytes": 11358,
          "sha256": "cfc7749b96f63bd31c3c42b5c471bf756814053e847c10f3eb003417bc523d30"
        },
        "usr/share/doc/fabrico11y/licenses/either-1.18.0/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/either-1.18.0/LICENSE-MIT": {
          "bytes": 1043,
          "sha256": "7576269ea71f767b99297934c0b2367532690f8c4badc695edf8e04ab6a1e545"
        },
        "usr/share/doc/fabrico11y/licenses/either_of-0.1.9/LICENSE": {
          "bytes": 1070,
          "sha256": "76356e713a0d1ea0bde549f4236b01c750100ab31790019843faa5aec449310f"
        },
        "usr/share/doc/fabrico11y/licenses/equivalent-1.0.2/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/equivalent-1.0.2/LICENSE-MIT": {
          "bytes": 1049,
          "sha256": "7365cc8878a1d7ce155a58c4ca09c3d7a6be413efa5334a80ea842912b669349"
        },
        "usr/share/doc/fabrico11y/licenses/erased-0.1.2/STANDARD-TERMS-MIT": {
          "bytes": 1023,
          "sha256": "f9c4c77baa3828004ee54b8a4f2db2e88ed44a6237a493965bf551fac0fcb62d"
        },
        "usr/share/doc/fabrico11y/licenses/errno-0.3.14/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/errno-0.3.14/LICENSE-MIT": {
          "bytes": 1054,
          "sha256": "8764a597675778ddfd4e25f81b08a05dbcf089ac05662df7613fe67f150e3aa2"
        },
        "usr/share/doc/fabrico11y/licenses/event-listener-5.4.2/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/event-listener-5.4.2/LICENSE-MIT": {
          "bytes": 1023,
          "sha256": "23f18e03dc49df91622fe2a76176497404e46ced8a715d9d2b67a7446571cca3"
        },
        "usr/share/doc/fabrico11y/licenses/event-listener-strategy-0.5.4/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/event-listener-strategy-0.5.4/LICENSE-MIT": {
          "bytes": 1023,
          "sha256": "23f18e03dc49df91622fe2a76176497404e46ced8a715d9d2b67a7446571cca3"
        },
        "usr/share/doc/fabrico11y/licenses/fastrand-2.5.0/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/fastrand-2.5.0/LICENSE-MIT": {
          "bytes": 1023,
          "sha256": "23f18e03dc49df91622fe2a76176497404e46ced8a715d9d2b67a7446571cca3"
        },
        "usr/share/doc/fabrico11y/licenses/find-msvc-tools-0.1.14/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/find-msvc-tools-0.1.14/LICENSE-MIT": {
          "bytes": 1057,
          "sha256": "378f5840b258e2779c39418f3f2d7b2ba96f1c7917dd6be0713f88305dbda397"
        },
        "usr/share/doc/fabrico11y/licenses/flatbuffers-25.12.19/LICENSE": {
          "bytes": 11358,
          "sha256": "cfc7749b96f63bd31c3c42b5c471bf756814053e847c10f3eb003417bc523d30"
        },
        "usr/share/doc/fabrico11y/licenses/fnv-1.0.7/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/fnv-1.0.7/LICENSE-MIT": {
          "bytes": 1056,
          "sha256": "65fdb6c76cd61612070c066eec9ecdb30ee74fb27859d0d9af58b9f499fd0c3e"
        },
        "usr/share/doc/fabrico11y/licenses/foreign-types-0.3.2/LICENSE-APACHE": {
          "bytes": 11358,
          "sha256": "c6596eb7be8581c18be736c846fb9173b69eccf6ef94c5135893ec56bd92ba08"
        },
        "usr/share/doc/fabrico11y/licenses/foreign-types-0.3.2/LICENSE-MIT": {
          "bytes": 1072,
          "sha256": "333ea3aaa3cadb819f4acd9f9153f9feee060a995ca8710f32bc5bd9a4b91734"
        },
        "usr/share/doc/fabrico11y/licenses/foreign-types-shared-0.1.1/LICENSE-APACHE": {
          "bytes": 11358,
          "sha256": "c6596eb7be8581c18be736c846fb9173b69eccf6ef94c5135893ec56bd92ba08"
        },
        "usr/share/doc/fabrico11y/licenses/foreign-types-shared-0.1.1/LICENSE-MIT": {
          "bytes": 1072,
          "sha256": "333ea3aaa3cadb819f4acd9f9153f9feee060a995ca8710f32bc5bd9a4b91734"
        },
        "usr/share/doc/fabrico11y/licenses/form_urlencoded-1.2.2/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/form_urlencoded-1.2.2/LICENSE-MIT": {
          "bytes": 1072,
          "sha256": "20c7855c364d57ea4c97889a5e8d98470a9952dade37bd9248b9a54431670e5e"
        },
        "usr/share/doc/fabrico11y/licenses/fs-err-3.1.3/LICENSE-APACHE": {
          "bytes": 11048,
          "sha256": "7cfd738c53d61c79f07e348f622bf7707c9084237054d37fbe07788a75f5881c"
        },
        "usr/share/doc/fabrico11y/licenses/fs-err-3.1.3/LICENSE-MIT": {
          "bytes": 1046,
          "sha256": "36516aefdc84c5d5a1e7485425913a22dbda69eb1930c5e84d6ae4972b5194b9"
        },
        "usr/share/doc/fabrico11y/licenses/futures-0.3.34/LICENSE-APACHE": {
          "bytes": 10874,
          "sha256": "275c491d6d1160553c32fd6127061d7f9606c3ea25abfad6ca3f6ed088785427"
        },
        "usr/share/doc/fabrico11y/licenses/futures-0.3.34/LICENSE-MIT": {
          "bytes": 1094,
          "sha256": "6652c868f35dfe5e8ef636810a4e576b9d663f3a17fb0f5613ad73583e1b88fd"
        },
        "usr/share/doc/fabrico11y/licenses/futures-channel-0.3.34/LICENSE-APACHE": {
          "bytes": 10874,
          "sha256": "275c491d6d1160553c32fd6127061d7f9606c3ea25abfad6ca3f6ed088785427"
        },
        "usr/share/doc/fabrico11y/licenses/futures-channel-0.3.34/LICENSE-MIT": {
          "bytes": 1094,
          "sha256": "6652c868f35dfe5e8ef636810a4e576b9d663f3a17fb0f5613ad73583e1b88fd"
        },
        "usr/share/doc/fabrico11y/licenses/futures-core-0.3.34/LICENSE-APACHE": {
          "bytes": 10874,
          "sha256": "275c491d6d1160553c32fd6127061d7f9606c3ea25abfad6ca3f6ed088785427"
        },
        "usr/share/doc/fabrico11y/licenses/futures-core-0.3.34/LICENSE-MIT": {
          "bytes": 1094,
          "sha256": "6652c868f35dfe5e8ef636810a4e576b9d663f3a17fb0f5613ad73583e1b88fd"
        },
        "usr/share/doc/fabrico11y/licenses/futures-executor-0.3.34/LICENSE-APACHE": {
          "bytes": 10874,
          "sha256": "275c491d6d1160553c32fd6127061d7f9606c3ea25abfad6ca3f6ed088785427"
        },
        "usr/share/doc/fabrico11y/licenses/futures-executor-0.3.34/LICENSE-MIT": {
          "bytes": 1094,
          "sha256": "6652c868f35dfe5e8ef636810a4e576b9d663f3a17fb0f5613ad73583e1b88fd"
        },
        "usr/share/doc/fabrico11y/licenses/futures-io-0.3.34/LICENSE-APACHE": {
          "bytes": 10874,
          "sha256": "275c491d6d1160553c32fd6127061d7f9606c3ea25abfad6ca3f6ed088785427"
        },
        "usr/share/doc/fabrico11y/licenses/futures-io-0.3.34/LICENSE-MIT": {
          "bytes": 1094,
          "sha256": "6652c868f35dfe5e8ef636810a4e576b9d663f3a17fb0f5613ad73583e1b88fd"
        },
        "usr/share/doc/fabrico11y/licenses/futures-macro-0.3.34/LICENSE-APACHE": {
          "bytes": 10874,
          "sha256": "275c491d6d1160553c32fd6127061d7f9606c3ea25abfad6ca3f6ed088785427"
        },
        "usr/share/doc/fabrico11y/licenses/futures-macro-0.3.34/LICENSE-MIT": {
          "bytes": 1094,
          "sha256": "6652c868f35dfe5e8ef636810a4e576b9d663f3a17fb0f5613ad73583e1b88fd"
        },
        "usr/share/doc/fabrico11y/licenses/futures-sink-0.3.34/LICENSE-APACHE": {
          "bytes": 10874,
          "sha256": "275c491d6d1160553c32fd6127061d7f9606c3ea25abfad6ca3f6ed088785427"
        },
        "usr/share/doc/fabrico11y/licenses/futures-sink-0.3.34/LICENSE-MIT": {
          "bytes": 1094,
          "sha256": "6652c868f35dfe5e8ef636810a4e576b9d663f3a17fb0f5613ad73583e1b88fd"
        },
        "usr/share/doc/fabrico11y/licenses/futures-task-0.3.34/LICENSE-APACHE": {
          "bytes": 10874,
          "sha256": "275c491d6d1160553c32fd6127061d7f9606c3ea25abfad6ca3f6ed088785427"
        },
        "usr/share/doc/fabrico11y/licenses/futures-task-0.3.34/LICENSE-MIT": {
          "bytes": 1094,
          "sha256": "6652c868f35dfe5e8ef636810a4e576b9d663f3a17fb0f5613ad73583e1b88fd"
        },
        "usr/share/doc/fabrico11y/licenses/futures-util-0.3.34/LICENSE-APACHE": {
          "bytes": 10874,
          "sha256": "275c491d6d1160553c32fd6127061d7f9606c3ea25abfad6ca3f6ed088785427"
        },
        "usr/share/doc/fabrico11y/licenses/futures-util-0.3.34/LICENSE-MIT": {
          "bytes": 1094,
          "sha256": "6652c868f35dfe5e8ef636810a4e576b9d663f3a17fb0f5613ad73583e1b88fd"
        },
        "usr/share/doc/fabrico11y/licenses/generic-array-0.14.7/LICENSE": {
          "bytes": 1107,
          "sha256": "c09aae9d3c77b531f56351a9947bc7446511d6b025b3255312d3e3442a9a7583"
        },
        "usr/share/doc/fabrico11y/licenses/getrandom-0.2.17/LICENSE-APACHE": {
          "bytes": 10849,
          "sha256": "aaff376532ea30a0cd5330b9502ad4a4c8bf769c539c87ffe78819d188a18ebf"
        },
        "usr/share/doc/fabrico11y/licenses/getrandom-0.2.17/LICENSE-MIT": {
          "bytes": 1130,
          "sha256": "42fa16951ce7f24b5a467a40e5b449a1d41e662f97ca779864f053f39e097737"
        },
        "usr/share/doc/fabrico11y/licenses/getrandom-0.3.4/LICENSE-APACHE": {
          "bytes": 10849,
          "sha256": "aaff376532ea30a0cd5330b9502ad4a4c8bf769c539c87ffe78819d188a18ebf"
        },
        "usr/share/doc/fabrico11y/licenses/getrandom-0.3.4/LICENSE-MIT": {
          "bytes": 1130,
          "sha256": "29e9fe5074bd27e0e5d5d110394fbbcd841baee2651a3c4b4560a632702cede4"
        },
        "usr/share/doc/fabrico11y/licenses/getrandom-0.4.3/LICENSE-APACHE": {
          "bytes": 10849,
          "sha256": "aaff376532ea30a0cd5330b9502ad4a4c8bf769c539c87ffe78819d188a18ebf"
        },
        "usr/share/doc/fabrico11y/licenses/getrandom-0.4.3/LICENSE-MIT": {
          "bytes": 1130,
          "sha256": "523a42c25d245dde9c015f882cec7f4555aad883382a6cf19b4b7d9b2cd5419b"
        },
        "usr/share/doc/fabrico11y/licenses/gloo-net-0.6.0/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/gloo-net-0.6.0/LICENSE-MIT": {
          "bytes": 1078,
          "sha256": "5a6f5443ea473f130adbdcf84254761d1292bc79759b5253915d4b5e7afbef66"
        },
        "usr/share/doc/fabrico11y/licenses/gloo-utils-0.2.0/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/gloo-utils-0.2.0/LICENSE-MIT": {
          "bytes": 1078,
          "sha256": "5a6f5443ea473f130adbdcf84254761d1292bc79759b5253915d4b5e7afbef66"
        },
        "usr/share/doc/fabrico11y/licenses/guardian-1.3.0/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/guardian-1.3.0/LICENSE-MIT": {
          "bytes": 1079,
          "sha256": "697f5ef68facecab0e45475cb49cace7b3dc880b3edb9ba3c15310f1d7802ace"
        },
        "usr/share/doc/fabrico11y/licenses/h2-0.4.19/LICENSE": {
          "bytes": 1054,
          "sha256": "b21623012e6c453d944b0342c515b631cfcbf30704c2621b291526b69c10724d"
        },
        "usr/share/doc/fabrico11y/licenses/half-2.7.1/LICENSE-APACHE": {
          "bytes": 10173,
          "sha256": "a6cba85bc92e0cff7a450b1d873c0eaa2e9fc96bf472df0247a26bec77bf3ff9"
        },
        "usr/share/doc/fabrico11y/licenses/half-2.7.1/LICENSE-MIT": {
          "bytes": 1036,
          "sha256": "508a77d2e7b51d98adeed32648ad124b7b30241a8e70b2e72c99f92d8e5874d1"
        },
        "usr/share/doc/fabrico11y/licenses/hashbrown-0.17.1/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/hashbrown-0.17.1/LICENSE-MIT": {
          "bytes": 1060,
          "sha256": "ff8f68cb076caf8cefe7a6430d4ac086ce6af2ca8ce2c4e5a2004d4552ef52a2"
        },
        "usr/share/doc/fabrico11y/licenses/hex-0.4.3/LICENSE-APACHE": {
          "bytes": 11358,
          "sha256": "c6596eb7be8581c18be736c846fb9173b69eccf6ef94c5135893ec56bd92ba08"
        },
        "usr/share/doc/fabrico11y/licenses/hex-0.4.3/LICENSE-MIT": {
          "bytes": 1125,
          "sha256": "f7bdb3426d045cd50efd4953026e3eb5a83d0199f458a075602611b9344da5b9"
        },
        "usr/share/doc/fabrico11y/licenses/html-escape-0.2.15/LICENSE": {
          "bytes": 1078,
          "sha256": "b65c9ac375b3b6c538efe6253131c44a73b50c5ee0c48a34319e766633bfee02"
        },
        "usr/share/doc/fabrico11y/licenses/http-1.5.0/LICENSE-APACHE": {
          "bytes": 10835,
          "sha256": "8bb1b50b0e5c9399ae33bd35fab2769010fa6c14e8860c729a52295d84896b7a"
        },
        "usr/share/doc/fabrico11y/licenses/http-1.5.0/LICENSE-MIT": {
          "bytes": 1059,
          "sha256": "dc91f8200e4b2a1f9261035d4c18c33c246911a6c0f7b543d75347e61b249cff"
        },
        "usr/share/doc/fabrico11y/licenses/http-body-1.1.0/LICENSE": {
          "bytes": 1083,
          "sha256": "248378d0a3383c173fb925f17141b88e71580b3ba17ddc6ac3d2a344683232ab"
        },
        "usr/share/doc/fabrico11y/licenses/http-body-util-0.1.5/LICENSE": {
          "bytes": 1083,
          "sha256": "248378d0a3383c173fb925f17141b88e71580b3ba17ddc6ac3d2a344683232ab"
        },
        "usr/share/doc/fabrico11y/licenses/httparse-1.10.1/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/httparse-1.10.1/LICENSE-MIT": {
          "bytes": 1063,
          "sha256": "391a5396cec6230bfabd4ef4eb2350eb895bc5efce377a2218f5702ed020d3e3"
        },
        "usr/share/doc/fabrico11y/licenses/httpdate-1.0.3/LICENSE-APACHE": {
          "bytes": 10255,
          "sha256": "4d10fe5f3aa176b05b229a248866bad70b834c173f1252a814ff4748d8a13837"
        },
        "usr/share/doc/fabrico11y/licenses/httpdate-1.0.3/LICENSE-MIT": {
          "bytes": 1051,
          "sha256": "934887691e05d69d7c86ad3f2c360980fa30c15b035e351f3c9865e99da4debc"
        },
        "usr/share/doc/fabrico11y/licenses/hydration_context-0.3.2/LICENSE.leptos-repository": {
          "bytes": 1070,
          "sha256": "76356e713a0d1ea0bde549f4236b01c750100ab31790019843faa5aec449310f"
        },
        "usr/share/doc/fabrico11y/licenses/hyper-1.11.1/LICENSE": {
          "bytes": 1062,
          "sha256": "2d01890414494742ba4a509fcec8efa40f6d8be22cbd72be7cff08d6fda4ec89"
        },
        "usr/share/doc/fabrico11y/licenses/hyper-util-0.1.21/LICENSE": {
          "bytes": 1062,
          "sha256": "9e0a97848ea543aef745c98e84fde696a9a3e0735538f6daefdd3cb1942effc1"
        },
        "usr/share/doc/fabrico11y/licenses/iana-time-zone-0.1.65/LICENSE-APACHE": {
          "bytes": 10832,
          "sha256": "696759d65dfe558ff7d9f031c76db19ec5c0767470fb67c4e8d990820d1e99c9"
        },
        "usr/share/doc/fabrico11y/licenses/iana-time-zone-0.1.65/LICENSE-MIT": {
          "bytes": 1059,
          "sha256": "da28ccc6b158fc2d8cccc74e99794b1cff1d29bd7bbeb019442fcf0c04c6cad9"
        },
        "usr/share/doc/fabrico11y/licenses/iana-time-zone-haiku-0.1.2/LICENSE-APACHE": {
          "bytes": 10832,
          "sha256": "696759d65dfe558ff7d9f031c76db19ec5c0767470fb67c4e8d990820d1e99c9"
        },
        "usr/share/doc/fabrico11y/licenses/iana-time-zone-haiku-0.1.2/LICENSE-MIT": {
          "bytes": 1059,
          "sha256": "da28ccc6b158fc2d8cccc74e99794b1cff1d29bd7bbeb019442fcf0c04c6cad9"
        },
        "usr/share/doc/fabrico11y/licenses/icu_collections-2.3.0/LICENSE": {
          "bytes": 2195,
          "sha256": "f367c1b8e1aa262435251e442901da4607b4650e0e63a026f5044473ecfb90f2"
        },
        "usr/share/doc/fabrico11y/licenses/icu_locale_core-2.3.0/LICENSE": {
          "bytes": 2195,
          "sha256": "f367c1b8e1aa262435251e442901da4607b4650e0e63a026f5044473ecfb90f2"
        },
        "usr/share/doc/fabrico11y/licenses/icu_normalizer-2.3.0/LICENSE": {
          "bytes": 2195,
          "sha256": "f367c1b8e1aa262435251e442901da4607b4650e0e63a026f5044473ecfb90f2"
        },
        "usr/share/doc/fabrico11y/licenses/icu_normalizer_data-2.3.0/LICENSE": {
          "bytes": 2195,
          "sha256": "f367c1b8e1aa262435251e442901da4607b4650e0e63a026f5044473ecfb90f2"
        },
        "usr/share/doc/fabrico11y/licenses/icu_properties-2.3.0/LICENSE": {
          "bytes": 2195,
          "sha256": "f367c1b8e1aa262435251e442901da4607b4650e0e63a026f5044473ecfb90f2"
        },
        "usr/share/doc/fabrico11y/licenses/icu_properties_data-2.3.0/LICENSE": {
          "bytes": 2195,
          "sha256": "f367c1b8e1aa262435251e442901da4607b4650e0e63a026f5044473ecfb90f2"
        },
        "usr/share/doc/fabrico11y/licenses/icu_provider-2.3.1/LICENSE": {
          "bytes": 2195,
          "sha256": "f367c1b8e1aa262435251e442901da4607b4650e0e63a026f5044473ecfb90f2"
        },
        "usr/share/doc/fabrico11y/licenses/idna-1.1.0/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/idna-1.1.0/LICENSE-MIT": {
          "bytes": 1072,
          "sha256": "b38f11f6096706e6de553dabe2a7ed142d59b6fa8c97e290c67496154745cdd5"
        },
        "usr/share/doc/fabrico11y/licenses/idna_adapter-1.2.2/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/idna_adapter-1.2.2/LICENSE-MIT": {
          "bytes": 1062,
          "sha256": "8b43ce8accd61e9d370b5ca9e9c4f953279b5c239926c62315b40e24df51b726"
        },
        "usr/share/doc/fabrico11y/licenses/indexmap-2.14.2/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/indexmap-2.14.2/LICENSE-MIT": {
          "bytes": 1049,
          "sha256": "ecc269ef87fd38a1d98e30bfac9ba964a9dbd9315c3770fed98d4d7cb5882055"
        },
        "usr/share/doc/fabrico11y/licenses/interpolator-0.5.0/LICENSE-APACHE": {
          "bytes": 11357,
          "sha256": "abf8f3253498c07abb340315b01c73c2151f9f2a5622ea0b44bd8cadfa34072a"
        },
        "usr/share/doc/fabrico11y/licenses/interpolator-0.5.0/LICENSE-MIT": {
          "bytes": 1075,
          "sha256": "23d6f253d73a884498c6979c2d94f9aeaeb9d244557729b7706a332c16bce2f1"
        },
        "usr/share/doc/fabrico11y/licenses/itertools-0.14.0/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/itertools-0.14.0/LICENSE-MIT": {
          "bytes": 1043,
          "sha256": "7576269ea71f767b99297934c0b2367532690f8c4badc695edf8e04ab6a1e545"
        },
        "usr/share/doc/fabrico11y/licenses/itoa-1.0.18/LICENSE-APACHE": {
          "bytes": 9723,
          "sha256": "62c7a1e35f56406896d7aa7ca52d0cc0d272ac022b5d2796e7d6905db8a3636a"
        },
        "usr/share/doc/fabrico11y/licenses/itoa-1.0.18/LICENSE-MIT": {
          "bytes": 1023,
          "sha256": "23f18e03dc49df91622fe2a76176497404e46ced8a715d9d2b67a7446571cca3"
        },
        "usr/share/doc/fabrico11y/licenses/jobserver-0.1.35/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/jobserver-0.1.35/LICENSE-MIT": {
          "bytes": 1057,
          "sha256": "378f5840b258e2779c39418f3f2d7b2ba96f1c7917dd6be0713f88305dbda397"
        },
        "usr/share/doc/fabrico11y/licenses/js-sys-0.3.106/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/js-sys-0.3.106/LICENSE-MIT": {
          "bytes": 1057,
          "sha256": "378f5840b258e2779c39418f3f2d7b2ba96f1c7917dd6be0713f88305dbda397"
        },
        "usr/share/doc/fabrico11y/licenses/konst-0.2.20/LICENSE-ZLIB.md": {
          "bytes": 855,
          "sha256": "573e362dc50a6d9eb444cea38ef61587e16a0645cb8098ba13a2c42fdde72acd"
        },
        "usr/share/doc/fabrico11y/licenses/konst_macro_rules-0.2.19/LICENSE-ZLIB.md": {
          "bytes": 855,
          "sha256": "573e362dc50a6d9eb444cea38ef61587e16a0645cb8098ba13a2c42fdde72acd"
        },
        "usr/share/doc/fabrico11y/licenses/lazy_static-1.5.1/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/lazy_static-1.5.1/LICENSE-MIT": {
          "bytes": 1023,
          "sha256": "23f18e03dc49df91622fe2a76176497404e46ced8a715d9d2b67a7446571cca3"
        },
        "usr/share/doc/fabrico11y/licenses/leptos-0.8.22/LICENSE.leptos-repository": {
          "bytes": 1070,
          "sha256": "76356e713a0d1ea0bde549f4236b01c750100ab31790019843faa5aec449310f"
        },
        "usr/share/doc/fabrico11y/licenses/leptos_config-0.8.10/LICENSE": {
          "bytes": 1070,
          "sha256": "76356e713a0d1ea0bde549f4236b01c750100ab31790019843faa5aec449310f"
        },
        "usr/share/doc/fabrico11y/licenses/leptos_dom-0.8.8/LICENSE": {
          "bytes": 1070,
          "sha256": "76356e713a0d1ea0bde549f4236b01c750100ab31790019843faa5aec449310f"
        },
        "usr/share/doc/fabrico11y/licenses/leptos_hot_reload-0.8.7/LICENSE.leptos-repository": {
          "bytes": 1070,
          "sha256": "76356e713a0d1ea0bde549f4236b01c750100ab31790019843faa5aec449310f"
        },
        "usr/share/doc/fabrico11y/licenses/leptos_macro-0.8.19/LICENSE.leptos-repository": {
          "bytes": 1070,
          "sha256": "76356e713a0d1ea0bde549f4236b01c750100ab31790019843faa5aec449310f"
        },
        "usr/share/doc/fabrico11y/licenses/leptos_server-0.8.8/LICENSE": {
          "bytes": 1070,
          "sha256": "76356e713a0d1ea0bde549f4236b01c750100ab31790019843faa5aec449310f"
        },
        "usr/share/doc/fabrico11y/licenses/libc-0.2.189/LICENSE-APACHE": {
          "bytes": 9723,
          "sha256": "62c7a1e35f56406896d7aa7ca52d0cc0d272ac022b5d2796e7d6905db8a3636a"
        },
        "usr/share/doc/fabrico11y/licenses/libc-0.2.189/LICENSE-MIT": {
          "bytes": 1066,
          "sha256": "123a331b5dbf04c30097fa43b8f858bc85df671fe776de498d01f3d6b7c1f69e"
        },
        "usr/share/doc/fabrico11y/licenses/libm-0.2.16/LICENSE.txt": {
          "bytes": 14088,
          "sha256": "3823dda7cf046602f4b4e77ec8e227863dc4736037cc85bb33d9f19febe16bb7"
        },
        "usr/share/doc/fabrico11y/licenses/linux-raw-sys-0.12.1/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/linux-raw-sys-0.12.1/LICENSE-Apache-2.0_WITH_LLVM-exception": {
          "bytes": 12243,
          "sha256": "268872b9816f90fd8e85db5a28d33f8150ebb8dd016653fb39ef1f94f2686bc5"
        },
        "usr/share/doc/fabrico11y/licenses/linux-raw-sys-0.12.1/LICENSE-MIT": {
          "bytes": 1023,
          "sha256": "23f18e03dc49df91622fe2a76176497404e46ced8a715d9d2b67a7446571cca3"
        },
        "usr/share/doc/fabrico11y/licenses/litemap-0.8.3/LICENSE": {
          "bytes": 2195,
          "sha256": "f367c1b8e1aa262435251e442901da4607b4650e0e63a026f5044473ecfb90f2"
        },
        "usr/share/doc/fabrico11y/licenses/log-0.4.34/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/log-0.4.34/LICENSE-MIT": {
          "bytes": 1071,
          "sha256": "6485b8ed310d3f0340bf1ad1f47645069ce4069dcc6bb46c7d5c6faf41de1fdb"
        },
        "usr/share/doc/fabrico11y/licenses/manyhow-0.14.0/LICENSE-APACHE": {
          "bytes": 11357,
          "sha256": "abf8f3253498c07abb340315b01c73c2151f9f2a5622ea0b44bd8cadfa34072a"
        },
        "usr/share/doc/fabrico11y/licenses/manyhow-0.14.0/LICENSE-MIT": {
          "bytes": 1075,
          "sha256": "23d6f253d73a884498c6979c2d94f9aeaeb9d244557729b7706a332c16bce2f1"
        },
        "usr/share/doc/fabrico11y/licenses/manyhow-macros-0.14.0/LICENSE": {
          "bytes": 1075,
          "sha256": "7b273685779bddaafd4c83040dc25fe8c747b73d21f894741df9065609abdff9"
        },
        "usr/share/doc/fabrico11y/licenses/matchit-0.8.4/LICENSE": {
          "bytes": 1071,
          "sha256": "de701d0618d694feb1af90f02181a1763d9b0bdeb70a3a592781e529077dba65"
        },
        "usr/share/doc/fabrico11y/licenses/matchit-0.8.4/LICENSE.httprouter": {
          "bytes": 1522,
          "sha256": "162ce11ad71338d0a0c6ebaf5c48af72c6ae237b468859d3656fe2d9ed3f3a85"
        },
        "usr/share/doc/fabrico11y/licenses/memchr-2.8.3/COPYING": {
          "bytes": 126,
          "sha256": "01c266bced4a434da0051174d6bee16a4c82cf634e2679b6155d40d75012390f"
        },
        "usr/share/doc/fabrico11y/licenses/memchr-2.8.3/LICENSE-MIT": {
          "bytes": 1081,
          "sha256": "0f96a83840e146e43c0ec96a22ec1f392e0680e6c1226e6f3ba87e0740af850f"
        },
        "usr/share/doc/fabrico11y/licenses/mime-0.3.17/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/mime-0.3.17/LICENSE-MIT": {
          "bytes": 1058,
          "sha256": "df9cfd06d8a44d9a671eadd39ffd97f166481da015a30f45dfd27886209c5922"
        },
        "usr/share/doc/fabrico11y/licenses/minimal-lexical-0.2.1/LICENSE-APACHE": {
          "bytes": 10850,
          "sha256": "8173d5c29b4f956d532781d2b86e4e30f83e6b7878dce18c919451d6ba707c90"
        },
        "usr/share/doc/fabrico11y/licenses/minimal-lexical-0.2.1/LICENSE-MIT": {
          "bytes": 1023,
          "sha256": "23f18e03dc49df91622fe2a76176497404e46ced8a715d9d2b67a7446571cca3"
        },
        "usr/share/doc/fabrico11y/licenses/minimal-lexical-0.2.1/LICENSE.md": {
          "bytes": 2003,
          "sha256": "dbe1fff0fb1314b6af94f161511406275cf01c5a32441fbf24528a57a051d599"
        },
        "usr/share/doc/fabrico11y/licenses/mio-1.2.3/LICENSE": {
          "bytes": 1082,
          "sha256": "07919255c7e04793d8ea760d6c2ce32d19f9ff02bdbdde3ce90b1e1880929a9b"
        },
        "usr/share/doc/fabrico11y/licenses/next_tuple-0.1.0/LICENSE": {
          "bytes": 1070,
          "sha256": "76356e713a0d1ea0bde549f4236b01c750100ab31790019843faa5aec449310f"
        },
        "usr/share/doc/fabrico11y/licenses/nom-7.1.3/LICENSE": {
          "bytes": 1065,
          "sha256": "4dbda04344456f09a7a588140455413a9ac59b6b26a1ef7cdf9c800c012d87f0"
        },
        "usr/share/doc/fabrico11y/licenses/num-bigint-0.4.8/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/num-bigint-0.4.8/LICENSE-MIT": {
          "bytes": 1071,
          "sha256": "6485b8ed310d3f0340bf1ad1f47645069ce4069dcc6bb46c7d5c6faf41de1fdb"
        },
        "usr/share/doc/fabrico11y/licenses/num-bigint-0.5.1/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/num-bigint-0.5.1/LICENSE-MIT": {
          "bytes": 1071,
          "sha256": "6485b8ed310d3f0340bf1ad1f47645069ce4069dcc6bb46c7d5c6faf41de1fdb"
        },
        "usr/share/doc/fabrico11y/licenses/num-complex-0.4.6/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/num-complex-0.4.6/LICENSE-MIT": {
          "bytes": 1071,
          "sha256": "6485b8ed310d3f0340bf1ad1f47645069ce4069dcc6bb46c7d5c6faf41de1fdb"
        },
        "usr/share/doc/fabrico11y/licenses/num-conv-0.2.2/LICENSE-Apache": {
          "bytes": 10174,
          "sha256": "0d542e0c8804e39aa7f37eb00da5a762149dc682d7829451287e11b938e94594"
        },
        "usr/share/doc/fabrico11y/licenses/num-conv-0.2.2/LICENSE-MIT": {
          "bytes": 1050,
          "sha256": "e2e245f2b566d0bfafb0f6a04c16b82d710c4e6e7d799e39bb4ef6e541b85b98"
        },
        "usr/share/doc/fabrico11y/licenses/num-integer-0.1.47/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/num-integer-0.1.47/LICENSE-MIT": {
          "bytes": 1071,
          "sha256": "6485b8ed310d3f0340bf1ad1f47645069ce4069dcc6bb46c7d5c6faf41de1fdb"
        },
        "usr/share/doc/fabrico11y/licenses/num-traits-0.2.19/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/num-traits-0.2.19/LICENSE-MIT": {
          "bytes": 1071,
          "sha256": "6485b8ed310d3f0340bf1ad1f47645069ce4069dcc6bb46c7d5c6faf41de1fdb"
        },
        "usr/share/doc/fabrico11y/licenses/oco_ref-0.2.1/LICENSE": {
          "bytes": 1070,
          "sha256": "76356e713a0d1ea0bde549f4236b01c750100ab31790019843faa5aec449310f"
        },
        "usr/share/doc/fabrico11y/licenses/oid-registry-0.7.1/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/oid-registry-0.7.1/LICENSE-MIT": {
          "bytes": 1060,
          "sha256": "a5c61b93b6ee1d104af9920cf020ff3c7efe818e31fe562c72261847a728f513"
        },
        "usr/share/doc/fabrico11y/licenses/once_cell-1.21.4/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/once_cell-1.21.4/LICENSE-MIT": {
          "bytes": 1023,
          "sha256": "23f18e03dc49df91622fe2a76176497404e46ced8a715d9d2b67a7446571cca3"
        },
        "usr/share/doc/fabrico11y/licenses/openssl-0.10.81/LICENSE": {
          "bytes": 618,
          "sha256": "f3d4287b4a21c5176fea2f9bd4ae800696004e2fb8e05cbc818be513f188a941"
        },
        "usr/share/doc/fabrico11y/licenses/openssl-0.10.81/LICENSE-APACHE": {
          "bytes": 11358,
          "sha256": "c6596eb7be8581c18be736c846fb9173b69eccf6ef94c5135893ec56bd92ba08"
        },
        "usr/share/doc/fabrico11y/licenses/openssl-macros-0.1.1/LICENSE-APACHE": {
          "bytes": 11358,
          "sha256": "c6596eb7be8581c18be736c846fb9173b69eccf6ef94c5135893ec56bd92ba08"
        },
        "usr/share/doc/fabrico11y/licenses/openssl-macros-0.1.1/LICENSE-MIT": {
          "bytes": 1058,
          "sha256": "ea5ab440900ab271811d5c2dc02a9de6e03a6956ac5727e85c11d76df5883d30"
        },
        "usr/share/doc/fabrico11y/licenses/openssl-sys-0.9.117/LICENSE-MIT": {
          "bytes": 1057,
          "sha256": "378f5840b258e2779c39418f3f2d7b2ba96f1c7917dd6be0713f88305dbda397"
        },
        "usr/share/doc/fabrico11y/licenses/opentelemetry-0.33.0/LICENSE": {
          "bytes": 11357,
          "sha256": "c71d239df91726fc519c6eb72d318ec65820627232b2f796219e87dcf35d0ab4"
        },
        "usr/share/doc/fabrico11y/licenses/opentelemetry-proto-0.33.0/LICENSE": {
          "bytes": 11357,
          "sha256": "c71d239df91726fc519c6eb72d318ec65820627232b2f796219e87dcf35d0ab4"
        },
        "usr/share/doc/fabrico11y/licenses/opentelemetry_sdk-0.33.0/LICENSE": {
          "bytes": 11357,
          "sha256": "c71d239df91726fc519c6eb72d318ec65820627232b2f796219e87dcf35d0ab4"
        },
        "usr/share/doc/fabrico11y/licenses/or_poisoned-0.1.0/LICENSE": {
          "bytes": 1070,
          "sha256": "76356e713a0d1ea0bde549f4236b01c750100ab31790019843faa5aec449310f"
        },
        "usr/share/doc/fabrico11y/licenses/parking-2.2.1/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/parking-2.2.1/LICENSE-MIT": {
          "bytes": 1023,
          "sha256": "23f18e03dc49df91622fe2a76176497404e46ced8a715d9d2b67a7446571cca3"
        },
        "usr/share/doc/fabrico11y/licenses/parking-2.2.1/LICENSE-THIRD-PARTY": {
          "bytes": 451,
          "sha256": "9a6d7a3c1b8edcc706c4b6c37f8dae9a77f02c7f9051df603f975db136b55419"
        },
        "usr/share/doc/fabrico11y/licenses/parquet-60.0.0/LICENSE.txt": {
          "bytes": 11358,
          "sha256": "cfc7749b96f63bd31c3c42b5c471bf756814053e847c10f3eb003417bc523d30"
        },
        "usr/share/doc/fabrico11y/licenses/parquet-60.0.0/NOTICE.txt": {
          "bytes": 470,
          "sha256": "e5b198d7f809311723889814d99a92f808c69e89a847efa7a7b65270f5fdeae6"
        },
        "usr/share/doc/fabrico11y/licenses/pastey-0.1.1/LICENSE-APACHE": {
          "bytes": 9723,
          "sha256": "62c7a1e35f56406896d7aa7ca52d0cc0d272ac022b5d2796e7d6905db8a3636a"
        },
        "usr/share/doc/fabrico11y/licenses/pastey-0.1.1/LICENSE-MIT": {
          "bytes": 1023,
          "sha256": "23f18e03dc49df91622fe2a76176497404e46ced8a715d9d2b67a7446571cca3"
        },
        "usr/share/doc/fabrico11y/licenses/pastey-0.2.3/LICENSE-APACHE": {
          "bytes": 9723,
          "sha256": "62c7a1e35f56406896d7aa7ca52d0cc0d272ac022b5d2796e7d6905db8a3636a"
        },
        "usr/share/doc/fabrico11y/licenses/pastey-0.2.3/LICENSE-MIT": {
          "bytes": 1023,
          "sha256": "23f18e03dc49df91622fe2a76176497404e46ced8a715d9d2b67a7446571cca3"
        },
        "usr/share/doc/fabrico11y/licenses/pathdiff-0.2.3/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "dd7818e575815db1fc6ba5ae894cd1674dfbff78562407b1f9f44da0fb857fe4"
        },
        "usr/share/doc/fabrico11y/licenses/pathdiff-0.2.3/LICENSE-MIT": {
          "bytes": 1023,
          "sha256": "23f18e03dc49df91622fe2a76176497404e46ced8a715d9d2b67a7446571cca3"
        },
        "usr/share/doc/fabrico11y/licenses/percent-encoding-2.3.2/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/percent-encoding-2.3.2/LICENSE-MIT": {
          "bytes": 1072,
          "sha256": "b38f11f6096706e6de553dabe2a7ed142d59b6fa8c97e290c67496154745cdd5"
        },
        "usr/share/doc/fabrico11y/licenses/pin-project-1.1.13/LICENSE-APACHE": {
          "bytes": 10174,
          "sha256": "0d542e0c8804e39aa7f37eb00da5a762149dc682d7829451287e11b938e94594"
        },
        "usr/share/doc/fabrico11y/licenses/pin-project-1.1.13/LICENSE-MIT": {
          "bytes": 1023,
          "sha256": "23f18e03dc49df91622fe2a76176497404e46ced8a715d9d2b67a7446571cca3"
        },
        "usr/share/doc/fabrico11y/licenses/pin-project-internal-1.1.13/LICENSE-APACHE": {
          "bytes": 10174,
          "sha256": "0d542e0c8804e39aa7f37eb00da5a762149dc682d7829451287e11b938e94594"
        },
        "usr/share/doc/fabrico11y/licenses/pin-project-internal-1.1.13/LICENSE-MIT": {
          "bytes": 1023,
          "sha256": "23f18e03dc49df91622fe2a76176497404e46ced8a715d9d2b67a7446571cca3"
        },
        "usr/share/doc/fabrico11y/licenses/pin-project-lite-0.2.17/LICENSE-APACHE": {
          "bytes": 10174,
          "sha256": "0d542e0c8804e39aa7f37eb00da5a762149dc682d7829451287e11b938e94594"
        },
        "usr/share/doc/fabrico11y/licenses/pin-project-lite-0.2.17/LICENSE-MIT": {
          "bytes": 1023,
          "sha256": "23f18e03dc49df91622fe2a76176497404e46ced8a715d9d2b67a7446571cca3"
        },
        "usr/share/doc/fabrico11y/licenses/pkg-config-0.3.34/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/pkg-config-0.3.34/LICENSE-MIT": {
          "bytes": 1057,
          "sha256": "378f5840b258e2779c39418f3f2d7b2ba96f1c7917dd6be0713f88305dbda397"
        },
        "usr/share/doc/fabrico11y/licenses/portable-atomic-1.15.0/LICENSE-APACHE": {
          "bytes": 10174,
          "sha256": "0d542e0c8804e39aa7f37eb00da5a762149dc682d7829451287e11b938e94594"
        },
        "usr/share/doc/fabrico11y/licenses/portable-atomic-1.15.0/LICENSE-MIT": {
          "bytes": 1023,
          "sha256": "23f18e03dc49df91622fe2a76176497404e46ced8a715d9d2b67a7446571cca3"
        },
        "usr/share/doc/fabrico11y/licenses/potential_utf-0.1.6/LICENSE": {
          "bytes": 2195,
          "sha256": "f367c1b8e1aa262435251e442901da4607b4650e0e63a026f5044473ecfb90f2"
        },
        "usr/share/doc/fabrico11y/licenses/powerfmt-0.2.1/LICENSE-Apache": {
          "bytes": 11349,
          "sha256": "155420c6403d4e0fca34105e3c03fdd6939b64c393c7ec6f95f5b72c5474eab0"
        },
        "usr/share/doc/fabrico11y/licenses/powerfmt-0.2.1/LICENSE-MIT": {
          "bytes": 1062,
          "sha256": "070dbc7dda03a29296f2d58bdb9b7331af90f2abc9f31df22875d1eabaf29852"
        },
        "usr/share/doc/fabrico11y/licenses/ppv-lite86-0.2.21/LICENSE-APACHE": {
          "bytes": 10854,
          "sha256": "0218327e7a480793ffdd4eb792379a9709e5c135c7ba267f709d6f6d4d70af0a"
        },
        "usr/share/doc/fabrico11y/licenses/ppv-lite86-0.2.21/LICENSE-MIT": {
          "bytes": 1076,
          "sha256": "4cada0bd02ea3692eee6f16400d86c6508bbd3bafb2b65fed0419f36d4f83e8f"
        },
        "usr/share/doc/fabrico11y/licenses/prettyplease-0.3.0/LICENSE-APACHE": {
          "bytes": 9723,
          "sha256": "62c7a1e35f56406896d7aa7ca52d0cc0d272ac022b5d2796e7d6905db8a3636a"
        },
        "usr/share/doc/fabrico11y/licenses/prettyplease-0.3.0/LICENSE-MIT": {
          "bytes": 1023,
          "sha256": "23f18e03dc49df91622fe2a76176497404e46ced8a715d9d2b67a7446571cca3"
        },
        "usr/share/doc/fabrico11y/licenses/proc-macro-utils-0.10.0/LICENSE-APACHE": {
          "bytes": 11357,
          "sha256": "abf8f3253498c07abb340315b01c73c2151f9f2a5622ea0b44bd8cadfa34072a"
        },
        "usr/share/doc/fabrico11y/licenses/proc-macro-utils-0.10.0/LICENSE-MIT": {
          "bytes": 1075,
          "sha256": "23d6f253d73a884498c6979c2d94f9aeaeb9d244557729b7706a332c16bce2f1"
        },
        "usr/share/doc/fabrico11y/licenses/proc-macro2-1.0.107/LICENSE-APACHE": {
          "bytes": 9723,
          "sha256": "62c7a1e35f56406896d7aa7ca52d0cc0d272ac022b5d2796e7d6905db8a3636a"
        },
        "usr/share/doc/fabrico11y/licenses/proc-macro2-1.0.107/LICENSE-MIT": {
          "bytes": 1023,
          "sha256": "23f18e03dc49df91622fe2a76176497404e46ced8a715d9d2b67a7446571cca3"
        },
        "usr/share/doc/fabrico11y/licenses/proc-macro2-diagnostics-0.11.0/LICENSE-APACHE": {
          "bytes": 9723,
          "sha256": "62c7a1e35f56406896d7aa7ca52d0cc0d272ac022b5d2796e7d6905db8a3636a"
        },
        "usr/share/doc/fabrico11y/licenses/proc-macro2-diagnostics-0.11.0/LICENSE-MIT": {
          "bytes": 1085,
          "sha256": "38176bb6aad910a449a304967836091da15384cdb73c7477d805b1f6045d14d6"
        },
        "usr/share/doc/fabrico11y/licenses/proptest-1.11.0/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/proptest-1.11.0/LICENSE-MIT": {
          "bytes": 1060,
          "sha256": "d8e0806926ce9f0a5030c382ecc0ffdf6de6fbea5c69a458435fd443fa7a5b92"
        },
        "usr/share/doc/fabrico11y/licenses/prost-0.14.4/LICENSE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/prost-derive-0.14.4/LICENSE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/quick-error-1.2.3/LICENSE-APACHE": {
          "bytes": 11358,
          "sha256": "c6596eb7be8581c18be736c846fb9173b69eccf6ef94c5135893ec56bd92ba08"
        },
        "usr/share/doc/fabrico11y/licenses/quick-error-1.2.3/LICENSE-MIT": {
          "bytes": 1070,
          "sha256": "058f01fe181608d027fcde7e528fc03ea3cf90f30903c407644b0a9bbc54f500"
        },
        "usr/share/doc/fabrico11y/licenses/quote-1.0.47/LICENSE-APACHE": {
          "bytes": 9723,
          "sha256": "62c7a1e35f56406896d7aa7ca52d0cc0d272ac022b5d2796e7d6905db8a3636a"
        },
        "usr/share/doc/fabrico11y/licenses/quote-1.0.47/LICENSE-MIT": {
          "bytes": 1023,
          "sha256": "23f18e03dc49df91622fe2a76176497404e46ced8a715d9d2b67a7446571cca3"
        },
        "usr/share/doc/fabrico11y/licenses/quote-use-0.9.0/LICENSE": {
          "bytes": 1057,
          "sha256": "522c909460ec03b8ea01e5126d2948fb55897f613fd3520c86546d8268c90ad8"
        },
        "usr/share/doc/fabrico11y/licenses/quote-use-macros-0.9.0/LICENSE": {
          "bytes": 1057,
          "sha256": "522c909460ec03b8ea01e5126d2948fb55897f613fd3520c86546d8268c90ad8"
        },
        "usr/share/doc/fabrico11y/licenses/r-efi-5.3.0/AUTHORS": {
          "bytes": 3693,
          "sha256": "ff92bed461f50338dd703a9ba9aee496a425957873df1d91192776e4bdf5dda7"
        },
        "usr/share/doc/fabrico11y/licenses/r-efi-6.0.0/AUTHORS": {
          "bytes": 3733,
          "sha256": "d027e91dbc9cdbb2f1190068e498bd6b61cff022b6a032b191021ba658d96111"
        },
        "usr/share/doc/fabrico11y/licenses/rand-0.9.5/LICENSE-APACHE": {
          "bytes": 9724,
          "sha256": "35242e7a83f69875e6edeff02291e688c97caafe2f8902e4e19b49d3e78b4cab"
        },
        "usr/share/doc/fabrico11y/licenses/rand-0.9.5/LICENSE-MIT": {
          "bytes": 1117,
          "sha256": "209fbbe0ad52d9235e37badf9cadfe4dbdc87203179c0899e738b39ade42177b"
        },
        "usr/share/doc/fabrico11y/licenses/rand_chacha-0.9.0/LICENSE-APACHE": {
          "bytes": 9724,
          "sha256": "35242e7a83f69875e6edeff02291e688c97caafe2f8902e4e19b49d3e78b4cab"
        },
        "usr/share/doc/fabrico11y/licenses/rand_chacha-0.9.0/LICENSE-MIT": {
          "bytes": 1117,
          "sha256": "209fbbe0ad52d9235e37badf9cadfe4dbdc87203179c0899e738b39ade42177b"
        },
        "usr/share/doc/fabrico11y/licenses/rand_core-0.9.5/LICENSE-APACHE": {
          "bytes": 10282,
          "sha256": "6df43f6f4b5d4587f3d8d71e45532c688fd168afa5fe89d571cb32fa09c4ef51"
        },
        "usr/share/doc/fabrico11y/licenses/rand_core-0.9.5/LICENSE-MIT": {
          "bytes": 1117,
          "sha256": "209fbbe0ad52d9235e37badf9cadfe4dbdc87203179c0899e738b39ade42177b"
        },
        "usr/share/doc/fabrico11y/licenses/rand_distr-0.5.1/LICENSE-APACHE": {
          "bytes": 10282,
          "sha256": "6df43f6f4b5d4587f3d8d71e45532c688fd168afa5fe89d571cb32fa09c4ef51"
        },
        "usr/share/doc/fabrico11y/licenses/rand_distr-0.5.1/LICENSE-MIT": {
          "bytes": 1070,
          "sha256": "a771e4354f6b3ad4c92da1a5c9a239b6c291527db869632ecea4f20e24ca1135"
        },
        "usr/share/doc/fabrico11y/licenses/rand_xorshift-0.4.0/LICENSE-APACHE": {
          "bytes": 9724,
          "sha256": "35242e7a83f69875e6edeff02291e688c97caafe2f8902e4e19b49d3e78b4cab"
        },
        "usr/share/doc/fabrico11y/licenses/rand_xorshift-0.4.0/LICENSE-MIT": {
          "bytes": 1117,
          "sha256": "209fbbe0ad52d9235e37badf9cadfe4dbdc87203179c0899e738b39ade42177b"
        },
        "usr/share/doc/fabrico11y/licenses/reactive_graph-0.2.15/LICENSE": {
          "bytes": 1070,
          "sha256": "76356e713a0d1ea0bde549f4236b01c750100ab31790019843faa5aec449310f"
        },
        "usr/share/doc/fabrico11y/licenses/reactive_stores-0.4.4/LICENSE": {
          "bytes": 1070,
          "sha256": "76356e713a0d1ea0bde549f4236b01c750100ab31790019843faa5aec449310f"
        },
        "usr/share/doc/fabrico11y/licenses/reactive_stores_macro-0.4.4/LICENSE": {
          "bytes": 1070,
          "sha256": "76356e713a0d1ea0bde549f4236b01c750100ab31790019843faa5aec449310f"
        },
        "usr/share/doc/fabrico11y/licenses/regex-1.13.1/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/regex-1.13.1/LICENSE-MIT": {
          "bytes": 1071,
          "sha256": "6485b8ed310d3f0340bf1ad1f47645069ce4069dcc6bb46c7d5c6faf41de1fdb"
        },
        "usr/share/doc/fabrico11y/licenses/regex-automata-0.4.18/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/regex-automata-0.4.18/LICENSE-MIT": {
          "bytes": 1071,
          "sha256": "6485b8ed310d3f0340bf1ad1f47645069ce4069dcc6bb46c7d5c6faf41de1fdb"
        },
        "usr/share/doc/fabrico11y/licenses/regex-syntax-0.8.11/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/regex-syntax-0.8.11/LICENSE-MIT": {
          "bytes": 1071,
          "sha256": "6485b8ed310d3f0340bf1ad1f47645069ce4069dcc6bb46c7d5c6faf41de1fdb"
        },
        "usr/share/doc/fabrico11y/licenses/ring-0.17.14/LICENSE": {
          "bytes": 499,
          "sha256": "b3d734001a94efff3579978d953391aa7115f877657d25eb54037a43875d078a"
        },
        "usr/share/doc/fabrico11y/licenses/ring-0.17.14/LICENSE-BoringSSL": {
          "bytes": 14870,
          "sha256": "005fc765ddc5115da796cca915baa9557abae13ff35e0a47c47affc56f6c414d"
        },
        "usr/share/doc/fabrico11y/licenses/ring-0.17.14/LICENSE-other-bits": {
          "bytes": 731,
          "sha256": "f025ccfb7dfb6bdfedc75ca0f67acc69e6fb4998143d834f7c2f38a29989680f"
        },
        "usr/share/doc/fabrico11y/licenses/rstml-0.13.1/LICENSE": {
          "bytes": 1097,
          "sha256": "f99321bd5b3678fae12d43f1ae77064b2a0f6db3646c36d5171a38ecd01e744c"
        },
        "usr/share/doc/fabrico11y/licenses/rustc-hash-2.1.3/LICENSE-APACHE": {
          "bytes": 9722,
          "sha256": "95bd3988beee069fa2848f648dab43cc6e0b2add2ad6bcb17360caf749802bcc"
        },
        "usr/share/doc/fabrico11y/licenses/rustc-hash-2.1.3/LICENSE-MIT": {
          "bytes": 1022,
          "sha256": "30fefc3a7d6a0041541858293bcbea2dde4caa4c0a5802f996a7f7e8c0085652"
        },
        "usr/share/doc/fabrico11y/licenses/rustc_version-0.4.1/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/rustc_version-0.4.1/LICENSE-MIT": {
          "bytes": 1071,
          "sha256": "c9a75f18b9ab2927829a208fc6aa2cf4e63b8420887ba29cdb265d6619ae82d5"
        },
        "usr/share/doc/fabrico11y/licenses/rusticata-macros-4.1.0/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/rusticata-macros-4.1.0/LICENSE-MIT": {
          "bytes": 1060,
          "sha256": "a5c61b93b6ee1d104af9920cf020ff3c7efe818e31fe562c72261847a728f513"
        },
        "usr/share/doc/fabrico11y/licenses/rustix-1.1.5/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/rustix-1.1.5/LICENSE-Apache-2.0_WITH_LLVM-exception": {
          "bytes": 12243,
          "sha256": "268872b9816f90fd8e85db5a28d33f8150ebb8dd016653fb39ef1f94f2686bc5"
        },
        "usr/share/doc/fabrico11y/licenses/rustix-1.1.5/LICENSE-MIT": {
          "bytes": 1023,
          "sha256": "23f18e03dc49df91622fe2a76176497404e46ced8a715d9d2b67a7446571cca3"
        },
        "usr/share/doc/fabrico11y/licenses/rustls-0.23.45/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/rustls-0.23.45/LICENSE-ISC": {
          "bytes": 775,
          "sha256": "7cfafc877eccc46c0e346ccbaa5c51bb6b894d2b818e617d970211e232785ad4"
        },
        "usr/share/doc/fabrico11y/licenses/rustls-0.23.45/LICENSE-MIT": {
          "bytes": 1082,
          "sha256": "709e3175b4212f7b13aa93971c9f62ff8c69ec45ad8c6532a7e0c41d7a7d6f8c"
        },
        "usr/share/doc/fabrico11y/licenses/rustls-pki-types-1.15.1/LICENSE-APACHE": {
          "bytes": 10835,
          "sha256": "45fd05c4865e7c350b98ad7ac50e1b15462d49af4a91e9b0c9dd933dc9a69742"
        },
        "usr/share/doc/fabrico11y/licenses/rustls-pki-types-1.15.1/LICENSE-MIT": {
          "bytes": 1080,
          "sha256": "9117d922e667125508dde62b02c1f57ed22f5ad21eb536aa2e2d99e1c796e639"
        },
        "usr/share/doc/fabrico11y/licenses/rustls-webpki-0.103.15/LICENSE": {
          "bytes": 916,
          "sha256": "5b698ca13897be3afdb7174256fa1574f8c6892b8bea1a66dd6469d3fe27885a"
        },
        "usr/share/doc/fabrico11y/licenses/rustversion-1.0.23/LICENSE-APACHE": {
          "bytes": 9723,
          "sha256": "62c7a1e35f56406896d7aa7ca52d0cc0d272ac022b5d2796e7d6905db8a3636a"
        },
        "usr/share/doc/fabrico11y/licenses/rustversion-1.0.23/LICENSE-MIT": {
          "bytes": 1023,
          "sha256": "23f18e03dc49df91622fe2a76176497404e46ced8a715d9d2b67a7446571cca3"
        },
        "usr/share/doc/fabrico11y/licenses/rusty-fork-0.3.1/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/rusty-fork-0.3.1/LICENSE-MIT": {
          "bytes": 1060,
          "sha256": "d8e0806926ce9f0a5030c382ecc0ffdf6de6fbea5c69a458435fd443fa7a5b92"
        },
        "usr/share/doc/fabrico11y/licenses/same-file-1.0.6/COPYING": {
          "bytes": 126,
          "sha256": "01c266bced4a434da0051174d6bee16a4c82cf634e2679b6155d40d75012390f"
        },
        "usr/share/doc/fabrico11y/licenses/same-file-1.0.6/LICENSE-MIT": {
          "bytes": 1081,
          "sha256": "cb3c929a05e6cbc9de9ab06a4c57eeb60ca8c724bef6c138c87d3a577e27aa14"
        },
        "usr/share/doc/fabrico11y/licenses/scoped-tls-1.0.1/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/scoped-tls-1.0.1/LICENSE-MIT": {
          "bytes": 1057,
          "sha256": "378f5840b258e2779c39418f3f2d7b2ba96f1c7917dd6be0713f88305dbda397"
        },
        "usr/share/doc/fabrico11y/licenses/semver-1.0.28/LICENSE-APACHE": {
          "bytes": 9723,
          "sha256": "62c7a1e35f56406896d7aa7ca52d0cc0d272ac022b5d2796e7d6905db8a3636a"
        },
        "usr/share/doc/fabrico11y/licenses/semver-1.0.28/LICENSE-MIT": {
          "bytes": 1023,
          "sha256": "23f18e03dc49df91622fe2a76176497404e46ced8a715d9d2b67a7446571cca3"
        },
        "usr/share/doc/fabrico11y/licenses/send_wrapper-0.6.0/LICENSE-APACHE.txt": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/send_wrapper-0.6.0/LICENSE-MIT.txt": {
          "bytes": 1023,
          "sha256": "23f18e03dc49df91622fe2a76176497404e46ced8a715d9d2b67a7446571cca3"
        },
        "usr/share/doc/fabrico11y/licenses/seq-macro-0.3.6/LICENSE-APACHE": {
          "bytes": 9723,
          "sha256": "62c7a1e35f56406896d7aa7ca52d0cc0d272ac022b5d2796e7d6905db8a3636a"
        },
        "usr/share/doc/fabrico11y/licenses/seq-macro-0.3.6/LICENSE-MIT": {
          "bytes": 1023,
          "sha256": "23f18e03dc49df91622fe2a76176497404e46ced8a715d9d2b67a7446571cca3"
        },
        "usr/share/doc/fabrico11y/licenses/serde-1.0.228/LICENSE-APACHE": {
          "bytes": 9723,
          "sha256": "62c7a1e35f56406896d7aa7ca52d0cc0d272ac022b5d2796e7d6905db8a3636a"
        },
        "usr/share/doc/fabrico11y/licenses/serde-1.0.228/LICENSE-MIT": {
          "bytes": 1023,
          "sha256": "23f18e03dc49df91622fe2a76176497404e46ced8a715d9d2b67a7446571cca3"
        },
        "usr/share/doc/fabrico11y/licenses/serde_cbor_2-0.13.0/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/serde_cbor_2-0.13.0/LICENSE-MIT": {
          "bytes": 1051,
          "sha256": "e03e58ea9205f51989b7a50f450051b24e6516cc1f0b920222dcda992072be99"
        },
        "usr/share/doc/fabrico11y/licenses/serde_core-1.0.228/LICENSE-APACHE": {
          "bytes": 9723,
          "sha256": "62c7a1e35f56406896d7aa7ca52d0cc0d272ac022b5d2796e7d6905db8a3636a"
        },
        "usr/share/doc/fabrico11y/licenses/serde_core-1.0.228/LICENSE-MIT": {
          "bytes": 1023,
          "sha256": "23f18e03dc49df91622fe2a76176497404e46ced8a715d9d2b67a7446571cca3"
        },
        "usr/share/doc/fabrico11y/licenses/serde_derive-1.0.228/LICENSE-APACHE": {
          "bytes": 9723,
          "sha256": "62c7a1e35f56406896d7aa7ca52d0cc0d272ac022b5d2796e7d6905db8a3636a"
        },
        "usr/share/doc/fabrico11y/licenses/serde_derive-1.0.228/LICENSE-MIT": {
          "bytes": 1023,
          "sha256": "23f18e03dc49df91622fe2a76176497404e46ced8a715d9d2b67a7446571cca3"
        },
        "usr/share/doc/fabrico11y/licenses/serde_json-1.0.150/LICENSE-APACHE": {
          "bytes": 9723,
          "sha256": "62c7a1e35f56406896d7aa7ca52d0cc0d272ac022b5d2796e7d6905db8a3636a"
        },
        "usr/share/doc/fabrico11y/licenses/serde_json-1.0.150/LICENSE-MIT": {
          "bytes": 1023,
          "sha256": "23f18e03dc49df91622fe2a76176497404e46ced8a715d9d2b67a7446571cca3"
        },
        "usr/share/doc/fabrico11y/licenses/serde_path_to_error-0.1.20/LICENSE-APACHE": {
          "bytes": 9723,
          "sha256": "62c7a1e35f56406896d7aa7ca52d0cc0d272ac022b5d2796e7d6905db8a3636a"
        },
        "usr/share/doc/fabrico11y/licenses/serde_path_to_error-0.1.20/LICENSE-MIT": {
          "bytes": 1023,
          "sha256": "23f18e03dc49df91622fe2a76176497404e46ced8a715d9d2b67a7446571cca3"
        },
        "usr/share/doc/fabrico11y/licenses/serde_qs-0.15.0/LICENSE-APACHE": {
          "bytes": 9723,
          "sha256": "62c7a1e35f56406896d7aa7ca52d0cc0d272ac022b5d2796e7d6905db8a3636a"
        },
        "usr/share/doc/fabrico11y/licenses/serde_qs-0.15.0/LICENSE-MIT": {
          "bytes": 1118,
          "sha256": "91c134b29883adac1ecf292a09a3cb20789b304e72d199754696fd4ff10cce8e"
        },
        "usr/share/doc/fabrico11y/licenses/serde_spanned-1.1.2/LICENSE-APACHE": {
          "bytes": 11349,
          "sha256": "249fdb6694467dd615b259f7ddde07be3f8ae5a72cecebb0e24f6629af4215fe"
        },
        "usr/share/doc/fabrico11y/licenses/serde_spanned-1.1.2/LICENSE-MIT": {
          "bytes": 1062,
          "sha256": "6efb0476a1cc085077ed49357026d8c173bf33017278ef440f222fb9cbcb66e6"
        },
        "usr/share/doc/fabrico11y/licenses/server_fn-0.8.13/LICENSE": {
          "bytes": 1070,
          "sha256": "76356e713a0d1ea0bde549f4236b01c750100ab31790019843faa5aec449310f"
        },
        "usr/share/doc/fabrico11y/licenses/server_fn_macro-0.8.12/LICENSE.leptos-repository": {
          "bytes": 1070,
          "sha256": "76356e713a0d1ea0bde549f4236b01c750100ab31790019843faa5aec449310f"
        },
        "usr/share/doc/fabrico11y/licenses/server_fn_macro_default-0.8.6/LICENSE.leptos-repository": {
          "bytes": 1070,
          "sha256": "76356e713a0d1ea0bde549f4236b01c750100ab31790019843faa5aec449310f"
        },
        "usr/share/doc/fabrico11y/licenses/sha2-0.10.9/LICENSE-APACHE": {
          "bytes": 10849,
          "sha256": "a9040321c3712d8fd0b09cf52b17445de04a23a10165049ae187cd39e5c86be5"
        },
        "usr/share/doc/fabrico11y/licenses/sha2-0.10.9/LICENSE-MIT": {
          "bytes": 1138,
          "sha256": "b4eb00df6e2a4d22518fcaa6a2b4646f249b3a3c9814509b22bd2091f1392ff1"
        },
        "usr/share/doc/fabrico11y/licenses/shlex-2.0.1/LICENSE-APACHE": {
          "bytes": 566,
          "sha256": "553fffcd9b1cb158bc3e9edc35da85ca5c3b3d7d2e61c883ebcfa8a65814b583"
        },
        "usr/share/doc/fabrico11y/licenses/shlex-2.0.1/LICENSE-MIT": {
          "bytes": 1092,
          "sha256": "4455bf75a91154108304cb283e0fea9948c14f13e20d60887cf2552449dea3b1"
        },
        "usr/share/doc/fabrico11y/licenses/signal-hook-registry-1.4.8/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/signal-hook-registry-1.4.8/LICENSE-MIT": {
          "bytes": 1068,
          "sha256": "503558bfefe66ca15e4e3f7955b3cb0ec87fd52f29bf24b336af7bd00e946d5c"
        },
        "usr/share/doc/fabrico11y/licenses/slab-0.4.12/LICENSE": {
          "bytes": 1055,
          "sha256": "8ce0830173fdac609dfb4ea603fdc002c2f4af0dc9b1a005653f5da9cf534b18"
        },
        "usr/share/doc/fabrico11y/licenses/slotmap-1.1.1/LICENSE": {
          "bytes": 884,
          "sha256": "6cec81441b2ab2b5090954c1fb5d0bcca81b86487b5849061fa8952d20ef67d4"
        },
        "usr/share/doc/fabrico11y/licenses/smallvec-1.16.2/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/smallvec-1.16.2/LICENSE-MIT": {
          "bytes": 1072,
          "sha256": "0b28172679e0009b655da42797c03fd163a3379d5cfa67ba1f1655e974a2a1a9"
        },
        "usr/share/doc/fabrico11y/licenses/socket2-0.6.5/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/socket2-0.6.5/LICENSE-MIT": {
          "bytes": 1057,
          "sha256": "378f5840b258e2779c39418f3f2d7b2ba96f1c7917dd6be0713f88305dbda397"
        },
        "usr/share/doc/fabrico11y/licenses/source/base64urlsafedata-0.5.5.crate": {
          "bytes": 7087,
          "sha256": "b08e33815c87d8cadcddb1e74ac307368a3751fbe40c961538afa21a1899f21c"
        },
        "usr/share/doc/fabrico11y/licenses/source/convert_case_extras-0.2.0.crate": {
          "bytes": 5431,
          "sha256": "589c70f0faf8aa9d17787557d5eae854d7755cac50f5c3d12c81d3d57661cebb"
        },
        "usr/share/doc/fabrico11y/licenses/source/drain_filter_polyfill-0.1.3.crate": {
          "bytes": 3687,
          "sha256": "669a445ee724c5c69b1b06fe0b63e70a1c84bc9bb7d9696cd4f4e3ec45050408"
        },
        "usr/share/doc/fabrico11y/licenses/source/erased-0.1.2.crate": {
          "bytes": 3915,
          "sha256": "a1731451909bde27714eacba19c2566362a7f35224f52b153d3f42cf60f72472"
        },
        "usr/share/doc/fabrico11y/licenses/source/hydration_context-0.3.2.crate": {
          "bytes": 10323,
          "sha256": "285b05858fe7d58c5eff059f7b46c228fd86996d996c59eb35fc0340d174f640"
        },
        "usr/share/doc/fabrico11y/licenses/source/leptos-0.8.22-local.tar.gz": {
          "bytes": 92507,
          "sha256": "e48b08072b8fa4a3231b47d72059626b226993e20b2e68a211ebd2e07f4fb3d2"
        },
        "usr/share/doc/fabrico11y/licenses/source/leptos_hot_reload-0.8.7.crate": {
          "bytes": 18023,
          "sha256": "d84989bd3d604e66adbfe13a32bec2ea47bdcb6c9fcd643f784facbb32f6ef10"
        },
        "usr/share/doc/fabrico11y/licenses/source/leptos_macro-0.8.19.crate": {
          "bytes": 66351,
          "sha256": "0902af1e6947ffc7e906b7003a165f76f178dc711a47b74241025090b0c32a72"
        },
        "usr/share/doc/fabrico11y/licenses/source/manifest.json": {
          "bytes": 4026,
          "sha256": "383ef42fc431237b94bde3fdc796e28995f6b689c800d21f451bcb1e70c98bd6"
        },
        "usr/share/doc/fabrico11y/licenses/source/server_fn_macro-0.8.12.crate": {
          "bytes": 17931,
          "sha256": "ce79d7b6ab93f7994e5ff4999eb962f2aea370d7c3b91986eb75da738a8e65f9"
        },
        "usr/share/doc/fabrico11y/licenses/source/server_fn_macro_default-0.8.6.crate": {
          "bytes": 3645,
          "sha256": "d9a4f81a0d855f279c3448243138a55cbfdd9851da9341b9c1e5971b90089e61"
        },
        "usr/share/doc/fabrico11y/licenses/source/webauthn-attestation-ca-0.5.5.crate": {
          "bytes": 6474,
          "sha256": "6475c0bbd1a3f04afaa3e98880408c5be61680c5e6bd3c6f8c250990d5d3e18e"
        },
        "usr/share/doc/fabrico11y/licenses/source/webauthn-rs-0.5.5.crate": {
          "bytes": 29574,
          "sha256": "6c548915e0e92ee946bbf2aecf01ea21bef53d974b0793cc6732ba81a03fc422"
        },
        "usr/share/doc/fabrico11y/licenses/source/webauthn-rs-core-0.5.5.crate": {
          "bytes": 124373,
          "sha256": "296d2d501feb715d80b8e186fb88bab1073bca17f460303a1013d17b673bea6a"
        },
        "usr/share/doc/fabrico11y/licenses/source/webauthn-rs-proto-0.5.5.crate": {
          "bytes": 18465,
          "sha256": "c37393beac9c1ed1ca6dbb30b1e01783fb316ab3a45d90ecd48c99052dd7ef1e"
        },
        "usr/share/doc/fabrico11y/licenses/stable_deref_trait-1.2.1/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/stable_deref_trait-1.2.1/LICENSE-MIT": {
          "bytes": 1056,
          "sha256": "5e05b024f653a5ce199e77cbbbd42fb5553562ec714b819421ed0c3e552a75d7"
        },
        "usr/share/doc/fabrico11y/licenses/subtle-2.6.1/LICENSE": {
          "bytes": 1582,
          "sha256": "d1fc1bc0d155df60b2e7705b6b2ae02a05c96f948e1cec6e2fb86360b09f346b"
        },
        "usr/share/doc/fabrico11y/licenses/syn-2.0.119/LICENSE-APACHE": {
          "bytes": 9723,
          "sha256": "62c7a1e35f56406896d7aa7ca52d0cc0d272ac022b5d2796e7d6905db8a3636a"
        },
        "usr/share/doc/fabrico11y/licenses/syn-2.0.119/LICENSE-MIT": {
          "bytes": 1023,
          "sha256": "23f18e03dc49df91622fe2a76176497404e46ced8a715d9d2b67a7446571cca3"
        },
        "usr/share/doc/fabrico11y/licenses/syn-3.0.6/LICENSE-APACHE": {
          "bytes": 9723,
          "sha256": "62c7a1e35f56406896d7aa7ca52d0cc0d272ac022b5d2796e7d6905db8a3636a"
        },
        "usr/share/doc/fabrico11y/licenses/syn-3.0.6/LICENSE-MIT": {
          "bytes": 1023,
          "sha256": "23f18e03dc49df91622fe2a76176497404e46ced8a715d9d2b67a7446571cca3"
        },
        "usr/share/doc/fabrico11y/licenses/sync_wrapper-1.0.2/LICENSE": {
          "bytes": 10174,
          "sha256": "0d542e0c8804e39aa7f37eb00da5a762149dc682d7829451287e11b938e94594"
        },
        "usr/share/doc/fabrico11y/licenses/synstructure-0.13.2/LICENSE": {
          "bytes": 1052,
          "sha256": "219920e865eee70b7dcfc948a86b099e7f4fe2de01bcca2ca9a20c0a033f2b59"
        },
        "usr/share/doc/fabrico11y/licenses/synstructure-0.14.0/LICENSE": {
          "bytes": 1052,
          "sha256": "219920e865eee70b7dcfc948a86b099e7f4fe2de01bcca2ca9a20c0a033f2b59"
        },
        "usr/share/doc/fabrico11y/licenses/tachys-0.2.19/LICENSE": {
          "bytes": 1070,
          "sha256": "76356e713a0d1ea0bde549f4236b01c750100ab31790019843faa5aec449310f"
        },
        "usr/share/doc/fabrico11y/licenses/tempfile-3.27.0/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/tempfile-3.27.0/LICENSE-MIT": {
          "bytes": 1056,
          "sha256": "8b427f5bc501764575e52ba4f9d95673cf8f6d80a86d0d06599852e1a9a20a36"
        },
        "usr/share/doc/fabrico11y/licenses/thiserror-1.0.69/LICENSE-APACHE": {
          "bytes": 9723,
          "sha256": "62c7a1e35f56406896d7aa7ca52d0cc0d272ac022b5d2796e7d6905db8a3636a"
        },
        "usr/share/doc/fabrico11y/licenses/thiserror-1.0.69/LICENSE-MIT": {
          "bytes": 1023,
          "sha256": "23f18e03dc49df91622fe2a76176497404e46ced8a715d9d2b67a7446571cca3"
        },
        "usr/share/doc/fabrico11y/licenses/thiserror-2.0.21/LICENSE-APACHE": {
          "bytes": 9723,
          "sha256": "62c7a1e35f56406896d7aa7ca52d0cc0d272ac022b5d2796e7d6905db8a3636a"
        },
        "usr/share/doc/fabrico11y/licenses/thiserror-2.0.21/LICENSE-MIT": {
          "bytes": 1023,
          "sha256": "23f18e03dc49df91622fe2a76176497404e46ced8a715d9d2b67a7446571cca3"
        },
        "usr/share/doc/fabrico11y/licenses/thiserror-impl-1.0.69/LICENSE-APACHE": {
          "bytes": 9723,
          "sha256": "62c7a1e35f56406896d7aa7ca52d0cc0d272ac022b5d2796e7d6905db8a3636a"
        },
        "usr/share/doc/fabrico11y/licenses/thiserror-impl-1.0.69/LICENSE-MIT": {
          "bytes": 1023,
          "sha256": "23f18e03dc49df91622fe2a76176497404e46ced8a715d9d2b67a7446571cca3"
        },
        "usr/share/doc/fabrico11y/licenses/thiserror-impl-2.0.21/LICENSE-APACHE": {
          "bytes": 9723,
          "sha256": "62c7a1e35f56406896d7aa7ca52d0cc0d272ac022b5d2796e7d6905db8a3636a"
        },
        "usr/share/doc/fabrico11y/licenses/thiserror-impl-2.0.21/LICENSE-MIT": {
          "bytes": 1023,
          "sha256": "23f18e03dc49df91622fe2a76176497404e46ced8a715d9d2b67a7446571cca3"
        },
        "usr/share/doc/fabrico11y/licenses/throw_error-0.3.1/LICENSE": {
          "bytes": 1070,
          "sha256": "76356e713a0d1ea0bde549f4236b01c750100ab31790019843faa5aec449310f"
        },
        "usr/share/doc/fabrico11y/licenses/time-0.3.55/LICENSE-Apache": {
          "bytes": 10174,
          "sha256": "0d542e0c8804e39aa7f37eb00da5a762149dc682d7829451287e11b938e94594"
        },
        "usr/share/doc/fabrico11y/licenses/time-0.3.55/LICENSE-MIT": {
          "bytes": 1057,
          "sha256": "2537228d9a1b44a5dc595241349cae7090b326c8de165aaf89bfddef4a00d0fc"
        },
        "usr/share/doc/fabrico11y/licenses/time-core-0.1.9/LICENSE-Apache": {
          "bytes": 10174,
          "sha256": "0d542e0c8804e39aa7f37eb00da5a762149dc682d7829451287e11b938e94594"
        },
        "usr/share/doc/fabrico11y/licenses/time-core-0.1.9/LICENSE-MIT": {
          "bytes": 1057,
          "sha256": "2537228d9a1b44a5dc595241349cae7090b326c8de165aaf89bfddef4a00d0fc"
        },
        "usr/share/doc/fabrico11y/licenses/time-macros-0.2.32/LICENSE-Apache": {
          "bytes": 10174,
          "sha256": "0d542e0c8804e39aa7f37eb00da5a762149dc682d7829451287e11b938e94594"
        },
        "usr/share/doc/fabrico11y/licenses/time-macros-0.2.32/LICENSE-MIT": {
          "bytes": 1057,
          "sha256": "2537228d9a1b44a5dc595241349cae7090b326c8de165aaf89bfddef4a00d0fc"
        },
        "usr/share/doc/fabrico11y/licenses/tiny-keccak-2.0.2/LICENSE": {
          "bytes": 7048,
          "sha256": "a2010f343487d3f7618affe54f789f5487602331c0a8d03f49e9a7c547cf0499"
        },
        "usr/share/doc/fabrico11y/licenses/tinystr-0.8.4/LICENSE": {
          "bytes": 2195,
          "sha256": "f367c1b8e1aa262435251e442901da4607b4650e0e63a026f5044473ecfb90f2"
        },
        "usr/share/doc/fabrico11y/licenses/tokio-1.53.1/LICENSE": {
          "bytes": 1070,
          "sha256": "253cd04c6714889df2d32f3f64d669179a1c95c76ac43c40882c52eb06bc3552"
        },
        "usr/share/doc/fabrico11y/licenses/tokio-macros-2.7.2/LICENSE": {
          "bytes": 1102,
          "sha256": "0b83dc40cba89b9922bb84b0a9c7d2768ce37c1d7e138b7424fd4549915778c9"
        },
        "usr/share/doc/fabrico11y/licenses/tokio-rustls-0.26.5/LICENSE-APACHE": {
          "bytes": 10832,
          "sha256": "cc117d90b498b32b11a886f279b359da16a73c3b01efbb2f5cc004b20262334e"
        },
        "usr/share/doc/fabrico11y/licenses/tokio-rustls-0.26.5/LICENSE-MIT": {
          "bytes": 1056,
          "sha256": "e20fa2b8e0a2565f24a792b94b4bf4b6c2b9d36f781d8a9516e218a036e6677a"
        },
        "usr/share/doc/fabrico11y/licenses/tokio-util-0.7.19/LICENSE": {
          "bytes": 1070,
          "sha256": "253cd04c6714889df2d32f3f64d669179a1c95c76ac43c40882c52eb06bc3552"
        },
        "usr/share/doc/fabrico11y/licenses/toml-1.1.8+spec-1.1.0/LICENSE-APACHE": {
          "bytes": 11349,
          "sha256": "249fdb6694467dd615b259f7ddde07be3f8ae5a72cecebb0e24f6629af4215fe"
        },
        "usr/share/doc/fabrico11y/licenses/toml-1.1.8+spec-1.1.0/LICENSE-MIT": {
          "bytes": 1062,
          "sha256": "6efb0476a1cc085077ed49357026d8c173bf33017278ef440f222fb9cbcb66e6"
        },
        "usr/share/doc/fabrico11y/licenses/toml_datetime-1.1.2+spec-1.1.0/LICENSE-APACHE": {
          "bytes": 11349,
          "sha256": "249fdb6694467dd615b259f7ddde07be3f8ae5a72cecebb0e24f6629af4215fe"
        },
        "usr/share/doc/fabrico11y/licenses/toml_datetime-1.1.2+spec-1.1.0/LICENSE-MIT": {
          "bytes": 1062,
          "sha256": "6efb0476a1cc085077ed49357026d8c173bf33017278ef440f222fb9cbcb66e6"
        },
        "usr/share/doc/fabrico11y/licenses/toml_parser-1.1.5+spec-1.1.0/LICENSE-APACHE": {
          "bytes": 11349,
          "sha256": "249fdb6694467dd615b259f7ddde07be3f8ae5a72cecebb0e24f6629af4215fe"
        },
        "usr/share/doc/fabrico11y/licenses/toml_parser-1.1.5+spec-1.1.0/LICENSE-MIT": {
          "bytes": 1062,
          "sha256": "6efb0476a1cc085077ed49357026d8c173bf33017278ef440f222fb9cbcb66e6"
        },
        "usr/share/doc/fabrico11y/licenses/toml_writer-1.1.3+spec-1.1.0/LICENSE-APACHE": {
          "bytes": 11349,
          "sha256": "249fdb6694467dd615b259f7ddde07be3f8ae5a72cecebb0e24f6629af4215fe"
        },
        "usr/share/doc/fabrico11y/licenses/toml_writer-1.1.3+spec-1.1.0/LICENSE-MIT": {
          "bytes": 1062,
          "sha256": "6efb0476a1cc085077ed49357026d8c173bf33017278ef440f222fb9cbcb66e6"
        },
        "usr/share/doc/fabrico11y/licenses/tower-0.5.3/LICENSE": {
          "bytes": 1062,
          "sha256": "4249c8e6c5ebb85f97c77e6457c6fafc1066406eb8f1ef61e796fbdc5ff18482"
        },
        "usr/share/doc/fabrico11y/licenses/tower-layer-0.3.3/LICENSE": {
          "bytes": 1062,
          "sha256": "4249c8e6c5ebb85f97c77e6457c6fafc1066406eb8f1ef61e796fbdc5ff18482"
        },
        "usr/share/doc/fabrico11y/licenses/tower-service-0.3.3/LICENSE": {
          "bytes": 1062,
          "sha256": "4249c8e6c5ebb85f97c77e6457c6fafc1066406eb8f1ef61e796fbdc5ff18482"
        },
        "usr/share/doc/fabrico11y/licenses/tracing-0.1.44/LICENSE": {
          "bytes": 1062,
          "sha256": "898b1ae9821e98daf8964c8d6c7f61641f5f5aa78ad500020771c0939ee0dea1"
        },
        "usr/share/doc/fabrico11y/licenses/tracing-attributes-0.1.31/LICENSE": {
          "bytes": 1062,
          "sha256": "898b1ae9821e98daf8964c8d6c7f61641f5f5aa78ad500020771c0939ee0dea1"
        },
        "usr/share/doc/fabrico11y/licenses/tracing-core-0.1.36/LICENSE": {
          "bytes": 1062,
          "sha256": "898b1ae9821e98daf8964c8d6c7f61641f5f5aa78ad500020771c0939ee0dea1"
        },
        "usr/share/doc/fabrico11y/licenses/try-lock-0.2.5/LICENSE": {
          "bytes": 1096,
          "sha256": "c816a0749cdc6bf062a5111c159723de51b2bfac66a1dac2655abd9e6b1583eb"
        },
        "usr/share/doc/fabrico11y/licenses/turmoil-0.7.2/LICENSE": {
          "bytes": 1054,
          "sha256": "5325f6388485bd156c962137ab5d96b03b574214012f16c4d73efd3ecc109c15"
        },
        "usr/share/doc/fabrico11y/licenses/twox-hash-2.1.4/LICENSE.txt": {
          "bytes": 1080,
          "sha256": "f59bcb1c02654665f78a5f290bae76b6358137675f6459f51e6d474a4623d8ea"
        },
        "usr/share/doc/fabrico11y/licenses/typed-builder-0.23.2/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/typed-builder-0.23.2/LICENSE-MIT": {
          "bytes": 1023,
          "sha256": "23f18e03dc49df91622fe2a76176497404e46ced8a715d9d2b67a7446571cca3"
        },
        "usr/share/doc/fabrico11y/licenses/typed-builder-macro-0.23.2/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/typed-builder-macro-0.23.2/LICENSE-MIT": {
          "bytes": 1023,
          "sha256": "23f18e03dc49df91622fe2a76176497404e46ced8a715d9d2b67a7446571cca3"
        },
        "usr/share/doc/fabrico11y/licenses/typenum-1.20.1/LICENSE": {
          "bytes": 17,
          "sha256": "db11fec9946737df39ca3898d9cd8c10ec6f6c3a884a6802b0ad0b81b4e8f23a"
        },
        "usr/share/doc/fabrico11y/licenses/typenum-1.20.1/LICENSE-APACHE": {
          "bytes": 10835,
          "sha256": "516b24e051bf5630880ebbd55c40a25ce9552ebaf8970a53e8976eb70e522406"
        },
        "usr/share/doc/fabrico11y/licenses/typenum-1.20.1/LICENSE-MIT": {
          "bytes": 1083,
          "sha256": "a825bd853ab71619a4923d7b4311221427848070ff44d990da39b0b274c1683f"
        },
        "usr/share/doc/fabrico11y/licenses/unarray-0.1.4/LICENSE-APACHE": {
          "bytes": 11357,
          "sha256": "c71d239df91726fc519c6eb72d318ec65820627232b2f796219e87dcf35d0ab4"
        },
        "usr/share/doc/fabrico11y/licenses/unarray-0.1.4/LICENSE-MIT": {
          "bytes": 1069,
          "sha256": "002c2696d92b5c8cf956c11072baa58eaf9f6ade995c031ea635c6a1ee342ad1"
        },
        "usr/share/doc/fabrico11y/licenses/unicode-ident-1.0.26/LICENSE-APACHE": {
          "bytes": 9723,
          "sha256": "62c7a1e35f56406896d7aa7ca52d0cc0d272ac022b5d2796e7d6905db8a3636a"
        },
        "usr/share/doc/fabrico11y/licenses/unicode-ident-1.0.26/LICENSE-MIT": {
          "bytes": 1023,
          "sha256": "23f18e03dc49df91622fe2a76176497404e46ced8a715d9d2b67a7446571cca3"
        },
        "usr/share/doc/fabrico11y/licenses/unicode-ident-1.0.26/LICENSE-UNICODE": {
          "bytes": 1995,
          "sha256": "f7db81051789b729fea528a63ec4c938fdcb93d9d61d97dc8cc2e9df6d47f2a1"
        },
        "usr/share/doc/fabrico11y/licenses/unicode-segmentation-1.13.3/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/unicode-segmentation-1.13.3/LICENSE-MIT": {
          "bytes": 1071,
          "sha256": "7b63ecd5f1902af1b63729947373683c32745c16a10e8e6292e2e2dcd7e90ae0"
        },
        "usr/share/doc/fabrico11y/licenses/unicode-xid-0.2.6/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/unicode-xid-0.2.6/LICENSE-MIT": {
          "bytes": 1071,
          "sha256": "7b63ecd5f1902af1b63729947373683c32745c16a10e8e6292e2e2dcd7e90ae0"
        },
        "usr/share/doc/fabrico11y/licenses/untrusted-0.9.0/LICENSE.txt": {
          "bytes": 769,
          "sha256": "7abd9b6960dcf7d4d0a48606a5b71bfe37d472db68d70637f3a58a56785f1621"
        },
        "usr/share/doc/fabrico11y/licenses/ureq-3.3.0/LICENSE-APACHE": {
          "bytes": 11357,
          "sha256": "c71d239df91726fc519c6eb72d318ec65820627232b2f796219e87dcf35d0ab4"
        },
        "usr/share/doc/fabrico11y/licenses/ureq-3.3.0/LICENSE-MIT": {
          "bytes": 1072,
          "sha256": "7e5886959f67f8c75063a9d55cd3cb08c5a8cbea9a944fa1df2d4ae038f53721"
        },
        "usr/share/doc/fabrico11y/licenses/ureq-proto-0.6.0/LICENSE-MIT.txt": {
          "bytes": 1055,
          "sha256": "5b460f37be48ac4cf2181596181cc6cae432fc2caae05944873f380730829a4b"
        },
        "usr/share/doc/fabrico11y/licenses/url-2.5.8/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/url-2.5.8/LICENSE-MIT": {
          "bytes": 1072,
          "sha256": "b38f11f6096706e6de553dabe2a7ed142d59b6fa8c97e290c67496154745cdd5"
        },
        "usr/share/doc/fabrico11y/licenses/utf8-zero-0.8.1/LICENSE-APACHE": {
          "bytes": 9723,
          "sha256": "62c7a1e35f56406896d7aa7ca52d0cc0d272ac022b5d2796e7d6905db8a3636a"
        },
        "usr/share/doc/fabrico11y/licenses/utf8-zero-0.8.1/LICENSE-MIT": {
          "bytes": 1023,
          "sha256": "23f18e03dc49df91622fe2a76176497404e46ced8a715d9d2b67a7446571cca3"
        },
        "usr/share/doc/fabrico11y/licenses/utf8_iter-1.0.4/LICENSE-APACHE": {
          "bytes": 11358,
          "sha256": "cfc7749b96f63bd31c3c42b5c471bf756814053e847c10f3eb003417bc523d30"
        },
        "usr/share/doc/fabrico11y/licenses/utf8_iter-1.0.4/LICENSE-MIT": {
          "bytes": 1053,
          "sha256": "3fa4ca83dcc9237839b1bdeb2e6d16bdfb5ec0c5ce42b24694d8bbf0dcbef72c"
        },
        "usr/share/doc/fabrico11y/licenses/uuid-1.28.0/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/uuid-1.28.0/LICENSE-MIT": {
          "bytes": 1157,
          "sha256": "436bc5a105d8e57dcd8778730f3754f7bf39c14d2f530e4cde4bd2d17a83ec3d"
        },
        "usr/share/doc/fabrico11y/licenses/vcpkg-0.2.15/LICENSE-APACHE": {
          "bytes": 11050,
          "sha256": "60c93a31f490375aadf64098b75f10715010379541021e00261045d7800611d3"
        },
        "usr/share/doc/fabrico11y/licenses/vcpkg-0.2.15/LICENSE-MIT": {
          "bytes": 1082,
          "sha256": "016d20f335060a70e79d9fcf8dfaa6201114d65d592211f4bdfb8ae9ca2bc1dc"
        },
        "usr/share/doc/fabrico11y/licenses/version_check-0.9.5/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/version_check-0.9.5/LICENSE-MIT": {
          "bytes": 1085,
          "sha256": "b7e650f3fce5c53249d1cdc608b54df156a97edd636cf9d23498d0cfe7aec63e"
        },
        "usr/share/doc/fabrico11y/licenses/wait-timeout-0.2.1/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/wait-timeout-0.2.1/LICENSE-MIT": {
          "bytes": 1057,
          "sha256": "378f5840b258e2779c39418f3f2d7b2ba96f1c7917dd6be0713f88305dbda397"
        },
        "usr/share/doc/fabrico11y/licenses/walkdir-2.5.0/COPYING": {
          "bytes": 126,
          "sha256": "01c266bced4a434da0051174d6bee16a4c82cf634e2679b6155d40d75012390f"
        },
        "usr/share/doc/fabrico11y/licenses/walkdir-2.5.0/LICENSE-MIT": {
          "bytes": 1081,
          "sha256": "0f96a83840e146e43c0ec96a22ec1f392e0680e6c1226e6f3ba87e0740af850f"
        },
        "usr/share/doc/fabrico11y/licenses/want-0.3.1/LICENSE": {
          "bytes": 1063,
          "sha256": "a65f5d0a945d267751344c95665945b90c030ea107faf5c85d518929886187da"
        },
        "usr/share/doc/fabrico11y/licenses/wasi-0.11.1+wasi-snapshot-preview1/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/wasi-0.11.1+wasi-snapshot-preview1/LICENSE-Apache-2.0_WITH_LLVM-exception": {
          "bytes": 12243,
          "sha256": "268872b9816f90fd8e85db5a28d33f8150ebb8dd016653fb39ef1f94f2686bc5"
        },
        "usr/share/doc/fabrico11y/licenses/wasi-0.11.1+wasi-snapshot-preview1/LICENSE-MIT": {
          "bytes": 1023,
          "sha256": "23f18e03dc49df91622fe2a76176497404e46ced8a715d9d2b67a7446571cca3"
        },
        "usr/share/doc/fabrico11y/licenses/wasip2-1.0.4+wasi-0.2.12/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/wasip2-1.0.4+wasi-0.2.12/LICENSE-Apache-2.0_WITH_LLVM-exception": {
          "bytes": 12243,
          "sha256": "268872b9816f90fd8e85db5a28d33f8150ebb8dd016653fb39ef1f94f2686bc5"
        },
        "usr/share/doc/fabrico11y/licenses/wasip2-1.0.4+wasi-0.2.12/LICENSE-MIT": {
          "bytes": 1023,
          "sha256": "23f18e03dc49df91622fe2a76176497404e46ced8a715d9d2b67a7446571cca3"
        },
        "usr/share/doc/fabrico11y/licenses/wasm-bindgen-0.2.129/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/wasm-bindgen-0.2.129/LICENSE-MIT": {
          "bytes": 1057,
          "sha256": "378f5840b258e2779c39418f3f2d7b2ba96f1c7917dd6be0713f88305dbda397"
        },
        "usr/share/doc/fabrico11y/licenses/wasm-bindgen-futures-0.4.79/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/wasm-bindgen-futures-0.4.79/LICENSE-MIT": {
          "bytes": 1057,
          "sha256": "378f5840b258e2779c39418f3f2d7b2ba96f1c7917dd6be0713f88305dbda397"
        },
        "usr/share/doc/fabrico11y/licenses/wasm-bindgen-macro-0.2.129/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/wasm-bindgen-macro-0.2.129/LICENSE-MIT": {
          "bytes": 1057,
          "sha256": "378f5840b258e2779c39418f3f2d7b2ba96f1c7917dd6be0713f88305dbda397"
        },
        "usr/share/doc/fabrico11y/licenses/wasm-bindgen-macro-support-0.2.129/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/wasm-bindgen-macro-support-0.2.129/LICENSE-MIT": {
          "bytes": 1057,
          "sha256": "378f5840b258e2779c39418f3f2d7b2ba96f1c7917dd6be0713f88305dbda397"
        },
        "usr/share/doc/fabrico11y/licenses/wasm-bindgen-shared-0.2.129/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/wasm-bindgen-shared-0.2.129/LICENSE-MIT": {
          "bytes": 1057,
          "sha256": "378f5840b258e2779c39418f3f2d7b2ba96f1c7917dd6be0713f88305dbda397"
        },
        "usr/share/doc/fabrico11y/licenses/wasm-streams-0.5.0/LICENSE-APACHE": {
          "bytes": 9723,
          "sha256": "62c7a1e35f56406896d7aa7ca52d0cc0d272ac022b5d2796e7d6905db8a3636a"
        },
        "usr/share/doc/fabrico11y/licenses/wasm-streams-0.5.0/LICENSE-MIT": {
          "bytes": 1023,
          "sha256": "23f18e03dc49df91622fe2a76176497404e46ced8a715d9d2b67a7446571cca3"
        },
        "usr/share/doc/fabrico11y/licenses/wasm_split_helpers-0.2.3/LICENSE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/wasm_split_macros-0.2.2/LICENSE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/web-sys-0.3.106/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/web-sys-0.3.106/LICENSE-MIT": {
          "bytes": 1057,
          "sha256": "378f5840b258e2779c39418f3f2d7b2ba96f1c7917dd6be0713f88305dbda397"
        },
        "usr/share/doc/fabrico11y/licenses/webauthn-attestation-ca-0.5.5/LICENSE.md": {
          "bytes": 16727,
          "sha256": "32ee9dbf6196874fc9d406c54a888a6c4cbb9aa4a7f35b46befeaff43a78fe85"
        },
        "usr/share/doc/fabrico11y/licenses/webauthn-rs-0.5.5/LICENSE.md": {
          "bytes": 16727,
          "sha256": "32ee9dbf6196874fc9d406c54a888a6c4cbb9aa4a7f35b46befeaff43a78fe85"
        },
        "usr/share/doc/fabrico11y/licenses/webauthn-rs-core-0.5.5/LICENSE.md": {
          "bytes": 16727,
          "sha256": "32ee9dbf6196874fc9d406c54a888a6c4cbb9aa4a7f35b46befeaff43a78fe85"
        },
        "usr/share/doc/fabrico11y/licenses/webauthn-rs-proto-0.5.5/LICENSE.md": {
          "bytes": 16727,
          "sha256": "32ee9dbf6196874fc9d406c54a888a6c4cbb9aa4a7f35b46befeaff43a78fe85"
        },
        "usr/share/doc/fabrico11y/licenses/winapi-util-0.1.11/COPYING": {
          "bytes": 126,
          "sha256": "01c266bced4a434da0051174d6bee16a4c82cf634e2679b6155d40d75012390f"
        },
        "usr/share/doc/fabrico11y/licenses/winapi-util-0.1.11/LICENSE-MIT": {
          "bytes": 1081,
          "sha256": "cb3c929a05e6cbc9de9ab06a4c57eeb60ca8c724bef6c138c87d3a577e27aa14"
        },
        "usr/share/doc/fabrico11y/licenses/windows-core-0.62.2/license-apache-2.0": {
          "bytes": 11351,
          "sha256": "c16f8dcf1a368b83be78d826ea23de4079fe1b4469a0ab9ee20563f37ff3d44b"
        },
        "usr/share/doc/fabrico11y/licenses/windows-core-0.62.2/license-mit": {
          "bytes": 1141,
          "sha256": "c2cfccb812fe482101a8f04597dfc5a9991a6b2748266c47ac91b6a5aae15383"
        },
        "usr/share/doc/fabrico11y/licenses/windows-implement-0.60.2/license-apache-2.0": {
          "bytes": 11351,
          "sha256": "c16f8dcf1a368b83be78d826ea23de4079fe1b4469a0ab9ee20563f37ff3d44b"
        },
        "usr/share/doc/fabrico11y/licenses/windows-implement-0.60.2/license-mit": {
          "bytes": 1141,
          "sha256": "c2cfccb812fe482101a8f04597dfc5a9991a6b2748266c47ac91b6a5aae15383"
        },
        "usr/share/doc/fabrico11y/licenses/windows-interface-0.59.3/license-apache-2.0": {
          "bytes": 11351,
          "sha256": "c16f8dcf1a368b83be78d826ea23de4079fe1b4469a0ab9ee20563f37ff3d44b"
        },
        "usr/share/doc/fabrico11y/licenses/windows-interface-0.59.3/license-mit": {
          "bytes": 1141,
          "sha256": "c2cfccb812fe482101a8f04597dfc5a9991a6b2748266c47ac91b6a5aae15383"
        },
        "usr/share/doc/fabrico11y/licenses/windows-link-0.2.1/license-apache-2.0": {
          "bytes": 11351,
          "sha256": "c16f8dcf1a368b83be78d826ea23de4079fe1b4469a0ab9ee20563f37ff3d44b"
        },
        "usr/share/doc/fabrico11y/licenses/windows-link-0.2.1/license-mit": {
          "bytes": 1141,
          "sha256": "c2cfccb812fe482101a8f04597dfc5a9991a6b2748266c47ac91b6a5aae15383"
        },
        "usr/share/doc/fabrico11y/licenses/windows-result-0.4.1/license-apache-2.0": {
          "bytes": 11351,
          "sha256": "c16f8dcf1a368b83be78d826ea23de4079fe1b4469a0ab9ee20563f37ff3d44b"
        },
        "usr/share/doc/fabrico11y/licenses/windows-result-0.4.1/license-mit": {
          "bytes": 1141,
          "sha256": "c2cfccb812fe482101a8f04597dfc5a9991a6b2748266c47ac91b6a5aae15383"
        },
        "usr/share/doc/fabrico11y/licenses/windows-strings-0.5.1/license-apache-2.0": {
          "bytes": 11351,
          "sha256": "c16f8dcf1a368b83be78d826ea23de4079fe1b4469a0ab9ee20563f37ff3d44b"
        },
        "usr/share/doc/fabrico11y/licenses/windows-strings-0.5.1/license-mit": {
          "bytes": 1141,
          "sha256": "c2cfccb812fe482101a8f04597dfc5a9991a6b2748266c47ac91b6a5aae15383"
        },
        "usr/share/doc/fabrico11y/licenses/windows-sys-0.52.0/license-apache-2.0": {
          "bytes": 11351,
          "sha256": "c16f8dcf1a368b83be78d826ea23de4079fe1b4469a0ab9ee20563f37ff3d44b"
        },
        "usr/share/doc/fabrico11y/licenses/windows-sys-0.52.0/license-mit": {
          "bytes": 1141,
          "sha256": "c2cfccb812fe482101a8f04597dfc5a9991a6b2748266c47ac91b6a5aae15383"
        },
        "usr/share/doc/fabrico11y/licenses/windows-sys-0.61.2/license-apache-2.0": {
          "bytes": 11351,
          "sha256": "c16f8dcf1a368b83be78d826ea23de4079fe1b4469a0ab9ee20563f37ff3d44b"
        },
        "usr/share/doc/fabrico11y/licenses/windows-sys-0.61.2/license-mit": {
          "bytes": 1141,
          "sha256": "c2cfccb812fe482101a8f04597dfc5a9991a6b2748266c47ac91b6a5aae15383"
        },
        "usr/share/doc/fabrico11y/licenses/windows-targets-0.52.6/license-apache-2.0": {
          "bytes": 11351,
          "sha256": "c16f8dcf1a368b83be78d826ea23de4079fe1b4469a0ab9ee20563f37ff3d44b"
        },
        "usr/share/doc/fabrico11y/licenses/windows-targets-0.52.6/license-mit": {
          "bytes": 1141,
          "sha256": "c2cfccb812fe482101a8f04597dfc5a9991a6b2748266c47ac91b6a5aae15383"
        },
        "usr/share/doc/fabrico11y/licenses/windows_aarch64_gnullvm-0.52.6/license-apache-2.0": {
          "bytes": 11351,
          "sha256": "c16f8dcf1a368b83be78d826ea23de4079fe1b4469a0ab9ee20563f37ff3d44b"
        },
        "usr/share/doc/fabrico11y/licenses/windows_aarch64_gnullvm-0.52.6/license-mit": {
          "bytes": 1141,
          "sha256": "c2cfccb812fe482101a8f04597dfc5a9991a6b2748266c47ac91b6a5aae15383"
        },
        "usr/share/doc/fabrico11y/licenses/windows_aarch64_msvc-0.52.6/license-apache-2.0": {
          "bytes": 11351,
          "sha256": "c16f8dcf1a368b83be78d826ea23de4079fe1b4469a0ab9ee20563f37ff3d44b"
        },
        "usr/share/doc/fabrico11y/licenses/windows_aarch64_msvc-0.52.6/license-mit": {
          "bytes": 1141,
          "sha256": "c2cfccb812fe482101a8f04597dfc5a9991a6b2748266c47ac91b6a5aae15383"
        },
        "usr/share/doc/fabrico11y/licenses/windows_i686_gnu-0.52.6/license-apache-2.0": {
          "bytes": 11351,
          "sha256": "c16f8dcf1a368b83be78d826ea23de4079fe1b4469a0ab9ee20563f37ff3d44b"
        },
        "usr/share/doc/fabrico11y/licenses/windows_i686_gnu-0.52.6/license-mit": {
          "bytes": 1141,
          "sha256": "c2cfccb812fe482101a8f04597dfc5a9991a6b2748266c47ac91b6a5aae15383"
        },
        "usr/share/doc/fabrico11y/licenses/windows_i686_gnullvm-0.52.6/license-apache-2.0": {
          "bytes": 11351,
          "sha256": "c16f8dcf1a368b83be78d826ea23de4079fe1b4469a0ab9ee20563f37ff3d44b"
        },
        "usr/share/doc/fabrico11y/licenses/windows_i686_gnullvm-0.52.6/license-mit": {
          "bytes": 1141,
          "sha256": "c2cfccb812fe482101a8f04597dfc5a9991a6b2748266c47ac91b6a5aae15383"
        },
        "usr/share/doc/fabrico11y/licenses/windows_i686_msvc-0.52.6/license-apache-2.0": {
          "bytes": 11351,
          "sha256": "c16f8dcf1a368b83be78d826ea23de4079fe1b4469a0ab9ee20563f37ff3d44b"
        },
        "usr/share/doc/fabrico11y/licenses/windows_i686_msvc-0.52.6/license-mit": {
          "bytes": 1141,
          "sha256": "c2cfccb812fe482101a8f04597dfc5a9991a6b2748266c47ac91b6a5aae15383"
        },
        "usr/share/doc/fabrico11y/licenses/windows_x86_64_gnu-0.52.6/license-apache-2.0": {
          "bytes": 11351,
          "sha256": "c16f8dcf1a368b83be78d826ea23de4079fe1b4469a0ab9ee20563f37ff3d44b"
        },
        "usr/share/doc/fabrico11y/licenses/windows_x86_64_gnu-0.52.6/license-mit": {
          "bytes": 1141,
          "sha256": "c2cfccb812fe482101a8f04597dfc5a9991a6b2748266c47ac91b6a5aae15383"
        },
        "usr/share/doc/fabrico11y/licenses/windows_x86_64_gnullvm-0.52.6/license-apache-2.0": {
          "bytes": 11351,
          "sha256": "c16f8dcf1a368b83be78d826ea23de4079fe1b4469a0ab9ee20563f37ff3d44b"
        },
        "usr/share/doc/fabrico11y/licenses/windows_x86_64_gnullvm-0.52.6/license-mit": {
          "bytes": 1141,
          "sha256": "c2cfccb812fe482101a8f04597dfc5a9991a6b2748266c47ac91b6a5aae15383"
        },
        "usr/share/doc/fabrico11y/licenses/windows_x86_64_msvc-0.52.6/license-apache-2.0": {
          "bytes": 11351,
          "sha256": "c16f8dcf1a368b83be78d826ea23de4079fe1b4469a0ab9ee20563f37ff3d44b"
        },
        "usr/share/doc/fabrico11y/licenses/windows_x86_64_msvc-0.52.6/license-mit": {
          "bytes": 1141,
          "sha256": "c2cfccb812fe482101a8f04597dfc5a9991a6b2748266c47ac91b6a5aae15383"
        },
        "usr/share/doc/fabrico11y/licenses/winnow-1.0.4/LICENSE-MIT": {
          "bytes": 1023,
          "sha256": "cb5aedb296c5246d1f22e9099f925a65146f9f0d6b4eebba97fd27a6cdbbab2d"
        },
        "usr/share/doc/fabrico11y/licenses/wit-bindgen-0.57.1/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/wit-bindgen-0.57.1/LICENSE-Apache-2.0_WITH_LLVM-exception": {
          "bytes": 12243,
          "sha256": "268872b9816f90fd8e85db5a28d33f8150ebb8dd016653fb39ef1f94f2686bc5"
        },
        "usr/share/doc/fabrico11y/licenses/wit-bindgen-0.57.1/LICENSE-MIT": {
          "bytes": 1023,
          "sha256": "23f18e03dc49df91622fe2a76176497404e46ced8a715d9d2b67a7446571cca3"
        },
        "usr/share/doc/fabrico11y/licenses/writeable-0.6.4/LICENSE": {
          "bytes": 2195,
          "sha256": "f367c1b8e1aa262435251e442901da4607b4650e0e63a026f5044473ecfb90f2"
        },
        "usr/share/doc/fabrico11y/licenses/x509-parser-0.16.0/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/x509-parser-0.16.0/LICENSE-MIT": {
          "bytes": 1060,
          "sha256": "a5c61b93b6ee1d104af9920cf020ff3c7efe818e31fe562c72261847a728f513"
        },
        "usr/share/doc/fabrico11y/licenses/xxhash-rust-0.8.19/LICENSE": {
          "bytes": 1338,
          "sha256": "c9bff75738922193e67fa726fa225535870d2aa1059f91452c411736284ad566"
        },
        "usr/share/doc/fabrico11y/licenses/yoke-0.8.3/LICENSE": {
          "bytes": 2195,
          "sha256": "f367c1b8e1aa262435251e442901da4607b4650e0e63a026f5044473ecfb90f2"
        },
        "usr/share/doc/fabrico11y/licenses/yoke-derive-0.8.4/LICENSE": {
          "bytes": 2195,
          "sha256": "f367c1b8e1aa262435251e442901da4607b4650e0e63a026f5044473ecfb90f2"
        },
        "usr/share/doc/fabrico11y/licenses/zerocopy-0.8.59/LICENSE-APACHE": {
          "bytes": 11350,
          "sha256": "9d185ac6703c4b0453974c0d85e9eee43e6941009296bb1f5eb0b54e2329e9f3"
        },
        "usr/share/doc/fabrico11y/licenses/zerocopy-0.8.59/LICENSE-BSD": {
          "bytes": 1275,
          "sha256": "83c1763356e822adde0a2cae748d938a73fdc263849ccff6b27776dff213bd32"
        },
        "usr/share/doc/fabrico11y/licenses/zerocopy-0.8.59/LICENSE-MIT": {
          "bytes": 1060,
          "sha256": "1a2f5c12ddc934d58956aa5dbdd3255fe55fd957633ab7d0d39e4f0daa73f7df"
        },
        "usr/share/doc/fabrico11y/licenses/zerocopy-derive-0.8.59/LICENSE-APACHE": {
          "bytes": 11350,
          "sha256": "9d185ac6703c4b0453974c0d85e9eee43e6941009296bb1f5eb0b54e2329e9f3"
        },
        "usr/share/doc/fabrico11y/licenses/zerocopy-derive-0.8.59/LICENSE-BSD": {
          "bytes": 1275,
          "sha256": "83c1763356e822adde0a2cae748d938a73fdc263849ccff6b27776dff213bd32"
        },
        "usr/share/doc/fabrico11y/licenses/zerocopy-derive-0.8.59/LICENSE-MIT": {
          "bytes": 1060,
          "sha256": "1a2f5c12ddc934d58956aa5dbdd3255fe55fd957633ab7d0d39e4f0daa73f7df"
        },
        "usr/share/doc/fabrico11y/licenses/zerofrom-0.1.8/LICENSE": {
          "bytes": 2195,
          "sha256": "f367c1b8e1aa262435251e442901da4607b4650e0e63a026f5044473ecfb90f2"
        },
        "usr/share/doc/fabrico11y/licenses/zerofrom-derive-0.1.8/LICENSE": {
          "bytes": 2195,
          "sha256": "f367c1b8e1aa262435251e442901da4607b4650e0e63a026f5044473ecfb90f2"
        },
        "usr/share/doc/fabrico11y/licenses/zeroize-1.9.0/LICENSE-APACHE": {
          "bytes": 11358,
          "sha256": "cfc7749b96f63bd31c3c42b5c471bf756814053e847c10f3eb003417bc523d30"
        },
        "usr/share/doc/fabrico11y/licenses/zeroize-1.9.0/LICENSE-MIT": {
          "bytes": 1082,
          "sha256": "8c7516d4b27b1e495be5e38b612298b63de48d05f49cdac94f70f3cd70f8864b"
        },
        "usr/share/doc/fabrico11y/licenses/zerotrie-0.2.5/LICENSE": {
          "bytes": 2195,
          "sha256": "f367c1b8e1aa262435251e442901da4607b4650e0e63a026f5044473ecfb90f2"
        },
        "usr/share/doc/fabrico11y/licenses/zerovec-0.11.8/LICENSE": {
          "bytes": 2195,
          "sha256": "f367c1b8e1aa262435251e442901da4607b4650e0e63a026f5044473ecfb90f2"
        },
        "usr/share/doc/fabrico11y/licenses/zerovec-derive-0.11.6/LICENSE": {
          "bytes": 2195,
          "sha256": "f367c1b8e1aa262435251e442901da4607b4650e0e63a026f5044473ecfb90f2"
        },
        "usr/share/doc/fabrico11y/licenses/zmij-1.0.23/LICENSE-MIT": {
          "bytes": 1023,
          "sha256": "23f18e03dc49df91622fe2a76176497404e46ced8a715d9d2b67a7446571cca3"
        },
        "usr/share/doc/fabrico11y/licenses/zstd-0.14.0/LICENSE": {
          "bytes": 1501,
          "sha256": "ce4868c8e4ebe47a7d4b3c93dbf6b802033e5ae2fa7638098173f80836daac60"
        },
        "usr/share/doc/fabrico11y/licenses/zstd-safe-8.0.0/LICENSE": {
          "bytes": 1501,
          "sha256": "ce4868c8e4ebe47a7d4b3c93dbf6b802033e5ae2fa7638098173f80836daac60"
        },
        "usr/share/doc/fabrico11y/licenses/zstd-sys-2.1.0+zstd.1.5.7/LICENSE": {
          "bytes": 1501,
          "sha256": "ce4868c8e4ebe47a7d4b3c93dbf6b802033e5ae2fa7638098173f80836daac60"
        },
        "usr/share/doc/fabrico11y/licenses/zstd-sys-2.1.0+zstd.1.5.7/LICENSE.BSD-3-Clause": {
          "bytes": 1614,
          "sha256": "bf7017a73a95ea63bf3716b13ec2bcd79c92942356e3408c6fb66332bad6d977"
        },
        "usr/share/fabrico11y/console/asset-manifest.json": {
          "bytes": 1357,
          "sha256": "e932e8107137c5fcc0a793d7fa1843a5f5c481ef102ab4626b37a49e5c14bf98"
        },
        "usr/share/fabrico11y/console/bootstrap.js": {
          "bytes": 2977,
          "sha256": "0a1fdef47eaf62e60eb4633f41d996057276a5b58ca765004c189e7754e622dc"
        },
        "usr/share/fabrico11y/console/console-headers.json": {
          "bytes": 353,
          "sha256": "5efc8513b8d0674372d3b4eefd166ad7fc1679cb1013589cdc553b8b5ca0ca1b"
        },
        "usr/share/fabrico11y/console/fabric-ui-3cbacd55691bebe0.js": {
          "bytes": 38357,
          "sha256": "3944c979727bae3eb7a68f6447b5a769ab140b054f555184d6d4a02d2859dc46"
        },
        "usr/share/fabrico11y/console/fabric-ui-3cbacd55691bebe0_bg.wasm": {
          "bytes": 4262355,
          "sha256": "fbb9cf4263f19abe77a0288b6d7dda3446a8e7e8a0336ee4e3eab8c8a8403bed"
        },
        "usr/share/fabrico11y/console/icon-192.png": {
          "bytes": 2832,
          "sha256": "3e6f173c20fbf0205f8600a4a8f88d838287dc22707a85382672721f90fc5059"
        },
        "usr/share/fabrico11y/console/icon-512.png": {
          "bytes": 211223,
          "sha256": "faceeecb3623e14dcc0f2d67d255315b4525563290726e77b1bc08ec5c971487"
        },
        "usr/share/fabrico11y/console/icon.svg": {
          "bytes": 555,
          "sha256": "755d6fb11d4b47df84b6c9e99b5e3cb9c3f51813e89bb9b749143d15e4fef31f"
        },
        "usr/share/fabrico11y/console/index.html": {
          "bytes": 1552,
          "sha256": "cb090e14a0aa798e67889c05fd1d44436eeecabc0138e6d7c72126972825adeb"
        },
        "usr/share/fabrico11y/console/manifest.webmanifest": {
          "bytes": 493,
          "sha256": "916b510de6b87a351cdc6f13961028c9079e9f140366def969fa820bd7ecd34d"
        },
        "usr/share/fabrico11y/console/service-worker.js": {
          "bytes": 1761,
          "sha256": "134d679fa90aead4ca3fb29cea69b423c0067ee8ce687d4d217c989c363777d3"
        },
        "usr/share/fabrico11y/console/style-26a297f072a45410.css": {
          "bytes": 20305,
          "sha256": "3b906a97f5866191aa73a1ee5d71fae207bf0a80bca5cc21e94bf80ce2fb2a16"
        }
      },
      "script_identity": {
        "control": {
          "mode": 420,
          "bytes": 435,
          "sha256": "0fc33495f2850d4a52193d0e5c29d468d28411f152eb8d520ce24c36d822d72c"
        },
        "postinst": {
          "mode": 493,
          "bytes": 383,
          "sha256": "1209e0bd1e3639a9671db970649f3b541fcc9b855f2a617e026edf1db362d7a2"
        },
        "postrm": {
          "mode": 493,
          "bytes": 296,
          "sha256": "4bde85526aaf874cfa996ad5b3347719fb6b5b62ee2aefeac263d702b8bbe34c"
        },
        "preinst": {
          "mode": 493,
          "bytes": 944,
          "sha256": "f861abe9b0bd40be67236c15c56b01840172438dfe3d73035038183b374dbf76"
        },
        "prerm": {
          "mode": 493,
          "bytes": 145,
          "sha256": "f5fdd114edcd31e58980a438d3070359efd89d47019cfc45d09eea0c2e26989f"
        }
      },
      "tar_header_identity": {
        "control.tar.xz": [
          {
            "name": ".",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./control",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 458,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./postinst",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 383,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./postrm",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 296,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./preinst",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 944,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./prerm",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 145,
            "linkname": "",
            "type": "0"
          }
        ],
        "data.tar.xz": [
          {
            "name": ".",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/bin",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/bin/fabric-node",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 4247384,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/bin/fabric-server",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 21084896,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/bin/fabricctl",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 3867016,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/lib",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/lib/systemd",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/lib/systemd/system",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/lib/systemd/system/fabrico11y-node.service",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1199,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/lib/systemd/system/fabrico11y-server.service",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1453,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/lib/systemd/system/system-fabrico11y.slice",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 317,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/lib/sysusers.d",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/lib/sysusers.d/fabrico11y.conf",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 262,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/LICENSE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 11358,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/NOTICE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 99,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/THIRD-PARTY-NOTICES.json",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 128216,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/examples",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/examples/access.conf.example",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 502,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/examples/node.conf.example",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1480,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/examples/server.conf.example",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1475,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/ahash-0.8.12",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/ahash-0.8.12/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10847,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/ahash-0.8.12/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1057,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/aho-corasick-1.1.5",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/aho-corasick-1.1.5/COPYING",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 126,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/aho-corasick-1.1.5/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1081,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/android_system_properties-0.1.6",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/android_system_properties-0.1.6/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 554,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/android_system_properties-0.1.6/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1080,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/any_spawner-0.3.0",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/any_spawner-0.3.0/LICENSE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1070,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/anyhow-1.0.104",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/anyhow-1.0.104/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 9723,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/anyhow-1.0.104/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1023,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/arc-swap-1.9.2",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/arc-swap-1.9.2/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10847,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/arc-swap-1.9.2/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1063,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/arrow-array-60.0.0",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/arrow-array-60.0.0/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1077,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/arrow-array-60.0.0/LICENSE.txt",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 11358,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/arrow-array-60.0.0/NOTICE.txt",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 470,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/arrow-buffer-60.0.0",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/arrow-buffer-60.0.0/LICENSE.txt",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 11358,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/arrow-buffer-60.0.0/NOTICE.txt",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 470,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/arrow-cmp-60.0.0",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/arrow-cmp-60.0.0/LICENSE.txt",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 11358,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/arrow-cmp-60.0.0/NOTICE.txt",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 470,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/arrow-data-60.0.0",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/arrow-data-60.0.0/LICENSE.txt",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 11358,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/arrow-data-60.0.0/NOTICE.txt",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 470,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/arrow-ipc-60.0.0",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/arrow-ipc-60.0.0/LICENSE.txt",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 11358,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/arrow-ipc-60.0.0/NOTICE.txt",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 470,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/arrow-schema-60.0.0",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/arrow-schema-60.0.0/LICENSE.txt",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 11358,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/arrow-schema-60.0.0/NOTICE.txt",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 470,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/arrow-select-60.0.0",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/arrow-select-60.0.0/LICENSE.txt",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 11358,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/arrow-select-60.0.0/NOTICE.txt",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 470,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/asn1-rs-0.6.2",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/asn1-rs-0.6.2/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10847,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/asn1-rs-0.6.2/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1060,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/asn1-rs-derive-0.5.1",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/asn1-rs-derive-0.5.1/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10847,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/asn1-rs-derive-0.5.1/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1060,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/asn1-rs-impl-0.2.0",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/asn1-rs-impl-0.2.0/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10847,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/asn1-rs-impl-0.2.0/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1060,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/async-lock-3.4.2",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/async-lock-3.4.2/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10847,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/async-lock-3.4.2/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1023,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/async-once-cell-0.5.4",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/async-once-cell-0.5.4/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 11346,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/async-once-cell-0.5.4/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1059,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/async-trait-0.1.92",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/async-trait-0.1.92/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 9723,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/async-trait-0.1.92/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1023,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/atomic-waker-1.1.2",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/atomic-waker-1.1.2/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10847,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/atomic-waker-1.1.2/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1023,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/atomic-waker-1.1.2/LICENSE-THIRD-PARTY",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1849,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/attribute-derive-0.11.0",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/attribute-derive-0.11.0/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 11357,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/attribute-derive-0.11.0/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1075,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/attribute-derive-macro-0.11.0",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/attribute-derive-macro-0.11.0/LICENSE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1075,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/autocfg-1.5.1",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/autocfg-1.5.1/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10847,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/autocfg-1.5.1/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1054,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/axum-0.8.9",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/axum-0.8.9/LICENSE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1061,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/axum-core-0.5.6",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/axum-core-0.5.6/LICENSE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1080,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/axum-server-0.8.0",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/axum-server-0.8.0/LICENSE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1064,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/base16-0.2.1",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/base16-0.2.1/LICENSE-CC0",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 7048,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/base64-0.21.7",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/base64-0.21.7/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10847,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/base64-0.21.7/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1076,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/base64-0.22.1",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/base64-0.22.1/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10847,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/base64-0.22.1/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1076,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/base64-0.23.1",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/base64-0.23.1/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10847,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/base64-0.23.1/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1093,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/base64urlsafedata-0.5.5",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/base64urlsafedata-0.5.5/LICENSE.md",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 16727,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/bit-set-0.8.0",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/bit-set-0.8.0/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10850,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/bit-set-0.8.0/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1071,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/bit-vec-0.8.0",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/bit-vec-0.8.0/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10850,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/bit-vec-0.8.0/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1071,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/bitflags-2.13.2",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/bitflags-2.13.2/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10847,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/bitflags-2.13.2/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1071,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/block-buffer-0.10.4",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/block-buffer-0.10.4/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10849,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/block-buffer-0.10.4/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1082,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/bumpalo-3.20.3",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/bumpalo-3.20.3/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10847,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/bumpalo-3.20.3/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1059,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/bytes-1.11.1",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/bytes-1.11.1/LICENSE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1055,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/camino-1.2.6",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/camino-1.2.6/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10847,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/camino-1.2.6/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1023,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/cc-1.5.1",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/cc-1.5.1/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10847,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/cc-1.5.1/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1057,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/cfg-if-1.0.5",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/cfg-if-1.0.5/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10847,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/cfg-if-1.0.5/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1057,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/chrono-0.4.45",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/chrono-0.4.45/LICENSE.txt",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 12307,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/codee-0.3.5",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/codee-0.3.5/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10173,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/codee-0.3.5/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1067,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/collection_literals-1.0.3",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/collection_literals-1.0.3/LICENSE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1075,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/config-0.15.27",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/config-0.15.27/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 11349,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/config-0.15.27/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1062,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/const-random-0.1.18",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/const-random-0.1.18/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10847,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/const-random-0.1.18/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1060,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/const-random-macro-0.1.16",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/const-random-macro-0.1.16/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10847,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/const-random-macro-0.1.16/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1060,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/const-str-1.1.0",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/const-str-1.1.0/LICENSE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1068,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/const_format-0.2.36",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/const_format-0.2.36/LICENSE-ZLIB.md",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 855,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/const_format_proc_macros-0.2.34",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/const_format_proc_macros-0.2.34/LICENSE-ZLIB.md",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 855,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/const_str_slice_concat-0.1.0",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/const_str_slice_concat-0.1.0/LICENSE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1070,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/convert_case-0.11.0",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/convert_case-0.11.0/LICENSE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1062,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/convert_case-0.6.0",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/convert_case-0.6.0/LICENSE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1069,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/convert_case_extras-0.2.0",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/convert_case_extras-0.2.0/STANDARD-TERMS-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1023,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/core-foundation-sys-0.8.7",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/core-foundation-sys-0.8.7/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10847,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/core-foundation-sys-0.8.7/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1067,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/cpufeatures-0.2.17",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/cpufeatures-0.2.17/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10849,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/cpufeatures-0.2.17/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1082,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/crc32fast-1.5.2",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/crc32fast-1.5.2/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 11358,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/crc32fast-1.5.2/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1097,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/crunchy-0.2.4",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/crunchy-0.2.4/LICENSE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1082,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/crypto-common-0.1.7",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/crypto-common-0.1.7/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10849,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/crypto-common-0.1.7/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1065,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/data-encoding-2.11.1",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/data-encoding-2.11.1/LICENSE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1121,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/der-parser-9.0.0",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/der-parser-9.0.0/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10847,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/der-parser-9.0.0/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1060,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/deranged-0.5.8",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/deranged-0.5.8/LICENSE-Apache",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 11349,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/deranged-0.5.8/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1062,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/derive-where-1.7.0",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/derive-where-1.7.0/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 11358,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/derive-where-1.7.0/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1075,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/digest-0.10.7",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/digest-0.10.7/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10849,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/digest-0.10.7/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1057,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/displaydoc-0.2.7",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/displaydoc-0.2.7/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10847,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/displaydoc-0.2.7/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1023,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/drain_filter_polyfill-0.1.3",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/drain_filter_polyfill-0.1.3/STANDARD-TERMS-Apache-2.0",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 11358,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/either-1.18.0",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/either-1.18.0/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10847,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/either-1.18.0/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1043,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/either_of-0.1.9",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/either_of-0.1.9/LICENSE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1070,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/equivalent-1.0.2",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/equivalent-1.0.2/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10847,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/equivalent-1.0.2/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1049,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/erased-0.1.2",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/erased-0.1.2/STANDARD-TERMS-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1023,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/errno-0.3.14",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/errno-0.3.14/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10847,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/errno-0.3.14/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1054,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/event-listener-5.4.2",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/event-listener-5.4.2/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10847,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/event-listener-5.4.2/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1023,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/event-listener-strategy-0.5.4",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/event-listener-strategy-0.5.4/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10847,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/event-listener-strategy-0.5.4/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1023,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/fastrand-2.5.0",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/fastrand-2.5.0/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10847,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/fastrand-2.5.0/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1023,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/find-msvc-tools-0.1.14",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/find-msvc-tools-0.1.14/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10847,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/find-msvc-tools-0.1.14/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1057,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/flatbuffers-25.12.19",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/flatbuffers-25.12.19/LICENSE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 11358,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/fnv-1.0.7",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/fnv-1.0.7/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10847,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/fnv-1.0.7/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1056,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/foreign-types-0.3.2",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/foreign-types-0.3.2/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 11358,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/foreign-types-0.3.2/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1072,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/foreign-types-shared-0.1.1",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/foreign-types-shared-0.1.1/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 11358,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/foreign-types-shared-0.1.1/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1072,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/form_urlencoded-1.2.2",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/form_urlencoded-1.2.2/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10847,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/form_urlencoded-1.2.2/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1072,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/fs-err-3.1.3",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/fs-err-3.1.3/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 11048,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/fs-err-3.1.3/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1046,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/futures-0.3.34",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/futures-0.3.34/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10874,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/futures-0.3.34/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1094,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/futures-channel-0.3.34",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/futures-channel-0.3.34/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10874,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/futures-channel-0.3.34/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1094,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/futures-core-0.3.34",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/futures-core-0.3.34/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10874,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/futures-core-0.3.34/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1094,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/futures-executor-0.3.34",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/futures-executor-0.3.34/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10874,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/futures-executor-0.3.34/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1094,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/futures-io-0.3.34",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/futures-io-0.3.34/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10874,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/futures-io-0.3.34/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1094,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/futures-macro-0.3.34",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/futures-macro-0.3.34/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10874,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/futures-macro-0.3.34/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1094,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/futures-sink-0.3.34",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/futures-sink-0.3.34/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10874,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/futures-sink-0.3.34/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1094,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/futures-task-0.3.34",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/futures-task-0.3.34/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10874,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/futures-task-0.3.34/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1094,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/futures-util-0.3.34",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/futures-util-0.3.34/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10874,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/futures-util-0.3.34/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1094,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/generic-array-0.14.7",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/generic-array-0.14.7/LICENSE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1107,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/getrandom-0.2.17",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/getrandom-0.2.17/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10849,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/getrandom-0.2.17/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1130,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/getrandom-0.3.4",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/getrandom-0.3.4/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10849,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/getrandom-0.3.4/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1130,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/getrandom-0.4.3",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/getrandom-0.4.3/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10849,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/getrandom-0.4.3/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1130,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/gloo-net-0.6.0",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/gloo-net-0.6.0/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10847,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/gloo-net-0.6.0/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1078,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/gloo-utils-0.2.0",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/gloo-utils-0.2.0/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10847,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/gloo-utils-0.2.0/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1078,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/guardian-1.3.0",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/guardian-1.3.0/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10847,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/guardian-1.3.0/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1079,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/h2-0.4.19",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/h2-0.4.19/LICENSE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1054,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/half-2.7.1",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/half-2.7.1/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10173,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/half-2.7.1/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1036,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/hashbrown-0.17.1",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/hashbrown-0.17.1/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10847,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/hashbrown-0.17.1/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1060,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/hex-0.4.3",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/hex-0.4.3/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 11358,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/hex-0.4.3/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1125,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/html-escape-0.2.15",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/html-escape-0.2.15/LICENSE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1078,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/http-1.5.0",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/http-1.5.0/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10835,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/http-1.5.0/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1059,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/http-body-1.1.0",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/http-body-1.1.0/LICENSE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1083,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/http-body-util-0.1.5",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/http-body-util-0.1.5/LICENSE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1083,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/httparse-1.10.1",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/httparse-1.10.1/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10847,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/httparse-1.10.1/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1063,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/httpdate-1.0.3",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/httpdate-1.0.3/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10255,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/httpdate-1.0.3/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1051,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/hydration_context-0.3.2",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/hydration_context-0.3.2/LICENSE.leptos-repository",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1070,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/hyper-1.11.1",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/hyper-1.11.1/LICENSE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1062,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/hyper-util-0.1.21",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/hyper-util-0.1.21/LICENSE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1062,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/iana-time-zone-0.1.65",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/iana-time-zone-0.1.65/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10832,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/iana-time-zone-0.1.65/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1059,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/iana-time-zone-haiku-0.1.2",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/iana-time-zone-haiku-0.1.2/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10832,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/iana-time-zone-haiku-0.1.2/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1059,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/icu_collections-2.3.0",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/icu_collections-2.3.0/LICENSE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 2195,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/icu_locale_core-2.3.0",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/icu_locale_core-2.3.0/LICENSE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 2195,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/icu_normalizer-2.3.0",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/icu_normalizer-2.3.0/LICENSE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 2195,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/icu_normalizer_data-2.3.0",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/icu_normalizer_data-2.3.0/LICENSE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 2195,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/icu_properties-2.3.0",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/icu_properties-2.3.0/LICENSE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 2195,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/icu_properties_data-2.3.0",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/icu_properties_data-2.3.0/LICENSE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 2195,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/icu_provider-2.3.1",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/icu_provider-2.3.1/LICENSE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 2195,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/idna-1.1.0",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/idna-1.1.0/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10847,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/idna-1.1.0/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1072,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/idna_adapter-1.2.2",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/idna_adapter-1.2.2/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10847,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/idna_adapter-1.2.2/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1062,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/indexmap-2.14.2",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/indexmap-2.14.2/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10847,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/indexmap-2.14.2/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1049,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/interpolator-0.5.0",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/interpolator-0.5.0/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 11357,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/interpolator-0.5.0/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1075,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/itertools-0.14.0",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/itertools-0.14.0/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10847,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/itertools-0.14.0/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1043,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/itoa-1.0.18",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/itoa-1.0.18/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 9723,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/itoa-1.0.18/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1023,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/jobserver-0.1.35",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/jobserver-0.1.35/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10847,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/jobserver-0.1.35/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1057,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/js-sys-0.3.106",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/js-sys-0.3.106/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10847,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/js-sys-0.3.106/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1057,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/konst-0.2.20",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/konst-0.2.20/LICENSE-ZLIB.md",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 855,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/konst_macro_rules-0.2.19",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/konst_macro_rules-0.2.19/LICENSE-ZLIB.md",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 855,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/lazy_static-1.5.1",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/lazy_static-1.5.1/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10847,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/lazy_static-1.5.1/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1023,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/leptos-0.8.22",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/leptos-0.8.22/LICENSE.leptos-repository",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1070,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/leptos_config-0.8.10",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/leptos_config-0.8.10/LICENSE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1070,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/leptos_dom-0.8.8",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/leptos_dom-0.8.8/LICENSE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1070,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/leptos_hot_reload-0.8.7",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/leptos_hot_reload-0.8.7/LICENSE.leptos-repository",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1070,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/leptos_macro-0.8.19",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/leptos_macro-0.8.19/LICENSE.leptos-repository",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1070,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/leptos_server-0.8.8",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/leptos_server-0.8.8/LICENSE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1070,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/libc-0.2.189",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/libc-0.2.189/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 9723,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/libc-0.2.189/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1066,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/libm-0.2.16",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/libm-0.2.16/LICENSE.txt",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 14088,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/linux-raw-sys-0.12.1",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/linux-raw-sys-0.12.1/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10847,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/linux-raw-sys-0.12.1/LICENSE-Apache-2.0_WITH_LLVM-exception",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 12243,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/linux-raw-sys-0.12.1/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1023,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/litemap-0.8.3",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/litemap-0.8.3/LICENSE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 2195,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/log-0.4.34",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/log-0.4.34/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10847,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/log-0.4.34/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1071,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/manyhow-0.14.0",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/manyhow-0.14.0/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 11357,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/manyhow-0.14.0/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1075,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/manyhow-macros-0.14.0",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/manyhow-macros-0.14.0/LICENSE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1075,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/matchit-0.8.4",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/matchit-0.8.4/LICENSE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1071,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/matchit-0.8.4/LICENSE.httprouter",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1522,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/memchr-2.8.3",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/memchr-2.8.3/COPYING",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 126,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/memchr-2.8.3/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1081,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/mime-0.3.17",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/mime-0.3.17/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10847,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/mime-0.3.17/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1058,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/minimal-lexical-0.2.1",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/minimal-lexical-0.2.1/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10850,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/minimal-lexical-0.2.1/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1023,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/minimal-lexical-0.2.1/LICENSE.md",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 2003,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/mio-1.2.3",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/mio-1.2.3/LICENSE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1082,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/next_tuple-0.1.0",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/next_tuple-0.1.0/LICENSE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1070,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/nom-7.1.3",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/nom-7.1.3/LICENSE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1065,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/num-bigint-0.4.8",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/num-bigint-0.4.8/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10847,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/num-bigint-0.4.8/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1071,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/num-bigint-0.5.1",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/num-bigint-0.5.1/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10847,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/num-bigint-0.5.1/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1071,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/num-complex-0.4.6",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/num-complex-0.4.6/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10847,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/num-complex-0.4.6/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1071,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/num-conv-0.2.2",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/num-conv-0.2.2/LICENSE-Apache",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10174,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/num-conv-0.2.2/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1050,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/num-integer-0.1.47",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/num-integer-0.1.47/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10847,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/num-integer-0.1.47/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1071,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/num-traits-0.2.19",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/num-traits-0.2.19/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10847,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/num-traits-0.2.19/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1071,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/oco_ref-0.2.1",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/oco_ref-0.2.1/LICENSE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1070,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/oid-registry-0.7.1",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/oid-registry-0.7.1/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10847,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/oid-registry-0.7.1/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1060,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/once_cell-1.21.4",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/once_cell-1.21.4/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10847,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/once_cell-1.21.4/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1023,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/openssl-0.10.81",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/openssl-0.10.81/LICENSE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 618,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/openssl-0.10.81/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 11358,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/openssl-macros-0.1.1",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/openssl-macros-0.1.1/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 11358,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/openssl-macros-0.1.1/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1058,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/openssl-sys-0.9.117",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/openssl-sys-0.9.117/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1057,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/opentelemetry-0.33.0",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/opentelemetry-0.33.0/LICENSE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 11357,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/opentelemetry-proto-0.33.0",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/opentelemetry-proto-0.33.0/LICENSE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 11357,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/opentelemetry_sdk-0.33.0",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/opentelemetry_sdk-0.33.0/LICENSE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 11357,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/or_poisoned-0.1.0",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/or_poisoned-0.1.0/LICENSE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1070,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/parking-2.2.1",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/parking-2.2.1/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10847,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/parking-2.2.1/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1023,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/parking-2.2.1/LICENSE-THIRD-PARTY",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 451,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/parquet-60.0.0",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/parquet-60.0.0/LICENSE.txt",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 11358,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/parquet-60.0.0/NOTICE.txt",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 470,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/pastey-0.1.1",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/pastey-0.1.1/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 9723,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/pastey-0.1.1/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1023,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/pastey-0.2.3",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/pastey-0.2.3/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 9723,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/pastey-0.2.3/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1023,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/pathdiff-0.2.3",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/pathdiff-0.2.3/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10847,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/pathdiff-0.2.3/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1023,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/percent-encoding-2.3.2",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/percent-encoding-2.3.2/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10847,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/percent-encoding-2.3.2/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1072,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/pin-project-1.1.13",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/pin-project-1.1.13/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10174,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/pin-project-1.1.13/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1023,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/pin-project-internal-1.1.13",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/pin-project-internal-1.1.13/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10174,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/pin-project-internal-1.1.13/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1023,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/pin-project-lite-0.2.17",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/pin-project-lite-0.2.17/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10174,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/pin-project-lite-0.2.17/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1023,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/pkg-config-0.3.34",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/pkg-config-0.3.34/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10847,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/pkg-config-0.3.34/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1057,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/portable-atomic-1.15.0",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/portable-atomic-1.15.0/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10174,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/portable-atomic-1.15.0/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1023,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/potential_utf-0.1.6",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/potential_utf-0.1.6/LICENSE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 2195,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/powerfmt-0.2.1",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/powerfmt-0.2.1/LICENSE-Apache",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 11349,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/powerfmt-0.2.1/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1062,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/ppv-lite86-0.2.21",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/ppv-lite86-0.2.21/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10854,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/ppv-lite86-0.2.21/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1076,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/prettyplease-0.3.0",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/prettyplease-0.3.0/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 9723,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/prettyplease-0.3.0/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1023,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/proc-macro-utils-0.10.0",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/proc-macro-utils-0.10.0/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 11357,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/proc-macro-utils-0.10.0/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1075,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/proc-macro2-1.0.107",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/proc-macro2-1.0.107/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 9723,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/proc-macro2-1.0.107/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1023,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/proc-macro2-diagnostics-0.11.0",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/proc-macro2-diagnostics-0.11.0/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 9723,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/proc-macro2-diagnostics-0.11.0/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1085,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/proptest-1.11.0",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/proptest-1.11.0/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10847,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/proptest-1.11.0/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1060,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/prost-0.14.4",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/prost-0.14.4/LICENSE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10847,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/prost-derive-0.14.4",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/prost-derive-0.14.4/LICENSE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10847,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/quick-error-1.2.3",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/quick-error-1.2.3/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 11358,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/quick-error-1.2.3/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1070,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/quote-1.0.47",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/quote-1.0.47/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 9723,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/quote-1.0.47/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1023,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/quote-use-0.9.0",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/quote-use-0.9.0/LICENSE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1057,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/quote-use-macros-0.9.0",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/quote-use-macros-0.9.0/LICENSE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1057,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/r-efi-5.3.0",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/r-efi-5.3.0/AUTHORS",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 3693,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/r-efi-6.0.0",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/r-efi-6.0.0/AUTHORS",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 3733,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/rand-0.9.5",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/rand-0.9.5/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 9724,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/rand-0.9.5/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1117,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/rand_chacha-0.9.0",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/rand_chacha-0.9.0/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 9724,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/rand_chacha-0.9.0/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1117,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/rand_core-0.9.5",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/rand_core-0.9.5/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10282,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/rand_core-0.9.5/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1117,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/rand_distr-0.5.1",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/rand_distr-0.5.1/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10282,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/rand_distr-0.5.1/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1070,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/rand_xorshift-0.4.0",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/rand_xorshift-0.4.0/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 9724,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/rand_xorshift-0.4.0/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1117,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/reactive_graph-0.2.15",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/reactive_graph-0.2.15/LICENSE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1070,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/reactive_stores-0.4.4",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/reactive_stores-0.4.4/LICENSE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1070,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/reactive_stores_macro-0.4.4",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/reactive_stores_macro-0.4.4/LICENSE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1070,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/regex-1.13.1",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/regex-1.13.1/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10847,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/regex-1.13.1/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1071,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/regex-automata-0.4.18",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/regex-automata-0.4.18/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10847,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/regex-automata-0.4.18/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1071,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/regex-syntax-0.8.11",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/regex-syntax-0.8.11/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10847,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/regex-syntax-0.8.11/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1071,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/ring-0.17.14",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/ring-0.17.14/LICENSE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 499,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/ring-0.17.14/LICENSE-BoringSSL",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 14870,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/ring-0.17.14/LICENSE-other-bits",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 731,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/rstml-0.13.1",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/rstml-0.13.1/LICENSE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1097,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/rustc-hash-2.1.3",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/rustc-hash-2.1.3/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 9722,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/rustc-hash-2.1.3/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1022,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/rustc_version-0.4.1",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/rustc_version-0.4.1/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10847,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/rustc_version-0.4.1/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1071,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/rusticata-macros-4.1.0",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/rusticata-macros-4.1.0/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10847,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/rusticata-macros-4.1.0/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1060,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/rustix-1.1.5",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/rustix-1.1.5/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10847,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/rustix-1.1.5/LICENSE-Apache-2.0_WITH_LLVM-exception",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 12243,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/rustix-1.1.5/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1023,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/rustls-0.23.45",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/rustls-0.23.45/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10847,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/rustls-0.23.45/LICENSE-ISC",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 775,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/rustls-0.23.45/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1082,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/rustls-pki-types-1.15.1",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/rustls-pki-types-1.15.1/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10835,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/rustls-pki-types-1.15.1/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1080,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/rustls-webpki-0.103.15",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/rustls-webpki-0.103.15/LICENSE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 916,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/rustversion-1.0.23",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/rustversion-1.0.23/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 9723,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/rustversion-1.0.23/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1023,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/rusty-fork-0.3.1",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/rusty-fork-0.3.1/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10847,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/rusty-fork-0.3.1/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1060,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/same-file-1.0.6",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/same-file-1.0.6/COPYING",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 126,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/same-file-1.0.6/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1081,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/scoped-tls-1.0.1",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/scoped-tls-1.0.1/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10847,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/scoped-tls-1.0.1/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1057,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/semver-1.0.28",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/semver-1.0.28/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 9723,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/semver-1.0.28/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1023,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/send_wrapper-0.6.0",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/send_wrapper-0.6.0/LICENSE-APACHE.txt",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10847,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/send_wrapper-0.6.0/LICENSE-MIT.txt",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1023,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/seq-macro-0.3.6",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/seq-macro-0.3.6/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 9723,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/seq-macro-0.3.6/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1023,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/serde-1.0.228",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/serde-1.0.228/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 9723,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/serde-1.0.228/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1023,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/serde_cbor_2-0.13.0",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/serde_cbor_2-0.13.0/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10847,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/serde_cbor_2-0.13.0/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1051,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/serde_core-1.0.228",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/serde_core-1.0.228/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 9723,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/serde_core-1.0.228/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1023,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/serde_derive-1.0.228",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/serde_derive-1.0.228/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 9723,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/serde_derive-1.0.228/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1023,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/serde_json-1.0.150",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/serde_json-1.0.150/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 9723,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/serde_json-1.0.150/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1023,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/serde_path_to_error-0.1.20",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/serde_path_to_error-0.1.20/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 9723,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/serde_path_to_error-0.1.20/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1023,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/serde_qs-0.15.0",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/serde_qs-0.15.0/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 9723,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/serde_qs-0.15.0/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1118,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/serde_spanned-1.1.2",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/serde_spanned-1.1.2/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 11349,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/serde_spanned-1.1.2/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1062,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/server_fn-0.8.13",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/server_fn-0.8.13/LICENSE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1070,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/server_fn_macro-0.8.12",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/server_fn_macro-0.8.12/LICENSE.leptos-repository",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1070,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/server_fn_macro_default-0.8.6",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/server_fn_macro_default-0.8.6/LICENSE.leptos-repository",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1070,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/sha2-0.10.9",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/sha2-0.10.9/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10849,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/sha2-0.10.9/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1138,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/shlex-2.0.1",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/shlex-2.0.1/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 566,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/shlex-2.0.1/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1092,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/signal-hook-registry-1.4.8",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/signal-hook-registry-1.4.8/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10847,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/signal-hook-registry-1.4.8/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1068,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/slab-0.4.12",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/slab-0.4.12/LICENSE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1055,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/slotmap-1.1.1",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/slotmap-1.1.1/LICENSE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 884,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/smallvec-1.16.2",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/smallvec-1.16.2/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10847,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/smallvec-1.16.2/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1072,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/socket2-0.6.5",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/socket2-0.6.5/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10847,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/socket2-0.6.5/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1057,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/source",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/source/base64urlsafedata-0.5.5.crate",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 7087,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/source/convert_case_extras-0.2.0.crate",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 5431,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/source/drain_filter_polyfill-0.1.3.crate",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 3687,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/source/erased-0.1.2.crate",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 3915,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/source/hydration_context-0.3.2.crate",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10323,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/source/leptos-0.8.22-local.tar.gz",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 92507,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/source/leptos_hot_reload-0.8.7.crate",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 18023,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/source/leptos_macro-0.8.19.crate",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 66351,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/source/manifest.json",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 4026,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/source/server_fn_macro-0.8.12.crate",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 17931,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/source/server_fn_macro_default-0.8.6.crate",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 3645,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/source/webauthn-attestation-ca-0.5.5.crate",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 6474,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/source/webauthn-rs-0.5.5.crate",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 29574,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/source/webauthn-rs-core-0.5.5.crate",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 124373,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/source/webauthn-rs-proto-0.5.5.crate",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 18465,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/stable_deref_trait-1.2.1",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/stable_deref_trait-1.2.1/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10847,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/stable_deref_trait-1.2.1/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1056,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/subtle-2.6.1",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/subtle-2.6.1/LICENSE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1582,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/syn-2.0.119",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/syn-2.0.119/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 9723,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/syn-2.0.119/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1023,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/syn-3.0.6",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/syn-3.0.6/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 9723,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/syn-3.0.6/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1023,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/sync_wrapper-1.0.2",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/sync_wrapper-1.0.2/LICENSE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10174,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/synstructure-0.13.2",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/synstructure-0.13.2/LICENSE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1052,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/synstructure-0.14.0",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/synstructure-0.14.0/LICENSE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1052,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/tachys-0.2.19",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/tachys-0.2.19/LICENSE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1070,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/tempfile-3.27.0",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/tempfile-3.27.0/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10847,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/tempfile-3.27.0/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1056,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/thiserror-1.0.69",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/thiserror-1.0.69/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 9723,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/thiserror-1.0.69/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1023,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/thiserror-2.0.21",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/thiserror-2.0.21/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 9723,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/thiserror-2.0.21/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1023,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/thiserror-impl-1.0.69",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/thiserror-impl-1.0.69/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 9723,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/thiserror-impl-1.0.69/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1023,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/thiserror-impl-2.0.21",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/thiserror-impl-2.0.21/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 9723,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/thiserror-impl-2.0.21/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1023,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/throw_error-0.3.1",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/throw_error-0.3.1/LICENSE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1070,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/time-0.3.55",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/time-0.3.55/LICENSE-Apache",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10174,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/time-0.3.55/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1057,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/time-core-0.1.9",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/time-core-0.1.9/LICENSE-Apache",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10174,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/time-core-0.1.9/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1057,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/time-macros-0.2.32",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/time-macros-0.2.32/LICENSE-Apache",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10174,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/time-macros-0.2.32/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1057,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/tiny-keccak-2.0.2",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/tiny-keccak-2.0.2/LICENSE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 7048,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/tinystr-0.8.4",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/tinystr-0.8.4/LICENSE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 2195,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/tokio-1.53.1",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/tokio-1.53.1/LICENSE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1070,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/tokio-macros-2.7.2",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/tokio-macros-2.7.2/LICENSE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1102,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/tokio-rustls-0.26.5",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/tokio-rustls-0.26.5/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10832,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/tokio-rustls-0.26.5/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1056,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/tokio-util-0.7.19",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/tokio-util-0.7.19/LICENSE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1070,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/toml-1.1.8+spec-1.1.0",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/toml-1.1.8+spec-1.1.0/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 11349,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/toml-1.1.8+spec-1.1.0/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1062,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/toml_datetime-1.1.2+spec-1.1.0",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/toml_datetime-1.1.2+spec-1.1.0/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 11349,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/toml_datetime-1.1.2+spec-1.1.0/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1062,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/toml_parser-1.1.5+spec-1.1.0",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/toml_parser-1.1.5+spec-1.1.0/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 11349,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/toml_parser-1.1.5+spec-1.1.0/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1062,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/toml_writer-1.1.3+spec-1.1.0",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/toml_writer-1.1.3+spec-1.1.0/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 11349,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/toml_writer-1.1.3+spec-1.1.0/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1062,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/tower-0.5.3",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/tower-0.5.3/LICENSE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1062,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/tower-layer-0.3.3",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/tower-layer-0.3.3/LICENSE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1062,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/tower-service-0.3.3",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/tower-service-0.3.3/LICENSE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1062,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/tracing-0.1.44",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/tracing-0.1.44/LICENSE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1062,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/tracing-attributes-0.1.31",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/tracing-attributes-0.1.31/LICENSE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1062,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/tracing-core-0.1.36",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/tracing-core-0.1.36/LICENSE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1062,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/try-lock-0.2.5",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/try-lock-0.2.5/LICENSE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1096,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/turmoil-0.7.2",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/turmoil-0.7.2/LICENSE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1054,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/twox-hash-2.1.4",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/twox-hash-2.1.4/LICENSE.txt",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1080,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/typed-builder-0.23.2",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/typed-builder-0.23.2/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10847,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/typed-builder-0.23.2/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1023,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/typed-builder-macro-0.23.2",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/typed-builder-macro-0.23.2/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10847,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/typed-builder-macro-0.23.2/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1023,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/typenum-1.20.1",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/typenum-1.20.1/LICENSE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 17,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/typenum-1.20.1/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10835,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/typenum-1.20.1/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1083,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/unarray-0.1.4",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/unarray-0.1.4/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 11357,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/unarray-0.1.4/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1069,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/unicode-ident-1.0.26",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/unicode-ident-1.0.26/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 9723,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/unicode-ident-1.0.26/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1023,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/unicode-ident-1.0.26/LICENSE-UNICODE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1995,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/unicode-segmentation-1.13.3",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/unicode-segmentation-1.13.3/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10847,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/unicode-segmentation-1.13.3/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1071,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/unicode-xid-0.2.6",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/unicode-xid-0.2.6/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10847,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/unicode-xid-0.2.6/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1071,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/untrusted-0.9.0",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/untrusted-0.9.0/LICENSE.txt",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 769,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/ureq-3.3.0",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/ureq-3.3.0/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 11357,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/ureq-3.3.0/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1072,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/ureq-proto-0.6.0",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/ureq-proto-0.6.0/LICENSE-MIT.txt",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1055,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/url-2.5.8",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/url-2.5.8/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10847,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/url-2.5.8/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1072,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/utf8-zero-0.8.1",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/utf8-zero-0.8.1/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 9723,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/utf8-zero-0.8.1/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1023,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/utf8_iter-1.0.4",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/utf8_iter-1.0.4/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 11358,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/utf8_iter-1.0.4/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1053,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/uuid-1.28.0",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/uuid-1.28.0/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10847,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/uuid-1.28.0/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1157,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/vcpkg-0.2.15",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/vcpkg-0.2.15/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 11050,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/vcpkg-0.2.15/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1082,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/version_check-0.9.5",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/version_check-0.9.5/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10847,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/version_check-0.9.5/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1085,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/wait-timeout-0.2.1",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/wait-timeout-0.2.1/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10847,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/wait-timeout-0.2.1/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1057,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/walkdir-2.5.0",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/walkdir-2.5.0/COPYING",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 126,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/walkdir-2.5.0/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1081,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/want-0.3.1",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/want-0.3.1/LICENSE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1063,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/wasi-0.11.1+wasi-snapshot-preview1",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/wasi-0.11.1+wasi-snapshot-preview1/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10847,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/wasi-0.11.1+wasi-snapshot-preview1/LICENSE-Apache-2.0_WITH_LLVM-exception",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 12243,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/wasi-0.11.1+wasi-snapshot-preview1/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1023,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/wasip2-1.0.4+wasi-0.2.12",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/wasip2-1.0.4+wasi-0.2.12/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10847,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/wasip2-1.0.4+wasi-0.2.12/LICENSE-Apache-2.0_WITH_LLVM-exception",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 12243,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/wasip2-1.0.4+wasi-0.2.12/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1023,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/wasm-bindgen-0.2.129",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/wasm-bindgen-0.2.129/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10847,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/wasm-bindgen-0.2.129/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1057,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/wasm-bindgen-futures-0.4.79",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/wasm-bindgen-futures-0.4.79/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10847,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/wasm-bindgen-futures-0.4.79/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1057,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/wasm-bindgen-macro-0.2.129",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/wasm-bindgen-macro-0.2.129/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10847,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/wasm-bindgen-macro-0.2.129/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1057,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/wasm-bindgen-macro-support-0.2.129",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/wasm-bindgen-macro-support-0.2.129/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10847,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/wasm-bindgen-macro-support-0.2.129/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1057,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/wasm-bindgen-shared-0.2.129",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/wasm-bindgen-shared-0.2.129/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10847,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/wasm-bindgen-shared-0.2.129/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1057,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/wasm-streams-0.5.0",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/wasm-streams-0.5.0/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 9723,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/wasm-streams-0.5.0/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1023,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/wasm_split_helpers-0.2.3",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/wasm_split_helpers-0.2.3/LICENSE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10847,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/wasm_split_macros-0.2.2",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/wasm_split_macros-0.2.2/LICENSE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10847,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/web-sys-0.3.106",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/web-sys-0.3.106/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10847,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/web-sys-0.3.106/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1057,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/webauthn-attestation-ca-0.5.5",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/webauthn-attestation-ca-0.5.5/LICENSE.md",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 16727,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/webauthn-rs-0.5.5",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/webauthn-rs-0.5.5/LICENSE.md",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 16727,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/webauthn-rs-core-0.5.5",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/webauthn-rs-core-0.5.5/LICENSE.md",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 16727,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/webauthn-rs-proto-0.5.5",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/webauthn-rs-proto-0.5.5/LICENSE.md",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 16727,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/winapi-util-0.1.11",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/winapi-util-0.1.11/COPYING",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 126,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/winapi-util-0.1.11/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1081,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/windows-core-0.62.2",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/windows-core-0.62.2/license-apache-2.0",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 11351,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/windows-core-0.62.2/license-mit",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1141,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/windows-implement-0.60.2",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/windows-implement-0.60.2/license-apache-2.0",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 11351,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/windows-implement-0.60.2/license-mit",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1141,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/windows-interface-0.59.3",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/windows-interface-0.59.3/license-apache-2.0",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 11351,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/windows-interface-0.59.3/license-mit",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1141,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/windows-link-0.2.1",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/windows-link-0.2.1/license-apache-2.0",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 11351,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/windows-link-0.2.1/license-mit",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1141,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/windows-result-0.4.1",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/windows-result-0.4.1/license-apache-2.0",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 11351,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/windows-result-0.4.1/license-mit",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1141,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/windows-strings-0.5.1",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/windows-strings-0.5.1/license-apache-2.0",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 11351,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/windows-strings-0.5.1/license-mit",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1141,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/windows-sys-0.52.0",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/windows-sys-0.52.0/license-apache-2.0",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 11351,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/windows-sys-0.52.0/license-mit",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1141,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/windows-sys-0.61.2",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/windows-sys-0.61.2/license-apache-2.0",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 11351,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/windows-sys-0.61.2/license-mit",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1141,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/windows-targets-0.52.6",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/windows-targets-0.52.6/license-apache-2.0",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 11351,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/windows-targets-0.52.6/license-mit",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1141,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/windows_aarch64_gnullvm-0.52.6",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/windows_aarch64_gnullvm-0.52.6/license-apache-2.0",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 11351,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/windows_aarch64_gnullvm-0.52.6/license-mit",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1141,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/windows_aarch64_msvc-0.52.6",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/windows_aarch64_msvc-0.52.6/license-apache-2.0",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 11351,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/windows_aarch64_msvc-0.52.6/license-mit",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1141,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/windows_i686_gnu-0.52.6",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/windows_i686_gnu-0.52.6/license-apache-2.0",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 11351,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/windows_i686_gnu-0.52.6/license-mit",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1141,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/windows_i686_gnullvm-0.52.6",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/windows_i686_gnullvm-0.52.6/license-apache-2.0",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 11351,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/windows_i686_gnullvm-0.52.6/license-mit",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1141,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/windows_i686_msvc-0.52.6",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/windows_i686_msvc-0.52.6/license-apache-2.0",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 11351,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/windows_i686_msvc-0.52.6/license-mit",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1141,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/windows_x86_64_gnu-0.52.6",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/windows_x86_64_gnu-0.52.6/license-apache-2.0",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 11351,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/windows_x86_64_gnu-0.52.6/license-mit",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1141,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/windows_x86_64_gnullvm-0.52.6",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/windows_x86_64_gnullvm-0.52.6/license-apache-2.0",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 11351,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/windows_x86_64_gnullvm-0.52.6/license-mit",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1141,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/windows_x86_64_msvc-0.52.6",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/windows_x86_64_msvc-0.52.6/license-apache-2.0",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 11351,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/windows_x86_64_msvc-0.52.6/license-mit",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1141,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/winnow-1.0.4",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/winnow-1.0.4/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1023,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/wit-bindgen-0.57.1",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/wit-bindgen-0.57.1/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10847,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/wit-bindgen-0.57.1/LICENSE-Apache-2.0_WITH_LLVM-exception",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 12243,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/wit-bindgen-0.57.1/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1023,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/writeable-0.6.4",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/writeable-0.6.4/LICENSE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 2195,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/x509-parser-0.16.0",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/x509-parser-0.16.0/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 10847,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/x509-parser-0.16.0/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1060,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/xxhash-rust-0.8.19",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/xxhash-rust-0.8.19/LICENSE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1338,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/yoke-0.8.3",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/yoke-0.8.3/LICENSE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 2195,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/yoke-derive-0.8.4",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/yoke-derive-0.8.4/LICENSE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 2195,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/zerocopy-0.8.59",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/zerocopy-0.8.59/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 11350,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/zerocopy-0.8.59/LICENSE-BSD",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1275,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/zerocopy-0.8.59/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1060,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/zerocopy-derive-0.8.59",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/zerocopy-derive-0.8.59/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 11350,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/zerocopy-derive-0.8.59/LICENSE-BSD",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1275,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/zerocopy-derive-0.8.59/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1060,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/zerofrom-0.1.8",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/zerofrom-0.1.8/LICENSE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 2195,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/zerofrom-derive-0.1.8",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/zerofrom-derive-0.1.8/LICENSE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 2195,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/zeroize-1.9.0",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/zeroize-1.9.0/LICENSE-APACHE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 11358,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/zeroize-1.9.0/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1082,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/zerotrie-0.2.5",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/zerotrie-0.2.5/LICENSE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 2195,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/zerovec-0.11.8",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/zerovec-0.11.8/LICENSE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 2195,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/zerovec-derive-0.11.6",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/zerovec-derive-0.11.6/LICENSE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 2195,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/zmij-1.0.23",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/zmij-1.0.23/LICENSE-MIT",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1023,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/zstd-0.14.0",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/zstd-0.14.0/LICENSE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1501,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/zstd-safe-8.0.0",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/zstd-safe-8.0.0/LICENSE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1501,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/zstd-sys-2.1.0+zstd.1.5.7",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/zstd-sys-2.1.0+zstd.1.5.7/LICENSE",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1501,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/doc/fabrico11y/licenses/zstd-sys-2.1.0+zstd.1.5.7/LICENSE.BSD-3-Clause",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1614,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/fabrico11y",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/fabrico11y/console",
            "mode": 493,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 0,
            "linkname": "",
            "type": "5"
          },
          {
            "name": "./usr/share/fabrico11y/console/asset-manifest.json",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1357,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/fabrico11y/console/bootstrap.js",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 2977,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/fabrico11y/console/console-headers.json",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 353,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/fabrico11y/console/fabric-ui-3cbacd55691bebe0.js",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 38357,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/fabrico11y/console/fabric-ui-3cbacd55691bebe0_bg.wasm",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 4262355,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/fabrico11y/console/icon-192.png",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 2832,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/fabrico11y/console/icon-512.png",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 211223,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/fabrico11y/console/icon.svg",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 555,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/fabrico11y/console/index.html",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1552,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/fabrico11y/console/manifest.webmanifest",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 493,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/fabrico11y/console/service-worker.js",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 1761,
            "linkname": "",
            "type": "0"
          },
          {
            "name": "./usr/share/fabrico11y/console/style-26a297f072a45410.css",
            "mode": 420,
            "uid": 0,
            "gid": 0,
            "uname": "root",
            "gname": "root",
            "mtime": 1791841113,
            "size": 20305,
            "linkname": "",
            "type": "0"
          }
        ]
      }
    },
    "fedora": {
      "package": "/run/media/kmosoti/data/FabricO11y/results/owner-fixture-constructor-01/fabrico11y-0.1.0-0.alpha.0.x86_64.rpm",
      "sha256": "c30b3835c764dbfe81ffd8bb59f4a5380ab579d0282c3ea717ccf06dc47dbf58",
      "version": "0.1.0-0.alpha.0",
      "payload_identity": {
        "usr/bin/fabric-node": {
          "bytes": 4247384,
          "sha256": "1352786787cc7cf353b93994e80e8f3b35b621b73afa637b51b75c8288608809"
        },
        "usr/bin/fabric-server": {
          "bytes": 21084896,
          "sha256": "a0c2adb6ecc87926cb73e3504c9056d5348c01ee49f564bd53bc2ff41a142fad"
        },
        "usr/bin/fabricctl": {
          "bytes": 3867016,
          "sha256": "1eb5894744e0fbaf20f01a9dfb6549bb3f3bdcd22b4c535fd81ea217e2b3d3f3"
        },
        "usr/lib/systemd/system/fabrico11y-node.service": {
          "bytes": 1199,
          "sha256": "d07ba8ea1b7e848a6e93a00b55e213d7a8f61b8a1febd3c8364fa695efa3ac9a"
        },
        "usr/lib/systemd/system/fabrico11y-server.service": {
          "bytes": 1453,
          "sha256": "0e9b9279721f951767d10d59212e2b55908a566e88e6a37399f28a8b3be6499d"
        },
        "usr/lib/systemd/system/system-fabrico11y.slice": {
          "bytes": 317,
          "sha256": "2099e562c5a5a4d8141f6ace7c92c9ccd8ec85d06267e080bb01bf3d23646f1a"
        },
        "usr/lib/sysusers.d/fabrico11y.conf": {
          "bytes": 262,
          "sha256": "0c1e1749f08758bf219c8ff228d285aaf9365e4b600e28abab193dc245c9a490"
        },
        "usr/share/doc/fabrico11y/CANDIDATE-PROVENANCE.json": {
          "bytes": 116743,
          "sha256": "97fb6cee881033db7e4bacb15e43358d330126eaa9731ba3e685e8d24778eeb4"
        },
        "usr/share/doc/fabrico11y/LICENSE": {
          "bytes": 11358,
          "sha256": "cfc7749b96f63bd31c3c42b5c471bf756814053e847c10f3eb003417bc523d30"
        },
        "usr/share/doc/fabrico11y/NOTICE": {
          "bytes": 99,
          "sha256": "87ca51615695458238812b8f83d40e3e32708af779da3a075c6bce28686dbd06"
        },
        "usr/share/doc/fabrico11y/THIRD-PARTY-NOTICES.json": {
          "bytes": 128216,
          "sha256": "7b913d51a4388a637a664fe25d77c9ec6c8b37c1d77becf19f69d678fad44a51"
        },
        "usr/share/doc/fabrico11y/examples/access.conf.example": {
          "bytes": 502,
          "sha256": "648fb80a3e69ff25e2b62f7c6af40a15d278ebb4f77358b8cdd70c84ff1077c5"
        },
        "usr/share/doc/fabrico11y/examples/node.conf.example": {
          "bytes": 1480,
          "sha256": "4fe30d59582bd7027b19fd11a6ef64d54dda12c0f1a2d36c9dd579b6b6ec41a6"
        },
        "usr/share/doc/fabrico11y/examples/server.conf.example": {
          "bytes": 1475,
          "sha256": "1216111f4dc0ba597aa65a895d8cecc46aba1572fc80c4acb17c56afca589434"
        },
        "usr/share/doc/fabrico11y/licenses/ahash-0.8.12/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/ahash-0.8.12/LICENSE-MIT": {
          "bytes": 1057,
          "sha256": "0444c6991eead6822f7b9102e654448d51624431119546492e8b231db42c48bb"
        },
        "usr/share/doc/fabrico11y/licenses/aho-corasick-1.1.5/COPYING": {
          "bytes": 126,
          "sha256": "01c266bced4a434da0051174d6bee16a4c82cf634e2679b6155d40d75012390f"
        },
        "usr/share/doc/fabrico11y/licenses/aho-corasick-1.1.5/LICENSE-MIT": {
          "bytes": 1081,
          "sha256": "0f96a83840e146e43c0ec96a22ec1f392e0680e6c1226e6f3ba87e0740af850f"
        },
        "usr/share/doc/fabrico11y/licenses/android_system_properties-0.1.6/LICENSE-APACHE": {
          "bytes": 554,
          "sha256": "216486f29671a4262efe32af6d84a75bef398127f8c5f369b5c8305983887a06"
        },
        "usr/share/doc/fabrico11y/licenses/android_system_properties-0.1.6/LICENSE-MIT": {
          "bytes": 1080,
          "sha256": "80f275e90d799911ed3830a7f242a2ef5a4ade2092fe0aa07bfb2d2cf2f2b95e"
        },
        "usr/share/doc/fabrico11y/licenses/any_spawner-0.3.0/LICENSE": {
          "bytes": 1070,
          "sha256": "76356e713a0d1ea0bde549f4236b01c750100ab31790019843faa5aec449310f"
        },
        "usr/share/doc/fabrico11y/licenses/anyhow-1.0.104/LICENSE-APACHE": {
          "bytes": 9723,
          "sha256": "62c7a1e35f56406896d7aa7ca52d0cc0d272ac022b5d2796e7d6905db8a3636a"
        },
        "usr/share/doc/fabrico11y/licenses/anyhow-1.0.104/LICENSE-MIT": {
          "bytes": 1023,
          "sha256": "23f18e03dc49df91622fe2a76176497404e46ced8a715d9d2b67a7446571cca3"
        },
        "usr/share/doc/fabrico11y/licenses/arc-swap-1.9.2/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/arc-swap-1.9.2/LICENSE-MIT": {
          "bytes": 1063,
          "sha256": "ff3f1cd12af8866d9bde961d6cc40df774cd131d484de31d3170c4b02b21a7b5"
        },
        "usr/share/doc/fabrico11y/licenses/arrow-array-60.0.0/LICENSE-MIT": {
          "bytes": 1077,
          "sha256": "a01a418b6ffb1de8f4c3814e386b35e1a93a14529b68f17d286550f355b298e1"
        },
        "usr/share/doc/fabrico11y/licenses/arrow-array-60.0.0/LICENSE.txt": {
          "bytes": 11358,
          "sha256": "cfc7749b96f63bd31c3c42b5c471bf756814053e847c10f3eb003417bc523d30"
        },
        "usr/share/doc/fabrico11y/licenses/arrow-array-60.0.0/NOTICE.txt": {
          "bytes": 470,
          "sha256": "e5b198d7f809311723889814d99a92f808c69e89a847efa7a7b65270f5fdeae6"
        },
        "usr/share/doc/fabrico11y/licenses/arrow-buffer-60.0.0/LICENSE.txt": {
          "bytes": 11358,
          "sha256": "cfc7749b96f63bd31c3c42b5c471bf756814053e847c10f3eb003417bc523d30"
        },
        "usr/share/doc/fabrico11y/licenses/arrow-buffer-60.0.0/NOTICE.txt": {
          "bytes": 470,
          "sha256": "e5b198d7f809311723889814d99a92f808c69e89a847efa7a7b65270f5fdeae6"
        },
        "usr/share/doc/fabrico11y/licenses/arrow-cmp-60.0.0/LICENSE.txt": {
          "bytes": 11358,
          "sha256": "cfc7749b96f63bd31c3c42b5c471bf756814053e847c10f3eb003417bc523d30"
        },
        "usr/share/doc/fabrico11y/licenses/arrow-cmp-60.0.0/NOTICE.txt": {
          "bytes": 470,
          "sha256": "e5b198d7f809311723889814d99a92f808c69e89a847efa7a7b65270f5fdeae6"
        },
        "usr/share/doc/fabrico11y/licenses/arrow-data-60.0.0/LICENSE.txt": {
          "bytes": 11358,
          "sha256": "cfc7749b96f63bd31c3c42b5c471bf756814053e847c10f3eb003417bc523d30"
        },
        "usr/share/doc/fabrico11y/licenses/arrow-data-60.0.0/NOTICE.txt": {
          "bytes": 470,
          "sha256": "e5b198d7f809311723889814d99a92f808c69e89a847efa7a7b65270f5fdeae6"
        },
        "usr/share/doc/fabrico11y/licenses/arrow-ipc-60.0.0/LICENSE.txt": {
          "bytes": 11358,
          "sha256": "cfc7749b96f63bd31c3c42b5c471bf756814053e847c10f3eb003417bc523d30"
        },
        "usr/share/doc/fabrico11y/licenses/arrow-ipc-60.0.0/NOTICE.txt": {
          "bytes": 470,
          "sha256": "e5b198d7f809311723889814d99a92f808c69e89a847efa7a7b65270f5fdeae6"
        },
        "usr/share/doc/fabrico11y/licenses/arrow-schema-60.0.0/LICENSE.txt": {
          "bytes": 11358,
          "sha256": "cfc7749b96f63bd31c3c42b5c471bf756814053e847c10f3eb003417bc523d30"
        },
        "usr/share/doc/fabrico11y/licenses/arrow-schema-60.0.0/NOTICE.txt": {
          "bytes": 470,
          "sha256": "e5b198d7f809311723889814d99a92f808c69e89a847efa7a7b65270f5fdeae6"
        },
        "usr/share/doc/fabrico11y/licenses/arrow-select-60.0.0/LICENSE.txt": {
          "bytes": 11358,
          "sha256": "cfc7749b96f63bd31c3c42b5c471bf756814053e847c10f3eb003417bc523d30"
        },
        "usr/share/doc/fabrico11y/licenses/arrow-select-60.0.0/NOTICE.txt": {
          "bytes": 470,
          "sha256": "e5b198d7f809311723889814d99a92f808c69e89a847efa7a7b65270f5fdeae6"
        },
        "usr/share/doc/fabrico11y/licenses/asn1-rs-0.6.2/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/asn1-rs-0.6.2/LICENSE-MIT": {
          "bytes": 1060,
          "sha256": "a5c61b93b6ee1d104af9920cf020ff3c7efe818e31fe562c72261847a728f513"
        },
        "usr/share/doc/fabrico11y/licenses/asn1-rs-derive-0.5.1/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/asn1-rs-derive-0.5.1/LICENSE-MIT": {
          "bytes": 1060,
          "sha256": "a5c61b93b6ee1d104af9920cf020ff3c7efe818e31fe562c72261847a728f513"
        },
        "usr/share/doc/fabrico11y/licenses/asn1-rs-impl-0.2.0/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/asn1-rs-impl-0.2.0/LICENSE-MIT": {
          "bytes": 1060,
          "sha256": "a5c61b93b6ee1d104af9920cf020ff3c7efe818e31fe562c72261847a728f513"
        },
        "usr/share/doc/fabrico11y/licenses/async-lock-3.4.2/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/async-lock-3.4.2/LICENSE-MIT": {
          "bytes": 1023,
          "sha256": "23f18e03dc49df91622fe2a76176497404e46ced8a715d9d2b67a7446571cca3"
        },
        "usr/share/doc/fabrico11y/licenses/async-once-cell-0.5.4/LICENSE-APACHE": {
          "bytes": 11346,
          "sha256": "a3d8a0b4ea35032bd797f720a6517f3e474907bf3b61d8ab4c6c0cc032fcca22"
        },
        "usr/share/doc/fabrico11y/licenses/async-once-cell-0.5.4/LICENSE-MIT": {
          "bytes": 1059,
          "sha256": "7363f4dac3b0210638c3b327027e2e30cb87a51d3cf8dd296b4b6bf7a0d34673"
        },
        "usr/share/doc/fabrico11y/licenses/async-trait-0.1.92/LICENSE-APACHE": {
          "bytes": 9723,
          "sha256": "62c7a1e35f56406896d7aa7ca52d0cc0d272ac022b5d2796e7d6905db8a3636a"
        },
        "usr/share/doc/fabrico11y/licenses/async-trait-0.1.92/LICENSE-MIT": {
          "bytes": 1023,
          "sha256": "23f18e03dc49df91622fe2a76176497404e46ced8a715d9d2b67a7446571cca3"
        },
        "usr/share/doc/fabrico11y/licenses/atomic-waker-1.1.2/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/atomic-waker-1.1.2/LICENSE-MIT": {
          "bytes": 1023,
          "sha256": "23f18e03dc49df91622fe2a76176497404e46ced8a715d9d2b67a7446571cca3"
        },
        "usr/share/doc/fabrico11y/licenses/atomic-waker-1.1.2/LICENSE-THIRD-PARTY": {
          "bytes": 1849,
          "sha256": "6226d0632e2e1a80c23597e964da9812ae193c535fe058154afb034e94167aa5"
        },
        "usr/share/doc/fabrico11y/licenses/attribute-derive-0.11.0/LICENSE-APACHE": {
          "bytes": 11357,
          "sha256": "abf8f3253498c07abb340315b01c73c2151f9f2a5622ea0b44bd8cadfa34072a"
        },
        "usr/share/doc/fabrico11y/licenses/attribute-derive-0.11.0/LICENSE-MIT": {
          "bytes": 1075,
          "sha256": "562c625100a5ee635f35de5908c206b7d8783e4dcd10ede1c90e4c0e7dddfe5f"
        },
        "usr/share/doc/fabrico11y/licenses/attribute-derive-macro-0.11.0/LICENSE": {
          "bytes": 1075,
          "sha256": "7b273685779bddaafd4c83040dc25fe8c747b73d21f894741df9065609abdff9"
        },
        "usr/share/doc/fabrico11y/licenses/autocfg-1.5.1/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/autocfg-1.5.1/LICENSE-MIT": {
          "bytes": 1054,
          "sha256": "27995d58ad5c1145c1a8cd86244ce844886958a35eb2b78c6b772748669999ac"
        },
        "usr/share/doc/fabrico11y/licenses/axum-0.8.9/LICENSE": {
          "bytes": 1061,
          "sha256": "6a13bc24a100a6812f053879ec51b126b103af7cda6dbf48c4188722da44da9f"
        },
        "usr/share/doc/fabrico11y/licenses/axum-core-0.5.6/LICENSE": {
          "bytes": 1080,
          "sha256": "008c87afcd2e626eaf564093250bed06dd7efb5732113264bba3dda8f1c556a1"
        },
        "usr/share/doc/fabrico11y/licenses/axum-server-0.8.0/LICENSE": {
          "bytes": 1064,
          "sha256": "ab743bd126625ce52db59a09cc55931a68f0fd57fb1cf3355743cb5199f6cb8d"
        },
        "usr/share/doc/fabrico11y/licenses/base16-0.2.1/LICENSE-CC0": {
          "bytes": 7048,
          "sha256": "a2010f343487d3f7618affe54f789f5487602331c0a8d03f49e9a7c547cf0499"
        },
        "usr/share/doc/fabrico11y/licenses/base64-0.21.7/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/base64-0.21.7/LICENSE-MIT": {
          "bytes": 1076,
          "sha256": "0dd882e53de11566d50f8e8e2d5a651bcf3fabee4987d70f306233cf39094ba7"
        },
        "usr/share/doc/fabrico11y/licenses/base64-0.22.1/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/base64-0.22.1/LICENSE-MIT": {
          "bytes": 1076,
          "sha256": "0dd882e53de11566d50f8e8e2d5a651bcf3fabee4987d70f306233cf39094ba7"
        },
        "usr/share/doc/fabrico11y/licenses/base64-0.23.1/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/base64-0.23.1/LICENSE-MIT": {
          "bytes": 1093,
          "sha256": "ab499c75a0f0da8e0fe83bf9ba3a27e5c39705310f07107c6c66b69958d2401c"
        },
        "usr/share/doc/fabrico11y/licenses/base64urlsafedata-0.5.5/LICENSE.md": {
          "bytes": 16727,
          "sha256": "32ee9dbf6196874fc9d406c54a888a6c4cbb9aa4a7f35b46befeaff43a78fe85"
        },
        "usr/share/doc/fabrico11y/licenses/bit-set-0.8.0/LICENSE-APACHE": {
          "bytes": 10850,
          "sha256": "8173d5c29b4f956d532781d2b86e4e30f83e6b7878dce18c919451d6ba707c90"
        },
        "usr/share/doc/fabrico11y/licenses/bit-set-0.8.0/LICENSE-MIT": {
          "bytes": 1071,
          "sha256": "f51ac2c59a222f7476ce507ca879960e2b64ea64bb2786eefdbeb7b0b538d1b7"
        },
        "usr/share/doc/fabrico11y/licenses/bit-vec-0.8.0/LICENSE-APACHE": {
          "bytes": 10850,
          "sha256": "8173d5c29b4f956d532781d2b86e4e30f83e6b7878dce18c919451d6ba707c90"
        },
        "usr/share/doc/fabrico11y/licenses/bit-vec-0.8.0/LICENSE-MIT": {
          "bytes": 1071,
          "sha256": "f51ac2c59a222f7476ce507ca879960e2b64ea64bb2786eefdbeb7b0b538d1b7"
        },
        "usr/share/doc/fabrico11y/licenses/bitflags-2.13.2/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/bitflags-2.13.2/LICENSE-MIT": {
          "bytes": 1071,
          "sha256": "6485b8ed310d3f0340bf1ad1f47645069ce4069dcc6bb46c7d5c6faf41de1fdb"
        },
        "usr/share/doc/fabrico11y/licenses/block-buffer-0.10.4/LICENSE-APACHE": {
          "bytes": 10849,
          "sha256": "a9040321c3712d8fd0b09cf52b17445de04a23a10165049ae187cd39e5c86be5"
        },
        "usr/share/doc/fabrico11y/licenses/block-buffer-0.10.4/LICENSE-MIT": {
          "bytes": 1082,
          "sha256": "d5c22aa3118d240e877ad41c5d9fa232f9c77d757d4aac0c2f943afc0a95e0ef"
        },
        "usr/share/doc/fabrico11y/licenses/bumpalo-3.20.3/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/bumpalo-3.20.3/LICENSE-MIT": {
          "bytes": 1059,
          "sha256": "65f94e99ddaf4f5d1782a6dae23f35d4293a9a01444a13135a6887017d353cee"
        },
        "usr/share/doc/fabrico11y/licenses/bytes-1.11.1/LICENSE": {
          "bytes": 1055,
          "sha256": "45f522cacecb1023856e46df79ca625dfc550c94910078bd8aec6e02880b3d42"
        },
        "usr/share/doc/fabrico11y/licenses/camino-1.2.6/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/camino-1.2.6/LICENSE-MIT": {
          "bytes": 1023,
          "sha256": "23f18e03dc49df91622fe2a76176497404e46ced8a715d9d2b67a7446571cca3"
        },
        "usr/share/doc/fabrico11y/licenses/cc-1.5.1/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/cc-1.5.1/LICENSE-MIT": {
          "bytes": 1057,
          "sha256": "378f5840b258e2779c39418f3f2d7b2ba96f1c7917dd6be0713f88305dbda397"
        },
        "usr/share/doc/fabrico11y/licenses/cfg-if-1.0.5/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/cfg-if-1.0.5/LICENSE-MIT": {
          "bytes": 1057,
          "sha256": "378f5840b258e2779c39418f3f2d7b2ba96f1c7917dd6be0713f88305dbda397"
        },
        "usr/share/doc/fabrico11y/licenses/chrono-0.4.45/LICENSE.txt": {
          "bytes": 12307,
          "sha256": "946c9835d8034d24404f8cfec5f4654cee5dad17e944afc3d06d742cf2882831"
        },
        "usr/share/doc/fabrico11y/licenses/codee-0.3.5/LICENSE-APACHE": {
          "bytes": 10173,
          "sha256": "a6cba85bc92e0cff7a450b1d873c0eaa2e9fc96bf472df0247a26bec77bf3ff9"
        },
        "usr/share/doc/fabrico11y/licenses/codee-0.3.5/LICENSE-MIT": {
          "bytes": 1067,
          "sha256": "a0e276c5bf7951963b7cced39f579d07c2c03d7a88681ca42bdaaa9c9bd5e2dd"
        },
        "usr/share/doc/fabrico11y/licenses/collection_literals-1.0.3/LICENSE": {
          "bytes": 1075,
          "sha256": "4db045835f216d50e0ac5bc3742ddd91756257a8c96578f9f98545d58a1237df"
        },
        "usr/share/doc/fabrico11y/licenses/config-0.15.27/LICENSE-APACHE": {
          "bytes": 11349,
          "sha256": "249fdb6694467dd615b259f7ddde07be3f8ae5a72cecebb0e24f6629af4215fe"
        },
        "usr/share/doc/fabrico11y/licenses/config-0.15.27/LICENSE-MIT": {
          "bytes": 1062,
          "sha256": "6efb0476a1cc085077ed49357026d8c173bf33017278ef440f222fb9cbcb66e6"
        },
        "usr/share/doc/fabrico11y/licenses/const-random-0.1.18/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/const-random-0.1.18/LICENSE-MIT": {
          "bytes": 1060,
          "sha256": "ff8f68cb076caf8cefe7a6430d4ac086ce6af2ca8ce2c4e5a2004d4552ef52a2"
        },
        "usr/share/doc/fabrico11y/licenses/const-random-macro-0.1.16/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/const-random-macro-0.1.16/LICENSE-MIT": {
          "bytes": 1060,
          "sha256": "ff8f68cb076caf8cefe7a6430d4ac086ce6af2ca8ce2c4e5a2004d4552ef52a2"
        },
        "usr/share/doc/fabrico11y/licenses/const-str-1.1.0/LICENSE": {
          "bytes": 1068,
          "sha256": "be6088202447fafda206eda287b58482084aed50d19d6fb4af3b76ee610dd09a"
        },
        "usr/share/doc/fabrico11y/licenses/const_format-0.2.36/LICENSE-ZLIB.md": {
          "bytes": 855,
          "sha256": "c1e018d60dd011b335b5280b919bd3a75dbba81c6fbe24e2fc90cb235bdb6883"
        },
        "usr/share/doc/fabrico11y/licenses/const_format_proc_macros-0.2.34/LICENSE-ZLIB.md": {
          "bytes": 855,
          "sha256": "c1e018d60dd011b335b5280b919bd3a75dbba81c6fbe24e2fc90cb235bdb6883"
        },
        "usr/share/doc/fabrico11y/licenses/const_str_slice_concat-0.1.0/LICENSE": {
          "bytes": 1070,
          "sha256": "76356e713a0d1ea0bde549f4236b01c750100ab31790019843faa5aec449310f"
        },
        "usr/share/doc/fabrico11y/licenses/convert_case-0.11.0/LICENSE": {
          "bytes": 1062,
          "sha256": "aed7b1758e35afa0cd0fde059d61950747ca11cd0e5e169cb21c11608daed772"
        },
        "usr/share/doc/fabrico11y/licenses/convert_case-0.6.0/LICENSE": {
          "bytes": 1069,
          "sha256": "797087750c4103075e96bb7a60202a040812f8679ae2f7263148a1cc0b298d28"
        },
        "usr/share/doc/fabrico11y/licenses/convert_case_extras-0.2.0/STANDARD-TERMS-MIT": {
          "bytes": 1023,
          "sha256": "f9c4c77baa3828004ee54b8a4f2db2e88ed44a6237a493965bf551fac0fcb62d"
        },
        "usr/share/doc/fabrico11y/licenses/core-foundation-sys-0.8.7/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/core-foundation-sys-0.8.7/LICENSE-MIT": {
          "bytes": 1067,
          "sha256": "62065228e42caebca7e7d7db1204cbb867033de5982ca4009928915e4095f3a3"
        },
        "usr/share/doc/fabrico11y/licenses/cpufeatures-0.2.17/LICENSE-APACHE": {
          "bytes": 10849,
          "sha256": "a9040321c3712d8fd0b09cf52b17445de04a23a10165049ae187cd39e5c86be5"
        },
        "usr/share/doc/fabrico11y/licenses/cpufeatures-0.2.17/LICENSE-MIT": {
          "bytes": 1082,
          "sha256": "ae9baa7beea910273c2f384c2a6b721fb7bd02bda3436074a1072e4ee689f985"
        },
        "usr/share/doc/fabrico11y/licenses/crc32fast-1.5.2/LICENSE-APACHE": {
          "bytes": 11358,
          "sha256": "c6596eb7be8581c18be736c846fb9173b69eccf6ef94c5135893ec56bd92ba08"
        },
        "usr/share/doc/fabrico11y/licenses/crc32fast-1.5.2/LICENSE-MIT": {
          "bytes": 1097,
          "sha256": "61d383b05b87d78f94d2937e2580cce47226d17823c0430fbcad09596537efcf"
        },
        "usr/share/doc/fabrico11y/licenses/crunchy-0.2.4/LICENSE": {
          "bytes": 1082,
          "sha256": "3eab77734a181b2a2e8418af9004f960f715f04aac4d76a26cf774f63a7b13d1"
        },
        "usr/share/doc/fabrico11y/licenses/crypto-common-0.1.7/LICENSE-APACHE": {
          "bytes": 10849,
          "sha256": "a9040321c3712d8fd0b09cf52b17445de04a23a10165049ae187cd39e5c86be5"
        },
        "usr/share/doc/fabrico11y/licenses/crypto-common-0.1.7/LICENSE-MIT": {
          "bytes": 1065,
          "sha256": "3521672491a3479422d5fe1aca6645dd2984090f85da6e5205abfb18fb7a6897"
        },
        "usr/share/doc/fabrico11y/licenses/data-encoding-2.11.1/LICENSE": {
          "bytes": 1121,
          "sha256": "b68ad1a3367b825447089e1f8d6829b97f47a89eb78d2f4ebaef4672f5606186"
        },
        "usr/share/doc/fabrico11y/licenses/der-parser-9.0.0/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/der-parser-9.0.0/LICENSE-MIT": {
          "bytes": 1060,
          "sha256": "a5c61b93b6ee1d104af9920cf020ff3c7efe818e31fe562c72261847a728f513"
        },
        "usr/share/doc/fabrico11y/licenses/deranged-0.5.8/LICENSE-Apache": {
          "bytes": 11349,
          "sha256": "edd65bdd88957a205c47d53fa499eed8865a70320f0f03f6391668cb304ea376"
        },
        "usr/share/doc/fabrico11y/licenses/deranged-0.5.8/LICENSE-MIT": {
          "bytes": 1062,
          "sha256": "231c837c45eb53f108fb48929e488965bc4fcc14e9ea21d35f50e6b99d98685b"
        },
        "usr/share/doc/fabrico11y/licenses/derive-where-1.7.0/LICENSE-APACHE": {
          "bytes": 11358,
          "sha256": "cfc7749b96f63bd31c3c42b5c471bf756814053e847c10f3eb003417bc523d30"
        },
        "usr/share/doc/fabrico11y/licenses/derive-where-1.7.0/LICENSE-MIT": {
          "bytes": 1075,
          "sha256": "937230c05b5673fe216dda49dfc7c96591c63d0ea4c029e3e1b84aef3a45cbfd"
        },
        "usr/share/doc/fabrico11y/licenses/digest-0.10.7/LICENSE-APACHE": {
          "bytes": 10849,
          "sha256": "a9040321c3712d8fd0b09cf52b17445de04a23a10165049ae187cd39e5c86be5"
        },
        "usr/share/doc/fabrico11y/licenses/digest-0.10.7/LICENSE-MIT": {
          "bytes": 1057,
          "sha256": "9e0dfd2dd4173a530e238cb6adb37aa78c34c6bc7444e0e10c1ab5d8881f63ba"
        },
        "usr/share/doc/fabrico11y/licenses/displaydoc-0.2.7/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/displaydoc-0.2.7/LICENSE-MIT": {
          "bytes": 1023,
          "sha256": "23f18e03dc49df91622fe2a76176497404e46ced8a715d9d2b67a7446571cca3"
        },
        "usr/share/doc/fabrico11y/licenses/drain_filter_polyfill-0.1.3/STANDARD-TERMS-Apache-2.0": {
          "bytes": 11358,
          "sha256": "cfc7749b96f63bd31c3c42b5c471bf756814053e847c10f3eb003417bc523d30"
        },
        "usr/share/doc/fabrico11y/licenses/either-1.18.0/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/either-1.18.0/LICENSE-MIT": {
          "bytes": 1043,
          "sha256": "7576269ea71f767b99297934c0b2367532690f8c4badc695edf8e04ab6a1e545"
        },
        "usr/share/doc/fabrico11y/licenses/either_of-0.1.9/LICENSE": {
          "bytes": 1070,
          "sha256": "76356e713a0d1ea0bde549f4236b01c750100ab31790019843faa5aec449310f"
        },
        "usr/share/doc/fabrico11y/licenses/equivalent-1.0.2/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/equivalent-1.0.2/LICENSE-MIT": {
          "bytes": 1049,
          "sha256": "7365cc8878a1d7ce155a58c4ca09c3d7a6be413efa5334a80ea842912b669349"
        },
        "usr/share/doc/fabrico11y/licenses/erased-0.1.2/STANDARD-TERMS-MIT": {
          "bytes": 1023,
          "sha256": "f9c4c77baa3828004ee54b8a4f2db2e88ed44a6237a493965bf551fac0fcb62d"
        },
        "usr/share/doc/fabrico11y/licenses/errno-0.3.14/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/errno-0.3.14/LICENSE-MIT": {
          "bytes": 1054,
          "sha256": "8764a597675778ddfd4e25f81b08a05dbcf089ac05662df7613fe67f150e3aa2"
        },
        "usr/share/doc/fabrico11y/licenses/event-listener-5.4.2/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/event-listener-5.4.2/LICENSE-MIT": {
          "bytes": 1023,
          "sha256": "23f18e03dc49df91622fe2a76176497404e46ced8a715d9d2b67a7446571cca3"
        },
        "usr/share/doc/fabrico11y/licenses/event-listener-strategy-0.5.4/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/event-listener-strategy-0.5.4/LICENSE-MIT": {
          "bytes": 1023,
          "sha256": "23f18e03dc49df91622fe2a76176497404e46ced8a715d9d2b67a7446571cca3"
        },
        "usr/share/doc/fabrico11y/licenses/fastrand-2.5.0/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/fastrand-2.5.0/LICENSE-MIT": {
          "bytes": 1023,
          "sha256": "23f18e03dc49df91622fe2a76176497404e46ced8a715d9d2b67a7446571cca3"
        },
        "usr/share/doc/fabrico11y/licenses/find-msvc-tools-0.1.14/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/find-msvc-tools-0.1.14/LICENSE-MIT": {
          "bytes": 1057,
          "sha256": "378f5840b258e2779c39418f3f2d7b2ba96f1c7917dd6be0713f88305dbda397"
        },
        "usr/share/doc/fabrico11y/licenses/flatbuffers-25.12.19/LICENSE": {
          "bytes": 11358,
          "sha256": "cfc7749b96f63bd31c3c42b5c471bf756814053e847c10f3eb003417bc523d30"
        },
        "usr/share/doc/fabrico11y/licenses/fnv-1.0.7/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/fnv-1.0.7/LICENSE-MIT": {
          "bytes": 1056,
          "sha256": "65fdb6c76cd61612070c066eec9ecdb30ee74fb27859d0d9af58b9f499fd0c3e"
        },
        "usr/share/doc/fabrico11y/licenses/foreign-types-0.3.2/LICENSE-APACHE": {
          "bytes": 11358,
          "sha256": "c6596eb7be8581c18be736c846fb9173b69eccf6ef94c5135893ec56bd92ba08"
        },
        "usr/share/doc/fabrico11y/licenses/foreign-types-0.3.2/LICENSE-MIT": {
          "bytes": 1072,
          "sha256": "333ea3aaa3cadb819f4acd9f9153f9feee060a995ca8710f32bc5bd9a4b91734"
        },
        "usr/share/doc/fabrico11y/licenses/foreign-types-shared-0.1.1/LICENSE-APACHE": {
          "bytes": 11358,
          "sha256": "c6596eb7be8581c18be736c846fb9173b69eccf6ef94c5135893ec56bd92ba08"
        },
        "usr/share/doc/fabrico11y/licenses/foreign-types-shared-0.1.1/LICENSE-MIT": {
          "bytes": 1072,
          "sha256": "333ea3aaa3cadb819f4acd9f9153f9feee060a995ca8710f32bc5bd9a4b91734"
        },
        "usr/share/doc/fabrico11y/licenses/form_urlencoded-1.2.2/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/form_urlencoded-1.2.2/LICENSE-MIT": {
          "bytes": 1072,
          "sha256": "20c7855c364d57ea4c97889a5e8d98470a9952dade37bd9248b9a54431670e5e"
        },
        "usr/share/doc/fabrico11y/licenses/fs-err-3.1.3/LICENSE-APACHE": {
          "bytes": 11048,
          "sha256": "7cfd738c53d61c79f07e348f622bf7707c9084237054d37fbe07788a75f5881c"
        },
        "usr/share/doc/fabrico11y/licenses/fs-err-3.1.3/LICENSE-MIT": {
          "bytes": 1046,
          "sha256": "36516aefdc84c5d5a1e7485425913a22dbda69eb1930c5e84d6ae4972b5194b9"
        },
        "usr/share/doc/fabrico11y/licenses/futures-0.3.34/LICENSE-APACHE": {
          "bytes": 10874,
          "sha256": "275c491d6d1160553c32fd6127061d7f9606c3ea25abfad6ca3f6ed088785427"
        },
        "usr/share/doc/fabrico11y/licenses/futures-0.3.34/LICENSE-MIT": {
          "bytes": 1094,
          "sha256": "6652c868f35dfe5e8ef636810a4e576b9d663f3a17fb0f5613ad73583e1b88fd"
        },
        "usr/share/doc/fabrico11y/licenses/futures-channel-0.3.34/LICENSE-APACHE": {
          "bytes": 10874,
          "sha256": "275c491d6d1160553c32fd6127061d7f9606c3ea25abfad6ca3f6ed088785427"
        },
        "usr/share/doc/fabrico11y/licenses/futures-channel-0.3.34/LICENSE-MIT": {
          "bytes": 1094,
          "sha256": "6652c868f35dfe5e8ef636810a4e576b9d663f3a17fb0f5613ad73583e1b88fd"
        },
        "usr/share/doc/fabrico11y/licenses/futures-core-0.3.34/LICENSE-APACHE": {
          "bytes": 10874,
          "sha256": "275c491d6d1160553c32fd6127061d7f9606c3ea25abfad6ca3f6ed088785427"
        },
        "usr/share/doc/fabrico11y/licenses/futures-core-0.3.34/LICENSE-MIT": {
          "bytes": 1094,
          "sha256": "6652c868f35dfe5e8ef636810a4e576b9d663f3a17fb0f5613ad73583e1b88fd"
        },
        "usr/share/doc/fabrico11y/licenses/futures-executor-0.3.34/LICENSE-APACHE": {
          "bytes": 10874,
          "sha256": "275c491d6d1160553c32fd6127061d7f9606c3ea25abfad6ca3f6ed088785427"
        },
        "usr/share/doc/fabrico11y/licenses/futures-executor-0.3.34/LICENSE-MIT": {
          "bytes": 1094,
          "sha256": "6652c868f35dfe5e8ef636810a4e576b9d663f3a17fb0f5613ad73583e1b88fd"
        },
        "usr/share/doc/fabrico11y/licenses/futures-io-0.3.34/LICENSE-APACHE": {
          "bytes": 10874,
          "sha256": "275c491d6d1160553c32fd6127061d7f9606c3ea25abfad6ca3f6ed088785427"
        },
        "usr/share/doc/fabrico11y/licenses/futures-io-0.3.34/LICENSE-MIT": {
          "bytes": 1094,
          "sha256": "6652c868f35dfe5e8ef636810a4e576b9d663f3a17fb0f5613ad73583e1b88fd"
        },
        "usr/share/doc/fabrico11y/licenses/futures-macro-0.3.34/LICENSE-APACHE": {
          "bytes": 10874,
          "sha256": "275c491d6d1160553c32fd6127061d7f9606c3ea25abfad6ca3f6ed088785427"
        },
        "usr/share/doc/fabrico11y/licenses/futures-macro-0.3.34/LICENSE-MIT": {
          "bytes": 1094,
          "sha256": "6652c868f35dfe5e8ef636810a4e576b9d663f3a17fb0f5613ad73583e1b88fd"
        },
        "usr/share/doc/fabrico11y/licenses/futures-sink-0.3.34/LICENSE-APACHE": {
          "bytes": 10874,
          "sha256": "275c491d6d1160553c32fd6127061d7f9606c3ea25abfad6ca3f6ed088785427"
        },
        "usr/share/doc/fabrico11y/licenses/futures-sink-0.3.34/LICENSE-MIT": {
          "bytes": 1094,
          "sha256": "6652c868f35dfe5e8ef636810a4e576b9d663f3a17fb0f5613ad73583e1b88fd"
        },
        "usr/share/doc/fabrico11y/licenses/futures-task-0.3.34/LICENSE-APACHE": {
          "bytes": 10874,
          "sha256": "275c491d6d1160553c32fd6127061d7f9606c3ea25abfad6ca3f6ed088785427"
        },
        "usr/share/doc/fabrico11y/licenses/futures-task-0.3.34/LICENSE-MIT": {
          "bytes": 1094,
          "sha256": "6652c868f35dfe5e8ef636810a4e576b9d663f3a17fb0f5613ad73583e1b88fd"
        },
        "usr/share/doc/fabrico11y/licenses/futures-util-0.3.34/LICENSE-APACHE": {
          "bytes": 10874,
          "sha256": "275c491d6d1160553c32fd6127061d7f9606c3ea25abfad6ca3f6ed088785427"
        },
        "usr/share/doc/fabrico11y/licenses/futures-util-0.3.34/LICENSE-MIT": {
          "bytes": 1094,
          "sha256": "6652c868f35dfe5e8ef636810a4e576b9d663f3a17fb0f5613ad73583e1b88fd"
        },
        "usr/share/doc/fabrico11y/licenses/generic-array-0.14.7/LICENSE": {
          "bytes": 1107,
          "sha256": "c09aae9d3c77b531f56351a9947bc7446511d6b025b3255312d3e3442a9a7583"
        },
        "usr/share/doc/fabrico11y/licenses/getrandom-0.2.17/LICENSE-APACHE": {
          "bytes": 10849,
          "sha256": "aaff376532ea30a0cd5330b9502ad4a4c8bf769c539c87ffe78819d188a18ebf"
        },
        "usr/share/doc/fabrico11y/licenses/getrandom-0.2.17/LICENSE-MIT": {
          "bytes": 1130,
          "sha256": "42fa16951ce7f24b5a467a40e5b449a1d41e662f97ca779864f053f39e097737"
        },
        "usr/share/doc/fabrico11y/licenses/getrandom-0.3.4/LICENSE-APACHE": {
          "bytes": 10849,
          "sha256": "aaff376532ea30a0cd5330b9502ad4a4c8bf769c539c87ffe78819d188a18ebf"
        },
        "usr/share/doc/fabrico11y/licenses/getrandom-0.3.4/LICENSE-MIT": {
          "bytes": 1130,
          "sha256": "29e9fe5074bd27e0e5d5d110394fbbcd841baee2651a3c4b4560a632702cede4"
        },
        "usr/share/doc/fabrico11y/licenses/getrandom-0.4.3/LICENSE-APACHE": {
          "bytes": 10849,
          "sha256": "aaff376532ea30a0cd5330b9502ad4a4c8bf769c539c87ffe78819d188a18ebf"
        },
        "usr/share/doc/fabrico11y/licenses/getrandom-0.4.3/LICENSE-MIT": {
          "bytes": 1130,
          "sha256": "523a42c25d245dde9c015f882cec7f4555aad883382a6cf19b4b7d9b2cd5419b"
        },
        "usr/share/doc/fabrico11y/licenses/gloo-net-0.6.0/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/gloo-net-0.6.0/LICENSE-MIT": {
          "bytes": 1078,
          "sha256": "5a6f5443ea473f130adbdcf84254761d1292bc79759b5253915d4b5e7afbef66"
        },
        "usr/share/doc/fabrico11y/licenses/gloo-utils-0.2.0/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/gloo-utils-0.2.0/LICENSE-MIT": {
          "bytes": 1078,
          "sha256": "5a6f5443ea473f130adbdcf84254761d1292bc79759b5253915d4b5e7afbef66"
        },
        "usr/share/doc/fabrico11y/licenses/guardian-1.3.0/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/guardian-1.3.0/LICENSE-MIT": {
          "bytes": 1079,
          "sha256": "697f5ef68facecab0e45475cb49cace7b3dc880b3edb9ba3c15310f1d7802ace"
        },
        "usr/share/doc/fabrico11y/licenses/h2-0.4.19/LICENSE": {
          "bytes": 1054,
          "sha256": "b21623012e6c453d944b0342c515b631cfcbf30704c2621b291526b69c10724d"
        },
        "usr/share/doc/fabrico11y/licenses/half-2.7.1/LICENSE-APACHE": {
          "bytes": 10173,
          "sha256": "a6cba85bc92e0cff7a450b1d873c0eaa2e9fc96bf472df0247a26bec77bf3ff9"
        },
        "usr/share/doc/fabrico11y/licenses/half-2.7.1/LICENSE-MIT": {
          "bytes": 1036,
          "sha256": "508a77d2e7b51d98adeed32648ad124b7b30241a8e70b2e72c99f92d8e5874d1"
        },
        "usr/share/doc/fabrico11y/licenses/hashbrown-0.17.1/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/hashbrown-0.17.1/LICENSE-MIT": {
          "bytes": 1060,
          "sha256": "ff8f68cb076caf8cefe7a6430d4ac086ce6af2ca8ce2c4e5a2004d4552ef52a2"
        },
        "usr/share/doc/fabrico11y/licenses/hex-0.4.3/LICENSE-APACHE": {
          "bytes": 11358,
          "sha256": "c6596eb7be8581c18be736c846fb9173b69eccf6ef94c5135893ec56bd92ba08"
        },
        "usr/share/doc/fabrico11y/licenses/hex-0.4.3/LICENSE-MIT": {
          "bytes": 1125,
          "sha256": "f7bdb3426d045cd50efd4953026e3eb5a83d0199f458a075602611b9344da5b9"
        },
        "usr/share/doc/fabrico11y/licenses/html-escape-0.2.15/LICENSE": {
          "bytes": 1078,
          "sha256": "b65c9ac375b3b6c538efe6253131c44a73b50c5ee0c48a34319e766633bfee02"
        },
        "usr/share/doc/fabrico11y/licenses/http-1.5.0/LICENSE-APACHE": {
          "bytes": 10835,
          "sha256": "8bb1b50b0e5c9399ae33bd35fab2769010fa6c14e8860c729a52295d84896b7a"
        },
        "usr/share/doc/fabrico11y/licenses/http-1.5.0/LICENSE-MIT": {
          "bytes": 1059,
          "sha256": "dc91f8200e4b2a1f9261035d4c18c33c246911a6c0f7b543d75347e61b249cff"
        },
        "usr/share/doc/fabrico11y/licenses/http-body-1.1.0/LICENSE": {
          "bytes": 1083,
          "sha256": "248378d0a3383c173fb925f17141b88e71580b3ba17ddc6ac3d2a344683232ab"
        },
        "usr/share/doc/fabrico11y/licenses/http-body-util-0.1.5/LICENSE": {
          "bytes": 1083,
          "sha256": "248378d0a3383c173fb925f17141b88e71580b3ba17ddc6ac3d2a344683232ab"
        },
        "usr/share/doc/fabrico11y/licenses/httparse-1.10.1/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/httparse-1.10.1/LICENSE-MIT": {
          "bytes": 1063,
          "sha256": "391a5396cec6230bfabd4ef4eb2350eb895bc5efce377a2218f5702ed020d3e3"
        },
        "usr/share/doc/fabrico11y/licenses/httpdate-1.0.3/LICENSE-APACHE": {
          "bytes": 10255,
          "sha256": "4d10fe5f3aa176b05b229a248866bad70b834c173f1252a814ff4748d8a13837"
        },
        "usr/share/doc/fabrico11y/licenses/httpdate-1.0.3/LICENSE-MIT": {
          "bytes": 1051,
          "sha256": "934887691e05d69d7c86ad3f2c360980fa30c15b035e351f3c9865e99da4debc"
        },
        "usr/share/doc/fabrico11y/licenses/hydration_context-0.3.2/LICENSE.leptos-repository": {
          "bytes": 1070,
          "sha256": "76356e713a0d1ea0bde549f4236b01c750100ab31790019843faa5aec449310f"
        },
        "usr/share/doc/fabrico11y/licenses/hyper-1.11.1/LICENSE": {
          "bytes": 1062,
          "sha256": "2d01890414494742ba4a509fcec8efa40f6d8be22cbd72be7cff08d6fda4ec89"
        },
        "usr/share/doc/fabrico11y/licenses/hyper-util-0.1.21/LICENSE": {
          "bytes": 1062,
          "sha256": "9e0a97848ea543aef745c98e84fde696a9a3e0735538f6daefdd3cb1942effc1"
        },
        "usr/share/doc/fabrico11y/licenses/iana-time-zone-0.1.65/LICENSE-APACHE": {
          "bytes": 10832,
          "sha256": "696759d65dfe558ff7d9f031c76db19ec5c0767470fb67c4e8d990820d1e99c9"
        },
        "usr/share/doc/fabrico11y/licenses/iana-time-zone-0.1.65/LICENSE-MIT": {
          "bytes": 1059,
          "sha256": "da28ccc6b158fc2d8cccc74e99794b1cff1d29bd7bbeb019442fcf0c04c6cad9"
        },
        "usr/share/doc/fabrico11y/licenses/iana-time-zone-haiku-0.1.2/LICENSE-APACHE": {
          "bytes": 10832,
          "sha256": "696759d65dfe558ff7d9f031c76db19ec5c0767470fb67c4e8d990820d1e99c9"
        },
        "usr/share/doc/fabrico11y/licenses/iana-time-zone-haiku-0.1.2/LICENSE-MIT": {
          "bytes": 1059,
          "sha256": "da28ccc6b158fc2d8cccc74e99794b1cff1d29bd7bbeb019442fcf0c04c6cad9"
        },
        "usr/share/doc/fabrico11y/licenses/icu_collections-2.3.0/LICENSE": {
          "bytes": 2195,
          "sha256": "f367c1b8e1aa262435251e442901da4607b4650e0e63a026f5044473ecfb90f2"
        },
        "usr/share/doc/fabrico11y/licenses/icu_locale_core-2.3.0/LICENSE": {
          "bytes": 2195,
          "sha256": "f367c1b8e1aa262435251e442901da4607b4650e0e63a026f5044473ecfb90f2"
        },
        "usr/share/doc/fabrico11y/licenses/icu_normalizer-2.3.0/LICENSE": {
          "bytes": 2195,
          "sha256": "f367c1b8e1aa262435251e442901da4607b4650e0e63a026f5044473ecfb90f2"
        },
        "usr/share/doc/fabrico11y/licenses/icu_normalizer_data-2.3.0/LICENSE": {
          "bytes": 2195,
          "sha256": "f367c1b8e1aa262435251e442901da4607b4650e0e63a026f5044473ecfb90f2"
        },
        "usr/share/doc/fabrico11y/licenses/icu_properties-2.3.0/LICENSE": {
          "bytes": 2195,
          "sha256": "f367c1b8e1aa262435251e442901da4607b4650e0e63a026f5044473ecfb90f2"
        },
        "usr/share/doc/fabrico11y/licenses/icu_properties_data-2.3.0/LICENSE": {
          "bytes": 2195,
          "sha256": "f367c1b8e1aa262435251e442901da4607b4650e0e63a026f5044473ecfb90f2"
        },
        "usr/share/doc/fabrico11y/licenses/icu_provider-2.3.1/LICENSE": {
          "bytes": 2195,
          "sha256": "f367c1b8e1aa262435251e442901da4607b4650e0e63a026f5044473ecfb90f2"
        },
        "usr/share/doc/fabrico11y/licenses/idna-1.1.0/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/idna-1.1.0/LICENSE-MIT": {
          "bytes": 1072,
          "sha256": "b38f11f6096706e6de553dabe2a7ed142d59b6fa8c97e290c67496154745cdd5"
        },
        "usr/share/doc/fabrico11y/licenses/idna_adapter-1.2.2/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/idna_adapter-1.2.2/LICENSE-MIT": {
          "bytes": 1062,
          "sha256": "8b43ce8accd61e9d370b5ca9e9c4f953279b5c239926c62315b40e24df51b726"
        },
        "usr/share/doc/fabrico11y/licenses/indexmap-2.14.2/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/indexmap-2.14.2/LICENSE-MIT": {
          "bytes": 1049,
          "sha256": "ecc269ef87fd38a1d98e30bfac9ba964a9dbd9315c3770fed98d4d7cb5882055"
        },
        "usr/share/doc/fabrico11y/licenses/interpolator-0.5.0/LICENSE-APACHE": {
          "bytes": 11357,
          "sha256": "abf8f3253498c07abb340315b01c73c2151f9f2a5622ea0b44bd8cadfa34072a"
        },
        "usr/share/doc/fabrico11y/licenses/interpolator-0.5.0/LICENSE-MIT": {
          "bytes": 1075,
          "sha256": "23d6f253d73a884498c6979c2d94f9aeaeb9d244557729b7706a332c16bce2f1"
        },
        "usr/share/doc/fabrico11y/licenses/itertools-0.14.0/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/itertools-0.14.0/LICENSE-MIT": {
          "bytes": 1043,
          "sha256": "7576269ea71f767b99297934c0b2367532690f8c4badc695edf8e04ab6a1e545"
        },
        "usr/share/doc/fabrico11y/licenses/itoa-1.0.18/LICENSE-APACHE": {
          "bytes": 9723,
          "sha256": "62c7a1e35f56406896d7aa7ca52d0cc0d272ac022b5d2796e7d6905db8a3636a"
        },
        "usr/share/doc/fabrico11y/licenses/itoa-1.0.18/LICENSE-MIT": {
          "bytes": 1023,
          "sha256": "23f18e03dc49df91622fe2a76176497404e46ced8a715d9d2b67a7446571cca3"
        },
        "usr/share/doc/fabrico11y/licenses/jobserver-0.1.35/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/jobserver-0.1.35/LICENSE-MIT": {
          "bytes": 1057,
          "sha256": "378f5840b258e2779c39418f3f2d7b2ba96f1c7917dd6be0713f88305dbda397"
        },
        "usr/share/doc/fabrico11y/licenses/js-sys-0.3.106/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/js-sys-0.3.106/LICENSE-MIT": {
          "bytes": 1057,
          "sha256": "378f5840b258e2779c39418f3f2d7b2ba96f1c7917dd6be0713f88305dbda397"
        },
        "usr/share/doc/fabrico11y/licenses/konst-0.2.20/LICENSE-ZLIB.md": {
          "bytes": 855,
          "sha256": "573e362dc50a6d9eb444cea38ef61587e16a0645cb8098ba13a2c42fdde72acd"
        },
        "usr/share/doc/fabrico11y/licenses/konst_macro_rules-0.2.19/LICENSE-ZLIB.md": {
          "bytes": 855,
          "sha256": "573e362dc50a6d9eb444cea38ef61587e16a0645cb8098ba13a2c42fdde72acd"
        },
        "usr/share/doc/fabrico11y/licenses/lazy_static-1.5.1/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/lazy_static-1.5.1/LICENSE-MIT": {
          "bytes": 1023,
          "sha256": "23f18e03dc49df91622fe2a76176497404e46ced8a715d9d2b67a7446571cca3"
        },
        "usr/share/doc/fabrico11y/licenses/leptos-0.8.22/LICENSE.leptos-repository": {
          "bytes": 1070,
          "sha256": "76356e713a0d1ea0bde549f4236b01c750100ab31790019843faa5aec449310f"
        },
        "usr/share/doc/fabrico11y/licenses/leptos_config-0.8.10/LICENSE": {
          "bytes": 1070,
          "sha256": "76356e713a0d1ea0bde549f4236b01c750100ab31790019843faa5aec449310f"
        },
        "usr/share/doc/fabrico11y/licenses/leptos_dom-0.8.8/LICENSE": {
          "bytes": 1070,
          "sha256": "76356e713a0d1ea0bde549f4236b01c750100ab31790019843faa5aec449310f"
        },
        "usr/share/doc/fabrico11y/licenses/leptos_hot_reload-0.8.7/LICENSE.leptos-repository": {
          "bytes": 1070,
          "sha256": "76356e713a0d1ea0bde549f4236b01c750100ab31790019843faa5aec449310f"
        },
        "usr/share/doc/fabrico11y/licenses/leptos_macro-0.8.19/LICENSE.leptos-repository": {
          "bytes": 1070,
          "sha256": "76356e713a0d1ea0bde549f4236b01c750100ab31790019843faa5aec449310f"
        },
        "usr/share/doc/fabrico11y/licenses/leptos_server-0.8.8/LICENSE": {
          "bytes": 1070,
          "sha256": "76356e713a0d1ea0bde549f4236b01c750100ab31790019843faa5aec449310f"
        },
        "usr/share/doc/fabrico11y/licenses/libc-0.2.189/LICENSE-APACHE": {
          "bytes": 9723,
          "sha256": "62c7a1e35f56406896d7aa7ca52d0cc0d272ac022b5d2796e7d6905db8a3636a"
        },
        "usr/share/doc/fabrico11y/licenses/libc-0.2.189/LICENSE-MIT": {
          "bytes": 1066,
          "sha256": "123a331b5dbf04c30097fa43b8f858bc85df671fe776de498d01f3d6b7c1f69e"
        },
        "usr/share/doc/fabrico11y/licenses/libm-0.2.16/LICENSE.txt": {
          "bytes": 14088,
          "sha256": "3823dda7cf046602f4b4e77ec8e227863dc4736037cc85bb33d9f19febe16bb7"
        },
        "usr/share/doc/fabrico11y/licenses/linux-raw-sys-0.12.1/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/linux-raw-sys-0.12.1/LICENSE-Apache-2.0_WITH_LLVM-exception": {
          "bytes": 12243,
          "sha256": "268872b9816f90fd8e85db5a28d33f8150ebb8dd016653fb39ef1f94f2686bc5"
        },
        "usr/share/doc/fabrico11y/licenses/linux-raw-sys-0.12.1/LICENSE-MIT": {
          "bytes": 1023,
          "sha256": "23f18e03dc49df91622fe2a76176497404e46ced8a715d9d2b67a7446571cca3"
        },
        "usr/share/doc/fabrico11y/licenses/litemap-0.8.3/LICENSE": {
          "bytes": 2195,
          "sha256": "f367c1b8e1aa262435251e442901da4607b4650e0e63a026f5044473ecfb90f2"
        },
        "usr/share/doc/fabrico11y/licenses/log-0.4.34/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/log-0.4.34/LICENSE-MIT": {
          "bytes": 1071,
          "sha256": "6485b8ed310d3f0340bf1ad1f47645069ce4069dcc6bb46c7d5c6faf41de1fdb"
        },
        "usr/share/doc/fabrico11y/licenses/manyhow-0.14.0/LICENSE-APACHE": {
          "bytes": 11357,
          "sha256": "abf8f3253498c07abb340315b01c73c2151f9f2a5622ea0b44bd8cadfa34072a"
        },
        "usr/share/doc/fabrico11y/licenses/manyhow-0.14.0/LICENSE-MIT": {
          "bytes": 1075,
          "sha256": "23d6f253d73a884498c6979c2d94f9aeaeb9d244557729b7706a332c16bce2f1"
        },
        "usr/share/doc/fabrico11y/licenses/manyhow-macros-0.14.0/LICENSE": {
          "bytes": 1075,
          "sha256": "7b273685779bddaafd4c83040dc25fe8c747b73d21f894741df9065609abdff9"
        },
        "usr/share/doc/fabrico11y/licenses/matchit-0.8.4/LICENSE": {
          "bytes": 1071,
          "sha256": "de701d0618d694feb1af90f02181a1763d9b0bdeb70a3a592781e529077dba65"
        },
        "usr/share/doc/fabrico11y/licenses/matchit-0.8.4/LICENSE.httprouter": {
          "bytes": 1522,
          "sha256": "162ce11ad71338d0a0c6ebaf5c48af72c6ae237b468859d3656fe2d9ed3f3a85"
        },
        "usr/share/doc/fabrico11y/licenses/memchr-2.8.3/COPYING": {
          "bytes": 126,
          "sha256": "01c266bced4a434da0051174d6bee16a4c82cf634e2679b6155d40d75012390f"
        },
        "usr/share/doc/fabrico11y/licenses/memchr-2.8.3/LICENSE-MIT": {
          "bytes": 1081,
          "sha256": "0f96a83840e146e43c0ec96a22ec1f392e0680e6c1226e6f3ba87e0740af850f"
        },
        "usr/share/doc/fabrico11y/licenses/mime-0.3.17/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/mime-0.3.17/LICENSE-MIT": {
          "bytes": 1058,
          "sha256": "df9cfd06d8a44d9a671eadd39ffd97f166481da015a30f45dfd27886209c5922"
        },
        "usr/share/doc/fabrico11y/licenses/minimal-lexical-0.2.1/LICENSE-APACHE": {
          "bytes": 10850,
          "sha256": "8173d5c29b4f956d532781d2b86e4e30f83e6b7878dce18c919451d6ba707c90"
        },
        "usr/share/doc/fabrico11y/licenses/minimal-lexical-0.2.1/LICENSE-MIT": {
          "bytes": 1023,
          "sha256": "23f18e03dc49df91622fe2a76176497404e46ced8a715d9d2b67a7446571cca3"
        },
        "usr/share/doc/fabrico11y/licenses/minimal-lexical-0.2.1/LICENSE.md": {
          "bytes": 2003,
          "sha256": "dbe1fff0fb1314b6af94f161511406275cf01c5a32441fbf24528a57a051d599"
        },
        "usr/share/doc/fabrico11y/licenses/mio-1.2.3/LICENSE": {
          "bytes": 1082,
          "sha256": "07919255c7e04793d8ea760d6c2ce32d19f9ff02bdbdde3ce90b1e1880929a9b"
        },
        "usr/share/doc/fabrico11y/licenses/next_tuple-0.1.0/LICENSE": {
          "bytes": 1070,
          "sha256": "76356e713a0d1ea0bde549f4236b01c750100ab31790019843faa5aec449310f"
        },
        "usr/share/doc/fabrico11y/licenses/nom-7.1.3/LICENSE": {
          "bytes": 1065,
          "sha256": "4dbda04344456f09a7a588140455413a9ac59b6b26a1ef7cdf9c800c012d87f0"
        },
        "usr/share/doc/fabrico11y/licenses/num-bigint-0.4.8/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/num-bigint-0.4.8/LICENSE-MIT": {
          "bytes": 1071,
          "sha256": "6485b8ed310d3f0340bf1ad1f47645069ce4069dcc6bb46c7d5c6faf41de1fdb"
        },
        "usr/share/doc/fabrico11y/licenses/num-bigint-0.5.1/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/num-bigint-0.5.1/LICENSE-MIT": {
          "bytes": 1071,
          "sha256": "6485b8ed310d3f0340bf1ad1f47645069ce4069dcc6bb46c7d5c6faf41de1fdb"
        },
        "usr/share/doc/fabrico11y/licenses/num-complex-0.4.6/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/num-complex-0.4.6/LICENSE-MIT": {
          "bytes": 1071,
          "sha256": "6485b8ed310d3f0340bf1ad1f47645069ce4069dcc6bb46c7d5c6faf41de1fdb"
        },
        "usr/share/doc/fabrico11y/licenses/num-conv-0.2.2/LICENSE-Apache": {
          "bytes": 10174,
          "sha256": "0d542e0c8804e39aa7f37eb00da5a762149dc682d7829451287e11b938e94594"
        },
        "usr/share/doc/fabrico11y/licenses/num-conv-0.2.2/LICENSE-MIT": {
          "bytes": 1050,
          "sha256": "e2e245f2b566d0bfafb0f6a04c16b82d710c4e6e7d799e39bb4ef6e541b85b98"
        },
        "usr/share/doc/fabrico11y/licenses/num-integer-0.1.47/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/num-integer-0.1.47/LICENSE-MIT": {
          "bytes": 1071,
          "sha256": "6485b8ed310d3f0340bf1ad1f47645069ce4069dcc6bb46c7d5c6faf41de1fdb"
        },
        "usr/share/doc/fabrico11y/licenses/num-traits-0.2.19/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/num-traits-0.2.19/LICENSE-MIT": {
          "bytes": 1071,
          "sha256": "6485b8ed310d3f0340bf1ad1f47645069ce4069dcc6bb46c7d5c6faf41de1fdb"
        },
        "usr/share/doc/fabrico11y/licenses/oco_ref-0.2.1/LICENSE": {
          "bytes": 1070,
          "sha256": "76356e713a0d1ea0bde549f4236b01c750100ab31790019843faa5aec449310f"
        },
        "usr/share/doc/fabrico11y/licenses/oid-registry-0.7.1/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/oid-registry-0.7.1/LICENSE-MIT": {
          "bytes": 1060,
          "sha256": "a5c61b93b6ee1d104af9920cf020ff3c7efe818e31fe562c72261847a728f513"
        },
        "usr/share/doc/fabrico11y/licenses/once_cell-1.21.4/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/once_cell-1.21.4/LICENSE-MIT": {
          "bytes": 1023,
          "sha256": "23f18e03dc49df91622fe2a76176497404e46ced8a715d9d2b67a7446571cca3"
        },
        "usr/share/doc/fabrico11y/licenses/openssl-0.10.81/LICENSE": {
          "bytes": 618,
          "sha256": "f3d4287b4a21c5176fea2f9bd4ae800696004e2fb8e05cbc818be513f188a941"
        },
        "usr/share/doc/fabrico11y/licenses/openssl-0.10.81/LICENSE-APACHE": {
          "bytes": 11358,
          "sha256": "c6596eb7be8581c18be736c846fb9173b69eccf6ef94c5135893ec56bd92ba08"
        },
        "usr/share/doc/fabrico11y/licenses/openssl-macros-0.1.1/LICENSE-APACHE": {
          "bytes": 11358,
          "sha256": "c6596eb7be8581c18be736c846fb9173b69eccf6ef94c5135893ec56bd92ba08"
        },
        "usr/share/doc/fabrico11y/licenses/openssl-macros-0.1.1/LICENSE-MIT": {
          "bytes": 1058,
          "sha256": "ea5ab440900ab271811d5c2dc02a9de6e03a6956ac5727e85c11d76df5883d30"
        },
        "usr/share/doc/fabrico11y/licenses/openssl-sys-0.9.117/LICENSE-MIT": {
          "bytes": 1057,
          "sha256": "378f5840b258e2779c39418f3f2d7b2ba96f1c7917dd6be0713f88305dbda397"
        },
        "usr/share/doc/fabrico11y/licenses/opentelemetry-0.33.0/LICENSE": {
          "bytes": 11357,
          "sha256": "c71d239df91726fc519c6eb72d318ec65820627232b2f796219e87dcf35d0ab4"
        },
        "usr/share/doc/fabrico11y/licenses/opentelemetry-proto-0.33.0/LICENSE": {
          "bytes": 11357,
          "sha256": "c71d239df91726fc519c6eb72d318ec65820627232b2f796219e87dcf35d0ab4"
        },
        "usr/share/doc/fabrico11y/licenses/opentelemetry_sdk-0.33.0/LICENSE": {
          "bytes": 11357,
          "sha256": "c71d239df91726fc519c6eb72d318ec65820627232b2f796219e87dcf35d0ab4"
        },
        "usr/share/doc/fabrico11y/licenses/or_poisoned-0.1.0/LICENSE": {
          "bytes": 1070,
          "sha256": "76356e713a0d1ea0bde549f4236b01c750100ab31790019843faa5aec449310f"
        },
        "usr/share/doc/fabrico11y/licenses/parking-2.2.1/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/parking-2.2.1/LICENSE-MIT": {
          "bytes": 1023,
          "sha256": "23f18e03dc49df91622fe2a76176497404e46ced8a715d9d2b67a7446571cca3"
        },
        "usr/share/doc/fabrico11y/licenses/parking-2.2.1/LICENSE-THIRD-PARTY": {
          "bytes": 451,
          "sha256": "9a6d7a3c1b8edcc706c4b6c37f8dae9a77f02c7f9051df603f975db136b55419"
        },
        "usr/share/doc/fabrico11y/licenses/parquet-60.0.0/LICENSE.txt": {
          "bytes": 11358,
          "sha256": "cfc7749b96f63bd31c3c42b5c471bf756814053e847c10f3eb003417bc523d30"
        },
        "usr/share/doc/fabrico11y/licenses/parquet-60.0.0/NOTICE.txt": {
          "bytes": 470,
          "sha256": "e5b198d7f809311723889814d99a92f808c69e89a847efa7a7b65270f5fdeae6"
        },
        "usr/share/doc/fabrico11y/licenses/pastey-0.1.1/LICENSE-APACHE": {
          "bytes": 9723,
          "sha256": "62c7a1e35f56406896d7aa7ca52d0cc0d272ac022b5d2796e7d6905db8a3636a"
        },
        "usr/share/doc/fabrico11y/licenses/pastey-0.1.1/LICENSE-MIT": {
          "bytes": 1023,
          "sha256": "23f18e03dc49df91622fe2a76176497404e46ced8a715d9d2b67a7446571cca3"
        },
        "usr/share/doc/fabrico11y/licenses/pastey-0.2.3/LICENSE-APACHE": {
          "bytes": 9723,
          "sha256": "62c7a1e35f56406896d7aa7ca52d0cc0d272ac022b5d2796e7d6905db8a3636a"
        },
        "usr/share/doc/fabrico11y/licenses/pastey-0.2.3/LICENSE-MIT": {
          "bytes": 1023,
          "sha256": "23f18e03dc49df91622fe2a76176497404e46ced8a715d9d2b67a7446571cca3"
        },
        "usr/share/doc/fabrico11y/licenses/pathdiff-0.2.3/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "dd7818e575815db1fc6ba5ae894cd1674dfbff78562407b1f9f44da0fb857fe4"
        },
        "usr/share/doc/fabrico11y/licenses/pathdiff-0.2.3/LICENSE-MIT": {
          "bytes": 1023,
          "sha256": "23f18e03dc49df91622fe2a76176497404e46ced8a715d9d2b67a7446571cca3"
        },
        "usr/share/doc/fabrico11y/licenses/percent-encoding-2.3.2/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/percent-encoding-2.3.2/LICENSE-MIT": {
          "bytes": 1072,
          "sha256": "b38f11f6096706e6de553dabe2a7ed142d59b6fa8c97e290c67496154745cdd5"
        },
        "usr/share/doc/fabrico11y/licenses/pin-project-1.1.13/LICENSE-APACHE": {
          "bytes": 10174,
          "sha256": "0d542e0c8804e39aa7f37eb00da5a762149dc682d7829451287e11b938e94594"
        },
        "usr/share/doc/fabrico11y/licenses/pin-project-1.1.13/LICENSE-MIT": {
          "bytes": 1023,
          "sha256": "23f18e03dc49df91622fe2a76176497404e46ced8a715d9d2b67a7446571cca3"
        },
        "usr/share/doc/fabrico11y/licenses/pin-project-internal-1.1.13/LICENSE-APACHE": {
          "bytes": 10174,
          "sha256": "0d542e0c8804e39aa7f37eb00da5a762149dc682d7829451287e11b938e94594"
        },
        "usr/share/doc/fabrico11y/licenses/pin-project-internal-1.1.13/LICENSE-MIT": {
          "bytes": 1023,
          "sha256": "23f18e03dc49df91622fe2a76176497404e46ced8a715d9d2b67a7446571cca3"
        },
        "usr/share/doc/fabrico11y/licenses/pin-project-lite-0.2.17/LICENSE-APACHE": {
          "bytes": 10174,
          "sha256": "0d542e0c8804e39aa7f37eb00da5a762149dc682d7829451287e11b938e94594"
        },
        "usr/share/doc/fabrico11y/licenses/pin-project-lite-0.2.17/LICENSE-MIT": {
          "bytes": 1023,
          "sha256": "23f18e03dc49df91622fe2a76176497404e46ced8a715d9d2b67a7446571cca3"
        },
        "usr/share/doc/fabrico11y/licenses/pkg-config-0.3.34/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/pkg-config-0.3.34/LICENSE-MIT": {
          "bytes": 1057,
          "sha256": "378f5840b258e2779c39418f3f2d7b2ba96f1c7917dd6be0713f88305dbda397"
        },
        "usr/share/doc/fabrico11y/licenses/portable-atomic-1.15.0/LICENSE-APACHE": {
          "bytes": 10174,
          "sha256": "0d542e0c8804e39aa7f37eb00da5a762149dc682d7829451287e11b938e94594"
        },
        "usr/share/doc/fabrico11y/licenses/portable-atomic-1.15.0/LICENSE-MIT": {
          "bytes": 1023,
          "sha256": "23f18e03dc49df91622fe2a76176497404e46ced8a715d9d2b67a7446571cca3"
        },
        "usr/share/doc/fabrico11y/licenses/potential_utf-0.1.6/LICENSE": {
          "bytes": 2195,
          "sha256": "f367c1b8e1aa262435251e442901da4607b4650e0e63a026f5044473ecfb90f2"
        },
        "usr/share/doc/fabrico11y/licenses/powerfmt-0.2.1/LICENSE-Apache": {
          "bytes": 11349,
          "sha256": "155420c6403d4e0fca34105e3c03fdd6939b64c393c7ec6f95f5b72c5474eab0"
        },
        "usr/share/doc/fabrico11y/licenses/powerfmt-0.2.1/LICENSE-MIT": {
          "bytes": 1062,
          "sha256": "070dbc7dda03a29296f2d58bdb9b7331af90f2abc9f31df22875d1eabaf29852"
        },
        "usr/share/doc/fabrico11y/licenses/ppv-lite86-0.2.21/LICENSE-APACHE": {
          "bytes": 10854,
          "sha256": "0218327e7a480793ffdd4eb792379a9709e5c135c7ba267f709d6f6d4d70af0a"
        },
        "usr/share/doc/fabrico11y/licenses/ppv-lite86-0.2.21/LICENSE-MIT": {
          "bytes": 1076,
          "sha256": "4cada0bd02ea3692eee6f16400d86c6508bbd3bafb2b65fed0419f36d4f83e8f"
        },
        "usr/share/doc/fabrico11y/licenses/prettyplease-0.3.0/LICENSE-APACHE": {
          "bytes": 9723,
          "sha256": "62c7a1e35f56406896d7aa7ca52d0cc0d272ac022b5d2796e7d6905db8a3636a"
        },
        "usr/share/doc/fabrico11y/licenses/prettyplease-0.3.0/LICENSE-MIT": {
          "bytes": 1023,
          "sha256": "23f18e03dc49df91622fe2a76176497404e46ced8a715d9d2b67a7446571cca3"
        },
        "usr/share/doc/fabrico11y/licenses/proc-macro-utils-0.10.0/LICENSE-APACHE": {
          "bytes": 11357,
          "sha256": "abf8f3253498c07abb340315b01c73c2151f9f2a5622ea0b44bd8cadfa34072a"
        },
        "usr/share/doc/fabrico11y/licenses/proc-macro-utils-0.10.0/LICENSE-MIT": {
          "bytes": 1075,
          "sha256": "23d6f253d73a884498c6979c2d94f9aeaeb9d244557729b7706a332c16bce2f1"
        },
        "usr/share/doc/fabrico11y/licenses/proc-macro2-1.0.107/LICENSE-APACHE": {
          "bytes": 9723,
          "sha256": "62c7a1e35f56406896d7aa7ca52d0cc0d272ac022b5d2796e7d6905db8a3636a"
        },
        "usr/share/doc/fabrico11y/licenses/proc-macro2-1.0.107/LICENSE-MIT": {
          "bytes": 1023,
          "sha256": "23f18e03dc49df91622fe2a76176497404e46ced8a715d9d2b67a7446571cca3"
        },
        "usr/share/doc/fabrico11y/licenses/proc-macro2-diagnostics-0.11.0/LICENSE-APACHE": {
          "bytes": 9723,
          "sha256": "62c7a1e35f56406896d7aa7ca52d0cc0d272ac022b5d2796e7d6905db8a3636a"
        },
        "usr/share/doc/fabrico11y/licenses/proc-macro2-diagnostics-0.11.0/LICENSE-MIT": {
          "bytes": 1085,
          "sha256": "38176bb6aad910a449a304967836091da15384cdb73c7477d805b1f6045d14d6"
        },
        "usr/share/doc/fabrico11y/licenses/proptest-1.11.0/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/proptest-1.11.0/LICENSE-MIT": {
          "bytes": 1060,
          "sha256": "d8e0806926ce9f0a5030c382ecc0ffdf6de6fbea5c69a458435fd443fa7a5b92"
        },
        "usr/share/doc/fabrico11y/licenses/prost-0.14.4/LICENSE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/prost-derive-0.14.4/LICENSE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/quick-error-1.2.3/LICENSE-APACHE": {
          "bytes": 11358,
          "sha256": "c6596eb7be8581c18be736c846fb9173b69eccf6ef94c5135893ec56bd92ba08"
        },
        "usr/share/doc/fabrico11y/licenses/quick-error-1.2.3/LICENSE-MIT": {
          "bytes": 1070,
          "sha256": "058f01fe181608d027fcde7e528fc03ea3cf90f30903c407644b0a9bbc54f500"
        },
        "usr/share/doc/fabrico11y/licenses/quote-1.0.47/LICENSE-APACHE": {
          "bytes": 9723,
          "sha256": "62c7a1e35f56406896d7aa7ca52d0cc0d272ac022b5d2796e7d6905db8a3636a"
        },
        "usr/share/doc/fabrico11y/licenses/quote-1.0.47/LICENSE-MIT": {
          "bytes": 1023,
          "sha256": "23f18e03dc49df91622fe2a76176497404e46ced8a715d9d2b67a7446571cca3"
        },
        "usr/share/doc/fabrico11y/licenses/quote-use-0.9.0/LICENSE": {
          "bytes": 1057,
          "sha256": "522c909460ec03b8ea01e5126d2948fb55897f613fd3520c86546d8268c90ad8"
        },
        "usr/share/doc/fabrico11y/licenses/quote-use-macros-0.9.0/LICENSE": {
          "bytes": 1057,
          "sha256": "522c909460ec03b8ea01e5126d2948fb55897f613fd3520c86546d8268c90ad8"
        },
        "usr/share/doc/fabrico11y/licenses/r-efi-5.3.0/AUTHORS": {
          "bytes": 3693,
          "sha256": "ff92bed461f50338dd703a9ba9aee496a425957873df1d91192776e4bdf5dda7"
        },
        "usr/share/doc/fabrico11y/licenses/r-efi-6.0.0/AUTHORS": {
          "bytes": 3733,
          "sha256": "d027e91dbc9cdbb2f1190068e498bd6b61cff022b6a032b191021ba658d96111"
        },
        "usr/share/doc/fabrico11y/licenses/rand-0.9.5/LICENSE-APACHE": {
          "bytes": 9724,
          "sha256": "35242e7a83f69875e6edeff02291e688c97caafe2f8902e4e19b49d3e78b4cab"
        },
        "usr/share/doc/fabrico11y/licenses/rand-0.9.5/LICENSE-MIT": {
          "bytes": 1117,
          "sha256": "209fbbe0ad52d9235e37badf9cadfe4dbdc87203179c0899e738b39ade42177b"
        },
        "usr/share/doc/fabrico11y/licenses/rand_chacha-0.9.0/LICENSE-APACHE": {
          "bytes": 9724,
          "sha256": "35242e7a83f69875e6edeff02291e688c97caafe2f8902e4e19b49d3e78b4cab"
        },
        "usr/share/doc/fabrico11y/licenses/rand_chacha-0.9.0/LICENSE-MIT": {
          "bytes": 1117,
          "sha256": "209fbbe0ad52d9235e37badf9cadfe4dbdc87203179c0899e738b39ade42177b"
        },
        "usr/share/doc/fabrico11y/licenses/rand_core-0.9.5/LICENSE-APACHE": {
          "bytes": 10282,
          "sha256": "6df43f6f4b5d4587f3d8d71e45532c688fd168afa5fe89d571cb32fa09c4ef51"
        },
        "usr/share/doc/fabrico11y/licenses/rand_core-0.9.5/LICENSE-MIT": {
          "bytes": 1117,
          "sha256": "209fbbe0ad52d9235e37badf9cadfe4dbdc87203179c0899e738b39ade42177b"
        },
        "usr/share/doc/fabrico11y/licenses/rand_distr-0.5.1/LICENSE-APACHE": {
          "bytes": 10282,
          "sha256": "6df43f6f4b5d4587f3d8d71e45532c688fd168afa5fe89d571cb32fa09c4ef51"
        },
        "usr/share/doc/fabrico11y/licenses/rand_distr-0.5.1/LICENSE-MIT": {
          "bytes": 1070,
          "sha256": "a771e4354f6b3ad4c92da1a5c9a239b6c291527db869632ecea4f20e24ca1135"
        },
        "usr/share/doc/fabrico11y/licenses/rand_xorshift-0.4.0/LICENSE-APACHE": {
          "bytes": 9724,
          "sha256": "35242e7a83f69875e6edeff02291e688c97caafe2f8902e4e19b49d3e78b4cab"
        },
        "usr/share/doc/fabrico11y/licenses/rand_xorshift-0.4.0/LICENSE-MIT": {
          "bytes": 1117,
          "sha256": "209fbbe0ad52d9235e37badf9cadfe4dbdc87203179c0899e738b39ade42177b"
        },
        "usr/share/doc/fabrico11y/licenses/reactive_graph-0.2.15/LICENSE": {
          "bytes": 1070,
          "sha256": "76356e713a0d1ea0bde549f4236b01c750100ab31790019843faa5aec449310f"
        },
        "usr/share/doc/fabrico11y/licenses/reactive_stores-0.4.4/LICENSE": {
          "bytes": 1070,
          "sha256": "76356e713a0d1ea0bde549f4236b01c750100ab31790019843faa5aec449310f"
        },
        "usr/share/doc/fabrico11y/licenses/reactive_stores_macro-0.4.4/LICENSE": {
          "bytes": 1070,
          "sha256": "76356e713a0d1ea0bde549f4236b01c750100ab31790019843faa5aec449310f"
        },
        "usr/share/doc/fabrico11y/licenses/regex-1.13.1/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/regex-1.13.1/LICENSE-MIT": {
          "bytes": 1071,
          "sha256": "6485b8ed310d3f0340bf1ad1f47645069ce4069dcc6bb46c7d5c6faf41de1fdb"
        },
        "usr/share/doc/fabrico11y/licenses/regex-automata-0.4.18/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/regex-automata-0.4.18/LICENSE-MIT": {
          "bytes": 1071,
          "sha256": "6485b8ed310d3f0340bf1ad1f47645069ce4069dcc6bb46c7d5c6faf41de1fdb"
        },
        "usr/share/doc/fabrico11y/licenses/regex-syntax-0.8.11/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/regex-syntax-0.8.11/LICENSE-MIT": {
          "bytes": 1071,
          "sha256": "6485b8ed310d3f0340bf1ad1f47645069ce4069dcc6bb46c7d5c6faf41de1fdb"
        },
        "usr/share/doc/fabrico11y/licenses/ring-0.17.14/LICENSE": {
          "bytes": 499,
          "sha256": "b3d734001a94efff3579978d953391aa7115f877657d25eb54037a43875d078a"
        },
        "usr/share/doc/fabrico11y/licenses/ring-0.17.14/LICENSE-BoringSSL": {
          "bytes": 14870,
          "sha256": "005fc765ddc5115da796cca915baa9557abae13ff35e0a47c47affc56f6c414d"
        },
        "usr/share/doc/fabrico11y/licenses/ring-0.17.14/LICENSE-other-bits": {
          "bytes": 731,
          "sha256": "f025ccfb7dfb6bdfedc75ca0f67acc69e6fb4998143d834f7c2f38a29989680f"
        },
        "usr/share/doc/fabrico11y/licenses/rstml-0.13.1/LICENSE": {
          "bytes": 1097,
          "sha256": "f99321bd5b3678fae12d43f1ae77064b2a0f6db3646c36d5171a38ecd01e744c"
        },
        "usr/share/doc/fabrico11y/licenses/rustc-hash-2.1.3/LICENSE-APACHE": {
          "bytes": 9722,
          "sha256": "95bd3988beee069fa2848f648dab43cc6e0b2add2ad6bcb17360caf749802bcc"
        },
        "usr/share/doc/fabrico11y/licenses/rustc-hash-2.1.3/LICENSE-MIT": {
          "bytes": 1022,
          "sha256": "30fefc3a7d6a0041541858293bcbea2dde4caa4c0a5802f996a7f7e8c0085652"
        },
        "usr/share/doc/fabrico11y/licenses/rustc_version-0.4.1/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/rustc_version-0.4.1/LICENSE-MIT": {
          "bytes": 1071,
          "sha256": "c9a75f18b9ab2927829a208fc6aa2cf4e63b8420887ba29cdb265d6619ae82d5"
        },
        "usr/share/doc/fabrico11y/licenses/rusticata-macros-4.1.0/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/rusticata-macros-4.1.0/LICENSE-MIT": {
          "bytes": 1060,
          "sha256": "a5c61b93b6ee1d104af9920cf020ff3c7efe818e31fe562c72261847a728f513"
        },
        "usr/share/doc/fabrico11y/licenses/rustix-1.1.5/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/rustix-1.1.5/LICENSE-Apache-2.0_WITH_LLVM-exception": {
          "bytes": 12243,
          "sha256": "268872b9816f90fd8e85db5a28d33f8150ebb8dd016653fb39ef1f94f2686bc5"
        },
        "usr/share/doc/fabrico11y/licenses/rustix-1.1.5/LICENSE-MIT": {
          "bytes": 1023,
          "sha256": "23f18e03dc49df91622fe2a76176497404e46ced8a715d9d2b67a7446571cca3"
        },
        "usr/share/doc/fabrico11y/licenses/rustls-0.23.45/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/rustls-0.23.45/LICENSE-ISC": {
          "bytes": 775,
          "sha256": "7cfafc877eccc46c0e346ccbaa5c51bb6b894d2b818e617d970211e232785ad4"
        },
        "usr/share/doc/fabrico11y/licenses/rustls-0.23.45/LICENSE-MIT": {
          "bytes": 1082,
          "sha256": "709e3175b4212f7b13aa93971c9f62ff8c69ec45ad8c6532a7e0c41d7a7d6f8c"
        },
        "usr/share/doc/fabrico11y/licenses/rustls-pki-types-1.15.1/LICENSE-APACHE": {
          "bytes": 10835,
          "sha256": "45fd05c4865e7c350b98ad7ac50e1b15462d49af4a91e9b0c9dd933dc9a69742"
        },
        "usr/share/doc/fabrico11y/licenses/rustls-pki-types-1.15.1/LICENSE-MIT": {
          "bytes": 1080,
          "sha256": "9117d922e667125508dde62b02c1f57ed22f5ad21eb536aa2e2d99e1c796e639"
        },
        "usr/share/doc/fabrico11y/licenses/rustls-webpki-0.103.15/LICENSE": {
          "bytes": 916,
          "sha256": "5b698ca13897be3afdb7174256fa1574f8c6892b8bea1a66dd6469d3fe27885a"
        },
        "usr/share/doc/fabrico11y/licenses/rustversion-1.0.23/LICENSE-APACHE": {
          "bytes": 9723,
          "sha256": "62c7a1e35f56406896d7aa7ca52d0cc0d272ac022b5d2796e7d6905db8a3636a"
        },
        "usr/share/doc/fabrico11y/licenses/rustversion-1.0.23/LICENSE-MIT": {
          "bytes": 1023,
          "sha256": "23f18e03dc49df91622fe2a76176497404e46ced8a715d9d2b67a7446571cca3"
        },
        "usr/share/doc/fabrico11y/licenses/rusty-fork-0.3.1/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/rusty-fork-0.3.1/LICENSE-MIT": {
          "bytes": 1060,
          "sha256": "d8e0806926ce9f0a5030c382ecc0ffdf6de6fbea5c69a458435fd443fa7a5b92"
        },
        "usr/share/doc/fabrico11y/licenses/same-file-1.0.6/COPYING": {
          "bytes": 126,
          "sha256": "01c266bced4a434da0051174d6bee16a4c82cf634e2679b6155d40d75012390f"
        },
        "usr/share/doc/fabrico11y/licenses/same-file-1.0.6/LICENSE-MIT": {
          "bytes": 1081,
          "sha256": "cb3c929a05e6cbc9de9ab06a4c57eeb60ca8c724bef6c138c87d3a577e27aa14"
        },
        "usr/share/doc/fabrico11y/licenses/scoped-tls-1.0.1/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/scoped-tls-1.0.1/LICENSE-MIT": {
          "bytes": 1057,
          "sha256": "378f5840b258e2779c39418f3f2d7b2ba96f1c7917dd6be0713f88305dbda397"
        },
        "usr/share/doc/fabrico11y/licenses/semver-1.0.28/LICENSE-APACHE": {
          "bytes": 9723,
          "sha256": "62c7a1e35f56406896d7aa7ca52d0cc0d272ac022b5d2796e7d6905db8a3636a"
        },
        "usr/share/doc/fabrico11y/licenses/semver-1.0.28/LICENSE-MIT": {
          "bytes": 1023,
          "sha256": "23f18e03dc49df91622fe2a76176497404e46ced8a715d9d2b67a7446571cca3"
        },
        "usr/share/doc/fabrico11y/licenses/send_wrapper-0.6.0/LICENSE-APACHE.txt": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/send_wrapper-0.6.0/LICENSE-MIT.txt": {
          "bytes": 1023,
          "sha256": "23f18e03dc49df91622fe2a76176497404e46ced8a715d9d2b67a7446571cca3"
        },
        "usr/share/doc/fabrico11y/licenses/seq-macro-0.3.6/LICENSE-APACHE": {
          "bytes": 9723,
          "sha256": "62c7a1e35f56406896d7aa7ca52d0cc0d272ac022b5d2796e7d6905db8a3636a"
        },
        "usr/share/doc/fabrico11y/licenses/seq-macro-0.3.6/LICENSE-MIT": {
          "bytes": 1023,
          "sha256": "23f18e03dc49df91622fe2a76176497404e46ced8a715d9d2b67a7446571cca3"
        },
        "usr/share/doc/fabrico11y/licenses/serde-1.0.228/LICENSE-APACHE": {
          "bytes": 9723,
          "sha256": "62c7a1e35f56406896d7aa7ca52d0cc0d272ac022b5d2796e7d6905db8a3636a"
        },
        "usr/share/doc/fabrico11y/licenses/serde-1.0.228/LICENSE-MIT": {
          "bytes": 1023,
          "sha256": "23f18e03dc49df91622fe2a76176497404e46ced8a715d9d2b67a7446571cca3"
        },
        "usr/share/doc/fabrico11y/licenses/serde_cbor_2-0.13.0/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/serde_cbor_2-0.13.0/LICENSE-MIT": {
          "bytes": 1051,
          "sha256": "e03e58ea9205f51989b7a50f450051b24e6516cc1f0b920222dcda992072be99"
        },
        "usr/share/doc/fabrico11y/licenses/serde_core-1.0.228/LICENSE-APACHE": {
          "bytes": 9723,
          "sha256": "62c7a1e35f56406896d7aa7ca52d0cc0d272ac022b5d2796e7d6905db8a3636a"
        },
        "usr/share/doc/fabrico11y/licenses/serde_core-1.0.228/LICENSE-MIT": {
          "bytes": 1023,
          "sha256": "23f18e03dc49df91622fe2a76176497404e46ced8a715d9d2b67a7446571cca3"
        },
        "usr/share/doc/fabrico11y/licenses/serde_derive-1.0.228/LICENSE-APACHE": {
          "bytes": 9723,
          "sha256": "62c7a1e35f56406896d7aa7ca52d0cc0d272ac022b5d2796e7d6905db8a3636a"
        },
        "usr/share/doc/fabrico11y/licenses/serde_derive-1.0.228/LICENSE-MIT": {
          "bytes": 1023,
          "sha256": "23f18e03dc49df91622fe2a76176497404e46ced8a715d9d2b67a7446571cca3"
        },
        "usr/share/doc/fabrico11y/licenses/serde_json-1.0.150/LICENSE-APACHE": {
          "bytes": 9723,
          "sha256": "62c7a1e35f56406896d7aa7ca52d0cc0d272ac022b5d2796e7d6905db8a3636a"
        },
        "usr/share/doc/fabrico11y/licenses/serde_json-1.0.150/LICENSE-MIT": {
          "bytes": 1023,
          "sha256": "23f18e03dc49df91622fe2a76176497404e46ced8a715d9d2b67a7446571cca3"
        },
        "usr/share/doc/fabrico11y/licenses/serde_path_to_error-0.1.20/LICENSE-APACHE": {
          "bytes": 9723,
          "sha256": "62c7a1e35f56406896d7aa7ca52d0cc0d272ac022b5d2796e7d6905db8a3636a"
        },
        "usr/share/doc/fabrico11y/licenses/serde_path_to_error-0.1.20/LICENSE-MIT": {
          "bytes": 1023,
          "sha256": "23f18e03dc49df91622fe2a76176497404e46ced8a715d9d2b67a7446571cca3"
        },
        "usr/share/doc/fabrico11y/licenses/serde_qs-0.15.0/LICENSE-APACHE": {
          "bytes": 9723,
          "sha256": "62c7a1e35f56406896d7aa7ca52d0cc0d272ac022b5d2796e7d6905db8a3636a"
        },
        "usr/share/doc/fabrico11y/licenses/serde_qs-0.15.0/LICENSE-MIT": {
          "bytes": 1118,
          "sha256": "91c134b29883adac1ecf292a09a3cb20789b304e72d199754696fd4ff10cce8e"
        },
        "usr/share/doc/fabrico11y/licenses/serde_spanned-1.1.2/LICENSE-APACHE": {
          "bytes": 11349,
          "sha256": "249fdb6694467dd615b259f7ddde07be3f8ae5a72cecebb0e24f6629af4215fe"
        },
        "usr/share/doc/fabrico11y/licenses/serde_spanned-1.1.2/LICENSE-MIT": {
          "bytes": 1062,
          "sha256": "6efb0476a1cc085077ed49357026d8c173bf33017278ef440f222fb9cbcb66e6"
        },
        "usr/share/doc/fabrico11y/licenses/server_fn-0.8.13/LICENSE": {
          "bytes": 1070,
          "sha256": "76356e713a0d1ea0bde549f4236b01c750100ab31790019843faa5aec449310f"
        },
        "usr/share/doc/fabrico11y/licenses/server_fn_macro-0.8.12/LICENSE.leptos-repository": {
          "bytes": 1070,
          "sha256": "76356e713a0d1ea0bde549f4236b01c750100ab31790019843faa5aec449310f"
        },
        "usr/share/doc/fabrico11y/licenses/server_fn_macro_default-0.8.6/LICENSE.leptos-repository": {
          "bytes": 1070,
          "sha256": "76356e713a0d1ea0bde549f4236b01c750100ab31790019843faa5aec449310f"
        },
        "usr/share/doc/fabrico11y/licenses/sha2-0.10.9/LICENSE-APACHE": {
          "bytes": 10849,
          "sha256": "a9040321c3712d8fd0b09cf52b17445de04a23a10165049ae187cd39e5c86be5"
        },
        "usr/share/doc/fabrico11y/licenses/sha2-0.10.9/LICENSE-MIT": {
          "bytes": 1138,
          "sha256": "b4eb00df6e2a4d22518fcaa6a2b4646f249b3a3c9814509b22bd2091f1392ff1"
        },
        "usr/share/doc/fabrico11y/licenses/shlex-2.0.1/LICENSE-APACHE": {
          "bytes": 566,
          "sha256": "553fffcd9b1cb158bc3e9edc35da85ca5c3b3d7d2e61c883ebcfa8a65814b583"
        },
        "usr/share/doc/fabrico11y/licenses/shlex-2.0.1/LICENSE-MIT": {
          "bytes": 1092,
          "sha256": "4455bf75a91154108304cb283e0fea9948c14f13e20d60887cf2552449dea3b1"
        },
        "usr/share/doc/fabrico11y/licenses/signal-hook-registry-1.4.8/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/signal-hook-registry-1.4.8/LICENSE-MIT": {
          "bytes": 1068,
          "sha256": "503558bfefe66ca15e4e3f7955b3cb0ec87fd52f29bf24b336af7bd00e946d5c"
        },
        "usr/share/doc/fabrico11y/licenses/slab-0.4.12/LICENSE": {
          "bytes": 1055,
          "sha256": "8ce0830173fdac609dfb4ea603fdc002c2f4af0dc9b1a005653f5da9cf534b18"
        },
        "usr/share/doc/fabrico11y/licenses/slotmap-1.1.1/LICENSE": {
          "bytes": 884,
          "sha256": "6cec81441b2ab2b5090954c1fb5d0bcca81b86487b5849061fa8952d20ef67d4"
        },
        "usr/share/doc/fabrico11y/licenses/smallvec-1.16.2/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/smallvec-1.16.2/LICENSE-MIT": {
          "bytes": 1072,
          "sha256": "0b28172679e0009b655da42797c03fd163a3379d5cfa67ba1f1655e974a2a1a9"
        },
        "usr/share/doc/fabrico11y/licenses/socket2-0.6.5/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/socket2-0.6.5/LICENSE-MIT": {
          "bytes": 1057,
          "sha256": "378f5840b258e2779c39418f3f2d7b2ba96f1c7917dd6be0713f88305dbda397"
        },
        "usr/share/doc/fabrico11y/licenses/source/base64urlsafedata-0.5.5.crate": {
          "bytes": 7087,
          "sha256": "b08e33815c87d8cadcddb1e74ac307368a3751fbe40c961538afa21a1899f21c"
        },
        "usr/share/doc/fabrico11y/licenses/source/convert_case_extras-0.2.0.crate": {
          "bytes": 5431,
          "sha256": "589c70f0faf8aa9d17787557d5eae854d7755cac50f5c3d12c81d3d57661cebb"
        },
        "usr/share/doc/fabrico11y/licenses/source/drain_filter_polyfill-0.1.3.crate": {
          "bytes": 3687,
          "sha256": "669a445ee724c5c69b1b06fe0b63e70a1c84bc9bb7d9696cd4f4e3ec45050408"
        },
        "usr/share/doc/fabrico11y/licenses/source/erased-0.1.2.crate": {
          "bytes": 3915,
          "sha256": "a1731451909bde27714eacba19c2566362a7f35224f52b153d3f42cf60f72472"
        },
        "usr/share/doc/fabrico11y/licenses/source/hydration_context-0.3.2.crate": {
          "bytes": 10323,
          "sha256": "285b05858fe7d58c5eff059f7b46c228fd86996d996c59eb35fc0340d174f640"
        },
        "usr/share/doc/fabrico11y/licenses/source/leptos-0.8.22-local.tar.gz": {
          "bytes": 92507,
          "sha256": "e48b08072b8fa4a3231b47d72059626b226993e20b2e68a211ebd2e07f4fb3d2"
        },
        "usr/share/doc/fabrico11y/licenses/source/leptos_hot_reload-0.8.7.crate": {
          "bytes": 18023,
          "sha256": "d84989bd3d604e66adbfe13a32bec2ea47bdcb6c9fcd643f784facbb32f6ef10"
        },
        "usr/share/doc/fabrico11y/licenses/source/leptos_macro-0.8.19.crate": {
          "bytes": 66351,
          "sha256": "0902af1e6947ffc7e906b7003a165f76f178dc711a47b74241025090b0c32a72"
        },
        "usr/share/doc/fabrico11y/licenses/source/manifest.json": {
          "bytes": 4026,
          "sha256": "383ef42fc431237b94bde3fdc796e28995f6b689c800d21f451bcb1e70c98bd6"
        },
        "usr/share/doc/fabrico11y/licenses/source/server_fn_macro-0.8.12.crate": {
          "bytes": 17931,
          "sha256": "ce79d7b6ab93f7994e5ff4999eb962f2aea370d7c3b91986eb75da738a8e65f9"
        },
        "usr/share/doc/fabrico11y/licenses/source/server_fn_macro_default-0.8.6.crate": {
          "bytes": 3645,
          "sha256": "d9a4f81a0d855f279c3448243138a55cbfdd9851da9341b9c1e5971b90089e61"
        },
        "usr/share/doc/fabrico11y/licenses/source/webauthn-attestation-ca-0.5.5.crate": {
          "bytes": 6474,
          "sha256": "6475c0bbd1a3f04afaa3e98880408c5be61680c5e6bd3c6f8c250990d5d3e18e"
        },
        "usr/share/doc/fabrico11y/licenses/source/webauthn-rs-0.5.5.crate": {
          "bytes": 29574,
          "sha256": "6c548915e0e92ee946bbf2aecf01ea21bef53d974b0793cc6732ba81a03fc422"
        },
        "usr/share/doc/fabrico11y/licenses/source/webauthn-rs-core-0.5.5.crate": {
          "bytes": 124373,
          "sha256": "296d2d501feb715d80b8e186fb88bab1073bca17f460303a1013d17b673bea6a"
        },
        "usr/share/doc/fabrico11y/licenses/source/webauthn-rs-proto-0.5.5.crate": {
          "bytes": 18465,
          "sha256": "c37393beac9c1ed1ca6dbb30b1e01783fb316ab3a45d90ecd48c99052dd7ef1e"
        },
        "usr/share/doc/fabrico11y/licenses/stable_deref_trait-1.2.1/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/stable_deref_trait-1.2.1/LICENSE-MIT": {
          "bytes": 1056,
          "sha256": "5e05b024f653a5ce199e77cbbbd42fb5553562ec714b819421ed0c3e552a75d7"
        },
        "usr/share/doc/fabrico11y/licenses/subtle-2.6.1/LICENSE": {
          "bytes": 1582,
          "sha256": "d1fc1bc0d155df60b2e7705b6b2ae02a05c96f948e1cec6e2fb86360b09f346b"
        },
        "usr/share/doc/fabrico11y/licenses/syn-2.0.119/LICENSE-APACHE": {
          "bytes": 9723,
          "sha256": "62c7a1e35f56406896d7aa7ca52d0cc0d272ac022b5d2796e7d6905db8a3636a"
        },
        "usr/share/doc/fabrico11y/licenses/syn-2.0.119/LICENSE-MIT": {
          "bytes": 1023,
          "sha256": "23f18e03dc49df91622fe2a76176497404e46ced8a715d9d2b67a7446571cca3"
        },
        "usr/share/doc/fabrico11y/licenses/syn-3.0.6/LICENSE-APACHE": {
          "bytes": 9723,
          "sha256": "62c7a1e35f56406896d7aa7ca52d0cc0d272ac022b5d2796e7d6905db8a3636a"
        },
        "usr/share/doc/fabrico11y/licenses/syn-3.0.6/LICENSE-MIT": {
          "bytes": 1023,
          "sha256": "23f18e03dc49df91622fe2a76176497404e46ced8a715d9d2b67a7446571cca3"
        },
        "usr/share/doc/fabrico11y/licenses/sync_wrapper-1.0.2/LICENSE": {
          "bytes": 10174,
          "sha256": "0d542e0c8804e39aa7f37eb00da5a762149dc682d7829451287e11b938e94594"
        },
        "usr/share/doc/fabrico11y/licenses/synstructure-0.13.2/LICENSE": {
          "bytes": 1052,
          "sha256": "219920e865eee70b7dcfc948a86b099e7f4fe2de01bcca2ca9a20c0a033f2b59"
        },
        "usr/share/doc/fabrico11y/licenses/synstructure-0.14.0/LICENSE": {
          "bytes": 1052,
          "sha256": "219920e865eee70b7dcfc948a86b099e7f4fe2de01bcca2ca9a20c0a033f2b59"
        },
        "usr/share/doc/fabrico11y/licenses/tachys-0.2.19/LICENSE": {
          "bytes": 1070,
          "sha256": "76356e713a0d1ea0bde549f4236b01c750100ab31790019843faa5aec449310f"
        },
        "usr/share/doc/fabrico11y/licenses/tempfile-3.27.0/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/tempfile-3.27.0/LICENSE-MIT": {
          "bytes": 1056,
          "sha256": "8b427f5bc501764575e52ba4f9d95673cf8f6d80a86d0d06599852e1a9a20a36"
        },
        "usr/share/doc/fabrico11y/licenses/thiserror-1.0.69/LICENSE-APACHE": {
          "bytes": 9723,
          "sha256": "62c7a1e35f56406896d7aa7ca52d0cc0d272ac022b5d2796e7d6905db8a3636a"
        },
        "usr/share/doc/fabrico11y/licenses/thiserror-1.0.69/LICENSE-MIT": {
          "bytes": 1023,
          "sha256": "23f18e03dc49df91622fe2a76176497404e46ced8a715d9d2b67a7446571cca3"
        },
        "usr/share/doc/fabrico11y/licenses/thiserror-2.0.21/LICENSE-APACHE": {
          "bytes": 9723,
          "sha256": "62c7a1e35f56406896d7aa7ca52d0cc0d272ac022b5d2796e7d6905db8a3636a"
        },
        "usr/share/doc/fabrico11y/licenses/thiserror-2.0.21/LICENSE-MIT": {
          "bytes": 1023,
          "sha256": "23f18e03dc49df91622fe2a76176497404e46ced8a715d9d2b67a7446571cca3"
        },
        "usr/share/doc/fabrico11y/licenses/thiserror-impl-1.0.69/LICENSE-APACHE": {
          "bytes": 9723,
          "sha256": "62c7a1e35f56406896d7aa7ca52d0cc0d272ac022b5d2796e7d6905db8a3636a"
        },
        "usr/share/doc/fabrico11y/licenses/thiserror-impl-1.0.69/LICENSE-MIT": {
          "bytes": 1023,
          "sha256": "23f18e03dc49df91622fe2a76176497404e46ced8a715d9d2b67a7446571cca3"
        },
        "usr/share/doc/fabrico11y/licenses/thiserror-impl-2.0.21/LICENSE-APACHE": {
          "bytes": 9723,
          "sha256": "62c7a1e35f56406896d7aa7ca52d0cc0d272ac022b5d2796e7d6905db8a3636a"
        },
        "usr/share/doc/fabrico11y/licenses/thiserror-impl-2.0.21/LICENSE-MIT": {
          "bytes": 1023,
          "sha256": "23f18e03dc49df91622fe2a76176497404e46ced8a715d9d2b67a7446571cca3"
        },
        "usr/share/doc/fabrico11y/licenses/throw_error-0.3.1/LICENSE": {
          "bytes": 1070,
          "sha256": "76356e713a0d1ea0bde549f4236b01c750100ab31790019843faa5aec449310f"
        },
        "usr/share/doc/fabrico11y/licenses/time-0.3.55/LICENSE-Apache": {
          "bytes": 10174,
          "sha256": "0d542e0c8804e39aa7f37eb00da5a762149dc682d7829451287e11b938e94594"
        },
        "usr/share/doc/fabrico11y/licenses/time-0.3.55/LICENSE-MIT": {
          "bytes": 1057,
          "sha256": "2537228d9a1b44a5dc595241349cae7090b326c8de165aaf89bfddef4a00d0fc"
        },
        "usr/share/doc/fabrico11y/licenses/time-core-0.1.9/LICENSE-Apache": {
          "bytes": 10174,
          "sha256": "0d542e0c8804e39aa7f37eb00da5a762149dc682d7829451287e11b938e94594"
        },
        "usr/share/doc/fabrico11y/licenses/time-core-0.1.9/LICENSE-MIT": {
          "bytes": 1057,
          "sha256": "2537228d9a1b44a5dc595241349cae7090b326c8de165aaf89bfddef4a00d0fc"
        },
        "usr/share/doc/fabrico11y/licenses/time-macros-0.2.32/LICENSE-Apache": {
          "bytes": 10174,
          "sha256": "0d542e0c8804e39aa7f37eb00da5a762149dc682d7829451287e11b938e94594"
        },
        "usr/share/doc/fabrico11y/licenses/time-macros-0.2.32/LICENSE-MIT": {
          "bytes": 1057,
          "sha256": "2537228d9a1b44a5dc595241349cae7090b326c8de165aaf89bfddef4a00d0fc"
        },
        "usr/share/doc/fabrico11y/licenses/tiny-keccak-2.0.2/LICENSE": {
          "bytes": 7048,
          "sha256": "a2010f343487d3f7618affe54f789f5487602331c0a8d03f49e9a7c547cf0499"
        },
        "usr/share/doc/fabrico11y/licenses/tinystr-0.8.4/LICENSE": {
          "bytes": 2195,
          "sha256": "f367c1b8e1aa262435251e442901da4607b4650e0e63a026f5044473ecfb90f2"
        },
        "usr/share/doc/fabrico11y/licenses/tokio-1.53.1/LICENSE": {
          "bytes": 1070,
          "sha256": "253cd04c6714889df2d32f3f64d669179a1c95c76ac43c40882c52eb06bc3552"
        },
        "usr/share/doc/fabrico11y/licenses/tokio-macros-2.7.2/LICENSE": {
          "bytes": 1102,
          "sha256": "0b83dc40cba89b9922bb84b0a9c7d2768ce37c1d7e138b7424fd4549915778c9"
        },
        "usr/share/doc/fabrico11y/licenses/tokio-rustls-0.26.5/LICENSE-APACHE": {
          "bytes": 10832,
          "sha256": "cc117d90b498b32b11a886f279b359da16a73c3b01efbb2f5cc004b20262334e"
        },
        "usr/share/doc/fabrico11y/licenses/tokio-rustls-0.26.5/LICENSE-MIT": {
          "bytes": 1056,
          "sha256": "e20fa2b8e0a2565f24a792b94b4bf4b6c2b9d36f781d8a9516e218a036e6677a"
        },
        "usr/share/doc/fabrico11y/licenses/tokio-util-0.7.19/LICENSE": {
          "bytes": 1070,
          "sha256": "253cd04c6714889df2d32f3f64d669179a1c95c76ac43c40882c52eb06bc3552"
        },
        "usr/share/doc/fabrico11y/licenses/toml-1.1.8+spec-1.1.0/LICENSE-APACHE": {
          "bytes": 11349,
          "sha256": "249fdb6694467dd615b259f7ddde07be3f8ae5a72cecebb0e24f6629af4215fe"
        },
        "usr/share/doc/fabrico11y/licenses/toml-1.1.8+spec-1.1.0/LICENSE-MIT": {
          "bytes": 1062,
          "sha256": "6efb0476a1cc085077ed49357026d8c173bf33017278ef440f222fb9cbcb66e6"
        },
        "usr/share/doc/fabrico11y/licenses/toml_datetime-1.1.2+spec-1.1.0/LICENSE-APACHE": {
          "bytes": 11349,
          "sha256": "249fdb6694467dd615b259f7ddde07be3f8ae5a72cecebb0e24f6629af4215fe"
        },
        "usr/share/doc/fabrico11y/licenses/toml_datetime-1.1.2+spec-1.1.0/LICENSE-MIT": {
          "bytes": 1062,
          "sha256": "6efb0476a1cc085077ed49357026d8c173bf33017278ef440f222fb9cbcb66e6"
        },
        "usr/share/doc/fabrico11y/licenses/toml_parser-1.1.5+spec-1.1.0/LICENSE-APACHE": {
          "bytes": 11349,
          "sha256": "249fdb6694467dd615b259f7ddde07be3f8ae5a72cecebb0e24f6629af4215fe"
        },
        "usr/share/doc/fabrico11y/licenses/toml_parser-1.1.5+spec-1.1.0/LICENSE-MIT": {
          "bytes": 1062,
          "sha256": "6efb0476a1cc085077ed49357026d8c173bf33017278ef440f222fb9cbcb66e6"
        },
        "usr/share/doc/fabrico11y/licenses/toml_writer-1.1.3+spec-1.1.0/LICENSE-APACHE": {
          "bytes": 11349,
          "sha256": "249fdb6694467dd615b259f7ddde07be3f8ae5a72cecebb0e24f6629af4215fe"
        },
        "usr/share/doc/fabrico11y/licenses/toml_writer-1.1.3+spec-1.1.0/LICENSE-MIT": {
          "bytes": 1062,
          "sha256": "6efb0476a1cc085077ed49357026d8c173bf33017278ef440f222fb9cbcb66e6"
        },
        "usr/share/doc/fabrico11y/licenses/tower-0.5.3/LICENSE": {
          "bytes": 1062,
          "sha256": "4249c8e6c5ebb85f97c77e6457c6fafc1066406eb8f1ef61e796fbdc5ff18482"
        },
        "usr/share/doc/fabrico11y/licenses/tower-layer-0.3.3/LICENSE": {
          "bytes": 1062,
          "sha256": "4249c8e6c5ebb85f97c77e6457c6fafc1066406eb8f1ef61e796fbdc5ff18482"
        },
        "usr/share/doc/fabrico11y/licenses/tower-service-0.3.3/LICENSE": {
          "bytes": 1062,
          "sha256": "4249c8e6c5ebb85f97c77e6457c6fafc1066406eb8f1ef61e796fbdc5ff18482"
        },
        "usr/share/doc/fabrico11y/licenses/tracing-0.1.44/LICENSE": {
          "bytes": 1062,
          "sha256": "898b1ae9821e98daf8964c8d6c7f61641f5f5aa78ad500020771c0939ee0dea1"
        },
        "usr/share/doc/fabrico11y/licenses/tracing-attributes-0.1.31/LICENSE": {
          "bytes": 1062,
          "sha256": "898b1ae9821e98daf8964c8d6c7f61641f5f5aa78ad500020771c0939ee0dea1"
        },
        "usr/share/doc/fabrico11y/licenses/tracing-core-0.1.36/LICENSE": {
          "bytes": 1062,
          "sha256": "898b1ae9821e98daf8964c8d6c7f61641f5f5aa78ad500020771c0939ee0dea1"
        },
        "usr/share/doc/fabrico11y/licenses/try-lock-0.2.5/LICENSE": {
          "bytes": 1096,
          "sha256": "c816a0749cdc6bf062a5111c159723de51b2bfac66a1dac2655abd9e6b1583eb"
        },
        "usr/share/doc/fabrico11y/licenses/turmoil-0.7.2/LICENSE": {
          "bytes": 1054,
          "sha256": "5325f6388485bd156c962137ab5d96b03b574214012f16c4d73efd3ecc109c15"
        },
        "usr/share/doc/fabrico11y/licenses/twox-hash-2.1.4/LICENSE.txt": {
          "bytes": 1080,
          "sha256": "f59bcb1c02654665f78a5f290bae76b6358137675f6459f51e6d474a4623d8ea"
        },
        "usr/share/doc/fabrico11y/licenses/typed-builder-0.23.2/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/typed-builder-0.23.2/LICENSE-MIT": {
          "bytes": 1023,
          "sha256": "23f18e03dc49df91622fe2a76176497404e46ced8a715d9d2b67a7446571cca3"
        },
        "usr/share/doc/fabrico11y/licenses/typed-builder-macro-0.23.2/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/typed-builder-macro-0.23.2/LICENSE-MIT": {
          "bytes": 1023,
          "sha256": "23f18e03dc49df91622fe2a76176497404e46ced8a715d9d2b67a7446571cca3"
        },
        "usr/share/doc/fabrico11y/licenses/typenum-1.20.1/LICENSE": {
          "bytes": 17,
          "sha256": "db11fec9946737df39ca3898d9cd8c10ec6f6c3a884a6802b0ad0b81b4e8f23a"
        },
        "usr/share/doc/fabrico11y/licenses/typenum-1.20.1/LICENSE-APACHE": {
          "bytes": 10835,
          "sha256": "516b24e051bf5630880ebbd55c40a25ce9552ebaf8970a53e8976eb70e522406"
        },
        "usr/share/doc/fabrico11y/licenses/typenum-1.20.1/LICENSE-MIT": {
          "bytes": 1083,
          "sha256": "a825bd853ab71619a4923d7b4311221427848070ff44d990da39b0b274c1683f"
        },
        "usr/share/doc/fabrico11y/licenses/unarray-0.1.4/LICENSE-APACHE": {
          "bytes": 11357,
          "sha256": "c71d239df91726fc519c6eb72d318ec65820627232b2f796219e87dcf35d0ab4"
        },
        "usr/share/doc/fabrico11y/licenses/unarray-0.1.4/LICENSE-MIT": {
          "bytes": 1069,
          "sha256": "002c2696d92b5c8cf956c11072baa58eaf9f6ade995c031ea635c6a1ee342ad1"
        },
        "usr/share/doc/fabrico11y/licenses/unicode-ident-1.0.26/LICENSE-APACHE": {
          "bytes": 9723,
          "sha256": "62c7a1e35f56406896d7aa7ca52d0cc0d272ac022b5d2796e7d6905db8a3636a"
        },
        "usr/share/doc/fabrico11y/licenses/unicode-ident-1.0.26/LICENSE-MIT": {
          "bytes": 1023,
          "sha256": "23f18e03dc49df91622fe2a76176497404e46ced8a715d9d2b67a7446571cca3"
        },
        "usr/share/doc/fabrico11y/licenses/unicode-ident-1.0.26/LICENSE-UNICODE": {
          "bytes": 1995,
          "sha256": "f7db81051789b729fea528a63ec4c938fdcb93d9d61d97dc8cc2e9df6d47f2a1"
        },
        "usr/share/doc/fabrico11y/licenses/unicode-segmentation-1.13.3/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/unicode-segmentation-1.13.3/LICENSE-MIT": {
          "bytes": 1071,
          "sha256": "7b63ecd5f1902af1b63729947373683c32745c16a10e8e6292e2e2dcd7e90ae0"
        },
        "usr/share/doc/fabrico11y/licenses/unicode-xid-0.2.6/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/unicode-xid-0.2.6/LICENSE-MIT": {
          "bytes": 1071,
          "sha256": "7b63ecd5f1902af1b63729947373683c32745c16a10e8e6292e2e2dcd7e90ae0"
        },
        "usr/share/doc/fabrico11y/licenses/untrusted-0.9.0/LICENSE.txt": {
          "bytes": 769,
          "sha256": "7abd9b6960dcf7d4d0a48606a5b71bfe37d472db68d70637f3a58a56785f1621"
        },
        "usr/share/doc/fabrico11y/licenses/ureq-3.3.0/LICENSE-APACHE": {
          "bytes": 11357,
          "sha256": "c71d239df91726fc519c6eb72d318ec65820627232b2f796219e87dcf35d0ab4"
        },
        "usr/share/doc/fabrico11y/licenses/ureq-3.3.0/LICENSE-MIT": {
          "bytes": 1072,
          "sha256": "7e5886959f67f8c75063a9d55cd3cb08c5a8cbea9a944fa1df2d4ae038f53721"
        },
        "usr/share/doc/fabrico11y/licenses/ureq-proto-0.6.0/LICENSE-MIT.txt": {
          "bytes": 1055,
          "sha256": "5b460f37be48ac4cf2181596181cc6cae432fc2caae05944873f380730829a4b"
        },
        "usr/share/doc/fabrico11y/licenses/url-2.5.8/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/url-2.5.8/LICENSE-MIT": {
          "bytes": 1072,
          "sha256": "b38f11f6096706e6de553dabe2a7ed142d59b6fa8c97e290c67496154745cdd5"
        },
        "usr/share/doc/fabrico11y/licenses/utf8-zero-0.8.1/LICENSE-APACHE": {
          "bytes": 9723,
          "sha256": "62c7a1e35f56406896d7aa7ca52d0cc0d272ac022b5d2796e7d6905db8a3636a"
        },
        "usr/share/doc/fabrico11y/licenses/utf8-zero-0.8.1/LICENSE-MIT": {
          "bytes": 1023,
          "sha256": "23f18e03dc49df91622fe2a76176497404e46ced8a715d9d2b67a7446571cca3"
        },
        "usr/share/doc/fabrico11y/licenses/utf8_iter-1.0.4/LICENSE-APACHE": {
          "bytes": 11358,
          "sha256": "cfc7749b96f63bd31c3c42b5c471bf756814053e847c10f3eb003417bc523d30"
        },
        "usr/share/doc/fabrico11y/licenses/utf8_iter-1.0.4/LICENSE-MIT": {
          "bytes": 1053,
          "sha256": "3fa4ca83dcc9237839b1bdeb2e6d16bdfb5ec0c5ce42b24694d8bbf0dcbef72c"
        },
        "usr/share/doc/fabrico11y/licenses/uuid-1.28.0/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/uuid-1.28.0/LICENSE-MIT": {
          "bytes": 1157,
          "sha256": "436bc5a105d8e57dcd8778730f3754f7bf39c14d2f530e4cde4bd2d17a83ec3d"
        },
        "usr/share/doc/fabrico11y/licenses/vcpkg-0.2.15/LICENSE-APACHE": {
          "bytes": 11050,
          "sha256": "60c93a31f490375aadf64098b75f10715010379541021e00261045d7800611d3"
        },
        "usr/share/doc/fabrico11y/licenses/vcpkg-0.2.15/LICENSE-MIT": {
          "bytes": 1082,
          "sha256": "016d20f335060a70e79d9fcf8dfaa6201114d65d592211f4bdfb8ae9ca2bc1dc"
        },
        "usr/share/doc/fabrico11y/licenses/version_check-0.9.5/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/version_check-0.9.5/LICENSE-MIT": {
          "bytes": 1085,
          "sha256": "b7e650f3fce5c53249d1cdc608b54df156a97edd636cf9d23498d0cfe7aec63e"
        },
        "usr/share/doc/fabrico11y/licenses/wait-timeout-0.2.1/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/wait-timeout-0.2.1/LICENSE-MIT": {
          "bytes": 1057,
          "sha256": "378f5840b258e2779c39418f3f2d7b2ba96f1c7917dd6be0713f88305dbda397"
        },
        "usr/share/doc/fabrico11y/licenses/walkdir-2.5.0/COPYING": {
          "bytes": 126,
          "sha256": "01c266bced4a434da0051174d6bee16a4c82cf634e2679b6155d40d75012390f"
        },
        "usr/share/doc/fabrico11y/licenses/walkdir-2.5.0/LICENSE-MIT": {
          "bytes": 1081,
          "sha256": "0f96a83840e146e43c0ec96a22ec1f392e0680e6c1226e6f3ba87e0740af850f"
        },
        "usr/share/doc/fabrico11y/licenses/want-0.3.1/LICENSE": {
          "bytes": 1063,
          "sha256": "a65f5d0a945d267751344c95665945b90c030ea107faf5c85d518929886187da"
        },
        "usr/share/doc/fabrico11y/licenses/wasi-0.11.1+wasi-snapshot-preview1/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/wasi-0.11.1+wasi-snapshot-preview1/LICENSE-Apache-2.0_WITH_LLVM-exception": {
          "bytes": 12243,
          "sha256": "268872b9816f90fd8e85db5a28d33f8150ebb8dd016653fb39ef1f94f2686bc5"
        },
        "usr/share/doc/fabrico11y/licenses/wasi-0.11.1+wasi-snapshot-preview1/LICENSE-MIT": {
          "bytes": 1023,
          "sha256": "23f18e03dc49df91622fe2a76176497404e46ced8a715d9d2b67a7446571cca3"
        },
        "usr/share/doc/fabrico11y/licenses/wasip2-1.0.4+wasi-0.2.12/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/wasip2-1.0.4+wasi-0.2.12/LICENSE-Apache-2.0_WITH_LLVM-exception": {
          "bytes": 12243,
          "sha256": "268872b9816f90fd8e85db5a28d33f8150ebb8dd016653fb39ef1f94f2686bc5"
        },
        "usr/share/doc/fabrico11y/licenses/wasip2-1.0.4+wasi-0.2.12/LICENSE-MIT": {
          "bytes": 1023,
          "sha256": "23f18e03dc49df91622fe2a76176497404e46ced8a715d9d2b67a7446571cca3"
        },
        "usr/share/doc/fabrico11y/licenses/wasm-bindgen-0.2.129/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/wasm-bindgen-0.2.129/LICENSE-MIT": {
          "bytes": 1057,
          "sha256": "378f5840b258e2779c39418f3f2d7b2ba96f1c7917dd6be0713f88305dbda397"
        },
        "usr/share/doc/fabrico11y/licenses/wasm-bindgen-futures-0.4.79/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/wasm-bindgen-futures-0.4.79/LICENSE-MIT": {
          "bytes": 1057,
          "sha256": "378f5840b258e2779c39418f3f2d7b2ba96f1c7917dd6be0713f88305dbda397"
        },
        "usr/share/doc/fabrico11y/licenses/wasm-bindgen-macro-0.2.129/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/wasm-bindgen-macro-0.2.129/LICENSE-MIT": {
          "bytes": 1057,
          "sha256": "378f5840b258e2779c39418f3f2d7b2ba96f1c7917dd6be0713f88305dbda397"
        },
        "usr/share/doc/fabrico11y/licenses/wasm-bindgen-macro-support-0.2.129/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/wasm-bindgen-macro-support-0.2.129/LICENSE-MIT": {
          "bytes": 1057,
          "sha256": "378f5840b258e2779c39418f3f2d7b2ba96f1c7917dd6be0713f88305dbda397"
        },
        "usr/share/doc/fabrico11y/licenses/wasm-bindgen-shared-0.2.129/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/wasm-bindgen-shared-0.2.129/LICENSE-MIT": {
          "bytes": 1057,
          "sha256": "378f5840b258e2779c39418f3f2d7b2ba96f1c7917dd6be0713f88305dbda397"
        },
        "usr/share/doc/fabrico11y/licenses/wasm-streams-0.5.0/LICENSE-APACHE": {
          "bytes": 9723,
          "sha256": "62c7a1e35f56406896d7aa7ca52d0cc0d272ac022b5d2796e7d6905db8a3636a"
        },
        "usr/share/doc/fabrico11y/licenses/wasm-streams-0.5.0/LICENSE-MIT": {
          "bytes": 1023,
          "sha256": "23f18e03dc49df91622fe2a76176497404e46ced8a715d9d2b67a7446571cca3"
        },
        "usr/share/doc/fabrico11y/licenses/wasm_split_helpers-0.2.3/LICENSE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/wasm_split_macros-0.2.2/LICENSE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/web-sys-0.3.106/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/web-sys-0.3.106/LICENSE-MIT": {
          "bytes": 1057,
          "sha256": "378f5840b258e2779c39418f3f2d7b2ba96f1c7917dd6be0713f88305dbda397"
        },
        "usr/share/doc/fabrico11y/licenses/webauthn-attestation-ca-0.5.5/LICENSE.md": {
          "bytes": 16727,
          "sha256": "32ee9dbf6196874fc9d406c54a888a6c4cbb9aa4a7f35b46befeaff43a78fe85"
        },
        "usr/share/doc/fabrico11y/licenses/webauthn-rs-0.5.5/LICENSE.md": {
          "bytes": 16727,
          "sha256": "32ee9dbf6196874fc9d406c54a888a6c4cbb9aa4a7f35b46befeaff43a78fe85"
        },
        "usr/share/doc/fabrico11y/licenses/webauthn-rs-core-0.5.5/LICENSE.md": {
          "bytes": 16727,
          "sha256": "32ee9dbf6196874fc9d406c54a888a6c4cbb9aa4a7f35b46befeaff43a78fe85"
        },
        "usr/share/doc/fabrico11y/licenses/webauthn-rs-proto-0.5.5/LICENSE.md": {
          "bytes": 16727,
          "sha256": "32ee9dbf6196874fc9d406c54a888a6c4cbb9aa4a7f35b46befeaff43a78fe85"
        },
        "usr/share/doc/fabrico11y/licenses/winapi-util-0.1.11/COPYING": {
          "bytes": 126,
          "sha256": "01c266bced4a434da0051174d6bee16a4c82cf634e2679b6155d40d75012390f"
        },
        "usr/share/doc/fabrico11y/licenses/winapi-util-0.1.11/LICENSE-MIT": {
          "bytes": 1081,
          "sha256": "cb3c929a05e6cbc9de9ab06a4c57eeb60ca8c724bef6c138c87d3a577e27aa14"
        },
        "usr/share/doc/fabrico11y/licenses/windows-core-0.62.2/license-apache-2.0": {
          "bytes": 11351,
          "sha256": "c16f8dcf1a368b83be78d826ea23de4079fe1b4469a0ab9ee20563f37ff3d44b"
        },
        "usr/share/doc/fabrico11y/licenses/windows-core-0.62.2/license-mit": {
          "bytes": 1141,
          "sha256": "c2cfccb812fe482101a8f04597dfc5a9991a6b2748266c47ac91b6a5aae15383"
        },
        "usr/share/doc/fabrico11y/licenses/windows-implement-0.60.2/license-apache-2.0": {
          "bytes": 11351,
          "sha256": "c16f8dcf1a368b83be78d826ea23de4079fe1b4469a0ab9ee20563f37ff3d44b"
        },
        "usr/share/doc/fabrico11y/licenses/windows-implement-0.60.2/license-mit": {
          "bytes": 1141,
          "sha256": "c2cfccb812fe482101a8f04597dfc5a9991a6b2748266c47ac91b6a5aae15383"
        },
        "usr/share/doc/fabrico11y/licenses/windows-interface-0.59.3/license-apache-2.0": {
          "bytes": 11351,
          "sha256": "c16f8dcf1a368b83be78d826ea23de4079fe1b4469a0ab9ee20563f37ff3d44b"
        },
        "usr/share/doc/fabrico11y/licenses/windows-interface-0.59.3/license-mit": {
          "bytes": 1141,
          "sha256": "c2cfccb812fe482101a8f04597dfc5a9991a6b2748266c47ac91b6a5aae15383"
        },
        "usr/share/doc/fabrico11y/licenses/windows-link-0.2.1/license-apache-2.0": {
          "bytes": 11351,
          "sha256": "c16f8dcf1a368b83be78d826ea23de4079fe1b4469a0ab9ee20563f37ff3d44b"
        },
        "usr/share/doc/fabrico11y/licenses/windows-link-0.2.1/license-mit": {
          "bytes": 1141,
          "sha256": "c2cfccb812fe482101a8f04597dfc5a9991a6b2748266c47ac91b6a5aae15383"
        },
        "usr/share/doc/fabrico11y/licenses/windows-result-0.4.1/license-apache-2.0": {
          "bytes": 11351,
          "sha256": "c16f8dcf1a368b83be78d826ea23de4079fe1b4469a0ab9ee20563f37ff3d44b"
        },
        "usr/share/doc/fabrico11y/licenses/windows-result-0.4.1/license-mit": {
          "bytes": 1141,
          "sha256": "c2cfccb812fe482101a8f04597dfc5a9991a6b2748266c47ac91b6a5aae15383"
        },
        "usr/share/doc/fabrico11y/licenses/windows-strings-0.5.1/license-apache-2.0": {
          "bytes": 11351,
          "sha256": "c16f8dcf1a368b83be78d826ea23de4079fe1b4469a0ab9ee20563f37ff3d44b"
        },
        "usr/share/doc/fabrico11y/licenses/windows-strings-0.5.1/license-mit": {
          "bytes": 1141,
          "sha256": "c2cfccb812fe482101a8f04597dfc5a9991a6b2748266c47ac91b6a5aae15383"
        },
        "usr/share/doc/fabrico11y/licenses/windows-sys-0.52.0/license-apache-2.0": {
          "bytes": 11351,
          "sha256": "c16f8dcf1a368b83be78d826ea23de4079fe1b4469a0ab9ee20563f37ff3d44b"
        },
        "usr/share/doc/fabrico11y/licenses/windows-sys-0.52.0/license-mit": {
          "bytes": 1141,
          "sha256": "c2cfccb812fe482101a8f04597dfc5a9991a6b2748266c47ac91b6a5aae15383"
        },
        "usr/share/doc/fabrico11y/licenses/windows-sys-0.61.2/license-apache-2.0": {
          "bytes": 11351,
          "sha256": "c16f8dcf1a368b83be78d826ea23de4079fe1b4469a0ab9ee20563f37ff3d44b"
        },
        "usr/share/doc/fabrico11y/licenses/windows-sys-0.61.2/license-mit": {
          "bytes": 1141,
          "sha256": "c2cfccb812fe482101a8f04597dfc5a9991a6b2748266c47ac91b6a5aae15383"
        },
        "usr/share/doc/fabrico11y/licenses/windows-targets-0.52.6/license-apache-2.0": {
          "bytes": 11351,
          "sha256": "c16f8dcf1a368b83be78d826ea23de4079fe1b4469a0ab9ee20563f37ff3d44b"
        },
        "usr/share/doc/fabrico11y/licenses/windows-targets-0.52.6/license-mit": {
          "bytes": 1141,
          "sha256": "c2cfccb812fe482101a8f04597dfc5a9991a6b2748266c47ac91b6a5aae15383"
        },
        "usr/share/doc/fabrico11y/licenses/windows_aarch64_gnullvm-0.52.6/license-apache-2.0": {
          "bytes": 11351,
          "sha256": "c16f8dcf1a368b83be78d826ea23de4079fe1b4469a0ab9ee20563f37ff3d44b"
        },
        "usr/share/doc/fabrico11y/licenses/windows_aarch64_gnullvm-0.52.6/license-mit": {
          "bytes": 1141,
          "sha256": "c2cfccb812fe482101a8f04597dfc5a9991a6b2748266c47ac91b6a5aae15383"
        },
        "usr/share/doc/fabrico11y/licenses/windows_aarch64_msvc-0.52.6/license-apache-2.0": {
          "bytes": 11351,
          "sha256": "c16f8dcf1a368b83be78d826ea23de4079fe1b4469a0ab9ee20563f37ff3d44b"
        },
        "usr/share/doc/fabrico11y/licenses/windows_aarch64_msvc-0.52.6/license-mit": {
          "bytes": 1141,
          "sha256": "c2cfccb812fe482101a8f04597dfc5a9991a6b2748266c47ac91b6a5aae15383"
        },
        "usr/share/doc/fabrico11y/licenses/windows_i686_gnu-0.52.6/license-apache-2.0": {
          "bytes": 11351,
          "sha256": "c16f8dcf1a368b83be78d826ea23de4079fe1b4469a0ab9ee20563f37ff3d44b"
        },
        "usr/share/doc/fabrico11y/licenses/windows_i686_gnu-0.52.6/license-mit": {
          "bytes": 1141,
          "sha256": "c2cfccb812fe482101a8f04597dfc5a9991a6b2748266c47ac91b6a5aae15383"
        },
        "usr/share/doc/fabrico11y/licenses/windows_i686_gnullvm-0.52.6/license-apache-2.0": {
          "bytes": 11351,
          "sha256": "c16f8dcf1a368b83be78d826ea23de4079fe1b4469a0ab9ee20563f37ff3d44b"
        },
        "usr/share/doc/fabrico11y/licenses/windows_i686_gnullvm-0.52.6/license-mit": {
          "bytes": 1141,
          "sha256": "c2cfccb812fe482101a8f04597dfc5a9991a6b2748266c47ac91b6a5aae15383"
        },
        "usr/share/doc/fabrico11y/licenses/windows_i686_msvc-0.52.6/license-apache-2.0": {
          "bytes": 11351,
          "sha256": "c16f8dcf1a368b83be78d826ea23de4079fe1b4469a0ab9ee20563f37ff3d44b"
        },
        "usr/share/doc/fabrico11y/licenses/windows_i686_msvc-0.52.6/license-mit": {
          "bytes": 1141,
          "sha256": "c2cfccb812fe482101a8f04597dfc5a9991a6b2748266c47ac91b6a5aae15383"
        },
        "usr/share/doc/fabrico11y/licenses/windows_x86_64_gnu-0.52.6/license-apache-2.0": {
          "bytes": 11351,
          "sha256": "c16f8dcf1a368b83be78d826ea23de4079fe1b4469a0ab9ee20563f37ff3d44b"
        },
        "usr/share/doc/fabrico11y/licenses/windows_x86_64_gnu-0.52.6/license-mit": {
          "bytes": 1141,
          "sha256": "c2cfccb812fe482101a8f04597dfc5a9991a6b2748266c47ac91b6a5aae15383"
        },
        "usr/share/doc/fabrico11y/licenses/windows_x86_64_gnullvm-0.52.6/license-apache-2.0": {
          "bytes": 11351,
          "sha256": "c16f8dcf1a368b83be78d826ea23de4079fe1b4469a0ab9ee20563f37ff3d44b"
        },
        "usr/share/doc/fabrico11y/licenses/windows_x86_64_gnullvm-0.52.6/license-mit": {
          "bytes": 1141,
          "sha256": "c2cfccb812fe482101a8f04597dfc5a9991a6b2748266c47ac91b6a5aae15383"
        },
        "usr/share/doc/fabrico11y/licenses/windows_x86_64_msvc-0.52.6/license-apache-2.0": {
          "bytes": 11351,
          "sha256": "c16f8dcf1a368b83be78d826ea23de4079fe1b4469a0ab9ee20563f37ff3d44b"
        },
        "usr/share/doc/fabrico11y/licenses/windows_x86_64_msvc-0.52.6/license-mit": {
          "bytes": 1141,
          "sha256": "c2cfccb812fe482101a8f04597dfc5a9991a6b2748266c47ac91b6a5aae15383"
        },
        "usr/share/doc/fabrico11y/licenses/winnow-1.0.4/LICENSE-MIT": {
          "bytes": 1023,
          "sha256": "cb5aedb296c5246d1f22e9099f925a65146f9f0d6b4eebba97fd27a6cdbbab2d"
        },
        "usr/share/doc/fabrico11y/licenses/wit-bindgen-0.57.1/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/wit-bindgen-0.57.1/LICENSE-Apache-2.0_WITH_LLVM-exception": {
          "bytes": 12243,
          "sha256": "268872b9816f90fd8e85db5a28d33f8150ebb8dd016653fb39ef1f94f2686bc5"
        },
        "usr/share/doc/fabrico11y/licenses/wit-bindgen-0.57.1/LICENSE-MIT": {
          "bytes": 1023,
          "sha256": "23f18e03dc49df91622fe2a76176497404e46ced8a715d9d2b67a7446571cca3"
        },
        "usr/share/doc/fabrico11y/licenses/writeable-0.6.4/LICENSE": {
          "bytes": 2195,
          "sha256": "f367c1b8e1aa262435251e442901da4607b4650e0e63a026f5044473ecfb90f2"
        },
        "usr/share/doc/fabrico11y/licenses/x509-parser-0.16.0/LICENSE-APACHE": {
          "bytes": 10847,
          "sha256": "a60eea817514531668d7e00765731449fe14d059d3249e0bc93b36de45f759f2"
        },
        "usr/share/doc/fabrico11y/licenses/x509-parser-0.16.0/LICENSE-MIT": {
          "bytes": 1060,
          "sha256": "a5c61b93b6ee1d104af9920cf020ff3c7efe818e31fe562c72261847a728f513"
        },
        "usr/share/doc/fabrico11y/licenses/xxhash-rust-0.8.19/LICENSE": {
          "bytes": 1338,
          "sha256": "c9bff75738922193e67fa726fa225535870d2aa1059f91452c411736284ad566"
        },
        "usr/share/doc/fabrico11y/licenses/yoke-0.8.3/LICENSE": {
          "bytes": 2195,
          "sha256": "f367c1b8e1aa262435251e442901da4607b4650e0e63a026f5044473ecfb90f2"
        },
        "usr/share/doc/fabrico11y/licenses/yoke-derive-0.8.4/LICENSE": {
          "bytes": 2195,
          "sha256": "f367c1b8e1aa262435251e442901da4607b4650e0e63a026f5044473ecfb90f2"
        },
        "usr/share/doc/fabrico11y/licenses/zerocopy-0.8.59/LICENSE-APACHE": {
          "bytes": 11350,
          "sha256": "9d185ac6703c4b0453974c0d85e9eee43e6941009296bb1f5eb0b54e2329e9f3"
        },
        "usr/share/doc/fabrico11y/licenses/zerocopy-0.8.59/LICENSE-BSD": {
          "bytes": 1275,
          "sha256": "83c1763356e822adde0a2cae748d938a73fdc263849ccff6b27776dff213bd32"
        },
        "usr/share/doc/fabrico11y/licenses/zerocopy-0.8.59/LICENSE-MIT": {
          "bytes": 1060,
          "sha256": "1a2f5c12ddc934d58956aa5dbdd3255fe55fd957633ab7d0d39e4f0daa73f7df"
        },
        "usr/share/doc/fabrico11y/licenses/zerocopy-derive-0.8.59/LICENSE-APACHE": {
          "bytes": 11350,
          "sha256": "9d185ac6703c4b0453974c0d85e9eee43e6941009296bb1f5eb0b54e2329e9f3"
        },
        "usr/share/doc/fabrico11y/licenses/zerocopy-derive-0.8.59/LICENSE-BSD": {
          "bytes": 1275,
          "sha256": "83c1763356e822adde0a2cae748d938a73fdc263849ccff6b27776dff213bd32"
        },
        "usr/share/doc/fabrico11y/licenses/zerocopy-derive-0.8.59/LICENSE-MIT": {
          "bytes": 1060,
          "sha256": "1a2f5c12ddc934d58956aa5dbdd3255fe55fd957633ab7d0d39e4f0daa73f7df"
        },
        "usr/share/doc/fabrico11y/licenses/zerofrom-0.1.8/LICENSE": {
          "bytes": 2195,
          "sha256": "f367c1b8e1aa262435251e442901da4607b4650e0e63a026f5044473ecfb90f2"
        },
        "usr/share/doc/fabrico11y/licenses/zerofrom-derive-0.1.8/LICENSE": {
          "bytes": 2195,
          "sha256": "f367c1b8e1aa262435251e442901da4607b4650e0e63a026f5044473ecfb90f2"
        },
        "usr/share/doc/fabrico11y/licenses/zeroize-1.9.0/LICENSE-APACHE": {
          "bytes": 11358,
          "sha256": "cfc7749b96f63bd31c3c42b5c471bf756814053e847c10f3eb003417bc523d30"
        },
        "usr/share/doc/fabrico11y/licenses/zeroize-1.9.0/LICENSE-MIT": {
          "bytes": 1082,
          "sha256": "8c7516d4b27b1e495be5e38b612298b63de48d05f49cdac94f70f3cd70f8864b"
        },
        "usr/share/doc/fabrico11y/licenses/zerotrie-0.2.5/LICENSE": {
          "bytes": 2195,
          "sha256": "f367c1b8e1aa262435251e442901da4607b4650e0e63a026f5044473ecfb90f2"
        },
        "usr/share/doc/fabrico11y/licenses/zerovec-0.11.8/LICENSE": {
          "bytes": 2195,
          "sha256": "f367c1b8e1aa262435251e442901da4607b4650e0e63a026f5044473ecfb90f2"
        },
        "usr/share/doc/fabrico11y/licenses/zerovec-derive-0.11.6/LICENSE": {
          "bytes": 2195,
          "sha256": "f367c1b8e1aa262435251e442901da4607b4650e0e63a026f5044473ecfb90f2"
        },
        "usr/share/doc/fabrico11y/licenses/zmij-1.0.23/LICENSE-MIT": {
          "bytes": 1023,
          "sha256": "23f18e03dc49df91622fe2a76176497404e46ced8a715d9d2b67a7446571cca3"
        },
        "usr/share/doc/fabrico11y/licenses/zstd-0.14.0/LICENSE": {
          "bytes": 1501,
          "sha256": "ce4868c8e4ebe47a7d4b3c93dbf6b802033e5ae2fa7638098173f80836daac60"
        },
        "usr/share/doc/fabrico11y/licenses/zstd-safe-8.0.0/LICENSE": {
          "bytes": 1501,
          "sha256": "ce4868c8e4ebe47a7d4b3c93dbf6b802033e5ae2fa7638098173f80836daac60"
        },
        "usr/share/doc/fabrico11y/licenses/zstd-sys-2.1.0+zstd.1.5.7/LICENSE": {
          "bytes": 1501,
          "sha256": "ce4868c8e4ebe47a7d4b3c93dbf6b802033e5ae2fa7638098173f80836daac60"
        },
        "usr/share/doc/fabrico11y/licenses/zstd-sys-2.1.0+zstd.1.5.7/LICENSE.BSD-3-Clause": {
          "bytes": 1614,
          "sha256": "bf7017a73a95ea63bf3716b13ec2bcd79c92942356e3408c6fb66332bad6d977"
        },
        "usr/share/fabrico11y/console/asset-manifest.json": {
          "bytes": 1357,
          "sha256": "e932e8107137c5fcc0a793d7fa1843a5f5c481ef102ab4626b37a49e5c14bf98"
        },
        "usr/share/fabrico11y/console/bootstrap.js": {
          "bytes": 2977,
          "sha256": "0a1fdef47eaf62e60eb4633f41d996057276a5b58ca765004c189e7754e622dc"
        },
        "usr/share/fabrico11y/console/console-headers.json": {
          "bytes": 353,
          "sha256": "5efc8513b8d0674372d3b4eefd166ad7fc1679cb1013589cdc553b8b5ca0ca1b"
        },
        "usr/share/fabrico11y/console/fabric-ui-3cbacd55691bebe0.js": {
          "bytes": 38357,
          "sha256": "3944c979727bae3eb7a68f6447b5a769ab140b054f555184d6d4a02d2859dc46"
        },
        "usr/share/fabrico11y/console/fabric-ui-3cbacd55691bebe0_bg.wasm": {
          "bytes": 4262355,
          "sha256": "fbb9cf4263f19abe77a0288b6d7dda3446a8e7e8a0336ee4e3eab8c8a8403bed"
        },
        "usr/share/fabrico11y/console/icon-192.png": {
          "bytes": 2832,
          "sha256": "3e6f173c20fbf0205f8600a4a8f88d838287dc22707a85382672721f90fc5059"
        },
        "usr/share/fabrico11y/console/icon-512.png": {
          "bytes": 211223,
          "sha256": "faceeecb3623e14dcc0f2d67d255315b4525563290726e77b1bc08ec5c971487"
        },
        "usr/share/fabrico11y/console/icon.svg": {
          "bytes": 555,
          "sha256": "755d6fb11d4b47df84b6c9e99b5e3cb9c3f51813e89bb9b749143d15e4fef31f"
        },
        "usr/share/fabrico11y/console/index.html": {
          "bytes": 1552,
          "sha256": "cb090e14a0aa798e67889c05fd1d44436eeecabc0138e6d7c72126972825adeb"
        },
        "usr/share/fabrico11y/console/manifest.webmanifest": {
          "bytes": 493,
          "sha256": "916b510de6b87a351cdc6f13961028c9079e9f140366def969fa820bd7ecd34d"
        },
        "usr/share/fabrico11y/console/service-worker.js": {
          "bytes": 1761,
          "sha256": "134d679fa90aead4ca3fb29cea69b423c0067ee8ce687d4d217c989c363777d3"
        },
        "usr/share/fabrico11y/console/style-26a297f072a45410.css": {
          "bytes": 20305,
          "sha256": "3b906a97f5866191aa73a1ee5d71fae207bf0a80bca5cc21e94bf80ce2fb2a16"
        }
      },
      "script_identity": {
        "PREIN": {
          "bytes": 1066,
          "sha256": "53b743633c6ad6206df1ad8eee11f03d505c6d483b397df98cae1a995684f71c"
        },
        "POSTIN": {
          "bytes": 571,
          "sha256": "92d69380c7cf382e7b8c1bc4d14143a9491c94eb1b94fdc6a311a0e9ba24eb52"
        },
        "PREUN": {
          "bytes": 176,
          "sha256": "d50ee26373f9e44cce3d2241d55c3944a093cf8e3b1093e9b7243309bffed6bd"
        },
        "POSTUN": {
          "bytes": 177,
          "sha256": "ebe299c8d8e9fe1ca4e1fc78b71562ec0058427a77f6dad625a26d6bc15378f7"
        },
        "PREINPROG": {
          "bytes": 63,
          "sha256": "4047e8725ace6382ff6247abfa5d856130dd970f97ea86de45ecdaff2d345375"
        },
        "POSTINPROG": {
          "bytes": 64,
          "sha256": "8839b811554e0f6a791640f6378545ce564d29100d0d02387da8d9330332c5ff"
        },
        "PREUNPROG": {
          "bytes": 63,
          "sha256": "a183f47378e2ccc52e6aa62bd42c56ad427c8fc8f14bd22f7bd4a5fd251851b4"
        },
        "POSTUNPROG": {
          "bytes": 64,
          "sha256": "fd5dcc6113f9f3b4dab9553358ce7c6e9ee29dd3a10b9e872161c55eb4a7f4a6"
        }
      },
      "native_metadata_identity": {
        "NAME": {
          "bytes": 61,
          "sha256": "fb6ee6983286792c56f859fafc6a27730ed63ee81c26306f1f7bb7a2c38a34b9"
        },
        "VERSION": {
          "bytes": 59,
          "sha256": "e760e2e2352f3f5076cbb549f143817094e1d1c452a2995f798d2c2bed59fd77"
        },
        "SUMMARY": {
          "bytes": 110,
          "sha256": "5b292027a71a38c50064b94c4fa2e117584a7768b017d17d4ad73da8b055e591"
        },
        "DESCRIPTION": {
          "bytes": 140,
          "sha256": "d6cf5a36f2ef903294a2da3cc763f75c1e5235deda325e289eeaa5c28be4f07f"
        },
        "LICENSE": {
          "bytes": 64,
          "sha256": "974c89ecaf51de56dc88f6c42e6bb0382714e694e6eddb715ef98faeb065e3b4"
        },
        "OS": {
          "bytes": 54,
          "sha256": "e19d055f29628785aa18d5ee398d17cc8741095a33aad1bb1feffa398c332117"
        },
        "ARCH": {
          "bytes": 57,
          "sha256": "14d84145c49fafea3b1e0802b4c5cd2c83e5b6c78d364f8ef38b2376b9a14691"
        },
        "FILEMODES": {
          "bytes": 25439,
          "sha256": "04144631a6855ec2ca66691b23947237362e434ffea528a209b3d1278fefb435"
        },
        "FILEMTIMES": {
          "bytes": 30325,
          "sha256": "07ff23d4c673e6c7e47517a815f9bea619ef6b768497123dd25fad7587686768"
        },
        "FILELINKTOS": {
          "bytes": 10786,
          "sha256": "677e7572e3fd5e4d5e12d67817c0302359b8cef4d0608cdae67097af139f880e"
        },
        "FILEFLAGS": {
          "bytes": 21531,
          "sha256": "4c3120a35dae509e2d558c69a62535e0f5903607ec354444fe952ef2444a1277"
        },
        "FILEUSERNAME": {
          "bytes": 22511,
          "sha256": "3ab46f8693ab780b2e45d32e94d706e52326fcffecc1f7abd1547bf52d8264cf"
        },
        "FILEGROUPNAME": {
          "bytes": 22512,
          "sha256": "11d3c25ececee77d27bd37473720cebf676da3f6f67de9d59aec5ebd9c5f7840"
        },
        "FILEVERIFYFLAGS": {
          "bytes": 30330,
          "sha256": "1946af24e385e95dc3a5f2b6ffdae7b8060c66b361b81dda664c8865330659ef"
        },
        "PROVIDENAME": {
          "bytes": 105,
          "sha256": "eede9b7528873d4e26927ce7ffe3bad766f313169c2db0e07c3d744b238eda15"
        },
        "REQUIREFLAGS": {
          "bytes": 1311,
          "sha256": "3bec919e5176714d94307dc60ef2da9933a01c1f00cd1cc35ee355112d30e529"
        },
        "REQUIRENAME": {
          "bytes": 2105,
          "sha256": "974d31afe8641b01a3155c2575dacbf4f27a45851968278750a5a43ae2e8a034"
        },
        "REQUIREVERSION": {
          "bytes": 651,
          "sha256": "56641fd5f2887624d7ed4c446813e9a1016f27fa4b3d80564174f51cd1f7284a"
        },
        "PROVIDEFLAGS": {
          "bytes": 84,
          "sha256": "1dc32a2d870f7b4b36c128f75707aa104dd2fa69f82b73adfcd71ed5ee7ea71e"
        },
        "PROVIDEVERSION": {
          "bytes": 110,
          "sha256": "bd4c74895c7ee35e3dbecc4284433b43e752cb969bd922615976d9ccba674a5a"
        },
        "DIRINDEXES": {
          "bytes": 22592,
          "sha256": "aa647a6ffd301ff954d696af157ddac4e28bdf8ed8f63b582354b6db3a9cddea"
        },
        "BASENAMES": {
          "bytes": 32636,
          "sha256": "7f135ca804d8fd008ac1300960e466fd88d7b84caecc7090fbc42cca58644ee9"
        },
        "DIRNAMES": {
          "bytes": 25498,
          "sha256": "34eb52ccec2776f743fe22f7d102ed9c34c50a7438d66f3d511ed4972bdb6c46"
        }
      }
    }
  },
  "native_comparisons": [
    {
      "command": [
        "dpkg",
        "--compare-versions",
        "0.1.0~alpha.0",
        "lt",
        "0.1.0~alpha.1"
      ],
      "exit": 0,
      "stdout": ""
    },
    {
      "command": [
        "rpm",
        "--eval",
        "%{lua: print(rpm.vercmp('0:0.1.0-0.alpha.0','0:0.1.0-0.alpha.1'))}"
      ],
      "exit": 0,
      "stdout": "-1\n"
    }
  ],
  "debian_tar_headers_before": {
    "control.tar.xz": [
      {
        "name": ".",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./control",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 458,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./postinst",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 383,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./postrm",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 296,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./preinst",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 944,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./prerm",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 145,
        "linkname": "",
        "type": "0"
      }
    ],
    "data.tar.xz": [
      {
        "name": ".",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/bin",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/bin/fabric-node",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 4247384,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/bin/fabric-server",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 21084896,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/bin/fabricctl",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 3867016,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/lib",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/lib/systemd",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/lib/systemd/system",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/lib/systemd/system/fabrico11y-node.service",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1199,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/lib/systemd/system/fabrico11y-server.service",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1453,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/lib/systemd/system/system-fabrico11y.slice",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 317,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/lib/sysusers.d",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/lib/sysusers.d/fabrico11y.conf",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 262,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/LICENSE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 11358,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/NOTICE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 99,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/THIRD-PARTY-NOTICES.json",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 128216,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/examples",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/examples/access.conf.example",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 502,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/examples/node.conf.example",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1480,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/examples/server.conf.example",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1475,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/ahash-0.8.12",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/ahash-0.8.12/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10847,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/ahash-0.8.12/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1057,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/aho-corasick-1.1.5",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/aho-corasick-1.1.5/COPYING",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 126,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/aho-corasick-1.1.5/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1081,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/android_system_properties-0.1.6",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/android_system_properties-0.1.6/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 554,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/android_system_properties-0.1.6/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1080,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/any_spawner-0.3.0",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/any_spawner-0.3.0/LICENSE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1070,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/anyhow-1.0.104",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/anyhow-1.0.104/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 9723,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/anyhow-1.0.104/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1023,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/arc-swap-1.9.2",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/arc-swap-1.9.2/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10847,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/arc-swap-1.9.2/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1063,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/arrow-array-60.0.0",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/arrow-array-60.0.0/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1077,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/arrow-array-60.0.0/LICENSE.txt",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 11358,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/arrow-array-60.0.0/NOTICE.txt",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 470,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/arrow-buffer-60.0.0",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/arrow-buffer-60.0.0/LICENSE.txt",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 11358,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/arrow-buffer-60.0.0/NOTICE.txt",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 470,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/arrow-cmp-60.0.0",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/arrow-cmp-60.0.0/LICENSE.txt",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 11358,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/arrow-cmp-60.0.0/NOTICE.txt",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 470,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/arrow-data-60.0.0",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/arrow-data-60.0.0/LICENSE.txt",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 11358,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/arrow-data-60.0.0/NOTICE.txt",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 470,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/arrow-ipc-60.0.0",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/arrow-ipc-60.0.0/LICENSE.txt",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 11358,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/arrow-ipc-60.0.0/NOTICE.txt",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 470,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/arrow-schema-60.0.0",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/arrow-schema-60.0.0/LICENSE.txt",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 11358,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/arrow-schema-60.0.0/NOTICE.txt",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 470,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/arrow-select-60.0.0",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/arrow-select-60.0.0/LICENSE.txt",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 11358,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/arrow-select-60.0.0/NOTICE.txt",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 470,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/asn1-rs-0.6.2",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/asn1-rs-0.6.2/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10847,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/asn1-rs-0.6.2/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1060,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/asn1-rs-derive-0.5.1",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/asn1-rs-derive-0.5.1/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10847,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/asn1-rs-derive-0.5.1/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1060,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/asn1-rs-impl-0.2.0",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/asn1-rs-impl-0.2.0/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10847,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/asn1-rs-impl-0.2.0/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1060,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/async-lock-3.4.2",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/async-lock-3.4.2/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10847,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/async-lock-3.4.2/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1023,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/async-once-cell-0.5.4",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/async-once-cell-0.5.4/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 11346,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/async-once-cell-0.5.4/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1059,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/async-trait-0.1.92",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/async-trait-0.1.92/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 9723,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/async-trait-0.1.92/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1023,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/atomic-waker-1.1.2",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/atomic-waker-1.1.2/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10847,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/atomic-waker-1.1.2/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1023,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/atomic-waker-1.1.2/LICENSE-THIRD-PARTY",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1849,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/attribute-derive-0.11.0",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/attribute-derive-0.11.0/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 11357,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/attribute-derive-0.11.0/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1075,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/attribute-derive-macro-0.11.0",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/attribute-derive-macro-0.11.0/LICENSE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1075,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/autocfg-1.5.1",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/autocfg-1.5.1/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10847,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/autocfg-1.5.1/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1054,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/axum-0.8.9",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/axum-0.8.9/LICENSE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1061,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/axum-core-0.5.6",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/axum-core-0.5.6/LICENSE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1080,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/axum-server-0.8.0",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/axum-server-0.8.0/LICENSE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1064,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/base16-0.2.1",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/base16-0.2.1/LICENSE-CC0",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 7048,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/base64-0.21.7",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/base64-0.21.7/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10847,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/base64-0.21.7/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1076,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/base64-0.22.1",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/base64-0.22.1/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10847,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/base64-0.22.1/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1076,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/base64-0.23.1",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/base64-0.23.1/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10847,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/base64-0.23.1/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1093,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/base64urlsafedata-0.5.5",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/base64urlsafedata-0.5.5/LICENSE.md",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 16727,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/bit-set-0.8.0",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/bit-set-0.8.0/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10850,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/bit-set-0.8.0/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1071,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/bit-vec-0.8.0",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/bit-vec-0.8.0/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10850,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/bit-vec-0.8.0/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1071,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/bitflags-2.13.2",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/bitflags-2.13.2/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10847,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/bitflags-2.13.2/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1071,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/block-buffer-0.10.4",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/block-buffer-0.10.4/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10849,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/block-buffer-0.10.4/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1082,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/bumpalo-3.20.3",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/bumpalo-3.20.3/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10847,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/bumpalo-3.20.3/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1059,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/bytes-1.11.1",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/bytes-1.11.1/LICENSE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1055,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/camino-1.2.6",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/camino-1.2.6/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10847,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/camino-1.2.6/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1023,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/cc-1.5.1",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/cc-1.5.1/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10847,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/cc-1.5.1/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1057,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/cfg-if-1.0.5",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/cfg-if-1.0.5/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10847,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/cfg-if-1.0.5/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1057,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/chrono-0.4.45",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/chrono-0.4.45/LICENSE.txt",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 12307,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/codee-0.3.5",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/codee-0.3.5/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10173,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/codee-0.3.5/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1067,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/collection_literals-1.0.3",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/collection_literals-1.0.3/LICENSE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1075,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/config-0.15.27",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/config-0.15.27/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 11349,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/config-0.15.27/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1062,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/const-random-0.1.18",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/const-random-0.1.18/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10847,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/const-random-0.1.18/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1060,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/const-random-macro-0.1.16",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/const-random-macro-0.1.16/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10847,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/const-random-macro-0.1.16/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1060,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/const-str-1.1.0",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/const-str-1.1.0/LICENSE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1068,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/const_format-0.2.36",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/const_format-0.2.36/LICENSE-ZLIB.md",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 855,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/const_format_proc_macros-0.2.34",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/const_format_proc_macros-0.2.34/LICENSE-ZLIB.md",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 855,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/const_str_slice_concat-0.1.0",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/const_str_slice_concat-0.1.0/LICENSE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1070,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/convert_case-0.11.0",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/convert_case-0.11.0/LICENSE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1062,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/convert_case-0.6.0",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/convert_case-0.6.0/LICENSE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1069,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/convert_case_extras-0.2.0",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/convert_case_extras-0.2.0/STANDARD-TERMS-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1023,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/core-foundation-sys-0.8.7",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/core-foundation-sys-0.8.7/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10847,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/core-foundation-sys-0.8.7/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1067,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/cpufeatures-0.2.17",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/cpufeatures-0.2.17/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10849,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/cpufeatures-0.2.17/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1082,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/crc32fast-1.5.2",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/crc32fast-1.5.2/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 11358,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/crc32fast-1.5.2/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1097,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/crunchy-0.2.4",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/crunchy-0.2.4/LICENSE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1082,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/crypto-common-0.1.7",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/crypto-common-0.1.7/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10849,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/crypto-common-0.1.7/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1065,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/data-encoding-2.11.1",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/data-encoding-2.11.1/LICENSE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1121,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/der-parser-9.0.0",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/der-parser-9.0.0/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10847,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/der-parser-9.0.0/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1060,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/deranged-0.5.8",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/deranged-0.5.8/LICENSE-Apache",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 11349,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/deranged-0.5.8/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1062,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/derive-where-1.7.0",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/derive-where-1.7.0/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 11358,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/derive-where-1.7.0/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1075,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/digest-0.10.7",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/digest-0.10.7/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10849,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/digest-0.10.7/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1057,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/displaydoc-0.2.7",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/displaydoc-0.2.7/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10847,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/displaydoc-0.2.7/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1023,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/drain_filter_polyfill-0.1.3",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/drain_filter_polyfill-0.1.3/STANDARD-TERMS-Apache-2.0",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 11358,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/either-1.18.0",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/either-1.18.0/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10847,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/either-1.18.0/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1043,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/either_of-0.1.9",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/either_of-0.1.9/LICENSE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1070,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/equivalent-1.0.2",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/equivalent-1.0.2/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10847,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/equivalent-1.0.2/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1049,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/erased-0.1.2",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/erased-0.1.2/STANDARD-TERMS-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1023,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/errno-0.3.14",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/errno-0.3.14/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10847,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/errno-0.3.14/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1054,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/event-listener-5.4.2",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/event-listener-5.4.2/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10847,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/event-listener-5.4.2/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1023,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/event-listener-strategy-0.5.4",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/event-listener-strategy-0.5.4/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10847,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/event-listener-strategy-0.5.4/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1023,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/fastrand-2.5.0",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/fastrand-2.5.0/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10847,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/fastrand-2.5.0/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1023,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/find-msvc-tools-0.1.14",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/find-msvc-tools-0.1.14/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10847,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/find-msvc-tools-0.1.14/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1057,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/flatbuffers-25.12.19",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/flatbuffers-25.12.19/LICENSE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 11358,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/fnv-1.0.7",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/fnv-1.0.7/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10847,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/fnv-1.0.7/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1056,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/foreign-types-0.3.2",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/foreign-types-0.3.2/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 11358,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/foreign-types-0.3.2/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1072,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/foreign-types-shared-0.1.1",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/foreign-types-shared-0.1.1/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 11358,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/foreign-types-shared-0.1.1/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1072,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/form_urlencoded-1.2.2",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/form_urlencoded-1.2.2/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10847,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/form_urlencoded-1.2.2/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1072,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/fs-err-3.1.3",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/fs-err-3.1.3/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 11048,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/fs-err-3.1.3/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1046,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/futures-0.3.34",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/futures-0.3.34/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10874,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/futures-0.3.34/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1094,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/futures-channel-0.3.34",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/futures-channel-0.3.34/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10874,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/futures-channel-0.3.34/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1094,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/futures-core-0.3.34",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/futures-core-0.3.34/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10874,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/futures-core-0.3.34/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1094,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/futures-executor-0.3.34",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/futures-executor-0.3.34/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10874,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/futures-executor-0.3.34/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1094,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/futures-io-0.3.34",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/futures-io-0.3.34/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10874,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/futures-io-0.3.34/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1094,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/futures-macro-0.3.34",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/futures-macro-0.3.34/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10874,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/futures-macro-0.3.34/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1094,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/futures-sink-0.3.34",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/futures-sink-0.3.34/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10874,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/futures-sink-0.3.34/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1094,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/futures-task-0.3.34",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/futures-task-0.3.34/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10874,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/futures-task-0.3.34/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1094,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/futures-util-0.3.34",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/futures-util-0.3.34/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10874,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/futures-util-0.3.34/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1094,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/generic-array-0.14.7",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/generic-array-0.14.7/LICENSE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1107,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/getrandom-0.2.17",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/getrandom-0.2.17/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10849,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/getrandom-0.2.17/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1130,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/getrandom-0.3.4",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/getrandom-0.3.4/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10849,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/getrandom-0.3.4/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1130,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/getrandom-0.4.3",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/getrandom-0.4.3/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10849,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/getrandom-0.4.3/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1130,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/gloo-net-0.6.0",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/gloo-net-0.6.0/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10847,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/gloo-net-0.6.0/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1078,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/gloo-utils-0.2.0",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/gloo-utils-0.2.0/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10847,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/gloo-utils-0.2.0/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1078,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/guardian-1.3.0",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/guardian-1.3.0/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10847,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/guardian-1.3.0/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1079,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/h2-0.4.19",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/h2-0.4.19/LICENSE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1054,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/half-2.7.1",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/half-2.7.1/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10173,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/half-2.7.1/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1036,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/hashbrown-0.17.1",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/hashbrown-0.17.1/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10847,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/hashbrown-0.17.1/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1060,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/hex-0.4.3",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/hex-0.4.3/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 11358,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/hex-0.4.3/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1125,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/html-escape-0.2.15",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/html-escape-0.2.15/LICENSE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1078,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/http-1.5.0",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/http-1.5.0/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10835,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/http-1.5.0/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1059,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/http-body-1.1.0",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/http-body-1.1.0/LICENSE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1083,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/http-body-util-0.1.5",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/http-body-util-0.1.5/LICENSE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1083,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/httparse-1.10.1",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/httparse-1.10.1/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10847,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/httparse-1.10.1/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1063,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/httpdate-1.0.3",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/httpdate-1.0.3/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10255,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/httpdate-1.0.3/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1051,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/hydration_context-0.3.2",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/hydration_context-0.3.2/LICENSE.leptos-repository",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1070,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/hyper-1.11.1",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/hyper-1.11.1/LICENSE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1062,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/hyper-util-0.1.21",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/hyper-util-0.1.21/LICENSE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1062,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/iana-time-zone-0.1.65",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/iana-time-zone-0.1.65/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10832,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/iana-time-zone-0.1.65/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1059,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/iana-time-zone-haiku-0.1.2",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/iana-time-zone-haiku-0.1.2/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10832,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/iana-time-zone-haiku-0.1.2/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1059,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/icu_collections-2.3.0",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/icu_collections-2.3.0/LICENSE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 2195,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/icu_locale_core-2.3.0",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/icu_locale_core-2.3.0/LICENSE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 2195,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/icu_normalizer-2.3.0",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/icu_normalizer-2.3.0/LICENSE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 2195,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/icu_normalizer_data-2.3.0",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/icu_normalizer_data-2.3.0/LICENSE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 2195,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/icu_properties-2.3.0",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/icu_properties-2.3.0/LICENSE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 2195,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/icu_properties_data-2.3.0",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/icu_properties_data-2.3.0/LICENSE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 2195,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/icu_provider-2.3.1",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/icu_provider-2.3.1/LICENSE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 2195,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/idna-1.1.0",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/idna-1.1.0/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10847,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/idna-1.1.0/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1072,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/idna_adapter-1.2.2",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/idna_adapter-1.2.2/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10847,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/idna_adapter-1.2.2/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1062,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/indexmap-2.14.2",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/indexmap-2.14.2/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10847,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/indexmap-2.14.2/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1049,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/interpolator-0.5.0",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/interpolator-0.5.0/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 11357,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/interpolator-0.5.0/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1075,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/itertools-0.14.0",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/itertools-0.14.0/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10847,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/itertools-0.14.0/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1043,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/itoa-1.0.18",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/itoa-1.0.18/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 9723,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/itoa-1.0.18/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1023,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/jobserver-0.1.35",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/jobserver-0.1.35/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10847,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/jobserver-0.1.35/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1057,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/js-sys-0.3.106",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/js-sys-0.3.106/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10847,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/js-sys-0.3.106/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1057,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/konst-0.2.20",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/konst-0.2.20/LICENSE-ZLIB.md",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 855,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/konst_macro_rules-0.2.19",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/konst_macro_rules-0.2.19/LICENSE-ZLIB.md",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 855,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/lazy_static-1.5.1",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/lazy_static-1.5.1/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10847,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/lazy_static-1.5.1/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1023,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/leptos-0.8.22",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/leptos-0.8.22/LICENSE.leptos-repository",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1070,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/leptos_config-0.8.10",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/leptos_config-0.8.10/LICENSE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1070,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/leptos_dom-0.8.8",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/leptos_dom-0.8.8/LICENSE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1070,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/leptos_hot_reload-0.8.7",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/leptos_hot_reload-0.8.7/LICENSE.leptos-repository",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1070,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/leptos_macro-0.8.19",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/leptos_macro-0.8.19/LICENSE.leptos-repository",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1070,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/leptos_server-0.8.8",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/leptos_server-0.8.8/LICENSE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1070,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/libc-0.2.189",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/libc-0.2.189/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 9723,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/libc-0.2.189/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1066,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/libm-0.2.16",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/libm-0.2.16/LICENSE.txt",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 14088,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/linux-raw-sys-0.12.1",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/linux-raw-sys-0.12.1/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10847,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/linux-raw-sys-0.12.1/LICENSE-Apache-2.0_WITH_LLVM-exception",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 12243,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/linux-raw-sys-0.12.1/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1023,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/litemap-0.8.3",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/litemap-0.8.3/LICENSE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 2195,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/log-0.4.34",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/log-0.4.34/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10847,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/log-0.4.34/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1071,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/manyhow-0.14.0",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/manyhow-0.14.0/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 11357,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/manyhow-0.14.0/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1075,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/manyhow-macros-0.14.0",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/manyhow-macros-0.14.0/LICENSE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1075,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/matchit-0.8.4",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/matchit-0.8.4/LICENSE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1071,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/matchit-0.8.4/LICENSE.httprouter",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1522,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/memchr-2.8.3",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/memchr-2.8.3/COPYING",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 126,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/memchr-2.8.3/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1081,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/mime-0.3.17",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/mime-0.3.17/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10847,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/mime-0.3.17/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1058,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/minimal-lexical-0.2.1",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/minimal-lexical-0.2.1/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10850,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/minimal-lexical-0.2.1/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1023,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/minimal-lexical-0.2.1/LICENSE.md",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 2003,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/mio-1.2.3",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/mio-1.2.3/LICENSE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1082,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/next_tuple-0.1.0",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/next_tuple-0.1.0/LICENSE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1070,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/nom-7.1.3",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/nom-7.1.3/LICENSE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1065,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/num-bigint-0.4.8",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/num-bigint-0.4.8/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10847,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/num-bigint-0.4.8/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1071,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/num-bigint-0.5.1",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/num-bigint-0.5.1/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10847,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/num-bigint-0.5.1/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1071,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/num-complex-0.4.6",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/num-complex-0.4.6/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10847,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/num-complex-0.4.6/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1071,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/num-conv-0.2.2",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/num-conv-0.2.2/LICENSE-Apache",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10174,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/num-conv-0.2.2/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1050,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/num-integer-0.1.47",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/num-integer-0.1.47/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10847,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/num-integer-0.1.47/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1071,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/num-traits-0.2.19",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/num-traits-0.2.19/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10847,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/num-traits-0.2.19/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1071,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/oco_ref-0.2.1",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/oco_ref-0.2.1/LICENSE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1070,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/oid-registry-0.7.1",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/oid-registry-0.7.1/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10847,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/oid-registry-0.7.1/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1060,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/once_cell-1.21.4",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/once_cell-1.21.4/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10847,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/once_cell-1.21.4/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1023,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/openssl-0.10.81",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/openssl-0.10.81/LICENSE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 618,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/openssl-0.10.81/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 11358,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/openssl-macros-0.1.1",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/openssl-macros-0.1.1/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 11358,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/openssl-macros-0.1.1/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1058,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/openssl-sys-0.9.117",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/openssl-sys-0.9.117/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1057,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/opentelemetry-0.33.0",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/opentelemetry-0.33.0/LICENSE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 11357,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/opentelemetry-proto-0.33.0",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/opentelemetry-proto-0.33.0/LICENSE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 11357,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/opentelemetry_sdk-0.33.0",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/opentelemetry_sdk-0.33.0/LICENSE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 11357,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/or_poisoned-0.1.0",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/or_poisoned-0.1.0/LICENSE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1070,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/parking-2.2.1",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/parking-2.2.1/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10847,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/parking-2.2.1/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1023,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/parking-2.2.1/LICENSE-THIRD-PARTY",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 451,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/parquet-60.0.0",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/parquet-60.0.0/LICENSE.txt",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 11358,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/parquet-60.0.0/NOTICE.txt",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 470,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/pastey-0.1.1",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/pastey-0.1.1/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 9723,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/pastey-0.1.1/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1023,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/pastey-0.2.3",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/pastey-0.2.3/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 9723,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/pastey-0.2.3/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1023,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/pathdiff-0.2.3",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/pathdiff-0.2.3/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10847,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/pathdiff-0.2.3/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1023,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/percent-encoding-2.3.2",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/percent-encoding-2.3.2/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10847,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/percent-encoding-2.3.2/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1072,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/pin-project-1.1.13",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/pin-project-1.1.13/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10174,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/pin-project-1.1.13/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1023,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/pin-project-internal-1.1.13",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/pin-project-internal-1.1.13/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10174,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/pin-project-internal-1.1.13/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1023,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/pin-project-lite-0.2.17",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/pin-project-lite-0.2.17/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10174,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/pin-project-lite-0.2.17/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1023,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/pkg-config-0.3.34",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/pkg-config-0.3.34/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10847,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/pkg-config-0.3.34/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1057,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/portable-atomic-1.15.0",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/portable-atomic-1.15.0/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10174,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/portable-atomic-1.15.0/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1023,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/potential_utf-0.1.6",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/potential_utf-0.1.6/LICENSE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 2195,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/powerfmt-0.2.1",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/powerfmt-0.2.1/LICENSE-Apache",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 11349,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/powerfmt-0.2.1/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1062,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/ppv-lite86-0.2.21",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/ppv-lite86-0.2.21/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10854,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/ppv-lite86-0.2.21/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1076,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/prettyplease-0.3.0",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/prettyplease-0.3.0/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 9723,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/prettyplease-0.3.0/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1023,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/proc-macro-utils-0.10.0",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/proc-macro-utils-0.10.0/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 11357,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/proc-macro-utils-0.10.0/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1075,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/proc-macro2-1.0.107",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/proc-macro2-1.0.107/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 9723,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/proc-macro2-1.0.107/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1023,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/proc-macro2-diagnostics-0.11.0",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/proc-macro2-diagnostics-0.11.0/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 9723,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/proc-macro2-diagnostics-0.11.0/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1085,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/proptest-1.11.0",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/proptest-1.11.0/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10847,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/proptest-1.11.0/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1060,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/prost-0.14.4",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/prost-0.14.4/LICENSE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10847,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/prost-derive-0.14.4",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/prost-derive-0.14.4/LICENSE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10847,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/quick-error-1.2.3",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/quick-error-1.2.3/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 11358,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/quick-error-1.2.3/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1070,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/quote-1.0.47",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/quote-1.0.47/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 9723,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/quote-1.0.47/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1023,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/quote-use-0.9.0",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/quote-use-0.9.0/LICENSE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1057,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/quote-use-macros-0.9.0",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/quote-use-macros-0.9.0/LICENSE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1057,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/r-efi-5.3.0",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/r-efi-5.3.0/AUTHORS",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 3693,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/r-efi-6.0.0",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/r-efi-6.0.0/AUTHORS",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 3733,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/rand-0.9.5",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/rand-0.9.5/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 9724,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/rand-0.9.5/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1117,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/rand_chacha-0.9.0",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/rand_chacha-0.9.0/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 9724,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/rand_chacha-0.9.0/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1117,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/rand_core-0.9.5",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/rand_core-0.9.5/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10282,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/rand_core-0.9.5/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1117,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/rand_distr-0.5.1",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/rand_distr-0.5.1/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10282,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/rand_distr-0.5.1/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1070,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/rand_xorshift-0.4.0",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/rand_xorshift-0.4.0/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 9724,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/rand_xorshift-0.4.0/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1117,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/reactive_graph-0.2.15",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/reactive_graph-0.2.15/LICENSE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1070,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/reactive_stores-0.4.4",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/reactive_stores-0.4.4/LICENSE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1070,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/reactive_stores_macro-0.4.4",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/reactive_stores_macro-0.4.4/LICENSE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1070,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/regex-1.13.1",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/regex-1.13.1/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10847,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/regex-1.13.1/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1071,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/regex-automata-0.4.18",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/regex-automata-0.4.18/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10847,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/regex-automata-0.4.18/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1071,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/regex-syntax-0.8.11",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/regex-syntax-0.8.11/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10847,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/regex-syntax-0.8.11/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1071,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/ring-0.17.14",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/ring-0.17.14/LICENSE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 499,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/ring-0.17.14/LICENSE-BoringSSL",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 14870,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/ring-0.17.14/LICENSE-other-bits",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 731,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/rstml-0.13.1",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/rstml-0.13.1/LICENSE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1097,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/rustc-hash-2.1.3",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/rustc-hash-2.1.3/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 9722,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/rustc-hash-2.1.3/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1022,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/rustc_version-0.4.1",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/rustc_version-0.4.1/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10847,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/rustc_version-0.4.1/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1071,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/rusticata-macros-4.1.0",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/rusticata-macros-4.1.0/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10847,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/rusticata-macros-4.1.0/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1060,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/rustix-1.1.5",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/rustix-1.1.5/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10847,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/rustix-1.1.5/LICENSE-Apache-2.0_WITH_LLVM-exception",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 12243,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/rustix-1.1.5/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1023,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/rustls-0.23.45",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/rustls-0.23.45/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10847,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/rustls-0.23.45/LICENSE-ISC",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 775,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/rustls-0.23.45/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1082,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/rustls-pki-types-1.15.1",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/rustls-pki-types-1.15.1/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10835,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/rustls-pki-types-1.15.1/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1080,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/rustls-webpki-0.103.15",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/rustls-webpki-0.103.15/LICENSE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 916,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/rustversion-1.0.23",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/rustversion-1.0.23/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 9723,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/rustversion-1.0.23/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1023,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/rusty-fork-0.3.1",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/rusty-fork-0.3.1/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10847,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/rusty-fork-0.3.1/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1060,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/same-file-1.0.6",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/same-file-1.0.6/COPYING",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 126,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/same-file-1.0.6/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1081,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/scoped-tls-1.0.1",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/scoped-tls-1.0.1/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10847,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/scoped-tls-1.0.1/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1057,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/semver-1.0.28",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/semver-1.0.28/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 9723,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/semver-1.0.28/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1023,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/send_wrapper-0.6.0",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/send_wrapper-0.6.0/LICENSE-APACHE.txt",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10847,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/send_wrapper-0.6.0/LICENSE-MIT.txt",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1023,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/seq-macro-0.3.6",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/seq-macro-0.3.6/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 9723,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/seq-macro-0.3.6/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1023,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/serde-1.0.228",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/serde-1.0.228/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 9723,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/serde-1.0.228/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1023,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/serde_cbor_2-0.13.0",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/serde_cbor_2-0.13.0/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10847,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/serde_cbor_2-0.13.0/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1051,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/serde_core-1.0.228",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/serde_core-1.0.228/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 9723,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/serde_core-1.0.228/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1023,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/serde_derive-1.0.228",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/serde_derive-1.0.228/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 9723,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/serde_derive-1.0.228/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1023,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/serde_json-1.0.150",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/serde_json-1.0.150/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 9723,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/serde_json-1.0.150/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1023,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/serde_path_to_error-0.1.20",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/serde_path_to_error-0.1.20/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 9723,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/serde_path_to_error-0.1.20/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1023,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/serde_qs-0.15.0",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/serde_qs-0.15.0/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 9723,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/serde_qs-0.15.0/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1118,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/serde_spanned-1.1.2",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/serde_spanned-1.1.2/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 11349,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/serde_spanned-1.1.2/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1062,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/server_fn-0.8.13",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/server_fn-0.8.13/LICENSE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1070,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/server_fn_macro-0.8.12",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/server_fn_macro-0.8.12/LICENSE.leptos-repository",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1070,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/server_fn_macro_default-0.8.6",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/server_fn_macro_default-0.8.6/LICENSE.leptos-repository",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1070,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/sha2-0.10.9",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/sha2-0.10.9/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10849,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/sha2-0.10.9/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1138,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/shlex-2.0.1",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/shlex-2.0.1/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 566,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/shlex-2.0.1/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1092,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/signal-hook-registry-1.4.8",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/signal-hook-registry-1.4.8/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10847,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/signal-hook-registry-1.4.8/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1068,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/slab-0.4.12",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/slab-0.4.12/LICENSE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1055,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/slotmap-1.1.1",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/slotmap-1.1.1/LICENSE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 884,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/smallvec-1.16.2",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/smallvec-1.16.2/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10847,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/smallvec-1.16.2/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1072,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/socket2-0.6.5",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/socket2-0.6.5/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10847,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/socket2-0.6.5/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1057,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/source",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/source/base64urlsafedata-0.5.5.crate",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 7087,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/source/convert_case_extras-0.2.0.crate",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 5431,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/source/drain_filter_polyfill-0.1.3.crate",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 3687,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/source/erased-0.1.2.crate",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 3915,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/source/hydration_context-0.3.2.crate",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10323,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/source/leptos-0.8.22-local.tar.gz",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 92507,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/source/leptos_hot_reload-0.8.7.crate",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 18023,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/source/leptos_macro-0.8.19.crate",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 66351,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/source/manifest.json",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 4026,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/source/server_fn_macro-0.8.12.crate",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 17931,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/source/server_fn_macro_default-0.8.6.crate",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 3645,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/source/webauthn-attestation-ca-0.5.5.crate",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 6474,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/source/webauthn-rs-0.5.5.crate",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 29574,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/source/webauthn-rs-core-0.5.5.crate",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 124373,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/source/webauthn-rs-proto-0.5.5.crate",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 18465,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/stable_deref_trait-1.2.1",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/stable_deref_trait-1.2.1/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10847,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/stable_deref_trait-1.2.1/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1056,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/subtle-2.6.1",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/subtle-2.6.1/LICENSE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1582,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/syn-2.0.119",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/syn-2.0.119/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 9723,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/syn-2.0.119/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1023,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/syn-3.0.6",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/syn-3.0.6/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 9723,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/syn-3.0.6/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1023,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/sync_wrapper-1.0.2",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/sync_wrapper-1.0.2/LICENSE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10174,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/synstructure-0.13.2",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/synstructure-0.13.2/LICENSE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1052,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/synstructure-0.14.0",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/synstructure-0.14.0/LICENSE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1052,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/tachys-0.2.19",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/tachys-0.2.19/LICENSE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1070,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/tempfile-3.27.0",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/tempfile-3.27.0/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10847,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/tempfile-3.27.0/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1056,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/thiserror-1.0.69",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/thiserror-1.0.69/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 9723,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/thiserror-1.0.69/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1023,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/thiserror-2.0.21",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/thiserror-2.0.21/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 9723,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/thiserror-2.0.21/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1023,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/thiserror-impl-1.0.69",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/thiserror-impl-1.0.69/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 9723,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/thiserror-impl-1.0.69/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1023,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/thiserror-impl-2.0.21",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/thiserror-impl-2.0.21/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 9723,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/thiserror-impl-2.0.21/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1023,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/throw_error-0.3.1",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/throw_error-0.3.1/LICENSE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1070,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/time-0.3.55",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/time-0.3.55/LICENSE-Apache",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10174,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/time-0.3.55/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1057,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/time-core-0.1.9",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/time-core-0.1.9/LICENSE-Apache",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10174,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/time-core-0.1.9/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1057,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/time-macros-0.2.32",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/time-macros-0.2.32/LICENSE-Apache",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10174,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/time-macros-0.2.32/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1057,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/tiny-keccak-2.0.2",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/tiny-keccak-2.0.2/LICENSE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 7048,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/tinystr-0.8.4",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/tinystr-0.8.4/LICENSE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 2195,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/tokio-1.53.1",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/tokio-1.53.1/LICENSE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1070,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/tokio-macros-2.7.2",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/tokio-macros-2.7.2/LICENSE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1102,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/tokio-rustls-0.26.5",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/tokio-rustls-0.26.5/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10832,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/tokio-rustls-0.26.5/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1056,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/tokio-util-0.7.19",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/tokio-util-0.7.19/LICENSE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1070,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/toml-1.1.8+spec-1.1.0",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/toml-1.1.8+spec-1.1.0/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 11349,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/toml-1.1.8+spec-1.1.0/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1062,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/toml_datetime-1.1.2+spec-1.1.0",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/toml_datetime-1.1.2+spec-1.1.0/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 11349,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/toml_datetime-1.1.2+spec-1.1.0/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1062,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/toml_parser-1.1.5+spec-1.1.0",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/toml_parser-1.1.5+spec-1.1.0/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 11349,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/toml_parser-1.1.5+spec-1.1.0/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1062,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/toml_writer-1.1.3+spec-1.1.0",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/toml_writer-1.1.3+spec-1.1.0/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 11349,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/toml_writer-1.1.3+spec-1.1.0/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1062,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/tower-0.5.3",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/tower-0.5.3/LICENSE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1062,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/tower-layer-0.3.3",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/tower-layer-0.3.3/LICENSE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1062,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/tower-service-0.3.3",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/tower-service-0.3.3/LICENSE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1062,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/tracing-0.1.44",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/tracing-0.1.44/LICENSE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1062,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/tracing-attributes-0.1.31",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/tracing-attributes-0.1.31/LICENSE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1062,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/tracing-core-0.1.36",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/tracing-core-0.1.36/LICENSE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1062,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/try-lock-0.2.5",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/try-lock-0.2.5/LICENSE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1096,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/turmoil-0.7.2",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/turmoil-0.7.2/LICENSE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1054,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/twox-hash-2.1.4",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/twox-hash-2.1.4/LICENSE.txt",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1080,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/typed-builder-0.23.2",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/typed-builder-0.23.2/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10847,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/typed-builder-0.23.2/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1023,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/typed-builder-macro-0.23.2",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/typed-builder-macro-0.23.2/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10847,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/typed-builder-macro-0.23.2/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1023,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/typenum-1.20.1",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/typenum-1.20.1/LICENSE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 17,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/typenum-1.20.1/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10835,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/typenum-1.20.1/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1083,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/unarray-0.1.4",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/unarray-0.1.4/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 11357,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/unarray-0.1.4/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1069,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/unicode-ident-1.0.26",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/unicode-ident-1.0.26/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 9723,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/unicode-ident-1.0.26/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1023,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/unicode-ident-1.0.26/LICENSE-UNICODE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1995,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/unicode-segmentation-1.13.3",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/unicode-segmentation-1.13.3/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10847,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/unicode-segmentation-1.13.3/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1071,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/unicode-xid-0.2.6",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/unicode-xid-0.2.6/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10847,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/unicode-xid-0.2.6/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1071,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/untrusted-0.9.0",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/untrusted-0.9.0/LICENSE.txt",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 769,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/ureq-3.3.0",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/ureq-3.3.0/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 11357,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/ureq-3.3.0/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1072,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/ureq-proto-0.6.0",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/ureq-proto-0.6.0/LICENSE-MIT.txt",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1055,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/url-2.5.8",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/url-2.5.8/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10847,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/url-2.5.8/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1072,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/utf8-zero-0.8.1",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/utf8-zero-0.8.1/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 9723,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/utf8-zero-0.8.1/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1023,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/utf8_iter-1.0.4",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/utf8_iter-1.0.4/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 11358,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/utf8_iter-1.0.4/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1053,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/uuid-1.28.0",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/uuid-1.28.0/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10847,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/uuid-1.28.0/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1157,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/vcpkg-0.2.15",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/vcpkg-0.2.15/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 11050,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/vcpkg-0.2.15/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1082,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/version_check-0.9.5",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/version_check-0.9.5/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10847,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/version_check-0.9.5/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1085,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/wait-timeout-0.2.1",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/wait-timeout-0.2.1/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10847,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/wait-timeout-0.2.1/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1057,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/walkdir-2.5.0",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/walkdir-2.5.0/COPYING",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 126,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/walkdir-2.5.0/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1081,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/want-0.3.1",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/want-0.3.1/LICENSE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1063,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/wasi-0.11.1+wasi-snapshot-preview1",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/wasi-0.11.1+wasi-snapshot-preview1/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10847,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/wasi-0.11.1+wasi-snapshot-preview1/LICENSE-Apache-2.0_WITH_LLVM-exception",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 12243,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/wasi-0.11.1+wasi-snapshot-preview1/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1023,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/wasip2-1.0.4+wasi-0.2.12",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/wasip2-1.0.4+wasi-0.2.12/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10847,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/wasip2-1.0.4+wasi-0.2.12/LICENSE-Apache-2.0_WITH_LLVM-exception",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 12243,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/wasip2-1.0.4+wasi-0.2.12/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1023,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/wasm-bindgen-0.2.129",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/wasm-bindgen-0.2.129/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10847,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/wasm-bindgen-0.2.129/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1057,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/wasm-bindgen-futures-0.4.79",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/wasm-bindgen-futures-0.4.79/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10847,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/wasm-bindgen-futures-0.4.79/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1057,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/wasm-bindgen-macro-0.2.129",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/wasm-bindgen-macro-0.2.129/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10847,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/wasm-bindgen-macro-0.2.129/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1057,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/wasm-bindgen-macro-support-0.2.129",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/wasm-bindgen-macro-support-0.2.129/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10847,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/wasm-bindgen-macro-support-0.2.129/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1057,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/wasm-bindgen-shared-0.2.129",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/wasm-bindgen-shared-0.2.129/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10847,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/wasm-bindgen-shared-0.2.129/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1057,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/wasm-streams-0.5.0",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/wasm-streams-0.5.0/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 9723,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/wasm-streams-0.5.0/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1023,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/wasm_split_helpers-0.2.3",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/wasm_split_helpers-0.2.3/LICENSE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10847,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/wasm_split_macros-0.2.2",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/wasm_split_macros-0.2.2/LICENSE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10847,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/web-sys-0.3.106",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/web-sys-0.3.106/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10847,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/web-sys-0.3.106/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1057,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/webauthn-attestation-ca-0.5.5",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/webauthn-attestation-ca-0.5.5/LICENSE.md",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 16727,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/webauthn-rs-0.5.5",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/webauthn-rs-0.5.5/LICENSE.md",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 16727,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/webauthn-rs-core-0.5.5",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/webauthn-rs-core-0.5.5/LICENSE.md",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 16727,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/webauthn-rs-proto-0.5.5",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/webauthn-rs-proto-0.5.5/LICENSE.md",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 16727,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/winapi-util-0.1.11",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/winapi-util-0.1.11/COPYING",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 126,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/winapi-util-0.1.11/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1081,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/windows-core-0.62.2",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/windows-core-0.62.2/license-apache-2.0",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 11351,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/windows-core-0.62.2/license-mit",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1141,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/windows-implement-0.60.2",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/windows-implement-0.60.2/license-apache-2.0",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 11351,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/windows-implement-0.60.2/license-mit",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1141,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/windows-interface-0.59.3",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/windows-interface-0.59.3/license-apache-2.0",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 11351,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/windows-interface-0.59.3/license-mit",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1141,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/windows-link-0.2.1",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/windows-link-0.2.1/license-apache-2.0",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 11351,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/windows-link-0.2.1/license-mit",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1141,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/windows-result-0.4.1",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/windows-result-0.4.1/license-apache-2.0",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 11351,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/windows-result-0.4.1/license-mit",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1141,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/windows-strings-0.5.1",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/windows-strings-0.5.1/license-apache-2.0",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 11351,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/windows-strings-0.5.1/license-mit",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1141,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/windows-sys-0.52.0",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/windows-sys-0.52.0/license-apache-2.0",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 11351,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/windows-sys-0.52.0/license-mit",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1141,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/windows-sys-0.61.2",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/windows-sys-0.61.2/license-apache-2.0",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 11351,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/windows-sys-0.61.2/license-mit",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1141,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/windows-targets-0.52.6",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/windows-targets-0.52.6/license-apache-2.0",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 11351,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/windows-targets-0.52.6/license-mit",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1141,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/windows_aarch64_gnullvm-0.52.6",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/windows_aarch64_gnullvm-0.52.6/license-apache-2.0",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 11351,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/windows_aarch64_gnullvm-0.52.6/license-mit",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1141,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/windows_aarch64_msvc-0.52.6",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/windows_aarch64_msvc-0.52.6/license-apache-2.0",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 11351,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/windows_aarch64_msvc-0.52.6/license-mit",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1141,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/windows_i686_gnu-0.52.6",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/windows_i686_gnu-0.52.6/license-apache-2.0",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 11351,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/windows_i686_gnu-0.52.6/license-mit",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1141,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/windows_i686_gnullvm-0.52.6",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/windows_i686_gnullvm-0.52.6/license-apache-2.0",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 11351,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/windows_i686_gnullvm-0.52.6/license-mit",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1141,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/windows_i686_msvc-0.52.6",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/windows_i686_msvc-0.52.6/license-apache-2.0",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 11351,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/windows_i686_msvc-0.52.6/license-mit",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1141,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/windows_x86_64_gnu-0.52.6",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/windows_x86_64_gnu-0.52.6/license-apache-2.0",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 11351,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/windows_x86_64_gnu-0.52.6/license-mit",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1141,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/windows_x86_64_gnullvm-0.52.6",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/windows_x86_64_gnullvm-0.52.6/license-apache-2.0",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 11351,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/windows_x86_64_gnullvm-0.52.6/license-mit",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1141,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/windows_x86_64_msvc-0.52.6",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/windows_x86_64_msvc-0.52.6/license-apache-2.0",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 11351,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/windows_x86_64_msvc-0.52.6/license-mit",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1141,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/winnow-1.0.4",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/winnow-1.0.4/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1023,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/wit-bindgen-0.57.1",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/wit-bindgen-0.57.1/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10847,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/wit-bindgen-0.57.1/LICENSE-Apache-2.0_WITH_LLVM-exception",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 12243,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/wit-bindgen-0.57.1/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1023,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/writeable-0.6.4",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/writeable-0.6.4/LICENSE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 2195,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/x509-parser-0.16.0",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/x509-parser-0.16.0/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 10847,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/x509-parser-0.16.0/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1060,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/xxhash-rust-0.8.19",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/xxhash-rust-0.8.19/LICENSE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1338,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/yoke-0.8.3",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/yoke-0.8.3/LICENSE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 2195,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/yoke-derive-0.8.4",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/yoke-derive-0.8.4/LICENSE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 2195,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/zerocopy-0.8.59",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/zerocopy-0.8.59/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 11350,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/zerocopy-0.8.59/LICENSE-BSD",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1275,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/zerocopy-0.8.59/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1060,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/zerocopy-derive-0.8.59",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/zerocopy-derive-0.8.59/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 11350,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/zerocopy-derive-0.8.59/LICENSE-BSD",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1275,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/zerocopy-derive-0.8.59/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1060,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/zerofrom-0.1.8",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/zerofrom-0.1.8/LICENSE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 2195,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/zerofrom-derive-0.1.8",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/zerofrom-derive-0.1.8/LICENSE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 2195,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/zeroize-1.9.0",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/zeroize-1.9.0/LICENSE-APACHE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 11358,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/zeroize-1.9.0/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1082,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/zerotrie-0.2.5",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/zerotrie-0.2.5/LICENSE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 2195,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/zerovec-0.11.8",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/zerovec-0.11.8/LICENSE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 2195,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/zerovec-derive-0.11.6",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/zerovec-derive-0.11.6/LICENSE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 2195,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/zmij-1.0.23",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/zmij-1.0.23/LICENSE-MIT",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1023,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/zstd-0.14.0",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/zstd-0.14.0/LICENSE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1501,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/zstd-safe-8.0.0",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/zstd-safe-8.0.0/LICENSE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1501,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/zstd-sys-2.1.0+zstd.1.5.7",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/zstd-sys-2.1.0+zstd.1.5.7/LICENSE",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1501,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/doc/fabrico11y/licenses/zstd-sys-2.1.0+zstd.1.5.7/LICENSE.BSD-3-Clause",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1614,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/fabrico11y",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/fabrico11y/console",
        "mode": 493,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 0,
        "linkname": "",
        "type": "5"
      },
      {
        "name": "./usr/share/fabrico11y/console/asset-manifest.json",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1357,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/fabrico11y/console/bootstrap.js",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 2977,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/fabrico11y/console/console-headers.json",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 353,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/fabrico11y/console/fabric-ui-3cbacd55691bebe0.js",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 38357,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/fabrico11y/console/fabric-ui-3cbacd55691bebe0_bg.wasm",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 4262355,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/fabrico11y/console/icon-192.png",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 2832,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/fabrico11y/console/icon-512.png",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 211223,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/fabrico11y/console/icon.svg",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 555,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/fabrico11y/console/index.html",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1552,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/fabrico11y/console/manifest.webmanifest",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 493,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/fabrico11y/console/service-worker.js",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 1761,
        "linkname": "",
        "type": "0"
      },
      {
        "name": "./usr/share/fabrico11y/console/style-26a297f072a45410.css",
        "mode": 420,
        "uid": 0,
        "gid": 0,
        "uname": "root",
        "gname": "root",
        "mtime": 1791841113,
        "size": 20305,
        "linkname": "",
        "type": "0"
      }
    ]
  },
  "native_older": {
    "debian": true,
    "fedora": true
  }
}
```

## Outer command record

Path `/run/media/kmosoti/data/FabricO11y/results/service-opening-candidate/owner-walkthrough-fixture-transform-01.json`, SHA256 `54a21e9bd147a3fddea4060e91068e4efa8025820f202a6c7431bb4291a8d121`, 2073 bytes.

```json
{
  "label": "owner-walkthrough-fixture-transform-01",
  "command": [
    "python3",
    "-B",
    "/run/media/kmosoti/data/FabricO11y/scratch/owner-walkthrough-harness/tools/packaging/build_candidate_rpm.py",
    "--same-code-fixture",
    "--deb-receipt",
    "/run/media/kmosoti/data/FabricO11y/results/installation-package-build/fresh-8fb6f413179b-01-deb-a/receipt.json",
    "--rpm-receipt",
    "/run/media/kmosoti/data/FabricO11y/results/packages/fresh-8fb6f413179b-01-rpm-a/receipt.json",
    "--frozen",
    "8fb6f413179b094288316e25845c137440ba23fa",
    "--source-date-epoch",
    "1791841113",
    "--harness-commit",
    "902b1ecbc0d4baaa554659b8c4083d7db0e03554",
    "--out",
    "/run/media/kmosoti/data/FabricO11y/results/owner-fixture-constructor-01"
  ],
  "delegated": false,
  "frozen": null,
  "scope": "harness controls only; no candidate acceptance evidence",
  "harness_revision": "902b1ecbc0d4baaa554659b8c4083d7db0e03554",
  "source_status_before": "",
  "storage_root": "/run/media/kmosoti/data/FabricO11y",
  "admission_bytes": 32251684306,
  "admission_observation": {
    "data_bytes": 32251684306,
    "regular_path_bytes": 32251607796,
    "path_count": 380654,
    "uid": 0,
    "gid": 0,
    "attempt": 1
  },
  "reserved_bytes": 1073741824,
  "observations": [],
  "started_utc": "2026-10-13T04:09:56.310257+00:00",
  "state": "completed",
  "log": "/run/media/kmosoti/data/FabricO11y/results/service-opening-candidate/owner-walkthrough-fixture-transform-01.log",
  "launcher_exit": 0,
  "exit": 0,
  "source_status_after": "",
  "finished_utc": "2026-10-13T04:10:16.320562+00:00",
  "log_sha256": "9f4a50133c0662a835e8dff1c55ffc7a53c3c53d06cc1319de135e28a8e43ae3",
  "resource_receipts": [
    {
      "path": "/run/media/kmosoti/data/FabricO11y/results/service-opening-candidate/resource-containment/fabric-work-0daad52e10f54828b8d869dd52c3e7b6.json",
      "sha256": "f5d2558fa3a58efe58562dabaf58c156c01cbda4d59aa75cdff904da7c373592",
      "exit": 0,
      "stop_confirmed": true,
      "retained_failure_evidence": null
    }
  ]
}
```

## Resource stop and cleanup

Path `/run/media/kmosoti/data/FabricO11y/results/service-opening-candidate/resource-containment/fabric-work-0daad52e10f54828b8d869dd52c3e7b6.json`, SHA256 `f5d2558fa3a58efe58562dabaf58c156c01cbda4d59aa75cdff904da7c373592`, 2727 bytes.

```json
{
  "unit": "fabric-work-0daad52e10f54828b8d869dd52c3e7b6",
  "command": [
    "python3",
    "-B",
    "/run/media/kmosoti/data/FabricO11y/scratch/owner-walkthrough-harness/tools/packaging/build_candidate_rpm.py",
    "--same-code-fixture",
    "--deb-receipt",
    "/run/media/kmosoti/data/FabricO11y/results/installation-package-build/fresh-8fb6f413179b-01-deb-a/receipt.json",
    "--rpm-receipt",
    "/run/media/kmosoti/data/FabricO11y/results/packages/fresh-8fb6f413179b-01-rpm-a/receipt.json",
    "--frozen",
    "8fb6f413179b094288316e25845c137440ba23fa",
    "--source-date-epoch",
    "1791841113",
    "--harness-commit",
    "902b1ecbc0d4baaa554659b8c4083d7db0e03554",
    "--out",
    "/run/media/kmosoti/data/FabricO11y/results/owner-fixture-constructor-01"
  ],
  "exit": 0,
  "wrapper_exit": 0,
  "command_receipt": {
    "unit": "fabric-work-0daad52e10f54828b8d869dd52c3e7b6",
    "command": [
      "python3",
      "-B",
      "/run/media/kmosoti/data/FabricO11y/scratch/owner-walkthrough-harness/tools/packaging/build_candidate_rpm.py",
      "--same-code-fixture",
      "--deb-receipt",
      "/run/media/kmosoti/data/FabricO11y/results/installation-package-build/fresh-8fb6f413179b-01-deb-a/receipt.json",
      "--rpm-receipt",
      "/run/media/kmosoti/data/FabricO11y/results/packages/fresh-8fb6f413179b-01-rpm-a/receipt.json",
      "--frozen",
      "8fb6f413179b094288316e25845c137440ba23fa",
      "--source-date-epoch",
      "1791841113",
      "--harness-commit",
      "902b1ecbc0d4baaa554659b8c4083d7db0e03554",
      "--out",
      "/run/media/kmosoti/data/FabricO11y/results/owner-fixture-constructor-01"
    ],
    "cgroup": "/sys/fs/cgroup/user.slice/user-1000.slice/user@1000.service/app.slice/fabric-work-0daad52e10f54828b8d869dd52c3e7b6.service",
    "state": "completed",
    "exit": 0,
    "resource_observation": "command_return_before_service_stop",
    "resources": {
      "memory.peak": "480866304",
      "memory.events": "low 0\nhigh 0\nmax 0\noom 0\noom_kill 0\noom_group_kill 0\nsock_throttled 0",
      "cpu.stat": "usage_usec 24877667\nuser_usec 23501061\nsystem_usec 1376606\nnice_usec 0\ncore_sched.force_idle_usec 0\nnr_periods 0\nnr_throttled 0\nthrottled_usec 0\nnr_bursts 0\nburst_usec 0"
    }
  },
  "stop_confirmed": true,
  "stop_error": null,
  "started_unix": 1791864596.339745,
  "elapsed_s": 19.20575976371765,
  "storage_root": "/run/media/kmosoti/data/FabricO11y",
  "temporary": "/run/media/kmosoti/data/FabricO11y/scratch/work-5j56vrbc",
  "temporary_removed": true,
  "retained_failure_evidence": null,
  "memory_high_bytes": 17179869184,
  "memory_max_bytes": 21474836480,
  "swap_max_bytes": 0,
  "runtime_max_seconds": 1800,
  "delegated": false
}
```

## Read-only post-run inspection

Path `/run/media/kmosoti/data/FabricO11y/results/service-opening-candidate/owner-fixture-constructor-post-inspection-01.json`, SHA256 `610892fad2548bf2aca9eb3082bad420670e669090b367341de598a4e92c5fdc`, 10474 bytes.

```json
{
  "fixture_receipt_sha256": "9e25b0371914c595ff7b2d522714a41f77d0b6f81db043eea29160234dc9a039",
  "fixture_receipt_bytes": 978591,
  "state": "built",
  "packages": {
    "debian": {
      "sha256": "640d412f8a2dc9020b96ac9425c35906b592192bf3e20e15ff5ce9d66bd0b7b3",
      "size": 7398312,
      "payload_files": 626,
      "script_records": 5,
      "version": "0.1.0~alpha.0",
      "provenance_sha256": null
    },
    "fedora": {
      "sha256": "c30b3835c764dbfe81ffd8bb59f4a5380ab579d0282c3ea717ccf06dc47dbf58",
      "size": 8020537,
      "payload_files": 627,
      "script_records": 8,
      "version": "0.1.0-0.alpha.0",
      "provenance_sha256": "97fb6cee881033db7e4bacb15e43358d330126eaa9731ba3e685e8d24778eeb4"
    }
  },
  "debian_tar_headers_before_equal_after": true,
  "rpm_stable_metadata_records": 23,
  "constructor_staging_path": "/run/media/kmosoti/data/FabricO11y/scratch/owner-fixture-9546t_wk",
  "constructor_staging_absent": true,
  "launcher_temporary_absent": true,
  "resource": {
    "unit": "fabric-work-0daad52e10f54828b8d869dd52c3e7b6",
    "command": [
      "python3",
      "-B",
      "/run/media/kmosoti/data/FabricO11y/scratch/owner-walkthrough-harness/tools/packaging/build_candidate_rpm.py",
      "--same-code-fixture",
      "--deb-receipt",
      "/run/media/kmosoti/data/FabricO11y/results/installation-package-build/fresh-8fb6f413179b-01-deb-a/receipt.json",
      "--rpm-receipt",
      "/run/media/kmosoti/data/FabricO11y/results/packages/fresh-8fb6f413179b-01-rpm-a/receipt.json",
      "--frozen",
      "8fb6f413179b094288316e25845c137440ba23fa",
      "--source-date-epoch",
      "1791841113",
      "--harness-commit",
      "902b1ecbc0d4baaa554659b8c4083d7db0e03554",
      "--out",
      "/run/media/kmosoti/data/FabricO11y/results/owner-fixture-constructor-01"
    ],
    "exit": 0,
    "wrapper_exit": 0,
    "command_receipt": {
      "unit": "fabric-work-0daad52e10f54828b8d869dd52c3e7b6",
      "command": [
        "python3",
        "-B",
        "/run/media/kmosoti/data/FabricO11y/scratch/owner-walkthrough-harness/tools/packaging/build_candidate_rpm.py",
        "--same-code-fixture",
        "--deb-receipt",
        "/run/media/kmosoti/data/FabricO11y/results/installation-package-build/fresh-8fb6f413179b-01-deb-a/receipt.json",
        "--rpm-receipt",
        "/run/media/kmosoti/data/FabricO11y/results/packages/fresh-8fb6f413179b-01-rpm-a/receipt.json",
        "--frozen",
        "8fb6f413179b094288316e25845c137440ba23fa",
        "--source-date-epoch",
        "1791841113",
        "--harness-commit",
        "902b1ecbc0d4baaa554659b8c4083d7db0e03554",
        "--out",
        "/run/media/kmosoti/data/FabricO11y/results/owner-fixture-constructor-01"
      ],
      "cgroup": "/sys/fs/cgroup/user.slice/user-1000.slice/user@1000.service/app.slice/fabric-work-0daad52e10f54828b8d869dd52c3e7b6.service",
      "state": "completed",
      "exit": 0,
      "resource_observation": "command_return_before_service_stop",
      "resources": {
        "memory.peak": "480866304",
        "memory.events": "low 0\nhigh 0\nmax 0\noom 0\noom_kill 0\noom_group_kill 0\nsock_throttled 0",
        "cpu.stat": "usage_usec 24877667\nuser_usec 23501061\nsystem_usec 1376606\nnice_usec 0\ncore_sched.force_idle_usec 0\nnr_periods 0\nnr_throttled 0\nthrottled_usec 0\nnr_bursts 0\nburst_usec 0"
      }
    },
    "stop_confirmed": true,
    "stop_error": null,
    "started_unix": 1791864596.339745,
    "elapsed_s": 19.20575976371765,
    "storage_root": "/run/media/kmosoti/data/FabricO11y",
    "temporary": "/run/media/kmosoti/data/FabricO11y/scratch/work-5j56vrbc",
    "temporary_removed": true,
    "retained_failure_evidence": null,
    "memory_high_bytes": 17179869184,
    "memory_max_bytes": 21474836480,
    "swap_max_bytes": 0,
    "runtime_max_seconds": 1800,
    "delegated": false
  },
  "input_and_tool_rechecks": [
    {
      "path": "/run/media/kmosoti/data/FabricO11y/results/installation-package-build/fresh-8fb6f413179b-01-deb-a/receipt.json",
      "expected_sha256": "b10a4e4c2d83d8dbed7c1d6e74673fd377a83123fc1bce31fffc97e034beb9af",
      "actual_sha256": "b10a4e4c2d83d8dbed7c1d6e74673fd377a83123fc1bce31fffc97e034beb9af",
      "unchanged": true
    },
    {
      "path": "/run/media/kmosoti/data/FabricO11y/results/installation-package-build/fresh-8fb6f413179b-01-deb-a/fabrico11y_0.1.0~alpha.1_amd64.deb",
      "expected_sha256": "8edfc7709f4b5dc3da01c00a1d8c442470298e96f8c8e502cfb14e8c9e713e92",
      "actual_sha256": "8edfc7709f4b5dc3da01c00a1d8c442470298e96f8c8e502cfb14e8c9e713e92",
      "unchanged": true
    },
    {
      "path": "/run/media/kmosoti/data/FabricO11y/results/packages/fresh-8fb6f413179b-01-rpm-a/receipt.json",
      "expected_sha256": "eadbbd217804efdeae217fe04d4800c9482cc23650942860df4d756e45ac8434",
      "actual_sha256": "eadbbd217804efdeae217fe04d4800c9482cc23650942860df4d756e45ac8434",
      "unchanged": true
    },
    {
      "path": "/run/media/kmosoti/data/FabricO11y/results/packages/fresh-8fb6f413179b-01-rpm-a/fabrico11y-0.1.0-0.alpha.1.x86_64.rpm",
      "expected_sha256": "a54f55e7bf1b2230e026b49d6b86023778a9648ae49b11c6bcb0d558db34a840",
      "actual_sha256": "a54f55e7bf1b2230e026b49d6b86023778a9648ae49b11c6bcb0d558db34a840",
      "unchanged": true
    },
    {
      "path": "/run/media/kmosoti/data/FabricO11y/results/candidate-build-fresh-8fb6f413179b-01/run-step-owner-fixture-final-docs-02.py",
      "expected_sha256": "f6c753b5f406ac47951853c44ab16a5983e6e66923f9b815762e253e93a00dd4",
      "actual_sha256": "f6c753b5f406ac47951853c44ab16a5983e6e66923f9b815762e253e93a00dd4",
      "unchanged": true
    },
    {
      "path": "/run/media/kmosoti/data/FabricO11y/scratch/owner-walkthrough-harness/tools/packaging/build_candidate_rpm.py",
      "expected_sha256": "6d76b3de9c688e420fb1b27f28cc52d6a384e9c63472ce66b2c09289c59e12dd",
      "actual_sha256": "6d76b3de9c688e420fb1b27f28cc52d6a384e9c63472ce66b2c09289c59e12dd",
      "unchanged": true
    },
    {
      "path": "/run/media/kmosoti/data/FabricO11y/scratch/owner-walkthrough-harness/tools/packaging/payload.py",
      "expected_sha256": "6bad694d2b56d7ae22967d6ddf87278dc490498098a5704c40b4ba4b8ab1e028",
      "actual_sha256": "6bad694d2b56d7ae22967d6ddf87278dc490498098a5704c40b4ba4b8ab1e028",
      "unchanged": true
    },
    {
      "path": "/run/media/kmosoti/data/FabricO11y/scratch/owner-walkthrough-harness/packaging/build-rpm.sh",
      "expected_sha256": "f245284304eac4dcc0d7b585ce5446a7d921eb687602cc62c395e87d0ff4e8c5",
      "actual_sha256": "f245284304eac4dcc0d7b585ce5446a7d921eb687602cc62c395e87d0ff4e8c5",
      "unchanged": true
    },
    {
      "path": "/run/media/kmosoti/data/FabricO11y/scratch/owner-walkthrough-harness/tools/qualification/cross_family/inputs.py",
      "expected_sha256": "3dfd336bd132fa7d904aea783c81db94f6832bea304474d86250cb2329dbec44",
      "actual_sha256": "3dfd336bd132fa7d904aea783c81db94f6832bea304474d86250cb2329dbec44",
      "unchanged": true
    },
    {
      "path": "/run/media/kmosoti/data/FabricO11y/scratch/owner-walkthrough-harness/tools/resource_group.py",
      "expected_sha256": "454acd27fdd5a87a35c697d6a89d2fc807c5c2757a98676dba2745efece7667e",
      "actual_sha256": "454acd27fdd5a87a35c697d6a89d2fc807c5c2757a98676dba2745efece7667e",
      "unchanged": true
    },
    {
      "path": "/run/media/kmosoti/data/FabricO11y/tools/candidate-dpkg/bin/dpkg",
      "expected_sha256": "9f13bc5cb854bc146313ec703ce46949d92748c41e353cc07daec90dacabcaa8",
      "actual_sha256": "9f13bc5cb854bc146313ec703ce46949d92748c41e353cc07daec90dacabcaa8",
      "unchanged": true
    },
    {
      "path": "/run/media/kmosoti/data/FabricO11y/tools/candidate-dpkg/bin/dpkg.real",
      "expected_sha256": "f6a5bac0fd35a14257805d305ab2c406099901a16cdf22a4d546e51c5f8fb70d",
      "actual_sha256": "f6a5bac0fd35a14257805d305ab2c406099901a16cdf22a4d546e51c5f8fb70d",
      "unchanged": true
    },
    {
      "path": "/run/media/kmosoti/data/FabricO11y/tools/candidate-dpkg/bin/dpkg-deb",
      "expected_sha256": "f5f38215cd33ddc054b7768021a736da03767a0e3ed2e17ae9973e70681a0181",
      "actual_sha256": "f5f38215cd33ddc054b7768021a736da03767a0e3ed2e17ae9973e70681a0181",
      "unchanged": true
    },
    {
      "path": "/run/media/kmosoti/data/FabricO11y/tools/candidate-dpkg/bin/dpkg-deb.real",
      "expected_sha256": "18454213ab4c274ebd877c1aaaa63813f0106ae56c52e2db8b63d9bda8297def",
      "actual_sha256": "18454213ab4c274ebd877c1aaaa63813f0106ae56c52e2db8b63d9bda8297def",
      "unchanged": true
    },
    {
      "path": "/run/media/kmosoti/data/FabricO11y/tools/candidate-dpkg/lib/libbz2.so.1.0",
      "expected_sha256": "e4f501c8bd22390e42422691093d8af4e744a3e854809b809948055e8b08bda5",
      "actual_sha256": "e4f501c8bd22390e42422691093d8af4e744a3e854809b809948055e8b08bda5",
      "unchanged": true
    },
    {
      "path": "/lib64/ld-linux-x86-64.so.2",
      "expected_sha256": "4e5d39355699e90fa29313d3100e82af4a23290028c58c364d6a249ef6a78e5e",
      "actual_sha256": "4e5d39355699e90fa29313d3100e82af4a23290028c58c364d6a249ef6a78e5e",
      "unchanged": true
    },
    {
      "path": "/usr/bin/rpm",
      "expected_sha256": "d0dabe0d323e943e6366a7b09d391dfbe50659a5df80a5c7a1885e5026aa2362",
      "actual_sha256": "d0dabe0d323e943e6366a7b09d391dfbe50659a5df80a5c7a1885e5026aa2362",
      "unchanged": true
    },
    {
      "path": "/usr/bin/rpmbuild",
      "expected_sha256": "fa0425340eeceaa79ebec328699b0e5ec66f52c5fa460251362943487a43da80",
      "actual_sha256": "fa0425340eeceaa79ebec328699b0e5ec66f52c5fa460251362943487a43da80",
      "unchanged": true
    },
    {
      "path": "/usr/bin/rpm2cpio",
      "expected_sha256": "58b870d2a5a378ff1631984ee67d2965728fcc2533898d15e77b248ef58129f5",
      "actual_sha256": "58b870d2a5a378ff1631984ee67d2965728fcc2533898d15e77b248ef58129f5",
      "unchanged": true
    },
    {
      "path": "/usr/bin/ar",
      "expected_sha256": "97910d3148c2a6bbaf899821e6f6c07c602fcd1ef00f081ec7a58a348288b7c5",
      "actual_sha256": "97910d3148c2a6bbaf899821e6f6c07c602fcd1ef00f081ec7a58a348288b7c5",
      "unchanged": true
    }
  ],
  "trust_commit_ancestry": {
    "efeeed4": 0,
    "319df13": 0,
    "3bf773a": 0,
    "ab7ecea": 0
  },
  "interpretation": "Read-only inspection of actual constructor receipts and file hashes; payload and native metadata validators ran within the admitted constructor, not rerun here."
}
```

## RAM/storage observation

Path `/run/media/kmosoti/data/FabricO11y/results/service-opening-candidate/post-native-constructor-resource-observation-01.json`, SHA256 `c5f1e0959e7cec02cc0c853e306927a39ef00b16c62241678ca42895735a2b66`, 1205 bytes.

```json
{
  "recorded_utc": "2026-10-13T04:13:16.081646+00:00",
  "role": "read-only post native constructor RAM/storage inspection",
  "full_data_census": {
    "data_bytes": 32269189718,
    "regular_path_bytes": 32269113208,
    "path_count": 380677,
    "uid": 0,
    "gid": 0,
    "attempt": 1
  },
  "census_command": [
    "podman",
    "--root",
    "/run/media/kmosoti/data/FabricO11y/scratch/service-opening-census/graph",
    "--runroot",
    "/run/media/kmosoti/data/FabricO11y/scratch/service-opening-census/run",
    "--tmpdir",
    "/run/media/kmosoti/data/FabricO11y/scratch/service-opening-census/tmp",
    "--storage-driver",
    "vfs",
    "unshare",
    "python3",
    "-B",
    "/run/media/kmosoti/data/FabricO11y/results/service-opening-candidate/census.py"
  ],
  "census_exit": 0,
  "storage_root": "/run/media/kmosoti/data/FabricO11y",
  "available_bytes": 454328090624,
  "memory": {
    "MemFree": 14582800384,
    "MemAvailable": 22140895232,
    "SwapFree": 6504652800
  },
  "running_project_units": [],
  "constructor_owned_staging_absent": true,
  "cleanup_scope": "successful constructor staging and launcher temporary removed; packages, tools, prior failure evidence retained"
}
```


# Candidate provenance

Verbatim 116743-byte JSON; SHA256 `97fb6cee881033db7e4bacb15e43358d330126eaa9731ba3e685e8d24778eeb4`. Same JSON is embedded in both RPM rebuilds; it binds canonical DEB A, frozen original source and actual minimized snapshot.

```json
{
  "adapter_sha256": "3db66a2ab25365e35b82011552658464ba2dc5916f0807da06f18d9b1184f8e3",
  "build_receipt_sha256": "b10a4e4c2d83d8dbed7c1d6e74673fd377a83123fc1bce31fffc97e034beb9af",
  "deb_sha256": "8edfc7709f4b5dc3da01c00a1d8c442470298e96f8c8e502cfb14e8c9e713e92",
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
  "role": "RPM metadata around unchanged exact Debian12 candidate payload; no independent Fedora compilation claim",
  "rpm_builder_sha256": "5c2967078e358976d4bd5951d7e32408b2dd52ef2c8e9d717f9ef05cbc1a27b1",
  "source_bundle_sha256": "fc83ed1435b6ef8afadade2b7978c433d47d6cbdb9ad4a95c9ff57b25a07f1d0",
  "source_commit": "73ff77867d10ef521ca985b094e1d177f7786b77",
  "source_date_epoch": 1791841113,
  "source_manifest_sha256": "534b601f904ce80f50cc545be8b8b40f47f8940975fd4cbf2e2e8c8cb54f2cff"
}
```

## Supplemental canonical RPM build receipt

The canonical RPM A receipt is `/run/media/kmosoti/data/FabricO11y/results/packages/fresh-8fb6f413179b-01-rpm-a/receipt.json`, SHA256 `eadbbd217804efdeae217fe04d4800c9482cc23650942860df4d756e45ac8434`. It binds canonical RPM `a54f55e7bf1b2230e026b49d6b86023778a9648ae49b11c6bcb0d558db34a840` to DEB A receipt `b10a4e4c2d83d8dbed7c1d6e74673fd377a83123fc1bce31fffc97e034beb9af`, package source and the verbatim provenance above. This supplemental receipt anchor leaves that sealed JSON unchanged; added after the actual C-073 native transformation rechecked the inputs.

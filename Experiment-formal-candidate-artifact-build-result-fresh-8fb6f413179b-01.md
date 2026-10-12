# Fresh candidate artifact build result

Frozen `8fb6f413179b094288316e25845c137440ba23fa`; full18-cell plan completed0 with confirmed stops. Inspection is artifact evidence only; the remaining alpha acceptance gates are pending.

|Artifact|SHA256|
|---|---|
|DEB A/B|`8edfc7709f4b5dc3da01c00a1d8c442470298e96f8c8e502cfb14e8c9e713e92`|
|RPM A/B|`a54f55e7bf1b2230e026b49d6b86023778a9648ae49b11c6bcb0d558db34a840`|
|CANDIDATE-PROVENANCE.json|`97fb6cee881033db7e4bacb15e43358d330126eaa9731ba3e685e8d24778eeb4`|
|package-inspection.json|`780f55b23c7970793090223cd3e8466989407f6324022c01e39585983a77b1d2`|

DEB Depends: `libc6 (>= 2.34), libgcc-s1 (>= 4.2), libssl3 (>= 3.0.0), systemd (>= 249)`. RPM requires GLIBC through2.34, OpenSSL3.0.0, GCC4.2.0 and systemd>=249 (full observed list follows). `packaging/check-glibc.sh` exited0 for all three binaries.

```text
/bin/sh
/bin/sh
/bin/sh
/bin/sh
/usr/bin/getent
/usr/bin/id
ld-linux-x86-64.so.2()(64bit)
ld-linux-x86-64.so.2(GLIBC_2.3)(64bit)
libc.so.6()(64bit)
libc.so.6(GLIBC_2.10)(64bit)
libc.so.6(GLIBC_2.14)(64bit)
libc.so.6(GLIBC_2.15)(64bit)
libc.so.6(GLIBC_2.16)(64bit)
libc.so.6(GLIBC_2.17)(64bit)
libc.so.6(GLIBC_2.18)(64bit)
libc.so.6(GLIBC_2.2.5)(64bit)
libc.so.6(GLIBC_2.25)(64bit)
libc.so.6(GLIBC_2.28)(64bit)
libc.so.6(GLIBC_2.29)(64bit)
libc.so.6(GLIBC_2.3)(64bit)
libc.so.6(GLIBC_2.3.2)(64bit)
libc.so.6(GLIBC_2.3.4)(64bit)
libc.so.6(GLIBC_2.30)(64bit)
libc.so.6(GLIBC_2.32)(64bit)
libc.so.6(GLIBC_2.33)(64bit)
libc.so.6(GLIBC_2.34)(64bit)
libc.so.6(GLIBC_2.4)(64bit)
libc.so.6(GLIBC_2.7)(64bit)
libc.so.6(GLIBC_2.9)(64bit)
libcrypto.so.3()(64bit)
libcrypto.so.3(OPENSSL_3.0.0)(64bit)
libgcc_s.so.1()(64bit)
libgcc_s.so.1(GCC_3.0)(64bit)
libgcc_s.so.1(GCC_3.3)(64bit)
libgcc_s.so.1(GCC_4.2.0)(64bit)
libm.so.6()(64bit)
libm.so.6(GLIBC_2.2.5)(64bit)
libm.so.6(GLIBC_2.29)(64bit)
libssl.so.3()(64bit)
libssl.so.3(OPENSSL_3.0.0)(64bit)
rpmlib(CompressedFileNames) <= 3.0.4-1
rpmlib(FileDigests) <= 4.6.0-1
rpmlib(PayloadFilesHavePrefix) <= 4.0-1
rpmlib(PayloadIsZstd) <= 5.4.18-1
rtld(GNU_HASH)
systemd
systemd
systemd
systemd >= 249
```

`diff -ru` independent console distributions: exit0, empty output. Inspector console payload comparisons across all four packages: exit0, empty output; all12 console files match each corresponding build. Raw DEB and RPM `cmp`: exit0. All626 payload files match across packages. Both RPMs use the identical complete canonical DEB A receipt; there is no independent Fedora compilation claim.

Minimal source snapshot `73ff77867d10ef521ca985b094e1d177f7786b77` is identical on both sides; source tree/files and empty diff match. Bundle packing and source-manifest bytes differ between A/B; their actual per-side hashes/integrity were checked, and byte equality of those metadata files is not a gate.

Binary identities:

|Binary|Bytes|SHA256|
|---|---:|---|
|usr/bin/fabric-node|4247384|`1352786787cc7cf353b93994e80e8f3b35b621b73afa637b51b75c8288608809`|
|usr/bin/fabric-server|21084896|`a0c2adb6ecc87926cb73e3504c9056d5348c01ee49f564bd53bc2ff41a142fad`|
|usr/bin/fabricctl|3867016|`1eb5894744e0fbaf20f01a9dfb6549bb3f3bdcd22b4c535fd81ea217e2b3d3f3`|

Actual outer receipts/hashes and complete argv are in the build-plan page. Default containment16/20GiB/noSwap/1800s; isolated DEB tightened7/8GiB/noSwap/1500s. Each cell used a fresh strict DATA census plus its full reservation; highest observed DEB B census87,380,077,515 bytes, below95GB stop. Isolated container/temporary build trees and console target caches were removed; raw build/provenance/console/failure records and final packages remain. Fresh installation/tooling acceptance continues separately.

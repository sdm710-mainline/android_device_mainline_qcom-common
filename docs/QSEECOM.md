# QSEECOM

QSEECOM is the interface to Qualcomm's trusted execution environment
(QSEE). Vendor blobs use it to load and talk to trusted applications,
for example the downstream hardware-backed keymaster and gatekeeper.
It is not part of the [modem stack](MODEM_STACK.md).

**TL;DR:** the kernel needs the QSEECOM driver, `qseecomd` runs from
the vendor tree, and `qcom-common` provides the device nodes and the
service. It is only needed for downstream blobs that talk to the TEE.

## What `qcom-common` provides

| Piece | Detail |
|-------|--------|
| Service | `vendor.qseecomd`, `/vendor/bin/qseecomd`, class `core`, user and group `root`, started at `post-fs` |
| `/dev/qseecom` | `0660 system drmrpc`, label `tee_device` |
| `/dev/dma_heap/qseecom` | `0444 system system` |
| `qseecomd` label | `tee_exec` |
| Binary | From the downstream vendor tree; not built here |

## What the device provides

| Item | Where |
|------|-------|
| Kernel driver | The device kernel config enables `CONFIG_QSEECOM` (and the dma-buf heaps) |
| Blobs | The vendor tree: `qseecomd` and the trusted applications it loads |
| Security HALs | `TARGET_SUPPORTS_HARDWARE_BACKED_SECURITY := true` when a hardware-backed keymaster and gatekeeper are used. Otherwise the common options use the software ones |
| RPMB listener | On UFS, `librpmb_mainline` in `PRODUCT_PACKAGES` and no `vendor/lib64/librpmb.so` in the blob list, see below |

## RPMB

Trusted applications keep state in RPMB through the RPMB listener of
`qseecomd`, `librpmb.so`, for example the QTI gatekeeper its records.
Without RPMB, gatekeeper enroll fails (QTI HAL: `enroll_legacy ...
resp->status: -30`) and the lock screen stays at Swipe.

The vendor `librpmb.so` does not work on a mainline kernel:

- It takes the storage type from the target of the
  `/dev/block/bootdevice` link, which is a directory here (see
  `init/init.mainline.qcom.rc`). It then reports no RPMB device and fails
  every RPMB request (`rpmb read operation on invalid RPMB device`).
- On UFS it also reads the device descriptors with a downstream ufshcd
  query ioctl. With a link in place that fails, its init fails, and
  `qseecomd` starts no listener at all.

`librpmb_mainline` from `hardware/mainline/qcom/libraries/librpmb`
replaces it on UFS. It installs as `librpmb.so` and needs nothing from
the kernel beyond `CONFIG_CHR_DEV_SG`. Its README has the listener
protocol. eMMC is not supported yet.

## Related

| Topic | Page |
|-------|------|
| Legacy ION and old blobs | [LEGACY_DOWNSTREAM.md](LEGACY_DOWNSTREAM.md) |
| The security HAL options | `device/mainline/common/optional/README.md` |

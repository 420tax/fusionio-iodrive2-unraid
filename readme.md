# Fusion-io ioDrive2 Recovery Documentation

**Author:** James Campbell  
**Last Updated:** 2026-06-05

For the next maintenance window, see [Unraid 7.4.1 upgrade preparation](docs/UNRAID-7.4.1-UPGRADE-PREPARATION.md) and the companion [NUMBERS-UNRAID operations repository](https://github.com/420tax/NUMBERS-UNRAID).

## System

- **Unraid:** 7.3.1
- **Kernel:** 6.18.33-Unraid

## Device

- **Model:** Fusion-io ioDrive2 785GB
- **PCI Address:** `0000:02:00.0`
- **Serial Number:** `1223D8190`
- **Filesystem:** EXT4
- **Mount Point:** `/mnt/fusionio`
- **Filesystem UUID:** `78478395-6c59-467e-b438-53a8dfc947b8`

## Upstream Build Environment

Fusion-io kernel modules are rebuilt using ich777's Unraid kernel build environment:

- [ich777/unraid_kernel](https://github.com/ich777/unraid_kernel)
- Container image: `ghcr.io/ich777/unraid_kernel`

The container provides the prepared Unraid kernel source/build environment needed to compile `iomemory-vsl.ko` for the exact kernel version returned by:

```bash
uname -r
```

For the successful Unraid 7.3.1 / kernel 6.18.33 build documented below, the container image used was:

```text
ghcr.io/ich777/unraid_kernel:gcc_14.2.0
```

## Background
The Fusion-io ioDrive2 was originally restored to service under Unraid 7.2.x (kernel `6.12.85-Unraid`).

A custom-built `iomemory-vsl` kernel module was compiled specifically for:

```text
6.12.85-Unraid
```

The module loaded successfully and the device was used as high-performance storage for:

```text
/mnt/fusionio/opensearch
/mnt/fusionio/graylog-journal
```

The card performed normally.

## Incident

**Date:** June 2026

Unraid was upgraded from:

```text
7.2.x
Kernel 6.12.85-Unraid
```

to:

```text
7.3.1
Kernel 6.18.33-Unraid
```

Immediately following the upgrade:

- FusionIO volume disappeared
- OpenSearch failed
- Graylog failed

The mount point:

```text
/mnt/fusionio
```

still existed but the actual FusionIO device did not attach.

OpenSearch storage had been configured under:

```text
/mnt/fusionio/opensearch
```

Because the FusionIO volume was absent, OpenSearch attempted to use an empty directory instead.

Result:

- OpenSearch startup failures
- Graylog unavailable
- Log collection interrupted

## Root Cause

The failure was **not** caused by:

- FusionIO hardware
- EXT4 filesystem corruption
- OpenSearch corruption
- Graylog corruption
- Docker configuration

The failure was caused by:

> **Kernel module incompatibility**

The existing module:

```text
iomemory-vsl-unraid-6.12.85.ko
```

contained:

```text
vermagic = 6.12.85-Unraid
```

and therefore could not load on:

```text
6.18.33-Unraid
```

Without a compatible module, `iomemory_vsl` never loaded and `/dev/fioa` was never created.

## Investigation

Initial investigation confirmed:

- PCI device visible
- Device detected on PCI bus
- Firmware readable

PCI ID:

```text
1aed:2001
```

The card was therefore functional.

Existing project files located:

```text
/boot/config/fusionio/
```

Source tree located:

```text
/mnt/cache/appdata/unraid_kernel/iomemory-vsl
```

Git repository:

```text
https://github.com/RemixVSL/iomemory-vsl
```

Existing build:

```text
iomemory-vsl-unraid-6.12.85.ko
```

No matching build existed for:

```text
6.18.33-Unraid
```

## Recovery

Kernel build environment obtained using:

```text
https://github.com/ich777/unraid_kernel
```

Container image:

```text
ghcr.io/ich777/unraid_kernel:gcc_14.2.0
```

This container downloads and prepares the complete Unraid kernel source tree.

Within the container:

```text
/usr/src/linux-6.18.33-Unraid
```

contains the full kernel build environment.

The RemixVSL driver source was copied into the container and rebuilt against:

```text
6.18.33-Unraid
```

Successful build produced:

```text
iomemory-vsl.ko
```

Module verification:

```bash
modinfo iomemory-vsl.ko
```

Result:

```text
vermagic = 6.18.33-Unraid
```

## Deployment

Production module:

```text
/boot/config/fusionio/iomemory-vsl-unraid-6.18.33.ko
```

Boot process configured in:

```text
/boot/config/go
```

Boot sequence:

1. Copy module
2. Run `depmod`
3. `modprobe iomemory_vsl`
4. Mount FusionIO volume

Current boot configuration:

```bash
mkdir -p /lib/modules/$(uname -r)/kernel/drivers/block/fusionio

cp /boot/config/fusionio/iomemory-vsl-unraid-6.18.33.ko \
   /lib/modules/$(uname -r)/kernel/drivers/block/fusionio/iomemory-vsl.ko

depmod -a

modprobe iomemory_vsl

mount UUID=78478395-6c59-467e-b438-53a8dfc947b8 /mnt/fusionio
```

## Validation

Successful validation indicators:

```bash
lsmod | grep iomemory
```

Expected:

```text
iomemory_vsl
```

Device:

```text
/dev/fioa
```

Filesystem:

```text
/mnt/fusionio
```

Driver version:

```text
6.18.33-cabf62f-3.2.16
```

Successful attach message:

```text
Attach succeeded
```

Successful mount:

```text
EXT4-fs (fioa): mounted filesystem
```

## Post-Recovery Status

OpenSearch storage restored to:

```text
/mnt/fusionio/opensearch
```

- Graylog operational
- OpenSearch operational
- FusionIO operational
- Automatic boot loading verified
- Automatic mounting verified
- Reboot persistence verified

## Future Unraid Upgrades

If Unraid upgrades to a new kernel version:

1. Check:

   ```bash
   uname -r
   ```

2. Verify:

   ```bash
   modinfo iomemory-vsl.ko
   ```

3. Compare `vermagic` values.

4. If the kernel version changed, rebuild the driver using:

   ```text
   ghcr.io/ich777/unraid_kernel
   ```

5. Produce:

   ```text
   iomemory-vsl-unraid-<kernel>.ko
   ```

6. Update:

   ```text
   /boot/config/go
   ```

7. Reboot and verify:

   ```text
   /dev/fioa
   /mnt/fusionio
   ```

> **Do not assume a previously compiled module will work on a newer kernel.**

## Final Status

Recovery completed successfully.

FusionIO card remains fully operational under:

```text
Unraid 7.3.1
Kernel 6.18.33-Unraid
```

**Date Completed:** 2026-06-05

## Historical Restoration Guide

The original restoration and native Unraid integration guide is preserved under `docs/` and documents the earlier `6.12.85-Unraid` build and initial integration process.

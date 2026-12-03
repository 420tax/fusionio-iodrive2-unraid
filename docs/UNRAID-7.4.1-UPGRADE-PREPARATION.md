# Preparing for Unraid 7.4.1 with a Fusion-io ioDrive2

**Prepared December 3, 2026.** Planning record. Upgrade target, downtime, and recovery window are pending approval.

## What happened last time

In June 2026, the move from Unraid 7.2.x (kernel `6.12.85-Unraid`) to 7.3.1 (kernel `6.18.33-Unraid`) left the ioDrive2 visible on PCI but without a compatible driver. `/mnt/fusionio` still existed, masking the missing device. OpenSearch attempted to start against an empty directory and Graylog lost service. Recovery required rebuilding RemixVSL against the exact Unraid kernel, installing the versioned module, and verifying device attachment, the ext4 mount, and reboot persistence. Use the documented June recovery as the build and troubleshooting reference. Recheck all paths, toolchain versions, and dependencies against the live server.

## Verified starting point

| Item | Evidence from December 3 |
|---|---|
| Unraid and kernel | WebGUI showed 7.3.1 with 7.4.1 offered. `uname -r` returned `6.18.33-Unraid`. |
| ioDrive2 | PCI ID `1aed:2001`, bound to the PCI driver `iodrive`. The loadable module is `iomemory_vsl`. |
| Mounted filesystem | `findmnt --mountpoint /mnt/fusionio` showed `/dev/fioa`, ext4, mounted read-write. |
| Boot loader | `/boot/config/go` copies the hardcoded `iomemory-vsl-unraid-6.18.33.ko` into the running kernel’s module tree, calls `modprobe iomemory_vsl`, and mounts by UUID. |
| Flash module inventory | The versioned 6.18.33 file reports `6.18.33-Unraid` vermagic. A 6.12.85 copy is present. The unversioned `iomemory-vsl.ko` reports Ubuntu `5.15.0-177-generic` vermagic. No 6.18.64 versioned file was found in the flash directory. Builder workspace remains unverified. |
| Other storage drivers | Intel SATA uses `ahci`, LSI SAS3008 uses `mpt3sas`, and NVMe drives use `nvme`. No Initio controller appeared. Only `zfs.conf` was listed under `/boot/config/modprobe.d/`. |

## Target and release risks

- [7.4.1](https://docs.unraid.net/unraid-os/release-notes/7.4.1/) and [7.3.6](https://docs.unraid.net/unraid-os/release-notes/7.3.6/) both target `6.18.64-Unraid`. Staying on 7.3 avoids the 7.4 feature changes and still requires preparing the target Fusion-io module. If 7.4.1 is selected, the current updater offers it directly from 7.3.1. An intermediate stop adds another validation pass.
- Review the cumulative changes since 7.3.1, including [7.3.2](https://docs.unraid.net/unraid-os/release-notes/7.3.2/) Docker VLAN fixes, [7.3.3](https://docs.unraid.net/unraid-os/release-notes/7.3.3/) Docker and user-share changes, [7.3.4](https://docs.unraid.net/unraid-os/release-notes/7.3.4/) security updates, and [7.4.0](https://docs.unraid.net/unraid-os/release-notes/7.4.0/) custom Docker network and Mover changes. 7.4.1 adds package security fixes and repairs a 7.4.0 File Manager deletion issue.
- Compare live controllers and options with the release notes. The observed drivers are outside the listed affected controller drivers. Review release-specific licensing guidance if the server uses TPM licensing and has shown changing GUIDs.
- Validate local WebGUI access, custom Docker networks and VLANs, and remote access separately. [Community reports](https://forums.unraid.net/topic/201416-741-broke-internet-rollback-not-fixing/) describe individual Docker networking and Tailscale issues. Use them to choose tests.
- Treat the Fedora transition as part of the separate [Unraid 8 work](https://unraid.net/blog/unraid-8-qa).

## Prepare before touching the driver or boot script

- [ ] Capture array and pool health, disk assignments, shares, the exact `VM_Backups` destination, Docker networks and static IPs, container templates, VM mappings, installed plugins, and LAN or console access.
- [ ] Confirm live consumers of `/mnt/fusionio`. Check OpenSearch and the Graylog journal first based on the June incident. Include VMs, Docker mounts and scripts. Record how to stop them and disable their autostart for an offline first boot.
- [ ] Verify an off-server boot-device backup with the working `go` file, versioned 6.18.33 module, flash configuration and templates. Verify data recovery coverage separately, including any service data on the ioDrive2.
- [ ] Preserve the builder definition, image tag or digest, driver source revision, workspace, build logs, and `DO_NOT_DELETE.txt` if present. The June recovery used [ich777/unraid_kernel](https://github.com/ich777/unraid_kernel) with `gcc_14.2.0` and [RemixVSL](https://github.com/RemixVSL/iomemory-vsl). Confirm the correct environment for the new kernel.
- [ ] Choose whether to build the module once before the OS upgrade or boot the final release with the ioDrive2 offline and build once afterward. The offline option depends on acceptable downtime for all consumers and a builder that works without the ioDrive2.
- [ ] Review the [vendor update and rollback guidance](https://docs.unraid.net/unraid-os/updating-unraid/) and confirm the maintenance window and rollback trigger. Defer ZFS feature upgrades to preserve rollback compatibility.

## Proposed first boot and recovery checks

1. If using the offline option, stop dependents, disable their autostart, and disable only the Fusion-io portion of the boot script before the upgrade reboot. Preserve the original script and module off-server. Prevent applications and scheduled jobs from writing into the bare mount directory.
2. Boot the selected release. Verify the running version and kernel, array and pool mounts, representative shares and backup paths, local WebGUI, ordinary containers and VM networking. Check logs before restoring dependent workloads.
3. Build or retrieve the module for the exact running kernel. Record source revision, toolchain, output filename, checksum and `modinfo -F vermagic /path/to/module.ko`. Keep versioned module copies. A future loader should select by running kernel, stop its Fusion-io steps on a mismatch or load failure, and leave dependent workloads stopped until mount verification.
4. Verify `lspci -nnk`, `lsmod`, driver attach logs, `/dev/fioa`, and `findmnt --mountpoint /mnt/fusionio`. Confirm the backing device, filesystem UUID and expected content before starting OpenSearch, then Graylog if they remain dependent. Validate index continuity and new log ingestion. Verify reboot persistence during the maintenance window.
5. If the host fails baseline checks or Fusion-io-dependent downtime exceeds the agreed window, use the documented OS rollback and restore the saved boot configuration as needed. Confirm 7.3.1, kernel 6.18.33, the matched module, the real mount, and dependent service health.

## Recovery references

- [NUMBERS-UNRAID operations repository](https://github.com/420tax/NUMBERS-UNRAID) and its [standing upgrade checklist](https://github.com/420tax/NUMBERS-UNRAID/blob/main/migration/FUSIONIO-UPGRADE-CHECKLIST.md). The operations repository may require account access.
- [June recovery README](../readme.md) in this repository, including the original build environment and validation evidence.

# LVM, RAID and Swap

**Prerequisites:** [Disks, Partitions and Filesystems](01-disks-partitions-and-filesystems.md), [Mounts, Space and Filesystem Maintenance](02-mounts-space-and-filesystem-maintenance.md) and [Processes and Monitoring](../04-users-processes-and-software/04-processes-and-monitoring.md)  
**Estimated time:** 22 minutes

## 1. Learning Objective

Understand the purpose of Logical Volume Management (LVM), common RAID layouts and swap space, and inspect their state without changing storage.

## 2. Concept

LVM, RAID and swap solve different problems.

### Logical Volume Management (LVM)

LVM adds a flexible layer between physical storage and filesystems.

| LVM term | Meaning |
|---|---|
| Physical Volume (PV) | A disk or partition prepared for LVM. |
| Volume Group (VG) | A pool of storage made from one or more physical volumes. |
| Logical Volume (LV) | A virtual block device allocated from a volume group; a filesystem can be created on it. |

The relationship is:

~~~text
Disk or partition → Physical Volume → Volume Group → Logical Volume → Filesystem
~~~

LVM can make it easier to allocate or extend storage without being restricted to one physically contiguous partition. It does not replace backups.

### RAID

**RAID (Redundant Array of Independent Disks)** combines multiple disks into a logical storage arrangement. Different levels optimize for capacity, performance or redundancy.

| RAID level | Basic layout | Main trade-off |
|---|---|---|
| RAID 0 | Data striped across disks. | Uses combined capacity and can improve throughput, but has no disk-failure redundancy. |
| RAID 1 | Data mirrored across disks. | Can survive a disk failure in a mirror, but usable capacity is reduced. |
| RAID 5 | Striping with distributed parity. | Can tolerate one disk failure; rebuilds and write behavior require care. |
| RAID 6 | Striping with double distributed parity. | Can tolerate two disk failures, with more parity overhead. |
| RAID 10 | Mirrored sets striped together. | Combines mirroring and striping; needs multiple disks and has capacity overhead. |

RAID is not a backup. It does not protect against accidental deletion, ransomware, corruption replicated across the array, theft or site loss.

### Swap

Swap is disk-backed space Linux can use for memory management. It may be a partition or a file. It can provide room for less-active memory pages and is involved in hibernation on systems configured for it.

Swap is much slower than RAM on typical storage devices. Adding swap does not make a machine equivalent to having more physical memory.

## 3. How It Works

LVM presents logical volumes to the operating system as block devices. A filesystem can be created on an LV and mounted just like a filesystem on a normal partition.

RAID arranges data across disks according to its selected layout. Mirroring stores copies; parity layouts store information that can be used to reconstruct data after a supported disk failure. Actual fault tolerance depends on the RAID level, number of disks, implementation and failure pattern.

Swap is activated by the operating system and can be inspected separately from ordinary mounted filesystems.

The concepts are independent: an LVM logical volume might sit on top of a RAID device, and a filesystem might be created on the resulting volume. Real storage stacks can have multiple layers.

## 4. Commands / Examples

All commands below inspect existing configuration. They do not create or resize volumes.

### Inspect LVM

~~~bash
sudo pvs
sudo vgs
sudo lvs
~~~

These commands report physical volumes, volume groups and logical volumes. If LVM is not installed or configured, there may be no output or the commands may be unavailable.

### Inspect software RAID

~~~bash
cat /proc/mdstat
~~~

If the system uses Linux software RAID and `mdadm` is installed, you may inspect a specific array:

~~~bash
sudo mdadm --detail /dev/md0
~~~

Replace `/dev/md0` only with an array device that you have positively identified. Do not run this example blindly.

### Inspect swap

~~~bash
swapon --show
free -h
~~~

- `swapon --show` lists active swap areas.
- `free -h` displays memory and swap totals and usage.

| Command | What it shows |
|---|---|
| `pvs` | LVM physical volumes. |
| `vgs` | LVM volume groups and free space. |
| `lvs` | LVM logical volumes. |
| `cat /proc/mdstat` | Linux software RAID status, where applicable. |
| `mdadm --detail` | Details for a selected md RAID device. |
| `swapon --show` | Active swap areas. |
| `free -h` | RAM and swap usage summary. |

Commands such as `pvcreate`, `vgcreate`, `lvcreate`, `lvremove`, `mdadm --create` and `mkswap` alter storage metadata or data. Do not run them on your working machine as an experiment. Hands-on creation belongs in a disposable VM with extra virtual disks and a recovery plan.

## 5. Try It Yourself

On your Linux machine, run:

1. `lsblk -f` to see the storage layout.
2. `sudo pvs`, `sudo vgs` and `sudo lvs` if LVM tools are available.
3. `cat /proc/mdstat` to check for software RAID.
4. `swapon --show` to identify active swap.
5. `free -h` to compare RAM and swap.

For each command, write “present”, “not configured” or “tool unavailable”. A machine without LVM or RAID is normal; do not create them just to make the commands show output.

## 6. Mini Challenge

A team wants to combine two disks because one filesystem is running out of space. Another team wants to keep working if one disk fails. A developer wants to understand why a system has swap.

For each request, explain whether LVM, RAID or swap is relevant. State why RAID alone is not a backup.

## 7. Quick Recap

- LVM uses PVs, VGs and LVs to provide flexible storage allocation.
- RAID combines disks for capacity, performance and/or redundancy depending on its level.
- RAID 0 has no redundancy; mirror and parity levels have different failure tolerance.
- RAID does not replace independent backups.
- Swap is disk-backed memory-management space, not a replacement for RAM.
- Use inspection commands before considering any storage modification.

## 8. Next Step

Continue to [Services and systemd](04-services-and-systemd.md). You now understand the storage objects that system services may rely on.

## 9. References

- [Ubuntu Server — About Logical Volume Management](https://ubuntu.com/server/docs/about-logical-volume-management-lvm/)
- [Ubuntu Server — Manage logical volumes](https://ubuntu.com/server/docs/how-to/storage/manage-logical-volumes/)
- [Linux kernel — Multiple devices (RAID) documentation](https://docs.kernel.org/admin-guide/md.html)
- [mdadm manual](https://man7.org/linux/man-pages/man8/mdadm.8.html)
- [swapon manual](https://man7.org/linux/man-pages/man8/swapon.8.html)

# Disks, Partitions and Filesystems

**Prerequisites:** [Filesystem and Navigation](../02-command-line-and-filesystem/03-filesystem-and-navigation.md) and [File Types and Reading Content](../03-files-and-text-processing/01-file-types-and-reading-content.md)  
**Estimated time:** 18 minutes

## 1. Learning Objective

Understand how Linux represents storage devices, partitions and filesystems, and inspect the storage attached to a Linux machine without changing it.

## 2. Concept

Storage has several layers. Learn the difference before using disk-management commands.

| Term | Meaning |
|---|---|
| Block device | A device that stores data in addressable blocks, such as an SSD, hard disk, virtual disk or partition. |
| Disk | A physical or virtual storage device presented to Linux. |
| Partition | A defined region of a disk. A partition table records how a disk is divided. |
| Partition table | Metadata describing partitions. Common formats are GPT and the older MBR. |
| Filesystem | A structure created on a storage device or volume to organize files and directories, such as ext4, XFS or Btrfs. |
| Mount point | A directory where Linux makes a filesystem available in the directory tree. |

A disk can contain one or more partitions. A filesystem may be created on a partition, a logical volume or another block device. Linux then mounts that filesystem at a directory.

An example layout:

~~~text
Disk: /dev/sda
 ├─ Partition: /dev/sda1  → EFI system partition
 └─ Partition: /dev/sda2  → Linux filesystem
~~~

Your actual layout may be different. Virtual machines, NVMe drives, encrypted disks and LVM can use other names and layers.

Common filesystem examples:

- **ext4:** A widely used general-purpose Linux filesystem.
- **XFS:** A journaling filesystem commonly used on servers and larger filesystems.
- **Btrfs:** A copy-on-write filesystem with features such as snapshots.
- **FAT32 / exFAT:** Commonly used for removable storage and cross-platform exchange.
- **NTFS:** Commonly used by Windows; Linux support is available.

A partition is not the same thing as a filesystem. A partition is a region of a disk; a filesystem is the structure used to store files within a device or volume.

## 3. How It Works

When Linux detects a storage device, it exposes it as a block device, usually under `/dev`. The kernel and user-space tools discover device information. A device may contain a partition table, and individual partitions appear as separate block devices.

A filesystem is created on a suitable device or volume. Creating a filesystem is often called **formatting**. Formatting writes filesystem metadata and can destroy existing data on the target.

After a filesystem exists, it can be mounted into the Linux directory tree. This is why you normally navigate to folders such as `/home` or `/var` rather than switching between drive letters.

Do not assume that every detected device is safe to format. It may contain the operating system, user files, swap, encryption metadata or another important filesystem.

## 4. Commands / Examples

These are inspection commands. They do not create partitions or format disks.

List block devices in a tree:

~~~bash
lsblk
~~~

Show filesystems, labels, UUIDs and mount points:

~~~bash
lsblk -f
~~~

Show device types and sizes in a concise layout:

~~~bash
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS
~~~

List partition tables and partitions (read-only listing):

~~~bash
sudo fdisk -l
~~~

Inspect filesystem identifiers:

~~~bash
sudo blkid
~~~

Read the kernel's partition summary:

~~~bash
cat /proc/partitions
~~~

| Command | What it helps you inspect |
|---|---|
| `lsblk` | Disks, partitions and their parent-child relationships. |
| `lsblk -f` | Filesystem type, label, UUID and mount point. |
| `fdisk -l` | Disk partition tables and partition sizes. |
| `blkid` | Filesystem and partition identifiers. |
| `cat /proc/partitions` | Kernel's view of detected block devices and partitions. |

**Do not run these disk-changing commands as practice on your normal system:** `fdisk` without list mode, `parted` in interactive mode, `mkfs`, `wipefs`, or commands that write partition tables. They can make data inaccessible or permanently erase it.

## 5. Try It Yourself

On your Linux lab machine, run:

1. `lsblk`
2. `lsblk -f`
3. `lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS`
4. `sudo fdisk -l`, if you have permission.

Find one disk and identify:

- Its device name.
- Its size.
- Whether it contains partitions.
- The filesystem type on one partition, if shown.
- The mount point, if it is mounted.

Do not share disk serial numbers or other identifiers publicly. Do not format, repartition or erase anything.

## 6. Mini Challenge

A machine shows one disk, three partitions and two mounted filesystems.

Explain why the number of partitions, filesystems and mount points does not always have to be the same. Use the terms **disk**, **partition**, **filesystem** and **mount point** correctly.

## 7. Quick Recap

- A disk is a physical or virtual storage device.
- A partition is a region described by a partition table.
- A filesystem organizes data into files and directories.
- A mount point is where Linux exposes a filesystem in its directory tree.
- ext4, XFS, Btrfs, FAT32, exFAT and NTFS are filesystem examples.
- `lsblk`, `fdisk -l` and `blkid` help inspect storage.
- Formatting and partition changes can destroy data.

## 8. Next Step

Continue to [Mounts, Space and Filesystem Maintenance](02-mounts-space-and-filesystem-maintenance.md). You now know what a filesystem is and why it needs a mount point.

## 9. References

- [Ubuntu Server — Storage](https://ubuntu.com/server/docs/how-to/storage/)
- [lsblk manual](https://man7.org/linux/man-pages/man8/lsblk.8.html)
- [blkid manual](https://man7.org/linux/man-pages/man8/blkid.8.html)
- [fdisk manual](https://man7.org/linux/man-pages/man8/fdisk.8.html)

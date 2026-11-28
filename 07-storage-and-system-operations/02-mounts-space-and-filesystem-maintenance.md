# Mounts, Space and Filesystem Maintenance

**Prerequisites:** [Disks, Partitions and Filesystems](01-disks-partitions-and-filesystems.md), [Filesystem and Navigation](../02-command-line-and-filesystem/03-filesystem-and-navigation.md) and [File and Directory Operations](../02-command-line-and-filesystem/04-file-and-directory-operations.md)  
**Estimated time:** 20 minutes

## 1. Learning Objective

Inspect mounted filesystems, understand persistent mount configuration, check disk usage and recognize safe maintenance practices.

## 2. Concept

Linux makes filesystems available by **mounting** them at directories called mount points.

For example, a separate data filesystem might be mounted at `/data`. Users and applications access its contents through that directory.

There are two useful kinds of storage information:

- **Filesystem capacity:** How much space is available inside a mounted filesystem.
- **Directory usage:** How much space a directory and its contents consume.

These are not the same measurement. A directory can be large, while the containing filesystem may still have room. Conversely, a filesystem can be nearly full even when one directory appears small.

Linux commonly uses `/etc/fstab` to describe filesystems that should be mounted automatically. Entries can identify a filesystem by UUID or label rather than a device name. UUIDs are generally safer than relying on names such as `/dev/sdb1`, which can change when devices are detected in a different order.

## 3. How It Works

Mounting connects a filesystem to a directory in the existing Linux directory tree. The mount point should exist before mounting. If it already contains files, those files are hidden while another filesystem is mounted over that directory; they are not deleted by the mount itself.

A temporary mount usually lasts until it is unmounted or the system restarts. An `/etc/fstab` entry describes a persistent mount configuration that the system can use during startup or when `mount -a` is run.

An fstab line has six fields:

1. Device, UUID or label.
2. Mount point.
3. Filesystem type.
4. Mount options.
5. Dump field.
6. Filesystem check order.

Incorrect persistent mount configuration can cause boot or maintenance problems. Inspect and validate an entry before relying on it.

## 4. Commands / Examples

### Inspect mounted filesystems

~~~bash
findmnt
findmnt --target /
lsblk -f
~~~

### Check filesystem capacity

~~~bash
df -hT
df -hT "$HOME"
~~~

- `df` reports space for mounted filesystems.
- `-h` uses human-readable units.
- `-T` displays filesystem types.

### Check directory usage

~~~bash
du -sh "$HOME"
du -h --max-depth=1 "$HOME" | sort -h
~~~

The second command shows the sizes of immediate subdirectories and sorts them by size. Access permissions may prevent inspection of some directories.

### Inspect persistent mount configuration

~~~bash
cat /etc/fstab
~~~

Look for entries that use `UUID=...` or `LABEL=...`. Do not copy another machine's UUID into your own configuration.

Validate the existing fstab syntax without mounting everything:

~~~bash
sudo findmnt --verify --verbose
~~~

### Understand temporary mounting (syntax only)

The general form is:

~~~bash
sudo mount DEVICE MOUNT_POINT
sudo umount MOUNT_POINT
~~~

These commands change the active mount state. Do not substitute a device name from your own machine unless you know exactly what it contains and are working in an isolated lab. Unmounting a filesystem that is in use can fail; do not force it just to make an error disappear.

| Command | Purpose |
|---|---|
| `findmnt` | Lists mounted filesystems and mount relationships. |
| `df -hT` | Shows available and used space by filesystem. |
| `du -sh PATH` | Summarizes space used by a directory. |
| `cat /etc/fstab` | Displays persistent filesystem mount entries. |
| `findmnt --verify` | Checks fstab entries for errors. |
| `mount` / `umount` | Mounts or detaches a filesystem. |

Filesystem repair tools such as `fsck` must be used with the correct filesystem-specific guidance. A filesystem check or repair should normally be performed while the filesystem is unmounted; never experiment on the active root filesystem.

## 5. Try It Yourself

Complete these read-only checks:

1. Run `findmnt --target /` and identify the filesystem backing the root directory.
2. Run `df -hT` and note the available space on the root filesystem.
3. Run `du -sh "$HOME"`.
4. Run `du -h --max-depth=1 "$HOME" | sort -h` and identify your largest home subdirectory.
5. Read `/etc/fstab` and identify whether it contains UUID-based entries.
6. Run `sudo findmnt --verify --verbose` if you have administrator access.

Do not edit fstab or mount/unmount a real disk for this exercise.

## 6. Mini Challenge

A server reports that its root filesystem is almost full.

Describe how you would distinguish between:

- A filesystem with little free capacity.
- A large directory consuming space.
- An additional filesystem mounted at a separate directory.

Name the commands you would use and explain what each result tells you.

## 7. Quick Recap

- Mount points connect filesystems to the directory tree.
- `findmnt` shows mount relationships.
- `df` reports filesystem capacity; `du` reports directory usage.
- `/etc/fstab` describes persistent mounts.
- UUIDs and labels are safer identifiers than assuming a device name will never change.
- Validate persistent mount entries before using them.
- Do not repair a mounted filesystem or experiment with the active root disk.

## 8. Next Step

Continue to [LVM, RAID and Swap](03-lvm-raid-and-swap.md). You will learn how Linux can abstract storage, arrange disks for different goals and use swap space.

## 9. References

- [Ubuntu Server — Storage](https://ubuntu.com/server/docs/how-to/storage/)
- [fstab manual](https://man7.org/linux/man-pages/man5/fstab.5.html)
- [findmnt manual](https://man7.org/linux/man-pages/man8/findmnt.8.html)
- [mount manual](https://man7.org/linux/man-pages/man8/mount.8.html)
- [umount manual](https://man7.org/linux/man-pages/man8/umount.8.html)

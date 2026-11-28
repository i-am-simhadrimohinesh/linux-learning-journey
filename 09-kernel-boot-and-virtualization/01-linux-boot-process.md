# Linux Boot Process

**Prerequisites:** [Services and systemd](../07-storage-and-system-operations/04-services-and-systemd.md), [systemd Units and Timers](../07-storage-and-system-operations/05-systemd-units-and-timers.md), [Disks, Partitions and Filesystems](../07-storage-and-system-operations/01-disks-partitions-and-filesystems.md) and [Linux Troubleshooting](../08-security-and-troubleshooting/07-linux-troubleshooting.md)  
**Estimated time:** 22 minutes

## 1. Learning Objective

Understand the main stages of a Linux startup, from firmware and the bootloader to the kernel, initramfs, root filesystem and systemd.

## 2. Concept

The **boot process** is the sequence that takes a powered-on computer to a usable operating system.

The major components are:

| Component | Role |
|---|---|
| Firmware (BIOS/UEFI) | Initializes hardware and selects a boot device or boot entry. |
| Bootloader | Loads the selected kernel and supporting boot files. GRUB is common on Ubuntu installations. |
| Kernel | Initializes core operating-system facilities, discovers hardware and prepares to run the system. |
| initramfs | A temporary early userspace environment that helps the kernel locate and mount the real root filesystem. |
| Root filesystem | The main Linux filesystem containing system programs, configuration and libraries. |
| Init/system manager | The first userspace process, commonly systemd, which starts and supervises system services. |

Not every Linux installation uses exactly the same bootloader or system manager. This lesson follows a common Ubuntu system using UEFI, GRUB and systemd.

## 3. How It Works

A simplified sequence:

~~~text
Power on
   ↓
BIOS / UEFI firmware
   ↓
Boot entry / bootloader (often GRUB)
   ↓
Linux kernel + initramfs loaded
   ↓
Kernel initializes and starts early userspace
   ↓
initramfs locates and mounts the real root filesystem
   ↓
Control passes to the installed system manager (often systemd)
   ↓
Filesystems, devices and services start
   ↓
Default target / login is reached
~~~

In more detail:

1. **Firmware:** Initializes enough hardware to select and start a boot entry. UEFI systems use boot entries and an EFI System Partition; older systems may use BIOS boot mechanisms.
2. **Bootloader:** Presents available operating-system or kernel entries and loads the chosen kernel and initramfs into memory.
3. **Kernel initialization:** The kernel initializes memory management, CPU handling, device drivers and other core facilities.
4. **Early userspace:** The initramfs supplies tools and drivers needed to find the real root filesystem. It may also unlock encrypted storage or assemble storage layers.
5. **Root handover:** Once the real root filesystem is ready, startup continues using the installed system.
6. **systemd:** systemd starts the required units according to dependencies and the selected target. Some services can start in parallel.
7. **Ready state:** The system reaches its configured default target, such as a multi-user command-line environment or graphical login.

A **target** is a systemd unit that groups other units to represent a desired system state. It is not a separate bootloader stage.

## 4. Commands / Examples

These commands inspect your current boot and system state. They do not change boot configuration.

Show kernel version:

~~~bash
uname -r
~~~

Inspect the kernel command line:

~~~bash
cat /proc/cmdline
~~~

Check the current default systemd target:

~~~bash
systemctl get-default
~~~

List failed units from the current boot:

~~~bash
systemctl --failed
~~~

Review time spent during startup:

~~~bash
systemd-analyze time
~~~

Inspect the critical startup chain:

~~~bash
systemd-analyze critical-chain
~~~

Review kernel messages from the current boot:

~~~bash
journalctl -k -b --no-pager | tail -n 60
~~~

Inspect boot-related files (file names differ by distribution and firmware type):

~~~bash
ls -lah /boot
~~~

| Command | What it helps you inspect |
|---|---|
| `uname -r` | Running kernel version. |
| `cat /proc/cmdline` | Parameters passed to the running kernel. |
| `systemctl get-default` | Default systemd target. |
| `systemctl --failed` | Units that failed during the current system state. |
| `systemd-analyze time` | Startup timing summary. |
| `systemd-analyze critical-chain` | Units on the critical startup chain. |
| `journalctl -k -b` | Kernel messages from this boot. |

Do not edit GRUB configuration, change kernel parameters or regenerate initramfs as a beginner exercise. A mistake can prevent the system from booting.

## 5. Try It Yourself

On your Linux lab machine:

1. Run `uname -r` and record the running kernel version.
2. Inspect `/proc/cmdline`.
3. Run `systemctl get-default`.
4. Inspect failed units using `systemctl --failed`.
5. Run `systemd-analyze time` and `systemd-analyze critical-chain`.
6. Review recent kernel messages with `journalctl -k -b`.
7. Look at the contents of `/boot` without changing anything.

If your environment does not use systemd (for example, some containers), use a full Linux VM for the systemd-specific commands.

## 6. Mini Challenge

A Linux computer displays its bootloader menu, starts the kernel, but then reports that it cannot find or mount the root filesystem.

Which stages have already run? Which components might still be involved in locating the real root filesystem? Explain why the initramfs is useful before the main root filesystem is available.

## 7. Quick Recap

- Firmware initializes hardware and selects a boot entry.
- A bootloader loads the Linux kernel and often an initramfs.
- The kernel initializes core operating-system facilities.
- The initramfs helps locate and prepare the real root filesystem.
- The system manager, commonly systemd, starts services and reaches a target.
- systemd targets describe desired system states.
- Use logs and timing tools to inspect startup before changing boot settings.

## 8. Next Step

Continue to [Boot Recovery and Rescue](02-boot-recovery-and-rescue.md). You will learn the purpose of recovery modes and how to investigate a system that does not reach its normal target.

## 9. References

- [systemd — Bootup process](https://www.freedesktop.org/software/systemd/man/latest/bootup.html)
- [Debian Wiki — Boot process](https://wiki.debian.org/BootProcess)
- [systemd-analyze manual](https://www.freedesktop.org/software/systemd/man/latest/systemd-analyze.html)
- [journalctl manual](https://www.freedesktop.org/software/systemd/man/latest/journalctl.html)

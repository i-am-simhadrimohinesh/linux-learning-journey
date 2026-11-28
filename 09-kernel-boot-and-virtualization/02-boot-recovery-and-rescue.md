# Boot Recovery and Rescue

**Prerequisites:** [Linux Boot Process](01-linux-boot-process.md), [Mounts, Space and Filesystem Maintenance](../07-storage-and-system-operations/02-mounts-space-and-filesystem-maintenance.md), [Services and systemd](../07-storage-and-system-operations/04-services-and-systemd.md), [Logs and Log Management](../07-storage-and-system-operations/06-logs-and-log-management.md) and [Linux Troubleshooting](../08-security-and-troubleshooting/07-linux-troubleshooting.md)  
**Estimated time:** 22 minutes

## 1. Learning Objective

Understand common Linux recovery situations, distinguish normal, rescue and emergency modes and learn how to inspect boot failures safely in a virtual machine.

## 2. Concept

A system may fail to complete startup because of a missing boot file, unavailable root filesystem, incorrect mount configuration, broken service, damaged filesystem or invalid system configuration.

Recovery provides a limited environment in which an administrator can investigate and repair the cause.

Common recovery options include:

- **Previous kernel:** Booting an older installed kernel can help identify a regression introduced by a newer one.
- **Recovery menu:** Some distributions provide a boot menu with maintenance options.
- **Rescue mode:** Starts a reduced system environment for administrative maintenance.
- **Emergency mode:** Starts an even more minimal environment, often with fewer filesystems and services available.
- **Live environment:** Boots from separate installation or rescue media so the installed system can be inspected from outside it.

Recovery options vary by distribution, bootloader and system configuration.

## 3. How It Works

On a systemd-based Linux distribution, rescue and emergency are different targets:

| Mode | Purpose |
|---|---|
| Normal target | Starts the configured system services and login environment. |
| Rescue target | Provides a single-user maintenance environment with basic services and local filesystems as configured. |
| Emergency target | Provides a minimal environment for critical repair when normal startup cannot proceed. |

The exact services and mounts available depend on the system and its boot configuration. A recovery shell may not have network access or all normal filesystems available.

A typical investigation follows this order:

1. Record the exact error message and stage at which startup stops.
2. Determine whether the bootloader can load a kernel.
3. Check whether the root filesystem and required storage devices are detected.
4. Review recent configuration, kernel or package changes.
5. Inspect logs from the failed boot when available.
6. Make one controlled repair and verify a normal boot.

Do not assume a failed service caused the entire boot failure. A mount dependency or storage problem can prevent many later services from starting.

## 4. Commands / Examples

The following commands inspect the running system. They do not switch the machine into recovery mode.

Show the current default target:

~~~bash
systemctl get-default
~~~

List available target units:

~~~bash
systemctl list-units --type=target
~~~

Inspect failed units:

~~~bash
systemctl --failed
~~~

Review errors from the current boot:

~~~bash
journalctl -b -p err --no-pager
~~~

On a system that retains the previous boot journal, inspect errors from the previous boot:

~~~bash
journalctl -b -1 -p err --no-pager
~~~

The previous boot may not be available if persistent journal storage is not configured or the machine has not completed another boot.

Inspect root and boot mounts:

~~~bash
findmnt /
findmnt /boot
lsblk -f
~~~

Inspect the installed boot files without changing them:

~~~bash
ls -lah /boot
~~~

Check the default systemd targets relevant to recovery:

~~~bash
systemctl list-unit-files 'rescue.target' 'emergency.target'
~~~

### Recovery commands — understand, do not practise on your normal machine

The commands below change the active system state:

~~~bash
sudo systemctl isolate rescue.target
sudo systemctl isolate emergency.target
~~~

They are examples of how systemd can switch to recovery targets. Running them can stop services, close sessions and interrupt access. Do not run them on a working host, remote machine or your primary workstation. Use only a disposable VM with console access and a recovery snapshot.

Likewise, do not edit GRUB settings, run filesystem repair or rebuild initramfs unless you have identified the issue, confirmed the correct target device and followed the distribution's recovery instructions.

## 5. Try It Yourself

Use the normal running state of your lab VM:

1. Run `systemctl get-default`.
2. List target units with `systemctl list-units --type=target`.
3. Inspect failed units.
4. Review current-boot errors using `journalctl -b -p err`.
5. Inspect root and boot mount points using `findmnt`.
6. Review the storage layout with `lsblk -f`.
7. Write down which evidence you would collect before attempting a recovery.

Do not intentionally break boot configuration or switch into emergency mode to complete this exercise.

## 6. Mini Challenge

A Linux VM enters emergency mode after an administrator adds a new entry to `/etc/fstab`.

Explain why a mount configuration error can interrupt startup. Which read-only commands and logs would you inspect before editing the file? Why is it useful to take a VM snapshot before recovery work?

## 7. Quick Recap

- Recovery is used when normal startup or system operation fails.
- Rescue mode provides a limited maintenance environment.
- Emergency mode provides a more minimal recovery environment.
- A live environment can help inspect a system that cannot boot.
- Use boot, storage and system logs to identify the failure before repairing it.
- Recovery actions can stop services or disconnect users.
- Practise recovery only in a disposable VM with console access and a snapshot.

## 8. Next Step

Continue to [Kernel and Userspace Internals](03-kernel-and-userspace-internals.md). You now understand how the system starts and how to approach boot recovery; next you will look at the boundary between the kernel and user programs.

## 9. References

- [systemd — Bootup process and targets](https://www.freedesktop.org/software/systemd/man/latest/bootup.html)
- [systemd.special manual](https://www.freedesktop.org/software/systemd/man/latest/systemd.special.html)
- [systemctl manual](https://www.freedesktop.org/software/systemd/man/latest/systemctl.html)
- [Ubuntu Server — Troubleshooting](https://ubuntu.com/server/docs/)

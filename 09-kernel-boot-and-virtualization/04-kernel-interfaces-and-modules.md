# Kernel Interfaces and Modules

**Prerequisites:** [Kernel and Userspace Internals](03-kernel-and-userspace-internals.md), [Linux Boot Process](01-linux-boot-process.md), [Processes and Monitoring](../04-users-processes-and-software/04-processes-and-monitoring.md) and [Package Management](../04-users-processes-and-software/06-package-management.md)  
**Estimated time:** 22 minutes

## 1. Learning Objective

Understand the purposes of `/proc`, `/sys` and `/dev`, learn what kernel modules do and inspect kernel parameters using sysctl without changing them.

## 2. Concept

Linux exposes much of its kernel and device information through special filesystem interfaces.

| Interface | Purpose |
|---|---|
| `/proc` | Process information and many kernel/system details. |
| `/sys` | Structured device, driver, bus and kernel-object information exposed through sysfs. |
| `/dev` | Device nodes through which programs access devices and certain kernel interfaces. |

These are not ordinary directories containing static documents. They are interfaces provided by the kernel and related device-management components.

A **kernel module** is code that can be loaded into or removed from the running kernel. Modules commonly provide device drivers, filesystem support and other kernel functionality. Some functionality is built directly into the kernel and cannot be unloaded as a separate module.

**sysctl** is a mechanism for reading and, where supported, changing selected kernel parameters. Many values are exposed under `/proc/sys`. Some settings can affect networking, memory behavior or security, so changing them without understanding the effect can destabilize a system.

## 3. How It Works

### /proc

`/proc` is a pseudo-filesystem. It exposes information about processes and the running kernel. Numeric directories such as `/proc/1` represent process IDs; files such as `/proc/cpuinfo` and `/proc/meminfo` provide system information.

### /sys

`/sys` is sysfs. It organizes kernel device and driver objects, including their relationships. It can help show how a device is represented in the kernel.

### /dev

`/dev` contains device nodes used by programs to access devices. Examples include disks, terminals and random-number interfaces. Device names and permissions are managed by the system and may be dynamically created.

### Kernel modules

A module may be loaded during boot or when a device or feature is needed. The tools `lsmod`, `modinfo` and `modprobe` are associated with module inspection and management. Loading or removing a module can affect devices and kernel services.

### sysctl parameters

A parameter such as `kernel.hostname` can be queried with `sysctl`. Configuration can be supplied temporarily or persisted through system configuration files. This lesson focuses on inspection only.

## 4. Commands / Examples

### Inspect /proc

~~~bash
head -n 12 /proc/cpuinfo
cat /proc/meminfo | head
cat /proc/cmdline
ls /proc/1
~~~

### Inspect /sys

~~~bash
ls /sys
ls /sys/class
ls /sys/devices
~~~

These trees can be large. Browse a specific path rather than assuming every device has the same entries.

### Inspect /dev

~~~bash
ls -l /dev/null /dev/zero /dev/random
lsblk
~~~

The first command shows three common device interfaces. `lsblk` shows block devices using their storage relationships.

### Inspect loaded kernel modules

~~~bash
lsmod | head
~~~

Inspect metadata for a known module:

~~~bash
modinfo MODULE_NAME
~~~

Replace `MODULE_NAME` with an actual module shown by `lsmod`. The module may not have a separate metadata file if its functionality is built into the kernel.

### Read kernel parameters

~~~bash
sysctl kernel.hostname
sysctl vm.swappiness
~~~

You can also read the corresponding values (where exposed):

~~~bash
cat /proc/sys/kernel/hostname
cat /proc/sys/vm/swappiness
~~~

| Command | Purpose |
|---|---|
| `ls /proc` | Lists process and kernel information interfaces. |
| `ls /sys/class` | Lists device classes exposed through sysfs. |
| `ls -l /dev` | Inspects device nodes. |
| `lsmod` | Lists loaded kernel modules. |
| `modinfo` | Displays metadata for a kernel module. |
| `sysctl KEY` | Reads the current value of a kernel parameter. |

Do not run `modprobe`, `rmmod` or `sysctl -w` as part of this introductory practice. They can alter kernel behavior, disconnect devices or weaken security.

## 5. Try It Yourself

1. Inspect `/proc/cpuinfo` and `/proc/meminfo`.
2. Browse `/sys/class`.
3. Inspect `/dev/null` and `/dev/random`.
4. List loaded modules with `lsmod`.
5. Choose one listed module and inspect it with `modinfo`.
6. Read `kernel.hostname` and `vm.swappiness` with `sysctl`.
7. Identify which values describe a process, a device or a kernel setting.

## 6. Mini Challenge

A network interface is detected but is not behaving as expected.

Explain how you might use:

- `/sys/class/net` to inspect network interface objects.
- `/proc` to inspect relevant system information.
- `lsmod` to list currently loaded modules.
- `modinfo` to learn about a suspected driver.

Why should module removal or parameter changes come only after confirming the cause and having a recovery path?

## 7. Quick Recap

- `/proc` exposes process and kernel information.
- `/sys` exposes structured device and driver information.
- `/dev` contains device nodes.
- Kernel modules add functionality such as drivers and filesystems.
- `lsmod` and `modinfo` are inspection tools.
- sysctl reads and can change selected kernel parameters.
- Inspect first; avoid module or parameter changes without understanding their impact.

## 8. Next Step

Continue to [Virtualization and Hypervisors](05-virtualization-and-hypervisors.md). You now understand the kernel interfaces that help make hardware and isolated workloads visible to Linux.

## 9. References

- [Linux kernel — proc filesystem](https://docs.kernel.org/filesystems/proc.html)
- [Linux kernel — sysfs](https://docs.kernel.org/filesystems/sysfs.html)
- [Linux kernel — Driver model](https://docs.kernel.org/driver-api/driver-model/)
- [Linux kernel — Kernel parameters](https://docs.kernel.org/admin-guide/kernel-parameters.html)
- [sysctl manual](https://man7.org/linux/man-pages/man8/sysctl.8.html)
- [modinfo manual](https://man7.org/linux/man-pages/man8/modinfo.8.html)

# Virtualization and Hypervisors

**Prerequisites:** [Kernel and Userspace Internals](03-kernel-and-userspace-internals.md), [Kernel Interfaces and Modules](04-kernel-interfaces-and-modules.md), [System Monitoring](../08-security-and-troubleshooting/05-system-monitoring.md), [Disks, Partitions and Filesystems](../07-storage-and-system-operations/01-disks-partitions-and-filesystems.md) and [Networking Fundamentals](../06-networking-and-remote-access/01-networking-fundamentals.md)  
**Estimated time:** 22 minutes

## 1. Learning Objective

Understand virtual machines, hypervisors, virtual hardware and the role of KVM/QEMU, and identify whether your Linux system is running on virtualized hardware.

## 2. Concept

**Virtualization** allows one physical computer to host one or more virtual machines (VMs). A VM behaves like a separate computer with virtual CPU, memory, storage and network devices.

The physical machine is the **host**. A virtual machine running on it is a **guest**. The software layer that creates and manages VMs is called a **hypervisor**.

Two broad hypervisor categories:

- **Type 1 (bare-metal):** Runs directly on the host hardware and manages guest machines.
- **Type 2 (hosted):** Runs as an application on an existing host operating system.

The boundary is a useful introduction; real platforms can combine host operating-system components and hypervisor services in different ways.

A VM normally has its own guest operating system and kernel. This is different from a normal application container, which shares the host's Linux kernel.

## 3. How It Works

The hypervisor presents virtual hardware to each guest:

- Virtual CPUs are scheduled onto physical processor resources.
- Virtual memory is backed by host memory.
- Virtual disks map to files, logical volumes or physical storage.
- Virtual network interfaces connect to virtual switches, bridges or other network modes.

On Linux, **KVM (Kernel-based Virtual Machine)** provides kernel support for hardware-assisted virtualization. A userspace virtualization process such as QEMU provides the VM device model and runs the guest. **libvirt** is a management interface commonly used to define and operate virtual machines.

KVM uses hardware virtualization features supported by the CPU and firmware. Availability depends on hardware, firmware settings, kernel support and the environment in which Linux is running. A VM may not expose nested virtualization to its guest.

Virtualization can improve isolation and resource utilization, but it does not remove the need for security updates, access control, backups and monitoring on both the host and guest.

## 4. Commands / Examples

### Identify whether Linux is running in a VM or container

~~~bash
systemd-detect-virt
systemd-detect-virt --vm
systemd-detect-virt --container
~~~

The command may report a virtualization type or indicate that it cannot detect one. Detection is not guaranteed for every environment.

### Inspect CPU virtualization flags (x86 systems)

~~~bash
grep -m1 -oE 'vmx|svm' /proc/cpuinfo
~~~

- `vmx` is associated with Intel VT-x.
- `svm` is associated with AMD-V.

No output may mean the CPU does not expose the flag, the feature is disabled or it is not passed through by the current hypervisor. This check is for x86-family systems.

### Inspect CPU and memory resources

~~~bash
lscpu
free -h
~~~

These commands help you see the resources available to the current Linux environment. In a VM, the guest sees the resources assigned to it, not necessarily all host resources.

### Inspect KVM modules (if available)

~~~bash
lsmod | grep '^kvm'
~~~

If KVM is in use and visible to the system, KVM-related modules may be listed. An empty result does not alone prove that virtualization is unsupported.

### Inspect libvirt VMs (if libvirt is installed and accessible)

~~~bash
virsh list --all
~~~

This lists VMs known to the libvirt connection you are querying. It may be unavailable if libvirt is not installed or your account lacks permission.

| Command | Purpose |
|---|---|
| `systemd-detect-virt` | Attempts to detect a VM or container environment. |
| `lscpu` | Shows processor topology and exposed CPU features. |
| `free -h` | Shows memory available to the current environment. |
| `lsmod` | Lists loaded modules, including KVM modules when loaded. |
| `virsh list --all` | Lists libvirt-managed VMs when available. |

## 5. Try It Yourself

On your Linux lab system:

1. Run `systemd-detect-virt`.
2. Run `systemd-detect-virt --vm` and `systemd-detect-virt --container`.
3. Inspect CPU information with `lscpu`.
4. On an x86 system, check for `vmx` or `svm` in `/proc/cpuinfo`.
5. Inspect whether KVM modules are loaded.
6. If libvirt is installed, list its VMs using `virsh list --all`.

Record which facts you can confirm and which remain unknown. Do not install a hypervisor or change firmware settings just to complete this inspection.

## 6. Mini Challenge

A team needs to run a Linux guest and a Windows guest on one physical server. Another team wants to package one application with its dependencies.

Which approach is a better starting point: a VM or a container? Explain how the guest kernel differs between the two approaches and identify one operational responsibility that remains on the host.

## 7. Quick Recap

- A VM behaves like a separate computer with virtual hardware.
- The host provides physical resources; a guest runs inside a VM.
- Hypervisors can be broadly described as Type 1 or Type 2.
- KVM provides kernel virtualization support; QEMU and libvirt commonly work with it.
- Guests receive assigned CPU, memory, storage and network resources.
- A VM normally runs its own operating-system kernel.
- Virtualization does not replace host security or backups.

## 8. Next Step

Continue to [Containers and Linux Isolation](06-containers-and-linux-isolation.md). You will compare VMs with containers and learn the Linux kernel mechanisms used to isolate workloads.

## 9. References

- [Ubuntu Server — Libvirt](https://ubuntu.com/server/docs/how-to/virtualisation/libvirt/)
- [Debian Handbook — Virtualization and KVM](https://www.debian.org/doc/manuals/debian-handbook/sect.virtualization.da.html)
- [Linux kernel — Virtualization support](https://docs.kernel.org/virt/)
- [systemd-detect-virt manual](https://www.freedesktop.org/software/systemd/man/latest/systemd-detect-virt.html)

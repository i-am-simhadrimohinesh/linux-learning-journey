# Kernel and Userspace Internals

**Prerequisites:** [Linux Boot Process](01-linux-boot-process.md), [Processes and Monitoring](../04-users-processes-and-software/04-processes-and-monitoring.md), [Signals, Jobs and Priority](../04-users-processes-and-software/05-signals-jobs-and-priority.md), [System Monitoring](../08-security-and-troubleshooting/05-system-monitoring.md) and [Linux Troubleshooting](../08-security-and-troubleshooting/07-linux-troubleshooting.md)  
**Estimated time:** 22 minutes

## 1. Learning Objective

Understand the responsibilities of the Linux kernel, what userspace means, how programs request kernel services and why the kernel/userspace boundary matters.

## 2. Concept

The **kernel** is the central part of the operating system. It manages shared hardware and system resources and provides controlled services to programs.

**Userspace** is the environment in which ordinary applications, shells, libraries, service processes and administrative tools run.

A useful high-level view:

~~~text
User
 ↓
Application / shell / service
 ↓
Libraries and system-call interface
 ↓
Linux kernel
 ↓
CPU, memory, storage, network and devices
~~~

Kernel responsibilities include:

- Scheduling processes and threads on CPUs.
- Managing virtual memory and physical memory.
- Providing filesystem and device access.
- Managing network protocols and interfaces.
- Enforcing process isolation and permissions.
- Exposing controlled interfaces to userspace programs.

A process does not normally access hardware directly. It requests services through system calls and kernel-managed interfaces.

## 3. How It Works

A **system call** is a controlled entry point through which a userspace program requests a kernel operation.

For example, when a program opens a file, it uses a library or system-call wrapper to request that the kernel open the path, check access and return a file descriptor. The program can then read from or write to that file through further system calls.

The CPU supports different privilege levels. On common architectures, applications run with restricted privileges, while the kernel executes with higher privileges. A system call transfers control through a defined interface so the kernel can validate the request and perform the operation.

A simplified file-read flow:

1. An application asks to open a file.
2. The request reaches the kernel through a system call.
3. The kernel resolves the path and checks access.
4. The kernel returns a file descriptor if successful.
5. The application requests data using that descriptor.
6. The kernel obtains the data through its filesystem and storage layers and returns it to the application.

The kernel is not the same as the entire Linux distribution. A distribution combines the kernel with system utilities, libraries, package management, service management and applications.

## 4. Commands / Examples

Inspect the running kernel version:

~~~bash
uname -r
uname -a
~~~

Inspect kernel build information:

~~~bash
cat /proc/version
~~~

Check the system manager process (PID 1 on a typical systemd-based installation):

~~~bash
ps -p 1 -o pid,comm,args
~~~

Inspect kernel messages:

~~~bash
dmesg | tail -n 30
~~~

Access may be restricted by system policy. Use `sudo dmesg` only where permitted.

Inspect a process's system-call activity if `strace` is installed:

~~~bash
strace -c ls "$HOME"
~~~

`strace` reports a summary of system calls made by the test command. It does not explain the entire kernel implementation. Run it only on a harmless command you control.

Inspect page size reported by the system:

~~~bash
getconf PAGESIZE
~~~

| Command | Purpose |
|---|---|
| `uname -r` | Running kernel release. |
| `cat /proc/version` | Kernel version/build information. |
| `ps -p 1` | Inspects the first userspace process. |
| `dmesg` | Displays kernel ring-buffer messages, subject to permissions. |
| `strace` | Observes system calls made by a process. |
| `getconf PAGESIZE` | Reports the memory page size. |

## 5. Try It Yourself

1. Record the kernel version with `uname -r`.
2. Inspect `/proc/version`.
3. Identify PID 1 using `ps -p 1 -o pid,comm,args`.
4. Read the last few kernel messages.
5. If `strace` is available, inspect the system calls made by `ls` in your home directory.
6. Explain which parts of the file-read process happen in userspace and which require kernel services.

## 6. Mini Challenge

A command-line application reads a file from disk and prints its contents.

Explain why the application needs the kernel even though it runs in userspace. Include the roles of the system call, file descriptor, filesystem and storage device.

## 7. Quick Recap

- The kernel manages CPU, memory, processes, filesystems, devices and networking.
- Userspace contains normal applications, libraries, shells and services.
- Programs request privileged operations through system calls.
- The kernel checks requests and mediates access to system resources.
- A Linux distribution contains much more than the Linux kernel.
- `uname`, `/proc/version`, `dmesg` and `strace` provide useful ways to inspect the boundary.

## 8. Next Step

Continue to [Kernel Interfaces and Modules](04-kernel-interfaces-and-modules.md). You will explore the virtual filesystems Linux exposes and learn how kernel modules extend kernel functionality.

## 9. References

- [Linux kernel documentation](https://docs.kernel.org/)
- [Linux man-pages — System calls](https://man7.org/linux/man-pages/man2/syscalls.2.html)
- [strace manual](https://man7.org/linux/man-pages/man1/strace.1.html)
- [proc filesystem manual](https://man7.org/linux/man-pages/man5/proc.5.html)

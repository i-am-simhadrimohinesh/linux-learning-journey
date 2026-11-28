# Linux Architecture and Core Components

**Prerequisites:** [Linux Distributions and Their Use Cases](03-linux-distributions-and-use-cases.md)  
**Estimated time:** 15 minutes

## 1. Learning Objective

Identify the main parts of a Linux system and understand, at a high level, how they fit together.

## 2. Concept

A Linux system is made of several cooperating parts. The **kernel** is the central component, but a usable Linux distribution includes much more than the kernel.

For this lesson, remember these components:

- **Hardware:** CPU, memory, storage, network adapters and other devices.
- **Kernel:** Manages hardware resources and provides core operating-system services.
- **System libraries:** Provide common functions that applications and system tools can use.
- **System utilities:** Programs used to inspect and manage the system.
- **Services:** Background programs that provide functions such as networking or scheduled work.
- **Applications:** Programs used by people or other software.

## 3. How It Works

A simplified view:

~~~text
       Users and Applications
                 |
     Applications and Utilities
                 |
        System Libraries
                 |
              Kernel
                 |
             Hardware
~~~

The kernel manages access to CPU time, memory, devices and other system resources. Applications use system interfaces and libraries to request services.

A distribution combines these parts and supplies its own defaults, tools and software choices.

You may also hear **user space** and **kernel space**:

- **Kernel space** is where the kernel executes its privileged core work.
- **User space** is where most applications, services and command-line tools run.

This is enough detail for now. Deeper kernel and userspace interactions come near the end of the journey.

## 4. Commands / Examples

No commands are required yet. The next lesson prepares the environment; the command-line level will introduce the tools used to inspect a running system.

**Example:** A web browser runs as an application in user space. When it needs network access, it uses operating-system interfaces; the kernel coordinates the relevant networking and hardware operations.

## 5. Try It Yourself

1. Place these items into the correct category: CPU, Linux kernel, a web browser, a system library and a background network service.
2. Explain the difference between the kernel and a Linux distribution.
3. Describe the simplified path between an application and hardware.

## 6. Mini Challenge

A Linux machine can run a web browser, store files and communicate over a network.

For each activity, name one or two system components that make it possible. Avoid going into low-level detail.

## 7. Quick Recap

- The kernel is the core of a Linux operating system.
- A complete distribution includes libraries, tools, services and applications.
- Most applications and services run in user space.
- The kernel coordinates access to hardware and core resources.

## 8. Next Step

Continue to [Prepare a Safe Linux Learning Lab](05-prepare-a-safe-linux-lab.md).

## 9. References

- [Linux Kernel Documentation](https://docs.kernel.org/)
- [The Linux Kernel Archives](https://www.kernel.org/)

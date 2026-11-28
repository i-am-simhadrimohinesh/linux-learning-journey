# Containers and Linux Isolation

**Prerequisites:** [Virtualization and Hypervisors](05-virtualization-and-hypervisors.md), [Kernel and Userspace Internals](03-kernel-and-userspace-internals.md), [Kernel Interfaces and Modules](04-kernel-interfaces-and-modules.md), [Processes and Monitoring](../04-users-processes-and-software/04-processes-and-monitoring.md), [Permissions and Ownership](../04-users-processes-and-software/03-permissions-and-ownership.md) and [Linux Security Foundations](../08-security-and-troubleshooting/01-linux-security-foundations.md)  
**Estimated time:** 24 minutes

## 1. Learning Objective

Understand how Linux containers differ from virtual machines and explain how namespaces and cgroups provide isolation and resource control.

## 2. Concept

A **container** packages an application and its required files so it can run in a controlled environment. Linux containers use kernel features to isolate processes and limit or account for resources.

A standard application container shares the host's Linux kernel. It does not boot a separate Linux kernel in the same way as a virtual machine.

| Area | Virtual machine | Linux container |
|---|---|---|
| Kernel | Normally has its own guest kernel. | Shares the host kernel. |
| Isolation | Uses a hypervisor and virtual hardware boundary. | Uses kernel namespaces and other controls. |
| Operating system | Can run a different guest OS supported by the hypervisor. | Standard Linux containers need a compatible host Linux kernel. |
| Resource use | Includes guest OS overhead and virtual hardware. | Often has less overhead because it shares the kernel. |
| Typical use | Full OS environments and stronger OS-level separation. | Packaging and running isolated applications or services. |

Containers are not automatically secure just because they are containers. Privileged containers, exposed host paths, dangerous capabilities and access to the container runtime can weaken isolation.

## 3. How It Works

Two important Linux kernel features are **namespaces** and **control groups (cgroups)**.

### Namespaces: separate views

Namespaces isolate the view of selected system resources. Common types include:

| Namespace | What it isolates |
|---|---|
| PID | Process ID view. |
| Network | Network interfaces, routes and sockets. |
| Mount | Filesystem mount view. |
| UTS | Hostname and domain-name view. |
| IPC | Inter-process communication resources. |
| User | User and group ID mappings and related privileges. |
| Cgroup | View of the cgroup hierarchy. |

A process inside a PID namespace can see a different process-ID view from the host. A network namespace can have separate interfaces and routes.

### Cgroups: resource accounting and limits

Control groups organize processes so the system can account for and control resources such as CPU, memory and I/O. A container runtime or service manager can place container processes in cgroups.

### Container runtimes

Tools such as Docker, Podman and containerd create and manage container workloads. They use kernel features and additional configuration for filesystem images, networking, resource limits and security settings.

A container image is a packaged template; a running container is an instance created from an image. A container is not a full VM and does not normally include its own independent kernel.

## 4. Commands / Examples

These examples inspect your current Linux environment. Container tools may not be installed.

### Inspect namespace identifiers

~~~bash
lsns
ls -l /proc/self/ns
~~~

The identifiers help show which namespaces the current processes are associated with. Your normal shell may share most namespaces with other host processes.

### Inspect cgroup membership

~~~bash
cat /proc/self/cgroup
systemd-cgls
~~~

The cgroup layout and command availability depend on the system and cgroup version.

### Check whether the current shell is in a container

~~~bash
systemd-detect-virt --container
~~~

Detection can vary by runtime and configuration. Do not treat one result as a full security assessment.

### Inspect Docker (if installed)

~~~bash
docker version
docker info
docker ps -a
~~~

### Inspect Podman (if installed)

~~~bash
podman info
podman ps -a
~~~

These commands inspect runtime information and existing containers. They do not create or delete containers.

| Command | Purpose |
|---|---|
| `lsns` | Lists namespaces and their associated processes. |
| `ls -l /proc/self/ns` | Shows namespace links for the current process. |
| `cat /proc/self/cgroup` | Shows the current process's cgroup membership. |
| `systemd-cgls` | Displays the cgroup hierarchy when systemd is available. |
| `docker ps -a` | Lists Docker containers. |
| `podman ps -a` | Lists Podman containers. |

A runtime may require administrator privileges or special permissions. Do not add your user to a privileged container-management group or run privileged containers just for practice. Access to the container runtime can grant powerful control over the host.

## 5. Try It Yourself

1. Run `systemd-detect-virt --container`.
2. Inspect namespace links using `ls -l /proc/self/ns`.
3. Read `/proc/self/cgroup`.
4. Run `lsns`.
5. If Docker or Podman is already installed and you are authorized to inspect it, list existing containers.
6. Compare the concepts of a namespace and a cgroup in your own words.

Do not run a privileged container, mount host directories into a container or change cgroup limits during this introductory exercise.

## 6. Mini Challenge

A team runs ten independent web services as containers on one Linux host.

Explain:

- Why those containers share the host kernel.
- How PID and network namespaces help separate their views.
- How cgroups can control resource use.
- Why access to the container runtime and host directories must be restricted.
- When a VM may be a more appropriate isolation boundary.

## 7. Quick Recap

- Standard Linux containers share the host kernel; VMs normally have guest kernels.
- Namespaces isolate views of processes, networking, mounts and other resources.
- Cgroups account for and control resource use.
- Container runtimes create and manage container workloads.
- Containers package applications; an image is a template and a container is a running instance.
- Privileged containers and runtime access can weaken host isolation.
- Containerization is not a substitute for security controls or a backup strategy.

## 8. Next Step

Continue to [Infrastructure Services Overview](07-infrastructure-services-overview.md). You will connect Linux administration concepts to common services such as DNS, web servers, reverse proxies, databases and file sharing.

## 9. References

- [Linux kernel — Namespaces](https://man7.org/linux/man-pages/man7/namespaces.7.html)
- [Linux kernel — Control Group v2](https://docs.kernel.org/admin-guide/cgroup-v2.html)
- [Docker — Engine security](https://docs.docker.com/engine/security/)
- [Ubuntu — What are containers?](https://ubuntu.com/containers/what-are-containers)
- [Incus — Containers and virtual machines](https://linuxcontainers.org/incus/docs/main/explanation/containers_and_vms/)

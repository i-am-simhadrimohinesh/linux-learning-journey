# Linux Learning Roadmap

A single prerequisite-based path from beginner foundations to advanced Linux fundamentals, with 54 focused lessons. Complete lessons in order unless a lesson explicitly says otherwise.

## How to use this roadmap

- Complete a lesson's prerequisites before starting it.
- Read the concept, run the examples and finish the exercises.
- Use the checkboxes to track progress.
- Do not skip a foundation because a later command looks familiar.
- Ubuntu LTS is the default lab environment; distribution differences are explained where relevant.
- Lessons are published progressively. A planned lesson link becomes active when that lesson is created.

## Learning sequence

1. Linux Foundations
2. Command Line and Filesystem
3. Files and Text Processing
4. Users, Processes and Software
5. Shell Scripting and Automation
6. Networking and Remote Access
7. Storage and System Operations
8. Security and Troubleshooting
9. Kernel, Boot and Virtualization

---

## Level 01 — Linux Foundations

**Goal:** Learn only the OS background needed to understand Linux, compare distributions and prepare a safe lab.

**Prerequisites:** None.

| Done | Lesson | What you will learn |
|---|---|---|
| [ ] | [01 — What Is an Operating System?](01-linux-foundations/01-what-is-an-operating-system.md) | A short explanation of an OS, why a computer needs one and its main responsibilities. No deep OS theory. |
| [ ] | [02 — What Is Linux and Why Use It?](01-linux-foundations/02-what-is-linux-and-why-use-it.md) | What Linux refers to, where it is used, reasons to choose it and practical trade-offs versus other operating systems. |
| [ ] | [03 — Linux Distributions and Their Use Cases](01-linux-foundations/03-linux-distributions-and-use-cases.md) | What a distribution is, how distributions differ, common choices, release models and typical use cases. |
| [ ] | [04 — Linux Architecture and Core Components](01-linux-foundations/04-linux-architecture-and-core-components.md) | Hardware, kernel, user space, libraries, utilities, services and applications at a high level. |
| [ ] | [05 — Prepare a Safe Linux Learning Lab](01-linux-foundations/05-prepare-a-safe-linux-lab.md) | Choose WSL, a VM, a spare machine or a browser lab; prepare a safe place to practise. |

**Dependency chain:** The OS introduction comes first. The Linux overview builds on it; distributions build on the meaning of Linux; architecture explains what a Linux system contains; environment setup follows once the learner understands the choices.

**Distribution comparison planned for Lesson 03:**

| Distribution | What it is | Common reason to choose it |
|---|---|---|
| Ubuntu | Debian-based, general-purpose distribution with desktop and server editions. | A practical first environment, development, servers and cloud learning. |
| Debian | Community-developed general-purpose distribution with a conservative stable release. | Systems where predictable releases and a broad package archive matter. |
| Linux Mint | Desktop-focused distribution with Ubuntu- and Debian-based editions. | A familiar desktop experience for people moving from another desktop OS. |
| Fedora | Community distribution with Workstation, Server, Cloud and CoreOS variants. | Desktop development and newer open-source platform technologies. |
| Red Hat Enterprise Linux (RHEL) | Enterprise Linux product with a defined lifecycle and vendor support. | Organizations needing enterprise support and certified platforms. |
| Rocky Linux / AlmaLinux | Community enterprise Linux distributions designed for RHEL compatibility. | Learning and running RHEL-family server workloads. |
| openSUSE Leap / Tumbleweed | Leap follows a regular release model; Tumbleweed is rolling release. | Leap for a regular cadence; Tumbleweed for frequent tested updates. |
| Arch Linux | Minimal, rolling-release distribution with hands-on configuration. | Users who want to assemble and customize their system. |
| Alpine Linux | Lightweight distribution with musl, BusyBox and its own package tools. | Minimal containers, embedded systems and constrained environments. |
| Kali Linux | Specialist distribution for penetration testing and security work. | Authorized security labs; not a recommended first general-purpose desktop. |

This is a representative selection, not every available distribution. The lesson will explain distribution families, package ecosystems, release models and how to choose a first distribution without declaring one universally best.

**Checkpoint:** Explain what an OS does, what Linux refers to, what a distribution provides and which environment you will use.

---

## Level 02 — Command Line and Filesystem

**Goal:** Become comfortable opening a terminal, understanding the shell and using basic commands safely.

**Prerequisites:** Level 01.

| Done | Lesson | What you will learn |
|---|---|---|
| [ ] | [01 — Terminal, Shell and Command Basics](02-command-line-and-filesystem/01-terminal-shell-and-command-basics.md) | CLI, terminal emulator, console and shell; why multiple terminal apps and shells exist; command structure and first commands. |
| [ ] | [02 — Help and Manual Pages](02-command-line-and-filesystem/02-help-and-man-pages.md) | Help options, manual pages, built-in help, searching documentation and reading command syntax. |
| [ ] | [03 — Filesystem and Navigation](02-command-line-and-filesystem/03-filesystem-and-navigation.md) | Root and home directories, paths, hierarchy, current directory and navigation. |
| [ ] | [04 — File and Directory Operations](02-command-line-and-filesystem/04-file-and-directory-operations.md) | Create, copy, move, rename and remove files and directories. |
| [ ] | [05 — Wildcards, Quoting and Safe Commands](02-command-line-and-filesystem/05-wildcards-quoting-and-safe-commands.md) | Globbing, quoting, escaping, command expansion and safer command habits. |

**Dependency chain:** Know what a terminal and shell are before entering commands. Learn command structure before help options and navigation. Learn paths and basic file operations before wildcards and command expansion.

**Checkpoint:** Navigate a practice directory, create and organize files, and explain the parts of a command.

---

## Level 03 — Files and Text Processing

**Goal:** Read, search, combine and transform information from files.

**Prerequisites:** Level 02.

| Done | Lesson | What you will learn |
|---|---|---|
| [ ] | [01 — File Types and Reading Content](03-files-and-text-processing/01-file-types-and-reading-content.md) | Recognize common file types and inspect/read text safely. |
| [ ] | [02 — Streams, Redirection and Pipelines](03-files-and-text-processing/02-streams-redirection-and-pipelines.md) | Understand stdin, stdout, stderr, redirection, pipes and tee. |
| [ ] | [03 — Searching Files and Content](03-files-and-text-processing/03-searching-files-and-content.md) | Find paths and search text using find and grep. |
| [ ] | [04 — Basic Text Processing](03-files-and-text-processing/04-basic-text-processing.md) | Count, sort, select and transform simple text and delimited data. |
| [ ] | [05 — Regular Expression Fundamentals](03-files-and-text-processing/05-regular-expression-fundamentals.md) | Understand patterns, character classes, anchors and repetition. |
| [ ] | [06 — Text Transformation with sed](03-files-and-text-processing/06-text-transformation-with-sed.md) | Select lines and perform simple stream substitutions safely. |
| [ ] | [07 — Field-Based Processing with awk](03-files-and-text-processing/07-field-based-processing-with-awk.md) | Work with records, fields and simple reports. |
| [ ] | [08 — Archives, Compression and Checksums](03-files-and-text-processing/08-archives-compression-and-checksums.md) | Create/extract archives, compress data and verify integrity. |

**Dependency chain:** Understand file types and reading before redirecting content. Learn command output and pipelines before searching and combining utilities. Learn simple search before regular expressions. Learn regular-expression basics before using them in sed. Learn text fields and delimiters before awk. Learn all required file and command basics before archiving and checksums.

**Checkpoint:** Find a file, search its contents, process matching lines and create an archive.

---

## Level 04 — Users, Processes and Software

**Goal:** Understand identities, access control, running programs and software installation.

**Prerequisites:** Levels 02 and 03. Package management also builds on the distribution overview from Level 01.

| Done | Lesson | What you will learn |
|---|---|---|
| [ ] | [01 — Users and Account Management](04-users-processes-and-software/01-users-and-account-management.md) | User accounts, login identity, UID, home directories, root and basic account tools. |
| [ ] | [02 — Groups and Membership](04-users-processes-and-software/02-groups-and-membership.md) | GID, primary and supplementary groups, membership and group administration. |
| [ ] | [03 — Permissions and Ownership](04-users-processes-and-software/03-permissions-and-ownership.md) | Owner/group/others, file and directory permissions, symbolic/numeric modes and ownership. |
| [ ] | [04 — Processes and Monitoring](04-users-processes-and-software/04-processes-and-monitoring.md) | Programs versus processes, PID/PPID, process states and basic inspection. |
| [ ] | [05 — Signals, Jobs and Priority](04-users-processes-and-software/05-signals-jobs-and-priority.md) | Signals, graceful termination, foreground/background jobs and process priority. |
| [ ] | [06 — Package Management](04-users-processes-and-software/06-package-management.md) | Packages, repositories, dependencies, APT/dpkg and other distribution package managers. |

**Dependency chain:** Learn a user and UID before groups and GIDs. Learn files, directories and group ownership before permissions. Learn what a process and PID are before signals and priority. Learn distribution families before package-manager examples.

**Checkpoint:** Create and inspect a lab user, explain group membership, interpret basic permissions and inspect a running process.

---

## Level 05 — Shell Scripting and Automation

**Goal:** Turn command-line knowledge into reusable scripts and scheduled tasks.

**Prerequisites:** Levels 02 and 03; basic account and file permission concepts from Level 04.

| Done | Lesson | What you will learn |
|---|---|---|
| [ ] | [01 — Shell Environment and Variables](05-shell-scripting-and-automation/01-shell-environment-and-variables.md) | Shell versus environment variables, PATH, export and Bash startup files. |
| [ ] | [02 — Bash Script Fundamentals](05-shell-scripting-and-automation/02-bash-script-fundamentals.md) | Shebang, script files, execution, quoting, input/output and exit status. |
| [ ] | [03 — Conditions, Loops and Tests](05-shell-scripting-and-automation/03-conditions-loops-and-tests.md) | Test results, if/case, file and string checks, for and while loops. |
| [ ] | [04 — Functions, Arguments and Debugging](05-shell-scripting-and-automation/04-functions-arguments-and-debugging.md) | Positional parameters, safe argument handling, functions, return codes and debugging. |
| [ ] | [05 — Script Automation and Scheduling](05-shell-scripting-and-automation/05-script-automation-and-scheduling.md) | Prepare reliable scripts for cron and one-time at jobs; logging and schedule checks. |

**Dependency chain:** Shell basics and command execution come first. Learn shell variables and environment inheritance before script files. Learn scripts, quoting and exit statuses before conditions and loops. Learn arguments, functions and debugging before scheduling. Keep cron and at examples until the script being scheduled is already tested. systemd timers are introduced later with systemd in Level 07.

**Checkpoint:** Write a script that accepts input, checks a condition, prints a result and returns a useful exit status.

---

## Level 06 — Networking and Remote Access

**Goal:** Understand network communication and securely connect to remote Linux systems.

**Prerequisites:** Levels 02 and 04; basic process and service vocabulary is reinforced before remote administration.

| Done | Lesson | What you will learn |
|---|---|---|
| [ ] | [01 — Networking Fundamentals](06-networking-and-remote-access/01-networking-fundamentals.md) | IP addresses, interfaces, subnets/CIDR, gateways, DNS, ports and client/server communication. |
| [ ] | [02 — Network Inspection and Connectivity](06-networking-and-remote-access/02-network-inspection-and-connectivity.md) | Inspect interfaces, sockets, routes, DNS and connectivity. |
| [ ] | [03 — SSH and Key Authentication](06-networking-and-remote-access/03-ssh-and-key-authentication.md) | SSH roles, connection syntax, host keys, key pairs, known_hosts and ssh-agent. |
| [ ] | [04 — Remote Administration](06-networking-and-remote-access/04-remote-administration.md) | Secure file transfer, SSH configuration and basic remote administration. |

**Dependency chain:** Learn IP, ports, DNS and client/server communication before connectivity tools. Learn network checks before SSH. Learn SSH authentication before remote administration and hardening.

**Checkpoint:** Explain an SSH connection and connect to a disposable second Linux environment using key-based authentication.

---

## Level 07 — Storage and System Operations

**Goal:** Understand persistent storage, filesystems, services, logs and backups.

**Prerequisites:** Levels 02, 04, 05 and 06.

| Done | Lesson | What you will learn |
|---|---|---|
| [ ] | [01 — Disks, Partitions and Filesystems](07-storage-and-system-operations/01-disks-partitions-and-filesystems.md) | Block devices, partitions, filesystem purpose/types and inspection. |
| [ ] | [02 — Mounts, Space and Filesystem Maintenance](07-storage-and-system-operations/02-mounts-space-and-filesystem-maintenance.md) | Mount points, mounting/unmounting, fstab, disk usage and safe checks. |
| [ ] | [03 — LVM, RAID and Swap](07-storage-and-system-operations/03-lvm-raid-and-swap.md) | Storage abstraction, logical volumes, RAID goals/levels and swap. |
| [ ] | [04 — Services and systemd](07-storage-and-system-operations/04-services-and-systemd.md) | Processes versus services, daemons, systemd, units and basic service operations. |
| [ ] | [05 — systemd Units and Timers](07-storage-and-system-operations/05-systemd-units-and-timers.md) | Unit configuration, dependencies, service lifecycle and timers. |
| [ ] | [06 — Logs and Log Management](07-storage-and-system-operations/06-logs-and-log-management.md) | Log purposes, log locations, journald, journalctl and log rotation. |
| [ ] | [07 — Backups and File Synchronization](07-storage-and-system-operations/07-backups-and-file-synchronization.md) | Backup principles, rsync, archive-based backups, restore checks and scheduling. |

**Dependency chain:** Learn paths and filesystem hierarchy before storage. Learn devices, partitions and filesystems before mounting. Learn storage foundations before LVM and RAID. Learn processes before services, and services before unit customization. Learn where logs live before log analysis. Learn Bash before automated backups.

**Checkpoint:** Inspect a disk, explain a mount point, inspect a service, find its logs and verify a restore in a lab.

---

## Level 08 — Security and Troubleshooting

**Goal:** Apply security controls, monitor system health and investigate common failures methodically.

**Prerequisites:** Levels 04, 05, 06 and 07.

| Done | Lesson | What you will learn |
|---|---|---|
| [ ] | [01 — Linux Security Foundations](08-security-and-troubleshooting/01-linux-security-foundations.md) | Least privilege, account hygiene, updates, attack surface and basic host protection. |
| [ ] | [02 — Advanced Permissions and ACLs](08-security-and-troubleshooting/02-advanced-permissions-and-acls.md) | SUID, SGID, sticky bit, ACL concepts and tools. |
| [ ] | [03 — Firewalls and Network Filtering](08-security-and-troubleshooting/03-firewalls-and-network-filtering.md) | Firewall purpose, rules, host filtering and introductory UFW, firewalld and nftables. |
| [ ] | [04 — AppArmor and SELinux](08-security-and-troubleshooting/04-apparmor-and-selinux.md) | Mandatory access control, profiles/policies and how to inspect denials. |
| [ ] | [05 — System Monitoring](08-security-and-troubleshooting/05-system-monitoring.md) | CPU, memory, disk, process and system activity. |
| [ ] | [06 — Performance Diagnosis](08-security-and-troubleshooting/06-performance-diagnosis.md) | Load, resource bottlenecks, evidence gathering and safe diagnostics. |
| [ ] | [07 — Linux Troubleshooting](08-security-and-troubleshooting/07-linux-troubleshooting.md) | A repeatable approach to service, log, storage, process, permission and network problems. |

**Dependency chain:** Basic users, groups, permissions, processes and networking precede hardening. Basic permissions precede ACLs and special bits. Learn host network concepts before firewall rules. Learn monitoring before performance diagnosis. Learn services and logs before troubleshooting.

**Checkpoint:** Investigate a deliberately introduced service or connectivity issue and explain the evidence used to diagnose it.

---

## Level 09 — Kernel, Boot and Virtualization

**Goal:** Understand Linux startup, kernel/userspace interaction and isolation technologies.

**Prerequisites:** Earlier levels, especially Levels 06–08.

| Done | Lesson | What you will learn |
|---|---|---|
| [ ] | [01 — Linux Boot Process](09-kernel-boot-and-virtualization/01-linux-boot-process.md) | Firmware, bootloader, kernel startup, initramfs, PID 1 and systemd targets. |
| [ ] | [02 — Boot Recovery and Rescue](09-kernel-boot-and-virtualization/02-boot-recovery-and-rescue.md) | Rescue/emergency modes and boot recovery in a VM. |
| [ ] | [03 — Kernel and Userspace Internals](09-kernel-boot-and-virtualization/03-kernel-and-userspace-internals.md) | Kernel responsibilities, userspace, system calls and their boundary. |
| [ ] | [04 — Kernel Interfaces and Modules](09-kernel-boot-and-virtualization/04-kernel-interfaces-and-modules.md) | /proc, /sys, /dev, kernel modules and sysctl. |
| [ ] | [05 — Virtualization and Hypervisors](09-kernel-boot-and-virtualization/05-virtualization-and-hypervisors.md) | Virtualization, hypervisors, VMs, virtual hardware and resource allocation. |
| [ ] | [06 — Containers and Linux Isolation](09-kernel-boot-and-virtualization/06-containers-and-linux-isolation.md) | Containers versus VMs, namespaces, cgroups and container isolation. |
| [ ] | [07 — Infrastructure Services Overview](09-kernel-boot-and-virtualization/07-infrastructure-services-overview.md) | Introductory roles of DNS, web servers, reverse proxies, databases and file-sharing services. |

**Dependency chain:** Boot sequence precedes recovery. Kernel and userspace concepts precede kernel interfaces and modules. Virtualization concepts precede hypervisor tooling. Processes and resource concepts precede namespaces and cgroups. Networking and service fundamentals precede the infrastructure-services overview.

**Checkpoint:** Describe the Linux boot sequence, explain kernel versus userspace and compare a VM with a container.

---

## Practical labs and projects

Labs are created separately in the root-level labs directory. Complete each lab only after its prerequisite concepts have been taught.

| Done | Lab / project | Prerequisites | Difficulty |
|---|---|---|---|
| [x] | [01 — Build a Linux Workspace](labs/01-build-a-linux-workspace.md) | Levels 01–02 | Beginner |
| [x] | [02 — File Inventory and Archive Utility](labs/02-file-inventory-and-archive-utility.md) | Levels 02–03 | Beginner |
| [x] | [03 — User and Permission Management](labs/03-user-and-permission-management.md) | Level 04 | Intermediate |
| [x] | [04 — Process and Service Investigation](labs/04-process-and-service-investigation.md) | Levels 04 and 07 | Intermediate |
| [x] | [05 — Network and Remote Access Lab](labs/05-network-and-remote-access.md) | Level 06 | Intermediate |
| [x] | [06 — Automated Backup and Reporting](labs/06-automated-backup-and-reporting.md) | Levels 03, 05 and 07 | Intermediate |
| [x] | [07 — Linux Server Health-check Utility](labs/07-linux-server-health-check.md) | Levels 05–08 | Advanced |
| [x] | [08 — Server Security and Troubleshooting Scenario](labs/08-server-security-and-troubleshooting.md) | Levels 04, 06, 07 and 08 | Advanced |

## Completion standard

A level is complete when you can explain its core ideas in your own words, execute examples without blindly copying them, complete the exercises and solve the mini challenge. The goal is practical understanding, not memorizing command lists.

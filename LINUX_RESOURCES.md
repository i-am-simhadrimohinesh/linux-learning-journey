# Free Linux Learning Resources

A curated collection of learning, practice, challenge and documentation resources. The repository lessons remain the primary learning path; use these links for another explanation, extra practice or an authoritative reference.

> **Access note:** Free means the listed learning material or basic access is available without payment at the time checked. Providers may offer optional paid plans, require an account for some labs or change access terms. Check current terms before relying on a feature.

## 1. Beginner learning

| Resource | Link | Useful for | Free-access notes |
|---|---|---|---|
| Linux Journey (LabEx) | [Open Linux Journey](https://labex.io/linuxjourney) | Short beginner lessons, command-line fundamentals, users, permissions and processes. | The original Linux Journey now points to the LabEx-maintained site. Core learning material is advertised as free; some wider playground features may require sign-in. |
| Linux Survival | [Open Linux Survival](https://linuxsurvival.com/welcome/) | First introduction to common Linux commands using a simulated terminal. | Free tutorial. It is a simulator, not a full Linux machine. |
| Linux Foundation — Introduction to Linux (LFS101) | [Open the course](https://training.linuxfoundation.org/training/introduction-to-linux/) | Structured introduction to Linux concepts, distributions, commands, processes, networking and security. | Advertised as free training; account/enrollment may be required. Verify current conditions. |
| The Linux Command Line — William Shotts | [Read the book](https://linuxcommand.org/tlcl.php) | A deeper supplementary guide to the shell, commands and Bash. | Free Internet Edition. It is much longer than this repository's lessons. Check the license before redistributing or adapting it. |

## 2. Interactive practice and challenges

| Resource | Link | Useful for | Free-access notes |
|---|---|---|---|
| OverTheWire — Bandit | [Start Bandit](https://overthewire.org/wargames/bandit/) | Level-based puzzles involving files, permissions, text, SSH and problem-solving. | Free. Requires an SSH client and network access. Best after basic command-line familiarity. |
| LabEx Playgrounds | [Open Playgrounds](https://labex.io/playgrounds) | Browser-based practice without installing a local VM. | Some environments are available free; sign-in and feature limits may apply. |
| Linux Survival simulated terminal | [Open tutorial](https://linuxsurvival.com/linux-tutorial-introduction/) | Practising basic commands while following a guided explanation. | Free simulator with a limited command scope; not a full shell. |

## 3. Command explainers and quick references

| Resource | Link | Useful for | Free-access notes |
|---|---|---|---|
| ExplainShell | [Open ExplainShell](https://explainshell.com/) | Breaking a command into parts and explaining options and arguments. | Free web tool. It explains syntax; it does not execute commands. Coverage can vary by manual-page version. |
| Linux man-pages | [Open man7.org](https://man7.org/linux/man-pages/) | Linux commands, system calls, files and interfaces. | Free online manual pages; the installed man command is also useful locally. |
| The Linux Documentation Project (TLDP) | [Open TLDP](https://tldp.org/) | Supplementary HOWTOs, guides and historical documentation. | Free. Some material is old; verify instructions against current official documentation. |

## 4. Official distribution documentation

Use the documentation for the distribution actually running in your lab. Commands, package managers and defaults can differ.

| Distribution / project | Official site and documentation | Useful for |
|---|---|---|
| Ubuntu | [Ubuntu](https://ubuntu.com/) · [Server documentation](https://documentation.ubuntu.com/server/) | Desktop/server learning, installation, package management, networking, storage and administration. |
| Debian | [Debian](https://www.debian.org/) · [Documentation](https://www.debian.org/doc/) | Installation, package management and system administration. |
| Fedora | [Fedora Project](https://fedoraproject.org/) · [Documentation](https://docs.fedoraproject.org/) | Workstation, Server, Cloud and newer platform technologies. |
| Red Hat Enterprise Linux | [RHEL](https://www.redhat.com/en/technologies/linux-platforms/enterprise-linux) · [Product documentation](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/) | Enterprise administration, lifecycle, security and production environments. |
| Rocky Linux | [Rocky Linux](https://rockylinux.org/) · [Documentation](https://docs.rockylinux.org/) | Community enterprise Linux and RHEL-compatible server environments. |
| AlmaLinux | [AlmaLinux](https://almalinux.org/) · [Wiki](https://wiki.almalinux.org/) | Community enterprise Linux and server/cloud images. |
| openSUSE | [openSUSE](https://www.opensuse.org/) · [Documentation](https://doc.opensuse.org/) | Leap, Tumbleweed and SUSE-related administration tools. |
| Arch Linux | [Arch Linux](https://archlinux.org/) · [ArchWiki](https://wiki.archlinux.org/) | Manual configuration and rolling-release package management. |
| Alpine Linux | [Alpine Linux](https://www.alpinelinux.org/) · [Wiki](https://wiki.alpinelinux.org/) | Minimal systems, containers and embedded use. |
| Kali Linux | [Kali Linux](https://www.kali.org/) · [Documentation](https://www.kali.org/docs/) | Authorized security testing and forensics. Kali is specialist-focused, not a first general-purpose desktop. |

## 5. Official command, shell and system documentation

| Topic | Reference | Use it when |
|---|---|---|
| Bash | [GNU Bash Reference Manual](https://www.gnu.org/software/bash/manual/bash.html) | Shell syntax, variables, quoting, conditions, loops, functions and scripts. |
| Core utilities | [GNU Coreutils Manual](https://www.gnu.org/software/coreutils/manual/) | Exact behaviour and options of common command-line utilities. |
| grep | [GNU grep Manual](https://www.gnu.org/software/grep/manual/) | Searching text and regular-expression options. |
| sed | [GNU sed Manual](https://www.gnu.org/software/sed/manual/) | Stream editing and text transformations. |
| awk | [GNU gawk Manual](https://www.gnu.org/software/gawk/manual/) | Pattern/action processing and field-based text work. |
| systemd | [systemd Manual Pages](https://www.freedesktop.org/software/systemd/man/latest/) | Units, services, timers, journals and system configuration. |
| OpenSSH | [OpenSSH Manuals](https://www.openssh.org/manual.html) | SSH clients, servers, keys and configuration. |
| Linux kernel | [Kernel Documentation](https://docs.kernel.org/) | Kernel concepts, interfaces, modules and internals. |
| Filesystem Hierarchy Standard | [FHS Specification](https://specifications.freedesktop.org/fhs/latest/) | The purpose of common filesystem directories. |

## Suggested order

1. Follow the repository lessons first.
2. Use Linux Journey or Linux Survival for another beginner explanation.
3. Practise in your own lab or a browser playground.
4. Try OverTheWire Bandit after navigation, file reading, permissions and SSH are familiar.
5. Use official manuals for exact behaviour and advanced details.
6. Treat older guides such as TLDP as supplementary and verify commands against current documentation.

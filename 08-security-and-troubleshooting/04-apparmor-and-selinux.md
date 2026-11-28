# AppArmor and SELinux

**Prerequisites:** [Linux Security Foundations](01-linux-security-foundations.md), [Advanced Permissions and ACLs](02-advanced-permissions-and-acls.md), [Services and systemd](../07-storage-and-system-operations/04-services-and-systemd.md) and [Logs and Log Management](../07-storage-and-system-operations/06-logs-and-log-management.md)  
**Estimated time:** 22 minutes

## 1. Learning Objective

Understand Mandatory Access Control (MAC), compare AppArmor and SELinux at a conceptual level and inspect their status and security denials without changing enforcement.

## 2. Concept

Traditional Linux file permissions are a form of **Discretionary Access Control (DAC)**. The file owner can normally decide how the owner, group and others may access the file, subject to other system checks.

**Mandatory Access Control (MAC)** adds system-enforced policy. Even when a user or process has ordinary Unix permissions, an additional security policy can restrict what the process is allowed to access.

Two major Linux MAC frameworks are:

- **AppArmor:** Uses per-application profiles to describe allowed behavior. Profiles commonly identify resources using paths.
- **SELinux:** Uses security labels and policy rules to control interactions between subjects (such as processes) and objects (such as files, ports and other resources).

Both can confine applications, including applications running with significant Unix privileges. They are not interchangeable configuration systems; their policy models and administration tools differ.

## 3. How It Works

AppArmor associates a profile with a program. The profile describes the files, capabilities and other resources the program is permitted to use. Ubuntu commonly uses AppArmor.

SELinux labels subjects and objects with security contexts. Policy rules determine which interactions are permitted. SELinux is common in Fedora and Red Hat Enterprise Linux environments.

A denial can occur even when ordinary file permissions appear to allow access. Administrators need to inspect the relevant profile or label, the application logs and the MAC audit messages before deciding what should change.

Common SELinux modes:

- **Enforcing:** Policy is applied; denied actions are blocked and logged.
- **Permissive:** Policy violations are logged but not blocked.
- **Disabled:** SELinux is not enforcing policy.

AppArmor profiles also have modes such as **enforce** and **complain**. Complain mode logs policy violations without enforcing those restrictions. It is not the same as removing the framework.

## 4. Commands / Examples

These commands inspect status and policy metadata. They do not disable or alter enforcement.

### AppArmor status (Ubuntu and other AppArmor systems)

~~~bash
sudo aa-status
~~~

List profile files:

~~~bash
ls /etc/apparmor.d
~~~

Review recent AppArmor-related kernel messages:

~~~bash
sudo journalctl -k -b --no-pager | grep -i apparmor
~~~

The AppArmor utilities may not be installed on every distribution.

### SELinux status (systems using SELinux)

~~~bash
getenforce
sestatus
~~~

Inspect file security contexts:

~~~bash
ls -Z
ls -Zd /etc
~~~

Inspect process security contexts:

~~~bash
ps -eZ | head
~~~

Review recent SELinux-related messages if audit tools and permissions are available:

~~~bash
sudo ausearch -m AVC,USER_AVC -ts recent
~~~

The audit search command may be unavailable if the audit utilities are not installed or the system does not use SELinux.

### Compare regular permissions and MAC context

~~~bash
ls -l /etc/ssh/sshd_config
ls -Z /etc/ssh/sshd_config
~~~

The first command shows ordinary owner/group/mode permissions. The second shows SELinux context on systems that support it. On an AppArmor-based system, application confinement is normally inspected through AppArmor status and profiles instead of SELinux labels.

**Do not use commands such as `aa-disable`, `aa-complain`, `setenforce 0` or boot options that disable MAC as a troubleshooting shortcut.** First confirm the framework, understand the denial and follow the distribution's approved policy-management process.

## 5. Try It Yourself

On an Ubuntu lab machine:

1. Run `sudo aa-status`.
2. Inspect the profile directory with `ls /etc/apparmor.d`.
3. Review recent kernel messages that mention AppArmor.
4. Identify one loaded profile if any are listed.

On a Fedora/RHEL lab machine:

1. Run `getenforce` and `sestatus`.
2. Inspect the context of a test file with `ls -Z`.
3. View process contexts with `ps -eZ | head`.
4. If available, inspect recent AVC events with `ausearch`.

You do not need both frameworks on one machine. Do not install or disable another MAC framework to complete this comparison.

## 6. Mini Challenge

An application receives “permission denied” even though the file's Unix mode appears to allow access.

Explain why an AppArmor or SELinux policy could still block it. List the status and log information you would inspect before proposing a policy change.

## 7. Quick Recap

- DAC uses ownership and standard permission rules.
- MAC adds centrally enforced security policy.
- AppArmor uses per-application profiles; SELinux uses labels and policy rules.
- A MAC denial can occur even when traditional file permissions appear correct.
- AppArmor and SELinux have different tools and policy models.
- Check status, logs, profiles or contexts before diagnosing a denial.
- Do not disable enforcement simply to make an error disappear.

## 8. Next Step

Continue to [System Monitoring](05-system-monitoring.md). You have learned the main security controls; next you will observe system health and resource usage.

## 9. References

- [Ubuntu Server — AppArmor](https://ubuntu.com/server/docs/security-apparmor/)
- [Ubuntu Security — AppArmor](https://documentation.ubuntu.com/security/security-features/privilege-restriction/apparmor/)
- [Red Hat — Using SELinux](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/using_selinux/)
- [SELinux project documentation](https://github.com/SELinuxProject/selinux-notebook)

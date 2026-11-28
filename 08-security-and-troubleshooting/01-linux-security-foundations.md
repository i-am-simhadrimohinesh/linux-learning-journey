# Linux Security Foundations

**Prerequisites:** [Users and Account Management](../04-users-processes-and-software/01-users-and-account-management.md), [Groups and Membership](../04-users-processes-and-software/02-groups-and-membership.md), [Permissions and Ownership](../04-users-processes-and-software/03-permissions-and-ownership.md), [Package Management](../04-users-processes-and-software/06-package-management.md) and [SSH and Key Authentication](../06-networking-and-remote-access/03-ssh-and-key-authentication.md)  
**Estimated time:** 20 minutes

## 1. Learning Objective

Understand the basic principles used to protect a Linux system, identify common areas of exposure and inspect important security settings without weakening the machine.

## 2. Concept

Linux security is not one command or one package. It is a set of controls that work together to reduce the chance and impact of unauthorized access, misuse, data loss and service disruption.

Key principles:

| Principle | Meaning |
|---|---|
| Least privilege | Give users and services only the access they need to perform their tasks. |
| Authentication | Verify who or what is requesting access. |
| Authorization | Decide what an authenticated identity is allowed to do. |
| Defense in depth | Use multiple independent controls instead of relying on one safeguard. |
| Minimize attack surface | Reduce unnecessary accounts, packages, services and exposed network ports. |
| Keep software updated | Apply trusted security updates to address known weaknesses. |
| Audit and monitor | Record and review relevant activity so unusual behavior can be investigated. |
| Protect backups | Keep recoverable copies of important data separate from the system being protected. |

A **vulnerability** is a weakness that could be exploited. A **threat** is something that could cause harm. **Risk** considers the likelihood and impact of that harm.

Examples of common security risks include weak or reused credentials, unnecessary network services, excessive administrator access, unpatched software, unsafe file permissions and unprotected backups.

## 3. How It Works

Start with the controls you already know:

1. User accounts and groups define identities.
2. File permissions and ownership limit access to data.
3. sudo grants elevated privileges only when authorized.
4. SSH protects remote administration and verifies server identity.
5. Package updates deliver security fixes from trusted repositories.
6. Firewalls limit which network traffic can reach services.
7. Mandatory access control (MAC), such as AppArmor or SELinux, can further restrict what an application is allowed to do.
8. Logs help identify failures and suspicious activity.

These controls have different purposes. A firewall does not replace authentication; file permissions do not replace application confinement; backups do not stop an intrusion. Layering controls means a failure in one area does not automatically remove every protection.

## 4. Commands / Examples

The following commands inspect existing settings. Some output may contain usernames, network addresses or other sensitive details. Do not publish it without reviewing it.

### Identify your account and privileges

~~~bash
whoami
id
groups
sudo -l
~~~

`sudo -l` shows which sudo permissions your current account has, subject to the system's policy.

### Review updates

On Ubuntu/Debian:

~~~bash
apt list --upgradable
~~~

This lists packages for which repository metadata reports an available upgrade. It does not install anything.

### Identify listening network services

~~~bash
ss -tuln
~~~

Review whether each listening service is expected. A listening port is not automatically a vulnerability, but an unnecessary exposed service increases the attack surface.

### Inspect failed services and recent system errors

~~~bash
systemctl --failed
journalctl -p warning -b --no-pager
~~~

Some security events may be stored in service-specific logs or an audit system rather than these general queries.

### Inspect mandatory access control status (where supported)

On Ubuntu systems with AppArmor:

~~~bash
sudo aa-status
~~~

On systems using SELinux:

~~~bash
getenforce
sestatus
~~~

A command may be unavailable when that security framework is not installed or used by the distribution. Do not enable, disable or change enforcement as part of this introductory check.

## 5. Try It Yourself

On your own Linux lab machine:

1. Run `whoami`, `id` and `groups`.
2. Review your sudo permissions with `sudo -l`.
3. Check available package updates with `apt list --upgradable` on Ubuntu/Debian.
4. Inspect listening sockets using `ss -tuln`.
5. Check failed services with `systemctl --failed`.
6. Identify whether AppArmor or SELinux is present, using the relevant status command.

For each finding, write whether it is expected, needs clarification or should be investigated further. Do not make changes just because a command displays something unfamiliar.

## 6. Mini Challenge

A Linux server has five user accounts, three listening services and several packages awaiting updates.

Describe a safe first review:

- How would you identify which accounts need privileged access?
- How would you determine whether each listening service is required?
- How would you plan updates without interrupting an important workload?
- Which additional controls would protect the server if one account were compromised?

Avoid assuming that an unfamiliar account or port is malicious without checking its purpose.

## 7. Quick Recap

- Linux security is a collection of controls, not one setting.
- Least privilege limits unnecessary access.
- Authentication verifies identity; authorization controls permissions.
- Reduce the attack surface by reviewing accounts, packages and services.
- Keep software updated from trusted repositories.
- Firewalls and mandatory access control add different layers of protection.
- Logs, monitoring and independent backups support detection and recovery.

## 8. Next Step

Continue to [Advanced Permissions and ACLs](02-advanced-permissions-and-acls.md). You will extend basic owner/group/other permissions with special permission bits and Access Control Lists.

## 9. References

- [Ubuntu Server — Security](https://ubuntu.com/server/docs/how-to/security/)
- [Ubuntu — Security architecture](https://ubuntu.com/server/docs/reference/security-architecture/)
- [Ubuntu — AppArmor](https://ubuntu.com/server/docs/security-apparmor/)
- [Linux man-pages — capabilities overview](https://man7.org/linux/man-pages/man7/capabilities.7.html)

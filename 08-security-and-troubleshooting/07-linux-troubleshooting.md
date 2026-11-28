# Linux Troubleshooting

**Prerequisites:** [Linux Security Foundations](01-linux-security-foundations.md), [Firewalls and Network Filtering](03-firewalls-and-network-filtering.md), [AppArmor and SELinux](04-apparmor-and-selinux.md), [System Monitoring](05-system-monitoring.md), [Performance Diagnosis](06-performance-diagnosis.md), [Services and systemd](../07-storage-and-system-operations/04-services-and-systemd.md), [Logs and Log Management](../07-storage-and-system-operations/06-logs-and-log-management.md), [Network Inspection and Connectivity](../06-networking-and-remote-access/02-network-inspection-and-connectivity.md) and [Permissions and Ownership](../04-users-processes-and-software/03-permissions-and-ownership.md)  
**Estimated time:** 25 minutes

## 1. Learning Objective

Apply a repeatable troubleshooting workflow to Linux service, permission, storage, resource and network problems using evidence rather than guesses.

## 2. Concept

Troubleshooting is the process of identifying the cause of a problem and verifying that the solution works.

A reliable investigation follows a consistent sequence:

1. **Understand the report:** What is failing, who is affected and what is the impact?
2. **Determine scope:** One user, one application, one machine or many systems?
3. **Establish a timeline:** When did it start? Is it continuous, intermittent or linked to a scheduled task?
4. **Check recent changes:** Deployment, package update, configuration, permissions, data growth or network change.
5. **Gather evidence:** Use read-only inspection commands first.
6. **Form a hypothesis:** State what the evidence suggests and what would disprove it.
7. **Make a controlled change:** Follow approval and recovery procedures; change one thing at a time.
8. **Verify and record:** Confirm the service or behavior is restored and document what happened.

Do not assume that the first error message is the root cause. An application failure may be caused by a full filesystem, an unavailable dependency, a permission change, a network rule or a MAC policy denial.

## 3. How It Works

Use a troubleshooting map to decide what to inspect.

| Symptom | First areas to inspect |
|---|---|
| Service does not start | systemd status, service logs, configuration syntax, dependencies and permissions. |
| User cannot read a file | Path traversal permissions, owner/group/mode, ACLs and MAC denials. |
| Disk write fails | Filesystem capacity, inode use, mount state, device errors and ownership. |
| Website or API is unreachable | DNS, IP route, listening socket, firewall, service state and application response. |
| Server is slow | CPU, load average, memory, swap, disk I/O, network and application logs. |
| Unexpected access or denial | Account activity, SSH logs, firewall state, AppArmor/SELinux policy and audit events. |

Start with read-only commands wherever possible. Avoid clearing logs, deleting files, changing permissions recursively, disabling a firewall or MAC framework, or restarting critical services as an initial diagnostic action.

## 4. Commands / Examples

These commands provide a first-pass snapshot. Some require appropriate privileges.

### Confirm the machine and timeline

~~~bash
hostnamectl
date
uptime
who
~~~

Knowing the hostname and incident time helps correlate logs and system reports. Review output before sharing it.

### Check service health and errors

~~~bash
systemctl --failed
systemctl status SERVICE_NAME
journalctl -u SERVICE_NAME -b --no-pager
~~~

Replace `SERVICE_NAME` with the actual systemd unit. Check whether the failure began after a configuration or deployment change.

### Check recent system warnings and kernel messages

~~~bash
journalctl -p warning -b --no-pager | tail -n 80
sudo dmesg -T | tail -n 80
~~~

Kernel logs can show storage, device, memory and driver events. Access to some messages may be restricted.

### Check storage and mounts

~~~bash
df -hT
df -i
findmnt
lsblk -f
~~~

These reveal full filesystems, inode exhaustion, mount relationships and detected storage devices. Do not format or repair a filesystem during initial diagnosis.

### Check account, permissions and ACLs

~~~bash
id
namei -l /path/to/file
getfacl /path/to/file
~~~

Replace the example path with the affected file or directory. `namei -l` displays permissions along each path component, which helps identify a missing directory search permission.

### Check process and memory state

~~~bash
ps -eo pid,ppid,user,comm,%cpu,%mem --sort=-%cpu | head
free -h
vmstat 1 5
~~~

Use `top` when you need a live view and compare observations over time.

### Check network and listener state

~~~bash
ip -br address
ip route
getent hosts HOSTNAME
ss -tuln
~~~

Replace `HOSTNAME` with the relevant service name. Then use an application-level test such as `curl` only against the intended endpoint.

### Check firewall and MAC status

For Ubuntu using UFW:

~~~bash
sudo ufw status verbose
~~~

For a system using nftables:

~~~bash
sudo nft list ruleset
~~~

For AppArmor:

~~~bash
sudo aa-status
~~~

For SELinux:

~~~bash
getenforce
sestatus
~~~

Use the checks relevant to the distribution and security framework. Do not apply changes until you know which tool actually manages the policy.

### Write a short incident note

A useful troubleshooting record contains:

- Time the issue was reported and first observed.
- System, service and users affected.
- Recent changes.
- Commands run and relevant findings.
- Hypothesis and evidence.
- Approved action taken.
- Verification result and follow-up.

Avoid putting passwords, private keys, tokens or unreviewed sensitive log output in the record.

## 5. Try It Yourself

Use your lab machine and investigate a harmless, known condition such as a test file that your current user cannot read.

1. Record the time and hostname.
2. Inspect the file with `ls -l` and its path with `namei -l`.
3. Inspect the ACL with `getfacl` if available.
4. Explain which permission check prevents access.
5. Restore the file to its original safe permissions.
6. Verify that the intended user can access it again.

Do not deliberately break a system service, firewall, remote SSH connection or filesystem to practise this workflow.

## 6. Mini Challenge

A Linux application suddenly stops responding after a deployment. The host is reachable over SSH, the root filesystem has little free space, the service is failed and the journal shows an application write error.

Write a diagnosis plan:

1. Which evidence confirms the service failure?
2. Which commands identify the affected filesystem and its mount point?
3. How would you identify the application directory consuming space?
4. What would you check before deleting anything?
5. How would you verify recovery after the approved fix?

A strong answer avoids deleting arbitrary files or restarting services before understanding why storage is full.

## 7. Quick Recap

- Troubleshoot in a consistent order: scope, time, changes, evidence, hypothesis, controlled action and verification.
- Service issues require systemd state and relevant logs.
- File access failures require checking every parent directory, ownership, mode, ACL and MAC policy.
- Storage issues can involve full bytes, exhausted inodes or device errors.
- Network diagnosis moves from address and route through listener, firewall and application.
- Performance diagnosis needs measurements over time.
- Record findings and never expose secrets in logs or incident notes.

## 8. Next Step

Level 08 is complete. Continue to the [Learning Roadmap](../ROADMAP.md) and proceed to Level 09 — Kernel, Boot and Virtualization when those lessons are published.

## 9. References

- [Ubuntu Server — Security](https://ubuntu.com/server/docs/how-to/security/)
- [Ubuntu Server documentation](https://ubuntu.com/server/docs/)
- [systemctl manual](https://www.freedesktop.org/software/systemd/man/latest/systemctl.html)
- [journalctl manual](https://www.freedesktop.org/software/systemd/man/latest/journalctl.html)
- [namei manual](https://man7.org/linux/man-pages/man1/namei.1.html)
- [Microsoft Learn — Troubleshoot Linux performance bottlenecks](https://learn.microsoft.com/en-us/troubleshoot/azure/virtual-machines/linux/troubleshoot-performance-bottlenecks-linux)

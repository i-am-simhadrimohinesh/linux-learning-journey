# Firewalls and Network Filtering

**Prerequisites:** [Networking Fundamentals](../06-networking-and-remote-access/01-networking-fundamentals.md), [Network Inspection and Connectivity](../06-networking-and-remote-access/02-network-inspection-and-connectivity.md), [SSH and Key Authentication](../06-networking-and-remote-access/03-ssh-and-key-authentication.md) and [Linux Security Foundations](01-linux-security-foundations.md)  
**Estimated time:** 22 minutes

## 1. Learning Objective

Understand what a host firewall does, how Linux network filtering works at a high level and how to inspect common firewall tools without changing active rules.

## 2. Concept

A **firewall** applies rules to network traffic. A host firewall runs on an individual Linux machine and can control traffic entering, leaving or passing through that machine.

A rule can consider details such as:

- Source and destination IP addresses.
- Network protocol, such as TCP, UDP or ICMP.
- Source and destination ports.
- The network interface or traffic direction.
- Connection state.

A firewall does not replace application authentication or secure coding. It controls network reachability, not whether an authenticated user should be allowed to read a file.

## 3. How It Works

Linux network filtering is implemented by the kernel's **Netfilter** subsystem. Administrators can manage its rules through different user-space tools.

Common tools include:

| Tool | Role |
|---|---|
| UFW | A simpler firewall management interface often used on Ubuntu. |
| nftables | A modern native interface for configuring Netfilter packet filtering. |
| iptables | An older, widely known command-line interface; current distributions may use an nftables compatibility backend. |
| firewalld | A dynamic firewall manager commonly used on Fedora/RHEL-family systems. |

Firewalls commonly use policies for incoming and outgoing traffic. A stateful firewall can also track connection state so that replies to an allowed connection are handled appropriately.

A **default deny incoming** policy blocks unsolicited inbound traffic unless an explicit rule permits it. Rules must still allow the services and network flows the system needs.

A firewall rule can lock you out. For remote systems, changing inbound SSH rules without a recovery route can disconnect the administrator. Keep console or out-of-band access available before firewall changes.

## 4. Commands / Examples

These commands inspect firewall state. They do not add, remove or enable rules.

### Inspect UFW on Ubuntu

~~~bash
sudo ufw status
sudo ufw status verbose
sudo ufw status numbered
~~~

If UFW is not installed or not used, the command may not be available or may report that the firewall is inactive.

### Inspect nftables rules

~~~bash
sudo nft list ruleset
~~~

This displays the active nftables ruleset. An empty ruleset does not prove that all traffic is allowed by every other network control.

### Inspect iptables rules (where used)

~~~bash
sudo iptables -S
sudo ip6tables -S
~~~

On many current systems, the iptables command may use the nftables backend. Do not assume that rules shown by one frontend tell the entire story if multiple tools manage the firewall.

### Inspect firewalld (where used)

~~~bash
sudo firewall-cmd --state
sudo firewall-cmd --get-active-zones
sudo firewall-cmd --list-all
~~~

These commands are relevant to systems using firewalld; they are not standard Ubuntu UFW commands.

### Understand rule display

When reading a rule, identify:

1. Which traffic direction or chain it affects.
2. The source and destination.
3. The protocol and port.
4. The action (accept, drop or reject).
5. Whether the rule applies to new traffic or established connections.

Do not copy rules from another machine without understanding its interfaces, network role and required services.

**Do not run firewall activation, reset or flush commands on a remote production system as practice.** A mistaken rule can interrupt SSH, monitoring, application traffic or remote management.

## 5. Try It Yourself

On your own lab machine, inspect the firewall tool it uses:

1. Run `sudo ufw status verbose` if UFW is installed.
2. Run `sudo nft list ruleset` if nftables is available.
3. If the system uses firewalld, run `sudo firewall-cmd --list-all`.
4. Identify which tool appears to manage the host firewall.
5. Record whether incoming and outgoing policies or rules are visible.
6. Identify any permitted service ports and ask whether each service is expected.

If no firewall tool is active, note that fact; do not enable a firewall on a remote machine as part of this exercise.

## 6. Mini Challenge

A Linux server hosts an SSH service and a web application over HTTPS. An administrator wants unsolicited inbound connections blocked while allowing those two services.

Explain the purpose of a default inbound policy and why the administrator must verify the SSH allow rule and console access before applying the policy. Do not write or apply a real rule set on a live machine.

## 7. Quick Recap

- A host firewall controls which network traffic may reach or leave a Linux system.
- Netfilter is the kernel filtering subsystem.
- UFW, nftables, iptables and firewalld are different management tools.
- Stateful filtering can consider connection state.
- Allow only the traffic required by the machine's role.
- Firewall changes can break remote access; maintain a recovery route.
- Inspect the active configuration before making changes.

## 8. Next Step

Continue to [AppArmor and SELinux](04-apparmor-and-selinux.md). Firewalls control network traffic; mandatory access control limits what processes can access after they run.

## 9. References

- [Ubuntu Server — Firewall](https://ubuntu.com/server/docs/security-firewall/)
- [Ubuntu Security — Firewall features](https://documentation.ubuntu.com/security/security-features/network/firewall/)
- [nftables documentation](https://www.netfilter.org/projects/nftables/)
- [UFW manual](https://manpages.ubuntu.com/manpages/noble/en/man8/ufw.8.html)
- [firewalld documentation](https://firewalld.org/documentation/)

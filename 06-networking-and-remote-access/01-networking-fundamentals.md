# Networking Fundamentals

**Prerequisites:** [Terminal, Shell and Command Basics](../02-command-line-and-filesystem/01-terminal-shell-and-command-basics.md) and [Processes and Monitoring](../04-users-processes-and-software/04-processes-and-monitoring.md)  
**Estimated time:** 20 minutes

## 1. Learning Objective

Understand the basic pieces that allow Linux computers and applications to communicate: interfaces, IP addresses, subnets, routes, DNS, protocols and ports.

## 2. Concept

A **network** connects devices so they can exchange information. A Linux computer may connect through Ethernet, Wi-Fi, a virtual interface or more than one interface.

| Term | Meaning |
|---|---|
| Network interface | The system's connection point to a network, such as Ethernet, Wi-Fi or a virtual adapter. |
| MAC address | A link-layer identifier associated with an interface, mainly used for communication on the local network segment. |
| IP address | A logical address used to identify a host/interface for IP communication. IPv4 and IPv6 are the two IP versions in common use. |
| Subnet / CIDR prefix | Describes which part of an IP address identifies the network. For example, `/24` means the first 24 bits are the network prefix. |
| Default gateway | The next-hop router used when a destination is outside the local network. |
| DNS | The naming system that resolves hostnames such as `example.com` to IP addresses. |
| Port | A number used by TCP or UDP to identify an application endpoint on a host. |
| Protocol | Agreed rules for communication. IP, TCP, UDP, DNS, HTTP and SSH are examples at different layers. |

An address and a port are different. An IP address identifies a host/interface; a transport port helps identify the application endpoint on that host.

Common examples include TCP port 22 for SSH, TCP port 80 for HTTP and TCP port 443 for HTTPS. A port number alone does not prove that a service is running or reachable.

## 3. How It Works

Imagine opening a website:

1. The application needs the server's IP address, so the system resolves the hostname using its configured name-resolution sources, commonly including DNS.
2. The client sends packets towards that IP address.
3. The system decides whether the destination is on the local subnet. If it is not, traffic is sent towards a suitable route, commonly the default gateway.
4. The transport protocol carries the application traffic. TCP provides a connection-oriented, ordered byte stream; UDP sends independent datagrams without TCP's delivery guarantees.
5. The server has an application listening on the relevant address and port. The application responds to the client.

A simplified address example:

- Host address: `192.168.1.25/24`
- Local network: `192.168.1.0/24`
- Typical router address: `192.168.1.1`

These are example values, not settings to copy into your own network. Your address, prefix and gateway are assigned by your network configuration.

**Client and server are roles, not different kinds of computers.** A computer can be a client for one connection and a server for another.

## 4. Commands / Examples

Start by observing your current system. These commands inspect configuration; they do not change it.

List network interfaces and their link state:

~~~bash
ip -br link
~~~

Show assigned IP addresses:

~~~bash
ip -br address
~~~

Inspect routes, including the default route:

~~~bash
ip route
~~~

Ask the system to resolve a hostname:

~~~bash
getent hosts example.com
~~~

List listening TCP and UDP sockets:

~~~bash
ss -tuln
~~~

What to notice:

- `ip -br link` shows interface names and whether links are up.
- `ip -br address` shows addresses assigned to interfaces.
- `ip route` shows where traffic is sent.
- `getent hosts` uses the system's name-service configuration; its answer may come from a local hosts file or DNS.
- `ss -tuln` shows local listening sockets. A listening socket does not automatically mean it is reachable from another computer.

**Remember:** `ip` from iproute2 is used to inspect and manage interfaces and routes. Do not experiment with `ip addr add`, `ip link set` or route-changing commands on a machine whose connectivity you need.

## 5. Try It Yourself

Run the five inspection commands above and record:

1. One network interface name.
2. Whether that interface is up.
3. One IP address assigned to it (do not share public or private network details unnecessarily).
4. Whether a default route is present.
5. The result returned for `example.com`.
6. One listening TCP or UDP port, if any are listed.

If the machine is offline or a command is unavailable, note that instead of changing network settings.

## 6. Mini Challenge

Explain, in your own words, how a laptop could reach a website using its hostname.

Your explanation must correctly use these terms: **IP address, DNS, route, gateway, protocol and port**.

Then identify which commands in this lesson would help you inspect each part of your own system.

## 7. Quick Recap

- Interfaces connect a Linux system to networks.
- IP addresses identify endpoints; CIDR prefixes describe network boundaries.
- A gateway forwards traffic towards destinations outside the local network.
- DNS resolves names to addresses.
- TCP and UDP are transport protocols; ports identify application endpoints.
- A client requests a service; a server provides it.
- The `ip`, `getent` and `ss` commands help inspect networking state.

## 8. Next Step

Continue to [Network Inspection and Connectivity](02-network-inspection-and-connectivity.md). You will use read-only diagnostic commands to isolate where a connection is failing.

## 9. References

- [Ubuntu Server — Introduction to networking](https://ubuntu.com/server/docs/explanation/networking/introduction-to-networking/)
- [Ubuntu Server — Networking key concepts](https://ubuntu.com/server/docs/explanation/networking/networking-key-concepts/)
- [Ubuntu Server — Configuring networks](https://ubuntu.com/server/docs/how-to/networking/)
- [iproute2 — ip manual](https://man7.org/linux/man-pages/man8/ip.8.html)
- [ss manual](https://man7.org/linux/man-pages/man8/ss.8.html)

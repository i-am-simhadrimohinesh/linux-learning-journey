# Network Inspection and Connectivity

**Prerequisites:** [Networking Fundamentals](01-networking-fundamentals.md) and [Help and Manual Pages](../02-command-line-and-filesystem/02-help-and-man-pages.md)  
**Estimated time:** 22 minutes

## 1. Learning Objective

Use standard Linux tools to inspect interfaces, addresses, routes, DNS, listening sockets and basic connectivity. Follow a repeatable diagnostic order instead of guessing.

## 2. Concept

A connection can fail at several different points:

- The network interface may be down or disconnected.
- The system may not have a usable IP address.
- The route or default gateway may be missing or incorrect.
- The destination name may not resolve.
- A remote host may be unreachable.
- The application or destination port may not be listening or may be filtered.

One successful test does not prove that every layer works. A successful DNS lookup does not prove that the website's HTTPS service is reachable. A failed ping does not prove that the website is down, because networks may block ICMP echo traffic.

## 3. How It Works

Use this order when diagnosing a connection:

1. **Link:** Is the required interface present and up?
2. **Address:** Does it have an appropriate IP address?
3. **Route:** Does the system have a route towards the destination?
4. **IP reachability:** Can a basic IP-level test reach a known target?
5. **Name resolution:** Can the hostname be resolved?
6. **Application:** Can the expected service and port be reached?

Keep the target consistent while testing. A failure at one step narrows the investigation; it does not automatically identify the root cause.

The tools below are primarily diagnostic. Avoid changing routes, addresses, DNS settings or firewall rules until you understand the configuration and have a recovery path.

## 4. Commands / Examples

### Inspect interfaces and addresses

~~~bash
ip -br link
ip -br address
~~~

Look for the expected interface and an assigned address. `DOWN` may indicate an inactive interface; virtual machines and containers may show additional interfaces.

### Inspect routes

~~~bash
ip route
ip route get 1.1.1.1
~~~

`ip route get` asks the kernel which route it would use for a destination. The example address is a public resolver address; the command does not send traffic by itself.

### Test basic IP reachability

If your system has a default gateway, copy its address from `ip route` and test it:

~~~bash
ping -c 4 GATEWAY_IP
~~~

Replace `GATEWAY_IP` with the actual gateway address. `-c 4` sends four echo requests and then stops.

You may also test a known external IP:

~~~bash
ping -c 4 1.1.1.1
~~~

Ping uses ICMP. A timeout can mean the target or network blocks ICMP; it is not conclusive proof that TCP or an application service is unavailable.

### Check name resolution

~~~bash
getent ahosts example.com
~~~

This checks name resolution through the system's configured name-service path. The `/etc/hosts` file can provide a result even when DNS is not queried.

On Ubuntu systems that use systemd-resolved, you can inspect DNS status with:

~~~bash
resolvectl status
resolvectl query example.com
~~~

`resolvectl` may not be available on every distribution or minimal environment.

### Inspect listening and established sockets

~~~bash
ss -tuln
ss -tn state established
~~~

- `ss -tuln` lists listening TCP and UDP sockets.
- `ss -tn state established` lists established TCP connections.

A service may listen only on `127.0.0.1` or `::1`, which makes it available locally but not necessarily through the machine's network address.

### Test an application endpoint

If `curl` is installed, request only the response headers:

~~~bash
curl -I --max-time 8 https://example.com
~~~

This tests more than DNS: it attempts an HTTPS connection and displays response headers. A proxy, TLS issue, remote server policy or local network restriction may affect the result.

### Read command help

~~~bash
man ip
man ss
man ping
man getent
man curl
~~~

Some minimal systems do not have every manual page installed. Use the `--help` option or official documentation when a manual is unavailable.

## 5. Try It Yourself

Use a normal Linux machine with network access:

1. Run `ip -br link` and `ip -br address`.
2. Inspect `ip route`; identify the default gateway if present.
3. Run `ip route get 1.1.1.1`.
4. Ping your gateway with four packets, if one is configured.
5. Resolve `example.com` using `getent ahosts`.
6. Inspect listening sockets with `ss -tuln`.
7. If available, test HTTPS using `curl -I --max-time 8 https://example.com`.

Write down which steps succeeded. Do not interpret a blocked ping as a complete network outage.

## 6. Mini Challenge

A user reports: “I can reach a website by IP address, but its hostname does not work.”

Build a short diagnosis:

- Which layer is likely to need investigation?
- Which command from this lesson would you run first?
- What would a successful result tell you?
- Why should you avoid changing the gateway or interface before checking name resolution?

## 7. Quick Recap

- Diagnose from link and address through route, IP reachability, DNS and application.
- `ip` inspects interfaces and routes.
- `ping` tests ICMP reachability, not application availability.
- `getent` checks system name resolution.
- `ss` inspects sockets and connections.
- `curl` can test an application endpoint.
- A failed test is evidence to investigate, not always proof of one specific cause.

## 8. Next Step

Continue to [SSH and Key Authentication](03-ssh-and-key-authentication.md). You now have the network concepts and inspection tools needed to understand a secure remote connection.

## 9. References

- [Ubuntu Server — Introduction to networking](https://ubuntu.com/server/docs/explanation/networking/introduction-to-networking/)
- [Ubuntu Server — Configuring networks](https://ubuntu.com/server/docs/how-to/networking/)
- [Ubuntu Server — DNS](https://ubuntu.com/server/docs/how-to/networking/dns/)
- [ip manual](https://man7.org/linux/man-pages/man8/ip.8.html)
- [ss manual](https://man7.org/linux/man-pages/man8/ss.8.html)
- [ping manual](https://man7.org/linux/man-pages/man8/ping.8.html)
- [curl documentation](https://curl.se/docs/)

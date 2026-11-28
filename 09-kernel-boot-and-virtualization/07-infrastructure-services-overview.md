# Infrastructure Services Overview

**Prerequisites:** [Networking Fundamentals](../06-networking-and-remote-access/01-networking-fundamentals.md), [Network Inspection and Connectivity](../06-networking-and-remote-access/02-network-inspection-and-connectivity.md), [Remote Administration](../06-networking-and-remote-access/04-remote-administration.md), [Services and systemd](../07-storage-and-system-operations/04-services-and-systemd.md), [Logs and Log Management](../07-storage-and-system-operations/06-logs-and-log-management.md), [Linux Security Foundations](../08-security-and-troubleshooting/01-linux-security-foundations.md) and [Containers and Linux Isolation](06-containers-and-linux-isolation.md)  
**Estimated time:** 24 minutes

## 1. Learning Objective

Recognize the role of common infrastructure services, understand how they work together in a Linux environment and identify the ports and commands used to inspect them.

## 2. Concept

Infrastructure services provide reusable capabilities to applications, users and other systems.

| Service | Main responsibility | Common default port |
|---|---|---|
| DNS | Resolves names to IP addresses and provides other naming records. | 53 UDP and TCP |
| Web server | Accepts HTTP requests and serves pages or application responses. | 80 HTTP, 443 HTTPS |
| Reverse proxy | Receives client requests and forwards them to selected backend services. | Often 80/443 at the public edge |
| Database | Stores and retrieves structured or otherwise managed application data. | PostgreSQL 5432; MySQL 3306 |
| File sharing | Provides shared file access over a network, such as SMB or NFS. | SMB 445; NFS commonly 2049 |

These are common defaults, not fixed requirements. An administrator can configure services to use other ports, bind only to local addresses or communicate over private networks.

Other infrastructure examples include time synchronization, identity management, message queues, caching, monitoring and backup services.

## 3. How It Works

A typical web application can involve multiple services:

~~~text
User browser
    |
    | DNS lookup
    v
DNS resolver
    |
    | Website address
    v
Web server / reverse proxy
    |
    | Forward request to backend
    v
Application service
    |
    | Query / update
    v
Database
~~~

A simple request may work like this:

1. The client resolves a hostname through DNS.
2. The browser connects to the web server or reverse proxy over HTTP or HTTPS.
3. The proxy selects a backend application based on the hostname, path or configured rule.
4. The application performs business logic and may query a database.
5. The application returns a response through the proxy to the client.

A file-sharing service follows a different path. A client connects to an SMB or NFS service to access authorized shared directories. The service's access controls, network rules and filesystem permissions all matter.

Infrastructure services depend on each other. A website may be healthy at the web-server layer but still fail because DNS points to the wrong address, the backend is unavailable or the database cannot be reached.

## 4. Commands / Examples

### Inspect listening service ports

~~~bash
ss -tuln
~~~

Look for ports such as 53, 80, 443, 445, 2049, 3306 or 5432 if the related services are configured. Their absence is normal if those services are not installed or do not listen on the host.

### Resolve a service name

~~~bash
getent hosts example.com
~~~

This tests the system's name-resolution path. It does not prove that a web server is listening or that the application is healthy.

### Inspect an HTTP endpoint

~~~bash
curl -I --max-time 8 https://example.com
~~~

This requests response headers from a public HTTPS endpoint. For a real application, use its approved health endpoint or intended hostname.

### Inspect running system services

~~~bash
systemctl list-units --type=service --state=running
~~~

This shows running service units on a systemd-based host. It does not show every application process or remote service that the machine uses.

### Inspect the local mount view

~~~bash
findmnt
~~~

This helps identify filesystems and mount points that may support application or shared data storage.

### Inspect container workloads (optional)

~~~bash
docker ps
podman ps
~~~

Use only the command for a runtime already installed and approved on your machine.

| Command | What it helps answer |
|---|---|
| `ss -tuln` | Which local TCP/UDP ports are listening? |
| `getent hosts NAME` | Can the system resolve the service name? |
| `curl -I URL` | Does an HTTP(S) endpoint return a response? |
| `systemctl list-units` | Which systemd services are running? |
| `findmnt` | Which filesystems are mounted? |
| `docker ps` / `podman ps` | Which containers are running? |

## 5. Try It Yourself

On your own Linux machine or lab:

1. Inspect listening ports with `ss -tuln`.
2. Resolve a hostname with `getent hosts example.com`.
3. Request HTTPS response headers with `curl -I --max-time 8 https://example.com`.
4. List running system services.
5. Inspect mounted filesystems with `findmnt`.
6. If a container runtime is already installed, list its running containers.

Make a small table with three columns: **service**, **purpose** and **how I could check it**. Include at least DNS, a web server, a database and file sharing. Do not install infrastructure services just to populate the table.

## 6. Mini Challenge

A website cannot load. The DNS lookup succeeds, the reverse proxy is listening on HTTPS, but the application returns an error when it queries its database.

Explain the path of the request and identify which components you would inspect next. Include the service status, logs, backend connection and database availability in your investigation.

## 7. Quick Recap

- DNS resolves names; web servers handle HTTP requests; reverse proxies route requests to backends.
- Applications use databases to store and retrieve data.
- SMB and NFS provide network file-sharing capabilities.
- Port numbers are common defaults, not proof that a service exists or is reachable.
- Services depend on networking, permissions, storage and other services.
- Use listening sockets, systemd status, logs and application checks to understand a service path.

## 8. Next Step

You have completed all nine learning levels in the Linux Learning Journey. Continue with the [Practical Labs and Projects](../ROADMAP.md#practical-labs-and-projects) in the roadmap to apply the concepts together.

## 9. References

- [Ubuntu Server documentation](https://ubuntu.com/server/docs/)
- [Ubuntu Server — DNS](https://ubuntu.com/server/docs/how-to/networking/dns/)
- [systemd documentation](https://www.freedesktop.org/software/systemd/man/latest/)
- [PostgreSQL documentation](https://www.postgresql.org/docs/)
- [MySQL documentation](https://dev.mysql.com/doc/)
- [Samba documentation](https://www.samba.org/samba/docs/)
- [NFS — Linux man-pages](https://man7.org/linux/man-pages/man5/nfs.5.html)

# Lab 05 — Network and Remote Access

**Difficulty:** Intermediate  
**Estimated time:** 50–70 minutes  
**Prerequisites:** Level 06 — Networking and Remote Access  
**Environment:** Ubuntu LTS or another Linux distribution. WSL supports most inspection exercises; SSH server exercises require a reachable second Linux system or a separate VM.

## Scenario

You need to investigate whether a Linux machine has working network configuration, can resolve hostnames, can reach another host and can establish a secure remote connection. You will collect evidence layer by layer rather than assuming that one failed command means the entire network is down.

This lab uses read-only network inspection and a small SSH practice setup. Do not scan networks or connect to systems unless you own them or have permission.

## Learning objectives

By the end, you should be able to:

- Inspect network interfaces, addresses and routes.
- Understand the role of the default gateway and DNS resolver.
- Test name resolution and basic connectivity.
- Inspect listening sockets and identify the process using a port where permitted.
- Understand SSH client configuration and host-key prompts.
- Generate a dedicated practice key and use it without overwriting existing keys.
- Transfer a harmless file to an authorized remote Linux host.

## 1. Inspect network interfaces

List the network interfaces and their current state:

~~~bash
ip link
ip address
~~~

Look for:
- Interface names such as `lo`, `eth0`, `ens...` or `wlan0`.
- The state of each interface.
- IPv4 addresses shown with `inet`.
- IPv6 addresses shown with `inet6`.

The loopback interface (`lo`) is used by the machine to communicate with itself. Other names vary by hardware, distribution, VM and WSL configuration.

Display a concise address summary:

~~~bash
ip -brief address
~~~

**Check your understanding:** Which interface has your primary network address? Is the loopback interface present?

## 2. Inspect routes and the default gateway

Run:

~~~bash
ip route
ip -6 route
~~~

The routing table tells Linux where to send packets. A line beginning with `default` identifies the default route, commonly through a router or virtual network gateway.

To display only the IPv4 default route:

~~~bash
ip route show default
~~~

A machine can have an IP address but still lack a working route beyond its local network. Record the default gateway if one is shown. Do not change routes during this lab.

## 3. Inspect DNS configuration

Read the resolver configuration:

~~~bash
cat /etc/resolv.conf
~~~

Depending on your distribution, this file may be managed by NetworkManager, systemd-resolved, WSL or another component. It may point to a local stub resolver rather than showing the upstream DNS server directly.

If available, inspect systemd-resolved:

~~~bash
resolvectl status
~~~

If the command is unavailable, record that and continue. Do not install or reconfigure a resolver just for this lab.

Query a hostname:

~~~bash
getent hosts example.com
~~~

If `dig` or `nslookup` is already installed, you may also try:

~~~bash
dig example.com
nslookup example.com
~~~

These optional tools may not be installed by default. `getent` is sufficient for this exercise because it uses the system's configured name-service lookup path.

**Check your understanding:** Does the hostname resolve to one or more addresses? If not, is the issue necessarily DNS, or could the machine have no working network connection?

## 4. Test connectivity carefully

First test the local network stack:

~~~bash
ping -c 4 127.0.0.1
~~~

Then, if your route table shows a gateway, test that gateway by replacing the example address below with the gateway address from your own output:

~~~bash
ping -c 4 GATEWAY_IP_ADDRESS
~~~

Next, test a public IP address:

~~~bash
ping -c 4 1.1.1.1
~~~

Finally, test a hostname:

~~~bash
ping -c 4 example.com
~~~

Some networks block ICMP echo requests. A failed ping therefore does not prove that a host or service is unavailable. Compare the results from name resolution, routing and other permitted connectivity checks.

If curl is installed, make a simple HTTPS request:

~~~bash
curl -I --max-time 10 https://example.com
~~~

This requests response headers rather than downloading the page. A network proxy, firewall, captive portal or certificate configuration can affect the result. Do not bypass TLS verification to make a test pass.

## 5. Inspect listening sockets and ports

List listening TCP and UDP sockets:

~~~bash
ss -tuln
~~~

Options:
- `-t`: TCP sockets.
- `-u`: UDP sockets.
- `-l`: listening sockets.
- `-n`: show numeric addresses and port numbers.

To include process details where your account has permission:

~~~bash
ss -tulpn
~~~

Some process details may be hidden unless you have elevated privileges. Do not use sudo unless you have a clear reason and authorization.

A listening socket means a program has bound to an address and port. It does not automatically mean the application is reachable from another machine; firewall rules, routing and application configuration also matter.

## 6. Inspect SSH client availability and configuration

Check whether the SSH client is available:

~~~bash
ssh -V
~~~

Inspect the client configuration if it exists:

~~~bash
test -f "$HOME/.ssh/config" && cat "$HOME/.ssh/config"
~~~

List SSH-related files without printing private key contents:

~~~bash
ls -la "$HOME/.ssh"
~~~

Never display, paste or upload a private key. Files ending in `.pub` are public keys; files without that suffix may be private keys and must be protected.

## 7. Create a dedicated practice SSH key

Only do this if you have access to a second Linux system you are authorized to connect to. Create a new key with a dedicated filename so you do not overwrite an existing default key:

~~~bash
KEY="$HOME/.ssh/linux-lab-ed25519"

if ! command -v ssh-keygen >/dev/null 2>&1; then
    printf 'ssh-keygen is not available; skip this optional exercise.\\n'
elif [[ -e "$KEY" || -e "$KEY.pub" ]]; then
    printf 'Practice key path already exists. Inspect it and choose a different filename; do not overwrite it.\\n'
else
    mkdir -p "$HOME/.ssh" &&
        ssh-keygen -t ed25519 -f "$KEY" -C "linux-learning-lab"
fi
~~~

If the practice key path already exists, stop this exercise at that point. Choose a different filename and replace `linux-lab-ed25519` consistently in the remaining commands; do not overwrite an existing key.

Choose a passphrase when prompted. The command creates:
- `linux-lab-ed25519`: private key. Keep it secret.
- `linux-lab-ed25519.pub`: public key. This is the one you can install on the authorized remote account.

Display only the public key:

~~~bash
cat "$HOME/.ssh/linux-lab-ed25519.pub"
~~~

Install that public key on your own authorized remote account using the provider's documented process or `ssh-copy-id` if available:

~~~bash
ssh-copy-id -i "$HOME/.ssh/linux-lab-ed25519.pub" USERNAME@REMOTE_HOST
~~~

Replace both placeholders with the account and hostname or IP address of a system you own or are authorized to administer. If `ssh-copy-id` is unavailable, follow the remote host's approved public-key installation procedure. Do not copy the private key to the remote machine.

## 8. Connect and verify the remote host

Connect using the dedicated private key:

~~~bash
ssh -i "$HOME/.ssh/linux-lab-ed25519" USERNAME@REMOTE_HOST
~~~

The first connection may ask you to verify the host key. Check the host fingerprint using a trusted channel or the remote administrator's published instructions before accepting it. Do not blindly accept an unexpected host-key change; it can indicate that the remote host was rebuilt or that the connection is being intercepted.

After connecting, run a few read-only commands:

~~~bash
whoami
hostname
pwd
ip -brief address
exit
~~~

The `exit` command closes the remote shell.

If you do not have a second system, skip the connection step. You can still complete the network inspection and SSH client exercises. WSL users may need a VM or another authorized host because an SSH server is not necessarily enabled locally.

## 9. Transfer a harmless test file

Create a small file locally:

~~~bash
mkdir -p "$HOME/linux-practice/network-lab"
printf 'Linux remote transfer practice.\n' > "$HOME/linux-practice/network-lab/transfer-test.txt"
~~~

If you have completed SSH setup, copy the file to a directory in your own remote account:

~~~bash
scp -i "$HOME/.ssh/linux-lab-ed25519" "$HOME/linux-practice/network-lab/transfer-test.txt" USERNAME@REMOTE_HOST:~/
~~~

Connect and verify that the file arrived:

~~~bash
ssh -i "$HOME/.ssh/linux-lab-ed25519" USERNAME@REMOTE_HOST
ls -l ~/transfer-test.txt
cat ~/transfer-test.txt
exit
~~~

If the remote host does not permit SCP or uses a restricted account, follow its approved transfer method instead.

## 10. Mini challenge

Create a short network investigation report:

1. Record your active interface and IP address.
2. Record the default route, if present.
3. Record the DNS resolver configuration method you can identify.
4. Run a hostname lookup and record whether it succeeds.
5. Compare the results of loopback, gateway (if present), public-IP and hostname connectivity tests.
6. Record the listening TCP/UDP ports shown by `ss -tuln`.
7. If you have an authorized remote host, connect with your dedicated key and transfer the test file.
8. Explain one reason why a failed ping does not necessarily mean a service is down.

Do not publish public IP addresses, internal hostnames, usernames, SSH configuration or network details from a work environment.

## Quick recap

- `ip` inspects interfaces, addresses and routes.
- A default route provides a path for traffic outside directly connected networks.
- DNS resolves hostnames to addresses; `getent hosts` tests the system lookup path.
- ICMP ping is useful but may be blocked.
- `ss` shows socket and port information.
- SSH provides encrypted remote access; verify host keys and protect private keys.
- SCP transfers files over SSH to an authorized remote account.

## Next step

Continue to [Lab 06 — Automated Backup and Reporting](06-automated-backup-and-reporting.md) after completing Levels 03, 05 and 07.

## Safety notes

- Only connect to systems you own or are explicitly authorized to access.
- Do not scan public or corporate networks as part of this lab.
- Never share private SSH keys or paste them into chat, tickets or public repositories.
- Verify unexpected SSH host-key changes through a trusted channel.
- Do not change firewall, routing or DNS settings during this investigation.
- Network tests may be affected by VPNs, proxies, WSL, containers, firewalls and ICMP filtering.

## References

- [ip — Linux manual page](https://man7.org/linux/man-pages/man8/ip.8.html)
- [ss — Linux manual page](https://man7.org/linux/man-pages/man8/ss.8.html)
- [OpenSSH client manual](https://man.openbsd.org/ssh)
- [OpenSSH key generation manual](https://man.openbsd.org/ssh-keygen)
- [OpenSSH secure file copy manual](https://man.openbsd.org/scp)

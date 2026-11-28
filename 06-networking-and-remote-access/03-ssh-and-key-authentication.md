# SSH and Key Authentication

**Prerequisites:** [Networking Fundamentals](01-networking-fundamentals.md), [Network Inspection and Connectivity](02-network-inspection-and-connectivity.md), [Users and Account Management](../04-users-processes-and-software/01-users-and-account-management.md) and [Permissions and Ownership](../04-users-processes-and-software/03-permissions-and-ownership.md)  
**Estimated time:** 22 minutes

## 1. Learning Objective

Understand what SSH does, how a client connects to an SSH server, how server identity is checked and how public-key authentication works.

## 2. Concept

**SSH (Secure Shell)** is a protocol for securely accessing another computer over a network. It can provide an interactive terminal, run a remote command and support secure file transfer.

SSH uses a client/server model:

- **SSH client:** The program you run to initiate a connection (`ssh`).
- **SSH server:** The remote system accepting SSH connections; its server process is commonly called `sshd`.
- **Host key:** A key the server uses to identify itself to clients.
- **User key pair:** A public/private key pair that can authenticate a user.

SSH commonly uses TCP port 22 by default. A server can be configured differently, so do not assume every SSH server uses that port.

Two different identity checks matter:

1. **Server identity:** The client checks the server's host key. This helps detect an unexpected server.
2. **User authentication:** The server checks whether the connecting user is allowed to log in, for example using a password or public key.

Do not confuse a server's host key with your personal user key.

## 3. How It Works

A public/private key pair contains two related keys:

- The **private key** stays under your control on your client machine. Protect it and never send it to another person or server.
- The **public key** can be placed on a server account in `~/.ssh/authorized_keys`.

With public-key authentication, the server verifies that the client controls the matching private key without receiving the private key itself.

When you connect to a server for the first time, SSH may ask you to trust its host-key fingerprint. Verify that fingerprint through a trusted channel, such as an administrator or a separately authenticated inventory. Do not blindly accept a key when the server's identity is uncertain.

Known host keys are recorded in `~/.ssh/known_hosts`. If SSH later reports that a host key has changed, stop and verify the reason before proceeding. A rebuild can legitimately change a key, but an unexpected change can also indicate that you are reaching the wrong system.

A passphrase can protect a private key at rest. `ssh-agent` can hold an unlocked key temporarily so you do not have to enter its passphrase for every connection.

## 4. Commands / Examples

These commands assume you are using a Linux SSH client and have permission to access the target host.

### Check that the SSH client is available

~~~bash
ssh -V
~~~

### Create an Ed25519 key pair

First check whether the default key files already exist:

~~~bash
ls -l ~/.ssh/id_ed25519 ~/.ssh/id_ed25519.pub
~~~

If either file exists, do not overwrite it. Choose a different filename for this lab by using the `-f` option (for example, `-f ~/.ssh/linux-learning-lab_ed25519`) and use that same key path in the later `ssh-copy-id`, `ssh -i`, `ssh-add` and permission commands.

If the default key files do not exist, create the key pair:

~~~bash
ssh-keygen -t ed25519 -C "linux-learning-lab"
~~~

Accept the default file location and set a passphrase when prompted.

By default:

- Private key: `~/.ssh/id_ed25519`
- Public key: `~/.ssh/id_ed25519.pub`

List the files without displaying the private key:

~~~bash
ls -l ~/.ssh
~~~

Never paste, upload or share the contents of `id_ed25519`.

### Copy your public key to an authorized account

~~~bash
ssh-copy-id -i ~/.ssh/id_ed25519.pub username@server-address
~~~

Replace both placeholders with the account and host you were explicitly authorized to access. This command normally asks for the remote account's password once so it can add your public key to `authorized_keys`.

### Connect to the server

~~~bash
ssh username@server-address
~~~

To choose a specific private key:

~~~bash
ssh -i ~/.ssh/id_ed25519 username@server-address
~~~

On first connection, verify the displayed host-key fingerprint with the server administrator or another trusted source before accepting it.

### Inspect a saved host key

~~~bash
ssh-keygen -F server-address
~~~

This searches `known_hosts` for the specified host. It does not prove the host is currently trustworthy; compare a fingerprint using a trusted source.

### Use ssh-agent (optional)

Start an agent in the current shell session:

~~~bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
ssh-add -l
~~~

The agent holds the unlocked key for use by SSH tools. Do not use an agent on a shared or untrusted machine without understanding the risks.

### File and directory permissions

SSH checks permissions on key-related files. Your private key should not be readable by other users:

~~~bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/id_ed25519
chmod 644 ~/.ssh/id_ed25519.pub
~~~

Only apply these commands to your own `.ssh` directory and key files.

## 5. Try It Yourself

Use two Linux machines or a disposable Linux VM that you control. The target must have an SSH server installed and reachable.

1. Check `ssh -V` on the client.
2. Generate a new Ed25519 key pair for the lab.
3. Confirm that the public and private key files exist; do not display the private key.
4. Copy only the public key to your authorized test account with `ssh-copy-id`.
5. Verify the host-key fingerprint through a trusted channel before accepting it.
6. Connect with `ssh username@server-address`.
7. Exit the remote session with `exit`.

If you do not have a second Linux system, study the connection sequence and complete key generation locally. Do not attempt access to an unrelated public server.

## 6. Mini Challenge

Explain the difference between these three files:

- `id_ed25519`
- `id_ed25519.pub`
- `known_hosts`

Then answer: Why is it unsafe to accept a changed host key without checking with the system owner?

## 7. Quick Recap

- SSH provides secure remote access using a client and server.
- The server process is commonly `sshd`; the client command is `ssh`.
- Host keys help the client verify server identity.
- Public-key authentication uses a public key on the server and a protected private key on the client.
- Keep private keys private; protect them with suitable file permissions and a passphrase.
- Verify host-key fingerprints through a trusted channel.
- `ssh-agent` can temporarily hold unlocked keys.

## 8. Next Step

Continue to [Remote Administration](04-remote-administration.md). You will use an authenticated SSH connection for remote commands, file transfer and a reusable client configuration.

## 9. References

- [Ubuntu Server — OpenSSH server and key authentication](https://ubuntu.com/server/docs/how-to/security/openssh/)
- [OpenSSH Manual Pages](https://www.openssh.org/manual.html)
- [ssh manual](https://man7.org/linux/man-pages/man1/ssh.1.html)
- [ssh-keygen manual](https://man7.org/linux/man-pages/man1/ssh-keygen.1.html)
- [ssh-agent manual](https://man7.org/linux/man-pages/man1/ssh-agent.1.html)

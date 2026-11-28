# Remote Administration

**Prerequisites:** [SSH and Key Authentication](03-ssh-and-key-authentication.md), [File and Directory Operations](../02-command-line-and-filesystem/04-file-and-directory-operations.md), [Users and Account Management](../04-users-processes-and-software/01-users-and-account-management.md), [Permissions and Ownership](../04-users-processes-and-software/03-permissions-and-ownership.md) and [Package Management](../04-users-processes-and-software/06-package-management.md)  
**Estimated time:** 24 minutes

## 1. Learning Objective

Use SSH to run commands on an authorized Linux host, transfer files securely, simplify connections with an SSH client configuration and recognize the basic requirements for an SSH server.

## 2. Concept

**Remote administration** means managing a computer from another system over a network. SSH lets an administrator work without sitting at the remote machine.

Common tasks include:

- Running commands on a remote system.
- Inspecting the remote hostname, account and uptime.
- Copying files to or from the remote system.
- Opening an interactive shell.
- Connecting with saved host aliases and key settings.

Remote access does not automatically grant administrator privileges. Log in with an authorized account and use `sudo` only for tasks that require elevated privileges and are permitted by the system owner.

Only connect to systems you own or have explicit permission to administer.

## 3. How It Works

An SSH connection has already authenticated the server and user before remote commands or file transfers begin.

For remote administration:

1. The client resolves the server name and reaches the SSH service.
2. SSH verifies the server host key and authenticates the user.
3. The remote system runs the requested command under that user's account.
4. For file transfers, SSH protects the transfer channel while the client and server exchange data.

Common tools:

| Tool | Purpose |
|---|---|
| `ssh` | Open an interactive remote shell or run a remote command. |
| `scp` | Copy files between local and remote systems over SSH. |
| `sftp` | Start an interactive file-transfer session over SSH. |
| `~/.ssh/config` | Store per-host client settings such as hostname, username and identity file. |

The SSH client configuration is stored on the client machine. It does not change the server's SSH configuration.

## 4. Commands / Examples

The examples use placeholders. Replace them with the address and account for your authorized lab host.

### Run a command remotely

~~~bash
ssh username@server-address 'hostname'
ssh username@server-address 'whoami'
ssh username@server-address 'uptime'
~~~

Run several simple commands in one remote session:

~~~bash
ssh username@server-address 'hostname; whoami; uptime'
~~~

The commands run on the remote host, not on your local machine. To open an interactive shell, omit the command:

~~~bash
ssh username@server-address
~~~

### Copy files with scp

Copy a local file to the remote user's home directory:

~~~bash
scp ./notes.txt username@server-address:~/
~~~

Copy a remote file to the current local directory:

~~~bash
scp username@server-address:~/notes.txt ./
~~~

Copy a directory recursively:

~~~bash
scp -r ./lab-notes username@server-address:~/
~~~

Check the source and destination carefully before copying. Do not overwrite important files during practice.

### Transfer files with sftp

Start an interactive session:

~~~bash
sftp username@server-address
~~~

At the `sftp>` prompt:

~~~text
pwd
lpwd
ls
lls
put notes.txt
get remote-report.txt
bye
~~~

- `pwd` and `ls` show the remote working directory and files.
- `lpwd` and `lls` show the local working directory and files.
- `put` uploads a file; `get` downloads one.
- `bye` closes the session.

### Create a reusable SSH client alias

Create or edit the client configuration:

~~~bash
mkdir -p ~/.ssh
chmod 700 ~/.ssh
nano ~/.ssh/config
~~~

Add a host block, replacing the values with your own lab details:

~~~sshconfig
Host lab-server
    HostName YOUR_SERVER_IP_OR_DNS_NAME
    User YOUR_REMOTE_USERNAME
    IdentityFile ~/.ssh/id_ed25519
    IdentitiesOnly yes
~~~

Protect the configuration file:

~~~bash
chmod 600 ~/.ssh/config
~~~

Connect using the alias:

~~~bash
ssh lab-server
scp ./notes.txt lab-server:~/
sftp lab-server
~~~

The alias is local to your client account. Do not put passwords or private-key contents in this file.

### Basic SSH server setup on Ubuntu (optional)

For a Linux machine you administer and intend to use as a server, install the OpenSSH server package:

~~~bash
sudo apt update
sudo apt install openssh-server
~~~

Check whether the SSH service is running:

~~~bash
sudo systemctl status ssh
~~~

This is a first look at service management; service units and systemd operations are covered in Level 07.

If you need to inspect the server configuration, Ubuntu uses `/etc/ssh/sshd_config` and supports configuration snippets under `/etc/ssh/sshd_config.d/`. Before applying any server configuration change, validate the syntax:

~~~bash
sudo sshd -t
~~~

Only reload a service after a valid configuration and with a recovery path available. Keep an existing working session open while testing remote-access changes. Detailed SSH hardening and firewall configuration are covered in Level 08.

## 5. Try It Yourself

On two Linux systems or a disposable VM that you control:

1. Connect to the remote host using the SSH alias from this lesson.
2. Run `hostname` and `whoami` remotely.
3. Create a small text file locally and copy it to the remote home directory with `scp`.
4. Open an SFTP session and list the remote directory.
5. Download a file from the remote system.
6. Verify the transferred files on both systems.
7. Close all remote sessions.

If you have only one Linux system, create the client configuration and practise its syntax, but do not assume that a local SSH client means an SSH server is installed.

## 6. Mini Challenge

A teammate needs to upload a report to an authorized Linux server and then run a command that checks the report's presence.

Write the three commands you would use:

1. Connect or run a remote command.
2. Copy the report to the remote host.
3. Verify the file on the remote host.

Then explain why the SSH client alias helps but does not replace server authentication.

## 7. Quick Recap

- SSH can open a remote shell or execute a remote command.
- Use `scp` for copying and `sftp` for interactive file transfers.
- `~/.ssh/config` stores client-side connection settings.
- Remote commands run with the permissions of the authenticated user.
- Install an SSH server only on a system you administer.
- Validate server configuration before applying changes.
- Keep a recovery path when changing remote-access settings.

## 8. Next Step

Level 06 is complete. Continue to the [Learning Roadmap](../ROADMAP.md) and proceed to Level 07 — Storage and System Operations when those lessons are published.

## 9. References

- [Ubuntu Server — OpenSSH](https://ubuntu.com/server/docs/how-to/security/openssh/)
- [OpenSSH Manual Pages](https://www.openssh.org/manual.html)
- [scp manual](https://man7.org/linux/man-pages/man1/scp.1.html)
- [sftp manual](https://man7.org/linux/man-pages/man1/sftp.1.html)
- [ssh_config manual](https://man7.org/linux/man-pages/man5/ssh_config.5.html)
- [sshd_config manual](https://man7.org/linux/man-pages/man5/sshd_config.5.html)

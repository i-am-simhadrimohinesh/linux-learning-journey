# Users and Account Management

**Prerequisites:** [File and Directory Operations](../02-command-line-and-filesystem/04-file-and-directory-operations.md)  
**Estimated time:** 18 minutes

## 1. Learning Objective

Understand what a Linux user account represents, how Linux identifies users and how to inspect and manage accounts in a safe lab.

## 2. Concept

A **user account** represents an identity on a Linux system. It helps the system decide who is running a program and whose files or resources are being accessed.

Each user has a numeric **user ID (UID)**. The account also has details such as a username, home directory and login shell.

Common account types include:

- **Root account:** The administrator identity with broad system privileges; its UID is normally 0.
- **Regular user:** An account used by a person for everyday work.
- **System/service account:** An identity used by system software or a service rather than a person logging in interactively.

A username is a readable label. The UID is the numeric identity used by the operating system.

Administrative commands may require `sudo`. It runs an authorized command with elevated privileges; it does not mean you should use the root account for everyday work.

## 3. How It Works

Local account information is commonly stored in system account databases such as `/etc/passwd`. Linux can also obtain account information from other configured sources through its Name Service Switch (NSS), so tools such as `getent` are useful.

A passwd entry contains fields for the username, password placeholder, UID, primary GID, comment, home directory and login shell.

The password hash is not normally stored in `/etc/passwd`; protected password information is kept separately, commonly in `/etc/shadow`.

A user can own files and run processes. Groups, which organize users for shared access, are the subject of the next lesson.

## 4. Commands / Examples

Inspect your current identity:

~~~bash
whoami
id
id root
~~~

Look up account information:

~~~bash
getent passwd
getent passwd root
getent passwd nobody
~~~

Show the root account entry:

~~~bash
grep '^root:' /etc/passwd
~~~

Create a practice user on Ubuntu/Debian:

~~~bash
sudo adduser linuxlearner
id linuxlearner
getent passwd linuxlearner
~~~

`adduser` asks for a password and optional account details. On other distributions, account creation commonly uses `useradd`; options and defaults can differ.

Remove only the practice account when finished, if you created it:

~~~bash
sudo deluser linuxlearner
~~~

This removes the account but normally leaves its home directory. Inspect and decide separately what to do with retained files.

| Command | What it does |
|---|---|
| `whoami` | Prints the current username. |
| `id` | Shows the current UID and group IDs. |
| `getent passwd name` | Looks up an account through the configured account database. |
| `adduser` | Ubuntu/Debian interactive account creation helper. |
| `useradd` | Low-level account creation command commonly available across distributions. |
| `passwd` | Changes a user's password. |
| `deluser` / `userdel` | Removes an account; options and defaults differ. |

**Safety:** Do not modify or delete built-in system accounts. Create and remove only a clearly named practice account in a lab you control. Do not display or share password hashes from `/etc/shadow`.

## 5. Try It Yourself

1. Run `whoami` and `id` to inspect your current identity.
2. Run `getent passwd root` and identify the username, UID, home directory and shell fields.
3. If you have an isolated Ubuntu VM and administrator access, create a practice user named `linuxlearner`.
4. Inspect the new account with `id` and `getent passwd`.
5. Remove only that practice account after the exercise, keeping or removing its home directory deliberately.

If you cannot create accounts in your environment, complete the read-only inspection tasks.

## 6. Mini Challenge

Find the account entry for `root` and one regular account on your system.

Write down their usernames, UIDs and home directories. Explain why the UID is important even though people usually work with usernames.

## 7. Quick Recap

- A Linux user account represents an identity.
- UID is the numeric identity; username is the human-readable name.
- Root normally has UID 0 and broad administrative privileges.
- System accounts may be used by software and services.
- `id` and `getent` are useful for inspecting accounts.

## 8. Next Step

Continue to [Groups and Membership](02-groups-and-membership.md).

## 9. References

- [Ubuntu — User management](https://ubuntu.com/server/docs/how-to/security/user-management/)
- [Linux man-pages — passwd(5)](https://man7.org/linux/man-pages/man5/passwd.5.html)
- [Linux man-pages — useradd(8)](https://man7.org/linux/man-pages/man8/useradd.8.html)

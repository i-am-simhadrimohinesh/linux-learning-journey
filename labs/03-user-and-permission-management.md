# Lab 03 — User and Permission Management

**Difficulty:** Intermediate  
**Estimated time:** 45–60 minutes  
**Prerequisites:** Level 04 — Users, Processes and Software  
**Environment:** Ubuntu LTS, another Linux distribution, WSL, or a disposable Linux VM

## Scenario

You are preparing a small shared workspace. One area must remain private to its owner, while another area is intended for a project group. You will inspect account identities, practise ownership and permissions, and verify the result.

This lab separates commands that any normal user can run from optional account-administration tasks that require administrator privileges. You can complete the core permission exercises without creating or modifying system accounts.

## Learning objectives

By the end, you should be able to:

- Identify the current user, UID and group memberships.
- Explain the difference between a user, a group, a primary group and supplementary groups.
- Read basic account and group information.
- Interpret owner, group and other permission bits.
- Change permissions and, where permitted, ownership.
- Explain why administrator privileges are needed for some account changes.

## 1. Inspect your current identity

Start by checking which account your shell is using:

~~~bash
whoami
id
groups
~~~

- `whoami` prints the current login name.
- `id` displays the user ID (UID), primary group ID (GID) and group memberships.
- `groups` lists the groups associated with the current user.

Now inspect the account and group database entries:

~~~bash
getent passwd "$USER"
getent group
~~~

A passwd entry has fields separated by colons. The important fields include login name, UID, primary GID, home directory and login shell. A group entry includes the group name, GID and listed supplementary members.

You can inspect the local files directly:

~~~bash
less /etc/passwd
less /etc/group
~~~

These files contain account and group metadata, not users' plaintext passwords. Password hashes are not stored in /etc/passwd on a normal modern Linux system.

**Check your understanding:** Which number in the output of `id` is your UID? Which group is your primary group?

## 2. Create a practice workspace

Keep all files for this lab under your home directory:

~~~bash
mkdir -p "$HOME/linux-practice/permissions-lab/private"
mkdir -p "$HOME/linux-practice/permissions-lab/shared"
cd "$HOME/linux-practice/permissions-lab"
pwd
~~~

Create sample files:

~~~bash
printf 'Private notes for the owner.\n' > private/notes.txt
printf 'Project handover notes.\n' > shared/handover.txt
ls -l private shared
~~~

The `-l` option shows a long listing, including the file type, permission bits, owner and group.

## 3. Read permission bits

Run:

~~~bash
ls -l private/notes.txt shared/handover.txt
stat private/notes.txt
~~~

A permission string such as `-rw-r--r--` has a file-type character followed by three permission groups:

| Part | Applies to | Meaning |
|---|---|---|
| First three permission characters | Owner | What the file owner may do |
| Next three | Group | What members of the file's group may do |
| Last three | Others | What all other users may do |

For regular files:
- `r` means read the file's contents.
- `w` means modify the file's contents.
- `x` means execute the file as a program or script, subject to other requirements.
- `-` means that permission is not granted.

For directories, the meanings differ:
- Read allows listing directory entries.
- Write allows creating, deleting or renaming entries, subject to directory permissions and other controls.
- Execute allows traversing/searching the directory.

Do not assume that file permissions alone determine every access result; parent directory permissions and other security controls also matter.

## 4. Change file permissions

First make the private notes readable and writable only by the owner:

~~~bash
chmod 600 private/notes.txt
ls -l private/notes.txt
~~~

The numeric permission values are built by adding:

| Value | Permission |
|---|---|
| 4 | Read |
| 2 | Write |
| 1 | Execute |

The three digits in `chmod 600` represent owner, group and others. So 6 means read + write, while 0 means no permissions.

Now make the handover file readable by everyone but writable only by its owner:

~~~bash
chmod 644 shared/handover.txt
ls -l shared/handover.txt
~~~

You can also use symbolic permissions:

~~~bash
chmod u=rw,go= shared/handover.txt
chmod g+r,o+r shared/handover.txt
ls -l shared/handover.txt
~~~

Here, `u` means owner, `g` means group and `o` means others. The operators `+`, `-` and `=` add, remove or set permissions.

**Try it:** Set the private file to `640`. Predict the owner, group and others access before checking with `ls -l`.

## 5. Understand group ownership

Every file has an owning user and an owning group. Inspect both:

~~~bash
ls -l shared/handover.txt
id
~~~

On a system where you have permission to change the group to one of your existing groups, you can use:

~~~bash
chgrp "$(id -gn)" shared/handover.txt
ls -l shared/handover.txt
~~~

This example selects your current primary group. It does not create a new group.

Changing a file's owning user normally requires administrator privileges or specific ownership capabilities. On a disposable VM, an administrator can practise with a dedicated test account and group as described in the optional section below. Do not change ownership of system files.

## 6. Optional: practise account and group administration in a disposable VM

**Skip this section if you are using a work machine, a shared computer, a production server, or an environment where you do not have explicit permission.** These commands change system account databases and require administrator privileges. WSL users may not have sudo access; the rest of the lab remains useful without this section.

On a disposable Ubuntu VM only, create a dedicated test group and user:

~~~bash
sudo groupadd labteam
sudo useradd -m -s /bin/bash labuser1
sudo usermod -aG labteam labuser1
id labuser1
getent group labteam
~~~

What these commands do:
- `groupadd` creates the lab group.
- `useradd -m` creates a user and its home directory.
- `usermod -aG` appends the user to a supplementary group. The `-a` is important: without it, `-G` can replace the user's existing supplementary group list.
- `id` and `getent` verify the resulting identity and membership.

Create a group-owned practice directory and file:

~~~bash
sudo mkdir -p /srv/permissions-lab
sudo chown root:labteam /srv/permissions-lab
sudo chmod 770 /srv/permissions-lab
sudo touch /srv/permissions-lab/team-notes.txt
sudo chown root:labteam /srv/permissions-lab/team-notes.txt
sudo chmod 660 /srv/permissions-lab/team-notes.txt
ls -ld /srv/permissions-lab
ls -l /srv/permissions-lab
~~~

The directory is accessible to its owner and group, and the file is readable and writable by its owner and group. Other users receive no permissions from these mode bits.

A new login session is generally needed for a user to receive updated supplementary group membership in that session. Do not use `usermod -G` without understanding its replacement behaviour.

## 7. Mini challenge

Using only the workspace under your home directory:

1. Create `private/credentials-example.txt` with harmless placeholder text. Never put a real password, API key or token in this lab.
2. Set its permissions to `600`.
3. Create `shared/team-plan.txt` with a short project note.
4. Set its permissions to `640`.
5. Use `ls -l` and `stat` to verify both files.
6. In your own words, explain what access the owner, group and others receive for each file.

**Expected permission modes:**

| File | Mode | Owner | Group | Others |
|---|---:|---|---|---|
| credentials-example.txt | 600 | Read, write | None | None |
| team-plan.txt | 640 | Read, write | Read | None |

## 8. Clean up

Remove only the practice directory you created for this lab:

~~~bash
cd "$HOME"
rm -r "$HOME/linux-practice/permissions-lab"
~~~

Read the path carefully before running the removal command. Do not replace it with a broad path or use it against a directory containing real work.

If you created the optional test account and group in your disposable VM, remove only those lab resources:

~~~bash
sudo userdel -r labuser1
sudo groupdel labteam
sudo rm /srv/permissions-lab/team-notes.txt
sudo rmdir /srv/permissions-lab
~~~

If the directory contains any unexpected files, inspect them before cleanup. Do not run these account-removal commands for any account other than the dedicated lab user created above.

## Quick recap

- A user has a UID; a group has a GID.
- A user has a primary group and may have supplementary groups.
- Each file has an owner, an owning group and permission bits for owner, group and others.
- File and directory permission bits have different practical effects.
- `chmod` changes permission bits; `chgrp` changes group ownership; `chown` changes ownership.
- Account administration affects the system and should be practised only in an authorized disposable environment.

## Next step

Continue to [Lab 04 — Process and Service Investigation](04-process-and-service-investigation.md) after completing Levels 04 and 07.

## Safety notes

- Do not experiment with account deletion or ownership changes on a production or shared machine.
- Do not change permissions on system directories such as /etc, /usr, /var or /.
- Do not store real credentials in practice files.
- Use sudo only when you understand the command and have authorization.
- The optional section is designed for a disposable VM, not a normal work environment.

## References

- [Ubuntu Server documentation — Users and groups](https://documentation.ubuntu.com/server/how-to/security/user-management/)
- [GNU Coreutils manual — chmod](https://www.gnu.org/software/coreutils/manual/html_node/chmod-invocation.html)
- [Linux man-pages — passwd(5)](https://man7.org/linux/man-pages/man5/passwd.5.html)
- [Linux man-pages — group(5)](https://man7.org/linux/man-pages/man5/group.5.html)
- [Linux man-pages — useradd(8)](https://man7.org/linux/man-pages/man8/useradd.8.html)

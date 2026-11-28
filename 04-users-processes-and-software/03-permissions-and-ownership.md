# Permissions and Ownership

**Prerequisites:** [File and Directory Operations](../02-command-line-and-filesystem/04-file-and-directory-operations.md), [Users and Account Management](01-users-and-account-management.md) and [Groups and Membership](02-groups-and-membership.md)  
**Estimated time:** 20 minutes

## 1. Learning Objective

Read Linux file permissions and understand how owners, groups and other users are granted read, write and execute access.

## 2. Concept

Every filesystem object has an owner and an associated group. Linux permissions control what the owner, members of the group and other users can do.

The three basic permission types are:

- **Read (`r`):** Read a file's contents.
- **Write (`w`):** Change a file's contents.
- **Execute (`x`):** Run an executable file.

For directories, the meanings are slightly different:

- Read: list the names in the directory.
- Write: create, remove or rename entries, normally together with execute access.
- Execute: traverse or access entries by name.

## 3. How It Works

Run `ls -l` to see a permission string such as:

~~~text
-rw-r----- 1 alex projectteam 120 Mar 10 10:00 report.txt
~~~

The first character indicates the object type. The next nine characters are three permission groups:

~~~text
- rw- r-- ---
  |   |   |
 owner group others
~~~

Numeric permissions use these values:

| Value | Permission |
|---|---|
| 4 | Read |
| 2 | Write |
| 1 | Execute |

Add the values for each category:

- `7` = read + write + execute.
- `6` = read + write.
- `5` = read + execute.
- `4` = read only.

For example, `640` means owner read/write, group read, and others no access.

## 4. Commands / Examples

Create a safe practice directory:

~~~bash
mkdir -p ~/permission-practice
cd ~/permission-practice
printf 'Project notes\n' > report.txt
mkdir shared
ls -l
~~~

Change permissions using numeric notation:

~~~bash
chmod 640 report.txt
ls -l report.txt
~~~

Change permissions using symbolic notation:

~~~bash
printf '#!/bin/sh\necho "Script is running"\n' > script.sh
chmod u+x script.sh
./script.sh
~~~

Add and then remove group write access to the report:

~~~bash
chmod g+w report.txt
chmod g-w report.txt
ls -l report.txt script.sh
~~~

Change ownership in a lab where the practice user and group exist:

~~~bash
sudo chown linuxlearner:projectteam report.txt
ls -l report.txt
~~~

Change only the group ownership:

~~~bash
sudo chgrp projectteam shared
ls -ld shared
~~~

Inspect the default permission mask:

~~~bash
umask
~~~

The umask removes permission bits from the defaults used when new files and directories are created. It does not directly change permissions on existing files.

| Command | What it does |
|---|---|
| `ls -l` | Displays owner, group and permissions. |
| `chmod` | Changes permission bits. |
| `chown` | Changes file owner and optionally group. |
| `chgrp` | Changes group ownership. |
| `umask` | Displays or changes the default permission mask. |

**Safety:** Practise inside your own directory. Avoid recursive permission changes and broad permissions such as `777`. Do not change permissions on system directories.

## 5. Try It Yourself

1. Create a file named `private.txt` in your practice directory.
2. Set its permissions to `600`.
3. Set another file to `644`.
4. Use `ls -l` to compare the results.
5. Create a directory and set its permissions to `750`.
6. Explain why a directory needs execute permission to be traversed.

If you created a practice user and group, inspect how ownership can be assigned to them. Do not change ownership of real system files.

## 6. Mini Challenge

Create a file named `team-notes.txt` with these requirements:

- Owner can read and write.
- Group can read.
- Others have no access.

Choose the numeric permission mode, apply it and verify the result with `ls -l`.

## 7. Quick Recap

- Linux checks permissions for owner, group and others.
- Read, write and execute mean different things for files and directories.
- Numeric permissions combine read `4`, write `2` and execute `1`.
- `chmod` changes permissions; `chown` and `chgrp` change ownership.
- `umask` affects default permissions for newly created objects.

## 8. Next Step

Continue to [Processes and Monitoring](04-processes-and-monitoring.md).

## 9. References

- [Ubuntu command-line cheat sheet](https://ubuntu.com/server/docs/reference/cli-cheatsheet/)
- [Linux man-pages — chmod(1)](https://man7.org/linux/man-pages/man1/chmod.1.html)
- [Linux man-pages — chown(1)](https://man7.org/linux/man-pages/man1/chown.1.html)

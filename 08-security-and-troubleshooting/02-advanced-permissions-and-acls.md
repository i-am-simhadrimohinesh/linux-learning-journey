# Advanced Permissions and ACLs

**Prerequisites:** [Users and Account Management](../04-users-processes-and-software/01-users-and-account-management.md), [Groups and Membership](../04-users-processes-and-software/02-groups-and-membership.md), [Permissions and Ownership](../04-users-processes-and-software/03-permissions-and-ownership.md) and [File and Directory Operations](../02-command-line-and-filesystem/04-file-and-directory-operations.md)  
**Estimated time:** 22 minutes

## 1. Learning Objective

Understand the setuid, setgid and sticky permission bits, learn when Access Control Lists (ACLs) are useful and practise viewing and setting ACL entries on test files.

## 2. Concept

Basic Linux permissions assign read, write and execute rights to the owner, group and others. Special permission bits and ACLs extend that model.

### Special permission bits

| Bit | On a file | On a directory |
|---|---|---|
| setuid | A program may run with the file owner's effective user ID, subject to system rules. | Usually has no useful general effect. |
| setgid | A program may run with the file's group ID, subject to system rules. | New entries commonly inherit the directory's group; subdirectories may inherit setgid. |
| sticky | Restricts removal/renaming in a shared writable directory, subject to ownership and privilege rules. | Users generally may remove or rename only files they own, the directory owner may do so, and privileged users can override. |

The sticky bit is commonly used on shared temporary directories such as `/tmp`. Setuid and setgid executables can be security-sensitive because they affect the identity under which a program accesses resources.

### Access Control Lists (ACLs)

An **ACL** lets you grant permissions to additional named users and groups, beyond the basic owner/group/other entries.

For example, a shared report could grant one named user read-only access without changing the file's owning group.

Important ACL terms:

- **Access ACL:** Controls access to an existing file or directory.
- **Default ACL:** An optional ACL on a directory that is inherited by newly created entries.
- **ACL mask:** Limits the effective permissions for named users, named groups and the owning group entry.

ACLs supplement the traditional permission bits; they do not bypass every other security check.

## 3. How It Works

Special bits appear in the execute positions when you inspect permissions with `ls -l`. For example:

- `s` in the owner's execute position indicates setuid (or setgid in the group position).
- `t` in the others' execute position indicates the sticky bit.

For directories, setgid is useful in shared project folders because new files can inherit the directory's group. The sticky bit is useful when many users can write to one directory but should not be able to remove each other's files.

ACL entries are viewed with `getfacl` and changed with `setfacl`. The effective permissions can be more restrictive than a named ACL entry appears to grant because the ACL mask applies to it.

When a file has an extended ACL, the permission bits shown by `ls -l` represent the ACL mask for the group-class permissions, not necessarily just the owning group's entry. A trailing `+` in the mode display commonly indicates an extended ACL.

## 4. Commands / Examples

### Inspect special permissions

~~~bash
ls -ld /tmp
stat -c '%A %a %n' /tmp
~~~

The exact output may vary by distribution and system configuration.

### Create a safe permissions practice area

~~~bash
mkdir -p "$HOME/acl-practice"
cd "$HOME/acl-practice"
touch report.txt
mkdir shared
~~~

Set and inspect the sticky bit on the practice directory:

~~~bash
chmod +t shared
ls -ld shared
~~~

Set and inspect setgid on a group collaboration directory:

~~~bash
chmod g+s shared
ls -ld shared
~~~

These changes affect only your practice directory. They do not create setuid or setgid executables.

### Inspect an ACL

~~~bash
getfacl report.txt
~~~

On Ubuntu, the ACL utilities may be installed with:

~~~bash
sudo apt install acl
~~~

### Add a named-user ACL entry

Replace `OTHER_USER` with an existing non-owner account on your lab machine:

~~~bash
setfacl -m u:OTHER_USER:r-- report.txt
getfacl report.txt
~~~

The named account receives read permission on this test file, subject to the ACL mask and directory traversal permissions.

To remove that named-user entry:

~~~bash
setfacl -x u:OTHER_USER report.txt
~~~

### Add a default ACL to a practice directory

Replace `OTHER_USER` with an existing lab account:

~~~bash
setfacl -m d:u:OTHER_USER:r-- shared
getfacl shared
~~~

New files or directories created inside `shared` can inherit the default ACL. The final effective permissions also depend on the creating program's requested mode and the ACL mask.

Remove the default entry after practice:

~~~bash
setfacl -x d:u:OTHER_USER shared
~~~

| Command | Purpose |
|---|---|
| `chmod +t DIR` | Sets the sticky bit on a directory. |
| `chmod g+s DIR` | Sets the setgid bit on a directory. |
| `getfacl PATH` | Displays access and default ACL entries. |
| `setfacl -m` | Adds or modifies ACL entries. |
| `setfacl -x` | Removes a selected ACL entry. |

Do not search for and remove special bits across the whole filesystem. System programs may rely on them. Never make a setuid executable as a practice exercise.

## 5. Try It Yourself

1. Create the practice directory and a file as shown above.
2. Inspect `/tmp` using `ls -ld` and `stat`.
3. Set the sticky bit on your practice `shared` directory.
4. Set the setgid bit on that directory.
5. View the file's ACL with `getfacl`.
6. Add a named-user ACL entry using an existing lab account.
7. Remove that ACL entry and remove the default ACL when finished.

If you do not have a second user account, inspect the examples and practise the sticky/setgid directory steps. Do not create an account on a managed machine without permission.

## 6. Mini Challenge

A shared directory must allow members of a project group to create files, ensure files inherit the project group and prevent one user from deleting another user's file.

Which directory permission bits help achieve these goals? When would a default ACL be useful? Explain why checking only `ls -l` may not reveal every effective ACL permission.

## 7. Quick Recap

- setuid and setgid affect execution identity under specific rules.
- setgid on a directory helps new entries inherit its group.
- The sticky bit limits deletion/renaming in shared writable directories.
- ACLs grant permissions to additional named users and groups.
- Default ACLs on directories can be inherited by new entries.
- The ACL mask limits effective named-user and group permissions.
- Never alter special bits across system directories without a clear, reviewed reason.

## 8. Next Step

Continue to [Firewalls and Network Filtering](03-firewalls-and-network-filtering.md). You now understand user and file access controls; next you will learn how a host limits network traffic.

## 9. References

- [Ubuntu Server — Users and groups](https://ubuntu.com/server/docs/how-to/security/user-management/)
- [getfacl manual](https://man7.org/linux/man-pages/man1/getfacl.1.html)
- [setfacl manual](https://man7.org/linux/man-pages/man1/setfacl.1.html)
- [chmod manual](https://man7.org/linux/man-pages/man1/chmod.1.html)

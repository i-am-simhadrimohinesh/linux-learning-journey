# Groups and Membership

**Prerequisites:** [Users and Account Management](01-users-and-account-management.md)  
**Estimated time:** 15 minutes

## 1. Learning Objective

Understand why Linux uses groups and how to inspect and manage group membership.

## 2. Concept

A **group** is a collection of user accounts. Groups make it easier to give several users shared access to files or resources without configuring each user separately.

Each group has a numeric **group ID (GID)**.

A Linux user has:

- One **primary group**, recorded as the account's main GID.
- Zero or more **supplementary groups**, which provide additional membership.

A user can belong to multiple groups. Groups are often used to manage access to shared project files, devices and services.

## 3. How It Works

Group information is commonly available through `/etc/group` and the system's configured account lookup sources.

A group entry identifies the group name, password placeholder, GID and listed supplementary members.

The user's primary group is not necessarily listed as a supplementary member in that file. Use `id` to see the full identity and membership information.

The next lesson will explain how the owner, group and other permission categories control access to files and directories.

## 4. Commands / Examples

Inspect groups for your current user:

~~~bash
groups
id
id root
~~~

Look up a group:

~~~bash
getent group
getent group sudo
~~~

Create a practice group on Ubuntu/Debian:

~~~bash
sudo addgroup projectteam
getent group projectteam
~~~

Add the practice user created in the previous lesson:

~~~bash
sudo adduser linuxlearner projectteam
id linuxlearner
groups linuxlearner
~~~

The common lower-level alternative is:

~~~bash
sudo groupadd projectteam
sudo usermod -aG projectteam linuxlearner
~~~

**Important:** With `usermod`, `-aG` appends supplementary groups. Using `-G` without `-a` can replace the user's existing supplementary group list.

Remove a user from the practice group:

~~~bash
sudo gpasswd -d linuxlearner projectteam
~~~

Remove the empty practice group when it is no longer needed:

~~~bash
sudo delgroup projectteam
~~~

Use only one creation command for the group, not both `addgroup` and `groupadd`.

| Command | What it does |
|---|---|
| `groups user` | Shows the groups associated with a user. |
| `id user` | Shows UID, primary GID and supplementary groups. |
| `getent group name` | Looks up a group. |
| `addgroup` / `groupadd` | Creates a group. |
| `adduser user group` | Ubuntu/Debian helper for adding a user to a group. |
| `usermod -aG group user` | Appends a supplementary group membership. |
| `gpasswd -d user group` | Removes a user from a group. |
| `delgroup` / `groupdel` | Removes a group. |

A newly added supplementary group may not appear in an already-open login session. Start a fresh login session before checking access as that user.

## 5. Try It Yourself

In an isolated Ubuntu VM where you have administrator access:

1. Create a practice user named `linuxlearner` if it does not already exist.
2. Create a group named `projectteam`.
3. Add the practice user to `projectteam`.
4. Verify membership with `id linuxlearner` and `getent group projectteam`.
5. Remove the practice membership and verify the result.

Do not change membership of your own administrative account during this exercise.

## 6. Mini Challenge

A project has three user accounts that need access to a shared directory.

Explain why creating one project group is easier to maintain than assigning access to each person separately. Identify the commands you would use to create the group and add members.

## 7. Quick Recap

- Groups organize users for shared access.
- A group has a GID.
- Users have a primary group and may have supplementary groups.
- `id` shows a user's group memberships.
- Use `usermod -aG` to append membership; avoid unintentionally replacing existing groups.

## 8. Next Step

Continue to [Permissions and Ownership](03-permissions-and-ownership.md).

## 9. References

- [Ubuntu — User management](https://ubuntu.com/server/docs/how-to/security/user-management/)
- [Linux man-pages — group(5)](https://man7.org/linux/man-pages/man5/group.5.html)
- [Linux man-pages — usermod(8)](https://man7.org/linux/man-pages/man8/usermod.8.html)

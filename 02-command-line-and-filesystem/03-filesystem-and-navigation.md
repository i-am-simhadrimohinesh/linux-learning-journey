# Filesystem and Navigation

**Prerequisites:** [Help and Manual Pages](02-help-and-man-pages.md)  
**Estimated time:** 15 minutes

## 1. Learning Objective

Understand Linux paths and move between directories using basic navigation commands.

## 2. Concept

Linux organizes files and directories in a single directory tree.

The top of this tree is the **root directory**, written as /. It is different from the root user's home directory.

Every shell session has a **current working directory**: the directory you are currently working in.

A path tells Linux where a file or directory is located.

- An **absolute path** starts from /, such as /home/alex/notes.
- A **relative path** starts from your current directory, such as notes/today.txt.

Useful path shortcuts:

- ~ means your home directory.
- . means the current directory.
- .. means the parent directory.

## 3. How It Works

Imagine this simple directory tree:

~~~text
/
├── home/
│   └── alex/
│       ├── documents/
│       └── downloads/
├── etc/
├── tmp/
└── var/
~~~

If your current directory is /home/alex, then documents refers to /home/alex/documents.

A few common directories:

| Directory | General purpose |
|---|---|
| / | The root of the filesystem tree. |
| /home | Home directories for regular users. |
| /etc | System-wide configuration files. |
| /tmp | Temporary files. |
| /var | Variable data such as logs and caches. |
| /usr | Many user-space programs and shared resources. |

You will learn the wider filesystem hierarchy later. For now, focus on paths and navigation.

## 4. Commands / Examples

~~~bash
pwd
ls
ls -la
cd /home
pwd
cd ~
pwd
cd ..
pwd
cd -
~~~

| Command | What it does |
|---|---|
| pwd | Prints the current working directory. |
| ls | Lists visible entries in the current directory. |
| ls -la | Shows a detailed listing, including hidden entries. |
| cd /home | Changes to /home. |
| cd ~ | Changes to your home directory. |
| cd .. | Moves to the parent directory. |
| cd - | Returns to the previous working directory. |

A name beginning with a dot is hidden from a normal ls listing. ls -a includes these entries.

## 5. Try It Yourself

1. Run pwd to find your starting directory.
2. Run ls and ls -la. Notice the difference.
3. Use cd / to move to the root directory.
4. Use cd ~ to return to your home directory.
5. Move to the parent directory and then return with cd -.

## 6. Mini Challenge

Starting from your home directory, navigate to /etc without using a graphical file manager. Then return to your home directory using a path shortcut.

Write down the commands you used.

## 7. Quick Recap

- Linux uses one directory tree that begins at /.
- Absolute paths start at /; relative paths start from the current directory.
- pwd shows where you are and ls lists directory contents.
- cd changes the current directory.
- ~, . and .. are useful path shortcuts.

## 8. Next Step

Continue to [File and Directory Operations](04-file-and-directory-operations.md).

## 9. References

- [Filesystem Hierarchy Standard](https://specifications.freedesktop.org/fhs/latest/)
- [GNU Coreutils Manual](https://www.gnu.org/software/coreutils/manual/coreutils.html)
- [Ubuntu — The Linux command line](https://ubuntu.com/tutorials/command-line-for-beginners)

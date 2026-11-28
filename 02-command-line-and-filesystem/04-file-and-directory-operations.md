# File and Directory Operations

**Prerequisites:** [Filesystem and Navigation](03-filesystem-and-navigation.md)  
**Estimated time:** 18 minutes

## 1. Learning Objective

Create, copy, move, rename and remove files and directories inside a safe practice area.

## 2. Concept

A **file** stores information. A **directory** is a container that can hold files and other directories.

Linux provides small commands for common file operations. These commands act on the paths you provide, so check your current directory and target before running a command that changes or removes data.

For this lesson, do all practice inside a dedicated directory in your home folder.

## 3. How It Works

- Create a directory before placing practice files inside it.
- Copying creates another copy; it does not remove the original.
- Moving changes a file's location. Moving within the same directory can also rename it.
- Removing a file deletes that directory entry. Removing a directory requires it to be empty unless you use recursive removal.

A command generally acts on the paths supplied as arguments. A relative path is interpreted from the current working directory.

## 4. Commands / Examples

First create a practice area:

~~~bash
cd ~
mkdir linux-file-practice
cd linux-file-practice
~~~

Now create and manage sample files:

~~~bash
touch notes.txt
mkdir drafts
cp notes.txt drafts/notes-copy.txt
mv notes.txt notes-old.txt
ls -R
~~~

| Command | What it does |
|---|---|
| mkdir name | Creates a directory. |
| touch file.txt | Creates an empty file if it does not exist; otherwise updates its timestamp. |
| cp source destination | Copies a file. |
| cp -r source destination | Copies a directory and its contents recursively. |
| mv source destination | Moves or renames a file or directory. |
| rm file.txt | Removes a file. |
| rmdir directory | Removes an empty directory. |
| ls -R | Lists a directory and its subdirectories recursively. |

For example, remove the copied file and then the empty directory:

~~~bash
rm drafts/notes-copy.txt
rmdir drafts
~~~

**Safety:** rm does not normally move files to a recycle bin. Do not experiment with broad paths or recursive deletion. Never use rm -rf as a learning shortcut. Confirm the current directory with pwd and inspect targets with ls before removal.

## 5. Try It Yourself

Inside linux-file-practice:

1. Create a directory named reports.
2. Create two empty files named january.txt and february.txt.
3. Copy january.txt into reports.
4. Rename february.txt to march.txt.
5. List the directory contents and confirm the result.

## 6. Mini Challenge

Create this structure using commands only:

~~~text
practice-work/
├── notes/
│   └── ideas.txt
└── backups/
~~~

Copy ideas.txt into backups and confirm that both copies exist.

Do not copy the commands from the example without thinking about the paths.

## 7. Quick Recap

- mkdir creates directories and touch creates empty files.
- cp copies; mv moves or renames.
- rm removes files and rmdir removes empty directories.
- Relative paths are interpreted from the current directory.
- Always verify the target before deleting anything.

## 8. Next Step

Continue to [Wildcards, Quoting and Safe Commands](05-wildcards-quoting-and-safe-commands.md).

## 9. References

- [GNU Coreutils Manual](https://www.gnu.org/software/coreutils/manual/coreutils.html)
- [Linux man-pages](https://man7.org/linux/man-pages/)

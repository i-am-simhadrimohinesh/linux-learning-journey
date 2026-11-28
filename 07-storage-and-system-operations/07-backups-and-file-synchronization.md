# Backups and File Synchronization

**Prerequisites:** [Archives, Compression and Checksums](../03-files-and-text-processing/08-archives-compression-and-checksums.md), [Bash Script Fundamentals](../05-shell-scripting-and-automation/02-bash-script-fundamentals.md), [Script Automation and Scheduling](../05-shell-scripting-and-automation/05-script-automation-and-scheduling.md) and [SSH and Key Authentication](../06-networking-and-remote-access/03-ssh-and-key-authentication.md)  
**Estimated time:** 24 minutes

## 1. Learning Objective

Understand basic backup planning, create and inspect an archive, synchronize a test directory with rsync and verify that files can be restored.

## 2. Concept

A **backup** is a separate copy of data kept so that it can be recovered after deletion, corruption, hardware failure or another incident.

A useful backup plan answers four questions:

1. **What** data needs protection?
2. **How often** should it be backed up?
3. **Where** should the copy be stored?
4. **How will you restore it?**

A copy on the same disk as the original is useful for practising, but it is not protection against that disk failing. Important backups should be stored on a separate device or system, and critical data may also need an off-site or otherwise isolated copy.

Common approaches:

- **Full backup:** Copies the selected data set.
- **Incremental backup:** Copies changes since a previous backup, according to the tool's design.
- **Synchronization:** Makes a destination reflect selected source files; synchronization is not automatically a versioned backup.

`tar` creates archives. `rsync` efficiently copies and synchronizes files and directories, locally or over a remote connection.

## 3. How It Works

An archive groups selected files and directories into one file, optionally compressed. You can list its contents and extract selected data.

`rsync` compares source and destination and transfers the required changes. The trailing slash in a source path matters:

- `source/` means copy the contents of the source directory.
- `source` means copy the directory itself into the destination.

A synchronization command with deletion options can remove destination files that are not present in the source. Do not add `--delete` unless you understand exactly which destination will be affected.

A backup is not proven useful merely because a command finished successfully. Test its contents and restore representative files to a separate location.

## 4. Commands / Examples

These examples create a small practice dataset under your home directory. They do not back up system folders.

### Step 1 — Create sample files

~~~bash
mkdir -p "$HOME/backup-lab/source" "$HOME/backup-lab/restore"
printf 'Linux backup practice\n' > "$HOME/backup-lab/source/notes.txt"
printf 'Second sample file\n' > "$HOME/backup-lab/source/status.txt"
~~~

### Step 2 — Create a compressed archive

~~~bash
tar -czf "$HOME/backup-lab/backup.tar.gz" -C "$HOME/backup-lab" source
~~~

- `-c` creates an archive.
- `-z` compresses it with gzip.
- `-f` specifies the archive filename.
- `-C` changes directory before adding the selected path.

### Step 3 — Inspect and restore the archive

List its contents:

~~~bash
tar -tzf "$HOME/backup-lab/backup.tar.gz"
~~~

Extract into the separate restore directory:

~~~bash
tar -xzf "$HOME/backup-lab/backup.tar.gz" -C "$HOME/backup-lab/restore"
~~~

Compare the original and restored directories:

~~~bash
diff -r "$HOME/backup-lab/source" "$HOME/backup-lab/restore/source"
~~~

No output from `diff` means it found no differences between the compared files.

### Step 4 — Preview rsync

Create a destination and preview the operation:

~~~bash
mkdir -p "$HOME/backup-lab/sync-copy"
rsync -avh --dry-run "$HOME/backup-lab/source/" "$HOME/backup-lab/sync-copy/"
~~~

`--dry-run` previews the planned changes without copying files.

When the preview is understood, run the synchronization:

~~~bash
rsync -avh "$HOME/backup-lab/source/" "$HOME/backup-lab/sync-copy/"
~~~

Verify the destination:

~~~bash
diff -r "$HOME/backup-lab/source" "$HOME/backup-lab/sync-copy"
~~~

For a real backup, send data to a separate disk, backup server or other protected destination rather than relying on another directory on the same disk.

### Step 5 — Understand remote synchronization

After SSH access has been configured, rsync can transfer files to a remote host:

~~~bash
rsync -avh "$HOME/backup-lab/source/" username@server-address:backup-lab/
~~~

Replace the placeholders with an authorized destination. Confirm the remote destination path before running a transfer.

| Command | Purpose |
|---|---|
| `tar -czf` | Creates a gzip-compressed archive. |
| `tar -tzf` | Lists the contents of a compressed archive. |
| `tar -xzf` | Extracts a compressed archive. |
| `rsync -avh --dry-run` | Previews synchronization changes. |
| `rsync -avh` | Copies and synchronizes the selected files. |
| `diff -r` | Compares directory contents recursively. |

Do not use `rsync --delete` in this beginner lab. It can remove files from the destination. Also avoid restoring over live system directories unless you have a tested recovery procedure.

## 5. Try It Yourself

1. Create a practice directory with at least two sample files.
2. Archive it using `tar -czf`.
3. List the archive contents with `tar -tzf`.
4. Extract it to a different directory.
5. Compare the original and restored directories with `diff -r`.
6. Preview a local rsync transfer using `--dry-run`.
7. Run the synchronization and compare the destination.
8. Explain where you would store a real backup so it survives failure of the source disk.

## 6. Mini Challenge

A server needs a daily backup of a selected application data directory.

Write a short plan that identifies:

- What data is included and what is deliberately excluded.
- The backup destination and why it is separate from the source.
- The schedule and retention period.
- How command success will be recorded.
- How a restore will be tested.

Explain why a successful archive creation is not enough to prove that a backup can be recovered.

## 7. Quick Recap

- Decide what to back up, how often, where to store it and how to restore it.
- A same-disk copy is not sufficient protection against disk failure.
- `tar` creates archives; `rsync` synchronizes selected files.
- Use `--dry-run` to preview rsync operations.
- Be careful with source trailing slashes and destination paths.
- Test restores rather than assuming backups are usable.
- Schedule automation only after manual backup and restore tests work.

## 8. Next Step

Level 07 is complete. Continue to the [Learning Roadmap](../ROADMAP.md) and proceed to Level 08 — Security and Troubleshooting when those lessons are published.

## 9. References

- [Ubuntu Server — Backups and version control](https://ubuntu.com/server/docs/how-to/backups/)
- [Ubuntu Server — Back up using shell scripts](https://ubuntu.com/server/docs/reference/backups/)
- [Ubuntu Server — rsnapshot](https://ubuntu.com/server/docs/how-to/backups/install-rsnapshot/)
- [GNU tar manual](https://www.gnu.org/software/tar/manual/)
- [rsync manual](https://man7.org/linux/man-pages/man1/rsync.1.html)

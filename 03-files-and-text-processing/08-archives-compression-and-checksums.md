# Archives, Compression and Checksums

**Prerequisites:** [Field-Based Processing with awk](07-field-based-processing-with-awk.md) and [File and Directory Operations](../02-command-line-and-filesystem/04-file-and-directory-operations.md)  
**Estimated time:** 20 minutes

## 1. Learning Objective

Create and inspect archives, compress files and use checksums to verify that a file has not changed.

## 2. Concept

An **archive** groups multiple files and directories into one file. **Compression** reduces the amount of storage needed for data.

These are related but different tasks:

- \`tar\` combines files into an archive.
- \`gzip\` compresses a file.
- \`tar -czf\` commonly creates a gzip-compressed tar archive.
- A **checksum** is a calculated value used to detect changes or corruption.

A checksum is useful for integrity checking. It does not by itself prove who created a file or that the file is trustworthy.

## 3. How It Works

A common backup workflow is:

1. Choose the directory to archive.
2. Create an archive file.
3. List the archive contents to check what was included.
4. Extract it into a separate destination.
5. Compare checksums when verifying a copied archive.

Always check where the archive will be written. Avoid placing the archive inside the directory being archived unless you understand the consequences.

## 4. Commands / Examples

Create a practice directory:

~~~bash
mkdir -p ~/archive-practice/reports
printf 'weekly report\n' > ~/archive-practice/reports/week1.txt
printf 'monthly report\n' > ~/archive-practice/reports/month1.txt
cd ~/archive-practice
~~~

Create a gzip-compressed tar archive:

~~~bash
tar -czf reports.tar.gz reports/
~~~

List its contents without extracting:

~~~bash
tar -tzf reports.tar.gz
~~~

Extract it to a separate directory:

~~~bash
mkdir restored
tar -xzf reports.tar.gz -C restored/
~~~

Calculate a SHA-256 checksum:

~~~bash
sha256sum reports.tar.gz
~~~

Copy the archive and compare checksums:

~~~bash
cp reports.tar.gz reports-copy.tar.gz
sha256sum reports.tar.gz reports-copy.tar.gz
~~~

The checksums should match when the files are identical.

| Command | What it does |
|---|---|
| \`tar -czf archive.tar.gz directory/\` | Creates a gzip-compressed tar archive. |
| \`tar -tzf archive.tar.gz\` | Lists archive contents. |
| \`tar -xzf archive.tar.gz -C destination/\` | Extracts into the destination directory. |
| \`gzip file\` | Compresses a file and normally replaces it with a .gz file. |
| \`gunzip file.gz\` | Decompresses a gzip file. |
| \`sha256sum file\` | Calculates a SHA-256 checksum. |

## 5. Try It Yourself

1. Create a directory with at least three practice files.
2. Create a gzip-compressed tar archive of the directory.
3. List the archive contents.
4. Extract it into a new directory.
5. Calculate the checksums of the archive and a copy.

## 6. Mini Challenge

Create an archive of your Linux text-practice directory. Extract it into a different directory and confirm that the important files are present.

Write down the archive command and the checksum command you used.

## 7. Quick Recap

- An archive groups files; compression reduces size.
- \`tar\` commonly creates and extracts archives.
- \`gzip\` compresses individual files.
- List archive contents before extracting when unsure.
- SHA-256 checksums help detect accidental changes or corruption.

## 8. Next Step

Level 03 is complete. Continue to [Level 04 — Users, Processes and Software](../04-users-processes-and-software/01-users-and-account-management.md) when that lesson is published.

## 9. References

- [GNU tar Manual](https://www.gnu.org/software/tar/manual/)
- [GNU gzip Manual](https://www.gnu.org/software/gzip/manual/)
- [GNU Coreutils — sha2 utilities](https://www.gnu.org/software/coreutils/manual/coreutils.html)

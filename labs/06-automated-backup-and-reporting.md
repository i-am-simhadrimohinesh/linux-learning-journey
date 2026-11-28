# Lab 06 — Automated Backup and Reporting

**Level:** Intermediate  
**Estimated time:** 60–75 minutes  
**Prerequisites:** Level 03 — Files and Text Processing; Level 05 — Shell Scripting and Automation; Level 07 — Storage and System Operations  
**Environment:** Ubuntu LTS, WSL with Bash, or a Linux virtual machine  
**Privileges:** Normal user account; no sudo required

## 1. Objective

Build and test a small backup workflow that:

- Creates a dedicated set of sample files.
- Produces a timestamped compressed archive.
- Records a simple backup report and checksum.
- Verifies the archive before treating it as usable.
- Restores the archive to a separate test directory and compares the restored files.

You will work only with files inside your home directory. This lab does not back up system directories or replace a real backup strategy.

## 2. Understand the workflow

A backup is useful only if its contents can be restored. The workflow is:

1. Identify the source directory.
2. Create an archive in a separate destination.
3. Record when the backup was made and its checksum.
4. List and test the archive.
5. Extract it to a different directory.
6. Compare the restored copy with the source.

A compressed archive stored on the same computer is useful for practice and accidental-deletion recovery, but it is not disaster recovery. A disk failure, theft, ransomware event or account compromise could affect both the source and the local backup. Important data needs an additional protected copy on a separate device or approved remote backup service.

## 3. Prepare sample data

Create the lab directories:

~~~bash
mkdir -p "$HOME/linux-practice/backup-lab/source"
mkdir -p "$HOME/linux-practice/backup-lab/backups"
mkdir -p "$HOME/linux-practice/backup-lab/restore-test"
~~~

Create a few sample files:

~~~bash
printf 'Linux backup practice\n' > "$HOME/linux-practice/backup-lab/source/README.txt"
printf 'alpha,beta,gamma\n' > "$HOME/linux-practice/backup-lab/source/data.csv"
mkdir -p "$HOME/linux-practice/backup-lab/source/notes"
printf 'First note\nSecond note\n' > "$HOME/linux-practice/backup-lab/source/notes/todo.txt"
~~~

Inspect the source:

~~~bash
find "$HOME/linux-practice/backup-lab/source" -type f -print
du -sh "$HOME/linux-practice/backup-lab/source"
~~~

Expected: three regular files, including one inside the notes directory.

## 4. Create a manual backup first

Set a timestamp and create an archive:

~~~bash
STAMP=$(date +%Y%m%d-%H%M%S)
tar -czf "$HOME/linux-practice/backup-lab/backups/source-$STAMP.tar.gz" \
  -C "$HOME/linux-practice/backup-lab" source
~~~

The -C option changes the directory used as the archive root. This stores the source directory as a relative path named source rather than embedding a long absolute path.

Inspect the archive:

~~~bash
tar -tzf "$HOME/linux-practice/backup-lab/backups/source-$STAMP.tar.gz"
~~~

Check its size:

~~~bash
ls -lh "$HOME/linux-practice/backup-lab/backups/"
~~~

## 5. Verify and restore the manual backup

Test whether gzip can read the archive:

~~~bash
gzip -t "$HOME/linux-practice/backup-lab/backups/source-$STAMP.tar.gz"
~~~

A successful test produces no error output and returns exit status zero. Check the status immediately:

~~~bash
echo "$?"
~~~

Create a fresh restore location and extract:

~~~bash
mkdir -p "$HOME/linux-practice/backup-lab/restore-test/manual"
tar -xzf "$HOME/linux-practice/backup-lab/backups/source-$STAMP.tar.gz" \
  -C "$HOME/linux-practice/backup-lab/restore-test/manual"
~~~

Compare the source and restored directory:

~~~bash
diff -r "$HOME/linux-practice/backup-lab/source" \
  "$HOME/linux-practice/backup-lab/restore-test/manual/source"
~~~

No output means diff found no differences. If it prints differences, investigate before considering the backup verified.

## 6. Build the backup script

Create a scripts directory and open a new file:

~~~bash
mkdir -p "$HOME/linux-practice/backup-lab/scripts"
nano "$HOME/linux-practice/backup-lab/scripts/backup.sh"
~~~

Add the script below:

~~~bash
#!/usr/bin/env bash

# Usage: backup.sh [source-directory] [backup-directory]

set -u
set -o pipefail

SOURCE_INPUT=\${1:-"$HOME/linux-practice/backup-lab/source"}
DEST_INPUT=\${2:-"$HOME/linux-practice/backup-lab/backups"}

if [[ ! -d "$SOURCE_INPUT" ]]; then
    printf 'Error: source directory does not exist: %s\n' "$SOURCE_INPUT" >&2
    exit 1
fi

if [[ ! -d "$DEST_INPUT" ]]; then
    printf 'Error: backup destination must already exist: %s\n' "$DEST_INPUT" >&2
    printf 'Create and inspect the destination directory before running the backup.\n' >&2
    exit 1
fi

SOURCE=$(cd -- "$SOURCE_INPUT" && pwd -P) || exit 1
DEST=$(cd -- "$DEST_INPUT" && pwd -P) || exit 1

# The destination must be separate from the source directory.
if [[ "$DEST" == "$SOURCE" ]]; then
    printf 'Error: backup destination must be outside the source directory\n' >&2
    exit 1
fi

# Prevent placing the backup inside a subdirectory of the source.
case "$DEST/" in
    "$SOURCE/"*)
        printf 'Error: backup destination must not be inside the source\n' >&2
        exit 1
        ;;
esac

STAMP=$(date +%Y%m%d-%H%M%S)
NAME="$(basename "$SOURCE")-$STAMP.tar.gz"
ARCHIVE="$DEST/$NAME"
TEMP="$ARCHIVE.tmp"
REPORT="$DEST/$NAME.report.txt"

if [[ -e "$ARCHIVE" || -e "$TEMP" || -e "$REPORT" ]]; then
    printf 'Error: output already exists; try again in a moment\n' >&2
    exit 1
fi

cleanup() {
    rm -f -- "$TEMP"
}
trap cleanup EXIT

if ! tar -czf "$TEMP" -C "$(dirname "$SOURCE")" "$(basename "$SOURCE")"; then
    printf 'Error: archive creation failed\n' >&2
    exit 2
fi

if ! gzip -t "$TEMP"; then
    printf 'Error: archive verification failed\n' >&2
    exit 3
fi

if ! mv -- "$TEMP" "$ARCHIVE"; then
    printf 'Error: could not finalize archive\n' >&2
    exit 4
fi

CHECKSUM=$(sha256sum -- "$ARCHIVE" | awk '{print $1}') || exit 5
FILE_COUNT=$(find "$SOURCE" -type f | wc -l)

{
    printf 'Backup report\n'
    printf 'Created: %s\n' "$(date --iso-8601=seconds)"
    printf 'Source: %s\n' "$SOURCE"
    printf 'Archive: %s\n' "$ARCHIVE"
    printf 'Regular files: %s\n' "$FILE_COUNT"
    printf 'SHA-256: %s\n' "$CHECKSUM"
} > "$REPORT" || {
    printf 'Error: archive created, but report could not be written\n' >&2
    exit 6
}

printf 'Backup created: %s\n' "$ARCHIVE"
printf 'Report created: %s\n' "$REPORT"
~~~

Save the file, then make it executable:

~~~bash
chmod u+x "$HOME/linux-practice/backup-lab/scripts/backup.sh"
~~~

Run it:

~~~bash
"$HOME/linux-practice/backup-lab/scripts/backup.sh"
~~~

The script accepts optional source and destination directory arguments. Its defaults point only to the practice directories created in this lab.

## 7. Inspect the report and test the scripted backup

List the generated files:

~~~bash
ls -lt "$HOME/linux-practice/backup-lab/backups/"
~~~

Open the newest report using its displayed filename:

~~~bash
cat "$HOME/linux-practice/backup-lab/backups/"*.report.txt
~~~

Verify the checksum file content recorded in the report against the archive. The checksum line contains the SHA-256 digest. You can independently calculate it with:

~~~bash
sha256sum "$HOME/linux-practice/backup-lab/backups/"*.tar.gz
~~~

Test the archive:

~~~bash
gzip -t "$HOME/linux-practice/backup-lab/backups/"*.tar.gz
~~~

For a clean restore test, choose the archive you just created from the output, then set its full path:

~~~bash
ARCHIVE="$HOME/linux-practice/backup-lab/backups/REPLACE-WITH-THE-ARCHIVE-NAME.tar.gz"
mkdir -p "$HOME/linux-practice/backup-lab/restore-test/scripted"
tar -xzf "$ARCHIVE" -C "$HOME/linux-practice/backup-lab/restore-test/scripted"
~~~

Replace the placeholder with the actual filename; do not type the placeholder literally. Compare the restored source directory with the original:

~~~bash
diff -r "$HOME/linux-practice/backup-lab/source" \
  "$HOME/linux-practice/backup-lab/restore-test/scripted/source"
~~~

Again, no output means no differences were found.

## 8. Exercises

1. Add two more files, including one in a nested directory. Run the script again and confirm the report's file count increases.
2. Create an alternate source directory and an existing, separate destination directory under backup-lab. Run the script with both paths as arguments. Confirm the archive contains the alternate source directory. The script deliberately requires the destination to exist already, so it can reject a destination inside the source without creating that directory there.
3. Pass a source path that does not exist. Confirm the script exits with an error rather than creating an empty backup.
4. Try setting the destination to the source directory itself, then to a subdirectory inside the source. Confirm the script refuses both unsafe layouts.
5. Change one file after creating an archive. Restore the archive to a new directory and compare it with the changed source. Explain why a difference is expected.
6. Inspect the script and explain the purpose of the temporary archive, verification step, exit codes and cleanup trap.

## 9. Mini challenge

Create a second script named backup-summary.sh that prints:

- The number of .tar.gz archives in the backup directory.
- The total space used by those archives.
- The filename and modification time of the newest archive.
- A clear message if no archives exist.

Use commands already covered in the learning levels, such as find, wc, du, sort, ls and date. Handle the empty-directory case without printing misleading results.

## 10. Safety and good practices

- Keep this lab inside your home directory. Do not run it against /, /etc, /home or other system-wide locations.
- Do not use sudo for this exercise.
- Keep the backup destination outside the source directory. Otherwise, repeated backups can accidentally include earlier backups.
- Review paths and script arguments before running commands. Quote paths so spaces are handled correctly.
- The script intentionally does not delete old backups. Retention and cleanup policies should be designed and tested separately; never add an automatic delete operation without a clear, verified scope.
- The script handles a normal local practice directory. It is not a production backup system and does not implement application-consistent snapshots, encryption, off-site replication, retention policy or alerting.
- A checksum detects accidental changes when compared with a trusted checksum. A checksum stored beside the archive does not prove authenticity if both files can be changed by an attacker.
- A successful archive creation is not enough: perform restore tests regularly.

## 11. Completion checklist

- [ ] Created sample data in a dedicated source directory.
- [ ] Created and inspected a timestamped archive.
- [ ] Tested archive readability.
- [ ] Restored the archive to a separate directory.
- [ ] Compared restored files with the source.
- [ ] Ran the backup script and inspected its report.
- [ ] Tested invalid input and unsafe destination handling.
- [ ] Completed the backup-summary mini challenge.

## Next step

Continue to [Lab 07 — Linux Server Health-check Utility](07-linux-server-health-check.md) after completing the monitoring, security and troubleshooting lessons in Levels 05–08.

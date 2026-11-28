# Lab 02 — File Inventory and Archive Utility

**Difficulty:** Beginner  
**Prerequisites:** Levels 02–03  
**Estimated time:** 40–60 minutes  
**Environment:** Ubuntu, WSL or a disposable Linux VM

## Scenario
A project directory contains notes, reports and data files. You need to inventory its contents, produce a small text report, create a compressed archive and verify that the archive can be read back.

## Learning objectives
- Inspect files and directories using familiar commands.
- Search for files and summarize text data.
- Create and inspect a tar archive.
- Verify file integrity with checksums.
- Extract an archive into a separate restore directory.

## 1. Prepare sample data
Work only inside a new lab directory:
~~~bash
mkdir -p ~/linux-practice/archive-lab/{source,output,restore}
cd ~/linux-practice/archive-lab
printf 'alpha\nbeta\ngamma\n' > source/notes.txt
printf 'name,team\nAsha,platform\nRavi,data\nMina,security\n' > source/team.csv
mkdir -p source/reports
printf 'Weekly report: all checks passed.\n' > source/reports/weekly.txt
~~~
Inspect the layout:
~~~bash
find source -type f -print
~~~

## 2. Build a file inventory
~~~bash
find source -type f -printf '%p\n' | sort
find source -type f | wc -l
du -sh source
~~~
The first command lists files, the second counts them and the third reports directory disk usage. The -printf option is supported by GNU find (the default on Ubuntu); on other systems use find source -type f.

## 3. Create a content summary
~~~bash
wc -l source/notes.txt
cut -d, -f1 source/team.csv
grep -n 'passed' source/reports/weekly.txt
~~~
Create a report:
~~~bash
{
  echo "File inventory"
  find source -type f -print | sort
  echo
  echo "Line counts"
  wc -l source/notes.txt source/team.csv source/reports/weekly.txt
} > output/inventory-report.txt
cat output/inventory-report.txt
~~~

## 4. Create and inspect an archive
~~~bash
tar -czf output/source-backup.tar.gz source/
tar -tzf output/source-backup.tar.gz
ls -lh output/source-backup.tar.gz
~~~
tar stores the directory structure; -z applies gzip compression. Listing the archive does not extract it.

## 5. Verify and restore
Create a checksum:
~~~bash
sha256sum output/source-backup.tar.gz > output/source-backup.sha256
sha256sum -c output/source-backup.sha256
~~~
Extract into the separate restore directory:
~~~bash
tar -xzf output/source-backup.tar.gz -C restore/
find restore -type f -print
diff -r source restore/source
~~~
No output from diff -r means the restored files match the originals.

## Try It Yourself
- Add a second report file and regenerate the inventory.
- Search all source files for a word using grep -R.
- Create an uncompressed .tar archive and compare its size with the gzip archive.
- List archive contents before extracting it.

## Mini Challenge
Create output/backup-summary.txt that records the number of source files, archive size and checksum verification result. Confirm the summary is readable and the restore comparison succeeds.

## Quick Recap
- find, sort, wc, du, cut and grep help inventory and summarize files.
- tar -czf creates a gzip-compressed archive; tar -tzf lists it; tar -xzf extracts it.
- sha256sum checks whether an archive matches its recorded digest.
- A successful archive command is not enough: verify and test a restore.

## Next Step
[Lab 03 — User and Permission Management](03-user-and-permission-management.md), after completing Level 04.

## Safety notes
- Keep all practice operations under ~/linux-practice/archive-lab.
- Do not overwrite an important backup with a test archive.
- A checksum detects accidental changes; it does not prove who created the archive or protect it from deliberate replacement.
- This exercise is not a substitute for an off-device backup and a tested recovery plan.

## References
- [GNU Findutils manual](https://www.gnu.org/software/findutils/manual/find.html)
- [GNU Coreutils manual](https://www.gnu.org/software/coreutils/manual/coreutils.html)
- [GNU tar manual](https://www.gnu.org/software/tar/manual/)
- [GNU gzip manual](https://www.gnu.org/software/gzip/manual/)

# Lab 01 — Build a Linux Workspace

**Difficulty:** Beginner  
**Prerequisites:** Levels 01–02  
**Estimated time:** 30–45 minutes  
**Environment:** Ubuntu (WSL, VM or disposable Linux environment)

## Scenario
Prepare a clean, predictable workspace for upcoming Linux labs. Create a dedicated directory, inspect your environment and record a baseline without changing system settings.

## Objectives
- Confirm your Linux environment.
- Create a workspace with a simple folder layout.
- Practise navigation and basic file operations.
- Record system information.
- Keep experiments separate from personal or system files.

## 1. Check your environment
~~~bash
pwd
whoami
hostname
uname -a
cat /etc/os-release
~~~
Identify your current directory, user, host, kernel information and distribution.

## 2. Create the workspace
~~~bash
mkdir -p ~/linux-practice/{notes,files,scripts,output}
cd ~/linux-practice
pwd
ls -la
~~~
If brace expansion is unavailable in your shell, create each directory separately.

## 3. Create and organize practice files
~~~bash
printf 'Linux workspace lab\n' > notes/workspace-notes.txt
printf 'first practice file\n' > files/sample.txt
cp files/sample.txt output/sample-copy.txt
mv output/sample-copy.txt output/sample.txt
find . -maxdepth 2 -type f
~~~
Inspect the results and confirm which files were created, copied and moved.

## 4. Capture a baseline
~~~bash
{
  echo "Date:"
  date
  echo "User:"
  whoami
  echo "Host:"
  hostname
  echo "Distribution:"
  cat /etc/os-release
  echo "Kernel:"
  uname -r
  echo "Disk space:"
  df -h "$HOME"
} >> notes/workspace-notes.txt
~~~
Read the file:
~~~bash
cat notes/workspace-notes.txt
~~~

## 5. Inspect the workspace
~~~bash
du -sh ~/linux-practice
find ~/linux-practice -maxdepth 2 -type f
~~~
Do not delete the workspace. Avoid cleanup commands against paths outside this lab.

## Try It Yourself
- Create another file in files/.
- Create a subdirectory inside output/.
- List hidden and non-hidden entries.
- Use pwd to confirm your location before file operations.
- Add a sentence to the notes file describing your environment.

## Mini Challenge
Create output/workspace-summary.txt containing your distribution name, username, kernel version and number of regular files inside the workspace. Use commands and redirection, then read the file to verify.

## Quick Recap
- A dedicated workspace keeps practice files organized.
- mkdir, cd, pwd, ls, cp, mv, find, cat, date, uname and df help inspect and manage it.
- Check your directory and target before file operations.
- A lab environment is safer than experimenting on an important system.

## Next Step
[Lab 02 — File Inventory and Archive Utility](02-file-inventory-and-archive-utility.md), after completing Levels 02–03.

## References
- [Ubuntu documentation](https://documentation.ubuntu.com/)
- [GNU Coreutils manual](https://www.gnu.org/software/coreutils/manual/coreutils.html)
- [GNU Findutils manual](https://www.gnu.org/software/findutils/manual/find.html)

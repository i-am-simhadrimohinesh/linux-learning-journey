# Script Automation and Scheduling

**Prerequisites:** [Functions, Arguments and Debugging](04-functions-arguments-and-debugging.md), [File and Directory Operations](../02-command-line-and-filesystem/04-file-and-directory-operations.md) and [Permissions and Ownership](../04-users-processes-and-software/03-permissions-and-ownership.md)  
**Estimated time:** 20 minutes

## 1. Learning Objective

Prepare a tested script for scheduled execution and understand the difference between recurring cron jobs and one-time at jobs.

## 2. Concept

A script becomes automation when it can run repeatedly with little or no manual input.

Linux commonly provides two scheduling approaches:

- **cron:** Runs commands on a recurring schedule, such as every day or every Monday.
- **at:** Runs a command once at a specified future time.

A scheduled task runs under a user account. It does not automatically have administrator privileges.

A script should be tested manually before it is scheduled.

## 3. How It Works

A cron entry has five time fields followed by the command:

~~~text
minute hour day-of-month month day-of-week command
~~~

For example:

~~~text
30 8 * * 1-5 command
~~~

This means 8:30 AM on weekdays, subject to the cron implementation and system timezone.

Cron jobs often run with a smaller environment than an interactive terminal. Do not assume that PATH, current directory or shell startup files are the same. Use absolute paths, quote variables inside scripts and write useful logs.

The `at` command queues a one-time job. The system needs the relevant at service/daemon to be available. Some minimal environments do not run a scheduler daemon, so use a normal VM for these exercises.

systemd also has timers, but they are not the same as cron. They are introduced later with services and systemd in Level 07.

## 4. Commands / Examples

First make a script that can safely run more than once. In your Bash practice directory, create `daily-note.sh`:

~~~bash
#!/usr/bin/env bash

printf 'Run completed at: %s\n' "$(date)" >> "$HOME/bash-practice/daily-note.log"
~~~

Make it executable and test it manually:

~~~bash
chmod u+x "$HOME/bash-practice/daily-note.sh"
"$HOME/bash-practice/daily-note.sh"
cat "$HOME/bash-practice/daily-note.log"
~~~

### Recurring schedule with cron

List the current user's cron entries:

~~~bash
crontab -l
~~~

Edit the current user's entries:

~~~bash
crontab -e
~~~

For a temporary test, add this entry. Replace `/home/YOUR_USER` with the actual absolute path shown by `printf '%s\\n' "$HOME"` (some systems use a different home-directory location):

~~~text
*/5 * * * * /home/YOUR_USER/bash-practice/daily-note.sh
~~~

This runs the script every five minutes. After verifying that it works, open `crontab -e` again and remove the test line.

Do not use `sudo crontab -e` for this exercise. That edits the root user's schedule rather than your own.

Common fields:

| Field | Allowed values |
|---|---|
| Minute | 0–59 |
| Hour | 0–23 |
| Day of month | 1–31 |
| Month | 1–12 |
| Day of week | 0–7 (Sunday may be 0 or 7) |

### One-time schedule with at

Schedule a harmless command to append a timestamp to a file inside your own practice directory. The `printf` command inserts your actual home-directory path into the queued command:

~~~bash
printf 'date >> "%s/bash-practice/at-practice.log"\\n' "$HOME" | at now + 2 minutes
~~~

List pending jobs:

~~~bash
atq
~~~

After the job has run, inspect the temporary file:

~~~bash
cat "$HOME/bash-practice/at-practice.log"
~~~

To remove a pending job, use its job number from `atq`:

~~~bash
atrm JOB_NUMBER
~~~

Replace `JOB_NUMBER` with the actual number. Only remove the test job you created.

| Command | What it does |
|---|---|
| `crontab -l` | Lists the current user's cron entries. |
| `crontab -e` | Edits the current user's cron entries. |
| `at` | Queues a one-time future job. |
| `atq` | Lists pending at jobs. |
| `atrm` | Removes a pending at job by its job number. |

## 5. Try It Yourself

1. Test `daily-note.sh` manually and confirm that it writes a timestamp.
2. Inspect your current crontab with `crontab -l`.
3. Add a temporary cron entry to run the script every five minutes.
4. Wait for a run and check the log file.
5. Remove the temporary cron entry.
6. If `at` is available, schedule a harmless one-time timestamp command and verify its output.

If the cron or at daemon is unavailable in your environment, complete the syntax and queue-inspection tasks and use a VM for the execution exercise.

## 6. Mini Challenge

Create a script that writes a short system summary to a log file. Test the script manually, then plan a cron entry that runs it once each morning.

Write down:

- The absolute script path.
- The cron expression.
- The log path.
- How you would verify a scheduled run.
- How you would disable the schedule.

Do not schedule a script that changes or deletes important data.

## 7. Quick Recap

- Test a script manually before scheduling it.
- cron runs recurring jobs; at runs one-time jobs.
- A scheduled job runs as a particular user.
- Cron may have a limited environment, so use absolute paths.
- Use logs to verify execution.
- Remove test schedules after practice.
- systemd timers are a separate topic covered later.

## 8. Next Step

Level 05 is complete. Continue to [Level 06 — Networking and Remote Access](../06-networking-and-remote-access/01-networking-fundamentals.md).

## 9. References

- [GNU Bash Manual](https://www.gnu.org/software/bash/manual/bash.html)
- [Ubuntu Server — Back up using shell scripts (includes a cron example)](https://ubuntu.com/server/docs/backups-shell-scripts/)
- [Ubuntu manpage — at, atq and atrm](https://manpages.ubuntu.com/manpages/noble/en/man1/at.1.html)
- [Ubuntu — Automatic updates and systemd timers](https://ubuntu.com/server/docs/how-to/software/automatic-updates/)

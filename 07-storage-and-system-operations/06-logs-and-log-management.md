# Logs and Log Management

**Prerequisites:** [Services and systemd](04-services-and-systemd.md), [systemd Units and Timers](05-systemd-units-and-timers.md) and [Reading Content](../03-files-and-text-processing/01-file-types-and-reading-content.md)  
**Estimated time:** 20 minutes

## 1. Learning Objective

Understand why Linux systems create logs, where to find common log data, how to search the systemd journal and why log rotation matters.

## 2. Concept

A **log** is a record of events produced by the operating system, a service or an application. Logs help administrators understand what happened and when.

Examples include:

- Authentication successes and failures.
- Service starts, stops and errors.
- Kernel and hardware messages.
- Application requests and failures.
- Scheduled job output.

On Ubuntu and many systemd-based distributions, systemd-journald collects structured journal entries. Traditional text log files may also exist under `/var/log`. Exact files and defaults vary by distribution and application.

Logs may include sensitive data such as usernames, IP addresses, request details and error messages. Treat them as operational data, not as public files.

## 3. How It Works

Applications and services send messages to logging facilities. systemd-journald records messages in a structured journal that can be queried using `journalctl`.

Depending on configuration, journal data may be persistent on disk or volatile and lost at reboot. Text files under `/var/log` may be managed by applications or logging services.

**Log rotation** prevents individual log files from growing without control. A rotation policy can rename, compress and remove older log files according to configured retention rules.

Rotation and retention are different from backups. Rotated logs may still be deleted later, so important audit or application records may need a separate retention policy.

## 4. Commands / Examples

### Inspect common log locations

~~~bash
ls -lah /var/log
~~~

Some files may require elevated permissions. Common examples on Ubuntu include `syslog`, `auth.log` and application-specific directories, but not every system has every file.

### Read the system journal

Show recent journal entries from the current boot:

~~~bash
journalctl -b
~~~

Show recent entries:

~~~bash
journalctl -n 50
~~~

Follow new entries as they arrive:

~~~bash
journalctl -f
~~~

### Filter by service

For example, inspect SSH service messages (if the service exists):

~~~bash
journalctl -u ssh.service
journalctl -u ssh.service --since today
~~~

### Filter by priority

Show warning and more severe messages from the current boot:

~~~bash
journalctl -p warning -b
~~~

### Create and find a harmless test entry

Send a message with a distinct identifier:

~~~bash
logger -t linux-learning "Test log entry from my practice session"
~~~

Search for it:

~~~bash
journalctl -t linux-learning
~~~

### Inspect journal storage

~~~bash
journalctl --disk-usage
~~~

On many systems, access to all system journal entries requires administrator privileges:

~~~bash
sudo journalctl -b
~~~

### Inspect log rotation configuration

~~~bash
cat /etc/logrotate.conf
ls /etc/logrotate.d
~~~

You can ask logrotate to show what it would do without applying changes:

~~~bash
sudo logrotate -d /etc/logrotate.conf
~~~

The `-d` option is debug mode. Do not use forced rotation or change the system's rotation policy as a beginner exercise.

| Command | Purpose |
|---|---|
| `journalctl -b` | Shows journal entries from the current boot. |
| `journalctl -u UNIT` | Filters entries for a unit. |
| `journalctl -p warning` | Filters by priority. |
| `journalctl -f` | Follows incoming entries. |
| `logger` | Sends a test message to the logging system. |
| `journalctl --disk-usage` | Shows journal storage usage. |
| `logrotate -d` | Previews rotation behavior in debug mode. |

## 5. Try It Yourself

1. List the contents of `/var/log`.
2. Display the last 30 journal entries.
3. Display entries from the current boot.
4. Send a test message using `logger -t linux-learning`.
5. Find the test entry with `journalctl -t linux-learning`.
6. Inspect the logrotate configuration.
7. Run logrotate in debug mode if you have permission.

If system journal access is restricted, repeat the query with appropriate administrator access on your own lab machine.

## 6. Mini Challenge

A service stopped working after a configuration change.

Describe a sensible first log investigation:

- Which command would show messages for just that service?
- How would you limit the results to the current boot?
- How would you find warnings or errors?
- Why should you record the time of the failure before searching?

## 7. Quick Recap

- Logs record events from applications, services and the operating system.
- systemd-journald stores structured journal entries.
- `journalctl` searches and filters the journal.
- Traditional text logs may also be stored under `/var/log`.
- Log rotation helps control file growth and retention.
- Logs may contain sensitive information and should be protected.
- Use debug mode to inspect rotation behavior without applying it.

## 8. Next Step

Continue to [Backups and File Synchronization](07-backups-and-file-synchronization.md). You will learn to create a backup, verify its contents and test a restore.

## 9. References

- [Ubuntu Server documentation](https://ubuntu.com/server/docs/)
- [journalctl manual](https://www.freedesktop.org/software/systemd/man/latest/journalctl.html)
- [systemd-journald manual](https://www.freedesktop.org/software/systemd/man/latest/systemd-journald.service.html)
- [logrotate manual](https://man7.org/linux/man-pages/man8/logrotate.8.html)

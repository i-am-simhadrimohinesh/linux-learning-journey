# systemd Units and Timers

**Prerequisites:** [Services and systemd](04-services-and-systemd.md), [Bash Script Fundamentals](../05-shell-scripting-and-automation/02-bash-script-fundamentals.md) and [Script Automation and Scheduling](../05-shell-scripting-and-automation/05-script-automation-and-scheduling.md)  
**Estimated time:** 24 minutes

## 1. Learning Objective

Understand service and timer unit files, create a harmless user-level systemd service, schedule it with a timer and inspect its execution.

## 2. Concept

A systemd **unit file** describes a resource or task that systemd manages. A service unit can run a program; a timer unit can trigger a service at a specified time or after an interval.

A timer normally activates a corresponding service. For example:

~~~text
learning-reminder.timer → learning-reminder.service
~~~

User-level units are stored under `~/.config/systemd/user/` and are managed with `systemctl --user`. They are useful for learning because they do not require editing system-wide service definitions.

A user timer runs under the user's account and permissions. It is not a replacement for a system-wide administrator-managed schedule.

## 3. How It Works

A service unit has sections such as:

- `[Unit]` — description and dependencies.
- `[Service]` — how the program should run.
- `[Install]` — how the unit is enabled.

A timer unit commonly has:

- `[Unit]` — description.
- `[Timer]` — when to activate the service.
- `[Install]` — how the timer is enabled.

The `OnCalendar` setting describes a calendar-based schedule. `Persistent=true` allows a calendar timer to trigger after activation if a scheduled time was missed while the timer was inactive. It does not mean a timer runs while the machine is powered off.

## 4. Commands / Examples

The following lab creates a harmless script that appends a timestamp to a file in your home directory. It does not modify system files.

### Step 1 — Create a small script

~~~bash
mkdir -p "$HOME/.local/bin" "$HOME/.local/state"
nano "$HOME/.local/bin/learning-reminder.sh"
~~~

Add:

~~~bash
#!/usr/bin/env bash
mkdir -p "$HOME/.local/state"
printf 'Learning check ran at %s\n' "$(date --iso-8601=seconds)" >> "$HOME/.local/state/learning-reminder.log"
~~~

Make it executable and test it:

~~~bash
chmod u+x "$HOME/.local/bin/learning-reminder.sh"
"$HOME/.local/bin/learning-reminder.sh"
tail "$HOME/.local/state/learning-reminder.log"
~~~

### Step 2 — Create a user service unit

Create the user unit directory and service file:

~~~bash
mkdir -p "$HOME/.config/systemd/user"
nano "$HOME/.config/systemd/user/learning-reminder.service"
~~~

Add:

~~~ini
[Unit]
Description=Write a Linux learning reminder

[Service]
Type=oneshot
ExecStart=%h/.local/bin/learning-reminder.sh
~~~

`Type=oneshot` means the task runs to completion instead of staying active as a long-running process. `%h` expands to the user's home directory in systemd unit settings.

### Step 3 — Create a timer unit

~~~bash
nano "$HOME/.config/systemd/user/learning-reminder.timer"
~~~

Add:

~~~ini
[Unit]
Description=Run the Linux learning reminder daily

[Timer]
OnCalendar=*-*-* 20:00:00
Persistent=true
Unit=learning-reminder.service

[Install]
WantedBy=timers.target
~~~

This example schedules the service daily at 8:00 PM according to the system's local time settings. Choose a suitable time for your own lab.

### Step 4 — Validate and enable the timer

Ask systemd to explain the calendar expression:

~~~bash
systemd-analyze calendar '*-*-* 20:00:00'
~~~

Reload the user manager's unit definitions:

~~~bash
systemctl --user daemon-reload
~~~

Enable and start the timer:

~~~bash
systemctl --user enable --now learning-reminder.timer
~~~

Inspect the timer:

~~~bash
systemctl --user list-timers --all
systemctl --user status learning-reminder.timer
~~~

For an immediate test, start the service directly:

~~~bash
systemctl --user start learning-reminder.service
tail "$HOME/.local/state/learning-reminder.log"
~~~

### Step 5 — Stop and remove the lab timer

Disable and stop the timer:

~~~bash
systemctl --user disable --now learning-reminder.timer
~~~

After it is stopped, you may remove the two unit files and reload the user manager:

~~~bash
rm "$HOME/.config/systemd/user/learning-reminder.timer"
rm "$HOME/.config/systemd/user/learning-reminder.service"
systemctl --user daemon-reload
~~~

Keep or remove the test script and log as you prefer. These paths are inside your home directory.

| Command | Purpose |
|---|---|
| `systemd-analyze calendar` | Checks how a calendar expression is interpreted. |
| `systemctl --user daemon-reload` | Makes the user manager reread unit definitions. |
| `systemctl --user enable --now` | Enables a unit and starts it immediately. |
| `systemctl --user list-timers` | Lists user timers and their next/last trigger times. |
| `systemctl --user start` | Starts a user unit now. |
| `systemctl --user disable --now` | Disables and stops a user unit. |

A minimal container, WSL setup without systemd enabled, or some desktop configurations may not have a running user systemd manager. In that case, complete the unit-file exercise and use a regular Ubuntu VM for the execution steps.

## 5. Try It Yourself

1. Create and run the timestamp script manually.
2. Create the user service and timer files.
3. Check the calendar expression with `systemd-analyze calendar`.
4. Reload the user manager and enable the timer.
5. Inspect it with `systemctl --user list-timers --all`.
6. Start the service manually and verify the log entry.
7. Disable and stop the timer, then remove the unit files.

## 6. Mini Challenge

Change the timer schedule to run every day at 7:30 AM.

Write down:

- The new `OnCalendar` value.
- The command used to validate it.
- The command used to reload unit definitions.
- How you would confirm that the timer is enabled.
- How you would disable it safely.

Do not change a system-wide timer for this challenge.

## 7. Quick Recap

- Unit files describe resources and tasks managed by systemd.
- A service unit runs a program; a timer unit triggers a service.
- User units live under `~/.config/systemd/user/`.
- `OnCalendar` defines a calendar schedule.
- `Persistent=true` can catch up a missed calendar trigger after the timer is activated again.
- Reload unit definitions after editing unit files.
- Test and disable lab timers when finished.

## 8. Next Step

Continue to [Logs and Log Management](06-logs-and-log-management.md). You will inspect service output and learn where Linux stores system and application events.

## 9. References

- [systemd.timer manual](https://www.freedesktop.org/software/systemd/man/latest/systemd.timer.html)
- [systemd.service manual](https://www.freedesktop.org/software/systemd/man/latest/systemd.service.html)
- [systemctl manual](https://www.freedesktop.org/software/systemd/man/latest/systemctl.html)
- [systemd-analyze manual](https://www.freedesktop.org/software/systemd/man/latest/systemd-analyze.html)

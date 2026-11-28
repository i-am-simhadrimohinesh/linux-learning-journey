# Lab 04 — Process and Service Investigation

**Difficulty:** Intermediate  
**Estimated time:** 45–60 minutes  
**Prerequisites:** Level 04 — Users, Processes and Software; Level 07 — Storage and System Operations  
**Environment:** Ubuntu LTS or another systemd-based Linux VM. Most process-inspection exercises also work in WSL.

## Scenario

A Linux machine feels busy, and an application may not be responding. Before changing anything, you need to collect evidence: identify running processes, inspect resource use, understand parent-child relationships, check service state and read relevant logs.

This lab focuses on investigation, not aggressive process termination or service changes. You will create one harmless temporary process and stop only that process.

## Learning objectives

By the end, you should be able to:

- Distinguish a program, process and service.
- Inspect processes and identify their PIDs and parent PIDs.
- Read basic process status and resource information.
- Inspect systemd service states where systemd is available.
- Read service logs and distinguish common service states.
- Follow a safe investigation sequence before taking action.

## 1. Understand what you are investigating

A **program** is an executable file or application code. A **process** is a running instance of a program, with its own process ID (PID), memory and execution state.

A **service** is a background function provided by the system or an application. On many modern Linux distributions, systemd manages services through units. A service is commonly backed by one or more processes, but the terms are not interchangeable: a service may restart a process, spawn multiple processes or be considered active even when its main process has exited.

Keep these questions separate:

- Is the process running?
- Is the service manager reporting the service as active?
- Is the application actually responding to requests?

A running process does not automatically mean the application is healthy.

## 2. Capture a process snapshot

Start with a small set of read-only inspection commands:

~~~bash
whoami
ps
ps -ef
ps aux
~~~

What to notice:

- `ps` shows processes associated with the current terminal.
- `ps -ef` displays a full-format process listing.
- `ps aux` displays processes across users with CPU and memory columns on procps-based systems.
- PID identifies a process; PPID identifies its parent process.
- USER indicates the account associated with the process.

Use a pager if the output is long:

~~~bash
ps -ef | less
~~~

You can also inspect the process tree:

~~~bash
pstree -p
~~~

If `pstree` is not installed, continue with `ps -ef`; do not install software solely to finish this lab.

## 3. Find a specific process

Search the process list by a name or command pattern:

~~~bash
pgrep -a bash
pgrep -a systemd
~~~

The exact results depend on your environment. A process may not exist, and that is not necessarily an error.

You can filter a process listing with grep:

~~~bash
ps -ef | grep '[s]sh'
~~~

The bracket pattern avoids matching the grep command itself in the usual case. Prefer `pgrep` when it is suitable.

Inspect a process by PID:

~~~bash
ps -p 1 -o pid,ppid,user,stat,comm,args
~~~

PID 1 is the first userspace process in a PID namespace. On a full systemd Linux installation it is commonly systemd; inside containers or some WSL configurations it may be something else.

## 4. Observe process resource use

Run:

~~~bash
top
~~~

Press `q` to exit. In top, observe the load averages, task counts, CPU use and memory use. The exact display varies by version and system.

If installed, `htop` provides an interactive alternative:

~~~bash
htop
~~~

Do not assume that the process using the most CPU at one instant is the root cause of a performance problem. Observe over time and correlate the result with logs and application behaviour.

## 5. Create and stop one safe test process

You will start a harmless sleep process in the background. Keep these commands in the same terminal session:

~~~bash
sleep 300 &
TEST_PID=$!
echo "$TEST_PID"
ps -p "$TEST_PID" -o pid,ppid,user,stat,comm,args
~~~

The ampersand starts the command in the background. The shell variable `$!` receives the PID of the most recently started background process.

Check that it is the sleep process you started. Then stop exactly that process:

~~~bash
kill "$TEST_PID"
ps -p "$TEST_PID" -o pid,stat,comm
~~~

The final command may show no process because it has exited. A normal `kill` sends SIGTERM, which asks the process to terminate. It does not forcefully kill a process immediately.

**Safety rule:** Never copy a PID from an example and assume it belongs to your test process. Never use broad commands such as `killall` or `pkill` against unfamiliar processes during this lab. Do not signal PID 1 or system processes.

## 6. Inspect services with systemd

This section applies to systemd-based Linux systems. WSL installations may not have systemd enabled, and containers may use a different init process.

Check whether systemctl can communicate with the service manager:

~~~bash
systemctl is-system-running
~~~

Possible results include `running`, `degraded`, `starting`, `maintenance` or an error when systemd is not available. A non-zero result is information to investigate, not a reason to change system configuration.

List active service units:

~~~bash
systemctl list-units --type=service --state=running
~~~

List installed service unit files:

~~~bash
systemctl list-unit-files --type=service
~~~

Inspect a familiar service only if it exists. For example:

~~~bash
systemctl status cron --no-pager
~~~

On some distributions the scheduled-task service is named `crond` instead of `cron`. The service may also be absent or inactive. These are environment differences, not necessarily faults.

Read the status output carefully:
- **Loaded** describes whether the unit file was found and parsed.
- **Active** describes the current unit state.
- **Main PID** identifies the main process when applicable.
- Recent log lines may provide clues about startup or failure.

Do not start, stop, enable or disable a system service as part of this investigation exercise.

## 7. Read service logs

On a system with systemd and journal access, inspect recent messages for the example service:

~~~bash
journalctl -u cron -n 30 --no-pager
~~~

If the service is called `crond` on your distribution, substitute that unit name. If you receive a permission message, do not immediately add sudo; first note that your account may not have access to the system journal.

To inspect recent system messages:

~~~bash
journalctl -n 30 --no-pager
~~~

To inspect messages from the current boot:

~~~bash
journalctl -b -n 50 --no-pager
~~~

Logs may contain usernames, hostnames, paths or other operational details. Do not publish sensitive log output in public issues or screenshots.

If systemd or journalctl is unavailable, record that limitation and use the process-inspection exercises above. Do not try to install or reconfigure an init system to complete this lab.

## 8. Build an investigation record

Create a small report in your home directory:

~~~bash
mkdir -p "$HOME/linux-practice/process-lab"
ps -eo pid,ppid,user,stat,comm --sort=pid > "$HOME/linux-practice/process-lab/process-snapshot.txt"
date > "$HOME/linux-practice/process-lab/checked-at.txt"
~~~

Review the report:

~~~bash
less "$HOME/linux-practice/process-lab/process-snapshot.txt"
cat "$HOME/linux-practice/process-lab/checked-at.txt"
~~~

Record these observations in your own notes:

1. What is the PID and PPID of a process you inspected?
2. Which user owns it?
3. What does its process state indicate?
4. Is systemd available in your environment?
5. Which service did you inspect, and what was its reported state?
6. Did the service journal contain recent messages?

Avoid treating one snapshot as a complete diagnosis. It is a point-in-time view.

## 9. Mini challenge

Investigate a process without changing system services:

1. Find a process that belongs to your current user.
2. Record its PID, PPID, state and command.
3. Find its parent process and explain the relationship.
4. Start a new `sleep 120` process in the background and capture its PID using `$!`.
5. Verify that the PID belongs to your sleep process.
6. Stop only that process with SIGTERM.
7. Confirm that it has exited.
8. If systemd is available, inspect one service and its recent logs without changing its state.

**Expected outcome:** A short investigation record containing process evidence, a verified test-process cleanup and (where available) service status/log observations.

## Quick recap

- A program is executable code; a process is a running instance.
- A service is a managed background function and may involve one or more processes.
- PID and PPID help identify a process and its parent.
- `ps`, `pgrep`, `top` and `pstree` help inspect processes.
- `systemctl` inspects service-manager state on systemd systems.
- `journalctl` reads systemd journal messages.
- Investigate first; do not terminate or restart unfamiliar processes and services blindly.

## Next step

Continue to [Lab 05 — Network and Remote Access Lab](05-network-and-remote-access.md) after completing Level 06.

## Safety notes

- This lab is designed to be read-only except for the temporary sleep process and files created under your home directory.
- Stop only the test process whose PID you captured yourself.
- Do not use sudo to change service state in this lab.
- Do not kill PID 1 or unfamiliar system processes.
- WSL, containers and minimal systems may not run systemd; record the limitation and continue with the portable process exercises.

## References

- [Linux man-pages — ps(1)](https://man7.org/linux/man-pages/man1/ps.1.html)
- [Linux man-pages — pgrep(1)](https://man7.org/linux/man-pages/man1/pgrep.1.html)
- [Linux man-pages — kill(1)](https://man7.org/linux/man-pages/man1/kill.1.html)
- [systemd — systemctl](https://www.freedesktop.org/software/systemd/man/latest/systemctl.html)
- [systemd — journalctl](https://www.freedesktop.org/software/systemd/man/latest/journalctl.html)

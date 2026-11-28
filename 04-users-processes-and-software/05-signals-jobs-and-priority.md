# Signals, Jobs and Priority

**Prerequisites:** [Processes and Monitoring](04-processes-and-monitoring.md)  
**Estimated time:** 20 minutes

## 1. Learning Objective

Control processes you started, understand common signals, manage shell jobs and inspect process scheduling priority.

## 2. Concept

A **signal** is a notification sent to a process. Signals can ask a program to stop, continue or respond to another event.

Common signals:

- **SIGINT:** Often sent when you press Ctrl+C in a terminal.
- **SIGTERM:** Requests that a process terminate gracefully.
- **SIGKILL:** Forces a process to stop; it cannot be caught or ignored.

Use SIGTERM first when you need to stop a process. SIGKILL should be a last resort because the process cannot clean up before termination.

Shell **job control** lets you manage commands started from the current terminal, such as pausing or resuming a foreground command.

Process **priority** influences how the scheduler shares CPU time under contention. Nice values are one input to scheduling; they do not reserve CPU time.

## 3. How It Works

When you start a command in the foreground, the shell waits for it to finish. Pressing Ctrl+C normally sends SIGINT to the foreground process group.

Appending `&` starts a command in the background. The shell records it as a job. You can inspect jobs, bring one into the foreground or resume it in the background.

Nice values range from -20 (higher scheduling preference) to 19 (lower preference). An ordinary user can generally make a process less favoured by increasing its nice value, but needs elevated privilege to assign a more favourable value.

## 4. Commands / Examples

Start a safe test process in the background:

~~~bash
sleep 300 &
jobs -l
~~~

The `jobs -l` output includes the shell job number and process ID. Bring job 1 to the foreground:

~~~bash
fg %1
~~~

Press Ctrl+Z to suspend it, then resume it in the background:

~~~bash
bg %1
jobs -l
~~~

Send a graceful termination signal to this test job:

~~~bash
kill -TERM %1
jobs
~~~

You can also send a signal using a process ID:

~~~bash
kill -TERM PID
~~~

Replace `PID` with the actual process ID shown by `jobs -l`. Do not send signals to processes you do not own or understand.

Set a lower scheduling priority for a test process:

~~~bash
nice -n 10 sleep 300 &
jobs -l
~~~

Use the PID shown by `jobs -l` to inspect its nice value:

~~~bash
ps -o pid,ni,comm -p PID
~~~

You can adjust the nice value of that test process:

~~~bash
renice 15 -p PID
~~~

Replace `PID` with the process ID shown in your environment. Finish your own test process with `kill -TERM PID`.

| Command / key | What it does |
|---|---|
| Ctrl+C | Usually sends SIGINT to the foreground process group. |
| Ctrl+Z | Suspends the foreground job in the shell. |
| `command &` | Starts a command in the background. |
| `jobs -l` | Lists shell jobs and their PIDs. |
| `fg %1` | Brings job 1 to the foreground. |
| `bg %1` | Resumes job 1 in the background. |
| `kill -TERM PID` | Requests graceful termination. |
| `kill -KILL PID` | Forces termination; last resort only. |
| `nice` / `renice` | Starts or adjusts a process's nice value. |

## 5. Try It Yourself

1. Start `sleep 300` in the background.
2. Use `jobs -l` to locate the job and PID.
3. Bring the job to the foreground with `fg`.
4. Press Ctrl+Z to suspend it.
5. Resume it with `bg`.
6. End only this test job with `kill -TERM %1`.

Repeat the process with `nice -n 10 sleep 300 &` and inspect the nice value with `ps`.

## 6. Mini Challenge

Start two test `sleep` jobs in the background with different nice values.

Use `jobs -l` and `ps -o pid,ni,comm -p PID` to compare their nice values. Then terminate only the two test jobs you created.

## 7. Quick Recap

- Signals notify processes; SIGTERM requests termination and SIGKILL forces it.
- Ctrl+C and Ctrl+Z affect the foreground job.
- `&`, `jobs`, `fg` and `bg` provide shell job control.
- Nice values influence scheduling preference, not guaranteed CPU allocation.
- Practise signals and priority changes only on processes you started.

## 8. Next Step

Continue to [Package Management](06-package-management.md).

## 9. References

- [Linux man-pages — signal(7)](https://man7.org/linux/man-pages/man7/signal.7.html)
- [Linux man-pages — kill(1)](https://man7.org/linux/man-pages/man1/kill.1.html)
- [Linux man-pages — nice(1)](https://man7.org/linux/man-pages/man1/nice.1.html)
- [Linux man-pages — renice(1)](https://man7.org/linux/man-pages/man1/renice.1.html)

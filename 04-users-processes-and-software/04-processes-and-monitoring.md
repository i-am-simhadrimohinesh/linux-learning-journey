# Processes and Monitoring

**Prerequisites:** [Terminal, Shell and Command Basics](../02-command-line-and-filesystem/01-terminal-shell-and-command-basics.md) and [Users and Account Management](01-users-and-account-management.md)  
**Estimated time:** 18 minutes

## 1. Learning Objective

Understand what a process is, identify its PID and parent process, and inspect running processes.

## 2. Concept

A **program** is a file containing instructions. A **process** is a running instance of a program.

When you start a command, the operating system creates or starts a process to run it. A process has information such as:

- **PID:** Process ID, a number that identifies the process while it exists.
- **PPID:** Parent process ID, identifying the process that started it.
- **State:** Whether it is running, sleeping, stopped or in another state.
- **User:** The identity under which it runs.

A process is not the same thing as a service. Services are background system functions and will be introduced later.

## 3. How It Works

Linux tracks processes so it can schedule their work and manage their resource use.

A process can start another process, creating a parent-child relationship. The process ID is temporary: after a process exits, its PID can eventually be reused.

Some processes are long-running, while others finish in a fraction of a second.

For now, learn how to observe processes. Signals, stopping processes and changing priority are covered in the next lesson.

## 4. Commands / Examples

List processes:

~~~bash
ps
ps -ef
ps aux
~~~

Inspect a specific process:

~~~bash
ps -p 1 -o pid,ppid,stat,comm
~~~

Search for a process by name:

~~~bash
pgrep -a systemd
pgrep -a bash
~~~

Open an interactive process view:

~~~bash
top
~~~

Press `q` to exit `top`.

| Command | What it does |
|---|---|
| `ps` | Shows a snapshot of processes associated with the current terminal. |
| `ps -ef` | Shows a detailed process listing. |
| `ps aux` | Shows processes in another common display format. |
| `ps -p PID -o ...` | Selects a process and chosen output columns. |
| `pgrep -a name` | Finds matching process names and displays their command line. |
| `top` | Refreshes a live view of processes and resource activity. |

Common state letters include `R` (running or runnable), `S` (interruptible sleep), `T` (stopped) and `Z` (zombie). You only need to recognize these names at this stage.

## 5. Try It Yourself

1. Run `ps` and note which processes appear in your terminal.
2. Run `ps -ef` and identify the PID and PPID columns.
3. Run `ps -p 1 -o pid,ppid,stat,comm` and inspect the first system process.
4. Run `pgrep -a bash` and note the matching process details.
5. Open `top`, observe the list and quit with `q`.

Some systems use a different process manager or process name for PID 1. If `systemd` is not present, the output may differ.

## 6. Mini Challenge

Find one process that belongs to your current user and one system process.

For each, record its PID, parent PID and process name. Explain why a PID is useful when investigating a running program.

## 7. Quick Recap

- A program is stored instructions; a process is a running instance.
- Every process has a PID and usually a parent process.
- Process IDs can be reused after a process exits.
- `ps`, `pgrep` and `top` help inspect processes.
- Learn to identify processes before sending signals or changing priority.

## 8. Next Step

Continue to [Signals, Jobs and Priority](05-signals-jobs-and-priority.md).

## 9. References

- [Linux Kernel Documentation — /proc filesystem](https://docs.kernel.org/filesystems/proc.html)
- [Linux man-pages — ps(1)](https://man7.org/linux/man-pages/man1/ps.1.html)
- [Linux man-pages — top(1)](https://man7.org/linux/man-pages/man1/top.1.html)
